# 二要素認証

- [イントロダクション](#introduction)
- [セットアップ](#setting-up)
- [ログイン時のユーザーへのチャレンジ](#challenging-users-at-login)
- [二要素認証の管理](#managing-two-factor-authentication)
    - [QRコードの表示](#displaying-the-qr-code)
    - [セットアップの確認](#confirming-setup)
    - [リカバリコードの再生成](#regenerating-recovery-codes)
    - [二要素認証の無効化](#disabling-two-factor-authentication)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

二要素認証は、ユーザーのアカウントにセキュリティの第2層を追加します。たとえ誰かがユーザーのパスワードを知ったとしても、ユーザーの携帯電話にある認証アプリの6桁のコードを入力しなければサインインできません。ユーザーが認証アプリへのアクセスを失った場合は、代わりにリカバリコードのいずれかを使ってサインインできます。

Laravelは、ユーザーが認証アプリをペアリングするためにスキャンするQRコードを生成し、時間ベースのコードとリカバリコードの両方を検証します。アプリケーションは、ユーザーが認証アプリを管理する設定ページと、ログインを完了するためにコードを入力するチャレンジページを提供します。

<a name="setting-up"></a>
## セットアップ

[セッション認証](authentication.md)をセットアップしたら、[マイグレーション](migrations.md)で`users`テーブルにnullableなテキストカラムを追加します。

```go
db.From(ctx).Schema().Alter(ctx, "users", func(table *db.Blueprint) {
	table.Text("two_factor").Nullable()
})
```

次に、`models/user.go`の`User`モデルに対応するフィールドを追加し、値レシーバで`auth.TwoFactorAuthenticatable`を実装します。この[暗号化カラム](encryption.md)はユーザーの認証アプリのシークレットと未使用のリカバリコードを保存し、ユーザーがセットアップを確認するまで`nil`のままです。

```go
package models

import (
	"go.laravel.com/auth"
	"go.laravel.com/crypt"
)

type User struct {
	ID            int64                                       `json:"id"`
	Name          string                                      `json:"name"`
	Email         string                                      `json:"email"`
	Password      string                                      `json:"-"`
	RememberToken *string                                     `json:"-"`
	TwoFactor     *crypt.Encrypted[auth.TwoFactorCredentials] `json:"-"`
	// …
}

func (u User) TwoFactorAccount() string {
	return u.Email
}

func (u User) TwoFactorCredentials() *auth.TwoFactorCredentials {
	if u.TwoFactor == nil {
		return nil
	}

	return &u.TwoFactor.Value
}
```

`TwoFactorAccount`は、ユーザーがQRコードをスキャンしたときに認証アプリに表示されるアカウントラベル（通常はメールアドレス）を返します。ユーザーが二要素認証を有効にしているかを確認するには、`auth.HasTwoFactor(user)`を呼び出します。これはユーザーがセットアップを確認するまで`false`を返します。

<a name="challenging-users-at-login"></a>
## ログイン時のユーザーへのチャレンジ

[ログインハンドラ](authentication.md#attempting-a-login)は変わりません。ユーザーが二要素認証を有効にしている場合、`auth.Attempt`は保留中のチャレンジを開始し、`auth.ErrTwoFactorRequired`を返しつつ、ユーザーが有効なコードを入力するまでユーザーをゲストのままにします。`web.Fail(err)`を返すと、ブラウザリクエストは`two-factor.challenge`ルートへリダイレクトされ、JSONリクエストには`{"two_factor": true}`で応答します。ハンドラがnilでないエラーを検査して失敗したサインインをログに記録したりカウントしたりする場合は、保留中のチャレンジが失敗したログインとして扱われないよう、`errors.Is(err, auth.ErrTwoFactorRequired)`を確認してください。

`auth.Login`を直接呼び出すと、ユーザーは即座にサインインします。[パスワードリセットハンドラ](passwords.md#logging-the-user-in-after-a-reset)のようにユーザーを手作業でサインインさせる場合は、ユーザーが二要素認証を有効にしているときにコードを求めるために、`auth.LoginWithTwoFactor(r, user, false)`を使ってください。

`routes/web.go`のログインルートと並べてチャレンジルートを追加し、GETルートを`two-factor.challenge`と命名してください。そうすると、ユーザーがパスワードを送信した後にLaravelがそこへリダイレクトします。

```go
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/two-factor-challenge", twofactor.ShowChallenge).Name("two-factor.challenge")
	route.Post("/two-factor-challenge", twofactor.Challenge)
})
```

`http/handlers/twofactor/twofactor.go`では、チャレンジフォームを表示する前に`auth.ChallengedUser[models.User](r)`を確認し、送信されたコードを`auth.CompleteTwoFactorChallenge`に渡します。

```go
package twofactor

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

func ShowChallenge(r *web.Request) *web.Response {
	user, err := auth.ChallengedUser[models.User](r)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		return web.RedirectRoute("login")
	}

	return inertia.Render("Auth/TwoFactorChallenge", inertia.Props{})
}

type ChallengeForm struct {
	Code string `json:"code"`
}

func (f *ChallengeForm) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Code, rule.Required))
}

func Challenge(r *web.Request) *web.Response {
	form, err := r.Validate[ChallengeForm]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.CompleteTwoFactorChallenge(r, form.Code); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

チャレンジフォームではテキスト入力を使うと、ユーザーが先頭にゼロが付いたコードを入力したり、リカバリコードを貼り付けたりできます。各コードは一度しか使用できず、Laravelは検証に失敗した場合に`code`をフラッシュされたold inputから除外します。コードが有効な場合、Laravelはユーザーをサインインさせ、ログインフォームの「remember me」オプションを尊重します。

`code`フィールドのバリデーションエラーを表示してください。Laravelはユーザーが新しいログインを開始した場合でも、各アカウントのコード試行を1分間あたり5回に制限します。10分後、保留中のチャレンジは期限切れになり`auth.ChallengedUser`は`nil`を返すので、ログインページではセッションの`status`メッセージを表示して、なぜ再びサインインする必要があるのかを説明してください。

ログインリクエストがJSONを期待する場合、Laravelはリダイレクトする代わりに`{"two_factor": true}`で応答します。クライアントは同じセッションを使って、コードをチャレンジルートに送信する必要があります。無効なコードは`422`レスポンスを返し、試行が多すぎる場合は`429`を返します。一方、成功時のレスポンスはチャレンジハンドラが選びます（たとえば、上記のようなリダイレクトの代わりにJSONを返すなど）。

<a name="managing-two-factor-authentication"></a>
## 二要素認証の管理

ユーザーが二要素認証を有効化、確認、無効化したり、リカバリコードを表示したりできるようにするには、`routes/web.go`でセキュリティ設定ルートを登録します。これらのルートは機密性の高いアカウント設定を扱うため、`auth.RequirePassword`ミドルウェアを使って[パスワード確認](authentication.md#password-confirmation)で保護できます。

```go
route.Middleware(auth.RequirePassword{}).Group(func(route *routing.Router) {
	route.Get("/settings/two-factor", twofactor.Show)
	route.Post("/settings/two-factor", twofactor.Enable)
	route.Post("/settings/two-factor/confirm", twofactor.Confirm)
	route.Post("/settings/two-factor/recovery-codes", twofactor.RegenerateRecoveryCodes)
	route.Delete("/settings/two-factor", twofactor.Disable)
})
```

以下の節では、これらのハンドラの各実装を順に説明します。

<a name="displaying-the-qr-code"></a>
### QRコードの表示

ユーザーが二要素認証を有効にすることを選んだら、`auth.EnableTwoFactor`を呼び出してセットアップを開始します。Laravelは保留中のセットアップをセッションに保持するので、ページをリフレッシュしても同じQRコードが表示されます。`http/handlers/twofactor/twofactor.go`で、QRコードと手作業のセットアップキーをページに渡します。

```go
func Enable(r *web.Request) *web.Response {
	if err := auth.EnableTwoFactor(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}

func Show(r *web.Request) *web.Response {
	user := models.CurrentUser(r)

	pending, err := auth.PendingTwoFactorSetup(r)
	if err != nil {
		return web.Fail(err)
	}

	var setup any
	if pending != nil {
		svg, err := pending.QRCodeSVG()
		if err != nil {
			return web.Fail(err)
		}

		setup = map[string]string{
			"qrCode": svg,
			"key":    pending.Secret(),
		}
	}

	var recoveryCodes any
	if credentials := user.TwoFactorCredentials(); credentials != nil {
		recoveryCodes = credentials.RecoveryCodes()
	}

	return inertia.Render("Settings/TwoFactor", inertia.Props{
		"setup":         setup,
		"recoveryCodes": recoveryCodes,
	})
}
```

`setup`が存在する場合はSVGを表示し、認証アプリでスキャンするようユーザーに求めてください。スキャンできない場合は手作業でセットアップキーを入力してもらいます。`recoveryCodes`の値が`null`ならユーザーはまだ二要素認証を有効にしておらず、空リストならリカバリコードをすべて使い切ったことを意味します。

Inertiaを使う場合は、[履歴の暗号化](inertia.md#history-encryption)を有効にして、ログアウト時に履歴をクリアし、ブラウザの戻るボタンからこれらの値に手が届かないようにします。

<a name="confirming-setup"></a>
### セットアップの確認

ログイン時にコードを要求する前に、ユーザーがコードを生成できることを確認してください。アプリに表示される最初のコードを入力するよう求め、それを`auth.ConfirmTwoFactor`に渡します。

```go
type ConfirmTwoFactor struct {
	Code string `json:"code"`
}

func (ConfirmTwoFactor) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *ConfirmTwoFactor) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Code, rule.Required))
}

func Confirm(r *web.Request) *web.Response {
	form, err := r.Validate[ConfirmTwoFactor]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.ConfirmTwoFactor(r, form.Code); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

コードが一致すると、Laravelは二要素認証を有効にし、8個のリカバリコードを生成します。`Confirm`は設定ページへリダイレクトして戻るので、コードは`user.TwoFactorCredentials()`から`RecoveryCodes()`経由で利用できるようになります。

```go
if credentials := user.TwoFactorCredentials(); credentials != nil {
	codes := credentials.RecoveryCodes()
	// …
}
```

UIでは通常、ユーザーがセットアップを確認した直後（またはユーザーが明示的に表示や再生成を選んだとき）にだけリカバリコードを表示し、電話がなくてもアクセスできる場所にコードを保存するよう求めます。

<a name="regenerating-recovery-codes"></a>
### リカバリコードの再生成

ユーザーがコードを失った場合や最後のコードを使った場合は、`auth.RegenerateRecoveryCodes`を呼び出します。新しいコードは、以前のすべてのコードを即座に置き換えます。

```go
func RegenerateRecoveryCodes(r *web.Request) *web.Response {
	if err := auth.RegenerateRecoveryCodes(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

<a name="disabling-two-factor-authentication"></a>
### 二要素認証の無効化

保留中のセットアップをキャンセルしたり、二要素認証をオフにしたりするには、`auth.DisableTwoFactor`を呼び出します。ユーザーがすでにセットアップを確認している場合、Laravelは認証アプリのシークレットと残りのリカバリコードを削除し、他のブラウザセッションからサインアウトさせます。

```go
func Disable(r *web.Request) *web.Response {
	if err := auth.DisableTwoFactor(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

新しい電話をペアリングするには、ユーザーはまず二要素認証を無効にする必要があります。すでにオンになっている状態で`auth.EnableTwoFactor`を呼び出しても、新しいQRコードは生成されません。ユーザーが[再び有効にする](#displaying-the-qr-code)ときは、新しい電話でQRコードをスキャンし、[セットアップを確認](#confirming-setup)するよう求めてください。それまでは、パスワードだけでサインインできます。

<a name="testing"></a>
## テスト

QRコードをスキャンせずにセットアップをテストするには、セットアップを開始したレスポンスに対して`TwoFactorCode`を呼び出します。これはユーザーの認証アプリが現在表示するであろう6桁のコードを返します。テストクライアントはリクエスト間でクッキーを持ち越すため、Laravelは同じセッション内で保留中のセットアップを見つけます。

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanEnableTwoFactor(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	setup := client.ActingAs(&user).
		PasswordConfirmed().
		Post("/settings/two-factor", nil)

	client.ActingAs(&user).
		From("/settings/two-factor").
		Post("/settings/two-factor/confirm", url.Values{
			"code": {setup.TwoFactorCode()},
		}).
		AssertRedirectBack().
		AssertValid()

	client.Refresh(&user)

	if !auth.HasTwoFactor(&user) {
		t.Fatal("expected two-factor authentication to be enabled")
	}
}
```

ログインをテストする場合は、セットアップを完全にスキップしてかまいません。`auth.GenerateTwoFactorCredentials(client.Context())`でユーザーを作成し、`CurrentCode(client.Context())`が返すコードを送信します。

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/crypt"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestALoginRequiresBothFactors(t *testing.T) {
	client := tests.New(t)

	credentials, err := auth.GenerateTwoFactorCredentials(client.Context())
	if err != nil {
		t.Fatal(err)
	}

	user := client.Create(factories.User, func(u *models.User) {
		u.TwoFactor = new(crypt.NewEncrypted(credentials))
	})

	client.Post("/login", url.Values{
		"email":    {user.Email},
		"password": {"password"},
	}).
		AssertRedirect("/two-factor-challenge").
		AssertGuest()

	client.Post("/two-factor-challenge", url.Values{
		"code": {credentials.CurrentCode(client.Context())},
	}).
		AssertAuthenticatedAs(&user)
}
```
