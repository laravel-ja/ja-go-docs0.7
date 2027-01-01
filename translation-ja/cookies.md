# クッキー

- [イントロダクション](#introduction)
- [クッキーの読み取り](#reading-cookies)
- [クッキーの送信](#sending-cookies)
    - [クッキーの属性](#cookie-attributes)
    - [クッキーの削除](#deleting-cookies)
- [クッキーと暗号化](#cookies-and-encryption)
    - [暗号化からクッキーを除外](#excluding-cookies-from-encryption)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

クッキーを使用すると、アプリケーションは訪問者のブラウザに小さなデータを保存し、後続のリクエストでそれを読み返せます。たとえば、訪問者が好むカラーテーマや、プロダクトツアーを閉じたかどうかなどです。受信したクッキーはリクエストから読み取り、送信するクッキーはハンドラが返すレスポンスに添付します。各クッキーは標準の`*http.Cookie`であり、`cookie`パッケージはほとんどのクッキーに必要な属性を備えたクッキーを作成します。

`web`ミドルウェアグループのルートはクッキーを自動的に暗号化および署名するため、訪問者はクッキーを読み取ったり改ざんしたりできません。`web`グループ外のルート（`routes/api.go`のルートなど）は、クッキーを暗号化せずに送信します。サーバに残しておくべきデータには、代わりに[セッション](session.md)を使用してください。

<a name="reading-cookies"></a>
## クッキーの読み取り

受信リクエストからクッキーを取得するには、リクエストの`Cookie`を呼び出します。`*http.Cookie`を返し、ブラウザがそのクッキーを送信しなかった場合は`http.ErrNoCookie`を返します。

```go
package settings

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	theme := "light"
	if c, err := r.Cookie("theme"); err == nil {
		theme = c.Value
	}

	return web.Text("Your theme is " + theme)
}
```

`web`ミドルウェアグループのルートでは、`c.Value`に自動的に復号された値が入ります。クライアントがクッキーの値を変更し、復号に失敗した場合、`r.Cookie`は`http.ErrNoCookie`を返します。リクエストが送信したすべてのクッキーを取得するには、`r.Cookies`を呼び出します。

<a name="sending-cookies"></a>
## クッキーの送信

送信するレスポンスにクッキーを添付するには、`WithCookie`を呼び出します。クッキーの名前、値、有効期間を[`time.Duration`](time.md#lengths-of-time)として`cookie.New`に渡します（`30*24*time.Hour`など）。

```go
package settings

import (
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	return web.Text("Saved").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

リダイレクト、ビュー、JSONを含め、すべてのレスポンスは`WithCookie`をサポートします。たとえば、設定を更新した後にリダイレクトするハンドラは、クッキーをリダイレクトに直接添付できます。

```go
func Update(r *web.Request) *web.Response {
	return web.Redirect("/settings").WithCookie(cookie.New("theme", "dark", 30*24*time.Hour))
}
```

クッキーを添付すると、同じ名前、パス、ドメインを持つレスポンス上の既存のクッキーは置き換えられます。[ミドルウェア](middleware.md#middleware-and-responses)も、`next`が返すレスポンスにクッキーを添付できます。

<a name="cookie-attributes"></a>
### クッキーの属性

訪問者がブラウザを閉じるまでクッキーを保持するには、`cookie.Session`で構築するか、`cookie.New`の有効期間に`0`を渡します。ブラウザが許可する限り長くクッキーを保持するには、`cookie.Forever`を使用します。各`cookie`関数は標準の`*http.Cookie`を返すため、フィールドを設定して他の属性をカスタマイズできます。

```go
package settings

import (
	"net/http"
	"time"

	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	embed := cookie.Session("embed", "1")
	embed.SameSite = http.SameSiteNoneMode
	embed.Secure = true

	return web.Text("Saved").
		WithCookie(cookie.New("theme", "dark", 30*24*time.Hour)).
		WithCookie(cookie.Forever("cookie_consent", "accepted")).
		WithCookie(embed)
}
```

| 関数またはフィールド | 属性 | 効果 |
| --- | --- | --- |
| `cookie.New(name, value, lifetime)` | `Max-Age` | クッキーをこの期間保持します。セッションクッキーにするには`0`を渡します。 |
| `cookie.Session(name, value)` | | 訪問者がブラウザを閉じるまでクッキーを保持します。 |
| `cookie.Forever(name, value)` | `Max-Age` | クッキーを400日間保持します（ブラウザが許可する最長）。 |
| `Expires` | `Expires` | 指定した時刻までクッキーを保持します（`date.EndOfDay(date.Now(r))`など）。 |
| `Path`, `Domain` | `Path`, `Domain` | ブラウザがクッキーを送信する範囲。 |
| `Secure` | `Secure` | クッキーをHTTPS経由でのみ送信します。 |
| `HttpOnly` | `HttpOnly` | クッキーをJavaScriptから隠します。スクリプトが読み取れるようにするには`false`に設定します。 |
| `SameSite` | `SameSite` | ブラウザが他のサイトからのリクエストにクッキーを送信するかどうか: `http.SameSiteLaxMode`、`http.SameSiteStrictMode`、`http.SameSiteNoneMode`。 |

自身で設定しない限り、クッキーは[セッション設定](session.md#configuration)の`Path`、`Domain`、`Secure`、`SameSite`のデフォルトを継承し、`cookie`関数は`HttpOnly`を有効にします。これらのデフォルトはほとんどのクッキーにとって安全なので、通常は有効期間を選ぶだけで済みます。

<a name="deleting-cookies"></a>
### クッキーの削除

ブラウザからクッキーを削除するには、レスポンスの`WithoutCookie`を呼び出します。Laravelは代わりに期限切れのクッキーを送信するため、ブラウザがそれを削除します。

```go
func Dismiss(r *web.Request) *web.Response {
	return web.Text("Dismissed").WithoutCookie("tour")
}
```

クッキーが当初カスタムのパスやドメインで設定された場合、削除用クッキーが同じパスとドメインを指定しているときにのみ、ブラウザはそれを削除します。その場合は、`cookie.Forget`で削除用クッキーを構築し、それらのフィールドを設定して、`WithCookie`で添付します。

```go
tour := cookie.Forget("tour")
tour.Path = "/admin"

return web.Text("Dismissed").WithCookie(tour)
```

<a name="cookies-and-encryption"></a>
## クッキーと暗号化

`EncryptCookies`ミドルウェアは`web`[ミドルウェアグループ](middleware.md#middleware-groups)で最初に実行され、アプリケーションの[暗号化キー](encryption.md#configuration)を使用して送信するすべてのクッキーを暗号化します。ブラウザが後続のリクエストでそれらのクッキーを送り返すと、`EncryptCookies`はハンドラが実行される前にそれらを復号します。訪問者が改ざんしたためにクッキーの復号に失敗した場合、`EncryptCookies`はそれを破棄し、`r.Cookie`はブラウザが送信しなかったかのように`http.ErrNoCookie`を返します。

> [!WARNING]
> `EncryptCookies`は、自身を通って戻るレスポンス上のクッキーのみを暗号化します。グローバルミドルウェアなど、`web`グループ外で実行されるミドルウェアは、クッキーを暗号化せずに送信します。

<a name="excluding-cookies-from-encryption"></a>
### 暗号化からクッキーを除外

ページが描画される前に訪問者のカラーテーマを適用するスクリプトなど、JavaScriptや別のアプリケーションがクッキーを読み取る必要がある場合があります。特定のクッキーを暗号化から除外するには、`bootstrap/app.go`の[`Middleware`オプション](middleware.md#customizing-the-defaults)で`EncryptCookies`を置き換えます。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.EncryptCookies{Except: []string{"theme"}})
},
```

ブラウザのJavaScriptがそのクッキーを読み取れるようにするには、クッキーを構築するときに`HttpOnly`フィールドもクリアします。

```go
theme := cookie.Forever("theme", "dark")
theme.HttpOnly = false

return web.Text("Saved").WithCookie(theme)
```

> [!WARNING]
> 機密データを含まないクッキーのみを除外してください。訪問者は暗号化されていないクッキーを読み取り、変更できるため、常にその値を信頼できない入力として扱ってください。

<a name="testing"></a>
## テスト

テストでは、クライアントの`WithCookie`で受信クッキーを送信し、`AssertCookie`と`AssertCookieExpired`で送信クッキーをアサートします。どちらもプレーンな値で動作するため、クッキーを自分で暗号化・復号する必要はありません。

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheThemeCanBeChanged(t *testing.T) {
	client := tests.New(t)

	client.WithCookie("theme", "dark").Get("/").AssertSee("Your theme is dark")

	client.Post("/theme", nil).AssertCookie("theme", "dark")

	client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
}
```

テストクライアントがレスポンスから次のリクエストへクッキーを引き継ぐ方法の詳細は、テストガイドの[クッキーとセッション](testing.md#cookies-and-sessions)のセクションを参照してください。
