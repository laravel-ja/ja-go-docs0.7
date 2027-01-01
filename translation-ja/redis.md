# Redis

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [クラスタ](#clusters)
- [コマンドの実行](#running-commands)
    - [接続の選択](#choosing-a-connection)
    - [その他のコマンドと戻り値](#other-commands-and-return-types)
- [パイプラインとトランザクション](#pipelines-and-transactions)
    - [Luaスクリプト](#lua-scripts)
- [Pub／Sub](#pubsub)
- [ブロッキングコマンド](#blocking-commands)
- [失われた接続](#lost-connections)
- [実行時の接続追加](#adding-connections-at-runtime)

<a name="introduction"></a>
## イントロダクション

[Redis](https://redis.io)は、文字列、ハッシュ、リスト、セット、ソート済みセットをサポートするオープンソースのインメモリキー／値ストアであり、複数のアプリケーションサーバにまたがる共有カウンタ、リーダーボード、分散ロックに最適です。Laravelは、[データベース接続](database.md)と同様に設定された名前付きRedis接続を提供し、各接続に[go-redis](https://redis.uptrace.dev)クライアントを提供します。

クライアントはすべてのRedisコマンド、パイプライン、スクリプト、サブスクリプションを実行します。同じ接続により、[キャッシュ](cache.md#the-redis-store)、[セッション](session.md#redis-sessions)、[キュー](queues.md#redis)もデータをRedisに保存できます。

<a name="configuration"></a>
## 設定

アプリケーションのRedis設定は`cfg.Redis.Connections`にあり、[Laravel Cloud](https://laravel.com/cloud)上のマネージドLaravel Valkeyを含むValkeyでも動作します。新しいアプリケーションには、ほとんどのコードが使う`default`と、キャッシュストアが使う`cache`の2つの接続があります。どちらも同じ環境変数を読み取り、ローカルのRedisサーバ向けのデフォルトが事前に設定されています。

| 接続 | URL | デフォルトのデータベース |
| --- | --- | --- |
| `default` | `REDIS_URL`、または`redis://127.0.0.1:6379` | `REDIS_DB`、または0 |
| `cache` | `REDIS_URL`、または`redis://127.0.0.1:6379` | `REDIS_CACHE_DB`、または1 |

キャッシュは独自のデータベースを使用するため、キャッシュをクリアしてもアプリケーションのデータは消えません。代わりに、URLに含まれるデータベース（`redis://redis.internal:6379/2`の`2`など）は両方の接続に適用されるので、両方で1つのデータベースを共有したい場合を除いてURLには含めないでください。

URLには、スキーム、ホスト、および認証情報も含まれます。`redis://`はTCPで接続し、`rediss://`はTLSで、`unix:///run/redis.sock`はUnixソケットで接続します。

```ini
REDIS_URL=rediss://app:secret@redis.internal:6380
```

URLで意味を持つ文字（`@`、`:`、`/`、`#`など）はパーセントエンコードしてください。たとえば、パスワード`p@ss`は`p%40ss`になります。

`default`と`cache`以外にRedis接続を追加する必要がある場合は、`bootstrap/app.go`のオプションの[`Configure`関数](configuration.md#changing-laravels-configuration)で`cfg.Redis.Connections`に追加します。次のコードは、データベース2に`reports`接続を追加します。

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["reports"] = config.RedisConnection{
		URL: env.String("REDIS_REPORTS_URL", "redis://reports.internal:6379"),
		DB:  2,
	}
}
```

デフォルトでは、接続は5秒の接続タイムアウトと5秒の応答タイムアウトを使用します。どちらもURLのクエリで上書きできます。たとえば`?read_timeout=10s`と指定します。クエリには、`pool_size=20`のようなクライアントの他のオプションも指定できます。

> [!WARNING]
> `queues:{default}`のようなキューのキーや、自分で保存するキーにはアプリケーションの接頭辞が付きません。本番環境とステージング環境が1つのRedisサーバを共有する場合は、`REDIS_DB`と`REDIS_CACHE_DB`でそれぞれに独自のデータベースを割り当ててください。そうしないと、一方の環境のキューワーカがもう一方の環境のジョブを実行してしまいます。

<a name="clusters"></a>
### クラスタ

アプリケーションが[Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)を使用する場合は、接続の`URL`の代わりに`Cluster`フィールドへ1つ以上のシードノードを列挙すると、クライアントが残りのトポロジを自動的に検出します。

```go
cfg.Redis.Connections["sessions"] = config.RedisConnection{
	Cluster: []string{"redis://10.0.0.1:6379", "redis://10.0.0.2:6379"},
}
```

最初のノードの認証情報とクエリがすべてのノードに適用されます。Redis Clusterはデータベース0のみをサポートするため、`DB`を設定するクラスタ接続は失敗します。複数キーのコマンドとトランザクションは、関係するすべてのキーが同じハッシュスロットに存在する必要があるため、`{user:42}:name`や`{user:42}:email`のようなハッシュタグで関連するキーをまとめてください。

<a name="running-commands"></a>
## コマンドの実行

コンテキストを渡して`redis.From`を呼び出すと、すべてのRedisコマンドに対応するメソッドを持つデフォルト接続のクライアントが取得できます。ハンドラでは、リクエストをコンテキストとして渡します。各メソッドもコンテキストを受け取り、`Result`メソッドが応答を待つコマンドを返します。たとえば、このハンドラは投稿の閲覧カウンタをインクリメントし、更新後の件数を返します。

```go
package posts

import (
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

func View(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	views, err := redis.From(r).Incr(r, fmt.Sprintf("post:%d:views", id)).Result()
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(views)
}
```

リクエスト外では、[コンソールコマンド](console.md)や[ジョブ](queues.md)などで、`Run`または`Handle`メソッドが受け取る`ctx`を代わりに渡します。

各コマンドの応答には、`Get`なら`string`、`LRange`なら`[]string`、`Incr`なら`int64`、`HGetAll`なら`map[string]string`といったGoの型があります。存在しないリストやハッシュを検索すると空のコレクションが返りますが、存在しないキーに対する`Get`はエラー`redis.Nil`を返すため、キーが存在しないことが予想される場合はそれを確認してください。

```go
name, err := redis.From(r).Get(r, "user:42:name").Result()
if errors.Is(err, redis.Nil) {
	name = "Guest"
} else if err != nil {
	return web.Fail(err)
}
```

キーを自動的に期限切れにするには、`Set(r, "report:42", data, 10*time.Minute)`のように`Set`へ寿命を渡すか、`Expire`を呼び出します。`Set`に`0`を渡すと、キーを削除するまで保持します。

Redisの値は文字列として保存されるため、構造化された値を保存するときは自分でエンコードしてください。たとえば、これらのハンドラはユーザーの設定をJSONとして保存し、取得します。

```go
package preferences

import (
	"encoding/json/v2"
	"errors"
	"fmt"

	"go.laravel.com/redis"
	"go.laravel.com/web"
)

type Preferences struct {
	Theme string `json:"theme"`
}

func Update(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	preferences, err := r.Bind[Preferences]()
	if err != nil {
		return web.Fail(err)
	}

	data, err := json.Marshal(preferences)
	if err != nil {
		return web.Fail(err)
	}

	key := fmt.Sprintf("user:%d:preferences", id)
	if err := redis.From(r).Set(r, key, data, 0).Err(); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	data, err := redis.From(r).Get(r, fmt.Sprintf("user:%d:preferences", id)).Bytes()
	if errors.Is(err, redis.Nil) {
		return web.JSON(Preferences{Theme: "light"})
	} else if err != nil {
		return web.Fail(err)
	}

	var preferences Preferences
	if err := json.Unmarshal(data, &preferences); err != nil {
		return web.Fail(err)
	}

	return web.JSON(preferences)
}
```

値を自分でエンコードしたくない場合は、値をエンコードしてくれる[キャッシュ](cache.md)に保存してください。

<a name="choosing-a-connection"></a>
### 接続の選択

デフォルト接続にアクセスするには`redis.From`を呼び出し、設定済みの別の接続にアクセスするには名前を指定して`redis.Connection`を呼び出します。

```go
reports := redis.Connection(r, "reports")

if err := reports.HSet(r, "report:42", "status", "done").Err(); err != nil {
	return web.Fail(err)
}
if err := reports.Expire(r, "report:42", time.Hour).Err(); err != nil {
	return web.Fail(err)
}
```

同じ名前で呼び出すたびに同じクライアントが返り、このクライアントはすべてのリクエストが共有する接続のプールを保持します。そのため、クライアントを構造体に保存するのではなく必要な場所で取得し、閉じないでください。`redis.Connection`は、`cfg.Redis.Connections`に存在しない名前に対してパニックします。Laravelは最初のコマンドを実行するまでRedisへの接続を待つため、コマンドが実際に実行されるまで接続エラーは表示されません。

<a name="other-commands-and-return-types"></a>
### その他のコマンドと戻り値

応答を生のバイト列や数値など別の型にデコードするには、`Result`の代わりに`Bytes`、`Int`、`Bool`といったメソッドを呼び出します。

```go
avatar, err := redis.From(r).Get(r, "avatar:42").Bytes()
```

クライアントにメソッドがないコマンドについては、コマンドとその引数を`Do`に渡し、`Text`、`Int64`、`Slice`などのメソッドで応答を読み取ります。

```go
info, err := redis.From(r).Do(r, "CLIENT", "INFO").Text()
```

<a name="pipelines-and-transactions"></a>
## パイプラインとトランザクション

多数のコマンドを一度にRedisへ送る必要がある場合は、各コマンドを個別に待つのではなく、`Pipelined`を使って1回のラウンドトリップにまとめます。Redisはパイプライン化されたコマンドを順番に実行しますが、他のクライアントからのコマンドがその間に割り込む可能性があります。

パイプラインの関数は、Laravelの`redis`パッケージから再エクスポートされた`redis.Pipeliner`を受け取るため、追加のインポートは不要です。たとえば、このコンソールコマンドの`Run`メソッドは1000件の投稿の閲覧カウンタをリセットします。

```go
func (*ResetViews) Run(ctx context.Context, c *console.Console) error {
	_, err := redis.From(ctx).Pipelined(ctx, func(pipe redis.Pipeliner) error {
		for id := 1; id <= 1000; id++ {
			pipe.Set(ctx, fmt.Sprintf("post:%d:views", id), 0, 0)
		}

		return nil
	})

	return err
}
```

コマンドを他のクライアントに割り込まれずにアトミックに実行する必要がある場合は、代わりに`TxPipelined`を使用します。すべてのコマンドを単一の`MULTI` / `EXEC`ブロックで送信し、`TxPipelined`が返ると各コマンドはそれぞれの応答を保持します。

```go
var userVisits, totalVisits *redis.IntCmd

_, err := redis.From(r).TxPipelined(r, func(tx redis.Pipeliner) error {
	userVisits = tx.Incr(r, "user_visits")
	totalVisits = tx.Incr(r, "total_visits")

	return nil
})
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]int64{"user": userVisits.Val(), "total": totalVisits.Val()})
```

Redisはブロック全体を受け取った後にトランザクション内のすべてのコマンドをまとめて実行するため、1つのコマンドが同じトランザクション内の先行コマンドの結果を参照することはできません。中間の値に基づく条件分岐が必要な場合はLuaスクリプトを使用してください。

<a name="lua-scripts"></a>
### Luaスクリプト

LuaスクリプトはRedisサーバ上でアトミックに実行され、値を読み取って結果に応じて分岐できます。スクリプトは`redis.NewScript`で一度定義し、その`Run`メソッドにクライアント、キー名（Luaでは`KEYS`として公開されます）、および追加の引数（`ARGV`として公開されます）を渡します。たとえば、このスクリプトは1つのカウンタをインクリメントし、最初のカウンタが5を超えると2つ目のカウンタもインクリメントします。

```go
var countVisit = redis.NewScript(`
local counter = redis.call("incr", KEYS[1])

if counter > 5 then
	redis.call("incr", KEYS[2])
end

return counter
`)

counter, err := countVisit.Run(r, redis.From(r), []string{"first-counter", "second-counter"}).Int64()
```

Redisスクリプトの書き方について詳しくは、[Redis Luaスクリプトのドキュメント](https://redis.io/docs/latest/develop/programmability/eval-intro/)を参照してください。

<a name="pubsub"></a>
## Pub / Sub

Redis Pub / Subを使うと、1つのプロセスが任意の数の待ち受けプロセスへメッセージをブロードキャストできます。たとえば、ハンドラは注文が出荷されたときにイベントをパブリッシュでき、`orders`チャンネルをサブスクライブしているすべてのプロセスがそれを受け取ります。`Publish`は文字列またはバイト列を送信するため、構造体は先にJSONとしてエンコードしてください。

```go
type OrderShipped struct {
	ID int64 `json:"id"`
}

message, err := json.Marshal(OrderShipped{ID: 42})
if err != nil {
	return web.Fail(err)
}

if err := redis.From(r).Publish(r, "orders", message).Err(); err != nil {
	return web.Fail(err)
}
```

`Subscribe`を呼び出すと専用の接続が開かれ、受信メッセージをGoのチャンネルで配信します。サブスクライバは停止されるまで待ち受けるため、Ctrl+Cを押すとコンテキストが終了する[コンソールコマンド](console.md)内で実行してください。

```go
func (*WatchOrders) Run(ctx context.Context, c *console.Console) error {
	subscription := redis.From(ctx).Subscribe(ctx, "orders")
	defer subscription.Close()

	messages := subscription.Channel()
	for {
		select {
		case <-ctx.Done():
			return nil
		case message := <-messages:
			var order OrderShipped
			if err := json.Unmarshal([]byte(message.Payload), &order); err != nil {
				return err
			}

			// 出荷された注文を処理する
		}
	}
}
```

各メッセージには次のフィールドがあります。

| フィールド | 内容 |
| --- | --- |
| `Channel` | メッセージがパブリッシュされたチャンネル |
| `Pattern` | パターンサブスクリプションで一致したパターン、または空文字列 |
| `Payload` | パブリッシュされたままのメッセージ（文字列） |

`Subscribe(ctx, "orders", "refunds")`のように複数の名前を渡して複数のチャンネルを一度にサブスクライブすることも、`PSubscribe(ctx, "users.*")`を呼び出してグロブパターンに一致するすべてのチャンネルをサブスクライブすることもできます。サブスクリプションを閉じると、アンサブスクライブして接続も閉じます。

サブスクリプションが接続を失うと、クライアントが自動的に再接続します。Redisはサブスクライバが切断されている間メッセージをバッファリングしないため、再接続中にパブリッシュされたメッセージは失われます。確実な配信が必要な場合は、代わりに[キュー](queues.md)を使用してください。

<a name="blocking-commands"></a>
## ブロッキングコマンド

`BLPOP`のようなブロッキングコマンドは、値が届くまで待機します。このコマンドは待機中にクライアントの接続プールから1つの接続を占有するため、他のリクエストはプールの他の接続でコマンドを実行し続けられます。自分で接続を開く必要はありません。

たとえば、このワーカは`uploads`リストのアイテムを最大5秒待機し、リスト名とアイテム、またはタイムアウト時は`redis.Nil`を返します。

```go
upload, err := redis.From(ctx).BLPop(ctx, 5*time.Second, "uploads").Result()
```

ブロッキングコマンドは、クライアントの応答タイムアウトを超えても、要求しただけの時間待機し、コンテキストが終了すると待機を停止します。

<a name="lost-connections"></a>
## 失われた接続

Redisが再起動またはフェイルオーバすると、クライアントは後続のコマンド用に自動で新しい接続を開きます。接続が失敗したコマンドは書き込みも含めて最大3回再試行されるため、接続が切れる前にRedisへ届いた書き込みは2回実行される可能性があります。二重カウントが問題になる場合は、`INCR`より`SET`のように繰り返し安全な書き込みを選んでください。

<a name="adding-connections-at-runtime"></a>
## 実行時の接続追加

Redis接続のURLがアプリケーションの実行時まで分からない場合（データベースから読み込まれるチーム独自のサーバなど）は、`redis.Manager`の`Add`で接続を追加または置換できます。ハンドラ、コンソールコマンド、ジョブから呼び出せます。

```go
redis.Manager(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})

keys, err := redis.Connection(ctx, "team:"+team.Slug).DBSize(ctx).Result()
```

後続の`redis.Connection`の呼び出しは新しい設定を使用します。以前に受け取ったクライアントは、アプリケーションが終了するまで古いサーバと通信し続けます。キャッシュストアとセッションストアも同様です。すでに同じ設定を持つ接続を追加すると既存のクライアントが維持されるため、必要なリクエストごとにチームの接続を追加しても、毎回新しいプールが開かれることはありません。設定が変わるとプールも新しく開かれるため、異なるサーバにはそれぞれ独自の接続名を付けてください。

追加した接続は削除されるまでメモリに残るため、チームを削除した後など動的な接続を廃止するときは、必ず`Remove`を呼び出してください。`Remove`は接続のクライアントを閉じ、そのクライアントで実行中のコマンドは失敗します。

```go
if err := redis.Manager(ctx).Remove("team:" + team.Slug); err != nil {
	return err
}
```
