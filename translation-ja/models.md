# データベース：モデル

- [イントロダクション](#introduction)
- [モデルの宣言](#declaring-models)
    - [テーブル名とカラム名](#table-and-column-names)
    - [主キー](#primary-keys)
    - [フィールドの定義](#defining-fields)
    - [データベースのデフォルト値](#database-defaults)
    - [タイムスタンプ](#timestamps)
    - [Enumカラム](#enum-columns)
    - [JSONカラム](#json-columns)
    - [複数カラムにまたがる値](#values-over-several-columns)
- [モデルの取得](#retrieving-models)
    - [モデルのフィルタリング](#filtering-models)
    - [集計](#aggregates)
    - [サブクエリとの比較](#comparing-with-subqueries)
    - [結果のペジネーション](#paginating-results)
    - [スコープ](#scopes)
    - [チャンク化とストリーミング](#chunking-and-streaming)
    - [結果の並び替え](#ordering-results)
    - [モデルの比較](#comparing-models)
- [ルートからモデルを取得する](#finding-a-model-from-a-route)
    - [キーのカスタマイズ](#customizing-the-key)
    - [ネストしたモデル](#nested-models)
- [モデルの作成](#creating-models)
    - [フォームから値を受け取る](#taking-values-from-a-form)
    - [複数モデルの作成](#creating-many-models)
    - [モデルの検索または作成](#finding-or-creating-models)
- [アップサート](#upserts)
    - [モデルの複製](#replicating-models)
- [モデルの更新](#updating-models)
    - [リクエストが送信したフィールドのみを更新する](#updating-only-the-fields-a-request-sends)
    - [全カラムの保存](#saving-every-column)
    - [カラムのインクリメント](#incrementing-a-column)
    - [複数行の更新](#updating-many-rows)
    - [データベースからの再読み込み](#reloading-from-the-database)
- [モデルの削除](#deleting-models)
- [トランザクション内のモデル](#models-in-transactions)
- [モデルのシリアライズ](#serializing-models)
- [フック](#hooks)
- [イベント](#events)
    - [イベントのミュート](#muting-events)
    - [どの書き込みでフックとイベントが実行されるか](#which-writes-run-hooks-and-events)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

Laravelには、素のGo構造体を使ってデータベースを操作するためのオブジェクトリレーショナルマッパー(ORM)が組み込まれています。各データベーステーブルには対応するモデルがあり、定型のSQLを書かずにレコードのクエリ、挿入、更新、削除を簡潔に行えます。

モデルはデータベーステーブルの1行を表すGo構造体です。`model.Model`を埋め込むと、Laravelはどのコネクションがその行を返したかと、どの[リレーション](model-relationships.md#reading-loaded-relationships)をロードしたかを追跡します。主キーやタイムスタンプを含むカラムは自分で定義します。

始める前に、[データベースを設定](database.md#configuration)し、[マイグレーション](migrations.md)でモデルのテーブルを作成してください。モデルはアプリケーションの`models`パッケージに1モデル1ファイルで配置され、同梱の`User`モデルもそこにあります。

```go
// models/post.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Post struct {
	model.Model

	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Body        *string    `json:"body"`
	Votes       int64      `json:"votes" db:",default"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`

	User *User `json:"user,omitzero" model:"belongs_to"`
}
```

NULL許容カラムにはポインタ(`*string`、`*time.Time`)を使い、Goは`NULL`を`nil`として読み取ります。`db:",default"`タグは、[データベースのデフォルト値](#database-defaults)を持つカラムを示し、レコード作成時にそのカラムを省略して、データベースが割り当てた値を受け取れるようにします。`User`フィールドはデータベースカラムではありません。投稿を書いたユーザーへの[リレーション](model-relationships.md#belongs-to)を定義しています。

モデルはルートハンドラから直接クエリできます。`model`パッケージのすべての関数は、アプリケーションのデータベースコネクションを運ぶ`context.Context`を受け取り、`*web.Request`は`context.Context`を実装しています。

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().
		WhereGt("votes", 100).
		WhereNotNull("published_at").
		Latest("published_at").
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Index", inertia.Props{"posts": posts})
}
```

`Get`は`[]models.Post`を返します。一致する行がない場合、`nil`ではなく空のスライスを返すため、JSONレスポンスは`null`ではなく`[]`としてシリアライズされます。

<a name="declaring-models"></a>
## モデルの宣言

`ID`フィールドと、追加の[カラム](#defining-fields)ごとのフィールドを宣言します。各フィールドのGo型が、Laravelのカラムの読み書き方法を決めます。埋め込んだ`model.Model`はデータベースカラムもJSONフィールドも追加しません。

`model.Model`なしで構造体をクエリして保存することもできます。その場合、Laravelはフィールドが非nilのときだけリレーションがロードされたと判断し、`model.Is`は主キーのみを比較します。

モデルは標準の`json`構造体タグを使ってJSONにシリアライズされます。JSONやInertiaレスポンスに含まれるフィールドを制御するには、[モデルのシリアライズ](#serializing-models)を参照してください。

<a name="table-and-column-names"></a>
### テーブル名とカラム名

Laravelは規約によりテーブル名とカラム名を推測するため、ほとんどのモデルで上書きは不要です。

| 規約 | ルール | 上書き |
| --- | --- | --- |
| テーブル | 構造体名をスネークケースにして複数形にした名前: `BlogPost`は`blog_posts`、`Category`は`categories` | `TableName() string`を実装する |
| カラム | フィールド名をスネークケースにした名前: `UserID`は`user_id`、`PublishedAt`は`published_at`、`GitHubToken`は`git_hub_token` | フィールドに`db:"is_admin"`タグを付ける |
| カラム以外のフィールド | ORMに無視される | `db:"-"`、または[リレーション](model-relationships.md)用の`model`タグ |

```go
type Person struct {
	model.Model

	ID    int64  `json:"id"`
	Admin bool   `json:"admin" db:"is_admin"`
	Notes string `json:"-" db:"-"`
}

func (Person) TableName() string {
	return "members"
}
```

<a name="primary-keys"></a>
### 主キー

Laravelは`ID`フィールドの型と`db`タグから、新しい主キーの生成方法を決定します。ほとんどのテーブルは、データベースが割り当てる自動増分の`int64`キーを使用します。

| キーフィールド | 新しいキー |
| --- | --- |
| `int64`、`int32`、その他の整数型 | データベースが割り当てる（たとえば`table.ID()`が作成する自動増分カラム） |
| `uuid.UUID` | ゼロのとき、`Create`、`FirstOrCreate`、`InsertMany`、`Upsert`は時刻順のバージョン7 UUIDを生成する（代わりにデータベースに割り当てさせるには`db:",default"`タグを付ける） |
| `db:",uuid"`タグ付きの`string` | 空のときバージョン7 UUID文字列を生成する |
| `db:",ulid"`タグ付きの`string` | 空のとき26文字のULID文字列を生成する |
| 素の`string`またはカスタム型 | モデル作成時に明示的に指定する必要がある |

モデル作成前に`uuid.UUID`、`db:",uuid"`、または`db:",ulid"`のキーを自分で設定した場合、Laravelはあなたの値を保持します。`encoding.TextUnmarshaler`を実装するカスタムキー型（`uuid.UUID`など）では、[`model.FromRoute`](#finding-a-model-from-a-route)がルートパラメータからその値をパースできます。

<a name="defining-fields"></a>
### フィールドの定義

NULL許容カラムにはポインタ(`*T`)を使用し、データベースのデフォルト値を持つカラムには`db:",default"`タグを付けて、レコード作成時に省略できるようにします。

たとえば、`Invoice`モデルは数値、正確な小数、カレンダー日付、IPアドレス、タイムスタンプを組み合わせられます。

```go
// models/invoice.go
package models

import (
	"net/netip"
	"time"
	"uuid"

	"go.laravel.com/date"
	"go.laravel.com/model"
	"go.laravel.com/numeric"
)

type Invoice struct {
	model.Model

	ID         uuid.UUID       `json:"id"`
	Number     string          `json:"number"`
	Subtotal   numeric.Decimal `json:"subtotal"`
	Paid       bool            `json:"paid" db:",default"`
	DueOn      *date.Date      `json:"due_on"`
	BilledFrom *netip.Addr     `json:"billed_from"`
	CreatedAt  time.Time       `json:"created_at"`
	UpdatedAt  time.Time       `json:"updated_at"`
}
```

Laravelは次のフィールド型を標準でサポートします（NULL許容カラムにはいずれもポインタ`*T`を使用できます）。

| Go型 | インポート | カラムの種類 |
| --- | --- | --- |
| `int64`、`int32`、その他の整数型 | 組み込み | 符号付き整数と符号なし整数 |
| `float32`、`float64` | 組み込み | 浮動小数点数 |
| `numeric.Decimal` | `go.laravel.com/numeric` | 正確な[小数](database.md#dates-times-and-decimals)（金額、レート） |
| `bool` | 組み込み | 真偽値 |
| `string`またはカスタム文字列型 | 組み込み | テキスト / `VARCHAR`、および[Enumカラム](#enum-columns) |
| `[]byte` | 組み込み | バイナリ / `BLOB` / `BYTEA` |
| `time.Time` | `time` | タイムスタンプ（`TIMESTAMPTZ` / `TIMESTAMP`） |
| `date.Date` | `go.laravel.com/date` | カレンダー日付 |
| `uuid.UUID` | `uuid` | [UUID](database.md#enums-uuids-and-ip-addresses) |
| `netip.Addr` | `net/netip` | [IPアドレス](database.md#enums-uuids-and-ip-addresses) |
| `db.JSON[T]` | `go.laravel.com/db` | [JSONカラム](#json-columns) |
| `db.Vector` | `go.laravel.com/db` | ベクトル埋め込み（`pgvector` / MariaDB） |
| `crypt.Encrypted[T]` | `go.laravel.com/crypt` | [暗号化カラム](encryption.md#encrypting-model-columns) |

`driver.Valuer`と`sql.Scanner`を実装するカスタム型も、モデルのフィールドとして直接使用できます。複数のモデルが`CreatedAt`や`UpdatedAt`などのカラムを共有する場合は、それらを埋め込み構造体にまとめられます。そのフィールドは、モデルに直接宣言した場合と同じようにカラムにマップされます。

<a name="database-defaults"></a>
### データベースのデフォルト値

デフォルトでは、`model.Create`はゼロ値のままのフィールドを含むすべてのカラムを書き込みます。カラムにデータベースのデフォルト値がある場合（`status`カラムのデフォルトが`'draft'`など）、Goのゼロ値を書き込むとデフォルト値が`""`で上書きされます。

そうしたフィールドには`db:",default"`タグを付けます。タグ付きフィールドがゼロ値を保持している場合、`model.Create`は`INSERT`からそのカラムを省略してデータベースのデフォルト値を適用し、その後、保存された値を構造体に読み戻します。

```go
type Order struct {
	model.Model

	ID        int64     `json:"id"`
	Status    string    `json:"status" db:",default"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

フィールドを明示的に設定すると（`Order{Status: "paid"}`）、代わりにその値が書き込まれます。`db:"state,default"`のように、`default`とカスタムカラム名を組み合わせられます。

Goは明示的なゼロ値と省略されたフィールドを区別できないため、デフォルト値のあるカラムにゼロ値を書き込む必要がある場合はポインタを使用します（たとえば`active`のデフォルトが`true`のときの`Active *bool`）。`nil`はデータベースのデフォルト値を使用し、`false`へのポインタは`false`を書き込みます。

<a name="timestamps"></a>
### タイムスタンプ

モデルが`CreatedAt`と`UpdatedAt`フィールド（[`table.Timestamps()`](schema.md#column-types)に合わせて`time.Time`または`*time.Time`）を定義している場合、Laravelは`model.Create`時に両方を自動で設定し、更新のたびに`UpdatedAt`を更新します。モデル作成前にタイムスタンプを明示的に設定した場合、Laravelはその値を保持します。これは履歴レコードをインポートするときに便利です。

モデルのクエリメソッド（`Update`、`Increment`、`Decrement`）も`updated_at`を維持します。生の[`db.Table`](queries.md)クエリはタイムスタンプを自動設定しないため、必要に応じて明示的に指定してください。

<a name="enum-columns"></a>
### Enumカラム

Enumをテキストカラムに保存するには、各バリアントの定数を持つ文字列型を定義します。名前付き文字列型は、追加のメソッドなしでテキストとして直接読み書きできます。

```go
// models/customer.go
package models

import "go.laravel.com/model"

type Plan string

const (
	Free Plan = "free"
	Pro  Plan = "pro"
)

type Customer struct {
	model.Model

	ID    int64  `json:"id"`
	Email string `json:"email"`
	Plan  Plan   `json:"plan"`
}
```

Enumフィールドは`WhereEq("plan", models.Pro)`や`db.Values{"plan": models.Pro}`のように、クエリと書き込みで直接動作します。追加のフィールドを持つ構造化された値を保存するには、代わりに[JSONカラム](#json-columns)を使用してください。

<a name="json-columns"></a>
### JSONカラム

ユーザーの設定や統合の設定など、カラムに構造化されたJSONデータを保存する場合、その形状の構造体を定義し、[`db.JSON[T]`](database.md#json-columns-and-types-of-your-own)で包みます。マイグレーションでは`table.JSON`または`table.JSONB`でカラムを裏付けます。

```go
// models/user.go
type Preferences struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

type User struct {
	model.Model

	ID          int64                `json:"id"`
	Email       string               `json:"email"`
	Preferences db.JSON[Preferences] `json:"preferences"`
}
```

`model.Create`は値をJSONとしてシリアライズし、モデルを読み取ると`user.Preferences.V`にデコードします。`model.Update`、`model.Query[T]().Update`、`model.FirstOrCreate`、`model.UpdateOrCreate`では、`db.NewJSON`で包まずに、ラップされた値（またはそのポインタ、あるいは`validation.Sometimes`フィールド）を`db.Values`に直接渡せます。JSONドキュメント全体を置き換えずにネストした1つのキーをその場で更新するには、[`model.Update`](#updating-models)でアロー記法（`column->key`）を使用します。`model.Update`を呼ぶとSQLで変更が書き込まれ、構造体のカラムが再読み込みされます。一方、クエリで`Update`を呼ぶと、一致するすべての行が1つの文で更新されます。

```go
err := model.Update(r, &user, db.Values{"preferences->theme": "dark"})

_, err = model.Query[models.User]().
	WhereEq("id", user.ID).
	Update(r, db.Values{"preferences->notifications": false})
```

同じアロー記法を使って、JSONキーでモデルをフィルタすることもできます。

```go
darkModeUsers, err := model.Query[models.User]().
	WhereEq("preferences->theme", "dark").
	Get(r)
```

JSONパス式、`WhereJSONContains`、`WhereJSONLength`の詳細は、[クエリビルダのJSONカラムの節](queries.md#json-columns)を参照してください。

<a name="values-over-several-columns"></a>
### 複数カラムにまたがる値

金額と通貨のペアのように個別に合計やインデックスを作成したい値が複数カラムにまたがる場合、それらのカラムを持つ構造体を定義し、モデルのフィールドに`db:",embed"`タグを付けます。

```go
// models/order.go
type Money struct {
	Amount   int64  `json:"amount"`
	Currency string `json:"currency"`
}

type Order struct {
	model.Model

	ID       int64 `json:"id"`
	Total    Money `json:"total" db:",embed"`
	Refunded Money `json:"refunded" db:"refund,embed"`
}
```

デフォルトでは、Laravelは埋め込みカラムごとにモデルフィールドのカラム名をプレフィックスとして付けます。そのため`Total`は`total_amount`と`total_currency`にマップされ、`Refunded`（`db:"refund,embed"`タグ付き）は`refund_amount`と`refund_currency`にマップされます。プレフィックスなしで埋め込み構造体のカラム名を使用するには、匿名で埋め込みます（`struct { ID int64; Money }`）。

`Money`値を渡すと、`model.Create`、`model.Update`、`WhereEq`の全体でその基盤となるすべてのカラムが設定されます。一方、個々のサブカラムは名前で直接フィルタ、並び替え、pluckできます。

```go
order := models.Order{Total: models.Money{Amount: 1500, Currency: "USD"}}
err := model.Create(r, &order)

err = model.Update(r, &order, db.Values{"refund": models.Money{Amount: 500, Currency: "USD"}})

matching, err := model.Query[models.Order]().WhereEq("total", order.Total).Get(r)
large, err := model.Query[models.Order]().WhereGt("total_amount", 1000).Get(r)
```

JSONシリアライズでは、埋め込みフィールドはネストしたオブジェクトとして表現されます（`"total": {"amount": 1500, "currency": "USD"}`）。`db:",embed"`タグは[`db.Table`](queries.md)クエリでも動作します。

<a name="retrieving-models"></a>
## モデルの取得

モデルを宣言し、テーブルをマイグレーションしたら、`model.Query`と`Get`を使ってテーブルからすべてのレコードを取得できます。

```go
posts, err := model.Query[models.Post]().Get(r)
```

フィルタ、並び替え、制限、または[ペジネーション](pagination.md)には、`Get`を呼ぶ前に[クエリビルダ](queries.md)の句をチェーンします。

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	Latest("published_at").
	Limit(10).
	Get(r)
```

主キーで単一のモデルを取得するには、`model.Find`を呼びます。一致する行がない場合、`Find`は`*db.NotFoundError`を返し、`web.Fail`がそれを自動的に`404`レスポンスに変換します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.Find[models.Post](r, r.PathValue("post"))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

モデルのキーがルートパラメータから来る場合、通常は代わりに[`model.FromRoute`](#finding-a-model-from-a-route)を使用します。これはパラメータのパースに失敗したとき（`/posts/hello`など）も`404`を返します。見つからない行を自分で処理するには、`db.IsNotFound(err)`を確認します。これは`*db.NotFoundError`と`sql.ErrNoRows`の両方に一致します。

IDで複数のモデルを1つのクエリで取得するには、IDを`FindMany`に渡します。一致するモデルをクエリの順序で返し、行がないIDはスキップします。

```go
posts, err := model.Query[models.Post]().OrderBy("title").FindMany(r, form.PostIDs)
```

クエリに一致する最初のモデルを取得するには`First`を呼びます（一致する行がない場合は`*db.NotFoundError`を返します）。クエリがちょうど1行に一致する必要がある場合は、代わりに`Sole`を呼びます。複数行が一致した場合は`*db.MultipleRowsError`も返します。

```go
post, err := model.Query[models.Post]().
	WhereGt("votes", 100).
	Latest("published_at").
	First(r)

post, err = model.Query[models.Post]().WhereEq("slug", slug).Sole(r)
```

モデルのスライスから主キーを抽出するには、スライスを`model.Keys`に渡します。

```go
users, err := model.Query[models.User]().OrderBy("name").Limit(10).Get(r)
if err != nil {
	return web.Fail(err)
}

posts, err := model.Query[models.Post]().WhereIn("user_id", model.Keys(users)).Get(r)
```

完全なモデルをロードせずに単一のカラムを取得するには、値のスライスには`Pluck`、最初に一致する行の値には`Value`を呼びます。

```go
titles, err := model.Query[models.Post]().OrderBy("title").Pluck[string](r, "title")

title, err := model.Query[models.Post]().WhereEq("id", 1).Value[string](r, "title")
```

> [!NOTE]
> モデルクエリは構造体を埋めるためにすべてのカラムを選択します。関連する行の計算値（たとえば各投稿のコメント数）を含めるには、[`WithCount`とその他のリレーション集計](model-relationships.md#counting-related-models)を使用してください。カスタム構造体にカラムのサブセットを選択するには、代わりに[`db.Table`](queries.md#retrieving-rows)を使用してください。

<a name="filtering-models"></a>
### モデルのフィルタリング

結果を絞り込むには、演算子ヘルパ(`WhereEq`、`WhereNe`、`WhereLt`、`WhereLe`、`WhereGt`、`WhereGe`)または明示的な演算子を指定した`Where`を使用します。チェーンする各式は`AND`で結合されます。

```go
posts, err := model.Query[models.Post]().
	WhereEq("user_id", user.ID).
	WhereGe("votes", 10).
	WhereNotNull("published_at").
	Get(r)
```

モデルクエリはクエリビルダと同じ条件をサポートします。

| メソッド | 次の条件に一致するモデル |
| --- | --- |
| `WhereEq`、`WhereNe`、`WhereLt`、`WhereLe`、`WhereGt`、`WhereGe` | `value`と`=`、`<>`、`<`、`<=`、`>`、または`>=`で比較する |
| `Where(column, operator, value)` | `value`と`=`、`<>`、`<`、`<=`、`>`、`>=`、`like`、または`not like`で比較する |
| `WhereIn(column, values)`、`WhereNotIn` | スライスまたは[サブクエリ](#comparing-with-subqueries)に含まれる（または含まれない）。空のスライスは、`WhereIn`ではどの行にも一致せず、`WhereNotIn`ではすべての行に一致する |
| `WhereBetween(column, low, high)` | 2つの値の間にあたる |
| `WhereNull(column)`、`WhereNotNull` | `NULL`である（またはない） |
| `WhereLike(column, pattern, caseSensitive)` | `like`パターンに一致する（`OrWhereLike`、`WhereNotLike`、`OrWhereNotLike`も利用可能） |
| `WhereColumn(first, operator, second)` | 同じ行の別のカラムと比較する |
| `WherePast(column)`、`WhereFuture` | 現在時刻より前（または後）である |
| `WhereToday(column)`、`WhereBeforeToday`、`WhereAfterToday` | UTCで今日に一致する、今日より前、または今日より後である |

条件を`OR`で結合するには`OrWhere`（および`OrWhereEq`、`OrWhereGt`など）を、グループ化した条件をカッコで囲むには`WhereGroup`を使用します。

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	WhereGroup(func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 100).OrWhereEq("user_id", user.ID)
	}).
	Get(r)
```

Laravelはクエリを構築するときに、モデルのスキーマに対してすべてのカラム名を検証し、タイプミスがあると即座にパニックします。

```text
model: Post has no column "vots": its columns are id, user_id, title, body, votes, published_at, created_at, updated_at
```

不明なカラムはパニックを引き起こすため、ユーザーが指定するカラム名（並び替えパラメータなど）は、クエリ句に渡す前に必ず許可リストで検証してください。

結合したテーブルでフィルタするには、そのカラムにテーブル名をプレフィックスとして付けます。プレフィックスなしのカラムはモデルのテーブルを参照します。

```go
posts, err := model.Query[models.Post]().
	Join("users", "users.id", "=", "user_id").
	WhereEq("users.active", true).
	Get(r)
```

クエリメソッドでカバーされていないデータベース固有の式には、`WhereRaw`を使用します（カラムの検証をスキップします）。

```go
posts, err := model.Query[models.Post]().
	WhereGt("votes", 100).
	WhereRaw("extract(dow from created_at) = ?", 1).
	Get(r)
```

モデルクエリは不変の値です。各句は元のビルダを変更せずに新しいビルダを返すため、ベースクエリを変数に保存し、そこから複数のクエリを派生させられます。

<a name="aggregates"></a>
### 集計

モデルクエリは[`db.Table`クエリ](queries.md#aggregates)と同じ集計メソッドを公開します: `Count`、`CountDistinct`、`Exists`、`Sum`、`Avg`、`Min`、`Max`。`Sum`、`Avg`、`Min`、`Max`は結果型を型引数として受け取ります。

```go
published, err := model.Query[models.Post]().WhereNotNull("published_at").Count(r)

hasDrafts, err := model.Query[models.Post]().WhereNull("published_at").Exists(r)

totalVotes, err := model.Query[models.Post]().Sum[int64](r, "votes")
averageVotes, err := model.Query[models.Post]().Avg[*float64](r, "votes")
topVotes, err := model.Query[models.Post]().Max[*int64](r, "votes")
```

`Sum`は一致する行がない場合`0`を返します。SQLでは空集合に対して`Avg`、`Min`、`Max`が`NULL`を返すため、クエリが0行に一致する可能性がある場合はポインタ型（`*float64`または`*int64`）を要求してください。

<a name="comparing-with-subqueries"></a>
### サブクエリとの比較

フィルタが別のテーブルの値や行全体の集計に依存する場合、モデルクエリ（または`db.Table`クエリ）で`Select`を呼び、それを`WhereIn`または`Where`に直接渡して、データベースが単一の文でサブクエリとして評価するようにします。

```go
banned := model.Query[models.User]().WhereEq("banned", true).Select("id")

posts, err := model.Query[models.Post]().WhereIn("user_id", banned).Get(r)

average := db.Table("posts").SelectRaw("avg(votes)")

popular, err := model.Query[models.Post]().WhereGt("votes", average).Get(r)
```

`Select`は他のすべての句と同様に、モデルのフィールドに対してカラム名を検証します。

<a name="paginating-results"></a>
### 結果のペジネーション

モデルの長いリストには、`Get`を`Paginate`に置き換えて、ペジネーションのメタデータとともに1ページ分のレコードを返します。`r.Page`はリクエストから現在のページ番号を読み取ります。

```go
posts, err := model.Query[models.Post]().
	WhereNotNull("published_at").
	Latest("published_at").
	Paginate(r, r.Page(15))
```

合計行数なしで前へ/次へのリンクを使う`SimplePaginate`や、大規模データセット向けの`CursorPaginate`も使用できます。ペジネーションリンクの表示とURLのカスタマイズの詳細は、[ペジネーションガイド](pagination.md)を参照してください。

<a name="scopes"></a>
### スコープ

スコープを使うと、再利用可能なクエリ制約をモデルと並べて素の関数としてカプセル化し、`Scope`で適用できます。

```go
// models/post.go
func Popular(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereGt("votes", 100)
}

func Published(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereNotNull("published_at")
}
```

```go
posts, err := model.Query[models.Post]().
	Scope(models.Popular).
	Scope(models.Published).
	Latest("published_at").
	Get(r)
```

パラメータ付きスコープには、スコープ関数を返します。

```go
func By(userID int64) func(*model.Builder[Post]) *model.Builder[Post] {
	return func(q *model.Builder[Post]) *model.Builder[Post] {
		return q.WhereEq("user_id", userID)
	}
}
```

訪問者が検索語を入力したときだけタイトルを検索するには、[`WhereContainsIf`](queries.md#conditional-clauses)を使用します。Laravelは`%`と`_`を通常の文字として扱います。複数の句をまとめて適用するには、`When`を使用します。

```go
posts, err := model.Query[models.Post]().
	WhereContainsIf(search != "", "title", search).
	When(publishedOnly, func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at")
	}).
	Get(r)
```

<a name="chunking-and-streaming"></a>
### チャンク化とストリーミング

[コンソールコマンド](console.md)やバックグラウンドジョブで数千行を処理する場合、テーブル全体をメモリに保持せず、レコードをバッチでロードします。`ChunkByID`は主キー順にページ単位でテーブルを走査するため、反復中に安全に行を更新または削除できます。

```go
func DeleteUnvotedPosts(ctx context.Context) error {
	unvoted := model.Query[models.Post]().WhereEq("votes", 0)

	for posts, err := range unvoted.ChunkByID(ctx, 100) {
		if err != nil {
			return err
		}
		for _, post := range posts {
			if err := model.Delete(ctx, &post); err != nil {
				return err
			}
		}
	}

	return nil
}
```

`LazyByID`は舞台裏で同じページを取得しながら、1モデルずつ返します（`for post, err := range unvoted.LazyByID(ctx, 100)`）。`ChunkByIDDesc`と`LazyByIDDesc`は主キーを降順に走査します。

`Chunk`はクエリ自身の`OrderBy`と`OFFSET`を使ってページングします。カスタム順序での読み取り専用のパスに便利です。クエリのフィルタや並び替えに影響する行を変更または削除する場合は使用しないでください。`Chunk`、`ChunkByID`、`LazyByID`はすべて[イーガーロード](model-relationships.md#eager-loading)をサポートします。

`Cursor`は単一のクエリを実行し、ページをバッファせずに1モデルずつストリームします。リレーションはイーガーロードせず、反復が終わるまでデータベースのカーソルを開いたままにするため、ループ内の処理は短くしてください。

<a name="ordering-results"></a>
### 結果の並び替え

昇順には`OrderBy`、降順には`OrderByDesc`を使用します。チェーンした呼び出しは順に同順位を解消します。

```go
posts, err := model.Query[models.Post]().
	OrderByDesc("votes").
	OrderBy("title").
	Get(r)
```

`Latest()`と`Oldest()`は`created_at`で新しい順または古い順に並び替えます。別のカラムで並び替えるには、`Latest("published_at")`のようにカラム名を渡します。

```go
posts, err := model.Query[models.Post]().Latest().Limit(10).Get(r)
```

別のテーブルの値でモデルを並び替えるには（たとえばユーザーを最終ログイン日時で並び替える）、スカラーの[`db.Table`](queries.md)サブクエリを`OrderBySub`または`OrderBySubDesc`に渡します。

```go
lastLogin := db.Table("logins").
	SelectRaw("max(created_at)").
	WhereColumn("logins.user_id", "=", "users.id")

users, err := model.Query[models.User]().OrderBySubDesc(lastLogin).Get(r)
```

リレーションの件数で並び替えるには、[リレーションの件数による並び替え](model-relationships.md#filtering-by-the-number-of-related-models)を参照してください。

アルファベット順や数値順ではなく、カスタムのドメイン順で行を並び替えるには（緊急サポートチケットを高優先度チケットの前に並べるなど）、`InOrderOf`を使用します。値がリストにない行は最後に表示されます。

```go
// models/ticket.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Priority string

const (
	Low    Priority = "low"
	Medium Priority = "medium"
	High   Priority = "high"
	Urgent Priority = "urgent"
)

type Ticket struct {
	model.Model

	ID        int64     `json:"id"`
	Priority  Priority  `json:"priority"`
	CreatedAt time.Time `json:"created_at"`
}
```

```go
tickets, err := model.Query[models.Ticket]().
	InOrderOf("priority", models.Urgent, models.High).
	OrderBy("created_at").
	Get(r)
```

これにより、緊急チケットが最初、次に高優先度チケット、その後に低優先度と中優先度のチケットがまとめて、各グループ内では古い順に返されます。

<a name="comparing-models"></a>
### モデルの比較

2つのモデルインスタンスが同じデータベース行を表しているか確認するには（たとえばコメントの作成者がその投稿も書いたかを検証する）、ポインタを`model.Is`に渡します。

```go
post, err := model.Query[models.Post]().With("user", "comments.user").Find(r, r.PathValue("post"))
if err != nil {
	return web.Fail(err)
}

for _, comment := range post.Comments {
	fromAuthor := model.Is(comment.User, post.User)
	// …
}
```

`model.Is`は主キーと、レコードを返したデータベースコネクションを比較します。たとえば、アーカイブデータベースのユーザーとメインデータベースのユーザーは、どちらもIDが`1`である可能性があります。Laravelはそれらを別のユーザーとして扱います。トランザクションとその親コネクションは同じコネクションとして扱われます。

`Name`などのフィールドの変更は比較に影響しません。どちらかのポインタが`nil`、どちらかのIDがゼロ、または片方のモデルだけが記録されたコネクションを持つ場合、`model.Is`は`false`を返します。コンテキストを通じて渡したコネクションは、引き続き後続のクエリが実行される場所を決定します。

<a name="finding-a-model-from-a-route"></a>
## ルートからモデルを取得する

`model.FromRoute`はモデル型のスネークケース名をルートパラメータとして使用します。たとえば`BlogPost`は`{blog_post}`を読み取ります。ここでは`/posts/{post}`から`Post`を読み込む方法を示します。

```go
// routes/web.go
route.Get("/posts/{post}", posts.Show).Name("posts.show")
```

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

パラメータに別の名前がある場合は、`/articles/{article}`に対する`model.FromRoute[models.Post](r, "article")`のように明示的に渡します。

`FromRoute`はパラメータをモデルの`ID`フィールドの型にパースし、パースに失敗したか一致する行がない場合に`*db.NotFoundError`（`404`レスポンス）を返します。型付きキー（`post.UserID`など）をすでに持っている場合は、`model.Find`を直接呼びます。

```go
author, err := model.Find[models.User](r, post.UserID)
```

<a name="customizing-the-key"></a>
### キーのカスタマイズ

モデルのすべてのルートが`id`以外のカラム（`slug`など）で解決されるべき場合は、モデルに`RouteKeyName() string`を実装します。

```go
// models/post.go
func (Post) RouteKeyName() string { return "slug" }
```

URL生成は、モデルを渡すと`RouteKeyName`を自動的に尊重します。

```go
return web.RedirectRoute("posts.show", &post) // /posts/hello-world
```

単一のルートでは別のカラムでバインドし、それ以外では`id`を維持するには、ルートパスでカラム名をコロンに続けて指定します。

```go
// routes/web.go
route.Get("/blog/{post:slug}", posts.Show).Name("blog.show")
```

`model.FromRouteBy`でカラムを明示的に指定することも、モデルクエリで検索をスコープすることもできます（クエリに一致しないレコードには`404`を返します）。

```go
post, err := model.FromRouteBy[models.Post](r, "post", "slug")

post, err = model.Query[models.Post]().Scope(models.Published).FromRoute(r)
```

<a name="nested-models"></a>
### ネストしたモデル

`/users/{user}/posts/{post}`のようなネストしたルートでは、親の[リレーション](model-relationships.md#querying-related-models)を通じて子を解決します。別のユーザーの投稿へのリクエストは`404`を返し、2人のユーザーが同じslugを持つ投稿をそれぞれ所有できます。

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	post, err := model.Related[models.Post](&user).FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"user": user, "post": post})
}
```

`User`が`Post`への複数のリレーションを持つ場合は、リレーション名を`Related`に渡します。ルートパラメータを明示的に命名することもできます。たとえば`model.Related[models.Post](&user, "published_posts").FromRoute(r, "article")`は、ユーザーの公開済み投稿の中から`{article}`を検索します。

これは`belongs_to_many`リレーションでも動作します（たとえば`/teams/{team}/members/{user}`）。そのチームのメンバーだけに一致します。

<a name="creating-models"></a>
## モデルの作成

`model.Create`は行を挿入し、生成された主キー、[タイムスタンプ](#timestamps)、[データベースのデフォルト値](#database-defaults)を構造体に設定します。

```go
post := models.Post{Title: "My first post", UserID: user.ID}
if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}

return web.RedirectRoute("posts.show", &post)
```

挿入が一意制約に違反する場合（メールアドレスの重複など）、`db.IsUniqueViolation(err)`は`true`を返すため、リクエストを失敗させる代わりに分かりやすいバリデーションエラーを返せます。

<a name="taking-values-from-a-form"></a>
### フォームから値を受け取る

リクエスト入力からモデルを作成する場合、クライアントはフォームに表示していないフィールドを送信できます。リクエストを専用のフォーム構造体にバリデーションし、許可されたフィールドだけをモデルにコピーします。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: &form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

リクエスト入力をモデル構造体に直接バリデーションしないでください。そうするとクライアントが`votes`や`is_admin`などの機密カラムを設定できるようになります。

<a name="creating-many-models"></a>
### 複数モデルの作成

複数のモデルを単一のトランザクションで挿入するには、スライスを`model.CreateMany`に渡します。各レコードは[フック](#hooks)を実行し、[イベント](#events)をディスパッチし、生成されたキーを受け取ります。いずれかの挿入が失敗するとトランザクションはロールバックされ、スライスは変更されません。

```go
posts := []models.Post{
	{Title: "Release notes", UserID: user.ID},
	{Title: "Upgrade guide", UserID: user.ID},
}
if err := model.CreateMany(r, posts); err != nil {
	return web.Fail(err)
}

// posts[0].IDとposts[1].IDが新しいIDを保持している
```

数千行を挿入する一括インポートやシーダでは、代わりに`model.InsertMany`を使用します。生成されたキーを読み戻さずに複数行の`INSERT`文を実行し、[フック](#hooks)と[イベント](#events)をスキップします。

リレーションを通じてモデルを作成するには、[関連モデルの作成](model-relationships.md#creating-related-models)を参照してください。

<a name="finding-or-creating-models"></a>
### モデルの検索または作成

属性のセットに一致するレコードを取得し、一致する行がなければ作成するには、`model.FirstOrCreate`を呼びます。最初に検索用の属性を渡し、2番目に新しい行の追加属性を渡します（不要な場合は`nil`）。

```go
// models/tag.go
type Tag struct {
	model.Model

	ID        int64     `json:"id"`
	Slug      string    `json:"slug"`
	Name      string    `json:"name"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

```go
tag, _, err := model.FirstOrCreate[models.Tag](r,
	db.Values{"slug": form.Slug},
	db.Values{"name": form.Name},
)
```

`model.UpdateOrCreate`は同じ引数を受け取り、一致する行が見つかった場合に2番目の属性セットで既存の行を更新します。

```go
tag, _, err := model.UpdateOrCreate[models.Tag](r,
	db.Values{"slug": form.Slug},
	db.Values{"name": form.Name},
)
```

どちらの関数も、新しい行が作成されたかどうかを示す`bool`を返します。

```go
user, created, err := model.FirstOrCreate[models.User](r,
	db.Values{"email": profile.Email},
	db.Values{"name": profile.Name},
)
if err != nil {
	return web.Fail(err)
}

if created {
	// user.Emailにウェルカムメールをキューに入れる
}
```

検索用のカラム（`slug`や`email`）に一意インデックスを追加し、同時リクエストが重複行を挿入できないようにしてください。別のリクエストが先に行を挿入した場合、Laravelはその行を読み取ります。MariaDBでは、この読み取りが原因でデータベースがトランザクションをロールバックすることがあります。トランザクション全体を再試行するには、[`db.TransactionWithAttempts`](database.md#handling-deadlocks)を使用してください。

<a name="upserts"></a>
### アップサート

新しい行を挿入し、既存の行を単一のSQL文で更新するには（商品フィードの同期など）、モデル、一意に識別するカラム、および競合時に更新するカラムを`model.Upsert`に渡します。

```go
func ImportProducts(ctx context.Context) error {
	products := []models.Product{
		{SKU: "TSHIRT-M", Name: "T-shirt, medium", Price: 2500},
		{SKU: "TSHIRT-L", Name: "T-shirt, large", Price: 2500},
	}

	_, err := model.Upsert(ctx, products, []string{"sku"}, "name", "price")

	return err
}
```

識別用のカラムには一意インデックスが必要です。競合時、`Upsert`は`updated_at`とともに指定したカラムを更新します（更新カラムを渡さない場合は、`id`と`created_at`を除くすべての非識別カラムを更新します）。`InsertMany`と同様に、`Upsert`は生成されたIDを設定せず、フックやイベントも実行しません。

<a name="replicating-models"></a>
### モデルの複製

既存のモデルを新しい行にコピーするには（配送先住所から請求先住所を作成するなど）、`model.Replicate`を呼びます。ゼロにされたID、タイムスタンプ、リレーションを持つコピーを返し、それを変更して`model.Create`で挿入できます。

```go
billing := model.Replicate(shipping)
billing.Kind = "billing"
billing.Instructions = nil

if err := model.Create(r, &billing); err != nil {
	return web.Fail(err)
}
```

ゼロ値にリセットしたフィールド（`Instructions = nil`）は、作成時に`NULL`またはカラムのデータベースのデフォルト値を保存します。

<a name="updating-models"></a>
## モデルの更新

`model.Update`は指定したカラムと`updated_at`だけを書き込み、更新されたフィールドを構造体に再読み込みします。

```go
package posts

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Update(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[UpdatePost]()
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Update(r, &post, db.Values{"title": form.Title}); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

`values`が空の場合（またはすべての[`validation.Sometimes`](#updating-only-the-fields-a-request-sends)エントリが存在しない場合）、`model.Update`はクエリ、[`Updating`フック](#hooks)、[`Updated`イベント](#events)をスキップします。行がすでに存在しない場合、`Update`は`*db.NotFoundError`を返します。

複数の行を単一の文で更新するには、[複数行の更新](#updating-many-rows)を参照してください。

<a name="updating-only-the-fields-a-request-sends"></a>
### リクエストが送信したフィールドのみを更新する

`PATCH`リクエストや、クライアントが変更したフィールドだけを送信する部分的なフォームでは、オプションのフィールドを[`validation.Sometimes`](validation.md#fields-a-request-may-leave-out)で包み、`db.Values`内に直接渡します。Laravelは存在する各フィールドをアンラップし、リクエストが省略したフィールドは除外します。

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name validation.Sometimes[string]  `json:"name"`
	Bio  validation.Sometimes[*string] `json:"bio"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Bio, rule.Max(1000)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"name": form.Name,
		"bio":  form.Bio,
	}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

この形では、`{"name": "Taylor"}`は`name`を更新して`bio`に触れず、`{"bio": null}`は`bio`をクリアして`name`に触れません。`Sometimes`値を`db.Values`に直接渡すことは、`model.Update`、`model.Query[T]().Update`、`model.UpdateJoinRow`、`model.AttachWith`、`model.SyncWith`で動作します。

<a name="saving-every-column"></a>
### 全カラムの保存

モデル構造体の複数のフィールドをすでに変更している場合、`model.Save`は`id`と`created_at`を除くすべてのカラムを書き込み、`updated_at`を更新し、保存された行を再読み込みします。

```go
published := date.Now(r)
post.Title = "Release notes"
post.PublishedAt = &published

err := model.Save(r, &post)
```

`Save`は既存の行のみを更新し、モデルのIDがゼロの場合はエラーを返します。新しいレコードには`model.Create`を使用してください。

<a name="incrementing-a-column"></a>
### カラムのインクリメント

同時実行時でも更新が失われないように、数値カウンタ（投稿の投票数など）をアトミックに調整するには、`model.Increment`または`model.Decrement`を使用します。どちらもSQLで実行し（`votes = votes + 1`）、`updated_at`を更新し、[フック](#hooks)と[イベント](#events)を実行し、保存された値で構造体を更新します。

```go
err := model.Increment(r, &post, "votes", 1)
err = model.Decrement(r, &post, "votes", 1)
```

その他のSQL式には、`db.Raw`を`model.Update`に渡します: `db.Values{"rating": db.Raw("rating * ?", 1.1)}`。

<a name="updating-many-rows"></a>
### 複数行の更新

モデルをメモリにロードせずに、クエリに一致するすべての行を単一の`UPDATE`文で更新するには、モデルクエリで`Update`を呼びます。`updated_at`を自動的に更新し（明示的に設定した場合を除く）、影響を受けた行数を返します。

```go
package posts

import (
	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func PublishDrafts(r *web.Request) *web.Response {
	user := r.User[models.User]()

	_, err := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereNull("published_at").
		Update(r, db.Values{"published_at": date.Now(r)})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

クエリは`Increment`と`Decrement`もサポートします。

```go
changed, err := model.Query[models.Post]().WhereNotNull("published_at").Increment(r, "votes", 1)
```

クエリ更新はモデルのスキーマに対してカラム名を検証し、[JSONパス](#json-columns)と`db.Raw`式をサポートします。モデルをハイドレートせずにSQLで直接行を変更するため、[フック](#hooks)の実行や[イベント](#events)のディスパッチは行いません。クエリ更新には結合、`OrderBy`、`Limit`を含められません。

<a name="reloading-from-the-database"></a>
### データベースからの再読み込み

モデルとロード済みのリレーションをデータベースからその場で再読み込みするには、`model.Refresh`を呼びます。

```go
if err := model.Refresh(r, &post); err != nil {
	return web.Fail(err)
}
```

既存の構造体を変更せずに（またリレーションを再読み込みせずに）データベースから新しいコピーを取得するには、`model.Fresh`を呼びます。行が削除されている場合、どちらも`*db.NotFoundError`を返します。

```go
stored, err := model.Fresh(r, &post)
```

<a name="deleting-models"></a>
## モデルの削除

モデルインスタンスを削除するには、`model.Delete`に渡します。行がすでに削除されている場合、`Delete`は`*db.NotFoundError`を返します。

```go
func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Delete(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.index")
}
```

各モデルの[`Deleting`フック](#hooks)と[`Deleted`イベント](#events)を実行しながら、主キーで複数のモデルを削除するには、`model.Destroy`を呼びます。一致する行を1つのトランザクションでロードして削除し、削除した件数を返し、存在しないIDはスキップします。

```go
deleted, err := model.Destroy[models.Post](r, form.PostIDs...)
```

モデルをロードせずに一致する行をSQLで直接削除するには、モデルクエリで`Delete`を呼びます。[クエリ更新](#updating-many-rows)と同様に、クエリ削除はフックとイベントをスキップします。

```go
deleted, err := model.Query[models.Post]().WhereNull("published_at").Delete(r)
```

<a name="models-in-transactions"></a>
## トランザクション内のモデル

`model`パッケージのすべての関数は、その`context.Context`が運ぶデータベースコネクションに対して実行されます。[`db.Transaction`](database.md#transactions)内では、コールバックの`ctx`を各モデル呼び出しに渡して、すべての書き込みがまとめてコミットまたはロールバックされるようにします。

```go
func Vote(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	err = db.Transaction(r, func(ctx context.Context) error {
		vote := models.Vote{PostID: post.ID}
		if err := model.Create(ctx, &vote); err != nil {
			return err
		}

		return model.Increment(ctx, &post, "votes", 1)
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

`ctx`ではなく`r`を渡す呼び出しはトランザクション外で実行され、エラー時にロールバックされません。

<a name="serializing-models"></a>
## モデルのシリアライズ

モデルは、標準の`json`構造体タグを使用して、`web.JSON`から返されたとき、または[Inertia](inertia.md)のpropsとして渡されたときに、直接JSONにシリアライズされます。

パスワードハッシュ、rememberトークン、内部メモなど機密カラムをJSONレスポンスから隠すには、`json:"-"`タグを付けます。`json:"-"`のない[`crypt.Encrypted`](encryption.md#encrypting-model-columns)フィールドはマーシャルに失敗するため、暗号化された秘密が誤ってブラウザに漏洩しません。

```go
// models/user.go
type User struct {
	model.Model

	ID            int64     `json:"id"`
	Name          string    `json:"name"`
	Email         string    `json:"email"`
	Password      string    `json:"-"`
	RememberToken *string   `json:"-"`
	InternalNotes *string   `json:"-"`
	CreatedAt     time.Time `json:"created_at"`
}
```

標準の`json`タグオプションは通常どおり動作し、`omitzero`（未ロードの[リレーション](model-relationships.md#serializing-relationships)とゼロ値を省略する）や`json:"createdAt"`のようなカスタムフィールド名を含みます。

エンドポイントがモデルと異なるJSON形状を必要とする場合は、専用のレスポンス構造体を定義し、`web.JSON`で返します。

```go
type PublicProfile struct {
	ID   int64  `json:"id"`
	Name string `json:"name"`
}

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(PublicProfile{ID: user.ID, Name: user.Name})
}
```

<a name="hooks"></a>
## フック

記事のslugをタイトルと同期させる、ロックされた記事への編集を防ぐなど、書き込みの発生元に関係なくモデルのすべての書き込みに適用されるべき不変条件があります。モデルフックはポインタレシーバのメソッドで、単一モデルの各書き込みで行が変更される前に実行され、保留中の値を変更したり、エラーを返して書き込みを中止したりできます。必要なフックだけを実装してください。

```go
// models/article.go
package models

import (
	"context"
	"errors"
	"strings"
	"time"

	"go.laravel.com/db"
	"go.laravel.com/model"
)

var ErrLocked = errors.New("the article is locked")

type Article struct {
	model.Model

	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Slug      string    `json:"slug"`
	Locked    bool      `json:"locked"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

func (a *Article) Creating(ctx context.Context) error {
	a.Slug = slug(a.Title)

	return nil
}

func (a *Article) Updating(ctx context.Context, values db.Values) error {
	if a.Locked {
		return ErrLocked
	}
	if title, ok := values["title"].(string); ok {
		values["slug"] = slug(title)
	}

	return nil
}

func (a *Article) Deleting(ctx context.Context) error {
	if a.Locked {
		return ErrLocked
	}

	return nil
}

func slug(title string) string {
	return strings.ToLower(strings.Join(strings.Fields(title), "-"))
}
```

| フック | 受け取る | 実行タイミング |
| --- | --- | --- |
| `Creating(ctx)` | 挿入されようとしているモデル | 挿入前。挿入はフックが加えた変更を書き込む |
| `Updating(ctx, values)` | 現在のモデルと書き込まれている`db.Values` | 更新前。更新は`values`に加えられた変更を書き込む |
| `Deleting(ctx)` | モデル | 削除前 |

`Updating`の間、モデルはまだ前の値を保持し、`values`には入力される変更（または`model.Save`の場合はすべてのカラム）が含まれているため、更新後のフィールドは`values`から読み取ります。

フックは書き込みと同じトランザクション内で実行され、`ctx`はそのトランザクションを運ぶため、フック内で行うデータベースクエリは書き込みが失敗するとロールバックされます。`ErrLocked`などのフックエラーを特定のHTTPステータスにマップするには、ハンドラで`errors.Is(err, models.ErrLocked)`を確認するか、エラーに[`StatusCode() int`](errors.md#errors-with-their-own-status)メソッドを実装します。

<a name="events"></a>
## イベント

単一モデルの各書き込みの後、Laravelは`model.Created[M]`、`model.Updated[M]`、または`model.Deleted[M]`の[イベント](events.md)をディスパッチします。ハンドラに副作用を結合せずにモデルの書き込みに反応するリスナを登録できます（たとえば新しいユーザーが登録するたびにウェルカムメールを送信する）。

```go
// listeners/send_welcome_email.go
package listeners

import (
	"context"

	"go.laravel.com/model"

	"app/models"
)

func SendWelcomeEmail(ctx context.Context, e model.Created[models.User]) error {
	// e.Model.Emailにウェルカムメールを送信する

	return nil
}
```

リスナを`listeners.All`に登録します。

```go
// listeners/listeners.go
var All = []laravel.Listener{
	laravel.Listen(SendWelcomeEmail),
}
```

すべてのモデルイベントは、影響を受けたレコードを`e.Model`として公開します。[トランザクション](#models-in-transactions)内では、リスナはトランザクションがコミットするまで待機し、ロールバックされた場合はスキップされるため、サインアップに失敗したのにメールが送信されることを防ぎます。代わりにトランザクション内でリスナを同期的に実行するには、[`laravel.ListenAtDispatch`](events.md#running-listeners-in-the-transaction)で登録します。

`model.Updated`イベントには、変更されたカラムとその`Old`および`New`値を調べるための`e.Changes`と`e.Changed(column)`も含まれます。

```go
func NotifyPreviousEmail(ctx context.Context, e model.Updated[models.User]) error {
	change, ok := e.Changed("email")
	if !ok {
		return nil
	}

	// アカウントがe.Model.Emailを使うようになったことをchange.Old.(string)に通知する

	return nil
}
```

<a name="muting-events"></a>
### イベントのミュート

モデルイベントをディスパッチせずに書き込みを行うには（たとえばウェルカムメールを送るべきでない[シーダ](seeding.md)内など）、`event.Muted(ctx)`を渡します。モデルフックは引き続き実行されるため、slugのような派生フィールドは依然として設定されます。

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/models"
)

func users(ctx context.Context) error {
	users := []models.User{
		{Name: "Taylor", Email: "taylor@laravel.com"},
		{Name: "Abigail", Email: "abigail@laravel.com"},
	}

	return model.CreateMany(event.Muted(ctx), users)
}
```

<a name="which-writes-run-hooks-and-events"></a>
### どの書き込みでフックとイベントが実行されるか

フックとイベントは、モデルインスタンスを操作する書き込みにのみ実行されます。一括クエリ書き込み、`model.Upsert`、`model.InsertMany`はモデルをハイドレートせずにSQLで直接行を変更するため、どちらもスキップします。

| 書き込み | フック | イベント |
| --- | --- | --- |
| `model.Create`、`model.CreateMany`、`model.CreateRelated`、`model.CreateManyRelated` | `Creating` | `Created` |
| `model.FirstOrCreate` | 挿入時は`Creating` | 挿入時は`Created` |
| `model.UpdateOrCreate` | 挿入時は`Creating`、更新時は`Updating` | 挿入時は`Created`、更新時は`Updated` |
| `model.Update`、`model.Save`、`model.Increment`、`model.Decrement` | `Updating` | `Updated` |
| `model.Delete`、`model.Destroy` | `Deleting` | 各モデルで`Deleted` |
| `model.Upsert`、`model.InsertMany`、クエリの`Update` / `Delete` | なし | なし |

<a name="testing"></a>
## テスト

テストでは、[ファクトリ](factories.md)でレコードをシードし、ルートを実行し、[データベースアサーション](testing.md#database-assertions)でデータベースの状態を検証します。アプリケーションの`tests.New`ヘルパはデータベースを自動的に[リフレッシュする](testing.md#refreshing-the-database)ため、すべてのテストがクリーンなスキーマで始まります。

```go
// tests/feature/posts_test.go
func TestUsersCanDeleteTheirPosts(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	post := client.Create(factories.Post.For(user))

	client.ActingAs(&user).Delete(fmt.Sprintf("/posts/%d", post.ID)).AssertRedirect("/posts")

	client.AssertModelMissing(&post)
}
```

自動増分シーケンスはテストをまたいで増え続けるため、`1`のようなハードコードされた数値ではなく、ファクトリが返すID（`post.ID`）に対してアサートしてください。データベースアサーション、テストデータベースのリフレッシュとシーディング、モデルイベントのテストの詳細は、テストガイドの[データベースアサーション](testing.md#database-assertions)の節を参照してください。
