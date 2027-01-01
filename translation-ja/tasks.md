# 並行性とタスク

- [イントロダクション](#introduction)
- [処理を並行して実行する](#running-work-concurrently)
    - [最初の結果を取得する](#taking-the-first-result)
    - [同時に実行する数を制限する](#limiting-how-many-run-at-once)
- [時間制限と一時停止](#time-limits-and-pauses)
- [バックグラウンド処理](#background-work)
- [タスクを開始する](#starting-a-task)
- [トランザクション内のタスク](#tasks-in-a-transaction)
- [ティック](#ticks)
    - [ティックを実行する場所を選ぶ](#choosing-where-ticks-run)
    - [ティックのテスト](#testing-ticks)

<a name="introduction"></a>
## イントロダクション

リクエストでは、ダッシュボードのためにユーザー数と注文数の両方など、複数の独立したデータが必要になることがよくあります。これらを並行して読み込めば、レスポンスはすべての合計ではなく、最も遅いクエリの分だけ遅くなります。注文が発送されたことをWebhookに伝えるような他の作業は、レスポンスをまったく遅らせる必要がありません。

`task`パッケージは、処理を並行して実行し、処理に時間制限を与え、結果を後で受け取るゴルーチンで処理を開始します。裸の`go`文よりこれを使うべきです。渡した各関数は、呼び出し元のアプリケーション、ログイン済みユーザー、トレースを運ぶコンテキストを受け取るので、その中のクエリ、キャッシュ、HTTPクライアント、ログはハンドラ内と同じように動作します。関数内のパニックは`500`で応答するエラーとして返ってきますが、自分で作ったゴルーチン内のパニックはプロセス全体を終了させます。

<a name="running-work-concurrently"></a>
## 処理を並行して実行する

複数の関数を同時に実行し、すべてを待つには、それらを`task.Run`に渡します。各関数は自分の結果を書き込み、`Run`はすべての関数が返ったときに返るので、ハンドラはその後で結果を読めます。たとえば、このダッシュボードのハンドラはユーザーと注文を並行して数えます。

```go
package dashboard

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	var users, orders int

	err := task.Run(r,
		func(ctx context.Context) (err error) {
			users, err = db.Table("users").Count(ctx)
			return err
		},
		func(ctx context.Context) (err error) {
			orders, err = db.Table("orders").Count(ctx)
			return err
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]int{"users": users, "orders": orders})
}
```

各関数の`ctx`をその作業に渡し、`r`は渡さないでください。1つの関数が失敗すると、`Run`はその関数のエラーを返し、他の関数のコンテキストはそれを原因として終了するので、実行中のクエリやHTTPリクエストは、誰も読まない作業をする代わりに早く停止します。

値を返す2つの関数がある場合は、`task.Both`がそれらを並行して実行し、外部の変数を宣言せずに両方の値を返します。

```go
users, orders, err := task.Both(r,
	func(ctx context.Context) (int, error) { return db.Table("users").Count(ctx) },
	func(ctx context.Context) (int, error) { return db.Table("orders").Count(ctx) },
)
```

タスクの集合が動的に決まる場合（たとえばループ内や条件分岐の背後）は、`task.NewGroup`でグループを作り、`g.Go`で各関数を開始し、`g.Wait`ですべてを待ちます。

```go
g := task.NewGroup(r)
g.Go(func(ctx context.Context) error { return syncContacts(ctx) })
if includeBilling {
	g.Go(func(ctx context.Context) error { return syncInvoices(ctx) })
}
if err := g.Wait(); err != nil {
	return web.Fail(err)
}
```

<a name="taking-the-first-result"></a>
### 最初の結果を取得する

同じ問いに答えられるサービスが2つあり、最初に答えた方だけが必要なことがあります。複数の関数を競わせ、1つが終わったらすぐに続行するには、それらを`task.First`に渡します。これは最初に返った関数の結果を返します。たとえば、このハンドラは2つの為替レートプロバイダに問い合わせ、最初に答えた方で応答します。

```go
package rates

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Latest(r *web.Request) *web.Response {
	res, err := task.First(r,
		func(ctx context.Context) (*httpclient.Response, error) {
			return httpclient.Get(ctx, "https://rates.example.com/latest")
		},
		func(ctx context.Context) (*httpclient.Response, error) {
			return httpclient.Get(ctx, "https://backup-rates.example.com/latest")
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

最初に返った関数が勝ち、それはエラーを返した場合でも同じです。1つの関数が勝つと、`First`は他の関数のコンテキストを終了させ、それらを待たずに返るので、そのリクエストはキャンセルされ、結果は破棄されます。クエリとHTTPリクエストはコンテキストが終了したときに停止しますが、自分で書いた関数も`ctx`を確認し、負けた後に走り続けないようにすべきです。

<a name="limiting-how-many-run-at-once"></a>
### 同時に実行する数を制限する

ユーザーが所属する各組織のプロフィールのように、取得する対象の一覧があり、呼び出すAPIが同時に送れるリクエスト数を制限していることがあります。`task.Map`は各項目に対して関数を呼び出し、渡した数までを同時に実行し、項目の順序で結果を返します。たとえば、このハンドラは各組織のプロフィールを5件ずつ取得します。

```go
package organizations

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {
	orgs := []string{"laravel", "golang", "kubernetes"}

	responses, err := task.Map(
		r,
		orgs,
		5,
		func(ctx context.Context, org string) (*httpclient.Response, error) {
			return httpclient.URLParameters("org", org).Get(ctx, "https://api.github.com/orgs/{org}")
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	profiles := make([]map[string]any, len(responses))
	for i, res := range responses {
		profile, err := res.JSON[map[string]any]()
		if err != nil {
			return web.Fail(err)
		}
		profiles[i] = profile
	}

	return web.JSON(profiles)
}
```

`responses[0]`は`laravel`のレスポンスで、どのリクエストが先に終わっても変わりません。1つの呼び出しが失敗すると、`Map`はその呼び出しのエラーを返し、それ以上呼び出しを開始せず、実行中の呼び出しのコンテキストを`task.Run`と同じように終了させます。

各呼び出しの結果が必要ない場合は、代わりに`task.Each`を使用します。たとえば、メールアドレスの一覧にウェルカム[Mailable](mail.md)を送り、一度に最大5通送る場合です。

```go
err := task.Each(r, emails, 5, func(ctx context.Context, email string) error {
	return mail.To(mail.Addr(email)).Send(ctx, welcome)
})
```

<a name="time-limits-and-pauses"></a>
## 時間制限と一時停止

送信するリクエストはリモートサービスがかかるだけ待つので、サービスがハングするとハンドラが詰まる可能性があります。期限を強制するには、上限値と関数を`task.Timeout`に渡します。関数のコンテキストは上限値で終了し、`Timeout`は関数の結果を返すか、上限が先に過ぎた場合は`*task.TimeoutError`を返します。

```go
package rates

import (
	"context"
	"time"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Latest(r *web.Request) *web.Response {
	res, err := task.Timeout(r, 3*time.Second, func(ctx context.Context) (*httpclient.Response, error) {
		return httpclient.Get(ctx, "https://rates.example.com/latest")
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

`Timeout`は、関数がコンテキストを無視しても、上限が過ぎるとすぐに返り、`*task.TimeoutError`で失敗するハンドラは`504 Gateway Timeout`で応答します。その処理にフォールバックがある場合は、`errors.AsType`でエラーを確認し、代わりにフォールバックを使ってください（[キャッシュ](cache.md)に最後に保存したレートなど）。

```go
func Latest(r *web.Request) *web.Response {
	res, err := task.Timeout(r, 3*time.Second, func(ctx context.Context) (*httpclient.Response, error) {
		return httpclient.Get(ctx, "https://rates.example.com/latest")
	})
	if _, ok := errors.AsType[*task.TimeoutError](err); ok {
		rates, _, err := cache.Get[string](r, "rates")
		if err != nil {
			return web.Fail(err)
		}

		return web.Text(rates)
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

一時停止するには（たとえば、レート制限のあるAPIへの呼び出しの合間）、`task.Sleep`を使用します。`time.Sleep`と違い、コンテキストが終了するとエラーで早く返ります（たとえば訪問者が離れたりサーバがシャットダウンしたとき）。そのため、長い一時停止が誰も必要としない処理を走らせ続けることはありません。

```go
if err := task.Sleep(ctx, 500*time.Millisecond); err != nil {
	return err
}
```

<a name="background-work"></a>
## バックグラウンド処理

ユーザーが処理の完了を待つ必要がない場合は、`r.Background`で開始します。処理は独自のゴルーチンですぐに始まり、ハンドラはレスポンスを返します。たとえば、このハンドラは注文を発送済みにして、バックグラウンドでWebhookに通知します。

```go
package orders

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Ship(r *web.Request) *web.Response {
	id, err := r.PathInt("order")
	if err != nil {
		return web.Fail(err)
	}

	// 注文を発送済みにする

	r.Background(func(ctx context.Context) error {
		_, err := httpclient.JSON(map[string]int64{"order_id": id}).
			EnsureSuccessful().
			Post(ctx, "https://example.com/webhooks/shipped")

		return err
	})

	return web.Back()
}
```

処理のコンテキストはアプリケーションを運びますが、リクエストのキャンセルやトランザクションは運ばないので、レスポンスが送られた後も処理は続きます。リクエストのボディとアップロードはハンドラが返った時点で失われるので、処理が必要とするもの（上の注文のIDなど）は開始する前にリクエストから読み取ってください。Laravelは、ハンドラのエラーやパニックを報告するのと同じように、処理のエラーやパニックを[報告](errors.md#reporting-errors)します。トランザクション内では、処理はトランザクションがコミットした後に始まるので、Webhookがロールバックされた注文について知ることは決してありません。

グレースフルシャットダウン中、サーバは実行中のバックグラウンド処理を最大`SERVER_SHUTDOWN_TIMEOUT`まで待ちます。コマンドとジョブは、`ctx`を`laravel.Background`に渡してバックグラウンド処理を開始し、コマンドはプロセスが終了する前にそのバックグラウンド処理を待ちます。詳しくは、コンソールガイドの[バックグラウンド処理](console.md#background-work)の節を確認してください。

> [!WARNING]
> バックグラウンド処理は[キュー](queues.md)の代わりにはなりません。失敗してもリトライするものはなく、クラッシュすると終わっていない処理は失われます。カードの請求や領収書の送信など、必ず成功しなければならない処理には、代わりにキューに入ったジョブをディスパッチしてください。

<a name="starting-a-task"></a>
## タスクを開始する

処理を開始し、その間に別のことをして、同じハンドラ内で後から処理の結果を受け取りたいことがあります。`task.Go`は関数を独自のゴルーチンで開始し、すぐに`*task.Task`を返します。タスクの`Wait`メソッドは関数を待ち、その結果を返します。`db.Table("orders").Count`のようなメソッド値はすでにコンテキストを取る関数なので、直接渡せます。

```go
package dashboard

import (
	"go.laravel.com/db"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	orders := task.Go(r, db.Table("orders").Count)

	users, err := db.Table("users").Count(r)
	if err != nil {
		return web.Fail(err)
	}

	orderCount, err := orders.Wait()
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]int{"users": users, "orders": orderCount})
}
```

`Wait`は関数のエラーを、あるいはその中のパニックをエラーとして返します。Laravelはタスクのエラーを自分からは報告しないので、ハンドラから返すか、自分で[報告](errors.md#reporting-errors)してください。

関数のコンテキストはリクエストが終わるときに終了します。`Wait`を呼ばなくても関数は実行されますが、サーバはシャットダウン時にそれを待ちません。グレースフルシャットダウンが待つべき処理には、[バックグラウンド処理](#background-work)を使用してください。

<a name="tasks-in-a-transaction"></a>
## トランザクション内のタスク

トランザクション内（`db.Transaction`内、または[`RefreshDatabase`](testing.md#refreshing-the-database)を使うテスト内）でも、`task`パッケージに渡した関数は同時に実行され、そのクエリはトランザクション内で実行されます。トランザクションは一度に1つのクエリを実行するので、関数のクエリはその接続上で順番に実行されますが、HTTPリクエストのような他の処理は同時に実行されます。つまり、`task.Run`でデータを読み込むハンドラは、本番環境と同じようにテストでも動作します。トランザクション内で独自のゴルーチンを実行するには、データベースガイドの[トランザクションでの並行処理](database.md#concurrent-work-in-a-transaction)の節を確認してください。

<a name="ticks"></a>
## ティック

アプリケーションの各プロセスが、リクエストごとにデータベースへ書き込むのではなく、メモリに状態を保持することがあります（たとえば、数秒ごとにバッファしてフラッシュする閲覧数など）。ティックは、実行中の各サーバプロセスと各[キューワーカ](queues.md#running-the-worker)の中で、一定の間隔で関数を実行します。ティックは`Options.Ticks`を`bootstrap/app.go`で列挙します。

```go
func Options() laravel.Options {
	return laravel.Options{
		// …
		Ticks: []laravel.Tick{
			{
				Name:          "flush-view-counts",
				Every:         10 * time.Second,
				When:          func(host laravel.Host) bool { return host.IsServer() },
				Run:           flushViewCounts,
				RunOnShutdown: true,
			},
		},
	}
}

func flushViewCounts(ctx context.Context) error {
	return services.From(ctx).ViewCounts.Flush(ctx)
}
```

ここで`ViewCounts`は、カウントをメモリにバッファする独自のサービスを表します。ティックの`Run`関数はアプリケーションを運ぶコンテキストを受け取るので、その中のサービス、設定、クエリ、ログはハンドラ内と同じように動作します。Laravelはハンドラのエラーやパニックを報告するのと同じように、ティックのエラーやパニックを[報告](errors.md#reporting-errors)し、次のティックはいつもどおり実行されます。[パッケージ](packages.md)は`app.Ticks`でティックを追加します（`Register`メソッド内で）。

間隔は前のティックが終わったときから数えるので、ティックは決して重なりません。ティックは次のフィールドで設定できます。

| フィールド | 効果 |
| --- | --- |
| `Name` | ログ行と[テスト](#testing-ticks)でティックに名前を付ける。各ティックは独自の名前が必要。 |
| `Immediately` | 最初のティックを、1間隔後ではなく、プロセスが開始するとすぐに実行する。 |
| `Jitter` | 間隔より最大でこの分だけ長くまたは短く、ランダムに待つ。これにより、一緒に開始されたプロセスが足並みを揃えてティックすることがなくなる。`Every`より短くする必要がある。 |
| `RunOnShutdown` | プロセスが停止するときに、実行中のリクエスト、ジョブ、バックグラウンド処理が終わった後、最後にもう一度ティックを実行する。これにより、それらがバッファしたものが失われない。 |
| `When` | 関数が`true`を返す[ホスト](#choosing-where-ticks-run)でのみティックを実行する。 |

ティックは`serve`、すべての[キューワーカ](queues.md#running-the-worker)（`queue:work`）、および`WithTicks() bool`を実装する[長時間実行コンソールコマンド](console.md#long-running-commands)で実行されます。他のコマンド、スケジューラ、テストは、自分ではティックを実行しません。

> [!NOTE]
> 一致する各プロセスは、各ティックを独立に実行します。すべてのサーバにわたって一度だけ実行すべき処理や、特定の時刻に実行すべき処理には、代わりに[スケジューラ](scheduling.md)を使用してください。

<a name="choosing-where-ticks-run"></a>
### ティックを実行する場所を選ぶ

ティックの中には、1種類のプロセスにしか当てはまらないものがあります。たとえば、HTTPリクエストだけがバッファした閲覧数を増やすなら、キューワーカにはフラッシュするものがありません。ティックに`When`を設定して現在の`laravel.Host`を調べ、ティックを実行すべきときに`true`を返します（Laravelは各ティックの前に`When`を呼ぶので、設定値も確認できます）。

```go
Ticks: []laravel.Tick{
	{
		Name:  "flush-view-counts",
		Every: 10 * time.Second,
		When:  func(host laravel.Host) bool { return host.IsServer() },
		Run:   flushViewCounts,
	},
	{
		Name:  "flush-job-metrics",
		Every: 10 * time.Second,
		When:  func(host laravel.Host) bool { return host.IsWorker() },
		Run:   flushJobMetrics,
	},
	{
		Name:  "flush-priority-metrics",
		Every: 10 * time.Second,
		When: func(host laravel.Host) bool {
			return host.IsWorker() && slices.Contains(host.Queues, "high")
		},
		Run: flushPriorityMetrics,
	},
}
```

`host.IsServer()`はHTTPサーバに、`host.IsWorker()`は`queue:work`に一致し（`host.Connection`と`host.Queues`を伴う）、`host.IsCommand()`はティックを有効にした[長時間実行コマンド](console.md#long-running-commands)に一致します（`host.Command`を伴う）。

アプリケーションのどこからでも（たとえばジョブやサービス内で）`laravel.CurrentHost(ctx)`を呼んで現在のホストを調べることもできます。単発のコンソールコマンドとテストでは`false`を返します。

```go
if host, ok := laravel.CurrentHost(ctx); ok && host.IsWorker() {
	// キューワーカで実行中
}
```

<a name="testing-ticks"></a>
### ティックのテスト

テストはティックをタイマーで実行しません。テストでティックを実行するには、クライアントの`Tick`メソッドをティックの名前で呼び、次にティックが行ったことをアサートします。[`RefreshDatabase`](testing.md#refreshing-the-database)を使うと、ティックのクエリはクライアントのトランザクション内で実行されます。

```go
func TestFlushingSavesViewCounts(t *testing.T) {
	client := tests.New(t)

	if err := client.Tick("flush-view-counts"); err != nil {
		t.Fatal(err)
	}

	// ティックが保存したことをアサートする
}
```
