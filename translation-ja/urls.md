# URL生成

- [イントロダクション](#introduction)
- [設定](#configuration)
- [ルートのURL](#urls-for-routes)
    - [ルートパラメータ](#route-parameters)
    - [ドメインパラメータ](#domain-parameters)
    - [モデルと独自の型](#models-and-your-own-types)
- [パスのURL](#urls-for-paths)
    - [パッケージのアセット](#package-assets)
- [現在のURL](#the-current-url)
- [署名付きURL](#signed-urls)
    - [署名付きルートリクエストの検証](#validating-signed-route-requests)
    - [無効な署名付きルートへの応答](#responding-to-invalid-signed-routes)

<a name="introduction"></a>
## イントロダクション

`urls`パッケージは、アプリケーションのルートやパスへの絶対URLを生成する関数を提供します。たとえば、投稿のコメントへリンクするAPIレスポンスを組み立てる場合や、配信停止リンクを含むメールを顧客に送る場合、`urls`は適切なスキームとホストを使って完全なURLを構築します。

ルートパラメータやクエリパラメータの改ざんを防ぐ署名付きURLや、一定時間が経過すると自動的に期限切れになる署名付きURLも生成できます。

<a name="configuration"></a>
## 設定

`urls`パッケージのすべての関数は、最初の引数に`context.Context`を受け取ります。これはLaravelにURLがどこで構築されているかを伝えます。HTTPリクエスト中は`r`を渡します。生成されるURLは、リクエストが受け取ったスキームとホストを使用します。リクエストの外（たとえば[キューに入ったジョブ](queues.md)や[コンソールコマンド](console.md)）では、Laravelがジョブやコマンドに渡した`ctx`を渡します。するとLaravelは代わりに`APP_URL`環境変数を使用します。バックグラウンドジョブから送信されるリンクが`http://localhost`を指さないように、本番環境では`APP_URL`をアプリケーションの公開URLに設定してください。

```ini
APP_URL=https://example.com
```

<a name="urls-for-routes"></a>
## ルートのURL

`urls.Route`にルート名を渡すことで、アプリケーションの任意の[名前付きルート](routing.md#named-routes)へのURLを生成できます。リンクはパスを繰り返すのではなくルートを名前で指すため、後でルートのパスを変更しても、生成されるすべてのURLが自動的に更新されます。

たとえば、`route.Get("/users/{user}", users.Show).Name("users.show")`として登録されたルートがある場合、ハンドラはユーザー`1`のURLを次のように生成できます。

```go
package users

import (
	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	link, err := urls.Route(r, "users.show", 1) // "http://example.com/users/1"
	if err != nil {
		return web.Fail(err)
	}

	return web.Created(map[string]string{"url": link})
}
```

`urls.Route`は、その名前のルートが存在しないか、必須パラメータが欠けている場合にエラーを返します。エラーを`web.Fail`に渡すと、Laravelは`500`で応答し、[エラーを報告](errors.md)します。

テンプレートでは、代わりにルートの名前とパラメータを`route`に渡します（`{{route "users.show" "user" .ID}}`）。ビューでのリンク生成について詳しくは、テンプレートガイドの[URL](templates.md#urls)の節を参照してください。ハンドラからユーザーをルートへリダイレクトしたい場合は、[`web.RedirectRoute`](responses.md#redirecting-to-routes)を返します。これは同じパラメータを受け取ります。

<a name="route-parameters"></a>
### ルートパラメータ

パラメータが1つのルートでは、値を単独で渡すか、名前と値の両方を渡します。複数のIDを渡すには、各パラメータの名前とそれに続けて値を指定します。余分な名前はクエリ文字列のパラメータになります。

```go
urls.Route(r, "home")                                   // "http://example.com"
urls.Route(r, "users.show", 1)                          // "http://example.com/users/1"
urls.Route(r, "users.show", "user", 1)                  // "http://example.com/users/1"
urls.Route(r, "comments.show", "post", 1, "comment", 2) // "http://example.com/posts/1/comments/2"

// "http://example.com/users?page=2"
urls.Route(r, "users.index", "page", 2)

// "http://example.com/users/1?tab=posts"
urls.Route(r, "users.show", "user", 1, "tab", "posts")
```

モデルをすでに持っている場合は、それらを直接渡せます。たとえば`/posts/{post}/comments/{comment}`へのリンクを作るには、`Post`と`Comment`を渡します。Laravelは各モデル型のスネークケースの名前をドメインまたはパスのパラメータに照合するため、モデルはどちらの順序で渡してもかまいません。

```go
link, err := urls.Route(r, "comments.show", &post, &comment)
```

2つのモデルが同じパラメータに一致する場合や、どのパラメータにも一致しないモデルがある場合、`urls.Route`はエラーを返します。パラメータは常に明示的に命名できます。ペアで渡すか、単一の`urls.Params`マップで渡します。

```go
link, err := urls.Route(r, "comments.show", "post", &post, "comment", &comment)

link, err = urls.Route(r, "comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

マップは、リンクを組み立てながらどのパラメータを含めるかを決める場合にも便利です。たとえば、ユーザーが検索フィルタを入力した場合にだけそれを保持したいことがあります。

```go
params := urls.Params{"page": 2}
if filters.Search != "" {
	params["search"] = filters.Search
}

link, err := urls.Route(r, "users.index", params)
```

末尾の[省略可能なパラメータ](routing.md#optional-parameters)を省略するには、それらを渡さないか、空文字列を渡します。`r.PathValue`はリクエストが省略したパラメータに対して`""`を返すため、ハンドラが受け取った値をそのまま`urls.Route`に転送できます。`/archive/{year?}/{month?}`のルートの場合。

```go
urls.Route(r, "archive")                            // "http://example.com/archive"
urls.Route(r, "archive", "year", 2026, "month", 10) // "http://example.com/archive/2026/10"

// /archive/2026へのリクエストの場合: "http://example.com/archive/2026"
urls.Route(r, "archive", "year", r.PathValue("year"), "month", r.PathValue("month"))
```

<a name="domain-parameters"></a>
### ドメインパラメータ

ルートが[ドメイングループ](routing.md#domain-routing)の中で定義されている場合、`urls.Route`はそのドメインからURLのホストを組み立てます。ドメインパラメータはパスパラメータと一緒に渡します。Laravelがそれらを現在のリクエストから取得することはありません。

たとえば、`users.show`という名前のルートが`{account}.example.com`グループ内の`/users/{user}`にある場合。

```go
// "http://acme.example.com/users/42"
urls.Route(r, "users.show", "account", "acme", "user", 42)
```

<a name="models-and-your-own-types"></a>
### モデルと独自の型

リンクは[モデル](models.md)に対して生成することが多いため、モデル自体またはそのポインタをルートパラメータとして渡せます。Laravelは、モデルのID、モデルの[`RouteKeyName`メソッド](models.md#finding-a-model-from-a-route)が返すカラム、またはルートのプレースホルダで指定されたカラム（`{post:slug}`に対する`slug`など）でパラメータを埋めます。

たとえば、このAPIハンドラは投稿とそのコメントへのURLを返します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	// "http://example.com/posts/42/comments"
	comments, err := urls.Route(r, "posts.comments.index", &post)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":        post.Title,
		"comments_url": comments,
	})
}
```

文字列、整数、UUIDはすべて、設定なしでそのままルートパラメータとして使えます。Laravelはそれぞれの値を`fmt.Sprint`と同じようにフォーマットするからです。独自の型（カテゴリの列挙型など）を渡したい場合は、URLに含めるべきテキストを返す`String`メソッドをその型に実装してください。

```go
type Category int

const (
	Engineering Category = iota
	Design
	Product
)

func (c Category) String() string {
	return [...]string{"engineering", "design", "product"}[c]
}

// "http://example.com/articles/engineering"
link, err := urls.Route(r, "articles.category", Engineering)
```

<a name="urls-for-paths"></a>
## パスのURL

名前付きルートを持たないパス（`public`ディレクトリ内の静的ファイルなど）の絶対URLが必要になることがあります。パスを`urls.To`に渡すと、Laravelがアプリケーションのスキームとホストを先頭に付けます。`https://laravel.com`のような完全なURLを渡した場合、`urls.To`はそれを変更せずに返します。

```go
import "go.laravel.com/urls"

link := urls.To(r, "/about") // "http://example.com/about"
```

<a name="package-assets"></a>
### パッケージのアセット

[パッケージ](packages.md#assets)は独自のCSS、JavaScript、画像を配信できます。それらのファイルのURLを生成するには、パッケージのアセット名前空間とファイルのパスを指定して`view.VendorAsset`を呼び出します。Laravelはファイルのハッシュをクエリ文字列に追加するので、ブラウザはファイルが変更されるたびに新しいコピーを自動的に取得します。

```go
// "http://example.com/vendor/inspire/inspire.css?id=34b6aba934cd2bfe"
link := view.VendorAsset(r, "inspire", "inspire.css")
```

<a name="the-current-url"></a>
## 現在のURL

ハンドラで受信リクエストのURLを読み取るには、`r.FullURL`を呼び出すか、`r.URL.Path`からパスを読み取ります。ユーザーが最後に訪れたページを読み取るには、[セッション](session.md)の`PreviousURL`を呼び出します。ユーザーがまだ他のページを訪れていない場合は`""`を返します。

```go
func Show(r *web.Request) *web.Response {
	current := r.FullURL()                // "http://example.com/users?page=2"
	path := r.URL.Path                    // "/users"
	previous := r.Session().PreviousURL() // "http://example.com/dashboard"

	// …
}
```

クエリパラメータを追加したり削除したりした現在のページへのリンクを組み立てる方法について詳しくは、リクエストガイドの[リクエストのパス、ホスト、メソッド](requests.md#request-path-host-and-method)の節を参照してください。

<a name="signed-urls"></a>
## 署名付きURL

ニュースレターの配信停止リンクのように、ユーザーにログインを求めずにユーザーの代わりに動作するリンクがあります。ルートは誰でもアクセスできるため、URL内のユーザーIDやその他のパラメータが改ざんされていないことを検証する必要があります。署名付きURLは暗号学的な`signature`ハッシュをクエリ文字列に追加するので、URLのいずれかの部分が変更されたことをLaravelが検出できます。

ルートへの署名付きURLを作成するには、`urls.SignedRoute`を呼び出します。これは`urls.Route`と同じパラメータを受け取ります。

```go
import "go.laravel.com/urls"

// "http://example.com/unsubscribe/1?signature=…"
link, err := urls.SignedRoute(r, "unsubscribe", 1)
```

リンクを一定時間後に期限切れにしたい場合（一時的な請求書のダウンロードなど）は、リンクが有効である期間を指定して`urls.TemporarySignedRoute`を使用します。代わりに特定の時刻に動作を停止させたい場合（たとえば、請求書の支払期限に期限切れになる支払いリンク）は、その時刻を指定して`urls.TemporarySignedRouteUntil`を使用します。

```go
import "time"

download, err := urls.TemporarySignedRoute(r, "invoices.download", 30*time.Minute, 42)

payment, err := urls.TemporarySignedRouteUntil(r, "invoices.pay", invoice.DueAt, &invoice)
```

Laravelはアプリケーションの`APP_KEY`を使ってURLに署名するため、`APP_KEY`が設定されていない場合は署名に失敗します。署名付きURLは`signature`と`expires`のクエリパラメータも予約しているので、独自のルートパラメータやクエリパラメータにはそれらの名前を使わないでください。

<a name="validating-signed-route-requests"></a>
### 署名付きルートリクエストの検証

有効な署名のないリクエストを拒否するには、`routes/web.go`でそのルートに`ValidateSignature`[ミドルウェア](middleware.md#assigning-middleware-to-routes)を割り当てます。署名が欠けている、無効、または期限切れの場合は`403`で応答します。

```go
import "go.laravel.com/middleware"

route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{})
```

ハンドラ内で署名を自分で検証したい場合は、`r.HasValidSignature`を呼び出します。

```go
func Unsubscribe(r *web.Request) *web.Response {
	if !r.HasValidSignature() {
		return web.Abort(http.StatusForbidden)
	}

	// ユーザーの配信登録を解除する

	return web.Redirect("/")
}
```

> [!WARNING]
> 署名が対象とするのはURLであり、リクエストボディではありません。署名された値は、ルートパラメータからは`r.PathValue`で、クエリ文字列からは`r.Query`で読み取ってください。`r.Validate`や`r.Bind`からは決して読み取らないでください。

一部のメールプロバイダは、送信するメール内のリンクに`utm_source`のような追跡パラメータを自動的に追加するため、署名が無効になります。単一のルートで特定のクエリパラメータを許可するには、それらを`ValidateSignature`の`Ignore`フィールドに列挙します。

```go
route.Get("/unsubscribe/{user}", newsletter.Unsubscribe).
	Name("unsubscribe").
	Middleware(middleware.ValidateSignature{Ignore: []string{"utm_source", "utm_campaign"}})
```

アプリケーション全体のすべての署名付きURLで追跡パラメータを無視するには、代わりに`APP_SIGNED_URL_IGNORE`環境変数にそれらを列挙します。`r.HasValidSignature`もこれらのパラメータを無視します。

```ini
APP_SIGNED_URL_IGNORE=utm_source,utm_campaign,fbclid
```

無視されたパラメータは署名の対象にならないため、誰でも変更できます。したがって、それらの値は決して信頼しないでください。

アプリケーションがTLSを終端するロードバランサの背後で実行されている場合は、[ロードバランサを信頼](middleware.md#trusting-proxies)してください。そうしないと、すべてのリクエストが`http`で到着したように見え、`https`用に署名されたURLは署名検証に失敗します。

<a name="responding-to-invalid-signed-routes"></a>
### 無効な署名付きルートへの応答

期限切れまたは変更された署名付きリンクを誰かが開くと、Laravelは"This link has expired"または"Invalid signature"と表示する`403`エラーページで応答します。`ValidateSignature`ミドルウェアが失敗するエラーは、期限が切れた一時リンクの場合は`urls.ErrExpired`を、署名が欠けているか無効な場合は`urls.ErrInvalidSignature`をラップするため、`errors.Is`で両者を区別できます。

独自のレスポンスをレンダリングするには（たとえば、リンクが期限切れになったときに新しいリンクの送信を提案する場合）、`bootstrap`パッケージに[`Render`関数](errors.md#rendering-errors)を書き、`bootstrap/app.go`の`Errors`オプションで`Render`として設定します。

```go
package bootstrap

import (
	"errors"
	"net/http"

	"go.laravel.com/urls"
	"go.laravel.com/web"
)

func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, urls.ErrExpired) {
		return web.Text("This link has expired. Please request a new one.").
			WithStatus(http.StatusForbidden)
	}

	return nil
}
```

`nil`を返すと、それ以外のすべてのエラーはLaravelに任されます。
