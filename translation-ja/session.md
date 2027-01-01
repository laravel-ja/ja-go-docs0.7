# セッション

- [イントロダクション](#introduction)
    - [設定](#configuration)
    - [データベースのセッションテーブル](#the-database-session-table)
    - [Redisセッション](#redis-sessions)
- [セッションの操作](#interacting-with-the-session)
    - [データの取得](#retrieving-data)
    - [データの保存](#storing-data)
    - [フラッシュデータ](#flash-data)
    - [データの削除](#deleting-data)
    - [セッションIDの再生成](#regenerating-the-session-id)
- [独自のセッションストア](#session-stores-of-your-own)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

HTTPはステートレスであるため、セッションは複数のリクエストにわたってユーザーに関する情報を保存する手段を提供します。たとえば、セッションはログインしているユーザーを追跡し、ユーザーが選択したカラーテーマを保存し、リダイレクトをまたいでステータスメッセージを引き継ぎます。

Laravelの`StartSession`ミドルウェアは各リクエストの開始時にセッションを読み込み、レスポンスの送信時に保存します。`web`[ミドルウェアグループ](middleware.md#middleware-groups)には`StartSession`が含まれているため、`routes/web.go`のすべてのルートは自動的にセッションにアクセスできます。`routes/api.go`のルートはデフォルトでステートレスです。

<a name="configuration"></a>
### 設定

`SESSION_DRIVER`環境変数は、Laravelがセッションデータを保存する場所を設定します。新しいアプリケーションは`database`ドライバを使用します。これは、すべてのサーバが同じセッションを共有し、セッションがデプロイをまたいで存続するため、ほとんどのアプリケーションに適した選択です。

Laravelにはいくつかの組み込みのセッションドライバが含まれています。

- `database`はセッションをデータベース内の[テーブル](#the-database-session-table)に保存します。
- `redis`はセッションを[Redis / Valkey](#redis-sessions)に保存します。
- `file`はセッションをディスク上の`storage/framework/sessions`に保存します。
- `cookie`はセッションを暗号化されたクッキーに保存し、サーバ側のストレージを必要としません。`SESSION_DRIVER`が設定されていない場合のデフォルトです。
- `memory`はセッションをメモリに保存し、サーバの再起動時にクリアするため、テストに最適です。

セッションは`SESSION_LIFETIME`分間操作がないと期限切れになります（デフォルトは120分）。`cookie`ドライバは常にセッションデータを暗号化します。他のドライバが保存するセッションデータも暗号化するには、`SESSION_ENCRYPT=true`を設定します。

```ini
SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
```

これらの環境変数を使用してセッションクッキー自体をカスタマイズできますが、デフォルト値はほとんどのアプリケーションで問題なく機能します。

| 変数 | 設定内容 | デフォルト |
| --- | --- | --- |
| `SESSION_COOKIE` | クッキーの名前 | アプリの名前（`laravel_session`の形式） |
| `SESSION_DOMAIN` | クッキーの`Domain` | なし |
| `SESSION_SECURE_COOKIE` | クッキーをHTTPS経由でのみ送信するか | リクエストがHTTPS経由で届いた場合 |
| `SESSION_SAME_SITE` | クッキーの`SameSite` | `lax` |
| `SESSION_EXPIRE_ON_CLOSE` | ブラウザを閉じたときにセッションを終了するか | `false` |

`cookie`ドライバは、セッションが小さいままである限りうまく機能します。ブラウザは4 KBを超えるクッキーを無視し、その上限にはフォーム送信の失敗後にフラッシュされる古い入力やバリデーションエラーも含まれるため、長いテキストフィールドが1つあるだけでクッキーがあふれる可能性があります。デバッグモードとテストでは、クッキーのサイズ上限を超えたセッションはリクエストを失敗させます。この上限に達する場合は、セッションに保存する内容を減らすか、`database`または`redis`ドライバに切り替えてください。

<a name="the-database-session-table"></a>
### データベースのセッションテーブル

`database`ドライバはセッションを`sessions`テーブルに保存します。新しいアプリケーションには、このテーブルを作成するマイグレーションが含まれています。アプリケーションにまだない場合は、[マイグレーション](migrations.md)を生成してください。`make:migration`がそれを`database/migrations/migrations.go`の`All`リストにも追加します。

```shell
laravel make:migration create_sessions_table
```

次に、マイグレーションで`session.CreateTable(ctx)`を呼び出して、`database`ドライバが期待するカラムを持つ`sessions`テーブルを作成します。

```go
// database/migrations/2026_01_01_000000_create_sessions_table.go
package migrations

import (
	"context"

	"go.laravel.com/session"
)

func createSessionsTable(ctx context.Context) error {
	return session.CreateTable(ctx)
}
```

このヘルパは`table.ForeignID("user_id").Nullable().Index()`で`user_id`を定義し、外部キー制約を追加せずにデフォルトの`users.id`型に合わせます。ユーザーがUUIDを主キーとして使用している場合は、`schema.Create`でテーブルを作成し、代わりに`table.UUID("user_id")`で`user_id`を定義します。各行には、セッションの直近のリクエストからの、サインインしているユーザーのID、IPアドレス、ユーザーエージェントが記録され、ユーザーにアクティブなデバイスのリストを表示できるようになります。

デフォルトでは、`database`ドライバはデフォルトの[データベース接続](database.md#configuration)と`sessions`という名前のテーブルを使用します。別の[接続](database.md#using-more-than-one-database)やテーブル名を使用するには、`SESSION_CONNECTION`または`SESSION_TABLE`を設定します。

Laravelは[抽選](lottery.md)を使用して100リクエスト中2回、期限切れの行を自動的に削除するため、クリーンアップジョブをスケジュールする必要はありません。このクリーンアップの確率をカスタマイズするには、`bootstrap/app.go`のオプションの[`Configure`関数](configuration.md#changing-laravels-configuration)で`cfg.Session.Lottery`を設定します。

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/lottery"
)

func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="redis-sessions"></a>
### Redisセッション

セッションをRedisに保存するには、`.env`ファイルで`redis`ドライバを選択します。

```ini
SESSION_DRIVER=redis
```

このドライバは`default`の[Redis接続](redis.md#configuration)を使用し、これは`REDIS_URL`を読み取ります。または`SESSION_CONNECTION`で指定した接続を使用します。Redisはアイドル状態のセッションを自動的に期限切れにし、セッションはデフォルトで[キャッシュ](cache.md#the-redis-store)とは別のRedisデータベースを使用するため、キャッシュをクリアしてもユーザーがサインアウトされることはありません。

<a name="interacting-with-the-session"></a>
## セッションの操作

ハンドラでセッションデータを読み書きするには、リクエストの`r.Session()`を呼び出します。`Value`メソッドは項目を、括弧で指定した型として読み取り、成功したかどうかを返します。たとえば、このハンドラはユーザーの好みのテーマを文字列として読み取り、`ok`が`false`の場合はライトテーマを使用します。

```go
package settings

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	theme, ok := r.Session().Value[string]("theme")
	if !ok {
		theme = "light"
	}

	return web.Text(fmt.Sprintf("You're using the %s theme", theme))
}
```

ルートミドルウェアも`r.Session()`を呼び出せます。`StartSession`を実行しないルート（`api`ルートなど）で`r.Session()`を呼び出すとパニックし、リクエストはサーバエラーで失敗します。ミドルウェアがセッションを持たない可能性のあるルートで実行される場合は、先に`r.HasSession()`を確認してください。

> [!NOTE]
> Laravelはハンドラが戻った後、レスポンスを送信する前にセッションを保存します。[ストリームレスポンス](responses.md#streamed-responses)を返す場合は、`web.Stream`を返す前にハンドラ内でセッションの変更をすべて行ってください。Laravelはセッションが保存された後にストリームの関数を呼び出すためです。

<a name="retrieving-data"></a>
### データの取得

`Value`の2番目の結果は、キーが存在しない場合、`nil`を保持している場合、または要求した型に変換できない場合は`false`です。ネストした値は「ドット」記法で読み取れます。

```go
locale, ok := r.Session().Value[string]("settings.locale")
```

`ok`を確認してデフォルト値を提供するだけの場合は、代わりに`ValueOr`を使用します。Goはデフォルト値から型を推論するため、上記のテーマの例を1行に短縮できます。

```go
theme := r.Session().ValueOr("theme", "light")
```

`ValueOr`は、`Value`が`ok`に`false`を返す場合にのみデフォルト値を返します。たとえば、ユーザーがコンパクトモードをオフにした場合、デフォルトが`true`でもこの呼び出しは保存された`false`を返します。

```go
compact := r.Session().ValueOr("settings.compact", true)
```

セッションはデータをJSONとして保存します。`Get`メソッドは、JSONがデコードしたままの項目を返し、存在しない場合は`nil`を返します。`int`として保存した数値は`Get`から`float64`として返り、構造体は`map[string]any`として返ります。

```go
status := r.Session().Get("status")
```

項目が存在し`nil`でないことを確認するには`Has`を使用します。値が`nil`であってもキーが存在することを確認するには`Exists`を使用します。

```go
if r.Session().Has("settings") {
	// …
}

if r.Session().Exists("settings") {
	// …
}
```

項目を型付きで取得し、セッションから同時に削除するには`Pull`を使用します。`Value`と同様に、保存された値を括弧で指定した型に変換し、キーが存在しないか型に合わない場合は`false`を返します。セッション内のすべての項目のコピーをマップとして取得するには`All`を使用します。

```go
coupon, ok := r.Session().Pull[string]("coupon")

data := r.Session().All()
```

<a name="storing-data"></a>
### データの保存

セッションに項目を保存するには、キーと、JSONでエンコードできる任意の値（文字列、数値、スライス、マップ、エクスポートされたフィールドを持つ構造体など）を`Put`に渡して呼び出します。

```go
r.Session().Put("theme", "dark")
```

「ドット」記法を使ってネストした値を保存することもできます。LaravelはネストしたJSONオブジェクトを自動的に作成するため、後で`Value`を使って構造体に読み戻せます。

```go
type Settings struct {
	Theme  string `json:"theme"`
	Locale string `json:"locale"`
}

r.Session().Put("settings.theme", "dark")
r.Session().Put("settings.locale", "fr")

settings, ok := r.Session().Value[Settings]("settings")
```

<a name="flash-data"></a>
### フラッシュデータ

フォーム送信後の確認バナーのように、次のリクエストのためだけに項目をセッションに保存したい場合があります。`Flash`メソッドは現在のリクエストと次のリクエストの間、値を保存し、その後にLaravelが削除します。

```go
package posts

import "go.laravel.com/web"

func Store(r *web.Request) *web.Response {
	// 投稿を作成する

	r.Session().Flash("status", "Post published!")

	return web.Redirect("/posts")
}
```

次のリクエストで、`r.Session().Value[string]("status")`でフラッシュされた値を読み取ります。[`With`](responses.md#redirecting-with-flashed-session-data)を使用して、リダイレクト時に直接データをフラッシュすることもできます。

```go
return web.Redirect("/posts").With("status", "Post published!")
```

フラッシュデータをさらに1回のリクエストまで保持したい場合は、`Reflash`を呼び出してフラッシュされた項目をすべて保持するか、`Keep`を呼び出して特定のキーのみを保持します。

```go
r.Session().Reflash()
r.Session().Keep("status", "error")
```

現在のリクエストに対してのみ項目をフラッシュするには`Now`を使用します。

```go
r.Session().Now("status", "Post published!")
```

<a name="deleting-data"></a>
### データの削除

セッションから項目を削除するには、そのキーを`Forget`に渡します。セッションのすべてのデータを一度にクリアするには`Flush`を呼び出します。`Flush`を呼び出すと、セッションの[CSRFトークン](csrf.md)が保持されるため、ユーザーがすでに開いているフォームでも送信できます。

```go
r.Session().Forget("coupon")

r.Session().Flush()
```

<a name="regenerating-the-session-id"></a>
### セッションIDの再生成

セッションIDを再生成すると、攻撃者がユーザーのログイン前に既知のセッションIDをブラウザに仕込んでセッション固定攻撃を悪用することを防ぎます。Laravelの[認証](authentication.md)はユーザーのログイン時にセッションIDを自動的に再生成しますが、カスタムのログインフローを構築する場合は`Regenerate`を呼び出してください。既存のセッションデータは新しいIDの下に保持されます。

```go
r.Session().Regenerate()
```

ユーザーがログアウトするときは、`Invalidate`を呼び出してすべてのセッションデータをクリアし、新しいセッションIDを一度に生成します。Laravelの組み込み認証を使用している場合、[`auth.Logout`](authentication.md#logging-out)がすでに`Invalidate`を呼び出しています。

```go
r.Session().Invalidate()
```

`Regenerate`と`Invalidate`はどちらも新しいCSRFトークンも生成します。`database`や`redis`のようなサーバ側ドライバでは、古いセッションIDは即座に無効になります。`cookie`ドライバはサーバに状態を保存しないため、古いセッションクッキーのコピーは期限が切れるまで有効です。ログアウト時にすべての場所でセッションを失効させる必要がある場合は、サーバ側ドライバを使用してください。

<a name="session-stores-of-your-own"></a>
## 独自のセッションストア

Memcachedのように、Laravelの組み込みドライバが対応していないバックエンドにセッションを保存する必要がある場合は、`session.Store`インターフェイスを実装します。

```go
package sessions

import (
	"context"
	"time"

	"go.laravel.com/session"
)

type MemcachedStore struct {
	Addr     string
	Lifetime time.Duration
	// Memcachedクライアント
}

func (s *MemcachedStore) Read(ctx context.Context, id string) ([]byte, error) {
	// IDの下に保存されたペイロードを返す
	return nil, nil
}

func (s *MemcachedStore) Write(
	ctx context.Context,
	id string,
	payload []byte,
	write session.Write,
) error {
	// IDの下にペイロードを保存し、ライフタイム後に期限切れにする
	return nil
}

func (s *MemcachedStore) Destroy(ctx context.Context, id string) error {
	// IDの下に保存されたペイロードを削除する
	return nil
}
```

Laravelはセッションをエンコードし、`SESSION_ENCRYPT`が`true`の場合は暗号化するため、ストアは各ペイロードを保存し、変更せずに返します。

- `Read`はIDの下に保存されたペイロードを返します。セッションが存在しない場合や、セッションがライフタイムより長くアイドル状態であった場合は`nil`とエラーなしを返します。
- `Write`はペイロードを保存します。`write.Existing`が`true`の場合は、セッションがまだ存在するときだけレコードを更新し、リクエストの実行中にログアウトによって破棄されたセッションが破棄されたままになるようにします。`write`には、それらを記録するストア向けのユーザーID、IPアドレス、ユーザーエージェントも入っています。
- `Destroy`はセッションを削除します（たとえば、セッションIDが再生成または無効化された後）。

各メソッドはリクエストのコンテキストを受け取るため、ストアは`services.From(ctx)`で[サービス](services.md#in-jobs-commands-and-domain-packages)内のクライアントにアクセスできます。

2つの追加インターフェイスは任意です。バックエンドがキーを自動的に期限切れにしない場合は、期限切れのセッションを削除する`session.GarbageCollector`を実装し、ストアがユーザーIDでセッションを検索できる場合は、ユーザーがパスワードを変更したときにそのユーザーの他のセッションを削除する`session.UserSessions`を実装します。

ストアを実装したら、`bootstrap/app.go`のオプションの`Register`関数で名前を付けて登録し、`SESSION_DRIVER=memcached`で選択します。

```go
Register: func(app *laravel.Registrar) error {
	app.SessionStore("memcached", &sessions.MemcachedStore{
		Addr:     app.Env().String("MEMCACHED_ADDR", "127.0.0.1:11211"),
		Lifetime: 2 * time.Hour,
	})

	return nil
},
```

`SESSION_DRIVER`がストアを選択するため、テストはテスト用に選択される`memory`ドライバのままです。パッケージも、その`Register`メソッド内で`app.SessionStore("memcached", store)`を呼び出すことで同じようにカスタムドライバを登録します。詳しくは、パッケージガイドの[パッケージが追加できるもの](packages.md#what-a-package-can-add)のセクションを参照してください。

<a name="testing"></a>
## テスト

テストはデフォルトで`memory`セッションドライバを使用します。リクエストにセッションデータを投入するには`WithSession`を呼び出します。リクエストがセッションに残した内容（フラッシュデータを含む）をアサートするには、`AssertSessionHas`と`AssertSessionMissing`を使用します。

```go
package feature_test

import (
	"net/url"
	"testing"

	"app/tests"
)

func TestPlacingAnOrderUsesTheCoupon(t *testing.T) {
	client := tests.New(t)

	client.WithSession(map[string]any{"coupon": "WELCOME10"}).
		Post("/orders", url.Values{"product": {"42"}}).
		AssertSessionHas("status", "Order placed!").
		AssertSessionMissing("coupon")
}
```

セッションにキーが存在することだけを、正確な値をアサートせずに検証するには、`AssertSessionPresent`を使用します。複数のリクエストにわたってセッションを引き継ぐ方法や、2つ目のブラウザを追う方法の詳細は、テストガイドの[クッキーとセッション](testing.md#cookies-and-sessions)のセクションを参照してください。
