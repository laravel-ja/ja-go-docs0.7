# データベース：ペジネーション

- [イントロダクション](#introduction)
- [基本的な使い方](#basic-usage)
    - [クエリ結果のペジネーション](#paginating-query-results)
    - [モデルのペジネーション](#paginating-models)
    - [カーソルペジネーション](#cursor-pagination)
    - [ペジネータのメソッド](#paginator-methods)
    - [ペジネーションURLのカスタマイズ](#customizing-pagination-urls)
    - [同じページでの複数ペジネータ](#multiple-paginators-per-page)
    - [特定ページの取得](#fetching-a-specific-page)
    - [ペジネータを手作業で作成](#manually-creating-a-paginator)
- [ペジネーション結果の表示](#displaying-pagination-results)
    - [結果のJSONへの変換](#converting-results-to-json)
    - [ビューでのリンクのレンダ](#rendering-links-in-views)
    - [Inertiaでのリンクのレンダ](#rendering-links-with-inertia)
    - [無限スクロール](#infinite-scroll)

<a name="introduction"></a>
## イントロダクション

アプリケーションが大きくなるにつれて、データベーステーブル全体を1回のレスポンスで返すことはすぐに非現実的になります。Laravelのペジネータは追加の設定なしで[クエリビルダ](queries.md)と[モデル](models.md)と連携します。ハンドラでは、`r.Page`がリクエストの`page`クエリパラメータから現在のページを読み取り、クエリの`Paginate`メソッドがそのページの行だけを取得して、前後のページへのリンクを組み立てます。ペジネータはAPIハンドラからJSONとして返したり、[Inertia](inertia.md)ページに渡したり、[ビュー](views.md)でそのリンクをレンダしたりできます。

<a name="basic-usage"></a>
## 基本的な使い方

<a name="paginating-query-results"></a>
### クエリ結果のペジネーション

クエリをペジネーションするには、リクエストと希望するページを指定して`Paginate`を呼び出し、角括弧内に行の型を指定します。`r.Page(15)`はリクエストの`page`クエリパラメータからページ番号を読み取り、各ページに15行を配置します。リクエストから次のリクエストにかけて各行が同じページに配置されるよう、必ずクエリを並び替えてください。たとえば、このハンドラは1ページあたり15件の購読者をJSONとして返します。

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/web"
)

type Subscriber struct {
	ID    int64  `json:"id"`
	Email string `json:"email"`
}

func Index(r *web.Request) *web.Response {
	subscribers, err := db.Table("subscribers").OrderBy("email").Paginate[Subscriber](r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(subscribers)
}
```

`Paginate`は`*pagination.Paginator[Subscriber]`を返します。ペジネータをJSONとして返したりビューに渡したりするほか、ハンドラ内でそのメソッドを呼び出して、現在のページの行、合計、ナビゲーションURLを読み取れます（完全な一覧は[ペジネータのメソッド](#paginator-methods)を参照してください）。

```go
for _, subscriber := range subscribers.Items() {
	fmt.Println(subscriber.Email)
}

page := subscribers.CurrentPage()
total := subscribers.Total()
nextURL := subscribers.NextPageURL()
```

`Paginate`は総ページ数を報告するため、一致するすべての行をカウントする2番目のクエリを実行します。ページに「前へ」と「次へ」のリンクだけを表示する場合は、代わりに`SimplePaginate`を使ってください。これは大きなテーブルでカウントクエリをスキップし、`SimplePaginator`を返します。

```go
subscribers, err := db.Table("subscribers").OrderBy("id").SimplePaginate[Subscriber](r, r.Page(15))
```

<a name="paginating-models"></a>
### モデルのペジネーション

モデルクエリをペジネーションすることもできます。モデルクエリの各行はすでにモデルなので、`Paginate`に角括弧は不要です。たとえば、このハンドラは[モデルガイド](models.md)の`Post`モデルを使って、公開済みの投稿を新しい順に一覧表示します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().
		WhereNotNull("published_at").
		Latest("published_at").
		Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

ペジネーションされたモデルクエリは、`Get`と同様に、[`With`](model-relationships.md#eager-loading)に渡されたリレーションをイーガーロードします。ペジネータを返す前に各モデルを変換したい場合（たとえばより小さなレスポンス構造体にする場合）は、`Map`を呼び出します。関数が返すもので各項目が置き換えられた新しいペジネータを返し、ページ番号とリンクを保持します。

```go
type PostSummary struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
}

summaries := posts.Map(func(post models.Post) PostSummary {
	return PostSummary{ID: post.ID, Title: post.Title}
})
```

<a name="cursor-pagination"></a>
### カーソルペジネーション

`Paginate`と`SimplePaginate`はSQLの`offset`句で行をスキップします。深いページでは、データベースはスキップされたすべての行を読み取って破棄しなければならず、ユーザーが結果をページ送りしている間に新しいレコードが挿入されると、行が下にずれて隣接するページに二重に現れることがあります。

`CursorPaginate`は、そのページの最終行の並び替え対象カラムの値を不透明な`cursor`クエリパラメータにエンコードし、次のリクエストがその行の直後から再開できるようにすることで、両方の問題を回避します。ハンドラでは、`r.Page`がリクエストからそのカーソルを読み取ります。`CursorPaginate`は`CursorPaginator`を返します。

```go
posts, err := model.Query[models.Post]().
	Latest().
	Latest("id").
	CursorPaginate(r, r.Page(15))
```

たとえば500ページ目では、`Paginate`はデータベースに7,485行を読み取って破棄するよう要求します。

```sql
select * from posts order by created_at desc, id desc limit 15 offset 7485
```

対照的に、`CursorPaginate`は前のページのカーソルの後にある行を要求し、並び替え対象カラムのインデックスがそれを直接見つけます。別のページが存在するかを判断するために余分な行を1行読み取ります。

```sql
select * from posts
where (created_at < ? or (created_at = ? and (id < ?)))
order by created_at desc, id desc
limit 16
```

フィード、無限スクロール、大きなテーブルにはカーソルペジネーションを推奨します。カーソルペジネータは前と次のページへのリンクしか持たないため、ページに番号付きのページリンクを表示する場合は`Paginate`を使ってください。

タイムスタンプの後にIDを続けるなど、すべての行を一意に識別するカラムの組み合わせで並び替えてください。並び替えのないクエリは`id`でページ送りされます。並び替え対象のカラムは`NULL`を保持できません。

<a name="paginator-methods"></a>
### ペジネータのメソッド

すべてのペジネータ（`Paginator`、`SimplePaginator`、`CursorPaginator`）は次のメソッドを提供します。

| メソッド | 説明 |
| --- | --- |
| `Items()` | 現在のページの項目を返します。 |
| `PerPage()` | 1ページあたりの項目数を返します。 |
| `HasMorePages()` | 現在のページの後に別のページがあるかどうかを返します。 |
| `PreviousPageURL()`, `NextPageURL()` | 前のページまたは次のページのURLを返します。両端では`""`です。 |
| `Map(fn)` | 現在のページの各項目が`fn`の戻り値に置き換えられた新しいペジネータを返します。 |
| `WithQueryString()`, `Appends(values)`, `WithPath(path)` | ペジネーションURLをカスタマイズした新しいペジネータを返します。 |

オフセットベースのペジネータ（`Paginator`と`SimplePaginator`）は次のメソッドも提供します。

| メソッド | 説明 |
| --- | --- |
| `CurrentPage()` | 1から始まる現在のページ番号を返します。 |
| `URL(page)` | 指定したページ番号のURLを返します。 |

`Paginator`（`Paginate`が返す）は総行数に基づくメソッドを追加します。

| メソッド | 説明 |
| --- | --- |
| `Total()` | 全ページにわたる一致行の総数を返します。 |
| `LastPage()` | 最後のページのページ番号を返します。 |
| `Links()` | JSONの`links`配列が保持する形式で、レンダするページリンクを返します。 |
| `OnEachSide(count)` | `Links`内で現在のページの両側に`count`個のページリンクを持つ新しいペジネータを返します。 |

`CursorPaginator`（`CursorPaginate`が返す）はカーソル用のヘルパメソッドを追加します。

| メソッド | 説明 |
| --- | --- |
| `PreviousCursor()`, `NextCursor()` | 前のページまたは次のページのカーソルを返します。両端ではゼロカーソルです。 |
| `OnFirstPage()` | 現在のページが最初のページかどうかを返します。 |

<a name="customizing-pagination-urls"></a>
### ペジネーションURLのカスタマイズ

デフォルトでは、ペジネーションURLは現在のリクエストのURLから始まり、`page`パラメータだけを追加します。たとえば`https://example.com/users?page=2`です。リクエストの他のクエリパラメータは除外されるため、2ページ目へ移動すると有効な検索や並び替え順が失われます。クエリ文字列全体を保持するには、`WithQueryString`を呼び出します。

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.WithQueryString())
```

`WithQueryString`は、ハンドラが読まないものも含め、リクエスト内のすべてのパラメータを保持します。ハンドラが使うパラメータだけを保持したい場合は、標準の`net/url`パッケージの`url.Values`として`Appends`に渡します。`Appends`は空の値を省略するため、リクエストに検索がない場合、ページURLにも`search=`パラメータは付きません。たとえば、このハンドラは名前でユーザーを検索し、すべてのページリンクに検索条件を保持します。

```go
var filters struct {
	Search string `json:"search"`
}
if err := r.QueryInto(&filters); err != nil {
	return web.Fail(err)
}

users, err := model.Query[models.User]().
	When(filters.Search != "", func(q *model.Builder[models.User]) *model.Builder[models.User] {
		return q.Where("name", "like", "%"+filters.Search+"%")
	}).
	OrderBy("name").
	Paginate(r, r.Page(15))
if err != nil {
	return web.Fail(err)
}

return web.JSON(users.Appends(url.Values{"search": {filters.Search}}))
```

`https://example.com/admin/users?page=2`のように別のパスからページURLを構築するには、`WithPath`を呼び出します。

```go
return web.JSON(users.WithPath("/admin/users"))
```

`WithQueryString`、`Appends`、`WithPath`はそれぞれ新しいペジネータを返し、呼び出したペジネータを変更しないので、返されたペジネータを返すか引き渡してください。

<a name="multiple-paginators-per-page"></a>
### 同じページでの複数ペジネータ

同じページに複数のペジネーションされたリスト（たとえばユーザーの隣に投稿を並べたダッシュボード）をレンダする場合は、`r.PageNamed`で各リストに専用のクエリパラメータを割り当てます。指定したパラメータからページ番号、または`CursorPaginate`の場合はカーソルを読み取り、ページURL内ではページをそのパラメータに書き込みます。一方のリストをページ送りしても他方の位置が保持されるよう、両方のペジネータで`WithQueryString`を呼び出してください。

```go
users, err := model.Query[models.User]().OrderBy("name").Paginate(r, r.PageNamed("users", 15))
if err != nil {
	return web.Fail(err)
}

posts, err := model.Query[models.Post]().Latest("id").Paginate(r, r.PageNamed("posts", 15))
if err != nil {
	return web.Fail(err)
}

return inertia.Render("Dashboard", inertia.Props{
	"users": users.WithQueryString(),
	"posts": posts.WithQueryString(),
})
```

<a name="fetching-a-specific-page"></a>
### 特定ページの取得

デフォルトでは、`r.Page`はリクエストのクエリ文字列からページ番号またはカーソルを読み取ります。ページがJSONリクエストボディなど別の場所から来る場合は、`r.Page`が返す`pagination.Page`の`Number`フィールドを設定してください。カーソルの場合は、`pagination.ParseCursor`でテキストを解析し、代わりに`Cursor`フィールドを設定します。

```go
type UserSearch struct {
	Page int `json:"page"`
}

func Search(r *web.Request) *web.Response {
	search, err := r.Bind[UserSearch]()
	if err != nil {
		return web.Fail(err)
	}

	page := r.Page(15)
	page.Number = search.Page

	users, err := model.Query[models.User]().OrderBy("id").Paginate(r, page)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(users)
}
```

[コンソールコマンド](console.md)やテストには読み取るリクエストがないので、`pagination.Page`を自分で構築し、コマンドのコンテキストを渡します。`URL`がない場合、ページURLは`/`から始まります。

```go
posts, err := model.Query[models.Post]().
	OrderBy("id").
	Paginate(ctx, pagination.Page{Number: 2, Size: 15})
```

<a name="manually-creating-a-paginator"></a>
### ペジネータを手作業で作成

項目がクエリビルダ外のソース（生のSQLや外部APIなど）から来ることもあります。自分で1ページ分の項目を取得し、そのページの項目、総数、ページを`pagination.New`に渡します。`page.Offset()`はクエリの`offset`に使う、ページより前にある行数を返します。

```go
package subscribers

import (
	"go.laravel.com/db"
	"go.laravel.com/pagination"
	"go.laravel.com/web"
)

func Index(r *web.Request) *web.Response {
	page := r.Page(15)

	subscribers, err := db.Select[Subscriber](r,
		"select id, email from subscribers order by id limit ? offset ?", page.Size, page.Offset())
	if err != nil {
		return web.Fail(err)
	}

	total, err := db.SelectOne[int](r, "select count(*) from subscribers")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(pagination.New(subscribers, total, page))
}
```

<a name="displaying-pagination-results"></a>
## ペジネーション結果の表示

<a name="converting-results-to-json"></a>
### 結果のJSONへの変換

ペジネータは`json.Marshaler`を実装し、項目を`data`の下に、ペジネーションのメタデータやURLとともにエンコードします。ペジネータを`web.JSON`で直接返します。`r.Page(15)`の2ページ目は次のようにエンコードされます。

```json
{
    "current_page": 2,
    "data": [{ "id": 16, "name": "Taylor" }],
    "first_page_url": "https://example.com/users?page=1",
    "from": 16,
    "last_page": 3,
    "last_page_url": "https://example.com/users?page=3",
    "links": [
        { "url": "https://example.com/users?page=1", "label": "&laquo; Previous", "page": 1, "active": false },
        { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
        { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": true },
        { "url": "https://example.com/users?page=3", "label": "3", "page": 3, "active": false },
        { "url": "https://example.com/users?page=3", "label": "Next &raquo;", "page": 3, "active": false }
    ],
    "next_page_url": "https://example.com/users?page=3",
    "path": "https://example.com/users",
    "per_page": 15,
    "prev_page_url": "https://example.com/users?page=1",
    "to": 16,
    "total": 45
}
```

ページ数が多い場合、`links`には最初の2ページ、現在のページの両側に3ページずつ、最後の2ページが含まれ、省略された間隔には`{ "url": null, "label": "...", "active": false }`のエントリが挿入されます。現在のページの両側に表示されるページ数を調整するには、ペジネータで`OnEachSide`を呼び出します。

```go
return web.JSON(users.OnEachSide(1))
```

たとえば全20ページの10ページ目で`OnEachSide(1)`を使うと、`links`配列は`1`、`2`、`...`、`9`、`10`、`11`、`...`、`19`、`20`のエントリを持ちます。

```json
[
    { "url": "https://example.com/users?page=9", "label": "&laquo; Previous", "page": 9, "active": false },
    { "url": "https://example.com/users?page=1", "label": "1", "page": 1, "active": false },
    { "url": "https://example.com/users?page=2", "label": "2", "page": 2, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=9", "label": "9", "page": 9, "active": false },
    { "url": "https://example.com/users?page=10", "label": "10", "page": 10, "active": true },
    { "url": "https://example.com/users?page=11", "label": "11", "page": 11, "active": false },
    { "url": null, "label": "...", "active": false },
    { "url": "https://example.com/users?page=19", "label": "19", "page": 19, "active": false },
    { "url": "https://example.com/users?page=20", "label": "20", "page": 20, "active": false },
    { "url": "https://example.com/users?page=11", "label": "Next &raquo;", "page": 11, "active": false }
]
```

`SimplePaginator`はJSON出力から`last_page`、`last_page_url`、`links`、`total`を省略し、`current_page_url`を追加します。`CursorPaginator`は`data`、`path`、`per_page`、`next_cursor`、`next_page_url`、`prev_cursor`、`prev_page_url`をエンコードします。

<a name="rendering-links-in-views"></a>
### ビューでのリンクのレンダ

[ビュー](views.md)では、Laravelはペジネータのリンクをレンダする`pagination::links`ビューを含んでいます。ペジネータをビューのデータとして渡し、リンクを表示したい場所で`pagination::links`をインクルードします。Tailwind CSSでスタイルされた番号付きリンクを、両端に**Previous**と**Next**を付けてレンダし、すべての項目が1ページに収まる場合は何もレンダしません。

```go
return web.View("posts.index", posts)
```

```html
<!-- resources/views/posts/index.html -->

{{range .Items}}
    <article>{{.Title}}</article>
{{end}}

{{template "pagination::links" .}}
```

[`SimplePaginate`](#paginating-query-results)や[`CursorPaginate`](#cursor-pagination)によるペジネータはページ数を数えないため、番号付きリンクをレンダできません。代わりに`pagination::simple`をインクルードしてください。これは**Previous**と**Next**だけをレンダし、あらゆる種類のペジネータで動作します。

```html
{{template "pagination::simple" .}}
```

Tailwind CSSは自分のファイル内で見つけたクラスだけを生成するため、新しいアプリケーションの`resources/css/app.css`にはこれらのリンクが使うクラスが列挙されています。アプリケーションのスタイルシートにこの行がない場合は追加してください。ないとリンクはスタイルなしでレンダされます。

```css
@source inline("flex items-center justify-between gap-1 rounded-md border border-gray-200 border-gray-300 border-gray-900 bg-gray-900 hover:bg-gray-50 px-3 py-1.5 text-sm text-white text-gray-400 text-gray-700");
```

マークアップを自分で書きたい場合は、ペジネータの`.Links`をループします。各リンクには`URL`、`Label`、`Page`番号、そして現在のページを示す`Active`フラグがあります。ラベルは`« Previous`、`2`、`Next »`のようなプレーンテキストで、間隔のラベルは`...`です。

```html
<nav>
    {{range .Links}}
        {{if .URL}}
            <a href="{{.URL}}" {{if .Active}}aria-current="page"{{end}}>{{.Label}}</a>
        {{else}}
            <span>{{.Label}}</span>
        {{end}}
    {{end}}
</nav>
```

アプリケーション全体で`pagination::links`と`pagination::simple`がレンダするリンクを再スタイルするには、`vendor:publish`でLaravelのペジネーションビューをアプリケーションにコピーし、`resources/views/vendor/pagination/link.html`を編集します。

```shell
laravel vendor:publish pagination
```

<a name="rendering-links-with-inertia"></a>
### Inertiaでのリンクのレンダ

ペジネータを`inertia.Props{"users": users}`のようにプロパティとして渡し、その`links`をInertiaの`Link`コンポーネントでレンダします。「Previous」と「Next」のラベルにはHTMLエンティティが含まれるため、ラベルはHTMLとしてレンダしてください。

```tsx
import { Link } from '@inertiajs/react';

export default function Index({ users }) {
    return (
        <nav>
            {users.links.map((link, index) =>
                link.url ? (
                    <Link
                        key={index}
                        href={link.url}
                        className={link.active ? 'font-bold' : ''}
                        dangerouslySetInnerHTML={{ __html: link.label }}
                    />
                ) : (
                    <span key={index} dangerouslySetInnerHTML={{ __html: link.label }} />
                ),
            )}
        </nav>
    );
}
```

複数のページでペジネーションリンクをレンダする場合は、これ（たとえば`<Pagination links={users.links} />`）を再利用可能なコンポーネントに抽出し、ペジネーションのマークアップとスタイリングを1か所にまとめてください。

<a name="infinite-scroll"></a>
### 無限スクロール

フィードは、番号付きのページとして読むよりも、ユーザーがスクロールすると伸びていく1つの長いリストとして読むほうが自然なことがよくあります。Inertiaの`<InfiniteScroll>`コンポーネントは、ユーザーがリストの終わりに近づくと次のページをロードします。ページを取得する関数を`inertia.Scroll`に渡します。

```go
package posts

import (
	"context"

	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	return inertia.Render("Posts/Index", inertia.Props{
		"posts": inertia.Scroll(func(ctx context.Context) (any, error) {
			return model.Query[models.Post]().Latest("id").CursorPaginate(ctx, r.Page(15))
		}),
		"authors": inertia.Lazy(model.Query[models.User]().OrderBy("name").Get),
	})
}
```

次のページをロードするとき、コンポーネントは`posts`プロパティだけをリクエストします。Inertiaはレスポンスにそのプロパティが含まれる場合にのみプロパティの関数を実行するため、スクロールリクエストはauthorsクエリをスキップしつつpostsクエリを実行します。

`inertia.Scroll(posts)`はすでに取得したペジネータも受け取ります。その場合ハンドラは、Inertiaがリクエストでどのプロパティが求められているかを知る前にすべてのクエリを実行するので、ページに他のプロパティが含まれる場合は常に関数を渡すことを優先してください。

ページでは、`data`にプロパティ名を設定した`<InfiniteScroll>`で項目をラップし、必要に応じて`loading`プロパティを渡して次のページの取得中にインジケータをレンダします。

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll data="posts" loading={() => <div>Loading more posts...</div>}>
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

自動スクロールの代わりに「Load more」ボタンを好む場合は、`manual`プロパティを追加し、`loading`、`fetch`、`hasMore`を受け取る`next`レンダプロップを渡します。

```tsx
import { InfiniteScroll } from '@inertiajs/react';

export default function Index({ posts }) {
    return (
        <InfiniteScroll
            data="posts"
            manual
            next={({ loading, fetch, hasMore }) =>
                hasMore ? (
                    <button onClick={fetch} disabled={loading}>
                        {loading ? 'Loading...' : 'Load more'}
                    </button>
                ) : null
            }
        >
            {posts.data.map((post) => (
                <article key={post.id}>{post.title}</article>
            ))}
        </InfiniteScroll>
    );
}
```

逆スクロール、スクロールバッファ、テーブルレイアウトなどの追加オプションについては、[Inertiaの無限スクロールドキュメント](https://laravel.com/inertia/docs/infinite-scroll)を参照してください。
