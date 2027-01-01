# ハンドラ

- [イントロダクション](#introduction)
- [ハンドラの記述](#writing-handlers)
    - [基本的なハンドラ](#basic-handlers)
    - [ハンドラとルート](#handlers-and-routes)
- [リクエストの読み取り](#reading-the-request)
- [依存関係のあるハンドラ](#handlers-with-dependencies)
- [標準ハンドラ](#standard-handlers)

<a name="introduction"></a>
## イントロダクション

リクエスト処理をすべてルートファイル内の関数リテラルとして書く代わりに、ハンドラに整理できます。ハンドラはリクエストを受け取ってレスポンスを返す関数で、関連するハンドラは1つのパッケージにまとめます。たとえば、`posts`パッケージにはブログ投稿を一覧表示、表示、作成するハンドラを置くことができます。アプリケーションはこれらのパッケージを`handlers`ディレクトリに保持します。

<a name="writing-handlers"></a>
## ハンドラの記述

<a name="basic-handlers"></a>
### 基本的なハンドラ

ハンドラは[リクエスト](requests.md)から必要なものを読み取り、[レスポンス](responses.md)を返します。たとえば、`handlers/posts/posts.go`にある`posts`パッケージを次に示します。`Index`ハンドラはすべての投稿を一覧表示し、`Show`は1つの投稿を表示し、`Store`は送信されたフォームから投稿を作成します。

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *NewPost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Latest().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Index", inertia.Props{"posts": posts})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[NewPost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

各ハンドラはリクエストから必要なものだけを読み取ります。

- `Show`は[ルートのパスが示す投稿](models.md#finding-a-model-from-a-route)を見つけます（`/posts/42`なら投稿42など）。ルートが`{post}`ではなく`{article}`を使う場合は、名前を明示的に渡します: `model.FromRoute[models.Post](r, "article")`。そのIDの投稿が存在しない場合、`web.Fail`は`404`ページで応答します。
- `Store`はフォームの入力を`NewPost`に[バリデーション](validation.md)します。入力が無効な場合、`web.Fail`はエラーを付けてユーザーをフォームへ送り返します。そうでなければ、`Store`は投稿を作成し、新しい投稿のページへリダイレクトします。

ハンドラが（データベースクエリの失敗などから）エラーを受け取った場合、`web.Fail(err)`を返します。Laravelはそのエラーを（エラーページのように）レスポンスとして[レンダ](errors.md)し、サーバエラーの場合は報告します。ハンドラが独自のステータスで応答する必要がある場合、たとえば投稿を閲覧できないユーザーに`403`を返す場合は、`web.Abort(http.StatusForbidden)`を返します。詳しくは、エラー処理ガイドの[HTTPエラー](errors.md#http-errors)のセクションを参照してください。

<a name="handlers-and-routes"></a>
### ハンドラとルート

ハンドラを書いたら、`routes/web.go`のようなルートファイルでそのハンドラにルートを指し示します。リクエストがルートのパスに一致すると、Laravelはリクエストのボディを読み取り、ハンドラを呼び出します。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts", posts.Index).Name("posts.index")
	route.Get("/posts/{post}", posts.Show).Name("posts.show")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

ルートの名前を使うと、アプリケーションの他の部分からそのパスを繰り返さずにルートへリンクできます。たとえば、`urls.Route(r, "posts.show", &post)`は投稿のURL（`http://example.com/posts/42`）を返します。

`posts.show`にはパラメータが1つしかないので、パラメータ名を省略できます。明示的に名付けるには、`urls.Route(r, "posts.show", "post", &post)`または`web.RedirectRoute("posts.show", "post", &post)`を使います。

パラメータが複数あるルートでは、Laravelは各モデルを名前でそのパラメータに対応付けられます。たとえば、`urls.Route(r, "users.posts.show", &user, &post)`で`/users/{user}/posts/{post}`へリンクできます。複数のパラメータを明示的に名付ける方法は、ルーティングガイドの[名前付きルート](routing.md#named-routes)のセクションを確認してください。

ハンドラの中には特定のユーザーだけに対して実行すべきものもあります。たとえば投稿を作成するハンドラは、ログインしているときだけ到達可能であるべきです。ハンドラが実行される前にリクエストを確認するには、ハンドラのルートに[ミドルウェア](middleware.md#assigning-middleware-to-routes)を割り当てます。たとえば、`auth.Authenticate`はゲストをログインページへリダイレクトします。

```go
import "go.laravel.com/auth"

route.Post("/posts", posts.Store).Name("posts.store").Middleware(auth.Authenticate{})
```

多くのパッケージは同じハンドラ一式を持ちます: `Index`、`Create`、`Store`、`Show`、`Edit`、`Update`、`Destroy`で、モデルの一覧表示、作成、表示、変更、削除を行います。それぞれにルートを登録する代わりに、`route.Resource`でそれらを一度にすべて登録できます。詳しくは、ルーティングガイドの[リソースルート](routing.md#resource-routes)のセクションを確認してください。

<a name="reading-the-request"></a>
## リクエストの読み取り

すべてのハンドラは同じシグネチャ`func(r *web.Request) *web.Response`を持ち、`r`から必要なものを読み取ります。リクエストはGoの`*http.Request`を埋め込んでいるので、`r.Header`、`r.URL`、`r.PathValue`はすでに知っている標準のものです。リクエストはまた[コンテキスト](context.md)でもあるので、データベースクエリのように待機するものには`r`を渡します。そうすればクエリは[リクエストが終了するとき](context.md#when-a-request-ends)（たとえば訪問者がページを閉じたとき）に停止します。

ハンドラが最もよく行う呼び出しは次のとおりです。

| 呼び出し | 戻り値 |
| --- | --- |
| `model.FromRoute[models.Post](r)` | [ルートパラメータ](models.md#finding-a-model-from-a-route)が示すモデル、または`404`で応答するエラー。 |
| `r.User[models.User]()` | [ログイン中のユーザー](authentication.md#retrieving-the-logged-in-user)、またはゲストの場合はnil。 |
| `r.Validate[NewPost]()` | リクエストのボディ入力で、構造体へ[バリデーション](validation.md)されたもの。 |
| `r.Query[PostFilters]()` | リクエストの[クエリ文字列](requests.md#query-string-input)で、構造体へパースされたもの。 |
| `r.PathValue("post")` | [ルートパラメータ](routing.md#route-parameters)を文字列として返す。 |
| `r.Session()` | リクエストの[セッション](session.md)。`web`グループのルートで使います。 |
| `services.From(r)` | アプリケーションの[サービス](#handlers-with-dependencies)。 |

Laravelはハンドラが実行される前にリクエストのボディを読むので、ボディが不正な形式や大きすぎる場合はコードが見る前に失敗します。その後、ハンドラはユーザー、ルートのモデル、入力を任意の順序で何度でも読めます。たとえば、このハンドラは`auth.Authenticate`の後ろにあるルート上で、バリデーション済みのフォームからログイン中のユーザーのプロフィールを更新し、その後ユーザーを元のページへ送り返します。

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
	Name string `json:"name"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
	)
}

func Update(r *web.Request) *web.Response {
	user := r.User[models.User]()

	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Update(r, user, db.Values{"name": form.Name}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

リクエストは`*http.Request`を埋め込んでいるので、`r.FormValue`のような標準メソッドも呼び出せます。ただし、`r.FormValue`や自分で`r.Body`をデコードするより、`r.Validate`と上記の入力メソッドを優先してください。標準メソッドは空の値か、ハンドラがレスポンスに変えなければならないエラーを返すので、入力が無効なユーザーは何が問題だったかを目にすることがありません。`r.Validate`を使えば、フォームはリダイレクト後にエラーを受け取り、JSONクライアントはエラーをJSONとして受け取ります。

<a name="handlers-with-dependencies"></a>
## 依存関係のあるハンドラ

多くのハンドラは、決済プロバイダのクライアントや検索インデックスのように、リクエストより長く生きるものが必要です。これらがアプリケーションの[サービス](services.md)です。Laravelはアプリケーションの起動時に[設定](configuration.md#your-own-settings)からそれらを構築し、ハンドラは`services.From(r)`でそれらに到達します。たとえば、このハンドラは請求サービスのユーザーの請求書を一覧表示します。

```go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Index(r *web.Request) *web.Response {
	invoices, err := services.From(r).Billing.Invoices(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(invoices)
}
```

ミドルウェアも、受け取るリクエスト上で`services.From(r)`を呼び出します。ハンドラの下にある関数は`ctx context.Context`を受け取り、`services.From(ctx)`を呼び出すので、ジョブやコマンドからも動作します。パッケージのサービスは代わりにパッケージから取得します（たとえば`inspire.From(r)`）。詳しくは、パッケージガイドの[サービス](packages.md#services)のセクションを確認してください。

テストでは、1つのサービスを偽物に置き換えられます。たとえばカードを決済しない請求クライアントです。テストが構築する各アプリケーションは独自のサービスを持つので、後から戻す必要はありません。方法は、テストガイドの[依存関係の置き換え](testing.md#replacing-dependencies)のセクションを確認してください。

1つのリクエストに属する値（ログイン中のユーザーなど）はサービスではありません。代わりにリクエストのコンテキストが運びます。サブドメインが示すチームのように、ミドルウェアで独自の値を追加したい場合は、コンテキストガイドの[独自の値の追加](context.md#adding-values-of-your-own)のセクションを確認してください。

<a name="standard-handlers"></a>
## 標準ハンドラ

Goのエコシステムの多くは`net/http`向けに書かれており、多くのライブラリはPrometheusメトリクスエンドポイントやリバースプロキシのような`http.Handler`を提供します。アプリケーションからそれを提供するには、`route.Handle`でマウントします。ハンドラはそのパスのすべてのメソッドに応答します。

```go
import (
	"github.com/prometheus/client_golang/prometheus/promhttp"

	"go.laravel.com/config"
	"go.laravel.com/routing"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Handle("/metrics", promhttp.Handler())
}
```

ルートは引き続きミドルウェアを実行するので、標準ハンドラを`auth.Authenticate`の後ろに置けます。Laravelはリクエストのボディを読まずに残すので、標準ハンドラは自分でボディを読めます。

標準ハンドラを1つのメソッドにマウントするには、`http.ServeMux`と同様にパターンをメソッドで始めます。たとえば、決済プロバイダのライブラリがその`POST`リクエスト用の`webhook`ハンドラを提供することがあります。

```go
route.Handle("POST /webhooks/stripe", webhook)
```

標準ハンドラには`route.Post`ではなく`route.Handle`を使ってください。`route.Post`のルートはハンドラが実行される前にフォームのボディを読むからです。標準ミドルウェアも使いたい場合は、ミドルウェアガイドの[標準ミドルウェア](middleware.md#standard-middleware)のセクションを確認してください。

アプリケーション自体が`http.Handler`です。そうなので、`laravel.New`が返す値を独自の`http.Server`で提供でき、アプリケーションをより大きなプログラムの中にマウントできます。
