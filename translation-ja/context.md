# コンテキスト

- [イントロダクション](#introduction)
    - [各コンテキストの出どころ](#where-each-context-comes-from)
- [コンテキストへの追加](#adding-to-the-context)
    - [隠し値](#hidden-values)
    - [独自の値の追加](#adding-values-of-your-own)
- [Onceによるメモ化](#memoizing-with-once)
    - [キー付きの値](#keyed-values)
- [終了コールバック](#finish-callbacks)
    - [コールバックの重複排除](#deduplicating-callbacks)
- [リクエストが終了するとき](#when-a-request-ends)
- [レスポンス後に作業を実行する](#running-work-after-the-response)
- [バックグラウンド処理](#background-work)

<a name="introduction"></a>
## イントロダクション

アプリケーションが処理するすべてのリクエストとコンソールコマンドは、それぞれ独自のコンテキスト内で実行されます。コンテキストは、アプリケーションと、そのリクエストまたはコマンドに属する値を保持する標準のGo `context.Context`です。ハンドラでは、リクエスト`r`がそのコンテキストです。

アプリケーションの奥深くにある関数が、設定値、ルートのURL、またはサービスを必要とすることがよくあります。必要とする可能性のあるすべての関数へアプリケーションを渡して回る代わりに、その関数の最初の引数として`ctx context.Context`を受け取らせてください。Laravelの関数（`config.From`、`urls.Route`、`services.From`など）は、必要なものをそのコンテキストから読み取ります。

たとえば、`models/user.go`の`User`モデルのメソッドは、アプリケーションを引数として受け取らずにユーザーのプロフィールURLを組み立てられます。

```go
package models

import (
	"context"

	"go.laravel.com/urls"
)

func (u *User) ProfileURL(ctx context.Context) (string, error) {
	return urls.Route(ctx, "users.show", u)
}
```

ハンドラは`user.ProfileURL(r)`を呼び、リクエストの外で実行されるコードは受け取った`ctx`を渡します。`r`は`r.Context()`が返すのと同じコンテキストなので、HTTPクライアントなどコンテキストを受け取る他のGoライブラリにも`r`を渡せます。

<a name="where-each-context-comes-from"></a>
### 各コンテキストの出どころ

Laravelは、あなたのコードを実行するあらゆる場所で、アプリケーションを運ぶコンテキストをそのコードへ渡します。ハンドラと[ミドルウェア](middleware.md)はリクエスト`r`を受け取ります。[キューに入ったジョブ](queues.md)、[リスナ](events.md)、[コマンド](console.md)、[スケジュールされたタスク](scheduling.md)は、それぞれ独自の`ctx`を受け取ります。[テスト](testing.md#calling-your-code-directly)も`client.Context()`を通じて受け取ります。ジョブ、コマンド、スケジュールされたタスクにはログイン済みのユーザーがいないので、ジョブにはそのジョブが代理するユーザーを[モデルフィールド](queues.md#models-in-jobs)で渡してください。

自分の関数の引数は`*web.Request`ではなく`context.Context`として宣言してください。`*web.Request`を受け取る関数はリクエスト中しか実行できませんが、コンテキストを受け取る関数はジョブ、コマンド、テストからも実行できます。入力、セッション、ルートなど、リクエストに関するそれ以外のものはリクエスト自体に残るので、必要な値はハンドラで読み取り、引数として渡してください。

アプリケーションを運ばないコンテキスト（`context.Background()`や`t.Context()`など）を渡すと、Laravelの関数はパニックし、その関数名と、代わりにどのコンテキストを渡すべきかを示すメッセージを出します。

```text
urls.Route needs the application's context, but ctx doesn't carry it: pass the request, the ctx that your job, listener, or command received, or client.Context() in a test, not context.Background() or t.Context()
```

アプリケーションを保持しつつ、これらすべての場所の外で実行されるコード（独自の`main`関数など）では、`app.Context(ctx)`がアプリケーションを運ぶコンテキストを返します。

<a name="adding-to-the-context"></a>
## コンテキストへの追加

ログを読んでいるとき、その行がどのテナントやユーザーからのものかを知りたくなることがよくあります。`log`パッケージはこのような値をコンテキストに追加し、そのコンテキストで記録するすべての行がそれらを引き継ぐので、あるテナントのリクエストが記録したすべての行を見つけられます。それらを追加するのに適した場所は[ミドルウェア](middleware.md)です。

```go
package tenants

import (
	"strings"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func Identify(r *web.Request, next web.Next) *web.Response {
	// acme.example.comはacmeテナントです
	tenant, _, _ := strings.Cut(r.Host, ".")

	return next(r.WithContext(log.With(r, "tenant", tenant)))
}
```

`context.WithValue`と同様に、`log.With`は渡したコンテキストを変更せず、新しいコンテキストを返すので、`Identify`ミドルウェアは`r.WithContext`でリクエストを次の処理へ渡します。同じキーをもう一度追加すると、その値は置き換えられます。行がログ値と、Laravelが自動で追加する[リクエストID](logging.md#request-ids)を保持するように、`slog`のコンテキスト関数（たとえば`slog.InfoContext`）でログを記録してください。

```go
slog.InfoContext(ctx, "Order placed.", "order", order.ID)
```

リクエスト内で後から実行されるコードは、`log.Value`で値を読み戻せます。これはコンテキストがそのキーを保持しているかどうかを返します。`log.Without`でキーを削除できます。これも新しいコンテキストを返します。

```go
if tenant, ok := log.Value(ctx, "tenant"); ok {
	slog.InfoContext(ctx, "Tenant found.", "slug", tenant.String())
}
```

[キューに入ったジョブ](queues.md)は、ディスパッチしたコンテキストのログ値で開始されるため、そのジョブのログ行はリクエストと同じテナントを引き継ぎます。リクエストがサーバエラーを報告するときは、その報告もログ値を運び、たとえばエラートラッカーでエラーにタグを付けるために、[レポートフック](errors.md#reporting-errors)が`log.Attrs(r)`でそれらを読み取れます。ログ値がログファイルでどのように見えるかは、ログガイドの[コンテキストの追加](logging.md#adding-context)セクションを参照してください。

<a name="hidden-values"></a>
### 隠し値

キューに入ったジョブが、ログに表示されるべきでない値（別のユーザーとして操作している管理者のIDなど）を必要とすることがあります。`log.WithHidden`で追加してください。コンテキストのジョブはその値を引き継ぎますが、ログ行には表示されません。`log.Hidden`で値を読み戻します。これは指定した型として値を返します。削除には`log.WithoutHidden`を使います。

```go
ctx = log.WithHidden(ctx, "impersonator", admin.ID)

impersonator, ok := log.Hidden[int64](ctx, "impersonator")
```

ジョブは隠し値をJSONとして受け取るので、その値のJSONがデコードできる型を指定してください（たとえばIDなら`int64`）。

<a name="adding-values-of-your-own"></a>
### 独自の値の追加

サブドメインが示すチームなど、同じリクエスト内のコードだけが必要とする値は、代わりに`context.WithValue`でコンテキストへ追加してください。コンテキストのキーは1つのパッケージに閉じておき、そのパッケージに値を読み取る関数を用意すると、他のパッケージが値を上書きしたり、誤った型として読み取ったりできなくなります。たとえば、次の`teams`パッケージは`Resolve`ミドルウェアでチームを読み込み、`FromContext`でそれを返します。

```go
package teams

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type contextKey struct{}

func Resolve(r *web.Request, next web.Next) *web.Response {
	team, err := model.Query[models.Team]().
		WhereEq("slug", r.PathValue("team")).
		First(r)
	if err != nil {
		return web.Fail(err)
	}

	ctx := context.WithValue(r.Context(), contextKey{}, team)

	return next(r.WithContext(ctx))
}

func FromContext(ctx context.Context) (models.Team, bool) {
	team, ok := ctx.Value(contextKey{}).(models.Team)

	return team, ok
}
```

`Resolve`ミドルウェアの後ろのハンドラは`teams.FromContext(r)`を呼び、ハンドラがコンテキストを渡す関数も同様に呼びます。コンテキストはチームのようなリクエスト全体を表す値にだけ使ってください。1つの関数だけが必要とする値は、関数のシグネチャからはコンテキストの何を読むか分からないので、引数として渡してください。

<a name="memoizing-with-once"></a>
## Onceによるメモ化

リクエストの複数の箇所が同じ値を必要とすることがあります。たとえば、ハンドラと共有のInertiaプロパティの両方が表示するユーザー数などです。二度クエリする代わりに、値を読み込む関数を`laravel.Once`で包んでください。その関数はリクエストごとに一度だけ実行され、同じリクエスト内の後の呼び出しは最初の呼び出しの結果を取得します。包んだ関数はパッケージ変数として宣言してください（たとえば、`models/user.go`で`User`モデルの隣に）。

```go
package models

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/model"
)

var UserCount = laravel.Once(func(ctx context.Context) (int, error) {
	return model.Query[User]().Count(ctx)
})
```

ハンドラは`models.UserCount(r)`を呼びます。複数のゴルーチンが同時に関数を要求しても、関数は一度だけ実行されます。結果は現在のリクエストの間だけ記憶されるので、次のリクエストでは関数が再び実行されます。また、ジョブの試行、コマンド、スケジュールされたタスクの実行は、それぞれ独自の結果を記憶します。`Once`は他の結果と同様にエラーも記憶するので、失敗したクエリは次のリクエストまで再実行されません。パニックした呼び出しや、コンテキストが終了したために失敗した呼び出しは記憶されません。

すべての呼び出し元は同じ結果を取得するので、関数がポインタ、スライス、またはマップを返す場合、呼び出し元は全員、それが指すものを共有します。1つの呼び出し元でその値を変更したり、変更する前にコピーしたりしないでください。

<a name="keyed-values"></a>
### キー付きの値

関数が引数（たとえばユーザーのID）を受け取る場合は、`laravel.OnceFor`を使います。これは引数ごとに別々の結果を記憶します。リクエスト内で`models.FindUser(r, 1)`を2回呼び出してもデータベースへのクエリは1回で済み、`models.FindUser(r, 2)`は独自のクエリを実行して独自の結果を記憶します。

```go
var FindUser = laravel.OnceFor(func(ctx context.Context, id int64) (User, error) {
	return model.Find[User](ctx, id)
})
```

引数は`==`で比較できるGoの値である必要があります。`int64`のIDや`string`などです。たとえば`User`全体ではなく`user.ID`を渡してください。

<a name="finish-callbacks"></a>
## 終了コールバック

リクエスト、コマンド、キューに入ったジョブが終わるときに、クリーンアップを実行したり、バッファした処理をフラッシュしたりする必要が生じることがあります。たとえば、ファイルのインポートが一時ディレクトリを作成し、エラーでインポートが中断された場合でもそのディレクトリを削除したいとします。`laravel.OnFinish`でコールバックを登録してください。

```go
package contacts

import (
	"context"
	"os"

	laravel "go.laravel.com"
)

func Import(ctx context.Context, workingDir string) error {
	laravel.OnFinish(ctx, func(ctx context.Context) error {
		return os.RemoveAll(workingDir)
	})

	// 連絡先を読み込んでインポートする

	return nil
}
```

Laravelは、ハンドラがエラーを返しても、同じコンテキスト値で各コールバックを登録順に実行します。コールバックがエラーを返すかパニックすると、Laravelはそれを報告し、レスポンスや終了コードに影響を与えずに残りのコールバックの実行を続けます。

HTTPリクエストでは、終了コールバックはレスポンスが送信される前に実行されます。コールバックでレスポンスを遅延させたくない場合は、代わりに[バックグラウンド処理](#background-work)として実行してください。

<a name="deduplicating-callbacks"></a>
### コールバックの重複排除

単一のリクエストまたはジョブの中でコードが繰り返し実行される場合（たとえば一括インポート中に書き込みをバッファするリスナなど）は、`laravel.OnFinishFor`にキーを渡すと、Laravelはそのキーについて保留中のコールバックを最大1つだけ保持します。

```go
laravel.OnFinishFor(ctx, "bulk-ops", func(ctx context.Context) error {
	// バッファされた変更をフラッシュする

	return nil
})
```

同じキーで`laravel.OnFinishFor`を再び呼び出すと、以前の保留中のコールバックがその場で置き換えられます。比較可能なGoの値なら何でもキーとして使えるので、パッケージは他の呼び出し元と衝突しないように非公開の構造体型を使えます。

<a name="when-a-request-ends"></a>
## リクエストが終了するとき

リクエストのコンテキストはもう1つ、リクエストの処理がまだ誰かに必要とされているかどうかを運びます。Laravelは、訪問者が離れたとき（たとえばページを閉じたとき）、ルートの[タイムアウト](routing.md#timeouts)を過ぎたとき、サーバが[シャットダウン中](lifecycle.md#shutting-down)でリクエストが期限の時点でもまだ実行中のとき、そしてLaravelがレスポンスを送信し終えたときに、コンテキストをキャンセルします。タイムアウトまたはシャットダウンの場合、Laravelは訪問者に`503`で応答します。

Goは実行中の関数を外から止められないので、コンテキストをキャンセルしてもハンドラは終わりません。代わりに、コンテキストを監視している処理が終わります。`r`を受け取ったクエリはすぐにエラーを返し、ハンドラはそのエラーで失敗し、Laravelはハンドラが何も悪いことをしていないので報告せずに応答します。したがって、すべてのクエリとHTTP呼び出しに`r`を渡すハンドラは、タイムアウトとシャットダウンを処理するための他のコードを必要としません。

クエリや呼び出しを待たずに計算だけを行うループは、キャンセルに気づきません。ループの実行が長引く場合は、各回で自分でコンテキストを確認してください。

```go
for _, row := range rows {
	if err := r.Err(); err != nil {
		return web.Fail(err)
	}

	total += score(row)
}
```

<a name="running-work-after-the-response"></a>
## レスポンス後に作業を実行する

ダウンロードで送信した一時ファイルの削除など、レスポンスの送信が終わるまで待たなければならないクリーンアップがあります。クリーンアップは`r.AfterResponse`で登録してください。Laravelはレスポンスがフラッシュされた時点で、リクエストが成功したか失敗したかに関係なくそれを実行します。

```go
package reports

import (
	"os"

	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	path, err := build(r, r.PathValue("report"))
	if err != nil {
		return web.Fail(err)
	}

	r.AfterResponse(func() { os.Remove(path) })

	return web.Download(path, "report.pdf")
}
```

ここで`build`は、レポートを書き出してそのパスを返すあなた自身の関数を表します。`AfterResponse`の関数が実行される時点でリクエストのコンテキストは終了しており、それらが返るまで接続は占有されたままなので、`AfterResponse`はこのような素早いクリーンアップに使い、それより遅い処理は[バックグラウンド処理](#background-work)として実行してください。

<a name="background-work"></a>
## バックグラウンド処理

`go`で起動したゴルーチンは、渡したコンテキストだけを受け取ります。`r`を渡した場合、レスポンスが送信された時点でリクエストのコンテキストが終了しているので、ゴルーチンのクエリはすぐに失敗します。また、ゴルーチン内のパニックはアプリケーション全体を終了させます。注文が発送されたことをWebhookに通知するなど、レスポンスを遅らせる必要のない処理を実行するには、代わりに`r.Background`で開始してください。ハンドラはそれを待たずに返ります。

```go
package orders

import (
	"context"

	"go.laravel.com/web"

	"app/store"
	"app/webhooks"
)

func Ship(r *web.Request) *web.Response {
	order, err := store.ShipOrder(r, r.PathValue("order"))
	if err != nil {
		return web.Fail(err)
	}

	r.Background(func(ctx context.Context) error {
		return webhooks.OrderShipped(ctx, order.ID)
	})

	return web.Back()
}
```

ここで`app/store`と`app/webhooks`はあなた自身のコードを表します。処理の`ctx`はアプリケーションと、[追加](#adding-to-the-context)した値を運び、リクエストの`Once`の結果を共有しますが、レスポンスが送信されても終了しないので、処理には`r`ではなくその`ctx`を渡してください。[トランザクション](database.md#transactions)内で処理を開始した場合、処理はトランザクションがコミットされたときに開始され、ロールバックされると破棄されます。ここでハンドラが`order`を読み込んでいるように、処理を開始する前にリクエストから必要なものを読み込んでください。Laravelはハンドラが返るとリクエストのボディを閉じ、アップロードされたファイルを削除するからです。

処理がエラーを返すかパニックすると、Laravelはハンドラのエラーと同じようにそれを[報告](errors.md#reporting-errors)します。サーバが[シャットダウン](lifecycle.md#shutting-down)するときは、`SERVER_SHUTDOWN_TIMEOUT`までバックグラウンド処理を待ちます。テストでは、リクエストは開始したバックグラウンド処理が終わって初めて返るので、アサーションはその処理が行ったことを確認できます。

リクエストではなく`ctx`を持つコード（[コマンド](console.md#background-work)、ジョブ、スケジュールされたタスク）は、`laravel.Background`でバックグラウンド処理を開始します。コマンドはプロセスが終了する前に、開始したバックグラウンド処理を待ちます。

```go
laravel.Background(ctx, func(ctx context.Context) error {
	return webhooks.PostPublished(ctx, post.ID)
})
```

同じハンドラ内で後から処理の結果が必要な場合や、複数の操作を同時に実行したい場合は、[並行性とタスクガイド](tasks.md)を参照してください。

> [!WARNING]
> バックグラウンド処理は[キュー](queues.md)ではありません。失敗しても再試行するものはなく、クラッシュやシャットダウンタイムアウトを超えるデプロイが起きると失われます。カードの請求や領収書の送信など、必ず実行しなければならない処理には、代わりにキューに入ったジョブをディスパッチしてください。
