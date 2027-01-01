# ルーティング

- [基本ルーティング](#basic-routing)
    - [デフォルトのルートファイル](#the-default-route-files)
    - [利用可能なルータメソッド](#available-router-methods)
    - [リダイレクトルート](#redirect-routes)
    - [ビューとInertiaルート](#view-and-inertia-routes)
    - [ルートの一覧表示](#listing-your-routes)
- [ルートパラメータ](#route-parameters)
    - [省略可能なパラメータ](#optional-parameters)
    - [パラメータ値の制限](#restricting-parameter-values)
    - [ルートパラメータ内のモデル](#models-in-route-parameters)
- [名前付きルート](#named-routes)
- [ルートグループ](#route-groups)
    - [プレフィックス](#prefixes)
    - [ミドルウェア](#middleware)
    - [ルート名プレフィックス](#route-name-prefixes)
    - [ドメインルーティング](#domain-routing)
    - [ヘッドメタデータ](#head-metadata)
- [リソースルート](#resource-routes)
    - [ネストしたリソース](#nested-resources)
    - [シングルトンリソース](#singleton-resources)
    - [一部のアクションのミドルウェア](#resource-middleware)
- [フォールバックルート](#fallback-routes)
- [フォームのメソッドスプーフィング](#form-method-spoofing)
- [現在のルートへのアクセス](#accessing-the-current-route)
- [リクエスト制限](#request-limits)
- [タイムアウト](#timeouts)
- [CORS](#cors)
- [ヘルスルート](#the-health-route)

<a name="basic-routing"></a>
## 基本ルーティング

アプリケーションのページを訪れたりフォームを送信したりすると、Laravelはリクエストのメソッドとパス（たとえば`GET /greeting`）を調べ、それに一致するルートを見つけます。ルートは、どの関数がそのリクエストに応答すべきかをLaravelに伝えます。最も基本的なルートは、パスと、レスポンスを返す関数リテラルを組み合わせたものです。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/greeting", func(r *web.Request) *web.Response {
		return web.Text("Hello World")
	})
}
```

関数リテラルは手早くページを作るのに便利ですが、アプリケーションが成長するにつれて、関数リテラルで埋め尽くされたルートファイルは読みにくくなります。ページごとのロジックが1か所に集まってしまうからです。そのため、ほとんどのルートは代わりに[ハンドラ](handlers.md)を指します。`handlers/`の下にあるパッケージの名前付き関数です。ルートファイルは短いパスのリストのまま保たれ、各ハンドラは1ページ分のコードを持ちます。ハンドラは[リクエスト](requests.md)を受け取り、リクエストはルートの[パラメータ](#route-parameters)を持ち、ハンドラは[レスポンス](responses.md)を返します。

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/users"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/users", users.Index)
	route.Get("/users/{user}", users.Show)
	route.Post("/users", users.Store)
}
```

<a name="the-default-route-files"></a>
### デフォルトのルートファイル

ルートは`routes`パッケージの2つの関数、`Web`と`API`にあります。アプリケーションは両方の関数を`bootstrap/app.go`でLaravelに渡します。

```go
package bootstrap

import (
	laravel "go.laravel.com"

	"app/routes"
)

func Options() laravel.Options {
	return laravel.Options{
		Routes: laravel.Routes{
			Web:    routes.Web,
			API:    routes.API,
			Health: "/up",
		},
	}
}
```

ほとんどのアプリケーションでは、まず`routes/web.go`にルートを定義します。これらはブラウザが訪れるページで、`web`[ミドルウェアグループ](middleware.md#middleware-groups)内で実行され、暗号化されたクッキー、[セッション](session.md)、[CSRF保護](csrf.md)が与えられます。

他のアプリケーション、スクリプト、サービスがアプリケーションのAPIを呼び出す場合は、それらのルートを`routes/api.go`に定義します。`api`ミドルウェアグループのルートはデフォルトでステートレスです。パーソナルアクセストークンで[APIリクエストを認証](api-authentication.md)してもよいし、自前のフロントエンドにセッションクッキーを使わせてもかまいません。

Laravelは`routes/api.go`のすべてのパスの先頭に`/api`を追加するので、このファイルで定義した`/users`ルートは`/api/users`で応答します。これらのルートの[エラー](errors.md)は常にJSONです。アプリケーションにAPIが無い場合は、オプションから`API`を省きます。

APIをバージョン番号付きのプレフィックスなど、別のプレフィックスの下に置いてもかまいません。`APIPrefix`を`bootstrap/app.go`のルート関数の隣に設定します。

```go
Routes: laravel.Routes{
	Web:       routes.Web,
	API:       routes.API,
	APIPrefix: "/api/v1",
},
```

デフォルトでは、[CORS](#cors)は他のオリジンが`/api`の下のパスを呼び出すことしか許しません。プレフィックスが別の場所（`/v1`など）から始まる場合は、そのパスをCORSミドルウェアの`Paths`にも追加してください。

どちらのファイルにも属さないルートが必要になることがあります。たとえば、決済プロバイダのWebhookです。Webhookはブラウザから来るものではないので、セッションもCSRFチェックも不要で、プロバイダは`/api`の下ではなく、自分で選んだパス（たとえば`/webhooks/stripe`）でそれらを受け取ることを期待します。これらのルートは専用の関数に登録し、Laravelには`Bare`として渡します。そのルートにはセッションもCSRFチェックもプレフィックスも付かないので、ミドルウェアは自分で選びます。

```go
// bootstrap/app.go
Routes: laravel.Routes{
	Web:    routes.Web,
	API:    routes.API,
	Bare:   routes.Webhooks,
	Health: "/up",
},
```

```go
// routes/webhooks.go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/webhooks"
	"app/stripe"
)

func Webhooks(route *routing.Router, cfg *config.Config) {
	route.Middleware(stripe.VerifySignature{}).Post("/webhooks/stripe", webhooks.Stripe)
}
```

各ルート関数はアプリケーションの[設定](configuration.md)を受け取るので、一部の環境でのみルートを登録できます。たとえば、メールのプレビューページはメールを書いている間は便利ですが、本番環境には存在すべきではありません。

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/previews/welcome-email", previews.WelcomeEmail)
	}
}
```

<a name="available-router-methods"></a>
### 利用可能なルータメソッド

ルータはHTTPメソッドごとにメソッドを持ちます。

```go
route.Get(uri, handler)
route.Post(uri, handler)
route.Put(uri, handler)
route.Patch(uri, handler)
route.Delete(uri, handler)
route.Options(uri, handler)
```

`Get`ルートは`HEAD`リクエストにも応答します。複数のメソッドに応答するには`Match`を、すべてのメソッドに応答するには`Any`を使います。

```go
import "net/http"

route.Match([]string{http.MethodGet, http.MethodPost}, "/search", search.Show)

route.Any("/webhooks/stripe", webhooks.Stripe)
```

ライブラリによっては、Laravelのハンドラではなく、標準の`http.Handler`（メトリクスエンドポイントなど）を提供します。`route.Handle`でそれをマウントする方法は、ハンドラガイドの[標準ハンドラ](handlers.md#standard-handlers)の節を参照してください。

<a name="redirect-routes"></a>
### リダイレクトルート

別のURIへリダイレクトするだけのルートにはハンドラは不要です。`302`には`Redirect`、`301`には`PermanentRedirect`を使います。

```go
route.Redirect("/here", "/there")

route.PermanentRedirect("/here", "/there")
```

リダイレクトは、サイトの一部を改名したときに特に便利です。ブログの投稿が`/posts`から`/articles`へ移動したとしましょう。訪問者と検索エンジンはまだ古いリンクを持っているので、新しいリンクへリダイレクトします。移動先は古いURIと同じパラメータを使えます。

```go
route.PermanentRedirect("/posts/{post}", "/articles/{post}")

route.PermanentRedirect("/blog/{slug...}", "https://blog.example.com/{slug...}")
```

2つ目のリダイレクトは[ワイルドカードパラメータ](#wildcard-parameters)`{slug...}`を使い、スラッシュを含むパスの残り全部をキャプチャします。したがって`/blog/2026/hello-world`は`https://blog.example.com/2026/hello-world`へリダイレクトされ、サイトのセクション全体を別のドメインへ移すときに便利です。

<a name="view-and-inertia-routes"></a>
### ビューとInertiaルート

ページの背後にロジックが無いことがあります。たとえば、内容がすべてテンプレートにあるアバウトページや料金ページです。ページをレンダするだけのハンドラは中身が空の関数になってしまうので、ルートが[ビュー](views.md)や[Inertiaページコンポーネント](inertia.md)を直接レンダしてもかまいません。ビューの名前とデータを渡すには`View`、ページコンポーネントの名前を渡すには`Inertia`を使います。

```go
route.View("/about", "about", nil)

route.Inertia("/pricing", "Pricing")
```

ビューは渡したデータ（ここでは`nil`）と、[すべてのビューと共有されているデータ](views.md#sharing-data-with-all-views)を受け取ります。ページコンポーネントは[共有プロパティ](inertia.md#shared-data)だけを受け取ります。ページがデータベースやリクエストからのデータを必要とする場合は、ハンドラを書いてください。

<a name="listing-your-routes"></a>
### ルートの一覧表示

`route:list`[コンソールコマンド](console.md)はアプリケーションが定義するすべてのルートの概要を表示します。各ルートのメソッド、URI、ハンドラ、[名前](#named-routes)を一覧します。

```shell
laravel route:list
```

コマンドにオプションをいくつか追加してもかまいません。`--middleware`（または`-v`）は各ルートのミドルウェアを表示し、`--json`はスクリプトや他のツール向けに一覧をJSONで出力します。一部のルートだけを見たい場合は、URIで`--path=admin`、名前で`--name=users`、ハンドラで`--handler=photos`、メソッドで`--method=POST`のように一覧を絞り込めます。

<a name="route-parameters"></a>
## ルートパラメータ

パスのセグメント（ユーザーのIDなど）をキャプチャするには、波括弧でルートパラメータを定義します。各パラメータはセグメント全体を占めるので、`/users/user-{id}`は有効なパスではありません。

```go
route.Get("/users/{user}", users.Show)
route.Get("/posts/{post}/comments/{comment}", comments.Show)
```

ハンドラは`r.PathValue`で各パラメータをその名前で読み取ります。セグメントを文字列で返します。パラメータを数値として必要な場合は、代わりに`r.PathInt`を呼びます。`int64`を返します。セグメントが整数でない場合（たとえば`/users/taylor`）、`PathInt`はエラーを返し、そのエラーを`web.Fail`に渡すと`404`で応答します。

```go
package comments

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	post, err := r.PathInt("post")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(fmt.Sprintf("Comment %s on post %d", r.PathValue("comment"), post))
}
```

<a name="wildcard-parameters"></a>
名前の後に`...`を付けて書くワイルドカードパラメータは、スラッシュを含むパスの残り全部をキャプチャします。ワイルドカードはパスの最後のセグメントでなければなりません。たとえば、`/files/reports/2026/summary.pdf`へのリクエストはこのルートに到達し、`r.PathValue("path")`は`reports/2026/summary.pdf`を返します。

```go
route.Get("/files/{path...}", files.Show)
```

複数のルートがパスに一致する場合、Laravelは最初に登録したルートではなく、最も具体的なルートを選びます。固定セグメント（`create`）はパラメータ（`{user}`）より具体的で、パラメータはワイルドカード（`{path...}`）より具体的です。よって`/users/create`は、`/users/{user}`を先に登録していても`/users/create`ルートに到達します。2つのルートのどちらもより具体的でない場合（たとえば、`/teams/all/new`に両方一致する`/teams/{team}/new`と`/teams/all/{view}`）、アプリケーションは起動を拒否し、Laravelは各ルートを登録したファイルと行を示します。

> [!WARNING]
> ワイルドカードは`..`を含むことがあり、ディレクトリの外へ抜け出します。ワイルドカードが名指すファイルを開く場合は`os.OpenInRoot`で開いてください。ディレクトリ外のパスを拒否します。

<a name="optional-parameters"></a>
### 省略可能なパラメータ

パラメータ名に`?`を付けると、そのセグメントを省略可能にできます。省略可能なパラメータはパスの末尾に置く必要があります。

```go
route.Get("/archive/{year?}/{month?}", archive.Show)
```

このルートは`/archive`、`/archive/2026`、`/archive/2026/10`に一致します。リクエストがパラメータを省いた場合、`PathValue`は`""`を返すので、欠けたパラメータの意味はハンドラが決めます。

```go
func Show(r *web.Request) *web.Response {
	year := r.PathValue("year")
	if year == "" {
		return web.Text("All archives")
	}

	return web.Text("Archive for " + year + ", month " + r.PathValue("month"))
}
```

<a name="restricting-parameter-values"></a>
### パラメータ値の制限

パラメータはそのセグメントの任意のテキストに一致しますが、多くのルートは一部の値でしか意味を成しません。たとえば、ユーザーのIDは数値なので、`/users/taylor`はハンドラに到達するのではなく`404`になるべきです。パラメータ名と`routing`パッケージの制約を添えて、ルートに`Where`をチェーンします。

```go
import "go.laravel.com/routing"

route.Get("/users/{user}", users.Show).Where("user", routing.Number)
```

パラメータが当てはまらないリクエストは、ルートのミドルウェアとハンドラが実行される前に`404`になります。リクエストが省いた省略可能なパラメータはチェックされません。`routing`パッケージが提供する制約は次のとおりです。

| 制約 | 受け付ける値 |
| --- | --- |
| `routing.Number` | 数字（`42`） |
| `routing.Alpha` | 文字（`taylor`） |
| `routing.AlphaNumeric` | 文字と数字（`abc123`） |
| `routing.UUID` | UUID（`9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`） |
| `routing.ULID` | ULID（`01ARZ3NDEKTSV4RRFFQ69G5FAV`） |
| `routing.In(values...)` | 列挙した値のみ |
| `routing.Matches(pattern)` | 正規表現が全体として一致するテキスト |

たとえば、あるストアが映画、曲、絵画だけを販売し、その投稿のスラッグが小文字、数字、ダッシュからなるとします。

```go
route.Get("/categories/{category}", categories.Show).
	Where("category", routing.In("movies", "songs", "paintings"))

route.Get("/posts/{slug}", posts.Show).Where("slug", routing.Matches(`[a-z0-9-]+`))
```

これらのルートでは、`/categories/songs`はストアの曲へ到達し、`/categories/podcasts`は`404`です。制約は`func(string) bool`なので、独自の関数を渡してもかまいません。

多くのルートがパラメータを共有する場合（たとえば、すべての管理ルートの`id`）、代わりにルータの`Where`を呼びます。それが返すルータに登録したルートがそのパラメータを制限し、そのパラメータを持たないルートは影響を受けません。ルート自身の`Where`は同じパラメータについてルータのものを置き換えます。

```go
admin := route.Prefix("/admin").Where("id", routing.Number)

admin.Get("/users/{id}", adminusers.Show)
admin.Get("/teams/{id}", adminteams.Show)
```

`Where`は`{account}.example.com`の`{account}`のような[ドメイン](#domain-routing)パラメータも制限します。

<a name="models-in-route-parameters"></a>
### ルートパラメータ内のモデル

パラメータが[モデル](models.md)のID（`/posts/{post}`の投稿のIDなど）を持つ場合、ハンドラで`model.FromRoute`を呼んでモデルを見つけます。そのIDの投稿が無い場合、または値がIDでない場合、`FromRoute`は`404`で応答するエラーを返します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(post)
}
```

`FromRoute`はモデル型のスネークケース名を探すので、`Post`は`{post}`を、`BlogPost`は`{blog_post}`を読みます。ルートが`/articles/{article}`のような別の名前を使う場合は、明示的に渡します。

```go
post, err := model.FromRoute[models.Post](r, "article")
```

投稿を別のカラム（スラッグなど）で見つけるには、`/blog/{post:slug}`のようにコロンの後にカラム名を付けます。すると`model.FromRoute`はそのカラムで投稿を探します。`FromRoute`はリクエストだけを必要とするので、[ミドルウェア](middleware.md)でも動きます。`/users/{user}/posts/{post}`のようなネストしたルートでは、ユーザーを通じて投稿を見つけ、あるユーザーの投稿が別のユーザーのURLで表示されないようにします。詳しくは、モデルガイドの[ルートからモデルを見つける](models.md#finding-a-model-from-a-route)の節を参照してください。

<a name="named-routes"></a>
## 名前付きルート

名前があると、パスを繰り返さずにアプリケーションの他のコードからルートへリンクできます。ルートに名前を付けるには、その定義に`Name`をチェーンします。

```go
route.Get("/users/{user}", users.Show).Name("users.show")
```

ハンドラやミドルウェアでは、ルートの名前を`urls.Route`に渡してURLを組み立てるか、`web.RedirectRoute`に渡してリダイレクトします。ルートにパラメータが1つある場合は、名前の後にその値を渡します。

```go
import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

link, err := urls.Route(r, "users.show", 7) // http://localhost/users/7

return web.RedirectRoute("users.show", 7)
```

パラメータを明示的に名指すこともできます。どちらの形式も`/users/{user}`について同じURLを生成します。

```go
link, err := urls.Route(r, "users.show", "user", 7)

return web.RedirectRoute("users.show", "user", 7)
```

IDの代わりにモデルを渡してもかまいません。Laravelはパラメータをモデルのルートキーで埋めます。ルートキーは、モデルが[`RouteKeyName`](models.md#finding-a-model-from-a-route)で別のカラムを設定していなければそのID、あるいは`/blog/{post:slug}`のスラッグのようにルートが名指すカラムです。

```go
link, err := urls.Route(r, "posts.show", &post) // http://localhost/posts/42

return web.RedirectRoute("blog.show", &post) // http://localhost/blog/hello-world
```

`/posts/{post}/comments/{comment}`のようなネストしたルートでは、両方のモデルを直接渡せます。Laravelは[`model.FromRoute`](models.md#finding-a-model-from-a-route)がするのと同じように、各モデルをそのスネークケース名のパラメータに結びつけます。たとえば、`Post`は`{post}`に、`Comment`は`{comment}`に一致するので、順序は関係ありません。

```go
// http://localhost/posts/42/comments/7
link, err := urls.Route(r, "comments.show", &post, &comment)

return web.RedirectRoute("comments.show", &post, &comment)
```

各パラメータを明示的に名指すこともできます。名前と値をペアで渡すか、`urls.Params`マップを使います。どちらの呼び出しも同じURLを生成します。

```go
link, err := urls.Route(r, "comments.show", "post", &post, "comment", &comment)

link, err = urls.Route(r, "comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

パラメータを明示的に名指すのは、IDを渡す場合、パラメータ名がモデル名と異なる場合、2つのパラメータが同じモデル型を取る場合です。たとえば、Laravelはどの`User`が送信者でどれが受信者かを区別できません。

```go
return web.RedirectRoute("messages.show", "sender", &sender, "recipient", &recipient)
```

[ビュー](templates.md#urls)でルートへリンクする必要がある場合は、`route`にルートの名前を渡し、続けてそのパラメータを名前と値で渡します。

```html
<a href="{{route "posts.show" "post" .Post.ID}}">{{.Post.Title}}</a>
```

クエリ文字列の追加や署名付きURLの作成を含むURL生成の詳細については、[URL生成ガイド](urls.md)を参照してください。

<a name="route-groups"></a>
## ルートグループ

ルートはプレフィックス、ミドルウェア、ドメインを共有することがよくあります。たとえば、管理エリアのすべてのルートが`/admin`で始まり、サインイン済みのユーザーを必要とするかもしれません。これらの設定を各ルートで繰り返す代わりに、それらを持つ別のルータをルータに要求します。`Prefix`、`Name`、`Middleware`、`Domain`はそれぞれ、同じアプリケーションにルートを登録する新しいルータを返すので、ルートのグループを変数に保てます。ここでは、[`auth.Authenticate`](authentication.md#protecting-routes)がサインインしていない訪問者をログインページへ送ります。

```go
import "go.laravel.com/auth"

admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/users", adminusers.Index)
```

元のルータは変わらないので、その後に`route`に登録するルートにはプレフィックスもミドルウェアもありません。

グループのルートをその設定の下に字下げして書きたければ、新しいルータを受け取る関数を`Group`に渡します。この例は前の例と同じルートを登録します。

```go
route.Prefix("/admin").Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/", dashboard.Show)
	route.Get("/users", adminusers.Index)
})
```

グループを別のグループの中に置くこともできます。内側のグループのプレフィックスは外側のグループのプレフィックスの後に追加され、内側のグループのルートは両方のグループのミドルウェアを実行します。

<a name="prefixes"></a>
### プレフィックス

`Prefix`メソッドはグループのすべてのルートの先頭にパスを追加します。たとえば、すべての管理ルートを`/admin`で始めたいかもしれません。

```go
admin := route.Prefix("/admin")

admin.Get("/users", adminusers.Index) // Answers /admin/users.
```

<a name="middleware"></a>
### ミドルウェア

グループのすべてのルートで[ミドルウェア](middleware.md)を実行するには`Middleware`を呼びます。プレフィックスのような他の設定と組み合わせてもかまいません。Laravelは列挙した順序でミドルウェアを実行します。

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/reports", reports.Index)
```

単一のルートにミドルウェアを割り当てることもできます。グループ内では、ルートはグループのミドルウェアの後に自身のミドルウェアを実行します。ここでは、すべての管理ページがサインイン済みのユーザーを必要とし、請求ページはさらに検証済みのメールアドレスを必要とします。

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/billing", billing.Show).Middleware(auth.RequireVerifiedEmail{})
```

グループ内の1つのルートで、グループのミドルウェアの1つを実行すべきでないことがあります。そのルートで`Without`を呼びます。このステータスページは`/admin`の下にありますが、誰でも見られます。

```go
admin := route.Prefix("/admin").Middleware(auth.Authenticate{})

admin.Get("/", dashboard.Show)
admin.Get("/status", status.Show).Without(auth.Authenticate{})
```

`Without`はCSRF保護のような`web`や`api`グループのミドルウェアにも効き、`route.Without(middleware.ValidateCSRFToken{})`でルータに呼べばグループ全体にも効きます。詳しくは、ミドルウェアガイドの[ミドルウェアの除外](middleware.md#excluding-middleware)の節を参照してください。

<a name="route-name-prefixes"></a>
### ルート名プレフィックス

管理エリアには、公開ルートをまねたルート（それぞれユーザーの一覧など）がよくあり、その名前は衝突します。`Name`メソッドはグループのすべてのルートの名前にプレフィックスを追加します。Laravelは書いたとおりにプレフィックスを追加するので、プレフィックスを`.`で終わらせてください。

```go
admin := route.Prefix("/admin").Name("admin.")

admin.Get("/users", adminusers.Index).Name("users.index") // Named admin.users.index.
```

<a name="domain-routing"></a>
### ドメインルーティング

グループを特定のホストに制限するには`Domain`を使います。ドメインはホストの一部をパラメータとしてキャプチャでき、マルチテナントアプリケーションの各顧客のアカウントなどがこれにあたります。

```go
route.Domain("admin.example.com").Group(func(route *routing.Router) {
	route.Get("/dashboard", admin.Dashboard)
})

route.Domain("{account}.example.com").Group(func(route *routing.Router) {
	route.Get("/users/{user}", users.Show)
})
```

2つ目のグループは`acme.example.com/users/42`に一致します。ハンドラは`r.PathValue`でドメインからアカウントを読み取ります。パスからユーザーを読み取るのと同じメソッドです。

```go
func Show(r *web.Request) *web.Response {
	account, user := r.PathValue("account"), r.PathValue("user")

	return web.Text("User " + user + " on the " + account + " account")
}
```

ドメインパラメータはホストの1つの部分に一致するので、`{account}.example.com`は`acme.example.com`に一致しますが`eu.acme.example.com`には一致しません。ドメインを持つルートはドメインを持たないルートより優先され、パラメータの少ないドメインはパラメータの多いドメインより優先されるので、どちらのグループを先に登録しても`admin.example.com`はそのルートに到達します。

> [!WARNING]
> 本番環境では、Laravelは`APP_URL`のホストとそのサブドメインへのリクエストにしか応答しません。ドメインルートが別のホストを使う場合（たとえば`APP_URL`が`https://example.com`なのに`example.org`を使う）、そのホストを[信頼するホスト](middleware.md#trusting-hosts)に追加してください。そうしないと、Laravelはそのリクエストを`400`で拒否します。

これらのドメイン上のルートへリンクする場合は、パスのパラメータとともにドメインのパラメータを渡します。

```go
// http://acme.example.com/users/42
link, err := urls.Route(r, "users.show", "account", "acme", "user", 42)
```

詳しくは、URL生成ガイドの[ドメインパラメータ](urls.md#domain-parameters)の節を参照してください。

<a name="head-metadata"></a>
### ヘッドメタデータ

`WithHead`はルートやグループに、ページタイトルやrobotsルールのような[ヘッドメタデータ](head.md#metadata-for-routes)を与えます。たとえば、検索エンジンは管理エリアをインデックスすべきではないので、そのダッシュボードにはタイトルが必要です。

```go
import "go.laravel.com/head"

admin := route.Prefix("/admin").WithHead(head.Head{Robots: "noindex, nofollow"})

admin.Get("/dashboard", dashboard.Show).WithHead(head.Head{Title: "Dashboard"})
```

ルートとそのグループが同じタグ（タイトルなど）を設定する場合、Laravelはルートの値を使います。ハンドラは[`head.Merge`](head.md#metadata-for-a-page)を呼んで、自分のページの任意のタグを変更できます。

<a name="resource-routes"></a>
## リソースルート

ほとんどのアプリケーションには、作成、読み取り、更新、削除（CRUD）という同じ一連のルートを必要とするモデルがあります。たとえば写真ギャラリーには、写真を一覧するページ、新しい写真をアップロードするフォーム、1枚の写真を表示するページ、そして編集と削除のルートが必要です。モデルごとにそれら7つのルートを登録するのは繰り返しになるので、Laravelはそれらすべてを一度に登録できます。`Resource`にリソースの名前とアクションの[ハンドラ](handlers.md)を渡します。

```go
import (
	"go.laravel.com/routing"

	"app/handlers/photos"
)

route.Resource("photos", routing.Resource{
	Index:   photos.Index,
	Create:  photos.Create,
	Store:   photos.Store,
	Show:    photos.Show,
	Edit:    photos.Edit,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

設定した各フィールドに、そのアクションのルートと名前が割り当てられます。

| フィールド | メソッド | URI | ルート名 |
| --- | --- | --- | --- |
| `Index` | `GET` | `/photos` | `photos.index` |
| `Create` | `GET` | `/photos/create` | `photos.create` |
| `Store` | `POST` | `/photos` | `photos.store` |
| `Show` | `GET` | `/photos/{photo}` | `photos.show` |
| `Edit` | `GET` | `/photos/{photo}/edit` | `photos.edit` |
| `Update` | `PUT`または`PATCH` | `/photos/{photo}` | `photos.update` |
| `Destroy` | `DELETE` | `/photos/{photo}` | `photos.destroy` |

省略したフィールドにはルートが割り当てられません。たとえば、写真の一覧と表示だけを行うAPIは`Index`と`Show`を設定します。

ルートは通常のルートなので、そのハンドラは写真を[モデル](#models-in-route-parameters)として見つけられます。`model.FromRoute`は`{photo}`パラメータで写真を見つけるか、`404`で応答するエラーを返し、モデルそのものを使ってルートへリンクできます。

```go
// handlers/photos/photos.go
func Show(r *web.Request) *web.Response {
	photo, err := model.FromRoute[models.Photo](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(photo.Title)
}
```

```go
link, err := urls.Route(r, "photos.show", &photo) // http://localhost/photos/42
```

パラメータはリソース名の単数形で、ダッシュはアンダースコアとして書きます。したがって`photos`は`{photo}`、`blog-posts`は`{blog_post}`で、ハンドラは`r.PathValue("blog_post")`で読み取ります。別の名前にしたければ、`Parameter`フィールドを設定します。

```go
route.Resource("categories", routing.Resource{
	Show:      categories.Show,
	Parameter: "slug",
})
```

リソースにプレフィックスやミドルウェアを与えるには、[グループ](#route-groups)にリソースを登録します。

<a name="nested-resources"></a>
### ネストしたリソース

他のリソースの内部でしか意味を成さないリソースがあります。たとえば、写真ギャラリーのすべてのコメントは写真に投稿されたものです。写真42のコメントは`/photos/42/comments`に一覧し、1つのコメントは`/photos/42/comments/7`に表示します。このようにリソースをネストするには、親のパスをプレフィックスとし、[名前プレフィックス](#route-name-prefixes)を付けたグループに登録します。するとコメントのハンドラは`photo`と`comment`の両方のパラメータを読み取ります。

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments, named photos.comments.index.
	Store: comments.Store,
	Show:  comments.Show, // GET /photos/{photo}/comments/{comment}, named photos.comments.show.
})
```

コメントが存在すれば、先頭に写真のIDが無くても、コメント自身のIDで見つけられることがよくあります。その場合は短いURIにしたいなら、単一のコメントに対するアクションを独自のリソースとして登録します。コメントの一覧と保存のルートは、コメントがどの写真に属するかを知る必要があるので、写真の下に残します。

```go
route.Prefix("/photos/{photo}").Name("photos.").Resource("comments", routing.Resource{
	Index: comments.Index, // GET /photos/{photo}/comments
	Store: comments.Store, // POST /photos/{photo}/comments
})

route.Resource("comments", routing.Resource{
	Show:    comments.Show,    // GET /comments/{comment}
	Update:  comments.Update,  // PUT /comments/{comment}
	Destroy: comments.Destroy, // DELETE /comments/{comment}
})
```

<a name="singleton-resources"></a>
### シングルトンリソース

リソースの中には、物の一覧ではないものもあります。各ユーザーはプロフィールをちょうど1つ持つので、URIにIDは不要です。`/profile`はサインイン中のユーザーのプロフィールを表示し、`/profile/edit`はそれを変更するフォームを表示します。このようなリソースを登録するには`Singleton`を呼びます。シングルトンは一覧するものが1つしか無いので、`Index`を除く任意のアクションを持てます。

```go
route.Singleton("profile", routing.Singleton{
	Show:   profile.Show,   // GET /profile, named profile.show.
	Edit:   profile.Edit,   // GET /profile/edit
	Update: profile.Update, // PUT or PATCH /profile
})
```

シングルトンは別のリソースに属することもできます。たとえば、各ユーザーは`/users/{user}/avatar`に1つのアバターを持ちます。

```go
route.Prefix("/users/{user}").Name("users.").Singleton("avatar", routing.Singleton{
	Show:   avatars.Show, // GET /users/{user}/avatar, named users.avatar.show.
	Update: avatars.Update,
})
```

<a name="resource-middleware"></a>
### 一部のアクションのミドルウェア

リソースのアクションの一部だけがミドルウェアを必要とすることがあります。各アクションは通常のルートなので、一部のアクションを1つのルータで、残りを別のルータで登録してもかまいません。この例では、サインイン済みのユーザーなら誰でも写真を一覧・表示できますが、[メールアドレスを検証済み](verification.md#requiring-a-verified-email)のユーザーだけが保存、変更、削除できます。

```go
signedIn := route.Middleware(auth.Authenticate{})

signedIn.Resource("photos", routing.Resource{
	Index: photos.Index,
	Show:  photos.Show,
})

signedIn.Middleware(auth.RequireVerifiedEmail{}).Resource("photos", routing.Resource{
	Store:   photos.Store,
	Update:  photos.Update,
	Destroy: photos.Destroy,
})
```

すべてのルートは従来のパスと名前（たとえば`photos.store`）を保ちます。一部のアクションにグループのミドルウェアの1つを実行させないようにするには、それらのアクションを`Without`から取得したルータに登録します。

<a name="fallback-routes"></a>
## フォールバックルート

フォールバックが無い場合、どのルートにも一致しないリクエストは`404`ページになります。`Fallback`メソッドは、代わりにそれらのリクエストを処理するルートを定義します。

```go
route.Fallback(pages.NotFound)
```

新しいアプリケーションは、`routes/web.go`の末尾を`web.Abort(http.StatusNotFound)`を返すフォールバックで終えています。`routes/web.go`のフォールバックはファイルの他のルートと同じように`web`ミドルウェアグループを実行するので、未知のページはInertiaの[エラーページ](inertia.md#error-pages)としてレンダされます。フォールバックはそのグループのプレフィックスの下のパスだけを処理します。たとえば`route.Prefix("/v2")`に登録したフォールバックは`/v2`の下の未知のパスを処理し、`routes/web.go`の末尾のフォールバックがそれ以外すべてを処理します。APIのフォールバックは自分で書く必要はありません。Laravelは`/api`の下の未知のパスにすでにJSONの`404`で応答します。

フォールバックは`GET`と`HEAD`のリクエストを処理します。未知のパスへのそれ以外のリクエスト（存在しないページへ投稿されたフォームなど）は、フォールバックもそのミドルウェアも実行せずに`404`になります。そうすることで、存在しないページへの`POST`はCSRF保護による`403`ではなく`404`になります。`/api`の下では、その`404`もJSONです。

リクエストがフォールバックに届く前に、Laravelはアプリケーションの`public`ディレクトリに一致するファイルがあればそれを返します。たとえば`/robots.txt`へのリクエストは`public/robots.txt`を返します。

<a name="form-method-spoofing"></a>
## フォームのメソッドスプーフィング

HTMLフォームは`GET`と`POST`リクエストしか送れません。フォームから`PUT`、`PATCH`、`DELETE`ルートを呼ぶには、隠し`_method`フィールドを追加します。Laravelはそのフィールドの値をリクエストのメソッドとして使います。ビューでは`methodField`がそのフィールドを書いてくれます。

```html
<form action="/photos/7" method="POST">
    {{methodField "DELETE"}}
    {{csrfField}}

    <button>Delete photo</button>
</form>
```

ファイルをアップロードするフォームでは、Laravelは本文の先頭でしかフィールドを探さないので、`_method`フィールドをファイル入力の前に置いてください。[Inertia](inertia.md)や他のJavaScriptクライアントは実際の`PUT`、`PATCH`、`DELETE`リクエストを送るので、`_method`は不要です。

<a name="accessing-the-current-route"></a>
## 現在のルートへのアクセス

ハンドラ以外のコードが、どのルートが一致したかを知る必要があることがあります。たとえば一部のページにだけ適用する[ミドルウェア](middleware.md)です。ルートミドルウェアはハンドラと同じように`r.PathValue`でドメインやパスのパラメータを読み取り、ルートにそのパラメータが無ければ`""`を得ます。

```go
if account := r.PathValue("account"); account != "" {
	slog.InfoContext(r, "Serving an account page", "account", account)
}
```

`r.Route()`はリクエストに一致したルートを返します。そのフィールドはルートの名前、URI、ドメイン、メソッド、ハンドラを保持します。

```go
current := r.Route()

current.Name    // "users.show"
current.URI     // "/users/{user}"
current.Handler // "app/handlers/users.Show"
```

ルートの名前を1つ以上のパターンと照合するには`r.RouteIs`を呼びます。パターン中の`*`は任意のテキストを表します。

```go
if r.RouteIs("admin.*") {
	// …
}
```

[グローバルミドルウェア](middleware.md#global-middleware)はルーティングより前に実行されるので、そこで`r.Route()`は空のルートを返します。ルートミドルウェアとハンドラは一致したルートを見ます。

<a name="request-limits"></a>
## リクエスト制限

任意のサイズのリクエスト本文を受け付けるサーバは、1つのクライアントにメモリやディスクを埋めさせてしまいます。そこでLaravelはすべてのリクエスト本文を制限し、リクエストが制限を超えると`413 Content Too Large`で応答します。

| 制限 | デフォルト | 制限するもの |
| --- | --- | --- |
| `Body` | 2 MiB | JSONまたはフォーム本文のサイズ、および`Body`の10倍の累積JSONキー予算（デフォルトでは20 MiB）。 |
| `Uploads` | 16 MiB | ファイルを含むmultipart本文のサイズ。 |
| `Fields` | 1000 | JSON本文、フォーム本文、クエリ文字列内のフィールド数。 |
| `Files` | 20 | 本文内のファイル数。 |

デフォルトはほとんどのルートに合いますが、動画アップロードのようにより広い余地を必要とするルートもあります。そのルートで`Limits`を呼んで制限を引き上げれば、アプリケーションの残りの部分はデフォルトのままです。自身のリクエスト本文をストリームするルートで制限を外すには`web.NoLimit`を渡します。

```go
import "go.laravel.com/web"

route.Post("/videos", videos.Store).Limits(web.Limits{Uploads: 512 << 20})
route.Post("/streams", streams.Ingest).Limits(web.Limits{Body: web.NoLimit})
```

グループのすべてのルートの制限を変更するには、ルータに`Limits`を呼ぶこともできます（`route.Prefix("/imports").Limits(...)`）。ゼロのままにしたフィールドは、ルートがすでに持つ制限を保ちます。アプリケーション全体のフィールド数とファイル数のデフォルトを変更するには、`.env`ファイルに`SERVER_MAX_INPUT_VARS`と`SERVER_MAX_FILE_UPLOADS`を設定します。

<a name="timeouts"></a>
## タイムアウト

遅いクエリで永遠に待つハンドラは接続を開いたままで、それが十分に集まると他の訪問者の余地が無くなります。そこで各ルートには応答するまで30秒があります。ルートがそれより長くかかる場合、訪問者は`503 Service Unavailable`を受け取り、Laravelはルートの名前を示すエラーを報告します。

大きなレポートを組み立てるルートなど、より長い時間を必要とするルートもあります。ルートやグループで`Timeout`を呼んでタイムアウトを変更します。タイムアウトがゼロだと、ルートは必要なだけ時間をかけられます。

```go
import "time"

route.Post("/reports", reports.Store).Timeout(2 * time.Minute)

exports := route.Prefix("/exports").Timeout(5 * time.Minute)
```

タイムアウトはルートのミドルウェアとハンドラを対象にし、レスポンスの送信は含まないので、[ストリームレスポンス](responses.md#streamed-responses)や大きなダウンロードはタイムアウトを超えて続くことがあります。

> [!WARNING]
> 期限の時点で、Laravelは訪問者に応答し[リクエストのコンテキスト](context.md#when-a-request-ends)をキャンセルしますが、ハンドラを止めることはできません。すべてのクエリとHTTP呼び出しに`r`を渡して、それらの作業も止まるようにしてください。

<a name="cors"></a>
## CORS

別のオリジンのJavaScriptがアプリケーションを呼び出すとき、たとえば`app.example.com`のシングルページアプリがAPIを呼び出すとき、ブラウザはまず許可するかどうかを尋ねます。Laravelの`HandleCORS`ミドルウェアがこうしたクロスオリジンリソース共有（CORS）リクエストに応答します。デフォルトでは、任意のオリジンが`/api`の下のパスを呼べ、それ以外のパスは呼べません。

誰がアプリケーションを呼べるかを変更するには、`bootstrap/app.go`の`Middleware`オプションのミドルウェアを置き換えます。この例は`https://app.example.com`だけを許可し、そのリクエストにクッキーを運ばせ、ブラウザが答えを1時間覚えていられるようにします。

```go
import (
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.HandleCORS{
		Paths:            []string{"api/*"},
		AllowedOrigins:   []string{"https://app.example.com"},
		AllowCredentials: true,
		MaxAge:           time.Hour,
	})
},
```

`HandleCORS`が受け取る設定は次のとおりです。

| フィールド | 許可するもの | 空の場合 |
| --- | --- | --- |
| `Paths` | 他のオリジンに応答するパス。`*`は任意のテキストを表す | `api/*` |
| `AllowedOrigins` | アプリケーションを呼べるオリジン（たとえば`https://*.example.com`） | `AllowedOriginPatterns`を設定しない限りすべてのオリジン |
| `AllowedOriginPatterns` | アプリケーションを呼べる他のオリジンの正規表現 | なし |
| `AllowedMethods` | 他のオリジンが使えるメソッド | すべてのメソッド |
| `AllowedHeaders` | 他のオリジンが送れるリクエストヘッダ | すべてのヘッダ |
| `ExposedHeaders` | それらのJavaScriptが読めるレスポンスヘッダ | なし |
| `MaxAge` | ブラウザがプリフライトの答えを覚えていられる時間 | ブラウザのデフォルト |
| `AllowCredentials` | リクエストが訪問者のクッキーを運べるかどうか | `false` |

`*`では表現できないパターンに従うオリジンを許可する必要があるとき（`https://pr-42.preview.example.com`のようなプルリクエストごとのプレビューデプロイなど）、`AllowedOriginPatterns`にその正規表現を並べます。Laravelは式がオリジンの任意の部分に一致すれば許可するので、オリジン全体に一致させるには式を`^`で始め`$`で終わらせてください。

```go
m.Replace(middleware.HandleCORS{
	AllowedOrigins: []string{"https://app.example.com"},
	AllowedOriginPatterns: []*regexp.Regexp{
		regexp.MustCompile(`^https://pr-\d+\.preview\.example\.com$`),
	},
})
```

`AllowCredentials`を設定する場合は、信頼するオリジンも`AllowedOrigins`か`AllowedOriginPatterns`に並べてください。そうしないと、どのサイトでもサインイン中の訪問者としてアプリケーションを呼べてしまいます。

<a name="the-health-route"></a>
## ヘルスルート

ロードバランサ、コンテナプラットフォーム、稼働監視は、アプリケーションにトラフィックを送る前に起動しているかを尋ねます。新しいアプリケーションは`/up`でそれに応答し、`bootstrap/app.go`の`Health`オプションがこれを設定します。

```go
Routes: laravel.Routes{
	Web:    routes.Web,
	Health: "/up",
},
```

ヘルスルートはミドルウェアが実行される前に`GET`リクエストに`200`で応答するので、チェックにセッションは不要で、どのホストでも動きます。ヘルスルートを持たない方がよければ、`Health`を空のままにします。
