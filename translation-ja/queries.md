# データベース：クエリビルダ

- [イントロダクション](#introduction)
- [クエリの実行](#running-queries)
    - [行の取得](#retrieving-rows)
    - [集計](#aggregates)
    - [チャンク化とストリーミング](#chunking-and-streaming)
- [SELECT文](#select-statements)
- [条件](#conditions)
    - [カラムと値の比較](#comparing-columns-and-values)
    - [条件の組み合わせ](#combining-conditions)
    - [リストと範囲](#lists-and-ranges)
    - [サブクエリとexists](#subqueries-and-exists)
    - [JSONカラム](#json-columns)
    - [日付](#dates)
    - [フルテキスト検索](#full-text-search)
    - [ベクトル類似性](#vector-similarity)
- [並び替え、グループ化、制限、オフセット](#ordering-grouping-limit-and-offset)
- [条件節](#conditional-clauses)
- [JOIN](#joins)
- [UNION](#unions)
- [生の式](#raw-expressions)
- [INSERT文](#inserts)
    - [UPSERT](#upserts)
- [UPDATE文](#updates)
    - [更新または挿入](#update-or-insert)
    - [別のソースからの更新](#updating-from-another-source)
- [DELETE文](#deletes)
- [接続とトランザクション](#connections-and-transactions)
    - [悲観的ロック](#pessimistic-locking)
- [デバッグ](#debugging)

<a name="introduction"></a>
## イントロダクション

ほとんどのデータベース操作は、行の読み書きに行き着きます。最近の投稿を一覧したり、注文を数えたり、非アクティブなレコードをアーカイブしたりする操作です。クエリビルダを使えば、こうしたクエリをGoのメソッド呼び出しとして組み立て、行を自分の構造体へスキャンできます。

Laravelは使用中のデータベース向けのSQLを書き、すべての値をパラメータとしてバインドし、PostgreSQL、MySQL、MariaDB、SQLiteでクエリを実行します。使用する接続、リードレプリカ、トランザクションは[生のクエリ](database.md#running-queries)と同じです。[モデル](models.md)はクエリビルダの上に構築されているため、このページの読み取り、更新、削除はモデルクエリでも機能します。

`db.Table`を使うと、テーブルに対するクエリを開始できます。`*db.Query`を返すので、`Get`のようなメソッドで実行する前にクエリへ句をチェーンできます。たとえば、次のハンドラは公開済みの投稿を人気順に10件一覧します。

```go
// handlers/posts/posts.go
package posts

import (
	"time"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Post struct {
	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes"`
	PublishedAt *time.Time `json:"published_at"`
}

func Index(r *web.Request) *web.Response {
	posts, err := db.Table("posts").
		WhereGt("votes", 100).
		WhereNotNull("published_at").
		OrderByDesc("votes").
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

`Get`は行のスライスを返し、[行を構造体へマッピングする](database.md#mapping-rows-to-structs)で説明するように、カラムを名前でフィールドに照合します。

クエリはふつうのGoの値です。各句のメソッドは新しいクエリを返して元のクエリを変更しないので、クエリを保存したり、関数へ渡したり、複数回実行したりできます。コンテキストを受け取るメソッド(`Get`、`Count`、`Update`)を呼ぶまでデータベースへは何も届きません。ハンドラではリクエスト`r`を渡します。ジョブ、コマンド、自前の関数では、受け取った`context.Context`を渡します。クエリはコンテキストが運ぶデータベースで実行され、コンテキストが属する[トランザクション](#connections-and-transactions)に参加します。

```go
published := db.Table("posts").WhereNotNull("published_at")

total, err := published.Count(ctx)
if err != nil {
	return err
}

posts, err := published.OrderByDesc("votes").Limit(20).Get[Post](ctx)
```

<a name="running-queries"></a>
## クエリの実行

<a name="retrieving-rows"></a>
### 行の取得

これらのメソッドはクエリを実行し、読み取った内容を角括弧で指定した型へスキャンします。

| メソッド | 戻り値 |
| --- | --- |
| `Get[T](ctx)` | すべての行を`[]T`として |
| `First[T](ctx)` | 最初の行を`T`として。行がなければ`*db.NotFoundError` |
| `Find[T](ctx, id)` | `id`カラムが`id`に等しい行を`T`として。行がなければ`*db.NotFoundError` |
| `Sole[T](ctx)` | 一致する唯一の行を`T`として。行がなければ`*db.NotFoundError`、複数あれば`*db.MultipleRowsError` |
| `Value[V](ctx, column)` | 最初の行の1カラム。行がなければ`*db.NotFoundError` |
| `Pluck[V](ctx, column)` | すべての行の1カラムを`[]V`として |
| `Exists(ctx)` | 一致する行があるかどうか |

たとえば、ユーザーのメールアドレスや、注目の投稿のタイトルを読み取れます。

```go
email, err := db.Table("users").WhereEq("name", "Taylor").Value[string](ctx, "email")

titles, err := db.Table("posts").WhereEq("featured", true).Pluck[string](ctx, "title")
```

`NULL`になり得るカラムは、`NULL`のとき`nil`になる`Value[*string]`のようなポインタとして読み取ります(既存のポインタへスキャンする場合、`GetInto`、`FirstInto`、`FindInto`、`SoleInto`はポインタの出力先を受け付けます)。

`*db.NotFoundError`は`404`で応答するので、1件のレコードを表示するハンドラはエラーを`web.Fail`へ渡せばよく、独自のチェックは不要です。`Find`には`r.PathValue`の文字列ではなく`r.PathInt`の整数を渡してください。PostgreSQLは`hello`のような非数値テキストを整数カラムで拒否し、リクエストは`404`ではなく`500`で失敗します。

```go
func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	post, err := db.Table("posts").Find[Post](r, id)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

<a name="aggregates"></a>
### 集計

`Count`と`CountDistinct`は`int`を返します。`Sum`、`Avg`、`Min`、`Max`はカラムの集計値を角括弧の型として返します。

```go
users, err := db.Table("users").Count(ctx)

votes, err := db.Table("posts").WhereEq("user_id", 42).Sum[int64](ctx, "votes")

rating, err := db.Table("reviews").Avg[*float64](ctx, "stars")

buyers, err := db.Table("orders").WhereMonth("created_at", "=", 11).CountDistinct(ctx, "user_id")
```

一致する行がないとき、`Sum`は`0`を返しますが、`Avg`、`Min`、`Max`は`NULL`を読み取ります。クエリが一致する行がない可能性がある場合は、それらのメソッドからポインタ(たとえば`Max[*int64]`)を読み取ります。`NULL`のときは`nil`です。

注文の合計のような`decimal`カラムを、`float64`なら丸めてしまう桁もすべて保持する[`numeric.Decimal`](database.md#dates-times-and-decimals)へ合計します。

```go
import "go.laravel.com/numeric"

revenue, err := db.Table("orders").WhereEq("status", "paid").Sum[numeric.Decimal](ctx, "total")
```

<a name="chunking-and-streaming"></a>
### チャンク化とストリーミング

数千行を処理する必要があるとき、すべてを一度にメモリへ載せたくはありません。`ChunkByID`は、整数、UUID、ULID、文字列などの一意でnullでないキーで並べた行のページのイテレータを返します。各ページは前のページの最後のキーより後ろから始まるので、ループは読み取った行を更新したり削除したりできます。行の型は角括弧で指定してください。

```go
type User struct {
	ID    int64
	Email string
}

inactive := db.Table("users").WhereEq("active", false)

for users, err := range inactive.ChunkByID[User](ctx, 100, "id") {
	if err != nil {
		return err
	}

	ids := make([]int64, len(users))
	for i, user := range users {
		ids[i] = user.ID
	}

	_, err = db.Table("users").
		WhereIn("id", ids).
		Update(ctx, db.Values{"archived": true})
	if err != nil {
		return err
	}
}
```

キーを高い順から低い順へたどるには、`ChunkByIDDesc`を使います。`LazyByID`と`LazyByIDDesc`は同じ引数を受け取り、一度に1ページずつクエリしながら、1行ずつ返します。

```go
for user, err := range db.Table("users").LazyByIDDesc[User](ctx, 500, "id") {
	if err != nil {
		return err
	}

	fmt.Println(user.ID, user.Email)
}
```

`Chunk(ctx, size)`は代わりに制限とオフセットでページ分割するので、クエリには`OrderBy`が必要です。ループが一致する行を変えない場合にだけ使ってください。`Cursor`は1つのクエリのすべての行をストリームし、ループが終わるまで接続を保持します。トランザクション内では、カーソルのループ内のクエリは`db.ErrCursorOpen`で失敗するので、ループが書き込みを必要とする場合は先に`Get`で行を読み取ってください。

<a name="select-statements"></a>
## SELECT文

データベーステーブルから常にすべてのカラムを選択したいわけではありません。`Select`で必要なカラム(オプションの`as`エイリアスを含む)を指定し、`Distinct`で一意な行だけを返します。`Select`を呼ぶたびに、クエリがすでに読み取るカラムへ追加されます。

```go
type author struct {
	ID     int64
	Author string
}
authors, err := db.Table("users").Select("id", "users.name as author").Get[author](ctx)

roles, err := db.Table("users").Distinct().Pluck[string](ctx, "role")
```

Laravelは`Select`へ渡したすべての名前をクォートするので、`Select("count(*)")`は`count(*)`という名前のカラムを読み取ります。式を選択するには、`SelectRaw`を使います。

```go
type userTotal struct {
	UserID        int64
	LifetimeTotal int64
}
totals, err := db.Table("orders").
	Select("user_id").
	SelectRaw("sum(total) as lifetime_total").
	GroupBy("user_id").
	Get[userTotal](ctx)
```

> [!WARNING]
> LaravelはSQLインジェクションを防ぐためにすべてのテーブル名とカラム名をクォートしますが、信頼できないリクエスト入力をカラム名として渡せば、ユーザーが読んだり並び替えたりするべきでないカラムを露出させることはあり得ます。ユーザーが指定したカラム名は、クエリへ渡す前に必ず明示的な許可リストと照合して検証してください。

<a name="conditions"></a>
## 条件

<a name="comparing-columns-and-values"></a>
### カラムと値の比較

一般的な比較には演算子ヘルパのメソッドを、演算子を明示的に渡したいときは`Where`を使ってください。

```go
db.Table("users").WhereEq("active", true).WhereGe("votes", 100)

db.Table("users").Where("votes", ">=", 100)
```

| ヘルパ | `Or`ヘルパ | 演算子 | SQL |
| --- | --- | --- | --- |
| `WhereEq(column, value)` | `OrWhereEq` | `=` | `=` |
| `WhereNe(column, value)` | `OrWhereNe` | `<>`, `!=` | `<>` |
| `WhereLt(column, value)` | `OrWhereLt` | `<` | `<` |
| `WhereLe(column, value)` | `OrWhereLe` | `<=` | `<=` |
| `WhereGt(column, value)` | `OrWhereGt` | `>` | `>` |
| `WhereGe(column, value)` | `OrWhereGe` | `>=` | `>=` |
| `Where(column, "like", value)` | `OrWhere` | `like`, `not like` | `like`, `not like` |

これ以外の演算子を使うクエリは実行時に失敗するので、変数から渡した演算子がSQLを注入することはできません。

`Where`の値は常にバインドパラメータなので、そこに文字列を渡してもカラム名として読まれることはありません。同じ行の2つのカラムを比較するには(たとえば、作成後に編集された投稿)、`WhereColumn`を使います。

```go
db.Table("posts").WhereColumn("updated_at", ">", "created_at")
```

`like`演算子はMySQLとSQLiteでは大文字と小文字を区別しませんが、PostgreSQLでは区別するため、`T%`は`taylor`に一致しません。どのデータベースでも同じ動作になるパターンには、最後の引数で大文字と小文字を区別するかを指定する`WhereLike`を使ってください。検索ボックスは通常大文字と小文字を区別しませんが、クーポンコードは区別するかもしれないので、`SUMMER25`と`summer25`は別のコードです。

```go
db.Table("users").WhereLike("name", "%taylor%", false)
db.Table("coupons").WhereLike("code", "SUMMER%", true)
```

`WhereNotLike`は同じ引数を受け取り、一致しない行を残します。`OrWhereLike`と`OrWhereNotLike`は条件を`or`で結合します。

検索ボックスには、カラム内のどこにでもテキストを大文字と小文字を区別せずに探す`WhereContains`を使ってください。`%`と`_`をリテラルとして扱うので、`50%`の検索が`500`に一致することはありません。

```go
db.Table("offers").WhereContains("title", "50%")
```

`WhereNull`は`NULL`を、`WhereNotNull`は`IS NOT NULL`をチェックします。`Where("deleted_at", "=", nil)`のように`nil`と比較しても`is null`を書き出します。

```go
db.Table("users").WhereNotNull("email_verified_at")
```

SQLでは、`Where("team_id", "<>", 2)`は`team_id`が`NULL`の行を除外します。そうした行も含めたい場合は、`NULL`を独自の値として扱う`WhereDistinctFrom`を使います。`WhereNotDistinctFrom`はその逆で、`NULL`が`NULL`に一致する等価比較です。

```go
var teamID *int64 // チームに所属しないユーザーはnil

db.Table("users").WhereDistinctFrom("team_id", 2)
db.Table("users").WhereNotDistinctFrom("team_id", teamID)
```

専用のメソッドがないデータベース固有の演算子(PostgreSQLの正規表現演算子`~*`など)には、[`WhereRaw`](#raw-expressions)で条件を書いてください。

```go
db.Table("users").WhereRaw("email ~* ?", pattern)
```

<a name="combining-conditions"></a>
### 条件の組み合わせ

`Where`はそれぞれ`and`で結合した条件を追加し、`OrWhere`は`or`で結合した条件を追加します。SQLと同じように、`and`が`or`より先にまとまるので、`Where(a).OrWhere(b).Where(c)`は`a or (b and c)`と評価されます。条件を自分でまとめるには、`WhereGroup`に関数を渡します。関数が追加した条件が括弧で囲まれます。

```go
posts := db.Table("posts").
	WhereNotNull("published_at").
	WhereGroup(func(q *db.Query) *db.Query {
		return q.WhereEq("featured", true).OrWhereGe("votes", 50)
	})
```

```sql
select * from "posts" where "published_at" is not null and ("featured" = $1 or "votes" >= $2)
```

`OrWhereGroup`はグループを`or`で結合します。クエリに`OrWhere`のほかにも条件がある場合は、`OrWhere`をグループの内側に置いてください。そうすれば、共有の関数が後から追加した条件もすべての行に適用されます。

<a name="lists-and-ranges"></a>
### リストと範囲

`WhereIn`は値がスライスに含まれる行を残し、`WhereNotIn`は値が含まれない行を残します。空のスライスは`WhereIn`ではどの行にも一致せず、`WhereNotIn`ではすべての行に一致します。

```go
ids := []int64{3, 7, 42}

db.Table("users").WhereIn("id", ids)
db.Table("posts").WhereNotIn("status", []string{"draft", "archived"})
```

`WhereBetween`は値が両端を含む範囲にある行を残します。

```go
db.Table("users").WhereBetween("votes", 1, 100)
```

<a name="subqueries-and-exists"></a>
### サブクエリとexists

`WhereIn`と`WhereNotIn`に別のクエリを渡してサブクエリの結果と照合したり、`Where`の値として渡してサブクエリの単一の値と比較したりできます。サブクエリは`db.Table`で組み立て、実行するメソッドは省きます。

```go
following := db.Table("follows").Select("followed_id").WhereEq("follower_id", 42)

feed := db.Table("posts").WhereIn("user_id", following)

largest := db.Table("orders").SelectRaw("max(total)")

biggestOrders := db.Table("orders").WhereEq("total", largest)
```

サブクエリを比較の左辺に置きたい場合は、`WhereSub`を使ってください。サブクエリは`WhereColumn`を使って、外側のクエリのカラムをテーブル名で参照します。たとえば、次のクエリはプランの名前が`"Pro"`のすべてのユーザーを取得します。

```go
plan := db.Table("plans").Select("name").WhereColumn("plans.id", "=", "users.plan_id")

proUsers := db.Table("users").WhereSub(plan, "=", "Pro")
```

サブクエリの値をカラムとして選択するには、エイリアスとともに`SelectSub`を使います。たとえば、次のクエリは各ユーザーの名前と、投稿の合計数を`posts_count`として選択します。

```go
posts := db.Table("posts").SelectRaw("count(*)").WhereColumn("posts.user_id", "=", "users.id")

type author struct {
	Name       string
	PostsCount int64
}
authors, err := db.Table("users").Select("name").SelectSub(posts, "posts_count").Get[author](ctx)
```

サブクエリの値で行を並び替えるには、`OrderBySub`か`OrderBySubDesc`を使います。たとえば、次のクエリはユーザーを最後のログインで並び替え、最後にログインしたユーザーから一覧します。

```go
lastLogin := db.Table("logins").
	SelectRaw("max(created_at)").
	WhereColumn("logins.user_id", "=", "users.id")

users := db.Table("users").OrderBySubDesc(lastLogin)
```

`WhereExists`はサブクエリが少なくとも1行を返す行に一致し、`WhereNotExists`はそれ以外の行に一致します。たとえば、次のクエリは少なくとも1つの注文をしたすべてのユーザーを取得します。

```go
orders := db.Table("orders").WhereColumn("orders.user_id", "=", "users.id")

customers := db.Table("users").WhereExists(orders)
```

<a name="json-columns"></a>
### JSONカラム

カラム名に`->`を使うとJSONカラムの内側を読み取れ、配列の要素には`[n]`を使います。パス付きのカラムは`Where`、`WhereIn`、`WhereNull`、`Select`、`OrderBy`、`GroupBy`、および集計で使えます。

```go
db.Table("users").WhereEq("options->language", "en")
db.Table("users").WhereEq("options->languages[0]", "en")
db.Table("users").WhereEq("options->notifications->mentions", true)
```

文書が持つ型に合わせて比較してください。JSONの数値には数値を、JSONの文字列には文字列を渡します。SQLiteでは、`WhereEq("options->size", "3")`は`{"size": 3}`に一致しません。

JSONの配列とオブジェクトのキーもクエリできます。`WhereJSONContains`は配列が値かスライスのすべての値を含む行を残し、`WhereJSONDoesntContain`はそれ以外の行を残します。`WhereJSONContainsKey`は(`null`を保持するキーでも)文書にキーがある行を残し、`WhereJSONDoesntContainKey`はそれ以外の行を残します。`WhereJSONLength`は配列の長さを比較します。

```go
db.Table("users").WhereJSONContains("options->languages", "en")
db.Table("users").WhereJSONContains("options->languages", []string{"en", "de"})
db.Table("users").WhereJSONDoesntContainKey("options->theme")
db.Table("users").WhereJSONLength("options->languages", ">", 1)
```

選択したJSONパスは、テキストを保持しているとき`string`へスキャンされます。パスを構造体のフィールドへスキャンするには、フィールドに一致するエイリアスを付けてください。

```go
type userLanguage struct {
	Name     string
	Language string
}
users, err := db.Table("users").Select("name", "options->language as language").Get[userLanguage](ctx)
```

<a name="dates"></a>
### 日付

`WhereDate`、`WhereTime`、`WhereYear`、`WhereMonth`、`WhereDay`を使って、日付と時刻カラムの一部を比較できます。`WhereDate`と`WhereTime`はテキストか`time.Time`を受け取ります。

```go
db.Table("orders").WhereDate("created_at", "=", "2026-10-31")
db.Table("orders").WhereYear("created_at", "=", 2026)
```

これらの句はカラムを関数で包むので、データベースはそのカラムのインデックスを使えません。大きなテーブルでは、代わりに`WhereBetween("created_at", start, end)`のように範囲でカラムを比較してください。

多くの日付条件は現在時刻と比較します。期限を過ぎた請求書や今日注文された注文などです。`WherePast`と`WhereFuture`はカラムを現在時刻と比較します。`WhereToday`、`WhereBeforeToday`、`WhereAfterToday`はカラムの日付を今日の日付と比較します。

```go
db.Table("invoices").WherePast("due_at").WhereNull("paid_at")
db.Table("orders").WhereToday("created_at")
db.Table("events").WhereAfterToday("starts_at")
```

現在も含めるには、`WhereNowOrPast`、`WhereNowOrFuture`、`WhereTodayOrBefore`、`WhereTodayOrAfter`を使ってください。日付カラムの値が`NULL`の行は、これらの条件のどれにも一致しません。

これらの条件は、クエリの実行時にコンテキストからLaravelのUTCの時計を読み取ります。特定のユーザーのタイムゾーンでの「今日」が必要な場合は、代わりにそのユーザーの1日の始まりと終わりの間の範囲をクエリしてください。

```go
chicago, err := time.LoadLocation("America/Chicago")
if err != nil {
	return err
}

start := date.TodayIn(ctx, chicago).In(chicago)
end := start.AddDate(0, 0, 1)

db.Table("orders").WhereGe("created_at", start).WhereLt("created_at", end)
```

<a name="full-text-search"></a>
### フルテキスト検索

`like`条件は大きなテキストカラムでは遅くなり、一致を順位付けできません。記事や投稿の検索ボックスには、代わりにフルテキスト検索を使ってください。`db.FullText`は、カラムが検索語を正確な部分文字列ではなく単語として含む行に一致する検索を表します。PostgreSQL、MySQL、MariaDBで動作します。`WhereFullText`で検索によって絞り込むだけでは結果は並び替えられないので、最も関連する一致を先にしたい場合は同じ検索を`OrderByRelevance`へ渡してください。

```go
func Search(r *web.Request) *web.Response {
	var params struct {
		Q string `json:"q"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	search := db.FullText{Columns: []string{"title", "body"}, Terms: params.Q}

	posts, err := db.Table("posts").
		WhereFullText(search).
		OrderByRelevance(search).
		Limit(10).
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

カラムには、検索するカラムまさにそのものに対するフルテキストインデックスが必要です。マイグレーションで[`table.FullText`](schema.md#creating-indexes)を使って作成します。たとえば`table.FullText("title", "body")`です。

検索語のデータベースによる解析方法は`db.FullText`の`Mode`フィールドでカスタマイズでき、PostgreSQLのテキスト検索設定は`Language`フィールドで設定できます。別の設定をしない限り`english`です。

```go
search := db.FullText{
	Columns:  []string{"title", "body"},
	Terms:    `"query builder" -legacy`,
	Mode:     db.WebSearch,
	Language: "english",
}
```

| モード | データベース | 説明 |
| --- | --- | --- |
| `db.NaturalLanguage` | PostgreSQL、MySQL、MariaDB | デフォルト。PostgreSQLはすべての単語を含む行に一致し、MySQLとMariaDBはそのうちいずれかを含む行に一致します |
| `db.WebSearch` | PostgreSQL | 検索エンジンの構文: フレーズには引用符、`or`、単語を除外する`-` |
| `db.Phrase` | PostgreSQL | 単語がこの順で隣り合っているものに一致 |
| `db.Boolean` | MySQL、MariaDB | ブールモード: 必須の単語の前に`+`、除外する単語の前に`-`、プレフィックスの後に`*` |
| `db.Expanded` | MySQL、MariaDB | 最良の一致から得た単語で検索を拡張 |

別のデータベースのモードを使うクエリは実行時に失敗します。PostgreSQLは単語を語幹処理するので、"running"は"run"を見つけます。MySQLは行わないので、単語の先頭に一致させるには`db.Boolean`モードで`run*`を検索します。

MySQLとMariaDBはまだコミットされていない行を検索できないうえ、テストの行は決してコミットされないので、検索する行を挿入するテストは何も見つけません。テストが[`laraveltest.SeedOnce`](testing.md#seeding-the-database)で実行するシーダで行を挿入してください。シーダの行はコミットされます。

> [!WARNING]
> `db.Boolean`モードは`taylor@example.com`や`C++`のような普通の入力では構文エラーで失敗します。アプリケーション自身が書く用語にだけ使ってください。検索ボックスからのテキストには、MySQLではデフォルトのモードを、PostgreSQLでは`db.WebSearch`を使ってください。

<a name="vector-similarity"></a>
### ベクトル類似性

ベクトル検索は、正確な単語の一致ではなく意味で行を見つけます。各行にベクトル埋め込みを保存し、対象の埋め込みに最も近い行をクエリします。ベクトルクエリは[pgvector](https://github.com/pgvector/pgvector)拡張を使うPostgreSQLと、MariaDB 11.7以降で動作します。カラムは[`table.Vector`](schema.md#vector-columns)で作成します。

[AI SDK](ai.md#querying-embeddings)を使うと、行の挿入や更新のときにプレーンテキストを`db.Embed`で包めば、Laravelがクエリを実行する前に埋め込みを自動で生成します。

```go
err := db.Table("documents").Insert(ctx, db.Values{
	"title":     "Napa Valley Guide",
	"embedding": db.Embed("Napa Valley has great wine."),
})
```

`WhereVectorSimilarTo(column, target, minSimilarity)`は、対象との類似度が`minSimilarity`以上の行へ絞り込み、最も近い一致を先に並び替えます。コサイン類似度は-1から1の範囲で、同じ方向を向くベクトルは1、直交するベクトルは0、逆方向のベクトルは-1になります。プレーンな文字列を渡すと、検索の埋め込みを自動で生成してキャッシュします。

```go
type Document struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Embedding db.Vector `json:"-"`
}

documents, err := db.Table("documents").
	WhereVectorSimilarTo("embedding", "best wineries in Napa Valley", 0.4).
	Limit(10).
	Get[Document](ctx)
```

すでに埋め込みベクトルを持っている場合(別の行から読み戻した`db.Vector`、`ai.Embedding`、`[]float32`など)、代わりにそれを直接`Insert`、`WhereVectorSimilarTo`、`OrderByVectorDistance`へ渡してください。

```go
embedding := db.Vector{0.12, -0.53, 0.88}

documents, err := db.Table("documents").
	WhereVectorSimilarTo("embedding", embedding, 0.4).
	Limit(10).
	Get[Document](ctx)
```

検索に使う埋め込みは、カラムと同じ数の次元を持つ必要があります。類似度に関係なく最も近い行を見つけるには(たとえば、検索フレーズや読者が閲覧中の文書に最も近い5つの文書)、`OrderByVectorDistance("embedding", document.Embedding)`(またはプレーンな文字列を渡す)を制限とともに使います。保存されたベクトルは`db.Vector`フィールドへスキャンされ、そのままどちらのメソッドへ渡せます。埋め込みの生成、キャッシュ、クエリについてさらに学ぶには、[AI SDKガイド](ai.md#querying-embeddings)を参照してください。

<a name="ordering-grouping-limit-and-offset"></a>
## 並び替え、グループ化、制限、オフセット

`OrderBy`はクエリ結果をカラムで昇順に並び替え、`OrderByDesc`は降順に並び替えます。複数のカラムで並び替えるには呼び出しを連鎖させます。

```go
db.Table("users").OrderByDesc("created_at").OrderBy("name")
```

`Latest()`と`Oldest()`は`created_at`で新しい順、古い順に並び替えます。投稿の公開日など、別のカラムを渡すこともできます。

```go
db.Table("logins").Latest().Limit(10)
db.Table("posts").Oldest("published_at")
```

`NULL`になり得ないカラム(たとえば`created_at`)で並び替えてください。データベースによって`NULL`の並び位置が異なるためです。

選んだ順序の値リストで行を並び替えるには(たとえば、サポートチームが作業する順序でチケットのステータスを並べる場合)、`InOrderOf`を使ってください。値がリストにない行は最後になります。

```go
db.Table("tickets").InOrderOf("status", "escalated", "open", "pending").OrderBy("id")
```

`InRandomOrder`で行をランダムな順序に並び替えられます。共有のフィードクエリのように再利用するクエリから並び替えを除くには、`Reorder`を呼びます。その後の`OrderBy`呼び出しから新しい並び替えが始まります。

```go
quote, err := db.Table("quotes").InRandomOrder().Value[string](ctx, "body")

newest := db.Table("posts").Latest()
byTitle := newest.Reorder().OrderBy("title")
```

リクエストからの方向(`?direction=desc`など)で並び替えるには、`db.ParseDirection`で解析して`OrderByDirection`へ渡します。`asc`と`desc`を大文字小文字を問わず受け付け、それ以外は`400`で応答するエラーになります。

```go
var params struct {
	Direction string `json:"direction"`
}
if err := r.QueryInto(&params); err != nil {
	return web.Fail(err)
}

direction, err := db.ParseDirection(cmp.Or(params.Direction, "asc"))
if err != nil {
	return web.Fail(err)
}

posts := db.Table("posts").OrderByDirection("title", direction)
```

`GroupBy`と`Having`はクエリ結果をグループ化し、得られたグループを絞り込みます。PostgreSQLは`having`句でカラムのエイリアスを許可しないので、エイリアスを参照するのではなく集計式を`Having`で繰り返してください。`OrHaving`は条件を`or`で結合し、`HavingRaw`は任意の式を受け取ります。

```go
type authorCount struct {
	UserID int64
	Posts  int64
}
authors, err := db.Table("posts").
	Select("user_id").
	SelectRaw("count(*) as posts").
	GroupBy("user_id").
	Having("count(*)", ">", 10).
	Get[authorCount](ctx)
```

`Limit`と`Offset`で返す行数を制限したり、指定した行数を飛ばしたりできます。`ForPage(page, perPage)`は1始まりのページ番号を使って両方を一度に設定します。

```go
db.Table("users").OrderBy("id").ForPage(3, 15) // limit 15 offset 30
```

投稿を一覧するページでは、各投稿の最新のコメントを表示することがよくあります。`Limit(3)`では全体で3件のコメントになってしまうので、`LimitPer("post_id")`を追加して制限を各投稿のコメントに適用します。モデルのリレーションを通じてコメントをロードする場合、制限付きの[制約付き一括読み込み](model-relationships.md#constraining-eager-loads)がこれを代わりに行います。

```go
newest := db.Table("comments").
	WhereIn("post_id", postIDs).
	Latest().
	Limit(3).
	LimitPer("post_id")
```

リクエストから現在のページを読み取り、ペジネーションリンクを自動で生成するには、代わりに`Paginate`を使ってください。詳しくは[ペジネーション](pagination.md)ガイドを参照してください。

ページ付きクエリをエクスポートに再利用する場合は、`WithoutLimit`で行の制限を外し、`Offset(0)`で最初の行から始めます。元のクエリは要求されたページを引き続き返します。

```go
page := db.Table("users").OrderBy("id").ForPage(3, 15)
allUsers := page.WithoutLimit().Offset(0)
```

<a name="conditional-clauses"></a>
## 条件節

検索ページでは、訪問者がフィルタの組み合わせを自由に入力できます。`WhereContainsIf`と`WhereEqIf`は最初の引数がtrueのときだけ句を適用します。

たとえば、[`validation.Sometimes`](validation.md#fields-a-request-may-leave-out)の値の`Present`フィールドを渡して、`?votes=0`とフィルタの欠落を区別します。前者は票のない投稿を見つけ、`votes`を省略した場合は票の数に関係なく投稿を一覧します。

```go
func Search(r *web.Request) *web.Response {
	var filters struct {
		Title string                    `json:"title"`
		Votes validation.Sometimes[int] `json:"votes"`
	}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	posts, err := db.Table("posts").
		WhereContainsIf(filters.Title != "", "title", filters.Title).
		WhereEqIf(filters.Votes.Present, "votes", filters.Votes.Value).
		Latest().
		Get[Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

投稿者ドロップダウンが「すべての投稿者」に`0`を使う場合は、`WhereEqIf(authorID != 0, "user_id", authorID)`を使います。複数の句をまとめて適用するには、[`When`](models.md#scopes)を使います。

複数のクエリが同じ制約を共有する場合は、`*db.Query`を受け取って返す関数へ抽出し、`Scope`で適用します。

```go
func published(q *db.Query) *db.Query {
	return q.WhereEq("status", "published").WhereNotNull("published_at")
}

posts := db.Table("posts").Scope(published).Latest("published_at").Limit(10)
count, err := db.Table("posts").Scope(published).WhereEq("user_id", 42).Count(ctx)
```

<a name="joins"></a>
## JOIN

`Join`、`LeftJoin`、`RightJoin`でクエリに他のテーブルを結合できます。各メソッドは(エイリアスを持つことのある)テーブル名と、演算子で比較する2つのカラムを受け取ります。結合したクエリでは、各カラムをテーブル名付き(`o.id`など)で指定し、左結合のカラムは一致する行がないと`NULL`になるのでポインタフィールドへスキャンしてください。

```go
type orderLine struct {
	ID       int64
	Email    string
	Refunded *int64
}
lines, err := db.Table("orders as o").
	Join("users as u", "u.id", "=", "o.user_id").
	LeftJoin("refunds as r", "r.order_id", "=", "o.id").
	Select("o.id", "u.email", "r.amount as refunded").
	Get[orderLine](ctx)
```

結合に複数の条件が必要な場合(承認済みの返金だけに一致させるなど)は、`JoinOn`、`LeftJoinOn`、`RightJoinOn`を使ってください。渡した関数が結合の条件を追加します。カラムには`WhereColumn`を、値にはその他の`Where`メソッドを使います。

```go
refunds := db.Table("orders as o").
	LeftJoinOn("refunds as r", func(q *db.Query) *db.Query {
		return q.WhereColumn("r.order_id", "=", "o.id").WhereEq("r.status", "approved")
	}).
	Select("o.id", "r.amount as refunded")
```

結合条件のない直積には、`CrossJoin`を使います。

```go
variants := db.Table("sizes").CrossJoin("colors")
```

`JoinSub`や`LeftJoinSub`でサブクエリとも結合でき、エイリアスを渡します。たとえば、次のクエリは各ユーザーを最新の投稿のタイムスタンプと結合します。

```go
latest := db.Table("posts").
	Select("user_id").
	SelectRaw("max(created_at) as last_posted_at").
	GroupBy("user_id")

authors := db.Table("users").
	JoinSub(latest, "latest", "latest.user_id", "=", "users.id").
	Select("users.name", "latest.last_posted_at")
```

`db.TableSub`にサブクエリとエイリアスを渡すと、派生テーブルから直接クエリできます。たとえば、合計で1,000以上費やした顧客を見つける場合です。

```go
totals := db.Table("orders").Select("user_id").SelectRaw("sum(total) as spent").GroupBy("user_id")

bigSpenders, err := db.TableSub(totals, "totals").WhereGt("spent", 1000).Pluck[int64](ctx, "user_id")
```

<a name="unions"></a>
## UNION

`Union`で重複する行を除いて2つ以上のクエリの結果を組み合わせたり、`UnionAll`ですべての行を保持して組み合わせたりできます。クエリは同じ数のカラムを選択する必要があります。最初のクエリの並び替え、制限、オフセットが結合後の結果セットに適用され、`Count`、`Exists`、[ペジネータ](pagination.md)は結合後の行を数えます。

```go
noFirstName := db.Table("users").Select("id", "email").WhereNull("first_name")

type userEmail struct {
	ID    int64
	Email string
}
users, err := db.Table("users").
	Select("id", "email").
	WhereNull("last_name").
	Union(noFirstName).
	OrderBy("id").
	Get[userEmail](ctx)
```

<a name="raw-expressions"></a>
## 生の式

クエリビルダが直接モデル化しないSQL式(ウィンドウ関数やカスタムの算術など)を挿入する必要がある場合があります。生のメソッドは[生のクエリ](database.md#binding-values)と同じように、SQLをクエリへ埋め込み、`?`ごとに値をバインドします。リストをバインドするには、[`db.In`](database.md#binding-values)で渡します。

| メソッド | 追加するもの |
| --- | --- |
| `SelectRaw(sql, args...)` | 選択するカラム |
| `WhereRaw(sql, args...)`, `OrWhereRaw(sql, args...)` | 括弧で囲まれた条件 |
| `HavingRaw(sql, args...)` | グループに対する条件 |
| `OrderByRaw(sql, args...)` | 並び替え |

```go
multiplier, minimum := 1.5, 1000
seasons := []int{2025, 2026}

type rankedPlayer struct {
	Name     string
	Position int64
}
ranked, err := db.Table("players").
	Select("name").
	SelectRaw("rank() over (order by score desc) as position").
	WhereRaw("score * ? > ?", multiplier, minimum).
	WhereRaw("season in (?)", db.In(seasons)).
	OrderByRaw("score * ? desc", multiplier).
	Get[rankedPlayer](ctx)
```

値が入る場所に式を使うには(たとえば、反対票の2倍を超える票を持つ投稿)、それを`db.Raw`で包みます。`db.Raw`は`Where`、挿入、更新の値として使えます。

```go
db.Table("posts").WhereGt("votes", db.Raw("downvotes * ?", 2))
```

> [!WARNING]
> Laravelは生の式のSQLをそのままクエリへ埋め込みます。入力は`?`の引数として渡し、ユーザー入力からSQL文字列を組み立てないでください。

<a name="inserts"></a>
## INSERT文

以下の書き込みメソッドは`db.Table`を通じてデータベーステーブルに直接作用します。モデルを扱っている場合は、代わりに[`model.Create`](models.md#creating-models)を使ってください。Laravelがモデルのタイムスタンプを設定します。クエリビルダは`created_at`のようなタイムスタンプカラムを設定しないので、自分で含めてください。

カラム名から値への`db.Values`マップとともに`Insert`を使って、テーブルへ新しい行を挿入します。

```go
err := db.Table("users").Insert(ctx, db.Values{
	"name":  "Taylor",
	"email": "taylor@example.com",
	"votes": 0,
})
```

1つの文で複数行を挿入するには、同じカラムをすべて指定した複数の`db.Values`を渡します。行がスライスから来る場合は、`...`を付けて渡します。

```go
emails := []string{"taylor@example.com", "abigail@example.com", "jess@example.com"}

rows := make([]db.Values, len(emails))
for i, email := range emails {
	rows[i] = db.Values{"email": email, "subscribed": true}
}

err := db.Table("subscribers").Insert(ctx, rows...)
```

各値はバインドパラメータとして送られるので、非常に大きな一括挿入はデータベースのパラメータ上限に達することがあります。大きなインポートでは、`slices.Chunk(rows, 1000)`で行をチャンクに分割し、チャンクごとに別の`Insert`を実行してください。

テーブルに自動増分のIDがある場合は、`InsertGetID`で行を挿入して生成された`id`を取得できます。たとえば、新しい行のページへリダイレクトする場合です。MySQLとMariaDBでは、`id`はテーブルの自動増分カラムでなければなりません。

```go
func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	now := date.Now(r)

	id, err := db.Table("posts").InsertGetID(r, db.Values{
		"title":      form.Title,
		"created_at": now,
		"updated_at": now,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", id)
}
```

アプリケーションでは、挿入する前に入力を[バリデーション](validation.md)してください。

一意インデックスに違反する行を黙ってスキップするには、`InsertOrIgnore`を使ってください。挿入した行数を返します。

```go
inserted, err := db.Table("users").InsertOrIgnore(ctx,
	db.Values{"id": 1, "email": "taylor@example.com"},
	db.Values{"id": 2, "email": "abigail@example.com"},
)
```

> [!WARNING]
> `InsertOrIgnore`は重複以外のエラーも隠すことがあります。たとえば、MySQLとMariaDBはカラムに対して長すぎる文字列を切り詰めて、そのまま行を挿入することがあります。無効なデータでエラーを返す必要がある場合は`Insert`を使ってください。

別のクエリの結果から行を直接挿入するには、`InsertUsing`を使ってください。指定したカラムを、サブクエリの選択カラムと同じ順序で埋め、挿入した行数を返します。

```go
inactive := db.Table("users").Select("id", "email").WhereEq("active", false)

archived, err := db.Table("archived_users").InsertUsing(ctx, []string{"user_id", "email"}, inactive)
```

<a name="upserts"></a>
### アップサート

`Upsert`メソッドはまだ存在しない行を挿入し、すでに存在する一致する行を更新します。コンテキストの後の最初の引数が挿入する行を、2番目が既存のレコードを識別する一意カラムを、3番目が一致する行が見つかったときに更新するカラムを指定します。

```go
_, err := db.Table("flights").Upsert(ctx,
	[]db.Values{
		{"departure": "Oakland", "destination": "San Diego", "price": 99},
		{"departure": "Chicago", "destination": "New York", "price": 150},
	},
	[]string{"departure", "destination"},
	[]string{"price"},
)
```

識別用のカラムには一意インデックスが必要です。最後の引数に`nil`を渡すと、それら以外のすべてのカラムを更新します。

既存の行を置き換えるのではなく、既存の行から更新後の値を計算する必要がある場合は、カラムのリストの代わりに設定する値を受け取る`UpsertSet`を使い、`db.Excluded(column)`で入ってくる値を参照します。PostgreSQLが入ってくる値と区別できるように、既存のカラムはテーブル名で修飾してください。たとえば、次のアップサートはパスがすでに存在するときにページの閲覧数を増やします。

```go
_, err := db.Table("page_views").UpsertSet(ctx,
	[]db.Values{{"path": "/", "views": 1}},
	[]string{"path"},
	db.Values{"views": db.Raw("page_views.views + ?", db.Excluded("views"))},
)
```

<a name="updates"></a>
## UPDATE文

`Update`と`db.Values`を使って、クエリの制約に一致する行を変更します。一致した行数を返し、各値にはGoの値、`db.Raw`式、または[`validation.Sometimes`](validation.md#fields-a-request-may-leave-out)フィールド(値があれば書き込み、なければカラムを省略します)を使えます。

```go
_, err := db.Table("users").
	WhereEq("id", 1).
	Update(ctx, db.Values{"votes": db.Raw("votes + ?", 1), "name": "Taylor"})
```

カウンタや残高のような数値カラムを更新するには、クエリビルダは`Increment`と`Decrement`を提供します。金額やその他の正確な量には、`numeric.Decimal`を渡してください。

```go
_, err := db.Table("users").WhereEq("id", 1).Increment(ctx, "votes", 5)

_, err = db.Table("accounts").WhereEq("id", 42).Decrement(ctx, "balance", numeric.MustParse("25.00"))
```

JSONカラムの残りを上書きせずに、内部の1つのフィールドだけを更新するには、カラムキーに`->`構文を使います。

```go
_, err := db.Table("users").WhereEq("id", 1).Update(ctx, db.Values{"options->theme": "dark"})
```

テーブルレベルの更新と削除は結合、グループ化、並び替え、制限を含められず、含めるとエラーを返します。これらの句で書き込みを制約する必要がある場合は、代わりに`WhereIn("id", db.Table(...))`のようなサブクエリで絞り込んでください。

<a name="update-or-insert"></a>
### 更新または挿入

既存のレコードを更新し、一致するレコードがなければ挿入したい場合は、`UpdateOrInsert`を使ってください。最初の`db.Values`引数が既存の行を見つけるための属性を定義し、2番目が更新または挿入する値を指定します。

```go
err := db.Table("users").UpdateOrInsert(ctx,
	db.Values{"email": "taylor@example.com"},
	db.Values{"name": "Taylor", "votes": 2},
)
```

`UpdateOrInsert`は書き込む前に一致する行をチェックするので、2つの同時リクエストが両方とも挿入することがあります。原子的な競合処理が必要な場合は[`Upsert`](#upserts)を優先してください。

<a name="updating-from-another-source"></a>
### 別のソースからの更新

行ごとに異なる新しい値が必要で、その値が別のテーブルやクエリから来ることがあります。たとえば、1日分の返品をまとめて処理する店舗では、商品ごとに異なる数量を在庫へ加える必要があります。`UpdateFrom`を使えば、1つの文ですべての商品を更新できます。値のソース、その行をテーブルの行と対応付ける関数、設定する値を渡します。

```go
returned := db.Table("returns as r").
	Select("product_id").
	SelectRaw("sum(quantity) as quantity").
	WhereNull("processed_at").
	GroupBy("product_id")

updated, err := db.Table("products").UpdateFrom(ctx, returned,
	func(q *db.Query) *db.Query {
		return q.WhereColumn("r.product_id", "=", "products.id")
	},
	db.Values{"stock": db.Raw("products.stock + r.quantity")},
)
```

ソースには、テーブル名またはエイリアスで行を読むクエリか、テーブル名を指定できます。一致する行がない商品は在庫をそのまま保持します。文が2つのソースを読むので、`products.stock`のように読む各カラムをテーブル名で修飾してください。ソースは更新する各行に対して最大1行を持つべきなので、それ以上になり得る場合は先にグループ化してください。モデルクエリも`UpdateFrom`を提供し、モデルの`updated_at`カラムを設定します。

新しい値がすでにアプリケーション内にある場合(倉庫のスキャンによる件数など)、代わりに`db.Raw`のソースとして渡せます。PostgreSQLでは、`unnest`がスライスを行に変換します。

```go
ids := []int64{1, 2, 3}
counts := []int64{40, 12, 0}

_, err := db.Table("products").UpdateFrom(ctx,
	db.Raw("unnest(?::bigint[], ?::bigint[]) as counted (id, stock)", ids, counts),
	func(q *db.Query) *db.Query {
		return q.WhereColumn("counted.id", "=", "products.id")
	},
	db.Values{"stock": db.Raw("counted.stock")},
)
```

<a name="deletes"></a>
## DELETE文

`Delete`を使って、クエリの制約に一致する行を削除します。削除した行数を返します。テーブルからすべての行を削除して自動増分カウンタをリセットするには、`Truncate`を呼びます。

```go
_, err := db.Table("users").WhereLt("votes", 10).Delete(ctx)

err = db.Table("sessions").Truncate(ctx)
```

PostgreSQLとMySQLでは、`Truncate`は別のテーブルの外部キーが参照するテーブルで失敗するので、そのようなテーブルは代わりに`Delete`で空にしてください。

<a name="connections-and-transactions"></a>
## 接続とトランザクション

コンテキストが別の設定済みコネクションを選択しない限り、クエリはデフォルトのデータベースコネクションに対して実行されます。`db.Connection`を使うと、名前で指定したコネクションでクエリを実行するコンテキストを取得できます。

```go
reporting := db.Connection(ctx, "reporting")

signups, err := db.Table("events").WhereEq("kind", "signup").Count(reporting)
```

`db.Transaction`関数の中では、関数のコンテキストで実行するすべてのクエリがトランザクション内で実行されるので、すべての文がまとめてコミットまたはロールバックされます。

```go
func Transfer(ctx context.Context, from, to, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		_, err := db.Table("accounts").
			WhereEq("id", from).
			Decrement(ctx, "balance", amount)
		if err != nil {
			return err
		}

		_, err = db.Table("accounts").
			WhereEq("id", to).
			Increment(ctx, "balance", amount)
		if err != nil {
			return err
		}

		return db.Table("transfers").Insert(ctx, db.Values{
			"from_id": from,
			"to_id":   to,
			"amount":  amount,
		})
	})
}
```

コネクションが[読み書きコネクション](database.md#read-and-write-connections)で設定されている場合、読み取りクエリは自動でレプリカを使います。特定のクエリを強制的にライタから読み取るには(別のリクエストが最近書き込んだ行を読む場合など)、そのコンテキストとして`db.Writer(r)`を渡します。

```go
order, err := db.Table("orders").Find[Order](db.Writer(r), id)
```

<a name="pessimistic-locking"></a>
### 悲観的ロック

2つの同時リクエストが同じ行(口座残高など)を読み取って更新すると、一方の書き込みが他方を黙って上書きすることがあります。トランザクション内では、トランザクションが終わるまで選択した行の変更やロックを他のトランザクションにブロックする`LockForUpdate`や、他の読み取りを許可しながら変更を防ぐ`SharedLock`で競合状態を防げます。

```go
var ErrInsufficientFunds = errors.New("the account's balance is too low")

func Withdraw(ctx context.Context, id, amount int64) error {
	return db.Transaction(ctx, func(ctx context.Context) error {
		balance, err := db.Table("accounts").
			WhereEq("id", id).
			LockForUpdate().
			Value[int64](ctx, "balance")
		if err != nil {
			return err
		}
		if balance < amount {
			return ErrInsufficientFunds
		}

		_, err = db.Table("accounts").WhereEq("id", id).Decrement(ctx, "balance", amount)

		return err
	})
}
```

ロックするクエリは常にライタに対して実行されます。SQLiteは行レベルのロックをサポートしないので、両メソッドはそこで何もしませんが、同時に1つのライタしか許さないため、競合するトランザクションは[`db.TransactionWithAttempts`](database.md#handling-deadlocks)で安全に再試行できます。

<a name="skipping-or-failing-on-locked-rows"></a>
#### ロックされた行のスキップや失敗

デフォルトでは、ロックするクエリは競合するロックが解放されるまで待ちます。他のトランザクションがロックした行を省くには`SkipLocked`を呼びます(複数のワーカが共有テーブルからジョブを取得する場合に便利です)。行がロックされているときすぐに失敗するには`NoWait`を呼びます。そのエラーに対して、`db.FailureOf`は`db.LockTimeout`を返します。両メソッドは、クエリ自身がロックを持たない場合、行を更新用にロックします。MySQLでは両メソッドにMySQL 8.0以降、MariaDBではMariaDB 10.6以降が必要です。

```go
id, err := db.Table("exports").
	WhereNull("started_at").
	OrderBy("id").
	SkipLocked().
	Value[int64](ctx, "id")
```

<a name="locking-specific-tables"></a>
#### 特定のテーブルのロック

クエリが他のテーブルと結合するとき、ロックは読み取るすべてのテーブルの行に及びます。そのうち1つだけを変更するつもりなら、そのテーブルの名前かエイリアスを`LockOnly`に渡してください。他のトランザクションは残りをロックできます。たとえば、次のクエリは注文をロックしますが顧客はロックしません。MySQLでは`LockOnly`にMySQL 8.0以降が必要で、MariaDBはテーブルに関係なくすべてのテーブルの行をロックします。

```go
status, err := db.Table("orders as o").
	Join("customers as c", "c.id", "=", "o.customer_id").
	WhereEq("o.id", 42).
	WhereEq("c.active", true).
	LockForUpdate().
	LockOnly("o").
	Value[string](ctx, "o.status")
```

<a name="non-key-updates"></a>
#### 非キー更新

PostgreSQLでは、`LockForUpdate`は、ロックした行を参照する外部キーを持つ行を他のトランザクションが挿入する前にも待たせます。ロックした顧客への新しい注文などです。ロックした行のキーを変更したり行を削除したりしない場合は、`LockForNoKeyUpdate`を使ってそれらの挿入を通します。MySQLとMariaDBにはそのようなロックがないので、そこでは`LockForUpdate`と同じように動作します。

```go
credit, err := db.Table("customers").
	WhereEq("id", 7).
	LockForNoKeyUpdate().
	Value[int64](ctx, "credit")
```

<a name="debugging"></a>
## デバッグ

クエリを実行せずに、クエリがデータベースへ送るSQLとバインド値を検査するには、`ToSQL`を呼びます。

```go
sql, args, err := db.Table("users").WhereGt("votes", 100).ToSQL(ctx)

// PostgreSQLでは、sqlは: select * from "users" where "votes" > $1
// で、argsは[]any{100}です。
```

アプリケーションが実行するすべてのクエリを確認するには、`LOG_LEVEL`を`debug`に設定します。各クエリに反応するには(遅いクエリを報告する場合など)、[クエリリスナ](database.md#listening-for-queries)を登録します。
