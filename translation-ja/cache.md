# キャッシュ

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [データベースストア](#the-database-store)
    - [Redisストア](#the-redis-store)
    - [フェイルオーバストア](#the-failover-store)
    - [複数のストアの使用](#using-several-stores)
- [キャッシュの使用](#using-the-cache)
    - [アイテムの取得](#retrieving-items)
    - [取得と保存](#retrieve-and-store)
    - [古い値を返しつつ再検証](#stale-while-revalidate)
    - [アイテムの保存](#storing-items)
    - [カウンタ](#counters)
    - [アイテムの削除](#removing-items)
    - [読み取りのメモ化](#memoizing-reads)
- [アトミックロック](#atomic-locks)
    - [ロックの管理](#managing-locks)
    - [プロセス間でのロック管理](#managing-locks-across-processes)
    - [ロックのリフレッシュ](#refreshing-locks)
- [ログ](#logging)
- [独自のキャッシュストア](#cache-stores-of-your-own)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

アプリケーションが実行する処理の中には、数秒かかるレポートの生成や、呼び出し回数が制限されている外部 API の呼び出しなど、遅かったりコストが高かったりするものがあります。そのデータがリクエストごとに変わらない場合、しばらくキャッシュしておけるので、後続のリクエストは同じ処理を繰り返す代わりに保存された値を読み取ります。

Laravel はすべてのキャッシュストアに対して単一の API を提供するので、インメモリのストアから始めて、アプリケーションのコードを変更せずにデータベースや Redis に移行できます。たとえば、このダッシュボードのハンドラはユーザー数を最大10分に1回だけ数えます。

```go
package dashboard

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	users, err := cache.Remember(
		r,
		"users:count",
		10*time.Minute,
		func(ctx context.Context) (int, error) {
			return db.Table("users").Count(ctx)
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("%d users", users))
}
```

<a name="configuration"></a>
## 設定

`CACHE_STORE` 環境変数は、`cache` パッケージの関数が使うデフォルトストアを選択します。Laravel には組み込みのストアがいくつかあります。

| ストア | 保持する値 |
| --- | --- |
| `memory` | 各プロセスのメモリ内に、そのプロセスが実行されている間保持します。`CACHE_STORE` が設定されていないとき Laravel はこれを使います。 |
| `database` | 共有の[データベース](database.md)テーブル内に、[データベースストア](#the-database-store)で説明するように保持します。 |
| `redis` | 共有の[Redis](redis.md)サーバ上に、[Redisストア](#the-redis-store)で説明するように保持します。 |
| `failover` | 動作する複数のストアのうち最初のストア内に、[フェイルオーバストア](#the-failover-store)で説明するように保持します。 |
| `discard` | どこにも保持しません。すべての読み取りがミスになるため、キャッシュが無効になります。 |

新しいアプリケーションは `database` ストアを使うので、すべてのプロセスとサーバがキャッシュされた値、[ロック](#atomic-locks)、[レート制限](rate-limiting.md)を共有します。

```ini
CACHE_STORE=database
```

`memory` ストアは、アプリケーションが単一のサーバで動作し、キャッシュが再起動後も残る必要がない場合に適しています。

Laravel はすべてのキャッシュキーの前に `CACHE_PREFIX` を付け加えるので、ストアを共有するアプリケーション同士がお互いの値を読み取ることはありません。接頭辞のデフォルトは、アプリケーション名から作られたもの（`laravel_cache_` のような）です。

<a name="the-database-store"></a>
### データベースストア

`database` ストアは、キャッシュされた値を `cache` テーブルに、[アトミックロック](#atomic-locks)を `cache_locks` テーブルに保持します。アプリケーションの `create_cache_table` マイグレーションは `cache.CreateTables(ctx)` を使って両方のテーブルを作るので、`database` ストアを使う前にマイグレーションを実行してください。

```shell
laravel migrate
```

既存のアプリケーションにキャッシュテーブルを追加する必要がある場合は、[マイグレーション](migrations.md)の中で `cache.CreateTables(ctx)` を呼び出してください。設定済みのテーブル名（`DB_CACHE_TABLE` と `DB_CACHE_LOCK_TABLE`）を使って両方のテーブルを作ります。

デフォルトでは、`database` ストアは `DATABASE_URL` が指すデータベースを使います。`DB_CACHE_TABLE` と `DB_CACHE_LOCK_TABLE` でテーブルに別の名前を付けられます。キャッシュを別のデータベースに置くには、そのデータベースを [`cfg.Database.Connections`](database.md#defining-more-connections) に追加し、`DB_CACHE_CONNECTION` で名前を指定してください。

ロックはキャッシュされた値と同じデータベースに存在します。ロックを別のデータベースに置きたい場合は、そのデータベースも `cfg.Database.Connections` に追加し、`DB_CACHE_LOCK_CONNECTION` で名前を指定してください。

```ini
DB_CACHE_LOCK_CONNECTION=locks
```

Laravel は約1時間に1回、期限切れの行を削除するので、スケジュールされたタスクは不要です。期限切れの行をすぐに削除するには `cache:prune` を実行します。オプションのストア名を渡すと、デフォルトストアの代わりにそのストアを対象に削除できます。

```shell
laravel cache:prune
laravel cache:prune database
```

> [!NOTE]
> ストアのデータベース上で[データベーストランザクション](database.md#transactions)の内部にいると、キャッシュの書き込みはトランザクションに加わり、トランザクションが失敗するとロールバックします。キャッシュの書き込みをトランザクションから独立させるには、`DB_CACHE_CONNECTION` でキャッシュを別のデータベースに置いてください。[ロック](#atomic-locks)はトランザクションに加わらないので、ロックを取得した時点で他のリクエストにそのロックが見え、ロールバックしてもロックは解放されません。一度に1つの書き込みしか許さない SQLite では、トランザクションの外で取得したロックがトランザクションの終了を待つことになるため、ロックはトランザクションに加わります。

<a name="the-redis-store"></a>
### Redisストア

`redis` ストアは、キャッシュされた値を `cache` [Redis接続](redis.md#configuration)に保持し（`REDIS_CACHE_DB` を設定しない限りデータベース1を使います）、ロックを `default` 接続に保持します。[Laravel Cloud](https://laravel.com/cloud) のマネージド Valkey を含め、Valkey でも動作します。Redis 接続を設定したら、`.env` ファイルで `redis` ストアを選択してください。

```ini
CACHE_STORE=redis
```

値やロックを他の Redis 接続に送りたい場合は、`REDIS_CACHE_CONNECTION` と `REDIS_CACHE_LOCK_CONNECTION` で名前を指定してください。Redis は自分でキーを期限切れにするので、削除処理は不要です。

> [!WARNING]
> `redis` ストアをフラッシュすると、`cache` 接続の Redis データベース内のすべてのキーが、接頭辞に関係なく削除されます。デフォルト設定と同じように、`cache` 接続は専用の Redis データベースに置き、自分の Redis キーは別のデータベースに置いてください。

<a name="the-failover-store"></a>
### フェイルオーバストア

プライマリのキャッシュストアが利用できなくなると、キャッシュを読み書きするすべてのリクエストが一緒に失敗します。`failover` ストアは複数のストアを順番に試し、操作が失敗するたびに次のストアに移ります。`CACHE_FAILOVER_STORES` はそのストアのリストで、デフォルトは `database,memory` です。

```ini
CACHE_STORE=failover
CACHE_FAILOVER_STORES=redis,database
```

ストアが失敗し始めると Laravel は警告をログに記録します。フェイルオーバ中にストア間で値がコピーされることはなく、[アトミックロック](#atomic-locks)はフェイルオーバしません。ロックは常にリストの最初のストアを使うので、そのストアがダウンしている間はロックの取得が明確に失敗します。

<a name="using-several-stores"></a>
### 複数のストアの使用

ほとんどのアプリケーションは `CACHE_STORE` が選ぶストアだけで十分です。ときには2つ目のストアも必要になるでしょう。たとえば、レポートはデータベースに、それ以外はすべて Redis に置く場合です。`cache.Use` にストアの名前を渡すと、このページの関数ごとにメソッドを持つ `*cache.Cache` が返ります。

```go
reports := cache.Use("database")

total, err := reports.Remember(
	r,
	"reports:total",
	time.Hour,
	func(ctx context.Context) (int, error) {
		return db.Table("orders").Count(ctx)
	},
)
```

`cache.Use` は、[ストアの表](#configuration)にある任意のストア、[独自のストア](#cache-stores-of-your-own)、または[パッケージ](packages.md)が追加したストアの名前を受け取ります。存在しないストア名、またはデータベースのないアプリケーションで `database` ストアを指定すると、そのストアのメソッドを呼び出したときに、何を直すべきかを示すメッセージ付きでパニックします。

<a name="using-the-cache"></a>
## キャッシュの使用

`cache` パッケージの関数（`Get`、`Remember` など）は第一引数に `context.Context` を取り、そのコンテキストが運ぶアプリケーションのキャッシュを使います。ハンドラではリクエスト `r` を渡します。[クエジョブ](queues.md)、[イベントリスナ](events.md)、[コンソールコマンド](console.md)は受け取った `ctx` を渡すので、同じキャッシュコードがそれぞれで動作します。

リクエストより長く生きるゴルーチンの中でキャッシュを使いたい場合は、自分で `go` を使ってゴルーチンを起動するのではなく、[`r.Background`](context.md#background-work) でゴルーチンを起動し、それが関数に渡すコンテキストを使ってください。

<a name="retrieving-items"></a>
### アイテムの取得

値をブラケットに書いた型として取得するには `cache.Get` を使います。Go はキーから型を推論できないので、ブラケットは必須です。キーが存在しないか期限切れのとき、`Get` は `false` を報告します。キーに値があるかどうかは `cache.Has` で確認できます。

```go
name, ok, err := cache.Get[string](r, "user:42:name")

cached, err := cache.Has(r, "user:42:name")
```

値を取得してキャッシュから削除する処理を1回の呼び出しで行うには、`cache.Pull` を使います。たとえば、招待コードは一度だけ有効であるべきです。

```go
code, ok, err := cache.Pull[string](r, "invitation:42:code")
```

複数のキーを1回の呼び出しで取得するには、`cache.Many` を使います。値を持つキーからその値へのマップを返すので、存在しないキーはマップにも存在しません。

```go
names, err := cache.Many[string](r, "user:1:name", "user:2:name")
```

<a name="retrieve-and-store"></a>
### 取得と保存

キャッシュから値を読み取り、存在しない場合は計算したいことがよくあります。`cache.Remember` はその両方を1回の呼び出しで処理します。値があればキャッシュされた値を返し、なければ関数を呼び出して、関数が返した値を指定した期間キャッシュします。たとえば、これは公開済み投稿のタイトルを1時間キャッシュします。

```go
titles, err := cache.Remember(r, "posts:titles", time.Hour, func(ctx context.Context) ([]string, error) {
	return db.Table("posts").WhereNotNull("published_at").Pluck[string](ctx, "title")
})
```

関数がエラーを返した場合、`Remember` は何もキャッシュせずにそのエラーを返します。

複数のリクエストが同時にキャッシュをミスした場合、それぞれが関数を呼び出します。処理を同時に1回だけ実行すべき場合は、[アトミックロック](#atomic-locks)で調整してください。

<a name="stale-while-revalidate"></a>
### 古い値を返しつつ再検証

`Remember` では、期限切れの値を見つけた最初のリクエストは、関数が値を再計算する間待たなければなりません。遅いクエリや API 呼び出しの場合は、`cache.Flexible` が古い値をすぐに返し、バックグラウンドで値を更新することで、その待ちを避けます。値が新鮮なままである時間、次に Laravel が値を合計でどれだけ提供してよいかを渡します。

```go
posts, err := cache.Flexible(
	r,
	"posts:count",
	5*time.Minute,
	10*time.Minute,
	func(ctx context.Context) (int, error) {
		return db.Table("posts").Count(ctx)
	},
)
```

最初の5分間は、`Flexible` はキャッシュされた値を直接返します。5分から10分の間は、古い値をすぐに返し、新しいゴルーチンで関数を呼び出して値を置き換えるので、リクエストは待ちません。10分を過ぎると値は期限切れになり、次のリクエストは `Remember` と同じように、`Flexible` が返る前に関数を呼び出します。

バックグラウンドの呼び出しはレスポンスを送信した後に終了することがあるため、リクエストの終了ではキャンセルされないコンテキストを受け取ります。関数内の処理には、リクエストではなくその `ctx` を使ってください。バックグラウンドの呼び出しが失敗した場合、Laravel はエラーをログに記録し、古い値を返し続けます。

<a name="storing-items"></a>
### アイテムの保存

指定した存続期間で値を保存するには `cache.Put` を使います。キャッシュされた値にはすべて存続期間が必要なので、めったに変わらない値にはより長い期間を与えてください。

```go
err := cache.Put(r, "user:42:name", "Taylor", 10*time.Minute)

err = cache.Put(r, "settings", map[string]string{"theme": "dark"}, 24*time.Hour)
```

値は JSON として保存されるので、`encoding/json` がエンコードできるものであれば何でも保存でき、デコードできる任意の型として読み戻せます。`Get` が要求した型としてデコードできない値を見つけた場合、`false` ではなくエラーを返します。これに対し、`Remember` と `Flexible` はそのような値を存在しないものとして扱い再計算するので、構造体のフィールドを変更するデプロイ後も動作し続けます。

キーにまだ値がない場合にだけ値を保存するには `cache.Add` を使います。Laravel は確認と書き込みを1ステップで行い、`Add` は値を保存したなら `true`、別のリクエストが先に保存したなら `false` を報告します。

```go
started, err := cache.Add(r, "report:monthly:started", true, 10*time.Minute)
if err != nil {
	return web.Fail(err)
}
if started {
	// このリクエストがレポートを生成する
}
```

複数のキーと値を共有の存続期間で保存するには `cache.PutMany`、値を書き換えずに既存のキーに新しい存続期間を与えるには `cache.Touch` を使います。`Touch` は、そのキーに触れる値があったかどうかを報告します。

```go
err := cache.PutMany(r, map[string]any{
	"user:1:name": "Taylor",
	"user:2:name": "Abigail",
}, 10*time.Minute)

touched, err := cache.Touch(r, "report:monthly", 30*time.Minute)
```

<a name="counters"></a>
### カウンタ

整数カウンタを増やして新しい値を返すには `cache.IncrementOrAdd` を使います。カウンタがまだ存在しない場合、`IncrementOrAdd` は指定した量と存続期間で作成します。たとえば、これは1分間のウィンドウ内でのクライアントのリクエスト数を数えます。

```go
hits, err := cache.IncrementOrAdd(r, "hits:"+r.IP(), 1, time.Minute)
```

`cache.Increment` は既存のカウンタを存続期間を変えずに調整し、キーが存在しない場合は `false` を報告します。カウンタを減らすには負の量を渡します。

```go
visits, ok, err := cache.Increment(r, "visits", 1)

remaining, ok, err := cache.Increment(r, "credits", -1)
```

<a name="removing-items"></a>
### アイテムの削除

単一のキーを削除するには `cache.Forget`、ストア内のすべての値を消去するには `cache.Flush` を使います。

```go
err := cache.Forget(r, "user:42:name")

err = cache.Flush(r)
```

`cache:clear` コマンドを使って、デフォルトストア、または名前で指定したストアをフラッシュすることもできます。

```shell
laravel cache:clear
laravel cache:clear database
```

実行中の各プロセスは自分専用の `memory` ストアを持つので、`cache:clear` は実行中の Web サーバの `memory` ストアをクリアできません。`memory` ストアをクリアするには代わりにサーバを再起動してください。

> [!WARNING]
> フラッシュは `CACHE_PREFIX` を無視します。`database` ストアをフラッシュするとキャッシュテーブル全体が空になり、そのテーブルを共有する他のアプリケーションが書き込んだ値も含まれます。

<a name="memoizing-reads"></a>
### 読み取りのメモ化

単一のリクエストが同じキャッシュキーを何度も読み取る場合（たとえば、ミドルウェア、レイアウト、ハンドラがそれぞれ必要とする設定値）、`cache.Memo` はストアへの余分なラウンドトリップを避けます。デフォルトストアをメモ付きで返し、メモは読み取った各値を現在のリクエストの残り時間だけメモリに保持します。

```go
settings := cache.Memo()

theme, ok, err := settings.Get[string](r, "settings:theme") // ストアを読み込む
theme, ok, err = settings.Get[string](r, "settings:theme")  // メモリから返す
```

1つのリクエスト内のすべての `cache.Memo()` は同じメモを共有するので、ミドルウェアとハンドラは合わせて1回だけストアを読みます。別のストアをメモ化するには、そのストアで `Memo` を呼びます：`cache.Use("database").Memo()`。キーを書き込むか忘れるとそのメモ化された値が消えるので、リクエストは常に自分の書き込みを見ます。

<a name="atomic-locks"></a>
## アトミックロック

アトミックロックを使うと、複数のユーザーが同時にリクエストする高コストなレポート生成のように、クリティカルセクションを一度に1つのプロセスだけが実行するように処理を調整できます。`database` と `redis` ストアのロックはすべてのプロセスとサーバで共有されます。`memory` ストアのロックは単一のプロセス内でしか調整できず、`discard` ストアはロックを強制しません。

<a name="managing-locks"></a>
### ロックの管理

ロック名と、ロックを保持する最長の時間を指定して `cache.Lock` を呼びます。`Run` はロックの取得を試み、成功すれば関数を実行し、関数が返るかパニックしたときにロックを自動的に解放します。この例では、レポートの生成中に届いたリクエストは、レポートをもう一度生成する代わりにメッセージを受け取ります。

```go
package reports

import (
	"context"
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/web"
)

func Generate(r *web.Request) *web.Response {
	lock := cache.Lock("reports", 10*time.Second)

	acquired, err := lock.Run(r, func(ctx context.Context) error {
		// レポートを生成する
		return nil
	})
	if err != nil {
		return web.Fail(err)
	}
	if !acquired {
		return web.Text("The report is already being generated.")
	}

	return web.Text("Report generated.")
}
```

ロックが利用できない場合、`BlockRun` で待つことができます。待つ時間と実行する関数を渡します。時間切れになる前にロックを取得できなかった場合、`BlockRun` は `*cache.LockTimeoutError` を返し、これを `web.Fail` に渡すと Laravel は `423 Locked` レスポンスとしてレンダします。

```go
lock := cache.Lock("reports", 10*time.Second)
err := lock.BlockRun(r, 5*time.Second, func(ctx context.Context) error {
	// 最大5秒待ってロックを取得する
	return nil
})
if err != nil {
	return web.Fail(err)
}
```

ロックの取得と解放を自分で管理する場合、たとえば[ロックをリフレッシュする](#refreshing-locks)ときや別のプロセスでロックを解放するときは、`Acquire` または `Block` を `defer lock.Release(r)` と組で呼びます。

タイムアウトを自分で処理する場合（たとえば、後で再試行するようユーザーに求めるなど）は、`errors.AsType` でエラーを確認します。

```go
if _, ok := errors.AsType[*cache.LockTimeoutError](err); ok {
	// ロックを取得できない
}
```

ロックで[データベーストランザクション](database.md#transactions)を保護する場合は、トランザクションを開始する前にロックを取得してください。そうすればロックはトランザクションがコミットした後にだけ解放されます。

> [!WARNING]
> `Acquire` や `Block` で手作業でロックを取得する場合は、取得したすべてのロックを `Release` で解放してください（または自動で解放する `Run` と `BlockRun` を優先してください）。解放しないロックは時間切れになるまで保持されるので、ロックが保護する処理より長い時間を選ぶか、処理が進むにつれてロックを[リフレッシュ](#refreshing-locks)してください。

<a name="managing-locks-across-processes"></a>
### プロセス間でのロック管理

あるプロセスでロックを取得し、別のプロセスで解放する必要があることがあります。たとえば、ハンドラでロックを取得し、[クエジョブ](queues.md)の完了時に解放する場合です。`Owner` はロックの所有者を識別するトークンを返すので、そのトークンをジョブに渡します。

```go
package podcasts

import (
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
)

func Process(r *web.Request) *web.Response {
	podcastID, err := r.PathInt("podcast")
	if err != nil {
		return web.Fail(err)
	}

	lock := cache.Lock("processing", 2*time.Minute)

	acquired, err := lock.Acquire(r)
	if err != nil {
		return web.Fail(err)
	}
	if acquired {
		job := jobs.ProcessPodcast{PodcastID: podcastID, Owner: lock.Owner()}

		if _, err := queue.Dispatch(r, job); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

ジョブの中では、`cache.RestoreLock` と所有者トークンでロックを復元し、解放します。

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/cache"
)

type ProcessPodcast struct {
	PodcastID int64
	Owner     string
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	// ポッドキャストを処理する

	_, err := cache.RestoreLock("processing", j.Owner).Release(ctx)

	return err
}
```

現在の所有者に関係なくロックを解放するには、`ForceReleaseLock` を呼びます。

```go
err := cache.ForceReleaseLock(r, "processing")
```

<a name="refreshing-locks"></a>
### ロックのリフレッシュ

長時間かかる処理では、最初に長い時間を見積もるのではなく、短いロックを取得して処理が進むにつれて延長します。`Refresh` はロックを元の存続期間で現在から延長し、別の所有者がロックを保持している場合は `false` を報告します。

```go
lock := cache.Lock("yearly-reports", time.Minute)

acquired, err := lock.Acquire(r)
if err != nil {
	return web.Fail(err)
}
if !acquired {
	return web.Text("The reports are already being generated.")
}
defer lock.Release(r)

for month := 1; month <= 12; month++ {
	refreshed, err := lock.Refresh(r)
	if err != nil {
		return web.Fail(err)
	}
	if !refreshed {
		return web.Text("Another process took over the reports.")
	}

	// 月のレポートを生成する
}
```

ロックが期限切れになり、その間に誰も取得していなければ、`Refresh` は再びロックを取得して `true` を報告します。ロックが空いていた間に別のプロセスが処理の一部を行った可能性があるので、各ステップの後ではなく前にリフレッシュしてください。

復元されたロックは元の存続期間を知らないので、代わりに `RefreshFor` で延長します（`RefreshFor(ctx, 2*time.Minute)`）。

<a name="logging"></a>
## ログ

キャッシュは、読み取り、書き込み、削除したすべてのキーについて `debug` の[ログ](logging.md)行を書きます。各行にはストア名と `CACHE_PREFIX` を含まないキーが含まれ、キャッシュされた値は含まれません。リクエスト中に書かれた行にはリクエストの ID が付くので、あるリクエストが読んだすべてのキーを見つけられます。これらの行を表示するには、ログレベルを `debug` に設定します。

```ini
LOG_LEVEL=debug
```

| メッセージ | 書き込まれるとき |
| --- | --- |
| `cache hit` | 読み取りで値が見つかる。 |
| `cache missed` | 読み取りで値が見つからない。 |
| `cache written` | 値が保存される、またはカウンタが変化する。 |
| `cache forgotten` | キーが削除される。 |
| `cache flushed` | ストアがフラッシュされる。 |

<a name="cache-stores-of-your-own"></a>
## 独自のキャッシュストア

組み込みのストアがないバックエンド（Memcached など）にキャッシュされた値を保存するには、`cache.Store` インターフェイスを実装します。ストアはキーごとにバイト列を保持するだけでよく、JSON エンコーディング、キーの接頭辞、存続期間、ログは Laravel が代わりに処理します。

```go
type Store interface {
	Get(ctx context.Context, key string) ([]byte, error)
	Put(ctx context.Context, key string, value []byte, ttl time.Duration) error
	CompareAndSwap(ctx context.Context, key string, old, value []byte, ttl time.Duration) (bool, error)
	Increment(ctx context.Context, key string, by int64) (int64, bool, error)
	Forget(ctx context.Context, key string) error
	Flush(ctx context.Context) error
	AcquireLock(ctx context.Context, name, owner string, ttl time.Duration) (bool, error)
	ReleaseLock(ctx context.Context, name, owner string) (bool, error)
	LockOwner(ctx context.Context, name string) (string, error)
}
```

各メソッドのドックコメントが、そのメソッドがしなければならないことを説明しています。`Add` と[レート制限](rate-limiting.md)が依存するため、`CompareAndSwap` は確認と書き込みを1ステップで行わなければなりません。バックエンドが複数のキーを1回のラウンドトリップで読み書きできる場合、`cache.ManyStore` の `GetMany` と `PutMany` メソッドも実装できます。そうすると `cache.Many` と `cache.PutMany` がそれらを使います。バックエンドが期限切れの値を誰かが削除するまで保持する場合は、`cache.PruningStore` の `Prune` メソッドを実装してください。`cache:prune` がそれを呼び出します。

ストアは `bootstrap/app.go` の `Register` オプションで名前を付けて登録します。この例では、`stores` は Memcached ストアを保持する独自のパッケージです。

```go
return laravel.Options{
	// …

	Register: func(app *laravel.Registrar) error {
		app.CacheStore("memcached", stores.NewMemcachedStore(
			app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		))

		return nil
	},
}
```

[パッケージ](packages.md#what-a-package-can-add)は、その `Register` メソッドの中で `app.CacheStore` を使って同じようにストアを登録します。次に、`.env` ファイルでそのストアを選択します。

```ini
CACHE_STORE=memcached
```

その名前は、`cache.Use("memcached")` や `CACHE_FAILOVER_STORES=memcached,memory` を含め、ストア名を使える他のすべての場所で使えます。`redis` のような組み込みストアの名前を持つストアは、組み込みストアを置き換えます。

<a name="testing"></a>
## テスト

テストは、[テストの設定](testing.md#configuring-your-tests)で説明するように `memory` ストアを使います。各テストは独自のアプリケーションで実行され、空のキャッシュから始まります。`client.Context()` はテストのアプリケーションを運ぶので、テストの中で `cache` パッケージのどの関数にも渡せます。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/cache"

	"app/tests"
)

func TestReportsAreCached(t *testing.T) {
	client := tests.New(t)

	client.Get("/reports/monthly").AssertOK()

	cached, err := cache.Has(client.Context(), "report:monthly")
	if err != nil || !cached {
		t.Errorf("the monthly report isn't cached (%v)", err)
	}
}
```

キャッシュされた値はアプリケーションの時計で期限切れになるので、待つ代わりに[タイムトラベル](testing.md#time-travel)（`client.Travel(2 * time.Hour)`）を使って、値が期限切れになった後に何が起こるかをテストできます。
