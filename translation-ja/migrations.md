# データベース：マイグレーション

- [イントロダクション](#introduction)
- [マイグレーションの生成](#generating-migrations)
- [マイグレーションの構造](#migration-structure)
    - [フレームワークのテーブル](#framework-tables)
    - [実行済みのマイグレーションを変更する](#changing-a-migration-that-has-run)
    - [トランザクションなしでマイグレーションを実行する](#running-a-migration-without-a-transaction)
    - [複数のデータベースへの対応](#supporting-several-databases)
- [マイグレーションの実行](#running-migrations)
    - [存在しないデータベースの作成](#creating-a-missing-database)
    - [実行済みのマイグレーションを確認する](#checking-which-migrations-have-run)
    - [データベースの再構築](#rebuilding-the-database)
    - [接続の選択](#choosing-a-connection)
    - [本番環境でのマイグレーションの実行](#running-migrations-in-production)
- [マイグレーションの登録](#registering-migrations)
    - [パッケージのマイグレーション](#package-migrations)
- [マイグレーションのスカッシュ](#squashing-migrations)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

マイグレーションはデータベースのバージョン管理のようなものです。チームでスキーマをコードとして定義し、共有できるようにします。変更を取得した後にローカルのデータベースへカラムを追加するようチームメートに伝えなければならなかった経験があれば、マイグレーションが解決する問題に直面したことになります。

各マイグレーションは`database/migrations`にあるGo関数で、[スキーマビルダ](schema.md)またはSQLを使ってスキーマを変更します。Laravelは実行した各マイグレーションを`migrations`テーブルに記録するので、`migrate`コマンドはデータベースがまだ見ていないものだけを実行します。マイグレーションはアプリケーションのバイナリにコンパイルされるため、デプロイされたサーバはソースファイルなしで実行できます。

<a name="generating-migrations"></a>
## マイグレーションの生成

`make:migration`コマンドを使ってマイグレーションを生成できます。`database/migrations`に現在のUTC時刻で始まる名前のファイルを書き出すので、マイグレーションは作成した順に実行されます。

```shell
laravel make:migration create_posts_table
```

このコマンドは新しいマイグレーションを`database/migrations/migrations.go`の`All`リストにも追加します。アプリケーションはこのリストからマイグレーションを見つけます。このリストの詳細は[マイグレーションの登録](#registering-migrations)の節を参照してください。

`make:migration`はマイグレーションの名前からテーブルと、そのマイグレーションがテーブルを作成するかを推測します。`create_posts_table`や`create_posts`のような名前は、`id`とタイムスタンプを持つ新しい`posts`テーブルでマイグレーションを始めます。一方、`add_slug_to_posts_table`のような名前は、`posts`の空の`schema.Alter`で始め、末尾の`_to_`、`_from_`、`_in_`の後ろからテーブル名を取ります。

名前からテーブルが分からない場合、生成されたマイグレーションは空の状態で始まります。テーブルは自分で指定することもでき、新しいテーブルなら`--create=posts`、既存のテーブルなら`--table=posts`を使います。

```shell
laravel make:migration add_featured_flag --table=posts
```

<a name="migration-structure"></a>
## マイグレーションの構造

各マイグレーションはコンテキストを受け取りエラーを返す関数で、Laravelはデータベースごとに1回呼び出します。`make:migration`はマイグレーションの名前から関数名を作るので、`create_posts_table`は`createPostsTable`になります。たとえば次のマイグレーションは[スキーマビルダ](schema.md)を使って`posts`テーブルを作成し、PostgreSQL、MySQL、MariaDB、SQLite向けの適切なSQLを書き出します。

```go
// database/migrations/2026_11_10_120000_create_posts_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostsTable(ctx context.Context) error {
	return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
		table.ID()
		table.ForeignID("user_id").Constrained().CascadeOnDelete()
		table.String("title")
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

テーブルに追加できるすべてのカラム型、インデックス、制約は[スキーマビルダガイド](schema.md)を参照してください。マイグレーションはアプリケーションの他の部分と同じように、[`db.Exec`](database.md#running-queries)、[クエリビルダ](queries.md)、または[モデル](models.md)でデータベースへクエリを実行することもできます（たとえば既存の行の新しいカラムを埋めるためなど）。

Laravelは各マイグレーションと`migrations`テーブルへのその行を、マイグレーションの`ctx`が運ぶ1つのトランザクションで実行します。`ctx`で実行するすべてのスキーマビルダの呼び出し、クエリ、モデルの書き込みはそのトランザクションに加わります。PostgreSQLとSQLiteでは、失敗したマイグレーションは中途半端なスキーマ変更を残さずにきれいにロールバックされるので、マイグレーションを修正して`migrate`を再実行できます。

MySQLとMariaDBはテーブルを変更する文（`CREATE TABLE`など）を実行するたびにトランザクションをコミットするので、これらのデータベースで失敗したマイグレーションは、それ以前の文を適用したままにする可能性があります。MySQLとMariaDBで半端に適用されたマイグレーションを避けるには、テーブルの変更ごとに別のマイグレーションに分けてください。

<a name="framework-tables"></a>
### フレームワークのテーブル

Laravelのデータベースドライバの中には、めったに変更しないテーブルにデータを保持するものがあります。たとえば`database`キャッシュストアの`cache`テーブルや、`database`キュードライバの`jobs`テーブルです。アプリケーションで各ドライバのカラムを書き出す代わりに、ドライバのマイグレーションヘルパを`database/migrations/migrations.go`の`Run`に直接渡せます。

```go
// database/migrations/migrations.go
package migrations

import (
	"go.laravel.com/cache"
	"go.laravel.com/db"
	"go.laravel.com/queue"
)

var All = []db.Migration{
	{Name: "0001_01_01_000001_create_cache_table", Run: cache.CreateTables},
	{Name: "0001_01_01_000002_create_jobs_table", Run: queue.CreateTables},
}
```

| ヘルパ | 作成するテーブル |
| --- | --- |
| `auth.CreateTokensTable` | [パーソナルアクセストークン](api-authentication.md#the-tokens-table)のテーブル |
| `cache.CreateTables` | [キャッシュストア](cache.md#the-database-store)の`cache`と`cache_locks`テーブル |
| `feature.CreateTable` | [機能フラグストア](feature-flags.md#the-features-table)の`features`テーブル |
| `queue.CreateTables` | [キュー](queues.md#the-jobs-table)の`jobs`、`failed_jobs`、`job_batches`、`job_batch_jobs`テーブル |
| `session.CreateTable` | [セッションドライバ](session.md#the-database-session-table)の`sessions`テーブル |
| `workflow.CreateTables` | [ワークフローストア](workflows.md#the-workflow-tables)の5つの`workflow_*`テーブル |

これらのテーブルの1つを後からカスタマイズしたい場合（インデックスやカラムの追加など）は、そのマイグレーションが実行された後に新しい前進方向のマイグレーションを書いてください。

<a name="changing-a-migration-that-has-run"></a>
### 実行済みのマイグレーションを変更する

マイグレーションは前進するだけです。`down`関数やロールバックコマンドはありません。本番環境でのスキーマ変更のロールバックは、テーブルやカラムを削除すると本番データを失う危険があるため、しばしば安全ではありません。稼働中のアプリケーションで以前のマイグレーションが行ったことを変更または取り消すには、新しいマイグレーションを書きます。たとえば以前のマイグレーションが追加したカラムを削除するものなどです。

```go
// database/migrations/2026_11_12_090000_drop_posts_published_at.go
func dropPostsPublishedAt(ctx context.Context) error {
	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.DropColumn("published_at")
	})
}
```

Laravelは各マイグレーションを、`All`のエントリが与える`Name`で追跡します。`make:migration`はこれをファイル名から`.go`を除いたものに設定します。共有または本番環境でマイグレーションが実行された後は、それを編集したり名前を変更したりしないでください。編集したマイグレーションは再実行されず、名前を変更したマイグレーションは2回実行されます。

> [!NOTE]
> ローカル開発中で、アプリケーションが起動する前、または新しいマイグレーションがデプロイされる前は、テーブルの既存のマイグレーションを直接編集し、[`migrate:fresh`](#rebuilding-the-database)を実行してローカルデータベースを最初から再構築できます。

<a name="running-a-migration-without-a-transaction"></a>
### トランザクションなしでマイグレーションを実行する

トランザクション内では実行できない文があります。PostgreSQLでの[`Online`](schema.md#changing-large-tables)インデックス構築などです。また、大量のバックフィルは1つの長いトランザクションを開いたままにするのではなく、バッチごとにコミットする必要がよくあります。自動トランザクションなしでマイグレーションを実行するには、`All`のそのエントリで`NoTransaction`を設定します。

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// …
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

マイグレーションの`ctx`はトランザクションの代わりに接続プールを運びます。たとえばこのマイグレーションは、PostgreSQLで`posts`への書き込みをブロックせずにインデックスを構築します。

```go
// database/migrations/2026_11_10_160000_index_posts_slug.go
func indexPostsSlug(ctx context.Context) error {
	// 同時実行の構築が失敗すると無効なインデックスが残るので、再試行する前に削除する。
	if _, err := db.Exec(ctx, "drop index concurrently if exists posts_slug_index"); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Index("slug").Online()
	})
}
```

各文はすぐにコミットされ、Laravelは関数が`nil`を返したときにマイグレーションを記録します。トランザクションなしのマイグレーションが途中で失敗すると、すでに実行された文は適用されたまま残り、次の`migrate`はマイグレーション全体を最初から再実行します。このようなマイグレーションは2回実行しても安全なように書いてください（たとえば上記の`if exists`を使うなど）。

<a name="supporting-several-databases"></a>
### 複数のデータベースへの対応

ほとんどのアプリケーションは単一のデータベースを対象にしますが、[パッケージ](#package-migrations)はアプリケーションがどのデータベースを使っていても実行できるマイグレーションを同梱することがよくあります。スキーマビルダは移植可能なスキーマ定義を翻訳してくれますが、Laravelは`db.Exec`に渡したSQLを書いたとおりに送ります。マイグレーションが特定のデータベース向けのSQLを必要とする場合は、`db.From(ctx).Dialect()`で接続のダイアレクトを確認してください。

```go
// database/migrations/2026_11_11_090000_index_published_posts.go
func indexPublishedPosts(ctx context.Context) error {
	var query string

	switch db.From(ctx).Dialect() {
	case db.Postgres, db.SQLite:
		query = "create index posts_published_at_index on posts (published_at) " +
			"where published_at is not null"
	case db.MySQL, db.MariaDB:
		// MySQLとMariaDBには部分インデックスがないので、すべての行にインデックスを付ける。
		query = "create index posts_published_at_index on posts (published_at)"
	}

	_, err := db.Exec(ctx, query)

	return err
}
```

<a name="running-migrations"></a>
## マイグレーションの実行

まだ実行されていないすべてのマイグレーションを実行するには、`migrate`コマンドを使います。

```shell
laravel migrate
```

`migrate`は最初の実行時に`migrations`テーブルを作成し、続いて保留中のマイグレーションを名前順に実行します。マイグレーションが失敗すると、`migrate`は停止し、その原因となったSQLとともにデータベースのエラーを表示します。その前のマイグレーションは適用されたまま残るので、失敗したマイグレーションを修正したら、残りを実行するために`migrate`を再度実行してください。

<a name="creating-a-missing-database"></a>
### 存在しないデータベースの作成

新しいマシンでは、`DATABASE_URL`がまだ存在しないデータベースを指していることがあります。PostgreSQL、MySQL、MariaDBでは、`migrate`と`migrate:fresh`がその作成を提案します。または`--force`を渡すと確認なしで作成します。LaravelはURLの認証情報で接続するので、URLのユーザーにはデータベースを作成する権限が必要です。

SQLiteは、ファイルのディレクトリが存在する限り、アプリケーションが最初に開いたときにデータベースファイル自体を作成します。[データベースガイド](database.md#sqlite)に示すとおりです。

<a name="checking-which-migrations-have-run"></a>
### 実行済みのマイグレーションを確認する

`migrate:status`はすべてのマイグレーションと、実行済みかどうかを一覧表示します。`migrate`を実行するたびに、それが実行するマイグレーションは同じバッチ番号を共有します。

```text
Migration                                Batch  Status
2026_09_01_120000_create_audits_table    1      ran, not registered
2026_10_20_090000_create_teams_table     1      ran
2026_10_21_110000_add_team_to_users             pending, out of order
2026_10_27_143000_create_posts_table     2      ran
2026_10_28_101500_create_comments_table         pending
```

`pending, out of order`は、すでに実行されたものより古い保留中のマイグレーション（別のブランチからマージしたマイグレーションなど）を示し、`migrate`はそれでもそれを実行します。`ran, not registered`は、データベースが実行したが`All`がリストしなくなったマイグレーション（通常は名前を変更したり削除したりしたため）を示します。

`database/migrations`に、`All`がリストしていないマイグレーションファイルがある場合（手で追加したものなど）、`migrate:status`はそのことを警告します。`migrate`は`All`に追加するまでそのファイルを実行しないからです。

<a name="rebuilding-the-database"></a>
### データベースの再構築

ローカル開発中に、データベースを最初から再構築したいことがあります。`migrate:fresh`コマンドはデータベース内のすべてのテーブルとビューを削除し、すべてのマイグレーションを最初から実行します。PostgreSQLでは、サーチパス上のスキーマにあるマテリアライズドビュー、外部テーブル、関数、プロシージャ、集約、カスタム型（enumを含む）、ドメイン、シーケンスも削除しつつ、インストール済みの拡張（`citext`やPostGISなど）とそのオブジェクトはそのまま残します。

```shell
laravel migrate:fresh
```

`migrate:fresh`は、どのマイグレーションも作成していないテーブルも含めて、データベース内のすべてのテーブルを削除するので、他のアプリケーションが共有しているデータベースに対して実行しないでください。

再構築の直後にデータベースをシードしたい場合は、`--seed`を渡して[シーダ](seeding.md)を実行するか、`--seeder=posts`を渡して名前で1つのシーダを実行します。

```shell
laravel migrate:fresh --seed
```

<a name="choosing-a-connection"></a>
### 接続の選択

マイグレーションはデフォルトのデータベース（`DATABASE_URL`が指すもの）で実行されます。ただし、`migrate`、`migrate:fresh`、`migrate:status`に`--database`を渡して[別の接続](database.md#using-more-than-one-database)の名前（レポート用データベースなど）を指定した場合は除きます。

```shell
laravel migrate --database reporting
```

マイグレーションの`ctx`はその接続を運ぶので、マイグレーション内のスキーマビルダと`db.Exec`の呼び出しもその接続を対象にします。各接続は独自の`migrations`テーブルを持つので、各データベースは実行したマイグレーションを記録します。

<a name="running-migrations-in-production"></a>
### 本番環境でのマイグレーションの実行

マイグレーションは本番データを変更または削除できるため、`migrate`と`migrate:fresh`は`APP_ENV`が`production`のとき、または設定されていないときに確認を求めます。プロンプトなしで実行するには`--force`を渡します（デプロイスクリプトなどで）。`--force`なしでは、プロンプトに答える端末がないデプロイスクリプトは、マイグレーションを実行するのではなく失敗します。サーバ上では`laravel`ではなくコンパイル済みのバイナリを直接実行してください。

```shell
./app migrate --force
```

複数のサーバにデプロイする場合は、1つのサーバまたはデプロイステップから`migrate`を実行してください。2つのサーバが同時に実行してしまった場合でも、`migrate`は実行中にデータベースのロックを保持するので、各マイグレーションは依然として1回だけ実行されます。

> [!NOTE]
> [Laravel Cloud](https://laravel.com/cloud)にデプロイする場合は、デプロイコマンドに`./app migrate --force`を入れてください。Cloudはインスタンスの数に関係なくデプロイごとに1回実行するので、自分で調整する必要はありません。

<a name="registering-migrations"></a>
## マイグレーションの登録

Goは実行時にディレクトリ内の関数を発見できないので、`database/migrations/migrations.go`が`All`にマイグレーションをリストし、`make:migration`が新しいマイグレーションをリストの末尾に追加します。

```go
// database/migrations/migrations.go
package migrations

import "go.laravel.com/db"

// Allはアプリケーションのマイグレーションで、migrateはそれを名前順に実行する。
var All = []db.Migration{
	{Name: "2026_11_10_120000_create_posts_table", Run: createPostsTable},
	{Name: "2026_11_10_160000_index_posts_slug", Run: indexPostsSlug, NoTransaction: true},
}
```

新しいアプリケーションはこのリストを`bootstrap/app.go`でLaravelに渡すので、`All`のすべてのマイグレーションが自動的に実行されます。

```go
return laravel.Options{
	// …
	Migrations: migrations.All,
}
```

`migrate`は`All`での順序にかかわらずマイグレーションを名前順に実行するので、別のブランチからマージしたマイグレーションはリストのどこにあっても構いません。2つのマイグレーションが同じ名前を共有している場合、`migrate`は実行を拒否します。

<a name="package-migrations"></a>
### パッケージのマイグレーション

パッケージは独自のマイグレーションを同梱できます（課金パッケージが請求書を保存するテーブルなど）。それらは[`Register`メソッド](packages.md#the-register-method)から追加します。Laravelはパッケージのマイグレーションをアプリケーションのマイグレーションと並べて、名前順に実行します。

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Migrations(migrations.All...)

	return nil
}
```

パッケージは独自の`migrations`パッケージにマイグレーションを保持し、そこにアプリケーションと同じような`All`リストを持ちます。詳しくは[パッケージ開発ガイドのマイグレーションの節](packages.md#migrations)を参照してください。

<a name="squashing-migrations"></a>
## マイグレーションのスカッシュ

アプリケーションを構築するにつれて、`database/migrations`ディレクトリには何百ものマイグレーションが溜まり、新しいデータベース（テストデータベースを含む）はすべてそれを実行しなければならなくなります。必要であれば、`schema:dump`コマンドでマイグレーションを単一のSQLファイルにスカッシュできます。

```shell
laravel schema:dump

# データベーススキーマをダンプし、それに含まれるマイグレーションを削除する
laravel schema:dump --prune
```

このコマンドを実行すると、Laravelはデータベースのスキーマとその`migrations`テーブルの行を`database/schema/<connection>-schema.sql`に書き込みます。デフォルト接続ではこのファイルは`database/schema/default-schema.sql`です（`DB_CONNECTION`が名前付きの[接続](database.md#using-more-than-one-database)を選択している場合は`<name>-schema.sql`）。別の接続をダンプするには`--database`、ファイルを別の場所に書き出すには`--path`、`migrations`テーブルの行を省くには`--without-migration-data`を渡します。

`--prune`を渡すと、`database/migrations`のマイグレーションファイルが削除され（`migrations.go`と`_test.go`ファイルはそのまま残ります）、パッケージがコンパイルし続けるように`All`が空になります。

`migrations`テーブルが空のデータベース（新しいデータベース、または`migrate:fresh`の直後）で`migrate`を実行すると、Laravelはまず接続のスキーマファイルを読み込み、その後ダンプ以降に追加されたマイグレーションを実行します。`migrate:status`はスカッシュされたマイグレーションを表から省き、1行にまとめて示します。

```text
Migration                              Batch  Status
2026_11_20_090000_add_avatar_to_users         pending

42 migrations are squashed into the schema dump.
```

新しいアプリケーションは`database/schema`を`database/schema/schema.go`に埋め込み、`bootstrap/app.go`でLaravelに渡すので、コンパイル済みのバイナリだけを実行するサーバもダンプから新しいデータベースを構築できます。

```go
return laravel.Options{
	// …
	Migrations: migrations.All,
	Schema:     schema.Dumps,
}
```

スキーマをダンプした後は、マイグレーションを追加した後と同じようにバイナリを再ビルドしてください。ある接続用の埋め込みダンプが存在しない場合、Laravelは代わりに`database/schema/<connection>-schema.sql`をディスクから読み込みます。`migrate`または`migrate:fresh`に`--schema-path`を渡すと特定のファイルを読み込めます。`--schema-only`を渡すと、保留中のマイグレーションを実行せずにスキーマだけを読み込みます。

スキーマファイルはソース管理にコミットしてください。チームの他の開発者がアプリケーションの初期データベース構造をすぐに作成できるようになります。

テストはデフォルト接続のスキーマファイルも読み込みます。テストがローカル開発とは別のデータベースドライバを使う場合（PostgreSQLで開発しているのにSQLiteを使うなど）は、`bootstrap/app.go`で専用の[接続](database.md#defining-more-connections)を定義して、独自のスキーマファイルを持たせてください。

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"testing": {
			URL: env.String("TESTING_DATABASE_URL", "sqlite:database/testing.sqlite"),
		},
	}
}
```

その接続を[`.env.testing`](testing.md#configuring-your-tests)で選択します。

```ini
DB_CONNECTION=testing
```

次に両方の接続をダンプし、`laraveltest.RefreshDatabase`が各テストデータベースに`database/schema/testing-schema.sql`を読み込むようにします。

```shell
laravel schema:dump
laravel migrate --database=testing
laravel schema:dump --database=testing --prune
```

> [!WARNING]
> マイグレーションのスカッシュはPostgreSQL、MySQL、MariaDB、SQLiteをサポートし、データベースのコマンドラインクライアント（`pg_dump`と`psql`、`mysqldump`と`mysql`、または`sqlite3`）を使用します。スキーマをダンプまたは読み込むすべてのマシン（CIと本番サーバを含む）にクライアントをインストールしてください。メモリ内のSQLiteテストデータベースはクライアントなしでスキーマファイルを直接読み込みます。

<a name="testing"></a>
## テスト

テストの前にマイグレーションを実行するには、新しいアプリケーションがするように、テストクライアントを構築するときに[`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database)を渡します。Laravelはマイグレーション済みのテストデータベースを実行間で保持し、コードまたはスキーマファイルが変更されるたびに、[スキーマファイル](#squashing-migrations)とすべてのマイグレーションからそれを再構築するので、テストデータベースを自分でマイグレーションする必要はありません。
