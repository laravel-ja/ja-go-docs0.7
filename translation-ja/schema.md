# データベース：スキーマビルダ

- [イントロダクション](#introduction)
- [テーブル](#tables)
    - [テーブルの作成](#creating-tables)
    - [テーブルの変更](#changing-tables)
    - [テーブルのリネームと削除](#renaming-and-dropping-tables)
    - [テーブルオプション](#table-options)
- [カラム](#columns)
    - [カラムの型](#column-types)
    - [カラム修飾子](#column-modifiers)
    - [デフォルト値](#defaults)
    - [生成カラム](#generated-columns)
    - [カラムの変更](#changing-columns)
    - [カラムのリネームと削除](#renaming-and-dropping-columns)
- [インデックス](#indexes)
    - [インデックスの作成](#creating-indexes)
    - [インデックスのリネームと削除](#renaming-and-dropping-indexes)
- [外部キー](#foreign-keys)
    - [外部キーチェックをオフにする](#turning-foreign-key-checks-off)
- [チェック制約](#check-constraints)
- [ベクトルカラム](#vector-columns)
- [大きなテーブルの変更](#changing-large-tables)
- [スキーマの検査](#inspecting-the-schema)

<a name="introduction"></a>
## イントロダクション

各データベースは `CREATE TABLE` と `ALTER TABLE` の綴りが少しずつ異なるので、PostgreSQL向けにSQLで書いたテーブルは、同僚のラップトップ上のSQLiteデータベースでは動かないことがあります。Laravelのスキーマビルダを使えば、テーブル、カラム、インデックスをGoで一度だけ記述できます。あとはLaravelがデータベース向けのSQLを書くので、同じコードがPostgreSQL、MySQL、MariaDB、SQLiteで動きます。

スキーマビルダはほとんどの場合、[マイグレーション](migrations.md)で使います。`schema`パッケージの関数は、`ctx`が実行されるデータベースのテーブルを変更します。マイグレーションでは、それがマイグレーションのトランザクションです。たとえば次のマイグレーションは、`posts`テーブルを記述する関数を`schema.Create`に渡しています。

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
		table.String("slug").Unique()
		table.Text("body").Nullable()
		table.Timestamp("published_at").Nullable()
		table.Timestamps()

		table.Index("user_id", "published_at")
	})
}
```

`schema`パッケージの各関数は呼び出した時点で変更を実行し、エラーを返します。そのため、複数の変更を行うマイグレーションは、次の変更を行う前に各エラーをチェックします。

```go
if err := schema.DropIfExists(ctx, "drafts"); err != nil {
	return err
}

return schema.Rename(ctx, "articles", "posts")
```

<a name="tables"></a>
## テーブル

<a name="creating-tables"></a>
### テーブルの作成

新しいテーブルを作成するには、テーブル名と関数を`schema.Create`に渡します。関数は`*schema.Blueprint`を受け取り、テーブルのカラム、インデックス、外部キーをブループリントに追加します。

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("name")
	table.String("airline")
	table.Timestamps()
})
```

<a name="changing-tables"></a>
### テーブルの変更

すでに存在するテーブルを変更するには、同じ形の関数を指定して`schema.Alter`を呼び出します。`Alter`は定義した各カラムをテーブルに追加し、`RenameColumn`や`DropColumn`のようなメソッドはテーブルがすでに持つカラムを変更します。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.Integer("votes").Default(0)
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags")
})
```

SQLiteは、カラムの変更や削除、外部キーの追加など、一部の変更をその場では実行できません。そうした変更では、Laravelがテーブルを再構築し、その行とインデックスを保ちます。

<a name="renaming-and-dropping-tables"></a>
### テーブルのリネームと削除

テーブルに新しい名前を付けるには`schema.Rename`を呼び出します。テーブルとその行を削除するには`schema.Drop`または`schema.DropIfExists`を呼び出します。

```go
if err := schema.Rename(ctx, "articles", "posts"); err != nil {
	return err
}

return schema.Drop(ctx, "legacy_posts")
```

`Drop`はテーブルが存在しないときエラーを返し、`DropIfExists`は返しません。テーブルをリネームしてもそのインデックスや外部キーはリネームされないので、後のマイグレーションでは`articles_user_id_foreign`のような古い名前でそれらを削除します。

<a name="table-options"></a>
### テーブルオプション

次のオプションは`Create`内のブループリントで設定できます。MySQLとMariaDBはすべてを使用し、他のデータベースはサポートしないオプションを無視します。

| メソッド | 効果 |
| --- | --- |
| `table.Temporary()` | このデータベースセッションだけが見える一時テーブルを作成する |
| `table.Engine("InnoDB")` | MySQLとMariaDBのストレージエンジンを設定する |
| `table.Charset("utf8mb4")` | MySQLとMariaDBのデフォルト文字セットを設定する |
| `table.Collation("utf8mb4_unicode_ci")` | MySQLとMariaDBのデフォルト照合順序を設定する |
| `table.Comment("Blog posts")` | PostgreSQL、MySQL、MariaDBでコメントを追加する。`Alter`でも動作する |

<a name="columns"></a>
## カラム

<a name="column-types"></a>
### カラムの型

ブループリントは一般的なカラム型ごとにメソッドを持ちます。`()`付きで示されていない限り、そのメソッドはカラムの名前を受け取ります。

| メソッド | カラム |
| --- | --- |
| `ID()` | `id`という名前の自動増分のbig integer主キー |
| `Increments`, `BigIncrements`, `MediumIncrements`, `SmallIncrements`, `TinyIncrements` | そのサイズの自動増分整数主キー |
| `Integer`, `BigInteger`, `MediumInteger`, `SmallInteger`, `TinyInteger` | そのサイズの整数 |
| `Float`, `Double` | 浮動小数点数 |
| `Decimal(name, total, places)` | `total`桁で、小数点以下が`places`桁の正確な10進数 |
| `Boolean` | 真偽値 |
| `Char`, `String` | 最大255文字のテキスト。別の長さは`.Length(n)`で設定する |
| `TinyText`, `Text`, `MediumText`, `LongText` | より長いテキスト。サイズを区別するのはMySQLとMariaDBのみ |
| `Enum(name, "draft", "published")` | 指定した値のいずれかでなければならないテキスト |
| `Set(name, "parking", "wifi")` | 指定した値の任意の個数。MySQLとMariaDBで使用可能 |
| `JSON`, `JSONB` | JSONドキュメント。`JSONB`を区別するのはPostgreSQLのみ |
| `Date`, `Time`, `TimeTZ` | 暦の日付または時刻。`TimeTZ`のタイムゾーンを保存するのはPostgreSQLのみ |
| `DateTime` | タイムゾーンを持たない時計の日時。どこで行う予定でも9:00の予定のようなもの |
| `Timestamp` | ある瞬間の時刻。LaravelはUTCで書き込む: PostgreSQLでは`timestamp`、MySQL、MariaDB、SQLiteでは`datetime` |
| `Timestamps()` | NULL許容の`created_at`と`updated_at`タイムスタンプ |
| `SoftDeletes()` | NULL許容の`deleted_at`タイムスタンプ |
| `TimestampTZ`, `TimestampsTZ()`, `SoftDeletesTZ()` | タイムゾーン付きの同じカラム: PostgreSQLでは`timestamp with time zone`、他のデータベースでは`Timestamp`と同じ |
| `Year` | 年 |
| `Binary` | バイナリデータ |
| `UUID`, `ULID` | UUIDまたはULID |
| `ForeignID`, `ForeignUUID`, `ForeignULID` | 別のテーブルのキー。[外部キー](#foreign-keys)の準備ができている |
| `IPAddress`, `MACAddress` | ネットワークアドレス |
| `Geometry`, `Geography` | 空間値。PostgreSQLにはPostGIS拡張が必要 |
| `Vector(name, dimensions)` | [ベクトルカラム](#vector-columns)用の固定長の埋め込み |
| `Morphs`, `UUIDMorphs`, `ULIDMorphs`, およびそれらの`Nullable`形式 | `{name}_type`と`{name}_id`カラム、およびその両方のインデックス |
| `RememberToken()` | 100文字のNULL許容の`remember_token` |

各カラムはどのデータベースでも同じGo型に読み込まれます。[model](models.md)にスキャンする場合も、独自のstructにスキャンする場合も同じです。

| カラム | Go型 |
| --- | --- |
| `ID`, `ForeignID`, および整数 | `int64`、または`int32`のようなより小さな整数 |
| `Float`, `Double` | `float64` |
| `Decimal` | [`numeric.Decimal`](database.md#dates-times-and-decimals)。桁が失われない |
| `Boolean` | `bool` |
| `Char`, `String`, テキスト型, `Enum`, `Set`, `ULID`, および`MACAddress` | `string` |
| `UUID`, `ForeignUUID` | `uuid.UUID`。標準ライブラリの`uuid`パッケージから |
| `IPAddress` | `netip.Addr`。`net/netip`から |
| `JSON`, `JSONB` | [`db.JSON`](database.md#json-columns-and-types-of-your-own)内の独自型、または`string`か`[]byte` |
| `Date` | [`date.Date`](time.md#calendar-dates)、または`time.Time` |
| `DateTime`, `Timestamp`, `TimestampTZ`, および`Timestamps()`, `SoftDeletes()`, それらの`TZ`形式のカラム | `time.Time` |
| `Time`, `TimeTZ` | `string` |
| `Year` | `int64` |
| `Binary` | `[]byte` |
| `Vector` | `db.Vector` |

カラムが`.Nullable()`のときは、その型へのポインタ（`*string`や`*time.Time`など）に読み込みます。カラムがNULLを保持するとき、ポインタはnilです。

<a name="column-modifiers"></a>
### カラム修飾子

カラムはそう指定しない限り`not null`です。カラムの定義を変えるには、カラムに修飾子をチェーンします。たとえば次のカラムは最大50文字で、NULLを許可し、コメントを持ちます。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("nickname").Length(50).Nullable().Comment("Shown next to posts")
})
```

| 修飾子 | 効果 |
| --- | --- |
| `.Nullable()` | NULLを許可する |
| `.Default(value)` | 値を省略した挿入時に使うカラムの[デフォルト値](#defaults)を設定する |
| `.UseCurrent()` | 日付または時刻カラムを現在時刻にデフォルト設定する |
| `.UseCurrentOnUpdate()` | MySQLとMariaDBで、行が変わるたびにタイムスタンプを現在時刻に設定する |
| `.StoredAs(expr)`, `.VirtualAs(expr)` | [生成カラム](#generated-columns)を定義する |
| `.Unsigned()` | MySQLとMariaDBで数値を符号なしにする |
| `.AutoIncrement()` | 整数を自動増分にし、同時に主キーにもする |
| `.StartingValue(1000)` | PostgreSQL、MySQL、MariaDBで自動増分カラムの最初の値を設定する |
| `.Length(n)` | `String`、`Char`、または`Binary`カラムの長さを設定する |
| `.Precision(n)` | 接続の[時間精度](database.md#time-precision)の代わりに、時刻カラムが保持する秒の小数桁数を設定する。または`Float`のビット数を設定する |
| `.Comment(text)` | PostgreSQL、MySQL、MariaDBでコメントを追加する |
| `.Charset(name)`, `.Collation(name)` | MySQLとMariaDBでテキストカラムの文字セット、または照合順序を設定する |
| `.After(column)`, `.First()` | MySQLとMariaDBで新しいカラムを配置する |
| `.Invisible()` | MySQLとMariaDBで`select *`からカラムを外す |
| `.Instant()`, `.Lock(schema.LockNone)` | MySQLとMariaDBで、行をコピーしたり書き込みをブロックしたりせずに[大きなテーブル](#changing-large-tables)を変更する |
| `.Primary()`, `.Unique()`, `.Index()`, `.FullText()`, `.SpatialIndex()` | カラムに[インデックス](#indexes)を追加する |

MySQLまたはMariaDBで指定したカラムの後に複数のカラムを追加するには、たとえば`password`の後に住所の行を追加するなら、`table.After`内で定義します。各カラムは直前のカラムのすぐ後に置かれるので、書いた順序が保たれます。他のデータベースはカラムをテーブルの末尾に追加します。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.After("password", func(table *schema.Blueprint) {
		table.String("address_line1")
		table.String("address_line2").Nullable()
		table.String("city")
	})
})
```

<a name="defaults"></a>
### デフォルト値

デフォルトは、挿入がカラムを省略したときにそのカラムを埋めます。`.Default`は文字列、数値、bool、または`db.Raw`からの生の式を受け取ります。Laravelは文字列、数値、boolを使用中のデータベース向けのリテラルとしてエスケープし、`db.Raw`の式は書いたままSQLにコピーします。

```go
return schema.Create(ctx, "flights", func(table *schema.Blueprint) {
	table.ID()
	table.String("status").Default("scheduled")
	table.Integer("seats").Default(180)
	table.Boolean("international").Default(false)
	table.JSON("movies").Default("[]")
	table.Date("booked_on").Default(db.Raw("(current_date)"))
})
```

MySQLは式のデフォルトを括弧内でのみ受け付けます（この例の`(current_date)`のように）。PostgreSQLとSQLiteも括弧を受け付けます。

[model](models.md)が挿入からカラムを省略してデータベースのデフォルト値が適用されるようにするには、モデルのフィールドに[`db:",default"`](models.md#database-defaults)をタグ付けします。

<a name="generated-columns"></a>
### 生成カラム

同じ行の他のカラムからカラムの値が常に決まる場合があります。明細行の合計などです。生成カラムを使うと、データベースがその値を計算してくれます。SQL式を`StoredAs`または`VirtualAs`に渡します。

```go
return schema.Create(ctx, "line_items", func(table *schema.Blueprint) {
	table.ID()
	table.Integer("price")
	table.Integer("quantity")
	table.Integer("total").StoredAs("price * quantity")
})
```

`StoredAs`は行が挿入または更新されるたびに値を計算し、テーブルに値を保存します。`VirtualAs`はカラムを読むたびに値を計算し、PostgreSQLではPostgreSQL 18以降が必要です。

<a name="changing-columns"></a>
### カラムの変更

既存のカラムの型や修飾子を変更するには、`Alter`でカラムを再度定義し、チェーンの最後に`.Change()`を付けます。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.String("name").Length(100).Nullable().Change()
})
```

新しい定義が古い定義を置き換えるので、カラムに残したい修飾子をすべて列挙します。たとえば、もう`.Nullable()`を付けないNULL許容カラムは`not null`になります。

PostgreSQLがカラムの既存の値を新しい型に自力で変換できないときは、キャストを`.Using`に渡します。

```go
table.Date("birthday").Change().Using("birthday::date")
```

<a name="renaming-and-dropping-columns"></a>
### カラムのリネームと削除

カラムをリネームまたは削除するには、`Alter`で`RenameColumn`と`DropColumn`を呼び出します。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.RenameColumn("bio", "about")
	table.DropColumn("legacy_flags", "legacy_notes")
})
```

`DropColumn`は1つの名前または複数の名前を受け取り、それらのカラムのインデックスも削除します。`Timestamps`、`SoftDeletes`、`RememberToken`、`Morphs`が追加するカラムを削除するために、`DropTimestamps`、`DropSoftDeletes`、`DropRememberToken`、`DropMorphs`を呼び出すこともできます。

<a name="indexes"></a>
## インデックス

<a name="creating-indexes"></a>
### インデックスの作成

インデックスを使うとデータベースはテーブル全体を読まずに行を見つけられ、一意インデックスは同じ値の2行目も拒否します。単一のカラムのインデックスはカラム修飾子で追加でき、複数カラムのインデックスはブループリントのメソッドで追加できます。

```go
return schema.Create(ctx, "users", func(table *schema.Blueprint) {
	table.ID()
	table.String("email").Unique()
	table.ForeignID("team_id")
	table.Timestamps()

	table.Index("team_id", "created_at")
})
```

| メソッド | インデックス |
| --- | --- |
| `Primary(columns...)` | 主キー |
| `Unique(columns...)` | 一意インデックス |
| `Index(columns...)` | インデックス |
| `FullText(columns...)` | PostgreSQL、MySQL、MariaDBで[全文検索](queries.md#full-text-search)用の全文インデックス |
| `SpatialIndex(columns...)` | SQLite以外で、`Geometry`または`Geography`カラムの空間インデックス |
| `VectorIndex(column)` | PostgreSQLとMariaDBで[ベクトル類似性](queries.md#vector-similarity)検索用のコサイン距離インデックス |

Laravelは`{table}_{columns}_{kind}`という規則でインデックスに名前を付けます。`users_email_unique`や`users_team_id_created_at_index`などです。インデックスに別の名前を付けるには`.Name`を呼び出します。

```go
table.Unique("team_id", "email").Name("users_team_email_unique")
```

PostgreSQLの`JSONB`カラムに`gin`を使うなど、インデックスのアルゴリズムを選ぶには`.Algorithm`を呼び出します。

```go
table.Index("attributes").Algorithm("gin")
```

PostgreSQLでは、全文インデックスはデフォルトで`english`テキスト検索設定を使います。別の設定を使うには、インデックスで`.Language("simple")`を呼び出し、[全文検索](queries.md#full-text-search)にも同じ言語を指定して、検索がそのインデックスを使えるようにします。

<a name="renaming-and-dropping-indexes"></a>
### インデックスのリネームと削除

インデックスを削除またはリネームするには、`Alter`でインデックスの名前を渡します。

```go
return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
	table.DropUnique("users_email_unique")
	table.DropIndex("users_team_id_created_at_index")
	table.RenameIndex("users_name_index", "users_display_name_index")
})
```

インデックスの種類に合った削除メソッドを使います: 一意インデックスには`DropUnique`、それぞれの種類には`DropFullText`、`DropSpatialIndex`、`DropVectorIndex`、通常のインデックスには`DropIndex`です。`DropPrimary()`は引数を取りません。テーブルの主キーは1つだけだからです。

<a name="foreign-keys"></a>
## 外部キー

外部キーは、行のキーが存在する行を参照していることをデータベースにチェックさせます。たとえばすべての投稿はユーザーに属するので、投稿の`user_id`は常にユーザーの`id`に一致すべきです。`Constrained`はキーカラムに外部キーを追加し、参照先テーブルをカラム名から見つけるので、`user_id`は`users`の`id`を参照します。

```go
return schema.Create(ctx, "posts", func(table *schema.Blueprint) {
	table.ID()
	table.ForeignID("user_id").Constrained().CascadeOnDelete()
})
```

カラム名がテーブル名と一致しないときは、テーブル名を指定して`References`を呼び出し、参照先カラムが`id`でなければそれも指定します。すでに定義したカラム（複数カラムで作るキーなど）に外部キーを追加するには、カラムを`Foreign`に渡します。`Constrained`や`References`はカラムではなく外部キーを返すので、`.Nullable()`などのカラム修飾子はそれらの前にチェーンします。

```go
table.ForeignID("author_id").Nullable().References("users").NullOnDelete()
table.ForeignUUID("team_uuid").References("teams", "uuid")
table.Foreign("order_number").References("orders", "number").CascadeOnUpdate()
```

参照先の行が削除されるか、そのキーが変わるとき、それに参照する行をデータベースがどう扱うかを知る必要があります。次のメソッドで選びます。

| メソッド | 効果 |
| --- | --- |
| `CascadeOnDelete()`, `CascadeOnUpdate()` | 行を削除する、またはキーを変更する |
| `RestrictOnDelete()`, `RestrictOnUpdate()` | 変更を拒否する |
| `NullOnDelete()`, `NullOnUpdate()` | キーをNULLに設定する |
| `NoActionOnDelete()`, `NoActionOnUpdate()` | 変更を拒否する。文の終わりにチェックする |

Laravelは外部キーに`{table}_{columns}_foreign`という名前を付けます。`posts_user_id_foreign`などです。`.Name`で別の名前を付けられます。外部キーを削除するには、その名前を`DropForeign`に渡します。外部キーとそのカラムをまとめて削除するには、カラム名を指定して`DropConstrainedForeignID`を呼び出します。

```go
table.DropForeign("posts_user_id_foreign")
table.DropConstrainedForeignID("author_id")
```

<a name="turning-foreign-key-checks-off"></a>
### 外部キーチェックをオフにする

関連するテーブルをクリアまたはシードするとき、外部キーが実行順序を強制します。たとえば、属する投稿より先にコメントを削除しなければなりません。`schema.WithoutForeignKeyConstraints`は、外部キーチェックをオフにしたトランザクション内で関数を実行し、関数がエラーを返しても、トランザクションが終わるときにチェックを再びオンにします。マイグレーション、[シーダ](seeding.md)、またはコンソールコマンドで呼び出せます。

```go
err := schema.WithoutForeignKeyConstraints(ctx, func(ctx context.Context) error {
	if _, err := db.Table("posts").Delete(ctx); err != nil {
		return err
	}

	_, err := db.Table("comments").Delete(ctx)

	return err
})
```

チェックはトランザクションの接続でのみオフなので、中のクエリは関数の`ctx`を使って実行します。

PostgreSQLとSQLiteでは、関数が返る時点ですべての参照が再び有効でなければなりません。SQLiteはコミット前にすべての参照をチェックします。PostgreSQLはチェックをオフにできないので、`.Deferrable()`で作成した外部キーのチェックをコミットまで遅らせるだけです。

```go
table.ForeignID("post_id").Constrained().Deferrable()
```

<a name="check-constraints"></a>
## チェック制約

チェック制約はすべての行が満たさなければならない条件で、たとえば決して負にならない製品価格などです。データベースは、どのコードが行を書いても、条件を破る挿入や更新を拒否します。チェックに名前を付け、その条件をSQLで書きます。

```go
return schema.Create(ctx, "products", func(table *schema.Blueprint) {
	table.ID()
	table.Decimal("price", 8, 2)
	table.Check("products_price_check", "price >= 0")
})
```

チェックの条件はバインド引数を取れないので、各値をSQLに書きます。チェックを削除するには、`Alter`でその名前を`table.DropCheck("products_price_check")`に渡します。

<a name="vector-columns"></a>
## ベクトルカラム

アプリケーションが意味でドキュメントを検索する場合、たとえばユーザーの質問に似たヘルプ記事を見つけるなら、各ドキュメントの埋め込みをベクトルカラムに保存します。ベクトルカラムはAIモデルの埋め込みが持つ次元数を持ち、[ベクトル類似性](queries.md#vector-similarity)クエリとともに動作します。ベクトルカラムはpgvector拡張を備えたPostgreSQLと、MariaDB 11.7以降で動作します。

PostgreSQLでは、データベースにまだ拡張がなければ`schema.EnsureVectorExtension`がpgvectorをインストールします。MariaDBはベクトルを内蔵しているので、MariaDBではこの関数は何もしません。

```go
func createDocumentsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Create(ctx, "documents", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Vector("embedding", 1536).Index()
	})
}
```

ベクトルカラムで`.Index()`を呼び出すとコサイン距離インデックスが追加されるので、類似性検索はすべての行を読みません。すでに存在するベクトルカラムにインデックスを付けるには、`Alter`で`table.Index("embedding")`ではなく`table.VectorIndex("embedding")`を呼び出します。MariaDBはテーブルごとに最大1つのベクトルカラムにしかインデックスを付けられず、そのカラムは`not null`でなければなりません。

<a name="changing-large-tables"></a>
## 大きなテーブルの変更

新しいテーブルでは一瞬で終わる変更も、使用中の本番テーブルでは、データベースが行をコピーしたりロックを保持したりする間、数分間ブロックすることがあります。PostgreSQL、MySQL、MariaDBはそれぞれ、変更中もテーブルを利用可能に保つオプションを提供します。

PostgreSQLでは、インデックスの構築はインデックスが完成するまでテーブルへの書き込みをブロックします。`.Online()`を呼び出すとインデックスを並行して構築するので、書き込みが続きます。PostgreSQLはトランザクション内でインデックスを並行して構築できないので、`All`のマイグレーションのエントリで`NoTransaction`を設定し、[トランザクションなしでマイグレーションを実行](migrations.md#running-a-migration-without-a-transaction)します。他のデータベースは`.Online()`を無視します。

```go
// database/migrations/migrations.go
var All = []db.Migration{
	// …
	{Name: "2026_11_12_090000_index_users_last_seen_at", Run: indexUsersLastSeenAt, NoTransaction: true},
}
```

```go
// database/migrations/2026_11_12_090000_index_users_last_seen_at.go
func indexUsersLastSeenAt(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.Index("last_seen_at").Online()
	})
}
```

MySQLとMariaDBでは、`.Instant()`はテーブルのメタデータだけを変更してカラムを追加、変更、削除し、行をコピーしません。カラム、インデックス、外部キーに対する`.Lock(...)`は、変更中にデータベースが取ってもよい最も強いロックを設定します: `schema.LockNone`は読み取りと書き込みを続けさせ、`schema.LockShared`は読み取りを続けさせて書き込みを待たせます。データベースがその制限内で変更できない場合、テーブルをコピーしたりロックしたりせずに文が失敗するので、デプロイが止まる前に気づけます。他のデータベースは両方を無視します。

```go
return schema.Alter(ctx, "orders", func(table *schema.Blueprint) {
	table.String("coupon").Nullable().Instant()
	table.Index("coupon").Lock(schema.LockNone)
	table.DropColumn("legacy_notes").Instant()
})
```

<a name="inspecting-the-schema"></a>
## スキーマの検査

マイグレーションがデータベースにすでにあるもの（以前のデプロイで手作業でカラムを追加したかなど）を知る必要があることがあります。`schema.HasTable`と`schema.HasColumn`はデータベースの現在のスキーマを読みます。

```go
has, err := schema.HasColumn(ctx, "users", "email")
if err != nil {
	return err
}
if !has {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("email").Nullable()
	})
}

return nil
```

`schema`パッケージには、データベースのスキーマを読むための次の関数があります。

| 関数 | 戻り値 |
| --- | --- |
| `HasTable(ctx, table)` | テーブルが存在するかどうか |
| `HasColumn(ctx, table, column)`, `HasColumns(ctx, table, columns...)` | テーブルがそのカラムを持つか、すべてのカラムを持つか |
| `HasView(ctx, view)` | ビューが存在するかどうか |
| `HasIndex(ctx, table, nameOrColumns...)`, `HasUnique(...)` | テーブルがその名前の、またはその順序のカラム上のインデックス、もしくは一意インデックスを持つか |
| `Tables(ctx)`, `Views(ctx)` | データベースのテーブルとビュー |
| `Columns(ctx, table)`, `Indexes(ctx, table)`, `ForeignKeys(ctx, table)` | テーブルのカラム、インデックス、外部キー |
| `Types(ctx)` | PostgreSQLデータベース自身の型（enumなど） |

`Columns`は各カラムの型とデフォルトをデータベースが報告するままに返すので、同じカラムでもPostgreSQL、MySQL、MariaDB、SQLiteで読み方が異なります。
