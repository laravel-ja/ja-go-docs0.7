# ヘッドメタデータ

- [イントロダクション](#introduction)
- [ヘッドのレンダリング](#rendering-the-head)
    - [ビュー内](#in-views)
    - [Inertiaページ内](#in-inertia-pages)
- [デフォルトの設定](#setting-defaults)
    - [タイトル](#titles)
    - [エラーページ](#error-pages)
- [ルートのメタデータ](#metadata-for-routes)
- [ページのメタデータ](#metadata-for-a-page)
    - [層の結合方法](#how-layers-combine)
- [Open GraphとTwitter](#open-graph-and-twitter)
- [アイコン、ヒント、その他のタグ](#icons-hints-and-other-tags)
- [構造化データ](#structured-data)
- [ヘッドのテスト](#testing-the-head)

<a name="introduction"></a>
## イントロダクション

誰かが検索結果であなたのブログ記事を見つけたり、チャットでそのリンクを共有したりすると、表示されるタイトル、説明、プレビュー画像はそのページの`<head>`から来ます。検索クローラとリンクプレビューはJavaScriptが実行される前に最初のHTMLレスポンスを読むため、それらのタグはサーバ上でレンダリングする必要があります。`head`パッケージは、[ビュー](views.md)と[Inertia](inertia.md)ページの両方に対して、サーバ上でページのヘッドメタデータを構築します。

メタデータは`head.Head`で記述します。アプリケーションはすべてのページのデフォルトを設定し、ルートは変わらないメタデータを追加でき、ハンドラはレスポンスを返す前にリクエストに依存するメタデータをマージします。たとえばこのハンドラは、モデルのフィールドから投稿のタイトルと説明を設定します。

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{Title: post.Title, Description: post.Summary})

	return web.View("posts.show", post)
}
```

<a name="rendering-the-head"></a>
## ヘッドのレンダリング

新しいアプリケーションはすでにInertiaのルートビューでヘッドメタデータをレンダリングします。独自のビュー用にレイアウトを作成する場合は、そこでもヘッドをレンダリングしてください。

<a name="in-views"></a>
### ビュー内

レイアウトの`<head>`要素の中で、`charset`や`viewport`のようにすべてのページで同じタグの直後に`head`を呼び出します。

```html
<!-- resources/views/layout.html -->

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    {{head}}
    {{vite "resources/css/app.css"}}
</head>
```

ヘッドはビューと共にレンダリングされるため、ハンドラが返る前に`head.Merge`を呼び出してください。スタイルシートとスクリプトは、[`vite`](templates.md#assets-with-vite)を使って`{{head}}`の後に読み込みます。

ビューは`head`にタイトルを渡すことで、独自のタイトルを設定することもできます: `{{head "Users"}}`。Laravelはそのタイトルを[タイトルテンプレート](#titles)を通じてレンダリングし、ハンドラがマージしたどのタイトルよりも優先して使用します。ページがレイアウト内からタイトルを設定する方法については、テンプレートガイドの[レイアウト](templates.md#layouts)の節をご覧ください。

<a name="in-inertia-pages"></a>
### In Inertiaページ内

Inertiaの[ルートビュー](inertia.md#the-root-view)は、`head`の代わりに`{{.Head}}`でヘッドをレンダリングします。Laravelはページのタグを`head`プロパティにも含めるため、Inertiaのクライアントはユーザーがページ間を移動するときにドキュメントのヘッドを更新します。新しいアプリケーションは、`resources/js/app.tsx`の`serverHead`オプションでこれを有効にします。

```ts
createInertiaApp({
    serverHead: true,
    // …
});
```

Inertiaのクライアント側の`title`コールバックは省略してください。Laravelはサーバ上ですでに[タイトルテンプレート](#titles)を適用しているためです。タイトル、説明、ソーシャルタグは`head.Merge`で設定し、Inertiaの`<Head>`コンポーネントはサーバがレンダリングしないタグのために残してください。両方が`<title>`を設定した場合、クライアントはページがハイドレートした時点でサーバのタイトルを置き換えますが、クローラは依然としてサーバのタイトルを読みます。

`router.reload({ only: ['reviews'] })`のような[部分リロード](inertia.md#lazy-deferred-and-other-props)は`head`プロパティを省略するため、ページは他のプロパティを更新しながら既存のヘッドタグを保持します。

<a name="setting-defaults"></a>
## デフォルトの設定

Laravelは標準で、`About · Laravel`のようにすべてのページタイトルにアプリケーション名を追加します。ほとんどのアプリケーションはすべてのページにデフォルトの説明、正規リンク、ソーシャルタグも必要とします。それらのデフォルトを設定するには、`bootstrap/app.go`の`Head`オプションに`head.Config`を渡します。

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/head"
)

func Options() laravel.Options {
	return laravel.Options{
		// …
		Head: head.Config{
			Defaults: head.Head{
				Description: "Build something great.",
				Canonical:   head.CurrentURL(),
				Type:        "website",
				SiteName:    "Laravel",
				TwitterCard: "summary_large_image",
			},
		},
	}
}
```

`head.CurrentURL()`は、クエリ文字列を除いた現在のURLに対する`<link rel="canonical">`タグをレンダリングするので、`/posts?utm_source=news`と`/posts`は1つの正規URLを共有します。特定のクエリパラメータ（たとえば一覧のページ番号）を保持するには、それらを名前で指定します: `head.CurrentURL("page")`。まったく別のURLを指すには、`head.CanonicalURL("/posts/1")`を使用します。

<a name="titles"></a>
### タイトル

ページタイトルはタイトルテンプレートを通じてレンダリングされ、テンプレート内の`%s`がページのタイトルに置き換えられます。デフォルトでは、テンプレートは`%s · `にアプリケーション名を続けたものなので、`About`というタイトルのページは`About · Laravel`をレンダリングします。タイトルのないページはアプリケーション名のみをレンダリングし、デフォルトで設定した`Title`はテンプレートを通さず書いたとおりにレンダリングされます。

すべてのページ、または（管理エリアのような）[ルートグループ](#metadata-for-routes)に対してテンプレートをカスタマイズするには、`TitleTemplate`を設定します。単一のページのタイトルを書いたとおりにレンダリングするには、タイトルと一緒に`"%s"`のテンプレートをマージします。

```go
Defaults: head.Head{
	TitleTemplate: "%s | Laravel News",
},
```

```go
head.Merge(r, head.Head{Title: "Laravel News: Every update in one place", TitleTemplate: "%s"})
```

<a name="error-pages"></a>
### エラーページ

デフォルトでは、すべてのエラーページがそのステータスの理由フレーズをタイトルとして使用します（`Not Found · Laravel`など）。検索エンジンはエラーページをインデックスすべきではなく、`404`ページはより明確な説明があると役立つため、`head.Config`に`Errors`関数を渡します。Laravelはレスポンスのステータスでそれを呼び出し、エラーページのメタデータが返されます。

```go
Head: head.Config{
	Errors: func(status int) head.Head {
		if status == http.StatusNotFound {
			return head.Head{
				Robots:      "noindex, follow",
				Description: "The page you are looking for could not be found.",
			}
		}

		return head.Head{Robots: "noindex, follow"}
	},
},
```

エラーメタデータはルートやハンドラのメタデータを上書きし、[エラービュー](errors.md#error-pages)と[Inertiaエラーページ](inertia.md#error-pages)に適用されます。あなたの[`Render`関数](errors.md#rendering-errors)が独自のエラーページを構築する場合は、レスポンスを返す前に`head.ErrorPage(r, status)`を呼び出して、そのページにも同じメタデータが付くようにしてください。エラーページは、エラーメタデータが設定しない限り正規リンクを省略します。

<a name="metadata-for-routes"></a>
## ルートのメタデータ

ページのメタデータが、お問い合わせページのタイトルや管理エリア全体に対するrobotsルールのように決して変わらない場合は、`routes/web.go`で`WithHead`を使ってルートまたはルートグループに`head.Head`を直接付加します。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/head"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.View("/contact", "contact", nil).
		WithHead(head.Head{Title: "Contact Us", Description: "Get in touch."})

	admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

	admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
}
```

ネストしたグループやルートが同じタグを設定する場合、Laravelは最も具体的な値を使用します。ルートのメタデータはそのグループのメタデータを上書きし、内側のグループのメタデータは外側のグループのメタデータを上書きします。

<a name="metadata-for-a-page"></a>
## ページのメタデータ

ほとんどのメタデータは、特定の投稿のタイトルや画像のように現在のリクエストに依存します。レスポンスがレンダリングされる前に、ハンドラまたはミドルウェアで`head.Merge`を呼び出し、`r`を渡します。ハンドラが呼び出す関数も、ハンドラから受け取った`ctx`を渡すことでメタデータをマージできます。1回のリクエスト中に`head.Merge`を複数回呼び出すことができ、後からの呼び出しが前の呼び出しを上書きします。

たとえばこのハンドラは、`image_url`と`image_alt`カラムから投稿のOpen Graph画像を設定し、未公開の下書きを検索エンジンから隠します。

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: post.Title,
		Type:  "article",
		Images: []head.Image{
			{URL: post.ImageURL, Alt: post.ImageAlt, Width: 1200, Height: 630},
		},
	})

	if post.PublishedAt == nil {
		head.Merge(r, head.Head{Robots: "noindex, nofollow"})
	}

	return web.View("posts.show", post)
}
```

複数のハンドラが同じモデルを記述する場合は、モデルのフィールドの隣に`head.Head`を返すメソッドをモデルに持たせ、そのメソッドの結果をハンドラで`head.Merge`に渡してもかまいません。

```go
func (p Post) Head() head.Head {
	return head.Head{Title: p.Title, Description: p.Summary}
}
```

```go
head.Merge(r, post.Head())
```

<a name="how-layers-combine"></a>
### 層の結合方法

Laravelは6つの層から、優先度の低い順にメタデータをマージします。

1. アプリケーション名。フォールバックのタイトルとして使用します。
2. `bootstrap/app.go`で設定した`head.Config`のデフォルト。
3. ルートグループに付加されたメタデータ。続いてルートに直接付加されたメタデータ。
4. リクエスト中に行った各`head.Merge`呼び出し。呼び出した順序。
5. ビューが`head`に渡すタイトル（たとえば`{{head "Users"}}`）。
6. エラーページでは、タイトルとしてのステータスの理由フレーズ。続いて`Errors`関数からのメタデータ。

各フィールド（`Title`、`Description`など）では、それを設定する最も高い層が優先され、低い層は他のフィールドを保持します。そのため、ハンドラがタイトルだけを設定してもルートの説明はそのまま残ります。`Meta`、`Links`、`ThemeColors`、`Icons`、`Preconnect`、`Preloads`、`Feeds`は層をまたいで結合され、より高い層は同じ`Meta`名、同じ`ThemeColor`メディアクエリ、同じ`Rel`と`Hreflang`を持つリンクのような一致するエントリを置き換えます。ページの`Images`は低い層のものを置き換えるので、投稿の写真がサイトのデフォルトのソーシャル画像と並んでレンダリングされることはありません。

<a name="open-graph-and-twitter"></a>
## Open GraphとTwitter

誰かがソーシャルメディアやチャットアプリでリンクを共有すると、リンクプレビューはページのOpen GraphタグとTwitterカードタグを読みます。[先ほど設定したデフォルト](#setting-defaults)を使い、`/posts/1`ハンドラで`head.Merge`を呼び出すと。

```go
head.Merge(r, head.Head{
	Title:       "Introducing head metadata",
	Description: "Titles and social tags for every page.",
	Images:      []head.Image{{URL: "/images/social.jpg", Alt: "Introducing head metadata"}},
})
```

ドキュメントの`<head>`に次のタグが出力されます。

```html
<title>Introducing head metadata · Laravel</title>
<meta name="description" content="Titles and social tags for every page.">
<link rel="canonical" href="https://example.com/posts/1">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:title" content="Introducing head metadata · Laravel">
<meta property="og:description" content="Titles and social tags for every page.">
<meta property="og:image" content="https://example.com/images/social.jpg">
<meta property="og:image:alt" content="Introducing head metadata">
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing head metadata · Laravel">
<meta name="twitter:description" content="Titles and social tags for every page.">
<meta name="twitter:image" content="https://example.com/images/social.jpg">
<meta name="twitter:image:alt" content="Introducing head metadata">
```

ページが`Type`のようなOpen Graphフィールドを1つでも持つと、`og:title`と`og:description`はページのタイトルと説明にフォールバックします。同様に、ページが`TwitterCard`を持つと、TwitterタグはOpen Graphの値にフォールバックします。ソーシャルサイトに別のテキストを与えるには、`Meta`でタグを設定します。`Meta`のエントリは常にこれらのフォールバックより優先され、Twitterタグは設定した`og:title`、`og:description`、`og:image`に従います。

```go
head.Merge(r, head.Head{Meta: map[string]string{"og:title": "Read this first"}})
```

`/images/social.jpg`のような相対画像パスは、ソーシャルクローラが完全なURLを必要とするため、絶対URLに展開されます。

<a name="icons-hints-and-other-tags"></a>
## アイコン、ヒント、その他のタグ

ブラウザはfavicon、テーマカラー、リソースのプリロード、RSSやAtomフィードのためにも`<head>`を読みます。ほとんどのアプリケーションは、これらを`bootstrap/app.go`内の`Head.Defaults`で一度だけ設定します。

```go
Head: head.Config{
	Defaults: head.Head{
		ThemeColors: []head.ThemeColor{
			{Color: "#ffffff"},
			{Color: "#111827", Media: head.Dark},
		},
		Icons: []head.Icon{
			{Href: "/favicon.svg", Type: "image/svg+xml"},
			head.AppleTouchIcon("/apple-touch-icon.png", "180x180"),
		},
		Manifest:   "/site.webmanifest",
		Preconnect: []string{"https://fonts.bunny.net"},
		Preloads: []head.Preload{
			{Href: "/fonts/inter.woff2", As: "font", Type: "font/woff2"},
		},
		Feeds: []head.Feed{
			head.Atom("/feed.atom", "Laravel Atom"),
		},
	},
},
```

`As: "font"`を持つ`Preloads`では、`CrossOrigin`を明示的に設定しない限り、Laravelが`crossorigin`属性を自動的に追加します。ブラウザはプリロードされたフォントを常にCORSモードで取得するためです。RSSフィードには、`head.Atom`の代わりに`head.RSS`を使用します。

専用のフィールドがない`<meta>`タグ（たとえば記事の著者）は、名前で`Meta`に追加します。Open Graphの名前（`og:locale`や`article:author`など）は`property`属性でレンダリングされ、それ以外の名前は`name`属性でレンダリングされます。

```go
head.Merge(r, head.Head{Meta: map[string]string{
	"article:author": post.Author,
	"twitter:site":   "@laravelphp",
}})
```

その他の`<link>`タグ（たとえば別言語のページへのリンクやOpenSearchの説明）は、`Links`にエントリを追加します。

```go
head.Merge(r, head.Head{Links: []head.Link{
	{Rel: "alternate", Href: "/fr/posts", Hreflang: "fr"},
	{Rel: "search", Href: "/opensearch.xml", Type: "application/opensearchdescription+xml", Title: "Search"},
}})
```

ペジネーションされたページでは、ページネータを`head.Paginated`に渡します。ページネータのページパラメータ（`page`または`cursor`）を正規URLに保持し、隣接するページが存在するときは`<link rel="prev">`と`<link rel="next">`タグを追加します。

```go
package posts

import (
	"go.laravel.com/head"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest("published_at").Paginate(r, r.Page(15))
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Paginated(posts))

	return web.View("posts.index", posts)
}
```

<a name="structured-data"></a>
## 構造化データ

検索エンジンはJSON-LD構造化データを読み、検索結果の横に商品の価格や在庫状況などのリッチリザルトを表示します。データをページの`Schemas`に追加すると、各スキーマは`<script type="application/ld+json">`タグとしてレンダリングされます。`head/jsonld`パッケージには、`Article`、`BlogPosting`、`Product`、`Offer`、`Brand`、`Breadcrumbs`、`FAQ`、`Organization`、`Person`、`WebPage`、`WebSite`の型が含まれています。

```go
package products

import (
	"go.laravel.com/head"
	"go.laravel.com/head/jsonld"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r)
	if err != nil {
		return web.Fail(err)
	}

	head.Merge(r, head.Head{
		Title: product.Name,
		Schemas: []head.Schema{
			jsonld.Product{
				Name: product.Name,
				Offers: &jsonld.Offer{
					Price:        product.Price,
					Currency:     "USD",
					Availability: jsonld.InStock,
				},
			},
			jsonld.Breadcrumbs{
				{Name: "Home", URL: "https://example.com"},
				{Name: "Shop", URL: "https://example.com/shop"},
			},
		},
	})

	return web.View("products.show", product)
}
```

他のフィールドとは異なり、層のスキーマは低い層のスキーマに追加されます。そのため、[デフォルト](#setting-defaults)で`jsonld.WebSite`を使ってサイトを一度記述すれば、各ページが独自のスキーマを追加できます。

その他のschema.org型には、`@type`に型を指定した`jsonld.Thing`を使用します。たとえば`jsonld.Thing{"@type": "Recipe", "name": "Pancakes"}`です。カスタムスキーマ型をアプリケーション全体で再利用する場合は、独自の構造体に`SchemaType`メソッドを実装します。

```go
type JobPosting struct {
	Title    string `json:"title"`
	Location string `json:"jobLocation,omitzero"`
}

func (JobPosting) SchemaType() string { return "JobPosting" }
```

`Location`のように、空のフィールドは空文字列や`nil`を送るのではなく`omitzero`で省略します。空の値を含むスキーマはページを`500`で失敗させ、[デバッグモード](errors.md#debug-mode)ではエラーページがその空の値のパスを名指しします。

<a name="testing-the-head"></a>
## ヘッドのテスト

[HTTPテスト](testing.md)では、ヘッドのアサーションはHTMLレスポンスの`<head>`またはInertiaページの`head`プロパティを検査するので、同じアサーションがビューとInertiaページの両方で機能します。

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestPostPagesHaveSocialTags(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts/1").AssertOK().
		AssertTitle("Hello World · Laravel").
		AssertMeta("og:title", "Hello World · Laravel").
		AssertLink("canonical", "http://example.com/posts/1").
		AssertMetaMissing("robots")
}
```

| アサーション | 検査する内容 |
| --- | --- |
| `AssertTitle(text)` | ヘッドが、指定したテキストを持つ単一の`<title>`を含むこと。 |
| `AssertMeta(name, content)` | 指定した`name`または`property`を持つ`<meta>`タグが、期待した内容を持つこと。 |
| `AssertMetaMissing(name)` | ヘッドが、指定した`name`または`property`（`robots`など）を持つ`<meta>`タグを持たないこと。 |
| `AssertLink(rel, href)` | `<link>`タグが、指定した`rel`とURLを持つこと。 |
| `AssertLinkMissing(rel)` | ヘッドが、指定した`rel`（エラーページの`canonical`など）を持つ`<link>`タグを持たないこと。 |
| `AssertSchema(type)` | JSON-LDスキーマが、指定した`@type`（`Product`など）を持つこと。 |

[部分リロード](inertia.md#testing-partial-reloads)が`head`プロパティを省略することを確認するには、ページをリロードして`AssertPropMissing("head")`をアサートします。

```go
func TestReviewsReloadWithoutTheHead(t *testing.T) {
	client := tests.New(t)

	client.Get("/products/1").ReloadOnly("reviews").AssertPropMissing("head")
}
```
