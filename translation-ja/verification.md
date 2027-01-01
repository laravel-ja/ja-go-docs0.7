# メール検証

- [イントロダクション](#introduction)
- [検証のセットアップ](#setting-up-verification)
- [検証リンクの送信](#sending-verification-links)
- [メールの検証](#verifying-the-email)
- [検証済みメールの必須化](#requiring-a-verified-email)
- [ユーザーのメールアドレスの変更](#changing-the-email)
- [検証メールのカスタマイズ](#customizing-the-verification-email)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

多くのWebアプリケーションは、ユーザーが機密性の高い機能を使ったりトランザクションメールを受け取ったりする前に、メールアドレスを確認することを求めています。たとえばストアでは、新規ユーザーがすぐに閲覧できるようにしつつ、支払いができるのはアドレスを検証してからにすることができます。Laravelはユーザーに署名付きの検証リンクをメールで送信し、ユーザーがリンクを開いたときにそれを検証し、選んだルートから未検証のユーザーを締め出します。一方で、ルートとページはアプリケーションが管理します。

はじめる前に、ユーザーがログインできるよう[認証](authentication.md)を設定してください。

<a name="setting-up-verification"></a>
## 検証のセットアップ

メール検証を有効にするには、[`auth.Authenticatable`](authentication.md#your-user-type)に加えて`auth.MustVerifyEmail`を`User`モデルに実装します。`HasVerifiedEmail`はユーザーがアドレスを検証済みかどうかを報告し、`EmailForVerification`は検証するアドレスを返します。

新しいアプリケーションでは、`models/user.go`の`User`に`Email`と`EmailVerifiedAt`フィールドがすでに含まれており、`users`マイグレーションでNULL許容の`email_verified_at`カラムを作成します。アプリケーションにこれらのメソッドがない場合は、両方とも`models/user.go`に追加してください。

```go
package models

import "time"

type User struct {
	ID              int64      `json:"id"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	// …
}

func (u User) HasVerifiedEmail() bool {
	return u.EmailVerifiedAt != nil
}

func (u User) EmailForVerification() string {
	return u.Email
}
```

Laravelは[メール](mail.md)システムで、`User`モデルの`MailAddress`メソッドが返すアドレスへ検証リンクを送信します。メールガイドの[受信者](mail.md#recipients)の節に書かれているとおり、このメソッドを`models/user.go`の`User`モデルに追加してください。

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

メール検証には、`routes/web.go`で`Authenticate`の背後に3つのルートが必要です。ユーザーに受信箱を確認するよう求める通知ページ、新しい検証メールを送信するルート、ユーザーがクリックしたリンクを処理するルートです。再送信ルートと検証ルートはスロットルして、1人のユーザーが受信箱をあふれさせたり、誰かがリンクを推測したりできないようにします。各スロットルに独自の[バケット](rate-limiting.md#throttling-routes)を与えると、新しいリンクを6回要求したユーザーでも最新のリンクを開けるようになります。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/verification"
)

route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/email/verify", verification.Notice).Name("verification.notice")

	route.Post("/email/verification-notification", verification.Resend).
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-resend"))

	route.Get("/email/verify/{id}/{hash}", verification.Verify).Name("verification.verify").
		Middleware(middleware.ThrottlePerMinute(6).WithBucket("verification-verify"))
})
```

Laravelは通知ページと検証ルートを[名前](authentication.md#naming-pages)で見つけるため、それぞれ`verification.notice`と`verification.verify`と名付けてください。各検証リンクはユーザーのIDとメールアドレスのハッシュを`{id}`と`{hash}`パラメータに含んでいるため、`verification.verify`ルートは両方を必要とします。どちらかが欠けていると、アプリケーションは起動を拒否し、欠けているパラメータを報告します。

<a name="sending-verification-links"></a>
## 検証リンクの送信

ユーザーがサインアップしたらすぐに、新しいユーザーを`auth.SendVerificationLink`に渡して最初のリンクを送信します。このサインアップハンドラは、ユーザーを作成し、ログインさせ、リンクを送信します。

```go
package registrations

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	if err := auth.Login(r, &user, false); err != nil {
		return web.Fail(err)
	}

	if err := auth.SendVerificationLink(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

`SendVerificationLink`は、60分間有効な署名付きリンクを含む`auth.VerificationEmail`を[キューに投入](mail.md#queueing-mail)するので、リクエストはメールプロバイダを待たず、ワーカがリンクを送信します。ユーザーのメールがすでに検証済みの場合、何も行いません。

メールが見失われ、リンクは期限切れになるため、通知ページには新しいリンクを要求するフォームがあり、そこから`Resend`ハンドラへPOSTします。どちらのハンドラも、別のタブで検証した場合など、すでにメールを検証済みのユーザーを、本来求めていたページへ送ります。

```go
package verification

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Notice(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	return inertia.Render("auth/VerifyEmail", inertia.Props{"email": user.Email})
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

Inertiaページはフラッシュメッセージを`flash`フィールドで受け取るため、`Resend`はリダイレクトする前に[`inertia.Flash`](inertia.md#flash-data)でステータスをフラッシュします。

<a name="verifying-the-email"></a>
## メールの検証

ユーザーがリンクを開くと、`verification.verify`ルートのハンドラが実行されます。そこで`auth.VerifyEmail`を呼び出します。

```go
func Verify(r *web.Request) *web.Response {
	if _, err := auth.VerifyEmail[models.User](r); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

`VerifyEmail`は、リンクが改変も期限切れもしていないこと、およびLaravelがそのリンクをログイン中のユーザーの現在のアドレスへ送ったことを検証します。続いてユーザーの`email_verified_at`を現在時刻に設定し、そのユーザーを返します。同じリンクを2回開いたユーザーも同じ結果を得ます。

`VerifyEmail`は、次の3つのケースで無効なリクエストを拒否します。

- ゲストはまずログインページへ移動し、ログインすると[`RedirectIntended`](authentication.md#attempting-a-login)がそのゲストをリンクへ戻します。
- 期限切れのリンクや誰かが改変したリンクには、[`urls.ErrExpired`または`urls.ErrInvalidSignature`](urls.md#responding-to-invalid-signed-routes)をラップする`403`が返されます。
- Laravelが別のユーザーに送ったリンク、またはユーザーがすでに持たないアドレスへ送ったリンクには、`auth.ErrInvalidVerificationLink`が返されます。これは「This verification link is invalid.」と書かれた`403`です。

期限切れまたは無効なリンクに対して`403`エラーページを表示する代わりに、ハンドラ内で`errors.Is`を使ってエラーを確認し、ステータスメッセージを添えてユーザーを通知ページへ戻すこともできます。

```go
import (
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/urls"
	"go.laravel.com/web"

	"app/models"
)

func Verify(r *web.Request) *web.Response {
	_, err := auth.VerifyEmail[models.User](r)
	switch {
	case errors.Is(err, urls.ErrExpired), errors.Is(err, urls.ErrInvalidSignature),
		errors.Is(err, auth.ErrInvalidVerificationLink):
		inertia.Flash(
			r,
			"status",
			"That verification link has expired or is invalid. Please request a new one.",
		)

		return web.RedirectRoute("verification.notice")
	case err != nil:
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your email is verified.")

	return auth.RedirectIntended("/dashboard")
}
```

[エラーを自分でレンダリング](errors.md#rendering-errors)して、すべてのルートでこれらのエラーを処理することもできます。

<a name="requiring-a-verified-email"></a>
## 検証済みメールの必須化

請求などの一部のページは、ユーザーがメールを検証するまで待つべきです。`auth.RequireVerifiedEmail`ミドルウェアは、検証済みのユーザーだけを通します。ログイン中のユーザーを必要とするため、`Authenticate`の後に置いてください。

```go
route.Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{}).Group(func(route *routing.Router) {
	route.Get("/billing", billing.Show)
})
```

`RequireVerifiedEmail`は未検証のユーザーを`verification.notice`ページへリダイレクトします。ユーザーがリンクを開くと、`Verify`ハンドラの`RedirectIntended`が、そのユーザーが最初に要求したページへ戻します。JSONを期待するリクエストには、代わりに`403`が返されます。

自分のコードでユーザーがメールを検証済みかどうかを確認するには、`HasVerifiedEmail`を呼び出します。

```go
if !user.HasVerifiedEmail() {
	// …
}
```

<a name="changing-the-email"></a>
## ユーザーのメールアドレスの変更

ユーザーがメールアドレスを変更するたびに、同じ更新で`email_verified_at`をクリアし、新しいアドレスへ新しい検証リンクを送信します。

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email" transform:"lowercase"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(r.User[models.User]()),
		),
	), nil
}

func UpdateEmailAddress(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateEmail]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"email":             form.Email,
		"email_verified_at": nil,
	}); err != nil {
		return web.Fail(err)
	}

	if err := auth.SendVerificationLink(r, user); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`model.Update`はユーザーの`Email`と`EmailVerifiedAt`フィールドも設定するため、`SendVerificationLink`は未検証のユーザーを見て、新しいアドレスへリンクを送信します。以前のアドレスへ送られたリンクは、各リンクがユーザーの現在のメールアドレスに対してハッシュ化されているため、即座に無効になります。

<a name="customizing-the-verification-email"></a>
## 検証メールのカスタマイズ

デフォルトでは、Laravelは`auth.VerificationEmail` Mailableで検証リンクを送信します。これは件名「Verify your email address」を使用し、Laravelの[メールコンポーネント](mail.md#mail-components)でレンダリングされます。

独自のMailableを書かずにメールの文言を変えたいとき、たとえば検証で何がアンロックされるかを説明する一文を加えたいときは、`vendor:publish`でLaravelの`auth::verify-email`ビューをアプリケーションへコピーします。

```shell
laravel vendor:publish auth verify-email
```

このコマンドは`resources/views/vendor/auth/verify-email.html`を書き出します。そのファイルをブランドに合わせて編集すれば、Laravelは検証メールを送るたびにそのコピーをレンダリングします。ビューは、署名付きリンクを`.URL`として、リンクが有効な分数を`.Minutes`として受け取ります。

```html
{{template "mail::layout" .}}

{{define "content"}}
<h1>Welcome to {{config.App.Name}}!</h1>
<p>Confirm your email address to start your free trial.</p>
{{template "mail::button" (dict "Label" "Confirm my email" "URL" .URL)}}
<p>This link expires in {{.Minutes}} minutes.</p>
{{end}}
```

別の件名のものなど、独自の[Mailable](mail.md#writing-mailables)を送信するには、`SendVerificationLink`を呼ぶ箇所で`auth.SendVerificationLinkWith`を呼び出します。これはユーザーとその署名付きリンクを受け取る関数を引数に取ります。この`VerifyYourEmail` Mailableはユーザーを名前で挨拶し、`resources/views/mails/verify-your-email.html`をレンダリングします。

```go
import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/mail"
	"go.laravel.com/web"

	"app/models"
)

type VerifyYourEmail struct {
	Name string
	URL  string
}

func (m VerifyYourEmail) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: "Confirm your email address",
		View:    "mails.verify-your-email",
		Data:    m,
	}
}

func Resend(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.HasVerifiedEmail() {
		return auth.RedirectIntended("/dashboard")
	}

	err := auth.SendVerificationLinkWith(
		r,
		user,
		func(ctx context.Context, user *models.User, link string) error {
			return mail.To(user).Queue(ctx, VerifyYourEmail{Name: user.Name, URL: link})
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "We've sent you a new verification link.")

	return web.Back()
}
```

`SendVerificationLink`と同様に、`SendVerificationLinkWith`はまだメールを検証していないユーザーに対してのみ関数を呼び出します。ウェルカムメールなど、検証状態にかかわらず別のメールにリンクを入れたい場合は、`auth.VerificationLink(r, user)`を呼び出します。これはリンクを返します。

<a name="testing"></a>
## テスト

メール検証をテストするには、アプリケーションに[メールのフェイク](mail.md#testing)を与え、キューに入った`auth.VerificationEmail`から署名付きの`URL`を読み取り、ユーザーとしてそのリンクを訪問します。

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanVerifyTheirEmail(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User.State(factories.Unverified))

	client.ActingAs(&user).Post("/email/verification-notification", nil)

	sent := emails.Queued[auth.VerificationEmail]()
	if len(sent) != 1 {
		t.Fatalf("queued %d verification emails, want one", len(sent))
	}
	link, _ := url.Parse(sent[0].Mailable.URL)

	client.ActingAs(&user).Get(link.RequestURI()).AssertRedirect("/dashboard")
}
```

新しいアプリケーションの`User`[ファクトリ](factories.md)はメール検証済みのユーザーを作成するため、検証済みのユーザーには`client.Create(factories.User)`を、未検証のアカウントをテストする場合には`factories.Unverified`状態を使ってください。
