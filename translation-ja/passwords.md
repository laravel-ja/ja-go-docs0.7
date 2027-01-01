# パスワードのリセット

- [イントロダクション](#introduction)
- [アプリケーションの準備](#preparing-your-application)
- [ルーティング](#routing)
- [リセットリンクの送信](#sending-reset-links)
- [パスワードのリセット](#resetting-the-password)
    - [リセット後のユーザーのログイン](#logging-the-user-in-after-a-reset)
    - [フォームを表示する前のリンクの確認](#checking-a-link-before-showing-the-form)
- [リセットメールのカスタマイズ](#customizing-the-reset-email)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

Laravel には、リセットトークンの作成と検証、リセットリンクのメール送信、ハッシュ化されたパスワードの更新といったパスワードリセットのサポートが含まれており、ルートとフォームはアプリケーションの管理下に置かれます。

始める前に、ユーザーがログインできるよう[認証](authentication.md)を設定してください。

<a name="preparing-your-application"></a>
## アプリケーションの準備

Laravel は、あなたの[メーラ](mail.md)を通じて、`User` モデルの `MailAddress` メソッドが返すアドレスにパスワードリセットメールを送信します。メールガイドの[受信者](mail.md#recipients)の節で説明されているように、このメソッドを `User` モデルに追加してください（`models/user.go`）。

```go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

リセットメールは[キューに入れられる](mail.md#queueing-mail)ため、レスポンスはメールプロバイダを待ちません。つまり、配信するには[キューワーカ](queues.md#running-the-worker)が動作している必要があります。

Laravel はリセットトークンをデフォルトの[キャッシュ](cache.md)ストアに保存します。複数のサーバを運用する場合は、`database` や `redis` のようにすべてのサーバが共有するストアを使い、`memory` は使わないでください。

リセットリンクはリクエストのホストで始まります。本番環境では、Laravel は `APP_URL` のホストとそのサブドメインへのリクエストにのみ応答するので、偽造された `Host` ヘッダがリンクを別のサイトに向けることはできません。他のドメインも配信する場合は、[信頼するホスト](middleware.md#trusting-hosts)に追加してください。

<a name="routing"></a>
## ルーティング

リセットには4つのルートが必要です。2つはパスワード忘れフォームを表示してリンクを送信するため、2つはリセットフォームを表示して新しいパスワードを保存するためです。`routes/web.go` に追加し、自前の `passwords` パッケージのハンドラを指すようにして、`RedirectIfAuthenticated` の背後に置きます。これは既にログインしているユーザーを代わりにホームページへ送ります。

リセットフォームのルートには `password.reset` と命名してください。リセットメール内のリンクが[そこを指す](authentication.md#naming-pages)からです。各リンクはルートの `{token}` パラメータでリセットトークンを運ぶので、`password.reset` ルートにそのパラメータが欠けていると、アプリケーションは起動を拒否します。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/routing"

	"app/handlers/passwords"
)

route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/forgot-password", passwords.ShowForgotPassword)
	route.Post("/forgot-password", passwords.SendResetLink)
	route.Get("/reset-password/{token}", passwords.ShowResetPassword).Name("password.reset")
	route.Post("/reset-password", passwords.ResetPassword)
})
```

<a name="sending-reset-links"></a>
## リセットリンクの送信

パスワード忘れページには `email` フィールドを持つフォームを表示してください。ユーザーが送信したら、メールを検証して `auth.SendResetLink` に渡します。これはユーザーにリセットページへのリンクをメールで送信します。

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type ForgotPassword struct {
	Email string `json:"email"`
}

func (f *ForgotPassword) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Email, rule.Required, rule.Email))
}

func ShowForgotPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ForgotPassword")
}

func SendResetLink(r *web.Request) *web.Response {
	form, err := r.Validate[ForgotPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.SendResetLink[models.User](r, form.Email); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "If that email has an account, we've sent it a reset link.")

	return web.Back()
}
```

ハンドラはリダイレクト前に `inertia.Flash` でステータスをフラッシュするので、パスワード忘れページは `flash` フィールドでメッセージを受け取ります。詳しくは Inertia ガイドの[フラッシュデータ](inertia.md#flash-data)の節をご覧ください。

メールに一致するユーザーがいない場合、`SendResetLink` は何も送信せず `nil` を返すので、レスポンスがアカウントの有無を明かすことはありません。ステータスメッセージはどちらの場合も同じにしてください。ユーザーが60秒以内に別のリンクを要求すると、`SendResetLink` は送信をスキップします。そうでなければ、新しいリンクが前のリンクを置き換えます。

<a name="resetting-the-password"></a>
## パスワードのリセット

メール内のリンクは `password.reset` ルートを開きます。リセットトークンは `{token}` ルートパラメータで届き、メールアドレスはクエリ文字列で届きます。例えば `https://acme.test/reset-password/4Fq…?email=taylor%40laravel.com` のようになります。

リセットページには、メールアドレス、新しいパスワードとその確認、そして隠しフィールドのトークンを含むフォームを表示してください。ユーザーが送信したら、フォームの値を `auth.ResetPassword` に渡します。

```go
package passwords

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type NewPassword struct {
	Token    string `json:"token"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *NewPassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Token, rule.Required),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func ShowResetPassword(r *web.Request) *web.Response {
	return inertia.Render("auth/ResetPassword", inertia.Props{
		"token": r.PathValue("token"),
		"email": r.URL.Query().Get("email"),
	})
}

func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Your password has been reset.")

	return web.RedirectRoute("login")
}
```

メールフィールドは `autocomplete="username"` 付きの読み取り専用にして、パスワードマネージャがそのアカウント用に新しいパスワードを保存できるようにしてください。

`ResetPassword` はリセットトークンを検証し、新しいパスワードを保存し、ユーザーを返します。各リセットトークンは一回限りで、60分間有効です。リセットトークンが無効または期限切れの場合、`ResetPassword` は `email` フィールドに「このパスワードリセットトークンは無効です。」というメッセージのバリデーションエラーを返すので、そのフィールドのエラーを表示してください。[パスワードの変更](authentication.md#changing-a-password)と同様に、リセットするとすべてのデバイスでユーザーがログアウトされます。

<a name="logging-the-user-in-after-a-reset"></a>
### リセット後にユーザーをログインさせる

`ResetPassword` はユーザーをログインさせません。ログインページへ送る代わりにログインさせるには、`ResetPassword` が返すユーザーを `auth.LoginWithTwoFactor` に渡します。これにより[二要素認証](two-factor-authentication.md)を有効にしているユーザーはやはりコードを入力する必要があります。

```go
func ResetPassword(r *web.Request) *web.Response {
	form, err := r.Validate[NewPassword]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.ResetPassword[models.User](r, form.Email, form.Token, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.LoginWithTwoFactor(r, user, false); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

<a name="checking-a-link-before-showing-the-form"></a>
### フォームを表示する前にリンクを確認する

ユーザーは期限切れや既に使用済みのリンクを開くことがあります。新しいパスワードを入力する前にそのことを知らせるには、リセットページのハンドラで `auth.ValidateResetToken` を呼びます。これはトークンを消費せずに一致するユーザーを返します。リンクが無効なら、`auth.ErrInvalidResetToken` を `errors.Is` で確認します。

```go
import "errors"

func ShowResetPassword(r *web.Request) *web.Response {
	token, email := r.PathValue("token"), r.URL.Query().Get("email")

	_, err := auth.ValidateResetToken[models.User](r, email, token)
	if errors.Is(err, auth.ErrInvalidResetToken) {
		return inertia.Render("auth/ResetLinkExpired")
	}
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("auth/ResetPassword", inertia.Props{"token": token, "email": email})
}
```

<a name="customizing-the-reset-email"></a>
## リセットメールのカスタマイズ

デフォルトでは、Laravel は組み込みの `auth.ResetPasswordEmail` メーラブルでパスワードリセットリンクを送信します。これは「パスワードをリセット」という件名を使い、Laravel の[メールレイアウト](mail.md#customizing-the-layout)でレンダします。

自前のメーラブルを書かずにメールの文言をカスタマイズするには、`vendor:publish` を、`auth` 名前空間とビューの名前を指定して実行します。

```shell
laravel vendor:publish auth reset-password
```

コマンドは Laravel のビューを `resources/views/vendor/auth/reset-password.html` にコピーします。そのファイルをブランドに合わせて編集すれば、リセットメールを送信するたびに Laravel があなたのコピーをレンダします。ビューはリセットリンク用の `.URL` と有効期限用の `.Minutes` を受け取ります。

件名を変更する場合や、ユーザーを名前で呼びかける `mails.ResetPassword` メールのような自前の[メーラブル](mail.md#writing-mailables)を送信する場合は、`auth.SendResetLinkWith` を `SendResetLink` の代わりに呼びます。リセットトークンを生成し、ユーザーとそのリセットリンクをあなたの関数に渡すので、メールをキューに入れられます。`SendResetLink` と同様に、これはメールが直近1分以内にリンクを要求していないユーザーのものである場合にだけ関数を呼びます。

```go
err := auth.SendResetLinkWith(
	r,
	form.Email,
	func(ctx context.Context, user *models.User, link string) error {
		return mail.To(user).Queue(ctx, mails.ResetPassword{Name: user.Name, Link: link})
	},
)
```

リセットリンクはユーザーのパスワードを変更できるため、ログや暗号化されていないストレージに残さないでください。リンクを平文の[キュー済みジョブ](queues.md)に置くのではなく、キュー内のメールを暗号化する `mail.To(..).Queue(..)` でメールをキューに入れてください。

<a name="testing"></a>
## テスト

パスワードリセットをテストするには、アプリケーションに[メールをフェイク](mail.md#testing)させ、キューに入った `auth.ResetPasswordEmail` のリンクからリセットトークンを読み取り、それを使ってリセットフォームを送信します。

```go
package feature_test

import (
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/auth"
	"go.laravel.com/mailtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanResetTheirPassword(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)
	user := client.Create(factories.User)

	client.Post("/forgot-password", url.Values{"email": {user.Email}}).AssertRedirect("/")

	sent := emails.Queued[auth.ResetPasswordEmail]()
	link, _ := url.Parse(sent[0].Mailable.URL)
	token := strings.TrimPrefix(link.Path, "/reset-password/")

	client.Post("/reset-password", url.Values{
		"token":                 {token},
		"email":                 {user.Email},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertRedirect("/login")
}
```
