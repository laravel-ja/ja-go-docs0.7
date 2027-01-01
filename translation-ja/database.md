# データベース

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [ドライバ](#drivers)
    - [SQLite](#sqlite)
    - [追加の接続を定義する](#defining-more-connections)
    - [時刻の精度](#time-precision)
    - [ドライバのオプション](#driver-options)
    - [有効期限の短いパスワード](#short-lived-passwords)
- [クエリの実行](#running-queries)
    - [SELECTクエリの実行](#running-a-select-query)
    - [INSERT、UPDATE、DELETE文の実行](#running-insert-update-and-delete-statements)
    - [値のバインド](#binding-values)
    - [行の構造体へのマッピング](#mapping-rows-to-structs)
    - [挿入IDの取得](#returning-inserted-ids)
    - [JSONカラムと独自の型](#json-columns-and-types-of-your-own)
    - [列挙型、UUID、IPアドレス](#enums-uuids-and-ip-addresses)
    - [日付、時刻、小数](#dates-times-and-decimals)
    - [結果のストリーミング](#streaming-results)
    - [エラーの処理](#handling-errors)
- [トランザクション](#transactions)
    - [デッドロックの処理](#handling-deadlocks)
    - [コミット後の処理](#after-commit-work)
    - [トランザクションの監視](#observing-a-transaction)
    - [トランザクションを自分で管理する](#managing-a-transaction-yourself)
    - [トランザクションでの並行処理](#concurrent-work-in-a-transaction)
- [複数のデータベースの使用](#using-more-than-one-database)
    - [実行時のデータベースのオープン](#opening-databases-at-runtime)
- [読み取り／書き込み接続](#read-and-write-connections)
    - [リクエストをまたいだ古い読み取りの防止](#preventing-stale-reads-across-requests)
- [クエリのログ](#logging-queries)
- [クエリのリッスン](#listening-for-queries)
- [database/sqlを直接使用する](#using-databasesql-directly)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

ほとんどの現代のWebアプリケーションはデータベースとやり取りします。Goの`database/sql`上に構築されたLaravelは、生のSQLを書く場合、[Fluentクエリビルダ](queries.md)を使う場合、[モデル](models.md)を扱う場合のいずれでも、PostgreSQL、MySQL、MariaDB、SQLiteに対するファーストパーティサポートを提供しています。これら3つはすべて、渡すコンテキストを通じてデータベースを見つけ、そのコンテキストがトランザクション内にある場合はそのトランザクションに参加します。

アプリケーションのほとんどのクエリは、モデルとクエリビルダを経由します。このガイドでは、データベース接続の設定、トランザクションと読み取りレプリカの扱い、クエリをSQLそのもので書くのが最も明確な場合の生のSQLの書き方について説明します。テーブルの作成と変更については、[マイグレーション](migrations.md)を参照してください。

<a name="configuration"></a>
## 設定

Laravelはデータベース設定を`.env`ファイルから読み込みます。データベースの接続文字列を`DATABASE_URL`に設定します。新しいアプリケーションではPostgreSQLを指します。

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

LaravelはURLスキーム（`postgres://`、`mysql://`、`mariadb://`、`sqlite:`）からドライバを選択します。MySQLとMariaDBはドライバを共有しますが、SQLが一部異なるため、MariaDBサーバでは`mariadb://`を使用してください。そうすればクエリビルダがMariaDBが受け入れるSQLを生成します。

<a name="drivers"></a>
### ドライバ

各データベースドライバは独立したパッケージであるため、プログラムは使用するドライバだけをコンパイルします。`bootstrap/app.go`のアプリケーションのオプションにある`Drivers`フィールドにそれらを列挙します。新しいアプリケーションはPostgreSQLドライバを列挙しています。

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/db"
	"go.laravel.com/db/postgres"
)

func Options() laravel.Options {
	return laravel.Options{
		// …
		Drivers: []db.Driver{postgres.Driver},
	}
}
```

| パッケージ | ドライバ | データベース |
| --- | --- | --- |
| `db/postgres` | `postgres.Driver` | PostgreSQL |
| `db/mysql` | `mysql.Driver` | MySQL and MariaDB |
| `db/sqlite` | `sqlite.Driver` | SQLite |

`DATABASE_URL`がリストのどのドライバも扱わないスキームを使用している場合、アプリケーションは起動時に停止し、エラーに追加すべきドライバの名前が示されます。

<a name="sqlite"></a>
### SQLite

SQLiteはデータベース全体を、実行する別サーバなしの単一ファイルに保存するため、ローカル開発や小規模アプリケーションに便利です。ドライバはGoで書かれているため、Cコンパイラは不要です。PostgreSQLの代わりに使用するには、`bootstrap/app.go`で`postgres.Driver`の代わりに`sqlite.Driver`を列挙し、`DATABASE_URL`をそのファイルに向けます。

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

パスはアプリケーションの[ベースパス](configuration.md#the-base-path)からの相対パスで、`sqlite:///var/data/app.sqlite`のようなURLは絶対パスを表します。Laravelは初回使用時にファイルを作成します（そのディレクトリが既に存在する場合に限ります）。また、外部キー制約を有効にするため、SQLiteは他のデータベースと同じように外部キーを強制します。

<a name="defining-more-connections"></a>
### 追加の接続を定義する

アプリケーションが、別のレポート用データベースなど複数のデータベースと通信する場合は、オプションの[`configure`関数](configuration.md#changing-laravels-configuration)にある`cfg.Database.Connections`へ名前付き接続を追加します。この関数はLaravelがアプリケーションとそのテストに対して実行します。各接続のURLは任意の変数から読み込みます。

```go
// bootstrap/app.go
package bootstrap

import "go.laravel.com/config"

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {
			URL:            env.String("REPORTING_DATABASE_URL"),
			MaxConnections: 20,
		},
	}
}
```

名前付き接続は`Options.Drivers`のドライバを使用するため、各URLのスキームに応じたドライバを列挙してください。接続のURLが空の場合（たとえば、あなたのマシンで変数が設定されていない場合）、その接続の各クエリはその旨を示すエラーで失敗します。

アプリケーションが名前付き接続を定義すると、`DB_CONNECTION`は`DATABASE_URL`の代わりにそれらの1つをデフォルトのデータベースとし、ローカルSQLiteファイルとPostgreSQLを切り替えることができます。

```ini
DB_CONNECTION=sqlite
```

デフォルトでは、各接続は最大10のオープン接続のプールを保持します。高い並行性の下では、`DB_MAX_CONNECTIONS`でデフォルト接続のプールサイズを引き上げられます。その場合は、アプリケーションのすべてのコピーを合計した数がデータベースサーバの接続上限を下回るようにしてください。

```ini
DB_MAX_CONNECTIONS=25
```

名前付き接続では、上の`reporting`のように、`config.Connection`の`MaxConnections`フィールドを設定します。Laravelは最初のクエリで接続を遅延的に開くため、到達不能なデータベースがあってもアプリケーションの起動は妨げられません。

新しいプール接続のたびにセッション設定（PostgreSQLの`search_path`やSQLiteの`PRAGMA`など）が必要な場合は、`cfg.Database.Init`または名前付き`config.Connection`の`Init`にそれらのステートメントを列挙します。

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Init = []string{"set search_path to app, public"}
}
```

トランザクションモードのプーラー（PgBouncer、Neon、Laravel Cloud Serverless Postgresなど）の背後では、プールされた接続がトランザクション間で共有されるため、`Init`をセッション設定に使用しないでください。代わりにデータベースのロールでその設定を行います（`alter role app set search_path to app, public`）。または直接URLで接続してください。

名前付き接続でクエリを実行する方法は、[複数のデータベースの使用](#using-more-than-one-database)を参照してください。

> [!NOTE]
> テストは`DB_CONNECTION`を無視します。なぜなら[`RefreshDatabase`](#testing)がテスト用データベースを`DATABASE_URL`にちなんで名付けるからです。テストを別のデータベースで実行する場合は、その実行用に`DATABASE_URL`を設定します（たとえば`DATABASE_URL=mysql://root@127.0.0.1/laravel go test ./...`）。

<a name="time-precision"></a>
### 時刻の精度

デフォルトでは、各データベース接続は時刻をマイクロ秒精度（秒の小数6桁）で保存し、PostgreSQLとMySQLがサポートする最大精度に一致します。クエリが`time.Time`を書き込む前に、Laravelはデータベースに丸めさせるのではなく、接続の精度に切り捨てます。また、[スキーマビルダ](schema.md#column-types)の時刻カラムもデフォルトで同じ精度を使用します。これにより、`date.Now(ctx)`で書き込まれた行が未来へ繰り上げられることがなくなり、現在までのレコードを検索するクエリは常にその行を見つけます。

代わりに秒単位で保存する場合や、`0`から`6`桁の任意の精度を設定する場合は、`.env`ファイルで`DB_TIME_PRECISION`を設定します。

```ini
DB_TIME_PRECISION=0
```

名前付き接続では、`configure`関数で`config.Connection`の`TimePrecision`フィールドを`time.Microsecond`から`time.Second`の間で設定します。

```go
cfg.Database.Connections = map[string]config.Connection{
	"legacy": {
		URL:           env.String("LEGACY_DATABASE_URL"),
		TimePrecision: time.Second,
	},
}
```

マイグレーションでカラムを`.Precision(n)`でカスタマイズする場合、接続の精度以上の値を指定してください。接続より低い精度のカラムは、データベースに受け取った値を切捨てではなく丸めさせます。一方、より高い精度のカラムは、接続の精度に切り捨てられた値しか受け取りません。

> [!NOTE]
> すでにマイグレーションを実行したアプリケーションで`DB_TIME_PRECISION`を変更する場合は、既存の時刻カラムを`.Precision(n).Change()`で更新する新しいマイグレーションを書いてください。

<a name="driver-options"></a>
### ドライバのオプション

データベースホストがTLSを要求する場合や、デフォルトより短い接続タイムアウトを設定したい場合があります。そうした設定は、ドライバが読み取るパラメータ名を使ってURLのクエリ文字列に記述します。

```ini
# PostgreSQL
DATABASE_URL=postgres://app:secret@db.internal/app?sslmode=require

# MySQLとMariaDB
DATABASE_URL=mysql://app:secret@db.internal/app?tls=true
```

PostgreSQLは`psql`ツールと同じパラメータ（`sslmode`、`connect_timeout`など）を受け付けます。MySQLとMariaDBは[GoのMySQLドライバのオプション](https://github.com/go-sql-driver/mysql#parameters)（`tls`、`timeout`など）を受け付けます。パスワードに`@`、`/`、`:`などの文字が含まれる場合はURL内でパーセントエンコードしてください。`p@ss`は`p%40ss`になります。

<a name="short-lived-passwords"></a>
### 有効期限の短いパスワード

Amazon RDSやAuroraの[IAM認証トークン](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)（15分間有効）や、シークレットマネージャがローテーションするパスワードなど、有効期限のあるパスワードでログインするデータベースもあります。パスワードを`DATABASE_URL`に置く代わりに、`configure`関数で`cfg.Database`または名前付き`config.Connection`の`Password`を設定します。プールは新しい物理接続を開くたびにそれを呼び出し、呼び出し元のコンテキストと、その接続がログインするホスト、ポート、ユーザーを渡します。

```go
// bootstrap/app.go
package bootstrap

import (
	"context"

	"go.laravel.com/config"
)

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Password = func(
		ctx context.Context,
		req config.PasswordRequest,
	) (string, error) {
		// AWS RDS IAM認証やシークレットマネージャなどからパスワードを取得する
		return fetchPassword(ctx, req.Host, req.Port, req.Username)
	}
}
```

コールバックは接続が開くときにのみ実行されるため、ログイン済みの接続はパスワードが期限切れになった後も動作し続けます。呼び出し元のコンテキストを受け取るため、キャンセルやデッドラインが停止したプロバイダを止めます。また、返すエラーはクエリを`db.ErrPassword`でラップしたエラーで失敗させます。各ライターと読み取りレプリカのホストはそれぞれの`config.PasswordRequest`を受け取るため、あるホスト用に署名されたトークンが別のホストに再利用されることはありません。スキーマダンプとロードも、`pg_dump`、`psql`、`mysqldump`、`mysql`にコールバックのパスワードを渡します。SQLite接続はパスワードでログインしないため、`Password`コールバックを拒否します。

RDSとAuroraのIAM認証では、コールバック内でトークンに署名し（たとえばAWS SDKの`auth.BuildAuthToken`を使用）、`DATABASE_URL`からパスワードを外し、TLSを要求します。

```ini
DATABASE_URL=postgres://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?sslmode=verify-full&sslrootcert=/etc/ssl/rds-global-bundle.pem
```

MySQLやAurora MySQLのIAM認証では、必須のTLS（`tls=true`やRDS CAバンドルを含む登録済みTLS設定など）と併せて`allowCleartextPasswords=true`を含めます。

```ini
DATABASE_URL=mysql://app@my-db.abc123.us-east-1.rds.amazonaws.com/app?tls=true&allowCleartextPasswords=true
```

<a name="running-queries"></a>
## クエリの実行

接続の設定が完了したら、`db.Select`、`db.SelectOne`、`db.Exec`でクエリを実行できます。SQLは通常どおりに書き、値が入る場所に`?`を置きます。Laravelは各値をクエリパラメータとしてバインドするため、値がSQLを注入することは決してありません。このハンドラはURLのIDでユーザーを見つけ、該当するユーザーがない場合は`404`で応答します。

```go
// handlers/users/users.go
package users

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("user")
	if err != nil {
		return web.Fail(err)
	}

	type userSummary struct {
		ID   int64  `json:"id"`
		Name string `json:"name"`
	}
	user, err := db.SelectOne[userSummary](r, "select id, name from users where id = ?", id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

`?`はすべてのデータベースで動作します。PostgreSQLでは、クエリを送信する前にLaravelがプレースホルダを`$1`、`$2`などと番号付けするため、エラーやログで目にするのはその番号です。

最初の引数はアプリケーションを運ぶ`context.Context`で、`db`はそれを通じてデータベースを見つけます。ハンドラ内ではリクエストを渡します。そうすれば、[リクエストが終了](context.md#when-a-request-ends)したときにもクエリは停止します。ハンドラより下のコードは代わりに`context.Context`を受け取り、それを使ってクエリを実行します。

```go
// orders/orders.go
package orders

import (
	"context"

	"go.laravel.com/db"
)

func Ship(ctx context.Context, id int64) error {
	_, err := db.Exec(ctx, "update orders set status = 'shipped' where id = ?", id)

	return err
}
```

ハンドラは`orders.Ship(r, id)`を呼び出します。コンソールコマンド、キュー投入されるジョブ、リスナ、テストもアプリケーションを運ぶコンテキストを受け取るため、同様に`orders.Ship`を呼び出せます。呼び出し元が[トランザクション](#transactions)内にある場合、関数のクエリはそのトランザクションに参加します。

<a name="running-a-select-query"></a>
### SELECTクエリの実行

行を読み取るには、`db.Select`にブラケット内で行の型を渡すと、すべての行のスライスを返します。`db.SelectOne`は最初の行のみを返します。各行は、[行の構造体へのマッピング](#mapping-rows-to-structs)で説明するように、カラム名によって構造体へスキャンされます。

```go
// users/users.go
package users

import (
	"context"

	"go.laravel.com/db"

	"app/models"
)

func Verified(ctx context.Context) ([]models.User, error) {
	return db.Select[models.User](ctx, "select * from users where email_verified_at is not null")
}
```

クエリが単一のカラム（各ユーザーのメールアドレスやカウントなど）を選択する場合、各行は代わりに素の値へスキャンされます。

```go
emails, err := db.Select[string](ctx, "select email from users where name like ?", "T%")

count, err := db.SelectOne[int64](ctx, "select count(*) from users")
```

一致する行がない場合、`Select`は空のスライスを返し、`SelectOne`は`*db.NotFoundError`を返します。これは[エラーの処理](#handling-errors)で説明するように`404`で応答します。（既存のポインタへスキャンする必要がある場合、たとえばリフレクションヘルパでは、`db.SelectInto`と`db.SelectOneInto`がポインタの宛先を受け取ります。）

MySQLやMariaDBで複数の結果セットを返すストアドプロシージャ（たとえば顧客の詳細に続く注文）を呼び出す場合は、`db.SelectSets`を使用します。リストの同じ位置にあるスライスへ各結果セットをスキャンします。

```go
var users []models.User
var orders []models.Order

err := db.SelectSets(ctx, []any{&users, &orders}, "call customer_summary(?)", 42)
```

<a name="running-insert-update-and-delete-statements"></a>
### INSERT、UPDATE、DELETE文の実行

行を変更する文を実行するには`Exec`を使用します。`sql.Result`を返し、その`RowsAffected`メソッドは文が変更した行数を返します。

```go
_, err := db.Exec(ctx, "insert into users (name, email) values (?, ?)", "Taylor", "taylor@example.com")
if err != nil {
	return err
}

result, err := db.Exec(ctx, "update users set votes = 100 where name = ?", "Taylor")
if err != nil {
	return err
}

updated, err := result.RowsAffected()
```

何も返さない文（`drop table`など）も`Exec`で実行します。新しい行のIDを取得する方法は、[挿入IDの取得](#returning-inserted-ids)を参照してください。

セミコロンで区切られた複数の文を、プリペアや値のバインドなしで実行するには、`db.Unprepared`を使用します。

```go
_, err := db.Unprepared(ctx, `
	create table audit_logs (id integer primary key, message text);
	create index audit_logs_message_index on audit_logs (message);
`)
```

> [!WARNING]
> ユーザー入力を決して`db.Unprepared`に補間しないでください。これはパラメータバインドなしでSQLを直接送信します。

<a name="binding-values"></a>
### 値のバインド

各`?`は、渡す順番に1つの値をバインドします。値は文字列、数値、`bool`、`time.Time`、`[]byte`、またはそれらのポインタで、`nil`ポインタは`NULL`をバインドします。

```go
var nickname *string // nilなので、カラムはNULLになる

_, err := db.Exec(ctx, "update users set nickname = ? where id = ?", nickname, 42)
```

リスト（たとえば、複数のロールのいずれかを持つユーザー）に対して一致させるには、スライスを`db.In`でラップします。`?`の代わりに項目ごとに1つずつ値をバインドします。

```go
roles := []string{"admin", "editor"}

users, err := db.Select[models.User](ctx, "select * from users where role in (?)", db.In(roles))
```

空のスライスは、`in ()`が有効なSQLではないため、クエリを実行せずにエラーを返します。そのためリストが入力から来る場合は最初に空でないか確認してください。`db.In`なしで渡したスライスは単一の値としてバインドされ、ほとんどのドライバはそれを拒否します。

<a name="inserting-many-rows"></a>
#### 複数行の挿入

スライスを（インポートするユーザーのリストなどのように）1つの文で挿入するには、`values`の後に`db.Rows`を付けて渡します。`db.Rows`は項目ごとに1つの括弧付きの行を書き、その順に指定したカラムを持ちます。各項目は、[行の構造体へのマッピング](#mapping-rows-to-structs)で説明するようにフィールドがカラムにマップされる構造体、または`db.Values`です。

```go
type NewUser struct {
	Name  string
	Email string
}

users := []NewUser{
	{Name: "Taylor", Email: "taylor@example.com"},
	{Name: "Jess", Email: "jess@example.com"},
}

result, err := db.Exec(ctx, "insert into users (name, email) values ?", db.Rows(users, "name", "email"))
```

`db.Rows`の`?`は、その周りに括弧を付けず、`values`の直後に置きます。各行の各カラムはパラメータで、PostgreSQLとMySQLは1つのクエリで65,535のパラメータを許可し、SQLiteは32,766を許可します。より大きなスライスはチャンクに分けて挿入します。

<a name="mapping-rows-to-structs"></a>
### 行の構造体へのマッピング

ほとんどのクエリは行を独自の構造体へ読み取ります。Laravelはスネークケースのフィールド名で各フィールドをカラムに一致させるため、`CreatedAt`は`created_at`を読み、`UserID`は`user_id`を読みます。`db`タグで別のカラムを指定でき、`db:"-"`はフィールドをスキップします。`NULL`になる可能性があるカラムにはポインタフィールドを指定してください。ポインタフィールドは`NULL`に対して`nil`になります。

```go
type Subscriber struct {
	ID          int64      `json:"id"`
	Email       string     `json:"email" db:"email_address"`
	Nickname    *string    `json:"nickname"`
	GitHubLogin string     `json:"github_login" db:"github_login"`
	ConfirmedAt *time.Time `json:"confirmed_at"`
	Unread      int        `json:"unread" db:"-"`
}

subscribers, err := db.Select[Subscriber](ctx, "select * from subscribers order by id")
```

Goが単語の内部で大文字にする名前に注意してください。`GitHubLogin`は、タグが`github_login`と指定しない限り`git_hub_login`を読みます。`db`タグと`json`タグは別々なので、JSONとして返す構造体には両方が必要です。

マッピングは余分なカラムを無視します。ポインタでないフィールドに`NULL`が入るとエラーを返します。[モデル](models.md)や[クエリビルダ](queries.md)のクエリがすべてのカラムを読み取る場合、対応するカラムがないフィールドもエラーになります。そのため、スペルミスのタグは`db: subscribers has no column git_hub_login for Subscriber.GitHubLogin`で失敗します。カラムではないフィールドには、例の`Unread`のように`db:"-"`を付けます。

複数のテーブルが`created_at`や`updated_at`などのカラムを共有する場合は、それらのフィールドを独自の構造体に置いて埋め込むことができます。埋め込まれた構造体のフィールドは、外側の構造体が宣言したかのようにカラムにマップされます。

```go
type Timestamps struct {
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
	Timestamps
}
```

<a name="returning-inserted-ids"></a>
### 挿入IDの取得

挿入後、新しい行のIDをその行を表示するページへのリダイレクトに使うことがよくあります。クエリビルダの[`InsertGetID`](queries.md#inserts)はすべてのデータベースでそれを返します。PostgreSQL、SQLite、MariaDBでの生のSQLでは、`returning`句を書いて`SelectOne`でIDを読み取ります。

```go
id, err := db.SelectOne[int64](ctx, "insert into users (name) values (?) returning id", "Taylor")
```

MySQLは`returning`をサポートしません。`Exec`で挿入を実行し、`sql.Result`の`LastInsertId`メソッドで自動増分IDを読み取ります。これはMySQL、MariaDB、SQLiteで動作します。

```go
result, err := db.Exec(ctx, "insert into users (name) values (?)", "Taylor")
if err != nil {
	return err
}

id, err := result.LastInsertId()
```

挿入、更新、削除から、データベースが埋めたデフォルトやキーを含む完全な行を返すには、クエリビルダの`InsertReturning`、`UpdateReturning`、`DeleteReturning`メソッドを使用します（PostgreSQL、SQLite、および挿入と削除についてはMariaDBでサポートされています）。

<a name="json-columns-and-types-of-your-own"></a>
### JSONカラムと独自の型

ユーザーの通知設定など、独自のカラムを持たない形のデータがあります。`json`カラムに保存し、フィールドを保持するGo型の`db.JSON`として宣言します。

```go
import "go.laravel.com/db"

type Preferences struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

type User struct {
	ID          int64                 `json:"id"`
	Roles       db.JSON[[]string]     `json:"roles"`
	Preferences *db.JSON[Preferences] `json:"preferences"`
}
```

`db.JSON`は、標準ライブラリの`sql.Null`と同様に、その値をフィールド`V`に保持します。値を`db.NewJSON`でラップし、文字列や数値と同じようにクエリでバインドし、行がスキャンされたら`V`を読み取ります。

```go
preferences := db.NewJSON(Preferences{Theme: "dark", Notifications: true})

_, err := db.Exec(ctx, "update users set preferences = ? where id = ?", preferences, 42)

user, err := db.SelectOne[User](ctx, "select id, roles, preferences from users where id = ?", 42)

theme := user.Preferences.V.Theme
```

NULL許容カラムのフィールドはポインタ（`*db.JSON[Preferences]`）として宣言します。これは`NULL`に対して`nil`になります。ユーザーをJSONとして返すとき、`db.JSON`フィールドは`V`キーを持つオブジェクトではなく、保持する値（`"roles": ["admin", "billing"]`）としてエンコードされます。ドキュメント内のキーでフィルタする方法（たとえば、テーマがdarkであるすべてのユーザー）は、クエリビルダの[JSONカラム](queries.md#json-columns)の節を確認してください。

カスタム変換（たとえば、`#ff2d20`のようなテキストとして保存されるブランドカラー）には、書き込む値を返す`Value`メソッドと、カラムを読み戻す`Scan`メソッドを型に実装します。これらは標準ライブラリの`driver.Valuer`と`sql.Scanner`インターフェイスです。

```go
import (
	"database/sql/driver"
	"fmt"
)

type Color struct {
	R, G, B uint8
}

func (c Color) Value() (driver.Value, error) {
	return fmt.Sprintf("#%02x%02x%02x", c.R, c.G, c.B), nil
}

func (c *Color) Scan(src any) error {
	var text string
	switch src := src.(type) {
	case string:
		text = src
	case []byte:
		text = string(src)
	default:
		return fmt.Errorf("color: can't scan a %T", src)
	}

	_, err := fmt.Sscanf(text, "#%02x%02x%02x", &c.R, &c.G, &c.B)

	return err
}
```

`Scan`は文字列とバイトの両方を受け付けます。ドライバによってテキストカラムを文字列として返すものもあれば、バイトとして返すものもあるからです。

<a name="enums-uuids-and-ip-addresses"></a>
### 列挙型、UUID、IPアドレス

いくつかの固定値のうちの1つ（投稿のステータスなど）を保存するには、各値の定数を持つ文字列型を宣言します。文字列型は保持する文字列としてバインド・スキャンされるため、独自のメソッドは不要です。

```go
type Status string

const (
	Draft     Status = "draft"
	Published Status = "published"
)

_, err := db.Exec(ctx, "update posts set status = ? where id = ?", Published, 42)
```

UUIDには標準ライブラリの`uuid.UUID`、IPアドレスには`netip.Addr`を使用します。Laravelは各値をテキスト（`203.0.113.7`）として書き込み、すべてのデータベースでテキストをその型へ読み戻します。スキーマビルダの[`UUID`と`IPAddress`カラム](schema.md#column-types)はそのテキストを保持します。

```go
import (
	"context"
	"net/netip"
	"uuid"

	"go.laravel.com/db"
)

func RecordLogin(ctx context.Context, userID int64, ip netip.Addr) error {
	_, err := db.Exec(ctx,
		"insert into logins (id, user_id, ip_address) values (?, ?, ?)",
		uuid.NewV7(), userID, ip,
	)

	return err
}
```

`MarshalText`と`UnmarshalText`メソッドの両方を持つ独自の型も、文字列、数値、boolではなく、`Value`と`Scan`メソッドも持たない限り、テキストとして書き込まれ読み取られます。`UnmarshalText`が拒否する値を読み取るとエラーを返します。NULL許容カラムにはポインタフィールド（`*netip.Addr`）が必要です。

<a name="dates-times-and-decimals"></a>
### 日付、時刻、小数

瞬間（注文が支払われた時刻など）は`time.Time`として、時刻を持たないカレンダー日付（注文が出荷される日など）は[`date.Date`](time.md#calendar-dates)として保存します。NULL許容カラムにはポインタフィールド（`*time.Time`）が必要です。

```go
import (
	"context"
	"time"

	"go.laravel.com/date"
	"go.laravel.com/db"
)

type Order struct {
	ID      int64      `json:"id"`
	ShipsOn date.Date  `json:"ships_on"`
	PaidAt  *time.Time `json:"paid_at"`
}

func MarkPaid(ctx context.Context, id int64) (Order, error) {
	_, err := db.Exec(ctx, "update orders set paid_at = ? where id = ?", date.Now(ctx), id)
	if err != nil {
		return Order{}, err
	}

	return db.SelectOne[Order](ctx, "select id, ships_on, paid_at from orders where id = ?", id)
}
```

| Go型 | 保持するもの | PostgreSQL | MySQL | SQLite |
| --- | --- | --- | --- | --- |
| `date.Date` | カレンダー日付 | `date` | `DATE` | テキスト |
| `time.Time` | 瞬間 | `timestamptz`または`timestamp` | `TIMESTAMP`または`DATETIME` | テキスト |

Laravelは、そのロケーションに関係なくすべての`time.Time`をUTCで書き込み、時刻をUTCで読み戻します。そのため、一部のカラムにタイムゾーンがないにもかかわらず、`time.Time`フィールドはすべてのデータベースでスキーマビルダの`Timestamps()`カラムを読み取ります。

価格や口座残高などの正確な小数には、`float64`ではなく`numeric.Decimal`を使用します。浮動小数点は丸めるからです: `0.1 + 0.2`は`0.30000000000000004`になります。たとえば、この関数は注文の合計に送料を加えます。

```go
import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/numeric"
)

func AddShipping(ctx context.Context, id int64) error {
	total, err := db.SelectOne[numeric.Decimal](ctx, "select total from orders where id = ?", id)
	if err != nil {
		return err
	}

	total = total.Add(numeric.MustParse("4.99"))
	_, err = db.Exec(ctx, "update orders set total = ? where id = ?", total, id)

	return err
}
```

`Add`、`Sub`、`Mul`は正確で、`Div`と`Round`はゼロから遠い方向へ、指定した桁数に丸めます。小数は`==`で比較できません。`Equal`か`Cmp`を使用してください。これらは`1.5`と`1.50`を等しいものとして扱います。NULL許容カラムには`*numeric.Decimal`フィールドを指定します。`Decimal`はJSONで文字列（`"149.99"`）としてエンコードされるため、JavaScriptクライアントはすべての桁を保持します。

`Decimal`は`decimal`カラムにマップされ、スキーマビルダは`table.Decimal`でこれを作成します。小数はフロートからではなく`numeric.Parse`でテキストから解析し、すべての桁を保持してください。SQLiteには正確な小数型がなく、`decimal`カラムの小数部分を約15桁の浮動小数点として保存するため、より高精度の小数をSQLiteではテキストカラムに保存してください。

<a name="streaming-results"></a>
### 結果のストリーミング

`Select`は一致するすべての行を一度にメモリへ読み込むため、購読者リスト全体など大きなテーブルを処理するときにメモリを使い尽くすことがあります。行を1つずつ処理するには、`db.Cursor`をrangeします。データベースが送信するのに合わせて各行を指定した型へスキャンします。

```go
for subscriber, err := range db.Cursor[Subscriber](ctx, "select * from subscribers order by id") {
	if err != nil {
		return err
	}

	// ニュースレターを送信する
}
```

カーソルはループが終わるまでプールから接続を保持するため、遅い処理をループ内に入れないでください。処理しながら行を更新するには、一度に1ページ分の行を読み取るクエリビルダの[`LazyByID`](queries.md#chunking-and-streaming)を使用します。

<a name="handling-errors"></a>
### エラーの処理

失敗したクエリは`*db.QueryError`を返すため、ハンドラから`web.Fail`に渡すと、`500`応答を生成しエラーを報告します。エラーのメッセージにはデータベースエラーとSQLが含まれますが、バインドされた値は含まれないため、パスワードやトークンがログに残ることはありません。

通常、`500`とは異なる応答が必要な失敗が2種類あります。

- `SelectOne`が行を見つけられないとき、`*db.NotFoundError`を返し、`404`で応答するため、レコードを表示するハンドラは独自のチェックを必要としません。欠落した行を自分で処理するには、`db.IsNotFound(err)`をチェックします。これは`*db.NotFoundError`と`sql.ErrNoRows`の両方に一致します。
- 書き込みが一意インデックスを破る場合（たとえば、同じメールアドレスを持つ2つ目のアカウント）、`db.IsUniqueViolation(err)`がそれを報告します。

たとえば、このハンドラはメールアドレスをニュースレターに登録します。アドレスがすでに登録されている場合は、`500`の代わりにユーザーへバリデーションエラーを表示します。

```go
// handlers/subscribers/subscribers.go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Subscribe struct {
	Email string `json:"email"`
}

func (f *Subscribe) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Subscribe]()
	if err != nil {
		return web.Fail(err)
	}

	_, err = db.Exec(r, "insert into subscribers (email_address) values (?)", form.Email)
	if db.IsUniqueViolation(err) {
		return web.Invalid("email", "That email address is already subscribed.")
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Back().With("status", "You're subscribed!")
}
```

PostgreSQL、MySQL、MariaDB、SQLiteにわたるその他の一般的なデータベースエラーを分類するには、`db.FailureOf(err)`が失敗の種類を返します。

| 失敗 | 一致する条件 |
| --- | --- |
| `db.UniqueViolation` | 一意制約または主キー制約の違反 |
| `db.ForeignKeyViolation` | 外部キー制約の違反 |
| `db.CheckViolation` | [チェック制約](schema.md#check-constraints)の違反 |
| `db.Deadlock`、`db.LockTimeout` | データベースがキャンセルしたトランザクション、またはロック待ちを諦めたステートメント |
| `db.ConnectionFailure`、`db.MissingDatabase` | 開けなかった接続、または存在しないデータベース |
| `db.LostConnection` | 切断された接続、サーバ再起動、利用できないデータベースのブランチまたはシャード、または書き込みを拒否するようになったフェイルオーバ後のプライマリ |
| `db.InvalidValue` | カラムの型が保持できない値 |

クエリの実行中にLaravelが接続を失った場合、再接続してクエリをもう一度試します。読み取りと書き込みの両方に適用されます。Laravelはトランザクション内ではリトライをスキップし、ドライバが行を返し始めた後もスキップします。

接続が切断される前にデータベースが書き込みをコミットした場合、リトライはそれを2回適用する可能性があります。たとえば重複した注文を防ぐには、各注文に一意の参照を付け、一意インデックスでそれを強制します。

<a name="transactions"></a>
## トランザクション

2つの口座間で資金を移動する場合、両方の更新が一緒に成功するか失敗する必要があります。トランザクション内で関数を実行するには`db.Transaction`を使用します。関数が`nil`を返すとコミットを試み、エラーやパニックを返すとロールバックします。関数はトランザクション内のコンテキストを受け取り、それを使って実行するすべてのクエリはトランザクションに参加します。

```go
// accounts/accounts.go
package accounts

import (
	"context"

	"go.laravel.com/db"
)

func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Exec(ctx, "update accounts set balance = balance - ? where id = ?", amount, from)
		if err != nil {
			return err
		}

		_, err = db.Exec(ctx, "update accounts set balance = balance + ? where id = ?", amount, to)

		return err
	})
}
```

`Transaction`は関数のエラーをそのまま返すため、内部の`*db.NotFoundError`は引き続き`404`で応答し、`errors.Is`は独自のエラーにも一致します。トランザクションが値を生成する場合は`db.TransactionValue`（または`db.TransactionValueWithAttempts`）を使用すると、クロージャの外に変数を宣言する必要がありません。

```go
order, err := db.TransactionValue(r, func(ctx context.Context) (models.Order, error) {
	return createOrder(ctx, form)
})
```

名前付き接続でトランザクションを実行するには、[`db.Connection`](#using-more-than-one-database)が返すコンテキストを`Transaction`または`TransactionValue`に渡します。

関数内では、そのコンテキストで実行されるすべてがトランザクションに参加します: 生のクエリ、[クエリビルダ](queries.md)、[モデル](models.md)の書き込みとそのフック、[ファクトリ](factories.md)、[`Unique`と`Exists`](validation.md#database-records)バリデーションルール、そしてコンテキストを渡す独自の関数です。[データベースキャッシュストア](cache.md#the-database-store)への書き込みも、キャッシュが同じデータベース上にある場合は参加します。

すでにトランザクション内のコンテキストで`db.Transaction`を呼び出すとセーブポイントを作成します。内側の関数がエラーを返すと、Laravelはその書き込みだけをロールバックします。ただしMySQLとMariaDBは[デッドロック](#handling-deadlocks)時にトランザクション全体をロールバックします。その場合、関数が`nil`を返しても、後続のクエリと`db.Transaction`はデッドロックエラーを返します。

コンテキストがアクティブなトランザクション内にあるかを確認するには、`db.InTransaction(ctx)`を呼び出します。名前付き接続を確認するには、`db.Connection`が返すコンテキストを`db.InTransaction`に渡します。

いくつかのクエリはトランザクション内で異なる動作をします。

- 自分で開始し、`Transaction`が返った後にクエリするゴルーチンは`db.ErrTransactionEnded`で失敗します。トランザクションは既に存在しないからです。関数内で処理を待つか、ゴルーチンに`db.Outside(ctx)`を渡してください。
- 失敗した支払い試行の記録など、ロールバック後も残る必要があるものを書き込むには、`db.Outside(ctx)`で実行します。これはトランザクション外でクエリが実行されるコンテキストのコピーを返します。一度に1つのトランザクションしか書き込めないSQLiteでは、そうした書き込みはトランザクションのロックを待つため、トランザクション開始前か終了後に実行してください。
- [`db.Cursor`](#streaming-results)ループ内のクエリは`db.ErrCursorOpen`で失敗します。カーソルがトランザクションの接続を保持しているからです。先に`Select`で行を読み取ってください。
- MySQLとMariaDBは、テーブルを変更するステートメント（`create table`など）を実行するとトランザクションをコミットするため、スキーマ変更をトランザクションの外に置いてください。

<a name="handling-deadlocks"></a>
### デッドロックの処理

高い並行性の下では2つのトランザクションがデッドロックし、データベースがそれらの1つをキャンセルできます。`TransactionWithAttempts`は、デッドロックまたはロック待ちタイムアウトが発生したときに関数を再度実行します。指定した合計試行回数までです。

```go
err := db.TransactionWithAttempts(ctx, 3, func(ctx context.Context) error {
	_, err := db.Exec(ctx, "update accounts set balance = balance + 1 where id = ?", 42)

	return err
})
```

一意制約違反など他のエラーはリトライしません。2回実行できない副作用（メール送信など）は関数の外に置き、代わりに[`AfterCommit`](#after-commit-work)でコミットまで保持してください。

<a name="after-commit-work"></a>
### コミット後の処理

注文のレシートをメール送信するなど、データがコミットされて初めて行うべき処理があります。`db.AfterCommit`は、トランザクションを渡し回すことなく、トランザクション内のどこからでもそうした処理を登録します。この関数は注文を記録し、注文がコミットされたらレシートを送信します。

```go
import (
	"context"

	"go.laravel.com/db"

	"app/store"
)

func PlaceOrder(ctx context.Context, email string, total int64) error {
	_, err := db.Exec(ctx, "insert into orders (email, total) values (?, ?)", email, total)
	if err != nil {
		return err
	}

	return db.AfterCommit(ctx, func(ctx context.Context) error {
		return store.SendReceipt(ctx, email, total)
	})
}

err := db.Transaction(ctx, func(ctx context.Context) error {
	return PlaceOrder(ctx, "taylor@example.com", 4999)
})
```

ここで`app/store`は独自のパッケージを表します。トランザクションがアクティブでない場合、関数は即座に実行されます。トランザクションがロールバックされた場合、Laravelはそれを破棄します。セーブポイント内では、関数は最も外側のトランザクションがコミットするまで待ちます。

保持された関数が失敗した場合、データはすでにコミットされているため、呼び出し元が取り消すものはありません。`Transaction`はエラーを`*db.AfterCommitError`として[報告](errors.md#reporting-and-carrying-on)し、`nil`を返します。また失敗した関数以降の保持された関数は実行されません。

保持された関数はメモリ内にあるため、実行前にプロセスが停止すると失われます。永続的なフォローアップ処理には、代わりに[キュー投入されるジョブをディスパッチ](queues.md#jobs-and-database-transactions)してください。トランザクション内のコンテキストでディスパッチされたジョブと[イベント](events.md#database-transactions)は自動的にコミットを待ちます。

<a name="observing-a-transaction"></a>
### トランザクションの監視

メトリクスの記録や監査ログの書き込みなど、トランザクションがコミットされたかロールバックされたかを知る必要がある場合があります。トランザクション内で`db.ObserveTransaction(ctx)`を呼び出すと、[バックグラウンド処理](tasks.md#background-work)から待機できる`*db.TransactionObserver`を取得できます。バックグラウンドのゴルーチンがコミットを待つのではなく即座に開始するように、`laravel.Background`に`db.Outside(ctx)`を渡します。

```go
// orders/metrics.go
package orders

import (
	"context"
	"log/slog"

	laravel "go.laravel.com"
	"go.laravel.com/db"
)

func TrackOrderOutcome(ctx context.Context, orderID int64) {
	observer, ok := db.ObserveTransaction(ctx)
	if !ok {
		return
	}

	laravel.Background(db.Outside(ctx), func(ctx context.Context) error {
		outcome, err := observer.Wait(ctx)
		if err != nil {
			return err
		}

		switch outcome {
		case db.TransactionCommitted:
			slog.InfoContext(ctx, "Order committed", "order_id", orderID)
		case db.TransactionRolledBack:
			slog.WarnContext(ctx, "Order rolled back", "order_id", orderID)
		case db.TransactionUnknown:
			slog.WarnContext(ctx, "Order outcome unknown", "order_id", orderID)
		}

		return nil
	})
}
```

`db.ObserveTransaction(ctx)`はトランザクション外では`(nil, false)`を返します。[トランザクションを自分で管理](#managing-a-transaction-yourself)している場合は、`tx.Observe()`を直接呼び出してください。

`observer.Wait(ctx)`はトランザクションが終了し、その接続がプールに戻るまで、または`ctx`がキャンセルされるまでブロックします。最も外側のトランザクションがコミットすると`db.TransactionCommitted`を返し、ロールバックすると`db.TransactionRolledBack`を返します。データベースが`COMMIT`に応答する前に接続が切断された場合は`db.TransactionUnknown`を返します。観測しているトランザクションの内部で`observer.Wait`を呼び出さないでください。コールバックがまだ実行中なので、トランザクションは終了できません。

待機せずにトランザクションが終了したかを確認するには、`observer.Outcome()`を呼び出します。

```go
if outcome, ok := observer.Outcome(); ok {
	// トランザクションはすでに終了している
}
```

また、`observer.Done()`をselectすることもできます。これはトランザクションが終了し、その接続がプールに戻ったときに閉じます。

<a name="managing-a-transaction-yourself"></a>
### トランザクションを自分で管理する

`db.Transaction`はコミットとロールバックを代行し、ほとんどのコードにとって適切な選択です。コミットやロールバックのタイミングを自分で決める必要がある場合は、`db.From`が返す`*db.DB`の`Begin`を呼び出し、次に`Begin`が返すトランザクションの`Commit`または`Rollback`を呼び出します。コミット済みのトランザクションをロールバックしても何も起きないため、`Begin`直後に`Rollback`をdeferし、早期リターンのいずれもがトランザクションをロールバックします。

```go
tx, err := db.From(ctx).Begin(ctx)
if err != nil {
	return err
}
defer tx.Rollback(ctx)

if _, err := tx.Exec(ctx, "insert into notes (body) values ('Keep this note')"); err != nil {
	return err
}

savepoint, err := tx.Begin(ctx)
if err != nil {
	return err
}

if _, err := savepoint.Exec(ctx, "insert into notes (body) values ('Discard this note')"); err != nil {
	return err
}
if err := savepoint.Rollback(ctx); err != nil {
	return err
}

return tx.Commit(ctx)
```

トランザクションで`Begin`を呼び出すと、例が示すようにセーブポイントを作成します。クエリビルダとモデルは、`tx.Context(ctx)`を渡した場合にのみトランザクションに参加します。これは、クエリが`tx`上で実行されるコンテキストのコピーを返します。

<a name="concurrent-work-in-a-transaction"></a>
### トランザクションでの並行処理

トランザクション内の処理が、互いに依存しない部分に分かれることがあります。たとえば、注文内の各商品の在庫を確保しながら倉庫サービスを呼び出す場合です。トランザクションは1つの接続上で実行され、その接続は一度に1つのクエリを実行するため、各部分のクエリは順番に実行されますが、他の処理は同時に実行されます。ネストした`db.Transaction`は終了するまで接続を保持するので、別の部分の書き込みがそのセーブポイント内に入ることはありません。独自のゴルーチンで各部分を実行するには、各ゴルーチンに`db.Concurrent(ctx)`を渡します。これはクエリを他の部分を待つ処理としてマークします。

```go
// orders/orders.go
package orders

import (
	"context"
	"errors"
	"sync"

	"go.laravel.com/db"

	"app/inventory"
	"app/models"
)

func Reserve(ctx context.Context, items []models.OrderItem) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		var wg sync.WaitGroup
		errs := make([]error, len(items))
		for i, item := range items {
			wg.Go(func() {
				errs[i] = inventory.Reserve(db.Concurrent(ctx), item)
			})
		}
		wg.Wait()

		return errors.Join(errs...)
	})
}
```

ここで`app/inventory`は、独自のクエリとネストしたトランザクションを実行する`Reserve`を持つ独自のパッケージを表します。[`task`](tasks.md#tasks-in-a-transaction)パッケージの関数（`task.Run`など）は、各関数に`db.Concurrent`コンテキストを提供します。

`db.Concurrent`を付けないゴルーチンは、別のゴルーチンのネストしたトランザクションが開いている間`db.ErrSavepointOpen`で失敗します。ネストした`db.Transaction`内では、内側の関数が受け取る`ctx`でクエリを実行してください。外側の関数の`ctx`を使ったクエリは同じエラーで失敗します。

<a name="using-more-than-one-database"></a>
## 複数のデータベースの使用

`db.Select`、`db.Exec`などはデフォルトのデータベースで実行されます。[名前付き接続](#defining-more-connections)でクエリを実行するには、コンテキストと接続名を`db.Connection`に渡します。その接続でクエリが実行されるコンテキストのコピーを返すため、そのコンテキストを渡せば、生のSQL、[クエリビルダ](queries.md)、[モデル](models.md)、トランザクションのすべてがそこで実行されます。

```go
func Totals(r *web.Request) *web.Response {
	type regionTotal struct {
		Region string `json:"region"`
		Total  int64  `json:"total"`
	}

	reporting := db.Connection(r, "reporting")

	totals, err := db.Select[regionTotal](
		reporting,
		"select region, sum(total) as total from sales group by region",
	)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(totals)
}
```

`cfg.Database.Connections`にない名前は、存在する名前を挙げてパニックします。スペルミスの名前はリクエストではなくコードの間違いだからです。[マイグレーション](migrations.md#choosing-a-connection)を名前付き接続で実行するには、その名前を`migrate --database`に渡します。

Laravelは生のSQLをデータベースエンジン間で変換しないため、データベース固有のSQLを書くときは接続の`Dialect`を確認できます。たとえばPostgreSQLの`like`は大文字小文字を区別するため、名前検索では`ilike`を使用します。

```go
query := "select * from users where name like ?"
if db.From(ctx).Dialect() == db.Postgres {
	query = "select * from users where name ilike ?"
}

users, err := db.Select[models.User](ctx, query, "tay%")
```

ダイアレクトは`db.Postgres`、`db.MySQL`、`db.MariaDB`、`db.SQLite`です。

<a name="opening-databases-at-runtime"></a>
### 実行時のデータベースのオープン

顧客ごとに独自のデータベースを持ち、各顧客のデータベースURLを設定ではなくテーブルに保存するアプリケーションもあります。そのようなデータベースは、URLと選択するドライバを受け取る`db.Open`で開きます。`*db.DB`の`Context`メソッドは、その上でクエリが実行されるコンテキストのコピーを返します。

```go
conn, err := db.Open(db.Config{URL: customer.DatabaseURL, MaxConnections: 5}, postgres.Driver)
if err != nil {
	return err
}

ctx = conn.Context(ctx)

unpaid, err := db.Table("invoices").WhereEq("paid", false).Count(ctx)
```

`*db.DB`は接続のプールで、`db.Open`は最初のクエリまで接続しません。各顧客のデータベースは一度だけ開いて再利用してください（たとえば、[サービス](services.md)がミューテックスで保護して保持するマップ内）。リクエストごとに開くと接続が開いたまま残ります。不要になった`*db.DB`は`Close`を呼び出してプールを閉じます。

<a name="read-and-write-connections"></a>
## 読み取り／書き込み接続

トラフィックが増えると、`select`文を読み取りレプリカに送り、すべての書き込みをプライマリデータベースに送りたくなるかもしれません。レプリカのホストを`DB_READ_HOSTS`に列挙します。

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,replica-2.internal:5433
```

各レプリカは`DATABASE_URL`の資格情報、データベース、オプションで接続し、変更するのはホストのみです。ポートのないホスト（`replica-1.internal`）は`DATABASE_URL`のポートを使用します。Laravelは各selectごとにレプリカをランダムに選択します。

読み取り専用ユーザーなど、レプリカ独自の資格情報や異なるデータベース名が必要な場合があります。そのレプリカにはホストの代わりに完全なURLを列挙すると、Laravelは書かれたURLをそのまま使用します。1つのリストで両方の形式を混在させられます。

```ini
DATABASE_URL=postgres://app:secret@primary.internal/app
DB_READ_HOSTS=replica-1.internal,postgres://reader:secret@replica-2.internal/app
```

プロバイダがプライマリに独自のURLを提供する場合（新しいプライマリへフェイルオーバするライターエンドポイントなど）は、`DB_WRITE_URL`に設定します。すると書き込みとトランザクションは`DB_WRITE_URL`を使用し、ホストのみのレプリカは引き続き`DATABASE_URL`から資格情報、データベース、オプションを取得します。

```ini
DATABASE_URL=postgres://app:secret@db.internal/app
DB_WRITE_URL=postgres://app:secret@writer.db.internal/app
DB_READ_HOSTS=reader-1.db.internal,reader-2.db.internal
```

接続上のすべてのURLは同じデータベースドライバを使用する必要があるため、PostgreSQLのライターとMySQLのレプリカを組み合わせることはできません。名前付き接続の場合は、代わりにその`config.Connection`の`WriteURL`と`ReadHosts`フィールドを設定します。

トランザクション外のselectは、`LockForUpdate`や`SharedLock`で行をロックしない限り、レプリカから読み取ります。それ以外のすべてのステートメントとトランザクション内のすべてのクエリはプライマリを使用します。設定されている場合は`DB_WRITE_URL`、そうでなければ`DATABASE_URL`です。生のクエリ、クエリビルダ、モデルはすべてこのルールに従います。

レプリカはプライマリから一時的に遅れることがあります。そのため、リクエスト、キュー投入されるジョブ、コンソールコマンドが接続に書き込むと、その接続での後続の読み取りはプライマリを使用し、自身の書き込みを必ず読み取ります。それらの読み取りをレプリカに残したい場合は、`DB_STICKY`を`false`に設定するか、名前付き接続の`config.Connection`の`Sticky`フィールドを`config.NeverSticky`に設定します。単一のクエリをプライマリに強制するには（たとえば別のリクエストが先ほど書き込んだ行を読む場合）、コンテキストとして`db.Writer(r)`を渡します。

```go
post, err := db.Table("posts").Find[models.Post](db.Writer(r), id)
```

リクエストの残りではすべての読み取りをプライマリに送るには、リクエストを渡して`db.ReadFromWriter`を呼び出します。

```go
db.ReadFromWriter(r)
```

<a name="preventing-stale-reads-across-requests"></a>
### リクエストをまたいだ古い読み取りの防止

誰かが投稿を編集してブラウザが再読み込みすると、レプリカはまだ古いタイトルを保持しているかもしれません。レプリカが追いつく時間を確保するため、`bootstrap/app.go`の`web`ミドルウェアグループに`PreventStaleDatabaseReads`を追加します。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(middleware.PreventStaleDatabaseReads{})
},
```

リクエストがデフォルトのデータベース接続に書き込み終了してから2秒間、同じセッションの後続リクエストはその接続のプライマリから読み取ります。他の接続での読み取りや他のセッションからのリクエストは通常のルーティングを使用します。書き込みを行ったリクエスト内の読み取りは、`DB_STICKY`を`false`に設定しない限り、すでにプライマリを使用しています。

レプリカの追いつきに通常より時間がかかる場合は、`middleware.PreventStaleDatabaseReads{Window: 5 * time.Second}`でより長いウィンドウを設定します。ミドルウェアは、書き込むルートと読み取るルートの両方で、[セッション開始](session.md#interacting-with-the-session)後に実行される必要があります。

<a name="logging-queries"></a>
## クエリのログ

開発中にアプリケーションが実行する各クエリを確認するには、`LOG_LEVEL`を`debug`に設定します。

```ini
LOG_LEVEL=debug
```

するとLaravelは各クエリをSQLと実行時間とともに[ログ](logging.md)に記録し、バインドされた値は省きます。ハンドラが実行するクエリはリクエストのIDを運ぶため、1つのリクエストが実行したすべてのクエリを見つけられます。

```text
time=2026-11-10T14:03:27.512Z level=DEBUG msg=query sql="select * from users where id = $1" duration_ms=0.42 dialect=postgres request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

<a name="listening-for-queries"></a>
## クエリのリッスン

アプリケーションが実行する各クエリに対して処理を行うには（遅いクエリの報告など）、`bootstrap/app.go`のオプションに`QueryListener`を指定します。

```go
// bootstrap/app.go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/db"
)

func Options() laravel.Options {
	return laravel.Options{
		// …
		QueryListener: func(ctx context.Context, q db.ExecutedQuery) {
			if q.Duration > 500*time.Millisecond {
				slog.WarnContext(
					ctx,
					"slow query",
					"connection", q.Connection,
					"sql", q.SQL,
					"duration", q.Duration,
				)
			}
		},
	}
}
```

Laravelはすべての接続にわたるすべての成功したクエリの後にリスナを呼び出します。これには[トランザクション](#transactions)のbegin、commit、rollback、セーブポイントも含まれます。クエリを実行したコンテキストと`db.ExecutedQuery`を受け取り、`SQL`、`Duration`、`Dialect`、`Connection`（たとえば`default`や`reporting`）を公開します。SQLはプレースホルダを保持しますが、バインドされた値は保持しないため、パスワードやトークンはログに残りません。リスナはクエリが返る前（行を返すクエリでは行が閉じたとき）に実行されるので、速く保ってください。`db.Open`で自分で開く接続には、その`db.Config`の`Listener`フィールドを設定します。

<a name="using-databasesql-directly"></a>
## database/sqlを直接使用する

Laravelがラップしていない機能が必要なときは、`database/sql`自身のメソッドを使用します。`*db.DB`は`ExecContext`、`QueryContext`、`QueryRowContext`、`PrepareContext`を持っているため、それらのメソッドを呼び出すライブラリ（[sqlc](https://sqlc.dev)が生成するコードなど）に渡せます。`db.From`はコンテキストの`*db.DB`を返します。`db.Transaction`内では、その`*db.DB`はトランザクションなので、ライブラリのクエリはトランザクションに参加します。

```go
// sqlcがSQLからqueriesパッケージを生成した
post, err := queries.New(db.From(r)).FindPost(r, id)
```

これらのメソッドはSQLを書かれたとおりにドライバへ送るため、クエリはドライバ自身のプレースホルダを使用します。MySQLとSQLiteでは`?`、PostgreSQLでは`$1`や`$2`のような番号付きです。欠落した行は`*db.NotFoundError`ではなく`sql.ErrNoRows`なので、`errors.Is`で確認し、望むなら`web.Abort(http.StatusNotFound)`を返します。

ライブラリが`*sql.DB`を必要とする場合、`Pool`メソッドがその基底のものを返します。その`*sql.DB`でのクエリはLaravelのクエリリスナをスキップし、トランザクションにも決して参加しません。トランザクションで`Pool`を呼んだ場合でもです。

<a name="testing"></a>
## テスト

データベースに触れるテストには、クエリするテーブルと毎回のクリーンな状態が必要です。新しいアプリケーションは`tests/tests.go`で[`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database)を渡すため、各テストは独自のデータベースの隣にデータベース（`laravel_test_1`など）を取得し、[マイグレーション](migrations.md)によって構築され、テスト終了時にロールバックされるトランザクション内で実行されます。テストのリクエストと、`client.Context()`で呼び出すコードはそのトランザクション内で実行されます。テストでのデータベースアサーション、シーディング、データベースのリフレッシュの完全な概要は、テストガイドの[データベースのテスト](testing.md#testing-the-database)の節を確認してください。
