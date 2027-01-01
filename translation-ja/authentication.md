# 認証

- [イントロダクション](#introduction)
- [セットアップ](#setting-up)
    - [ユーザー型](#your-user-type)
    - [セッションミドルウェア](#the-session-middleware)
    - [ユーザーを自分で検索する](#finding-users-yourself)
    - [ページの命名](#naming-pages)
- [ユーザーのログイン](#logging-users-in)
    - [ログインの試行](#attempting-a-login)
    - [ログイン試行の制限](#throttling-login-attempts)
    - [ユーザーを記憶する](#remembering-users)
    - [すでに持っているユーザーをログインさせる](#logging-in-a-user-you-already-have)
    - [失敗したログインを自分で処理する](#handling-a-failed-login-yourself)
- [ログイン済みユーザーの取得](#retrieving-the-logged-in-user)
- [ルートの保護](#protecting-routes)
    - [ゲストのリダイレクト](#redirecting-guests)
    - [ゲスト専用のページ](#pages-for-guests-only)
- [ログアウト](#logging-out)
    - [現在のデバイスのログアウト](#logging-out-the-current-device)
    - [他のデバイスのログアウト](#logging-out-other-devices)
- [パスワード確認](#password-confirmation)
- [パスワードの変更](#changing-a-password)
- [ステートレス認証](#stateless-authentication)
    - [フォールバックガード](#fallback-guards)
    - [オプションの認証](#optional-authentication)
- [イベント](#events)
    - [`Registered`イベントのディスパッチ](#dispatching-the-registered-event)
    - [イベントペイロードとリスナの動作](#event-payloads-and-listener-behavior)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

Laravelには、パスワードを確認し、[セッション](session.md)と「remember me」クッキーでユーザーをログイン状態に保ち、[忘れたパスワードをリセット](passwords.md)し、[メールアドレスを検証](verification.md)するためのセッションベースの認証が組み込まれています。ページとフォームはアプリケーションが提供します。Google、GitHub、Microsoftでユーザーをログインさせたい場合は、[ソーシャルログインガイド](social-login.md)を参照してください。

認証は「ガード」と「ユーザープロバイダ」を通じて動作します。ガードは受信する各リクエストのユーザーを識別し、プロバイダは通常`users`テーブルであるストレージからそのユーザーを読み込みます。`auth.Session`ミドルウェアは`web`ルートでクッキーを使用します。`api`ルートでは、[個人アクセストークンを発行するか、フロントエンドのセッションを共有](api-authentication.md)できます。

認証がユーザーを特定すると、そのユーザーが実行できるアクションを[認可](authorization.md)が決定します。

<a name="setting-up"></a>
## セットアップ

新規アプリケーションには`User`モデル、`users`テーブルのマイグレーション、`bootstrap/app.go`のセッションミドルウェアが含まれますが、ログイン、登録、ログアウトのルートはアプリケーションに任されます。以下のセクションでは各部分を順に説明するので、カスタマイズできます（たとえば、メールではなくユーザー名でユーザーをログインさせるなど）。

<a name="your-user-type"></a>
### ユーザー型

ユーザーは`auth.Authenticatable`を実装する[モデル](models.md)です。そのメソッドはユーザーのID、パスワードの[ハッシュ](hashing.md)、rememberトークンを返します。新規アプリケーションの`models/user.go`にある`User`モデルは次のようになります。

```go
package models

import (
	"strconv"
	"time"
)

type User struct {
	ID              int64      `json:"id"`
	Name            string     `json:"name"`
	Email           string     `json:"email"`
	EmailVerifiedAt *time.Time `json:"email_verified_at"`
	Password        string     `json:"-"`
	RememberToken   *string    `json:"-"`
	CreatedAt       time.Time  `json:"created_at"`
	UpdatedAt       time.Time  `json:"updated_at"`
}

func (u User) AuthIdentifier() string {
	return strconv.FormatInt(u.ID, 10)
}

func (u User) AuthPassword() string {
	return u.Password
}

func (u User) AuthRememberToken() string {
	if u.RememberToken == nil {
		return ""
	}

	return *u.RememberToken
}
```

`json:"-"`タグは、パスワードハッシュとrememberトークンを、ユーザーを保持するあらゆるページやJSONレスポンスから外すので、独自のフィールドを追加するときはそのまま残してください。

`users`テーブルには`password`カラムとnullableな`remember_token`カラムが必要です。新規アプリケーションの[マイグレーション](migrations.md)は両方を作成します。

```go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createUsersTable(ctx context.Context) error {
	return schema.Create(ctx, "users", func(table *schema.Blueprint) {
		table.ID()
		table.String("name")
		table.String("email").Unique()
		table.Timestamp("email_verified_at").Nullable()
		table.String("password")
		table.RememberToken()
		table.Timestamps()
	})
}
```

<a name="the-session-middleware"></a>
### セッションミドルウェア

`auth.Session`ミドルウェアはログイン済みユーザーのIDをセッションに保持し、各リクエストでユーザーを読み込みます。セッションが必要なので、`StartSession`の後で`web`グループに追加します。新規アプリケーションでは`bootstrap/app.go`でこれを行います。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"

	"app/models"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
},
```

型パラメータはユーザー型を指定します。他の設定がなければ、`auth.Session`はそのモデルのテーブルからユーザーを検索し、ユーザーはメールアドレスでログインします。ユーザー名のような別のカラムでログインさせるには、`Username`を設定します。

```go
m.Web.Append(auth.Session[models.User]{Username: "username"})
```

特定のアカウント（停止されたユーザーなど）をアプリケーションから除外する必要がある場合は、[ユーザーを自分で検索する](#finding-users-yourself)か、[ログイン](#handling-a-failed-login-yourself)中にアカウントの状態を確認できます。

アプリケーションは1つのユーザー型に対して1つの`auth.Session`ミドルウェアを持ちます。管理者のような役割については、役割を`User`モデルに保存し、[アビリティ](authorization.md)で確認します。

<a name="finding-users-yourself"></a>
### ユーザーを自分で検索する

Laravelはログインするユーザーを検索し、各リクエストでログイン済みユーザーを読み込み、新しいパスワードを`auth.ModelUsers`で保存しますが、これはユーザーモデルのテーブルを読み書きします。これらのクエリをカスタマイズする必要がある場合は、`auth.ModelUsers`を埋め込み、必要なメソッドを置き換える型を書きます。たとえば、`users`テーブルにnullableな`suspended_at`カラムがある場合、`models/users.go`のこの型は停止されたアカウントを除外します。

```go
package models

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"
)

type Users struct {
	auth.ModelUsers[User]
}

func (Users) Find(ctx context.Context, id string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").Find(ctx, id)

	return &user, err
}

func (Users) FindForLogin(ctx context.Context, email string) (*User, error) {
	user, err := model.Query[User]().WhereNull("suspended_at").WhereEq("email", email).First(ctx)

	return &user, err
}

func (u Users) FindByEmail(ctx context.Context, email string) (*User, error) {
	return u.FindForLogin(ctx, email)
}
```

次に、ユーザー型を型パラメータとして`bootstrap/app.go`でその型を登録します。

```go
Users: []laravel.UserProvider{laravel.Users[models.User](models.Users{})},
```

するとLaravelは、ユーザーを検索するすべての場所でその型を使用します：`auth.Session`によるログイン、[リクエストガード](#stateless-authentication)で認証するルート、[パスワードリセット](passwords.md)、[メール検証](verification.md)。すでにログインしていた停止されたユーザーは、次のリクエストでログアウトされます。

クエリがどの行とも一致しない場合は、そのエラーをそのまま返すと、Laravelはユーザーが存在しないものとして扱います。クエリが見つけたユーザーを拒否するには、`auth.ErrUserNotFound`を返します。たとえば、この`Find`のバージョンは、カラムではなくモデルの`Suspended`メソッドを確認します。

```go
func (Users) Find(ctx context.Context, id string) (*User, error) {
	user, err := model.Find[User](ctx, id)
	if err != nil {
		return nil, err
	}
	if user.Suspended() {
		return nil, auth.ErrUserNotFound
	}

	return &user, nil
}
```

<a name="naming-pages"></a>
### ページの命名

Laravelは、いくつかの主要な認証ページをどのルートが提供するかを知る必要があり、ゲストをログインフォームへリダイレクトしたり、パスワードリセットやメール検証のリンクを組み立てたりできます。Laravelは各ページを[ルート名](routing.md#named-routes)で見つけるので、アプリケーションが持つルートに次の名前を付けてください。

| ルート名 | ページ | ユーザーをそこへ送るもの |
| --- | --- | --- |
| `login` | ログインページ | ゲストの場合は[`Authenticate`](#redirecting-guests) |
| `dashboard`、なければ`home` | ログイン済みユーザーのホーム | ログイン済みユーザーの場合は[`RedirectIfAuthenticated`](#pages-for-guests-only) |
| `password.confirm` | ユーザーの現在のパスワードを確認するフォーム | [`RequirePassword`](#password-confirmation) |
| `password.reset` | 新しいパスワードを設定するフォーム | [パスワードリセットメール](passwords.md#sending-reset-links)のリンク |
| `two-factor.challenge` | 二要素コードを求めるフォーム | [`Attempt`](#attempting-a-login)と[`LoginWithTwoFactor`](two-factor-authentication.md#challenging-users-at-login) |
| `verification.notice` | ユーザーにメールの検証を求めるページ | [`RequireVerifiedEmail`](verification.md#requiring-a-verified-email) |
| `verification.verify` | メールを検証するハンドラ | [検証メール](verification.md#sending-verification-links)のリンク |

たとえば、`routes/web.go`のこのルートはログインページに名前を付けます。

```go
route.Get("/login", sessions.Create).Name("login")
```

すべてのページに名前を付ける必要はなく、アプリケーションが持つものだけです。たとえば、ユーザーがメールを検証しない場合は`verification.notice`と`verification.verify`を省略します。Laravelのメール内のリンクはルートの一部のパラメータを埋めるので、`password.reset`ルートには`{token}`パラメータ、`verification.verify`ルートには`{id}`と`{hash}`が必要です。

<a name="logging-users-in"></a>
## ユーザーのログイン

ユーザーはログインページのフォームからログインします。フォームの送信先のハンドラはユーザーのメールアドレスとパスワードを確認し、そのユーザーをセッションに保存するので、ハンドラは後続のリクエストでユーザーを取得できます。

<a name="attempting-a-login"></a>
### ログインの試行

そのハンドラでは、フォームをバリデーションし、メールアドレスとパスワードを`auth.Attempt`に渡します。それはユーザーを検索し、パスワードを確認し、ログインさせます。

```go
package sessions

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type Login struct {
	Email    string `json:"email" transform:"lowercase"`
	Password string `json:"password"`
	Remember bool   `json:"remember"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

メールアドレスまたはパスワードが間違っている場合、`Attempt`は[バリデーション](validation.md)エラーを返します。ブラウザはフォームに戻り、`email`フィールドに「入力した認証情報は記録と一致しません。」が表示され、JSONクライアントには`422`が返されます。`auth.Session`に`Username`を設定した場合は、エラーは代わりにそのフィールドに付くので、フォームのフィールドにも同じ名前を付けてください。

ログインページに登録フォームもある場合は、`r.Validate`の代わりに`r.ValidateIn[Login]("login")`でログインフォームをバリデーションしてください。認証情報のエラーはフォームの他のエラーとともに`login`エラーバッグに入るので、ビューは`{{error "email" "login"}}`で読み取ります。詳しくは、バリデーションガイドの[複数のフォームがあるページ](validation.md#pages-with-several-forms)のセクションを参照してください。

成功すると、`Attempt`はセッションに新しいIDを与え、ユーザーをセッションに保存します。`auth.RedirectIntendedRoute`は、[`Authenticate`](#redirecting-guests)がログインへ送る前にユーザーが訪れようとしていたページへ送り、なければ渡した名前付きルートへ送ります（`auth.RedirectIntended`は代わりにパス文字列にフォールバックします）。

Laravelはデフォルトでbcryptでパスワードをハッシュ化し、Argon2iとArgon2idもサポートします。`HASH_DRIVER`を切り替えたりハッシュのコスト設定を上げたりすると、[ハッシュ化](hashing.md#determining-if-a-password-needs-to-be-rehashed)に書かれているように、`Attempt`は次回のログイン時に新しい設定でユーザーのパスワードを再ハッシュします。

<a name="throttling-login-attempts"></a>
### ログイン試行の制限

パスワードの推測を遅くするため、`auth.Attempt`と`auth.Validate`は、同じ[クライアントネットワーク](middleware.md#trusting-proxies)からのログインごとに1分あたり5回の試行を許可します。LaravelはIPv4アドレスまたはIPv6の`/64`ネットワークで試行を数えます。ログインフォームの制限を変更するには、`auth.AttemptThrottled`を呼び出します。

```go
package sessions

import (
	"go.laravel.com/auth"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	err = auth.AttemptThrottled(
		r,
		form.Email,
		form.Password,
		form.Remember,
		rate.PerMinute(3),
	)
	if err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

Laravelはパスワードを確認する前に各試行を数え、パスワードが一致するとカウントをクリアします。ユーザーが制限に達すると、Laravelはログインフィールドに何秒待つべきかを伝えるメッセージを付けてフォームへ送り返します。JSONクライアントは同じメッセージを`429`ステータスで受け取ります。この例では、ユーザーは20秒ごとに試行を1回取り戻します。

この制限は、メールアドレスまたはユーザー名の大文字小文字、アクセント、前後の空白を無視します。複数のサーバを運用する場合は、[共有キャッシュ](rate-limiting.md#cache-configuration)を使ってすべてのサーバが同じ制限を適用するようにしてください。

ユーザーが[二要素認証](two-factor-authentication.md)を有効にしている場合、Laravelは同じログインハンドラを使ってユーザーをサインインさせる前に、チャレンジページへリダイレクトします。二要素コードには独自のレート制限があるので、新しいログインを開始しても攻撃者に追加の推測は与えられません。

<a name="remembering-users"></a>
### ユーザーを記憶する

多くのアプリケーションはログインフォームに「remember me」チェックボックスを表示します。チェックボックスの値を`Attempt`の最後の引数として渡します。

```go
if err := auth.Attempt(r, form.Email, form.Password, form.Remember); err != nil {
	return web.Fail(err)
}
```

記憶されたユーザーは、400日間有効な暗号化されたクッキー`remember_web`を受け取ります。セッションが期限切れになった後、そのクッキーは次の訪問時にユーザーを再びログインさせます。

rememberクッキーがこのリクエストでユーザーをサインインさせたかを確認するには、`auth.ViaRemember`を呼び出します。ブラウザが新しいセッションを使用すると、`auth.ViaRemember`はブラウザがまだクッキーを送っていても`false`を返します。

```go
if auth.ViaRemember(r) {
	// 持続ログインクッキーがユーザーをサインインさせた
}
```

記憶されたログインをより早く期限切れにしたい場合は、`bootstrap/app.go`の`auth.Session`で`RememberFor`を設定します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{RememberFor: 30 * 24 * time.Hour})
},
```

<a name="logging-in-a-user-you-already-have"></a>
### すでに持っているユーザーをログインさせる

ユーザーを登録したばかりの場合は、すぐにサインインさせたいかもしれません。パスワードや二要素コードを尋ねずにサインインさせるには、`auth.Login`にユーザーを渡します。最後の引数はユーザーを記憶するかどうかを指定します。たとえば、登録ハンドラはアカウントを作成した後に[`Registered`イベント](#events)をディスパッチし、それから新しいユーザーをログインさせます。

```go
package registrations

import (
	"go.laravel.com/auth"
	"go.laravel.com/event"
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

	if err := event.Dispatch(r, auth.Registered[models.User]{User: user}); err != nil {
		return web.Fail(err)
	}

	if err := auth.Login(r, &user, false); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("dashboard")
}
```

パスワードは保存する前に[ハッシュ](hashing.md)して、平文がデータベースに届かないようにしてください。`hash.Password`ルールはハッシュ化するには長すぎるパスワードのバリデーションを失敗させるので、ユーザーはエラーページではなくパスワードフィールドにエラーを見ます。

PostgreSQLとSQLiteではテキストの比較が大文字小文字を区別するので、登録やログイン時に`Taylor@example.com`と`taylor@example.com`は一致しません。`transform:"lowercase"`を追加すると、`model.Unique`と`auth.Attempt`が実行される前にメールアドレスが正規化されます。詳しくは、バリデーションガイドの[入力フィールドの変換](validation.md#transforming-input-fields)のセクションを参照してください。

<a name="handling-a-failed-login-yourself"></a>
### 失敗したログインを自分で処理する

失敗したログインを自分で処理したい場合は、ユーザーをログインさせる前に`auth.Validate`を呼び出します。`Validate`は一致するユーザーをサインインさせずに返します。メールアドレスとパスワードが一致しない場合は、`errors.Is`で`auth.ErrInvalidCredentials`を確認できます。`LoginFailed`イベントをディスパッチするのは`auth.Attempt`と`auth.AttemptThrottled`だけです。

`auth.Login`はユーザーを即座にサインインさせるので、ユーザーが[二要素認証](two-factor-authentication.md)を有効にしている場合はコードを求めるために`auth.LoginWithTwoFactor`を呼び出します。

たとえば、`users`テーブルにnullableな`suspended_at`カラムがあり、`User`がそれを`SuspendedAt *time.Time`フィールドに保持しているとします。[上記](#attempting-a-login)の`Login`フォーム用のこのハンドラは、失敗した試行を記録し、停止されたユーザーにアカウントがロックされている理由を伝えます。

```go
import (
	"errors"
	"log/slog"

	"go.laravel.com/auth"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.Validate[models.User](r, form.Email, form.Password)
	if errors.Is(err, auth.ErrInvalidCredentials) {
		slog.InfoContext(r, "failed login", "email", form.Email)
	}
	if err != nil {
		return web.Fail(err)
	}
	if user.SuspendedAt != nil {
		return web.Invalid("email", "This account has been suspended.")
	}

	if err := auth.LoginWithTwoFactor(r, user, form.Remember); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}
```

<a name="retrieving-the-logged-in-user"></a>
## ログイン済みユーザーの取得

ハンドラでは、ユーザー型を指定して`r.User`を呼び出してログイン済みユーザーを取得します。ゲストの場合は`nil`です。

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user := r.User[models.User]()

	return inertia.Render("Dashboard", inertia.Props{"name": user.Name})
}
```

[`Authenticate`](#protecting-routes)が保護するルートでは、ユーザーがnilになることはありません。セッションミドルウェアがハンドラの実行前にユーザーを一度読み込むので、`r.User`はエラーを返さず、リクエスト中のすべての呼び出しがその1回の検索を共有します。

ハンドラより下のコードは`auth.User`で`ctx`からユーザーを読むので、ユーザーを引数として渡す必要はありません。ゲストも見られるページではnilをチェックします。

```go
package dashboard

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func greeting(ctx context.Context) string {
	if user := auth.User[models.User](ctx); user != nil {
		return "Welcome back, " + user.Name
	}

	return "Welcome"
}
```

ハンドラは`greeting(r)`を呼び出します。同じ呼び出しは[リスナ](events.md)でも動作し、`auth.User`はイベントをディスパッチしたユーザーを返します。新規アプリケーションは`models/user.go`で`auth.User`を`models.CurrentUser`で包むので、ユーザーを読むコードは括弧内に型を繰り返しません。

```go
func CurrentUser(ctx context.Context) *User {
	return auth.User[User](ctx)
}
```

ユーザーが不要で、誰かがログインしているかだけを知りたい場合は、`auth.Check`を呼び出します。`auth.ID`はログイン済みユーザーのIDをテキストで返し、ゲストの場合は`""`を返します。

```go
if auth.Check(r) {
	// ユーザーはログインしている
}

if id := auth.ID(r); id != "" {
	// …
}
```

どちらもコンテキストも受け取るので、[ミドルウェア](middleware.md)やハンドラが呼び出すコードでも動作します。

ページのレイアウトは通常ナビゲーションバーのようにユーザーも表示します。`bootstrap/app.go`の`share`関数から`auth.user`プロパティとしてログイン済みユーザーをすべてのInertiaページに共有すれば、各ハンドラが渡す必要はありません。詳しくは、Inertiaガイドの[共有データ](inertia.md#shared-data)のセクションを参照してください。[ビュー](templates.md)では、テンプレートガイドの[ユーザーとアビリティ](templates.md#users-and-abilities)のセクションで説明するように、`user`関数がログイン済みユーザーを返します。

[キューに入れられたジョブ](queues.md)、コマンド、スケジュールされたタスクにはログイン済みユーザーがいないので、そこで`auth.User`はパニックします。代わりに、ジョブが操作するユーザーを[モデルフィールド](queues.md#models-in-jobs)で与えます。投稿した人を記録するリスナのように、ジョブがコンテキストからログイン済みユーザーを読むコードを実行する場合は、`auth.WithUser`でユーザーをログインさせます。ユーザーがログインしているコンテキストのコピーを返すので、`auth.User`、`auth.Check`、`auth.Authorize`はリクエスト中と同じように動作します。

```go
package jobs

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
	"app/posts"
)

type PublishPost struct {
	Author models.User `queue:"model"`
	Post   models.Post `queue:"model"`
}

func (j PublishPost) Handle(ctx context.Context) error {
	ctx = auth.WithUser(ctx, &j.Author)

	return posts.Publish(ctx, &j.Author, &j.Post)
}
```

ここで`app/posts`は、authorを引数として受け取る[独自のパッケージ](structure.md#adding-your-own-packages)を表します。

<a name="protecting-routes"></a>
## ルートの保護

`auth.Authenticate`ミドルウェアはログイン済みユーザーだけを通します。ルートファイルでルートのグループにアタッチします。

```go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/dashboard"
	"app/handlers/settings"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
		route.Get("/dashboard", dashboard.Show).Name("dashboard")
		route.Get("/settings", settings.Show)
	})
}
```

<a name="redirecting-guests"></a>
### ゲストのリダイレクト

`Authenticate`はゲストを[`login`](#naming-pages)という名前のルートへ送ります。ゲストが`GET`でページを訪れていた場合、`Authenticate`はそのページのURLをセッションに保存するので、ログイン後に`auth.RedirectIntended`でそこへ送れます。JSONを期待するリクエストや、`login`ルートがないアプリケーションは、代わりに`401`を受け取ります。

ハンドラやフォームは、`auth.ErrUnauthenticated`で失敗させることでゲストをログインページへ送ることもできます。

<a name="pages-for-guests-only"></a>
### ゲスト専用のページ

`auth.RedirectIfAuthenticated`ミドルウェアは、ログイン済みユーザーを`dashboard`という名前のルートへ送り、なければ`home`、それもなければ`/`へ送ります。ログインページのようなゲスト専用ページに使います。

```go
route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
	route.Get("/login", sessions.Create).Name("login")
	route.Post("/login", sessions.Store)
})
```

<a name="logging-out"></a>
## ログアウト

ユーザーをログアウトさせるには、`auth.Logout`を呼び出します。セッションのデータを削除し、セッションに新しいIDとCSRFトークンを与え、すべてのデバイスでユーザーの「remember me」クッキーをログアウトさせます。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/web"
)

func Destroy(r *web.Request) *web.Response {
	if err := auth.Logout(r); err != nil {
		return web.Fail(err)
	}

	inertia.ClearHistory(r)

	return web.Redirect("/")
}
```

ログアウト後も、ブラウザの戻るボタンはログイン中にユーザーが見たページを表示できます。[Inertia](inertia.md#history-encryption)の場合は、`bootstrap/app.go`の`inertia.Middleware`で履歴の暗号化を有効にし、上記のようにユーザーがログアウトするときに`inertia.ClearHistory`を呼び出します。そうすると戻るボタンはそれらのページを復元できなくなります。

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

<a name="logging-out-the-current-device"></a>
### 現在のデバイスのログアウト

ユーザーを現在のデバイスだけからログアウトさせるには、`auth.LogoutCurrentDevice`を呼び出します。`auth.Logout`と同様に、セッションをクリアし、セッションに新しいIDとCSRFトークンを与え、このブラウザの「remember me」クッキーを削除しますが、他のデバイスにあるユーザーの「remember me」クッキーは引き続き機能します。

```go
if err := auth.LogoutCurrentDevice(r); err != nil {
	return web.Fail(err)
}
```

<a name="logging-out-other-devices"></a>
### 他のデバイスのログアウト

ユーザーが共有のコンピュータでサインアウトし忘れた場合は、使っているデバイスから他のセッションをサインアウトできます。現在のパスワードを尋ね、それを`auth.LogoutOtherDevices`に渡します。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type LogoutOtherDevices struct {
	Password string `json:"password"`
}

func (LogoutOtherDevices) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *LogoutOtherDevices) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Password, rule.Required))
}

func LogoutOthers(r *web.Request) *web.Response {
	form, err := r.Validate[LogoutOtherDevices]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.LogoutOtherDevices(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "You're logged out on your other devices.")

	return web.Back()
}
```

パスワードが正しくない場合、Laravelは`password`にバリデーションエラーを返します。そうでなければ、Laravelはユーザーの他のセッションと「remember me」クッキーを無効にします。これは[個人アクセストークン](api-authentication.md)を取り消しません。

<a name="password-confirmation"></a>
## パスワード確認

アプリケーションを構築する中で、リカバリコードの表示、請求設定の更新、アカウントの削除など、続行する前にユーザーにパスワードの確認を求める機密性の高いアクションがあるかもしれません。それらのルートを保護するには、`routes/web.go`でルートに`auth.RequirePassword`をアタッチし、確認フォーム自体はそのグループの外に置きます。

```go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/confirm-password", password.Show).Name("password.confirm")
	route.Post("/confirm-password", password.Confirm).Middleware(middleware.ThrottlePerMinute(5))
})

route.Get("/settings/security", security.Show).Middleware(auth.RequirePassword{})
```

`auth.RequirePassword`はゲストをログインページへ送ります。サインイン済みユーザーが過去3時間以内にパスワードを確認していない場合、Laravelはそのユーザーを`password.confirm`という名前のルートへリダイレクトします。JSONを期待するリクエストは代わりに`423`レスポンスを受け取ります。

`http/handlers/password/password.go`では、`password`フィールドを持つフォームを表示します。ユーザーがそれを送信したら、`auth.ConfirmPassword`を呼び出し、最初に要求していたページへリダイレクトします。

```go
package password

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return inertia.Render("Auth/ConfirmPassword", inertia.Props{})
}

type ConfirmPassword struct {
	Password string `json:"password"`
}

func (ConfirmPassword) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *ConfirmPassword) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Password, rule.Required))
}

func Confirm(r *web.Request) *web.Response {
	form, err := r.Validate[ConfirmPassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.ConfirmPassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntendedRoute("dashboard")
}
```

パスワードが正しくない場合、Laravelは`password`にバリデーションエラーを返します。そうでなければ、確認をセッションに記憶します。デフォルトの3時間より頻繁に確認を要求するには、`auth.RequirePassword{Within: 15 * time.Minute}`のような期間を渡します。

ユーザーがフォームに入力している間に確認が期限切れになった場合、`auth.RedirectIntended`はブラウザがサイトの`Referer`を含めていればフォームへ送り返し、含めていなければ指定したルートにフォールバックします。Laravelは元のフォーム送信を再生しないので、ユーザーはフォームを再送信する必要があります。

テストでは、確認フォームを先に送信せずに保護されたルートへアクセスするために、`ActingAs`に`PasswordConfirmed`をチェーンします。

```go
client.ActingAs(&user).PasswordConfirmed().Get("/settings/security").AssertOK()
```

<a name="changing-a-password"></a>
## パスワードの変更

ログイン済みユーザーのパスワードを変更するには、`auth.UpdatePassword`を呼び出します。パスワードをハッシュ化してハッシュを保存し、現在のデバイスのログイン状態を保ちます。ユーザーのノートPCがロックを解除された状態で見つかってアカウントを乗っ取られないよう、現在のパスワードも尋ねてください。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/inertia"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (UpdatePassword) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePassword]()
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.UpdatePassword(r, form.Password); err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "status", "Password updated.")

	return web.Back()
}
```

フォームの[`Authorize`](validation.md#authorizing-the-request)メソッドは、フォームがバリデーションされる前にゲストをログインページへ送り、`hash.Password`はパスワードをbcryptが[読める](hashing.md#password-length)範囲に保ちます。

パスワードを変更すると、攻撃者が使っているものを含め、他のすべてのセッションと「remember me」クッキーからユーザーがログアウトされます。これは保存されたハッシュが変わるたびに発生し、コマンドからなど別の方法で保存した場合でも同じです。

<a name="stateless-authentication"></a>
## ステートレス認証

ほとんどのモバイルアプリとインテグレーションには、[個人アクセストークン](api-authentication.md)だけで十分です。アプリケーションがすでに独自の認証情報を発行している場合は、リクエストガードを書けます。リクエストガードは、受信した`*web.Request`を調べ、一致するユーザーを返すか、リクエストを認証できない場合は`auth.ErrUserNotFound`を返す関数です。

APIトークンそのものではなく各APIトークンのハッシュを保存して、データベースが漏洩しても有効なトークンが漏れないようにしてください。長いランダムなトークンにはSHA-256ハッシュで十分で、bcryptハッシュと違いデータベースでその値から行を検索できます。たとえば、`users`テーブルにSHA-256ハッシュを保持する`api_token`カラムがあるとします。`handlers/apitokens/apitokens.go`にあるこのガードは、`Authorization: Bearer`ヘッダからAPIトークンを読み取ります。

```go
package apitokens

import (
	"crypto/sha256"
	"encoding/hex"

	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func User(r *web.Request) (*models.User, error) {
	token := r.BearerToken()
	if token == "" {
		return nil, auth.ErrUserNotFound
	}
	sum := sha256.Sum256([]byte(token))

	user, err := model.Query[models.User]().WhereEq("api_token", hex.EncodeToString(sum[:])).First(r)

	return &user, err
}
```

そのガードでルートを保護するには、リクエストごとにガードを実行する`auth.Via`を使用します。

```go
func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.Via(apitokens.User)).Get("/me", users.Me)
}
```

ガードがユーザーを見つけない場合、リクエストは`Authenticate`がゲストに返すものと同じ、APIルートでは`401`を受け取ります。そうでなければ、ハンドラ内で`r.User`、`auth.Can`、その他の関数がガードのユーザーを返します。

```go
func Me(r *web.Request) *web.Response {
	return web.JSON(r.User[models.User]())
}
```

リクエストガードはセッションなしで動作します。カスタムガードがステートレスなリクエストを認証する場合、`Login`、`Attempt`、`Logout`、`LogoutCurrentDevice`、`UpdatePassword`はエラーを返します。Laravel組み込みの[個人アクセストークン](api-authentication.md)も、セッションなしでユーザーがパスワードを変更できます。

<a name="fallback-guards"></a>
### フォールバックガード

同じルートで複数のリクエストガードを受け付けるには、`.Or`をチェーンします。Laravelはガードを順に試し、最初に見つかったユーザーを使います。

```go
route.Middleware(auth.Via(apitokens.User).Or(devicetokens.User)).
	Get("/items", items.Index)
```

どのリクエストガードも一致しない場合にセッションガードへフォールバックするには、`.OrSession()`をチェーンします。セッションのフォールバックはセッションを読むので、`web`グループのルートや`m.StatefulAPI`が有効な`api`ルートなど、セッションを持つルートで使用してください。APIルートでは、リクエストに`Authorization`ヘッダが含まれるときは常にLaravelはセッションクッキーを無視します。`web`ルートでは`ValidateCSRFToken`がルートミドルウェアより前に実行されるので、ブラウザ以外のトークンクライアントからの状態を変更する（`POST`、`PUT`、`PATCH`、`DELETE`）リクエストにはCSRF処理または別のステートレスな`api`ルートが必要なことに注意してください。

```go
route.Middleware(auth.Via(apitokens.User).OrSession()).
	Get("/me", users.Me)
```

<a name="optional-authentication"></a>
### オプションの認証

認証情報がある場合に応答を調整する公開ルートでゲストも通すには、`.Optional()`をチェーンします。ステートレスなルートでは、`r.User`と`auth.User`は認証ミドルウェアがないためにパニックする代わりに、ゲストに対して`nil`を返します。`.OrSession()`がなければ、`.Optional()`は`web`ルートでもセッションクッキーを無視します。リクエストガードを試し、次にセッションガードを試し、それでもゲストを許可するには、`.OrSession().Optional()`（どちらの順でも可）をチェーンします。

```go
// ベアラートークンまたはゲスト（ステートレスなAPIルート）
route.Middleware(auth.Via(apitokens.User).Optional()).
	Get("/posts", posts.Index)

// ベアラートークン、ブラウザセッション、またはゲスト（Webルート）
route.Middleware(auth.Via(apitokens.User).OrSession().Optional()).
	Get("/feed", feed.Index)
```

<a name="events"></a>
## イベント

ユーザーがログインしたときを記録したり、パスワードをリセットしたときに通知したりしたいかもしれません。たとえば、ユーザーが行うすべてのリクエストを記録せずに各サインインを記録するには、`listeners/listeners.go`で`auth.LoggedIn[models.User]`の[リスナを登録](events.md#registering-listeners)します。

```go
package listeners

import (
	"context"
	"log/slog"

	laravel "go.laravel.com"
	"go.laravel.com/auth"

	"app/models"
)

var All = []laravel.Listener{
	laravel.Listen(func(ctx context.Context, e auth.LoggedIn[models.User]) error {
		slog.InfoContext(ctx, "User logged in", "user_id", e.User.ID)

		return nil
	}),
}
```

Laravelは`auth`パッケージで次のイベントを提供します。ユーザーを運ぶイベントでは、`U`をユーザー型に置き換えてください。

| イベント | ディスパッチされるタイミング |
| --- | --- |
| `AttemptingLogin` | `Attempt`または`AttemptThrottled`が認証情報を確認しようとしている。 |
| `CredentialsValidated[U]` | `Attempt`、`AttemptThrottled`、または`Validate`が、ユーザーがログインされる前に認証情報を有効と判断した。 |
| `CurrentDeviceLoggedOut[U]` | `LogoutCurrentDevice`がユーザーをログアウトさせた。 |
| `EmailVerified[U]` | `VerifyEmail`が以前は未検証だったアドレスを検証した。 |
| `LoggedIn[U]` | `Login`、`LoginWithTwoFactor`、`Attempt`、または`AttemptThrottled`がユーザーをログインさせた、または「remember me」クッキーがユーザーを再ログインさせた。 |
| `LoggedOut[U]` | `Logout`がユーザーをログアウトさせた。 |
| `LoginFailed[U]` | `Attempt`または`AttemptThrottled`が認証情報が正しくないため失敗した。 |
| `LoginThrottled` | パスワード確認がログイン制限を超えた。 |
| `OtherDevicesLoggedOut[U]` | `LogoutOtherDevices`または`UpdatePassword`が他のデバイスでユーザーをサインアウトさせた。 |
| `PasswordReset[U]` | `ResetPassword`が有効なトークンを使ってパスワードをリセットした。 |
| `PasswordResetLinkSent[U]` | Laravelがリセットメールをキューに入れた、またはカスタムの送信者が成功した。 |
| `PasswordUpdated[U]` | `UpdatePassword`がパスワードを変更した。 |
| `RecoveryCodesGenerated[U]` | Laravelがセットアップ中にリカバリコードを生成した、またはコードのセットを置き換えた。 |
| `RecoveryCodeUsed[U]` | リカバリコードがログインを完了した。`Remaining`は残っているコードの数を示す。 |
| `Registered[U]` | 登録ハンドラがアカウント作成後にこのイベントをディスパッチした。 |
| `TwoFactorChallenged[U]` | ログインに第2要素が必要。 |
| `TwoFactorDisabled[U]` | ユーザーが認証アプリを削除した。 |
| `TwoFactorEnabled[U]` | ユーザーが二要素認証のセットアップを確認した。 |
| `TwoFactorFailed[U]` | Laravelがログイン中に無効または使用済みのコードを拒否した。 |
| `TwoFactorThrottled[U]` | ユーザーがログイン中またはセットアップ中にコード試行の制限を超えた。 |
| `UserAuthenticated[U]` | リクエストがセッションまたは個人アクセストークンからユーザーを読み込んだ、または`Login`、`Attempt`、または`AttemptThrottled`がユーザーをログインさせた。 |

<a name="dispatching-the-registered-event"></a>
### `Registered`イベントのディスパッチ

ユーザーが登録済みになるタイミングはアプリケーションが決めます。[サインアップハンドラ](#logging-in-a-user-you-already-have)では、ユーザーを作成した後で`auth.Login`を呼ぶ前に`Registered`をディスパッチします。認証中にLaravelがディスパッチするイベントとは異なり、[自分でディスパッチする](events.md)イベントのリスナからのエラーはハンドラに返されます。

```go
if err := event.Dispatch(r, auth.Registered[models.User]{User: user}); err != nil {
	return web.Fail(err)
}
```

<a name="event-payloads-and-listener-behavior"></a>
### イベントペイロードとリスナの動作

ログインとセキュリティ監査のリスナ向けに、いくつかのイベントはユーザーに加えて追加のフィールドを持ちます。

- `LoggedIn`は`e.Remember`を含み、これはユーザーがログイン時に「remember me」をチェックした場合と、rememberクッキーがユーザーを再ログインさせた場合の両方で`true`です。それらのケースを区別するには、リクエストで[`auth.ViaRemember`](#remembering-users)を確認してください。ユーザーが[二要素認証](two-factor-authentication.md)を有効にしている場合、`CredentialsValidated`はパスワードが一致した後に発火するので、完了したサインインを記録する前に`LoggedIn`を待ってください。
- `AttemptingLogin`、`LoginFailed`、`LoginThrottled`は`e.Login`（送信されたメールアドレスまたはユーザー名で、パスワードは含まない）を含みます。`LoginFailed`は`e.User`も含み（一致するユーザーが見つからなかった場合は`nil`）、制限された試行では`AttemptingLogin`と`LoginFailed`の代わりに`e.IP`と`e.RetryAfter`を持つ`LoginThrottled`が発火します。
- `TwoFactorThrottled`は`e.User`と`e.RetryAfter`を含み、後者はユーザーが再試行する前にどれだけ待つ必要があるかを示します。Laravelは試行を制限するとき、コードを確認せず、`TwoFactorFailed`もディスパッチしません。

Laravelは認証を中断せずにリスナのエラーを[報告](errors.md#reporting-errors)し、リスナが[トランザクションのコミット後](events.md#database-transactions)に実行される場合でも同様です。また、トランザクションがロールバックされると保留中のイベントを破棄します。[リクエストガード](#stateless-authentication)やテストの`ActingAs`でユーザーを認証しても、ログインイベントはディスパッチされません。

<a name="testing"></a>
## テスト

ログイン済みユーザーとしてテストリクエストを送信するには、テストクライアントで`ActingAs`を使用します。

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardGreetsTheUser(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK().AssertSee("Hello, " + user.Name)
}
```

`ActingAs`は、[リクエストガード](#stateless-authentication)が保護するルートでも、そのガードを実行せずに動作します。

新規アプリケーションの[`User`ファクトリ](factories.md)はパスワードが`password`のユーザーを作成します。ログイン自体をテストするには、ファクトリでユーザーを作成し、その認証情報をログインルートへPOSTします。クライアントはレスポンスのクッキーとそれに伴うセッションを次のリクエストまで保持します。

```go
import "net/url"

func TestUsersCanLogIn(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
		AssertRedirect("/dashboard").
		AssertAuthenticatedAs(&user)

	client.Get("/dashboard").AssertOK()
}
```

`AssertAuthenticated`はリクエストが終了したときにセッションがログイン済みユーザーを持っていることを確認し、`AssertAuthenticatedAs(&user)`はどのユーザーかを確認し、`AssertGuest`は持っていないこと（たとえばログイン失敗後）を確認します。ログインがユーザーを記憶したことを確認するには、`AssertCookiePresent("remember_web")`を使用します。

> [!NOTE]
> 認証のアサーションはセッションを読むのに対し、`ActingAs`はセッションなしでユーザーをログインさせます。`ActingAs`で送ったリクエストは、ハンドラがユーザーをログインさせない限り、これらのアサーションではゲストとして数えられます。

[`auth.RequirePassword`](#password-confirmation)で保護されたルートを、確認フォームを先に送信せずにテストするには、`ActingAs`に`PasswordConfirmed`をチェーンします。

```go
func TestUsersCanViewSecuritySettings(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).PasswordConfirmed().Get("/settings/security").AssertOK()
}
```
