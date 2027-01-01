# データベース：シーディング

- [イントロダクション](#introduction)
- [シーダの記述](#writing-seeders)
    - [シーダの配置場所](#where-seeders-live)
    - [モデルファクトリの使用](#using-model-factories)
    - [他のシーダの呼び出し](#calling-other-seeders)
    - [モデルイベントのミュート](#muting-model-events)
    - [再実行できるシーダ](#seeders-you-can-run-again)
- [シーダの実行](#running-seeders)
    - [マイグレーション後のシーディング](#seeding-after-migrating)
    - [接続の選択](#choosing-a-connection)
    - [本番環境でシーダの実行を強制する](#forcing-seeders-to-run-in-production)
- [テストでのシーディング](#seeding-in-tests)

<a name="introduction"></a>
## イントロダクション

Laravelには、シーダを使ってデータベースにテストデータを投入する機能があり、マイグレーションの実行直後に、テスト用アカウント、サンプルレコード、基準となる参照データを用意できます。

シーダは、データベースに初期データやテストデータを投入するための名前付き関数です。新しいアプリケーションでは、シーダを`database/seeders/seeders.go`に列挙し、`db:seed`はリスト内のすべてのシーダを順番に実行します。たとえば、このシーダは新しいアプリケーションに含まれる`User` [ファクトリ](factories.md)を使ってテストユーザーを作成します。

```go
// database/seeders/seeders.go
package seeders

import (
	"context"

	laravel "go.laravel.com"

	"app/database/factories"
	"app/models"
)

var All = []laravel.Seeder{
	{Name: "users", Run: users},
}

func users(ctx context.Context) error {
	_, err := factories.User.Create(ctx, func(user *models.User) {
		user.Name = "Test User"
		user.Email = "test@example.com"
	})

	return err
}
```

データベースにリスト内のすべてのシーダのデータを投入するには、`db:seed`コマンドを実行します。

```shell
laravel db:seed
```

<a name="writing-seeders"></a>
## シーダの記述

シーダの`Run`関数はコンテキストを受け取り、エラーを返します。コンテキストはシーディング実行のトランザクションを引き継ぐため、その`ctx`で書き込んだすべての行は、実行の残りの部分と一緒にコミットまたはロールバックされます。シーダ内では、[モデル](models.md)、[クエリビルダ](queries.md)、生のSQL、または[モデルファクトリ](factories.md)を使って行を書き込めます。シーダの`Name`は、そのシーダだけを実行するために`db:seed`に渡す名前です。たとえば、このシーダはアプリケーションのデフォルトのロールを作成します。

```go
// database/seeders/roles.go
package seeders

import (
	"context"

	"go.laravel.com/db"
)

func roles(ctx context.Context) error {
	_, err := db.Table("roles").InsertOrIgnore(ctx,
		db.Values{"name": "admin"},
		db.Values{"name": "editor"},
		db.Values{"name": "viewer"},
	)

	return err
}
```

`InsertOrIgnore`は既に存在する行をスキップする（`name`に一意インデックスがあると仮定）ため、このシーダを再実行しても重複したロールは挿入されません。

シーダの`ctx`は[コンソールコマンド](console.md)と同様にアプリケーションの他の部分にも届くため、シーダ内で`config.From(ctx)`、`storage.From(ctx)`、およびモデルを呼び出せます。

```go
disk := storage.From(ctx)
```

<a name="where-seeders-live"></a>
### シーダの配置場所

新しいアプリケーションでは、各シーダに`database/seeders`内の専用ファイルを与え、`database/seeders/seeders.go`の`All`にそれらを列挙します。シーダを追加するには2つの手順が必要です。関数を書き、`All`に追加します。`db:seed`はリストの順番にシーダを実行するため、必要な行を持つシーダの後に配置してください。

```go
// database/seeders/seeders.go
var All = []laravel.Seeder{
	{Name: "users", Run: users},
	{Name: "roles", Run: roles},
	{Name: "posts", Run: posts},
}
```

新しいアプリケーションは`bootstrap/app.go`でリストをLaravelに渡します。

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Migrations: migrations.All,
	Seeders:    seeders.All,
}
```

インストールした[パッケージ](packages.md#seeders)が独自のシーダを追加する場合があります（請求パッケージのプランなど）。`db:seed`はパッケージのシーダをあなたのシーダより先に実行するため、あなたのシーダはそれらの行を利用できます。

<a name="using-model-factories"></a>
### モデルファクトリの使用

数十件のレコードのカラムを手作業で書き出すのはすぐに面倒になります。シーダ内で[モデルファクトリ](factories.md#using-factories-in-seeders)を使って現実的なテストデータを生成できます。たとえば、このシーダは`User`ファクトリと、ファクトリガイドにあるような`Post`ファクトリを使って、公開済みの投稿を5件ずつ持つユーザーを10人作成します。

```go
// database/seeders/posts.go
package seeders

import (
	"context"

	"app/database/factories"
)

func posts(ctx context.Context) error {
	published := factories.Post.State(factories.Published)

	_, err := factories.User.Has(5, published).CreateMany(ctx, 10)

	return err
}
```

モデルとして返す必要のない数千行をシーディングする場合は、`CreateMany`ではなくファクトリで[`InsertMany`](factories.md#inserting-many-rows)を呼び出します。これはモデルごとに1回挿入するのではなく、各文で多数の行を書き込みます。

<a name="calling-other-seeders"></a>
### 他のシーダの呼び出し

シーダが、別のシーダが書き込む行を必要とする場合、その別のシーダを先に実行できます。受け取った`ctx`と、もう一方のシーダの名前を指定して`laravel.CallSeeder`を呼び出します。そのシーダの行は実行のトランザクションに加わります。

各シーダは、`All`に列挙され、他のシーダからも呼び出された場合でも、`db:seed`の実行ごとに最大1回だけ実行されます。つまり、シーダは依存するシーダを重複レコードを作成せずに安全に呼び出せます。たとえば、`comments`は`posts`シーダを呼び出すため、`db:seed comments`を単独で実行しても、コメントする対象の投稿が存在します。次に、[ファクトリガイドのモデルのリサイクルの節](factories.md#recycling-models)にあるような`Comment`ファクトリを使って、既存のユーザーと投稿に300件のコメントを分散させます。

```go
// database/seeders/comments.go
package seeders

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/model"

	"app/database/factories"
	"app/models"
)

func comments(ctx context.Context) error {
	if err := laravel.CallSeeder(ctx, "posts"); err != nil {
		return err
	}

	users, err := model.Query[models.User]().Get(ctx)
	if err != nil {
		return err
	}

	posts, err := model.Query[models.Post]().Get(ctx)
	if err != nil {
		return err
	}

	return factories.Comment.Recycle(users, posts).InsertMany(ctx, 300)
}
```

異なる引数で複数回実行する再利用可能なヘルパが必要な場合（サイズの異なる2つのチームを作成するなど）は、シーダではなく`ctx`とその値を受け取る通常の関数を書き、シーダから呼び出してください。その書き込みも実行のトランザクションに加わります。

<a name="muting-model-events"></a>
### モデルイベントのミュート

開発用データをシーディングするとき、通常はウェルカムメールなどの副作用を引き起こすモデルイベントを発火させたくありません。`database/seeders/seeders.go`でシーダに`WithoutEvents: true`を設定すると、シーダ全体で[モデルイベント](models.md#muting-events)をミュートできます。または、個々の書き込みを`event.Muted(ctx)`で包みます。

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"go.laravel.com/event"

	"app/database/factories"
)

func users(ctx context.Context) error {
	_, err := factories.User.CreateMany(event.Muted(ctx), 50)

	return err
}
```

モデル[フック](models.md#hooks)は引き続き実行されるため、`Creating`フックで設定されるフィールド（スラッグなど）も引き続き設定されます。シーダが呼び出すシーダもミュートするには、`laravel.CallSeeder`に`event.Muted(ctx)`を渡します。

<a name="seeders-you-can-run-again"></a>
### 再実行できるシーダ

イントロダクションの`users`シーダを2回実行すると、テストユーザーが既に存在するため、`email`カラムの一意インデックスで失敗します。ローカル開発中は、`migrate:fresh --seed`が空のデータベースから開始することでこれを回避します。本番環境で実行する予定のシーダ（デフォルトのロールを追加するシーダなど）は、[`model.FirstOrCreate`](models.md#finding-or-creating-models)、`model.UpdateOrCreate`、`model.Upsert`、または`InsertOrIgnore`（上記の`roles`シーダのように）を使って再実行できるようにしてください。

たとえば、このバージョンの`users`シーダはメールアドレスでテストユーザーを検索し、一致する行がない場合にのみ、両方の値セットからユーザーを作成します。

```go
password, err := hash.Make(ctx, "password")
if err != nil {
	return err
}

_, _, err = model.FirstOrCreate[models.User](ctx,
	db.Values{"email": "test@example.com"},
	db.Values{"name": "Test User", "password": password},
)
```

アプリケーションがリクエストを処理する前に必要とする行は、代わりに[マイグレーション](migrations.md)に含めてください。そうすれば、デプロイの一環として、すべてのデータベースで一度だけ書き込まれます。

<a name="running-seeders"></a>
## シーダの実行

`db:seed`を実行すると`All`内のすべてのシーダを実行します。シーダの名前を渡すと、そのシーダだけを実行します。

```shell
laravel db:seed
laravel db:seed posts
```

`db:seed`は各シーダを完了時に実行時間とともに表示します。[別のシーダを呼び出す](#calling-other-seeders)シーダは、呼び出したシーダの後に完了します。

```text
◆ roles  2.1ms
◆ posts  118.0ms
◆ comments  41.6ms
◆ Database seeded.
```

Laravelは各`db:seed`の実行を単一のトランザクションで包むため、いずれかのシーダが失敗すると、実行で書き込まれたすべてをロールバックします。MySQLとMariaDBでは、`TRUNCATE`や`CREATE TABLE`のようにテーブルを変更する文はトランザクションを早めにコミットするため、その前に書き込まれた行は保持されます。

外部キー制約によって挿入の順序が難しい場合は、書き込みを[`schema.WithoutForeignKeyConstraints`](schema.md#turning-foreign-key-checks-off)で包みます。PostgreSQLでは、これは`.Deferrable()`で作成された外部キーにのみ適用されます。

<a name="seeding-after-migrating"></a>
### マイグレーション後のシーディング

1つのコマンドで開発用データベースを再構築してシードするには、`migrate:fresh`に`--seed`を渡すか、`--seeder`にシーダの名前を渡してそのシーダだけを実行します。`migrate`コマンドも同じオプションを受け付けます。

```shell
laravel migrate:fresh --seed
laravel migrate:fresh --seeder posts
```

<a name="choosing-a-connection"></a>
### 接続の選択

シーダは、`--database`で別の[接続](database.md#using-more-than-one-database)を指定しない限り、デフォルトのデータベースに書き込みます。コマンドの実行中、シーダの`ctx`はその接続上のトランザクションを引き継ぐため、モデルとクエリはそこに書き込みます。

```shell
laravel db:seed --database reporting
```

<a name="forcing-seeders-to-run-in-production"></a>
### 本番環境でシーダの実行を強制する

シーディングはデータを変更または置換する可能性があるため、`db:seed`は本番環境で確認を求めます。プロンプトなしで実行するには`--force`を渡します（デプロイスクリプトなど）。サーバでは、`laravel`の代わりにコンパイル済みのバイナリを実行します。

```shell
./app db:seed roles --force
```

<a name="seeding-in-tests"></a>
## テストでのシーディング

テストスイート内でシーダを実行するには（1つのテストで、またはテストデータベースのコピーごとに1回）、[テストガイドのデータベースのシードに関する節](testing.md#seeding-the-database)を参照してください。
