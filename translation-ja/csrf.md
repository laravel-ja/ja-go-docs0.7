# CSRF保護

- [イントロダクション](#introduction)
- [Laravelによるアプリケーションの保護](#how-laravel-protects-your-application)
- [トークンの送信](#sending-the-token)
    - [フォーム](#forms)
    - [JavaScriptとInertia](#javascript-and-inertia)
- [保護からのURIの除外](#excluding-uris-from-protection)
- [サブドメインからのリクエストの受け入れ](#accepting-requests-from-subdomains)

<a name="introduction"></a>
## イントロダクション

クロスサイトリクエストフォージェリ（CSRF）は、別のWebサイトが、ログイン済みのユーザーのブラウザにあなたのアプリケーションへリクエストを送信させる攻撃です。たとえば、あなたのアプリケーションに、ユーザーのメールアドレスを変更する`POST`リクエストを受け付ける`/user/email`ルートがあるとします。保護がなければ、悪意のあるサイトは攻撃者自身のメールアドレスをそのルートへPOSTするフォームを含め、ページが読み込まれるとすぐに送信できます。

```html
<form action="https://your-application.com/user/email" method="POST">
	<input type="email" name="email" value="malicious-email@example.com">
</form>

<script>
	document.forms[0].submit();
</script>
```

ユーザーのブラウザは、リクエストと一緒にセッションクッキーを送信します。そのため、攻撃者があなたのユーザーの1人をそのページへ誘導すると、あなたのアプリケーションはユーザーのメールアドレスを攻撃者のものに変更してしまいます。

Laravelはデフォルトでこれらのリクエストからアプリケーションを保護します。`web`[ミドルウェアグループ](middleware.md#middleware-groups)には、`GET`、`HEAD`、`OPTIONS`リクエストを除くすべてのリクエストをチェックするミドルウェアが含まれています。これら3つのメソッドは決してチェックされないため、それらに応答するルートがデータを変更しないようにしてください。

<a name="how-laravel-protects-your-application"></a>
## Laravelによるアプリケーションの保護

`web`グループの`ValidateCSRFToken`ミドルウェアは、各リクエストを2つのステップでチェックします。

1. ブラウザの`Sec-Fetch-Site`ヘッダがリクエストをあなたのアプリケーション自身のオリジンからのものだと示している場合、ミドルウェアはリクエストを通します。最近のブラウザはHTTPSでこのヘッダを送信するため、このステップはあなた自身のページからのほぼすべてのリクエストをカバーします。
2. そうでない場合、リクエストはユーザーの[セッション](session.md)に保存されたCSRFトークンを含んでいなければなりません。トークンが欠落しているか一致しない場合、ミドルウェアは`X-CSRF-Error: token-mismatch`ヘッダを付けた`403`レスポンスでリクエストを拒否します。

別のサイトはあなたのユーザーのトークンを読み取れないため、そのトークンを含むリクエストを偽造できません。Laravelはまた、ユーザーがログインまたはログアウトするたびにトークンを変更します。

アプリケーションが[Inertia](inertia.md)を使用している場合、ユーザーに`403`ページを表示する代わりに、メッセージ付きでユーザーをフォームへ戻すこともできます。詳しくは、Inertiaガイドの[期限切れページ](inertia.md#expired-pages)のセクションを参照してください。

<a name="sending-the-token"></a>
## トークンの送信

あなた自身のページからのほとんどのリクエストは`Sec-Fetch-Site`チェックを通過するため、`ValidateCSRFToken`がそれらのCSRFトークンを調べる必要はありません。ただし、古いブラウザは`Sec-Fetch-Site`ヘッダを送信せず、どのブラウザも平文のHTTPでは送信しないため、それらのリクエストは代わりにトークンを含める必要があります。すべてのリクエストが確実に機能するように、すべてのフォームとJavaScriptリクエストからCSRFトークンを送信してください。

<a name="forms"></a>
### フォーム

HTMLフォームは隠し`_token`フィールドでトークンを送信します。フィールドを自分で書く必要はありません。[ビュー](templates.md#forms-and-csrf)でフォーム内で`csrfField`を呼び出すと、Laravelが現在のトークンを持つ隠しフィールドをレンダします。

```html
<form method="POST" action="/profile">
    {{csrfField}}

    <!-- Renders <input type="hidden" name="_token" value="..."> -->
</form>
```

<a name="javascript-and-inertia"></a>
### JavaScriptとInertia

`web`グループの`ValidateCSRFToken`ミドルウェアは、CSRFトークンを`XSRF-TOKEN`クッキーに入れます。Axiosと[Inertia](inertia.md)はそのクッキーを読み取り、その値を`X-XSRF-TOKEN`ヘッダで自動的に送り返します。

ブラウザに組み込まれている`fetch`のような一部のクライアントは、そのクッキーを読み取りません。それらには代わりに`X-CSRF-TOKEN`ヘッダでトークンを送信してください。まず、レイアウトビューで`csrfToken`を使ってトークンを`<meta>`タグにレンダします。

```html
<meta name="csrf-token" content="{{csrfToken}}">
```

次に、トークンはユーザーがログインすると変更されるため、ページの読み込み時に一度だけ読み取るのではなく、リクエストを送信するたびにタグを読み取ってください。

```js
fetch("/messages", {
	method: "POST",
	headers: {
		"Content-Type": "application/json",
		"X-CSRF-TOKEN": document.querySelector('meta[name="csrf-token"]').content,
	},
	body: JSON.stringify({ body: "Hello!" }),
});
```

<a name="excluding-uris-from-protection"></a>
## 保護からのURIの除外

CSRF保護からいくつかのURIを除外する必要がある場合があります。たとえば、Stripeで決済を処理してそのWebhookを使用している場合、Stripeのサーバはアプリケーションへ直接POSTし、StripeはあなたのユーザーのCSRFトークンを知る方法がありません。該当する場合は、代わりにプロバイダが送信する署名でそれらのリクエストを検証してください。

Webhookがセッションを必要とすることはほとんどないため、通常は`routes/api.go`が最適な場所です。Laravelは、[フロントエンドでセッションを有効にする](api-authentication.md#single-page-apps)場合でも、ステートレスなAPIリクエストのCSRFチェックをスキップします。Webhookを`routes/web.go`に残したい場合は、代わりに`ValidateCSRFToken`から除外できます。

すべてのWebhookルートなど、複数のURIを一度に除外するには、`bootstrap/app.go`の`ValidateCSRFToken`ミドルウェアを、スキップするURIを列挙したものに置き換えます。`*`はURIの任意の部分に一致するため、`stripe/*`は`/stripe/webhook`、`/stripe/refunds`、および`/stripe`の下のその他すべてのURIを除外します。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"stripe/*", "webhooks/*"}})
},
```

1つのルートを除外するには、代わりにルートファイル内のルート定義に`Without`をチェーンさせることもできます。これにより、除外を適用先のルートのそばに置けます。

```go
import "go.laravel.com/middleware"

route.Post("/stripe/webhook", webhooks.Stripe).Without(middleware.ValidateCSRFToken{})
```

<a name="accepting-requests-from-subdomains"></a>
## サブドメインからのリクエストの受け入れ

アプリケーションによっては、相互にPOSTする複数のサブドメインにまたがるものがあります。たとえば、`dashboard.example.com`のページが`example.com`へフォームをPOSTする場合があります。ブラウザはそのリクエストを、同じオリジンではなく同じサイトからのものとしてマークするため、`ValidateCSRFToken`はCSRFトークンをチェックします。他のサブドメインからのリクエストをトークンなしで通すには、`bootstrap/app.go`のミドルウェアを`AllowSameSite`を設定するものに置き換えます。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{AllowSameSite: true})
},
```
