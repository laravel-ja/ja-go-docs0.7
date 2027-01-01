# ソーシャルログイン

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [Google](#google)
    - [GitHub](#github)
    - [Microsoft](#microsoft)
- [usersテーブルの準備](#preparing-your-users-table)
- [認証](#authentication)
    - [ルーティング](#routing)
    - [ユーザーのログイン](#logging-the-user-in)
    - [既存アカウントのリンク](#linking-existing-accounts)
    - [ユーザーがキャンセルした場合](#when-the-user-cancels)
    - [アクセススコープと任意のパラメータ](#access-scopes-and-optional-parameters)
    - [動的なクライアント認証情報](#dynamic-client-credentials)
- [ユーザー詳細の取得](#retrieving-user-details)
    - [組織へのログイン制限](#restricting-logins-to-your-organization)
- [プロバイダの追加](#adding-providers)
    - [プロバイダAPIからのプロフィール読み取り](#reading-profiles-from-the-providers-api)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

初めてアプリケーションを試す人は、また新しいパスワードを作りたくないかもしれません。たとえば、**Googleで続行**ボタンがあれば、すでに持っているアカウントでサインアップし、後からワンクリックで再ログインできます。`auth/social`パッケージは、ユーザーがGoogle、GitHub、Microsoftアカウントでログインできるようにし、GitLab、Okta、Keycloakなどの[他のプロバイダを追加](#adding-providers)できます。パッケージはユーザーをプロバイダへ送り、返ってきたレスポンスをチェックし、ユーザーのID、名前、メールアドレスを提供します。保存する内容を決めたら、他のログインと同様に[`auth.Login`](authentication.md#logging-in-a-user-you-already-have)でユーザーをログインさせます。

ソーシャルログインは各ログインの状態を[セッション](session.md)に保存するため、そのルートは`web`ミドルウェアグループで実行される`routes/web.go`に追加してください。

<a name="configuration"></a>
## 設定

ユーザーがプロバイダでログインできるようにする前に、そのプロバイダの開発者コンソールでOAuthアプリケーションを作成します。コンソールからクライアントIDとクライアントシークレットが提供されるので、それらを`.env`ファイルに追加します。アプリケーションが提供するプロバイダだけを追加してください。

```ini
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=

MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
```

アプリケーションを作成するとき、コンソールはコールバックURLも尋ねます。これは、ユーザーがアプリケーションを承認した後にプロバイダがユーザーを送り返す先です。Laravelは、アプリケーションのホスト上の`/auth/{provider}/callback`を期待します（たとえば`https://example.com/auth/google/callback`）。ローカル開発では、`http://localhost:8000/auth/google/callback`も登録してください。

別のコールバックURLを使うには、`GOOGLE_REDIRECT_URI`、`GITHUB_REDIRECT_URI`、または`MICROSOFT_REDIRECT_URI`を、プロバイダに登録したURLに設定し、[コールバックルート](#routing)に同じパスを指定します。パスだけを指定した場合は、リクエストのホストを基準にした相対パスとして扱われます。

```ini
GOOGLE_REDIRECT_URI=/login/google/callback
```

<a name="google"></a>
### Google

[Google Cloud コンソール](https://console.cloud.google.com/apis/credentials)で、**Web アプリケーション**タイプの**OAuth クライアント ID**を作成し、**許可されたリダイレクト URI**にコールバックURLを追加します。

<a name="github"></a>
### GitHub

GitHubの設定で**開発者設定**を開き、次に**OAuth アプリ**を開いて、新しいアプリケーションを作成します。その**認可コールバック URL**がコールバックURLです。

組織がGitHub Enterprise Serverを使用している場合は、エンタープライズインスタンス上でOAuthアプリを作成し、`GITHUB_URL`をそのベースURLに設定します。Laravelはログインをそのサーバへリダイレクトし、`/api/v3`からユーザープロフィールを読み取ります。

```ini
GITHUB_URL=https://github.example.com
```

<a name="microsoft"></a>
### Microsoft

Microsoft Entra管理センターで、**アプリの登録**を開き、新しいアプリケーションを登録します。コールバックURLを**Web**リダイレクトURIとして追加し、次に**証明書とシークレット**でクライアントシークレットを作成します。

選択する**サポートされているアカウントの種類**は、`MICROSOFT_TENANT`と一致している必要があります。

| `MICROSOFT_TENANT` | ログインできるユーザー |
| --- | --- |
| `common` | 職場、学校、または個人のMicrosoftアカウントを持つすべてのユーザー。デフォルト |
| `organizations` | 職場または学校アカウントを持つすべてのユーザー |
| `consumers` | 個人のMicrosoftアカウントを持つすべてのユーザー |
| テナントID | その単一組織のユーザーのみ |

**トークン構成**で、IDトークンに`xms_edov`オプションクレームを追加します。このクレームは、職場または学校アカウントのメールアドレスがログイン中の本人のものかをLaravelに伝えます。これがないと、Laravelはそれらのアドレスを未検証として扱い、アプリケーションはアカウントを[既存ユーザーにリンク](#linking-existing-accounts)できません。個人のMicrosoftアカウントにはこのクレームは不要です。

<a name="preparing-your-users-table"></a>
## usersテーブルの準備

usersテーブルは、どのプロバイダアカウントが各ユーザーに属するかを記録する必要があるので、`provider`と`provider_id`カラムを追加します。プロバイダ経由でサインアップしたユーザーにはパスワードがないので、`password`カラムもnullableにします。このマイグレーションは、新しいアプリケーションが作成する`users`テーブルを変更します。

```go
// database/migrations/2026_11_12_000000_add_social_login_to_users_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func addSocialLoginToUsersTable(ctx context.Context) error {
	return schema.Alter(ctx, "users", func(table *schema.Blueprint) {
		table.String("password").Nullable().Change()
		table.String("provider").Nullable()
		table.String("provider_id").Nullable()

		table.Unique("provider", "provider_id")
	})
}
```

`database/migrations/migrations.go`の`All`に、テーブルを作成するマイグレーションの後に追加します。

```go
{Name: "2026_11_12_000000_add_social_login_to_users_table", Run: addSocialLoginToUsersTable},
```

次に、そのフィールドを`User`モデルに追加し、パスワードをポインタにします。パスワードを持たないユーザーの場合は`nil`になります。`social.Provider`フィールドはプロバイダ名（`google`または`github`）を保持します。モデルに追加したメソッド（[パスワードリセット](passwords.md)のメールが必要とする`MailAddress`など）は残してください。

```go
// models/user.go
package models

import (
	"time"

	"go.laravel.com/auth/social"
)

type User struct {
	ID              int64            `json:"id"`
	Name            string           `json:"name"`
	Email           string           `json:"email"`
	EmailVerifiedAt *time.Time       `json:"email_verified_at"`
	Password        *string          `json:"-"`
	RememberToken   *string          `json:"-"`
	Provider        *social.Provider `json:"provider"`
	ProviderID      *string          `json:"-"`
	CreatedAt       time.Time        `json:"created_at"`
	UpdatedAt       time.Time        `json:"updated_at"`
}
```

`Password`は`*string`になったので、`AuthPassword`はパスワードを持たないユーザーに対して`""`を返します。

```go
func (u User) AuthPassword() string {
	if u.Password == nil {
		return ""
	}

	return *u.Password
}
```

ログインフォームは、パスワードを持つユーザーには引き続き機能します。プロバイダ経由でサインアップしたユーザーは、[パスワードリセット](passwords.md)でパスワードを設定するまで、フォームからログインできません。

<a name="authentication"></a>
## 認証

<a name="routing"></a>
### ルーティング

プロバイダを使ってユーザーをログインさせるには、2つのルートが必要です。ユーザーをプロバイダへ送るルートと、ユーザーが戻ってきたときに受け取るルートです。`{provider}`パラメータにより、1組のルートですべてのプロバイダを扱えます。`routes/web.go`の、他のゲスト専用ページと同様の[`RedirectIfAuthenticated`](authentication.md#pages-for-guests-only)グループに追加します。

```go
// routes/web.go
package routes

import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/sociallogin"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Middleware(auth.RedirectIfAuthenticated{}).Group(func(route *routing.Router) {
		route.Get("/auth/{provider}/redirect", sociallogin.Redirect)
		route.Get("/auth/{provider}/callback", sociallogin.Callback)
	})
}
```

リダイレクトハンドラは、独自の`sociallogin`パッケージ内にあり、プロバイダを`social.Redirect`に渡します。これはユーザーをプロバイダのログインページへ送ります。

```go
// handlers/sociallogin/sociallogin.go
package sociallogin

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/web"
)

func Redirect(r *web.Request) *web.Response {
	return social.Redirect(r, social.Provider(r.PathValue("provider")))
}
```

`social.Redirect`は`google`、`github`、`microsoft`、および[追加したプロバイダ](#adding-providers)の名前を受け付けます。したがって、URLにそれ以外のプロバイダ名を指定したリクエストは`404`になります。クライアントIDとシークレットを設定していないプロバイダも`404`になり、ログに警告が出て、設定すべき変数名が示されます。

ログインページから、Inertiaの`<Link>`または素の`<a>`タグでリダイレクトルートへリンクします。`social.Redirect`は、Inertiaにアプリケーションからフルページロードで離れるよう指示します。

```tsx
import { Link } from "@inertiajs/react";

<Link href="/auth/google/redirect">Continue with Google</Link>
<Link href="/auth/microsoft/redirect">Continue with Microsoft</Link>
```

<a name="logging-the-user-in"></a>
### ユーザーのログイン

ユーザーがアプリケーションを承認すると、プロバイダはユーザーをコールバックルートへ送り返します。そこで`social.User`は、コールバックがこのユーザーのセッションが開始したログインのものかを検証し、次にプロバイダにユーザーが誰かを問い合わせます。同じファイル内にあるこのコールバックハンドラは、初回訪問時にユーザーのアカウントを作成し、ログインさせます。

```go
package sociallogin

import (
	"cmp"
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/auth"
	"go.laravel.com/auth/social"
	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Callback(r *web.Request) *web.Response {
	profile, err := social.User(r, social.Provider(r.PathValue("provider")))
	if err != nil {
		return web.Fail(err)
	}

	user, err := findOrCreateUser(r, profile)
	if err != nil {
		return web.Fail(err)
	}
	if user == nil {
		inertia.Flash(r, "status", "We couldn't confirm your email address.")

		return web.Redirect("/login")
	}

	if err := auth.Login(r, user, true); err != nil {
		return web.Fail(err)
	}

	return auth.RedirectIntended("/dashboard")
}

func findOrCreateUser(ctx context.Context, profile *social.Profile) (*models.User, error) {
	linked, err := model.Query[models.User]().
		WhereEq("provider", profile.Provider).
		WhereEq("provider_id", profile.ID).
		First(ctx)
	if err == nil {
		return &linked, nil
	}
	if !errors.Is(err, sql.ErrNoRows) {
		return nil, err
	}

	email := profile.VerifiedEmail()
	if email == "" {
		return nil, nil
	}

	user, err := model.Query[models.User]().WhereEq("email", email).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		now := date.Now(ctx)
		user = models.User{
			Name:            cmp.Or(profile.Name, email),
			Email:           email,
			EmailVerifiedAt: &now,
			Provider:        &profile.Provider,
			ProviderID:      &profile.ID,
		}

		return &user, model.Create(ctx, &user)
	}
	if err != nil {
		return nil, err
	}

	if user.EmailVerifiedAt == nil {
		values := db.Values{"password": nil, "email_verified_at": date.Now(ctx)}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}
	if user.Provider == nil {
		values := db.Values{"provider": profile.Provider, "provider_id": profile.ID}
		if err := model.Update(ctx, &user, values); err != nil {
			return nil, err
		}
	}

	return &user, nil
}
```

ハンドラは、再訪したユーザーをプロバイダ側のIDで見つけます。このIDは、ユーザーがプロバイダ側でメールアドレスを変更しても変わりません。ユーザーは必ず`profile.Provider`と`profile.ID`で検索し、メールアドレスだけで検索しないでください。

プロバイダは新規ユーザーのメールアドレスを確認済みなので、ハンドラはそのアドレスを検証済みにし、ユーザーには[検証メール](verification.md)が送られません。プロバイダが検証済みのアドレスを送らない場合、`findOrCreateUser`はユーザーを返さず、代わりにハンドラはメッセージ付きでユーザーをログインページへ送り返します。ハンドラはメッセージを[`inertia.Flash`](inertia.md#flash-data)でフラッシュするので、ログインページがそれを受け取ります。

<a name="linking-existing-accounts"></a>
### 既存アカウントのリンク

パスワードでサインアップした人が、後から**Googleで続行**をクリックすることがあります。上記のハンドラはメールアドレスでそのアカウントを見つけ、Googleアカウントにリンクし、ログインさせます。

アプリケーションが検証したことのないメールアドレスのアカウントをリンクする前に、ハンドラはそのアカウントのパスワードを削除し、アドレスを検証済みにします。そうしないと、誰かが他人のアドレスと自分で決めたパスワードでサインアップし、そのアドレスの所有者がGoogleアカウントをリンクした後もそのパスワードを使い続けられます。パスワードを削除すると、そのパスワードで作成されたすべてのセッションとrememberクッキーもログアウトされます。所有者がパスワードを希望する場合、[パスワードリセット](passwords.md)で設定できます。

アカウントのリンクは、`VerifiedEmail`が返すメールアドレスだけで行ってください。これは、プロバイダがユーザーがそのアドレスを管理していると確認した場合にのみ、アドレスを返します。未検証のアドレスは誰のものでもあり得ます。たとえば、任意のMicrosoft組織の管理者は、自分のアカウントの1つにユーザーのメールアドレスを設定できます。そのアドレスでリンクすると、管理者はそのユーザーとしてログインできるようになります。

連絡先アドレスなど、別の用途でアドレスが必要な場合は、`profile.Email`を読みます。これはプロバイダが検証しなかった場合でもアドレスを保持し、`profile.EmailVerified`はプロバイダが検証したかどうかを示します。

<a name="when-the-user-cancels"></a>
### ユーザーがキャンセルした場合

ユーザーがプロバイダの同意画面で拒否した場合、`social.User`は`social.ErrDenied`を返します。`web.Fail`に渡すと、`403`で応答します。ほとんどのアプリケーションは代わりにユーザーをログインページへ送り返します。コールバックハンドラで最初にそれをチェックします。

```go
profile, err := social.User(r, social.Provider(r.PathValue("provider")))
if errors.Is(err, social.ErrDenied) {
	return web.Redirect("/login")
}
if err != nil {
	return web.Fail(err)
}
```

その他のエラーは`web.Fail`に渡します。`social.ErrInvalidState`は、このセッションからのログインに属さないコールバック（たとえば、古いコールバックURLを再度開いた場合）に対して`403`になります。`*social.ProviderError`はプロバイダが失敗した場合の`502`で、Laravelがそれを報告するので、理由はログで確認できます。

<a name="access-scopes-and-optional-parameters"></a>
### アクセススコープと任意のパラメータ

各プロバイダはデフォルトでユーザーのプロフィールとメールアドレスを要求します。ユーザーのGitHubリポジトリへのアクセスなど、さらに多くを要求するには、スコープを指定して`social.RedirectWith`を呼び出します。スコープはデフォルトに追加されます。

```go
func ConnectGitHub(r *web.Request) *web.Response {
	return social.RedirectWith(r, social.GitHub, social.Options{Scopes: []string{"repo"}})
}
```

プロバイダによっては、リダイレクトに他のパラメータも受け付けます。たとえば、`prompt=select_account`は、ユーザーが1つのアカウントにしかログインしていなくても、GoogleとMicrosoftにアカウント選択画面を表示させます。

```go
return social.RedirectWith(r, social.Google, social.Options{
	Params: url.Values{"prompt": {"select_account"}},
})
```

`Params`に`state`、`scope`、`redirect_uri`を入れないでください。ソーシャルログインがそれらを自身で設定し、`RedirectWith`はそれらに対してpanicします。スコープを要求するには`Scopes`を使ってください。

<a name="dynamic-client-credentials"></a>
### 動的なクライアント認証情報

デフォルトでは、Laravelは各プロバイダのOAuth認証情報を`.env`ファイルから読み取ります。アプリケーションの各チームが独自のOAuthクライアントをデータベースに保存している場合は、実行時に認証情報を読み込めます。チームの`config.OAuthClient`を`social.RedirectWith`と`social.UserWith`の両方に渡します。

```go
options := social.Options{Client: &config.OAuthClient{
	ClientID:     team.GoogleClientID,
	ClientSecret: team.GoogleClientSecret,
	RedirectURI:  fmt.Sprintf("/auth/google/callback?team=%d", team.ID),
}}

// リダイレクト時
return social.RedirectWith(r, social.Google, options)

// コールバック時
profile, err := social.UserWith(r, social.Google, options)
if err != nil {
	return web.Fail(err)
}
```

`Client`を指定する場合、プロバイダのクライアントID、シークレット、リダイレクトURIは`.env`で未設定のままにできます。各コールバックURLは、クエリ文字列も含めてOAuthプロバイダに登録してください。

<a name="retrieving-user-details"></a>
## ユーザー詳細の取得

`social.User`は`*social.Profile`を返します。そのフィールドは次のとおりです。

| フィールド | 型 | 保持する内容 |
| --- | --- | --- |
| `Provider` | `social.Provider` | ユーザーがログインしたプロバイダ |
| `ID` | `string` | プロバイダ側でのユーザーのID。変わることはありません |
| `Name` | `string` | ユーザーのフルネーム |
| `Nickname` | `string` | ユーザーのユーザー名（たとえばGitHubのユーザー名）。GoogleとMicrosoftにはありません |
| `Email` | `string` | メールアドレス（プロバイダが検証したかどうかに関係なく） |
| `EmailVerified` | `bool` | プロバイダがユーザーが`Email`を所有していると検証したかどうか |
| `Avatar` | `string` | ユーザーの画像のURL。Microsoftは送信しません |
| `Token` | `social.Token` | ユーザーに代わってプロバイダのAPIを呼び出すためのアクセストークン |
| `Raw` | `map[string]any` | プロバイダがユーザーについて返したすべての情報 |

プロバイダが送らなかったフィールドは空です。`Token`フィールドの`social.Token`は、アクセストークン自体を`Access`に保持します。その`Refresh`と`ExpiresAt`フィールドはプロバイダが送ってきたときに設定され、`Scopes`はユーザーが許可したスコープを列挙します。`social.Token`を表示するとアクセストークンは隠れますが、JSONとしてエンコードすると隠れません。後でプロバイダのAPIを呼び出す必要がある場合は、`social.Token`を[暗号化カラム](encryption.md#encrypted-lists-and-structs)に保存します。これにはマイグレーションで`text`カラムが必要です（`table.Text("github_token").Nullable()`）。

```go
// models/user.go
package models

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/crypt"
)

type User struct {
	ID int64 `json:"id"`
	// …
	GitHubToken *crypt.Encrypted[social.Token] `json:"-" db:"github_token"`
}
```

`db`タグがカラム名を指定します。フィールド名をスネークケースにすると`git_hub_token`になるからです。コールバックで`profile.Token`を保存し、その後プロバイダのAPIを[HTTPクライアント](http-client.md)で呼び出す必要があるときは、トークンの`Access`を読みます。

```go
// 暗号化したトークンをコールバックで保存する
err := model.Update(r, user, db.Values{"github_token": profile.Token})

// 後で、プロバイダのAPIを呼び出すために復号したトークンを読む
if user.GitHubToken != nil {
	repos, err := httpclient.Token(user.GitHubToken.Value.Access).
		Get(r, "https://api.github.com/user/repos")
}
```

プロバイダが送るその他の内容については、コールバックで`Raw`を読みます。GoogleとMicrosoftでは、`Raw`はユーザーのIDトークンのクレームを保持します。GitHubでは、GitHubの`/user` APIのレスポンスを保持し、これにはユーザーの会社も含まれます。

```go
company, _ := profile.Raw["company"].(string)
```

<a name="restricting-logins-to-your-organization"></a>
### 組織へのログイン制限

自組織のMicrosoftアカウントだけにログインを許可するには、[`MICROSOFT_TENANT`](#microsoft)をテナントIDに設定します。するとMicrosoftはそれ以外の全員を拒否します。

Googleの場合は、`social.User`がプロフィールを返した直後に、コールバックハンドラでチェックが必要です。Google Workspaceアカウントは`hd`クレームにドメインを含みますが、個人アカウントにはありません。

```go
if profile.Provider == social.Google && profile.Raw["hd"] != "example.com" {
	return web.Abort(http.StatusForbidden)
}
```

[`Params`](#access-scopes-and-optional-parameters)に`"hd": {"example.com"}`を渡して、Googleのアカウント選択画面に自組織のアカウントだけを表示させることもできます。URLからパラメータを誰でも外せるので、チェックは残してください。

<a name="adding-providers"></a>
## プロバイダの追加

Google、GitHub、Microsoftに加えて、GitLab、Okta、Keycloakなど任意のOAuth 2.0プロバイダを任意の名前で登録できます。登録すると、`social.Redirect`、`social.User`、`FakeSocial`は組み込みプロバイダと同じstateとPKCEの検証でそのプロバイダ名を受け付けるので、ルート、コールバックハンドラ、テストは変更なしで動作します。プロバイダの開発者設定で`/auth/{provider}/callback`（たとえば`/auth/gitlab/callback`）をコールバックURLとして登録してください。

プロバイダを追加するには、`bootstrap/app.go`内のオプションの`Register`関数で、プロバイダの認可URL、トークンURL、ユーザー情報URLとともに`social.OAuth2`のエントリを登録します。`app.Env()`から設定を読むと、テストで`.env.testing`と`laraveltest.Env`が尊重されます。たとえば、次のコードはGitLabを登録し、`GITLAB_URL`でセルフホストのGitLabインスタンスを指定できるようにします。

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			gitlab := app.Env().String("GITLAB_URL", "https://gitlab.com")

			app.SocialProvider("gitlab", social.OAuth2{
				AuthorizeURL: gitlab + "/oauth/authorize",
				TokenURL:     gitlab + "/oauth/token",
				Scopes:       []string{"openid", "profile", "email"},
				ClientID:     app.Env().String("GITLAB_CLIENT_ID"),
				ClientSecret: app.Env().String("GITLAB_CLIENT_SECRET"),
				User:         social.UserInfo(gitlab + "/oauth/userinfo"),
			})

			return nil
		},
		// …
	}
}
```

```ini
GITLAB_URL=https://gitlab.example.com
GITLAB_CLIENT_ID=
GITLAB_CLIENT_SECRET=
```

`social.UserInfo`は標準のOpenID Connectユーザー情報エンドポイントを読み取ります。GitLab、Okta、Keycloak、Auth0などのプロバイダが対応しています。`sub`を`ID`に、`preferred_username`を`Nickname`に、`picture`を`Avatar`に、`name`、`email`、`email_verified`を`social.Profile`の対応するフィールドにマップします。エンドポイントが返すすべてのフィールドは`Raw`でも利用できます（たとえばGitLabの`groups`）。プロバイダが標準のOpenID Connectクレームを返すように、`Scopes`に`"openid"`を含めてください。

プロバイダの`ClientID`が空の場合、[動的なクライアント認証情報](#dynamic-client-credentials)を指定しない限り、そのルートは`404`レスポンスを返します。単一のログインで追加のスコープを要求するには、[`social.RedirectWith`](#access-scopes-and-optional-parameters)に渡します。

[パッケージ](packages.md)でプロバイダを配布する場合は、パッケージの`Register`メソッド内で`app.SocialProvider("gitlab", provider)`を登録します。アプリケーションの`Register`関数で登録したプロバイダは、パッケージのプロバイダとLaravel組み込みの`google`、`github`、`microsoft`プロバイダの両方より優先されます。

> [!WARNING]
> `VerifiedEmail`はプロバイダの`email_verified`フィールドを信頼します。顧客のOkta組織など、第三者が管理するプロバイダでは、その管理者がどのアドレスを検証済みとみなすかを決めます。[既存アカウントのリンク](#linking-existing-accounts)をメールアドレスで行うのは、管理者を信頼できるプロバイダだけにしてください。

<a name="reading-profiles-from-the-providers-api"></a>
### プロバイダAPIからのプロフィール読み取り

標準のOpenID Connectフィールドを返さないOAuth 2.0プロバイダもあります。たとえばDiscordは、ユーザーのハンドルを`username`で、メール検証状態を`verified`で返します。これらのプロバイダでは、アクセストークンを使ってユーザーのプロフィールを取得する`User`関数を指定します。

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.SocialProvider("discord", social.OAuth2{
		AuthorizeURL: "https://discord.com/oauth2/authorize",
		TokenURL:     "https://discord.com/api/oauth2/token",
		Scopes:       []string{"identify", "email"},
		ClientID:     app.Env().String("DISCORD_CLIENT_ID"),
		ClientSecret: app.Env().String("DISCORD_CLIENT_SECRET"),
		User:         sociallogin.DiscordUser,
	})

	return nil
},
```

`User`関数は[HTTPクライアント](http-client.md)でDiscordのAPIを呼び出し、レスポンスを`social.Profile`にマップします。

```go
// handlers/sociallogin/discord.go
package sociallogin

import (
	"context"

	"go.laravel.com/auth/social"
	"go.laravel.com/httpclient"
)

func DiscordUser(ctx context.Context, token social.Token) (*social.Profile, error) {
	res, err := httpclient.Token(token.Access).
		EnsureSuccessful().
		Get(ctx, "https://discord.com/api/users/@me")
	if err != nil {
		return nil, err
	}

	type discordUser struct {
		ID       string `json:"id"`
		Username string `json:"username"`
		Name     string `json:"global_name"`
		Email    string `json:"email"`
		Verified bool   `json:"verified"`
	}
	user, err := res.JSON[discordUser]()
	if err != nil {
		return nil, err
	}

	return &social.Profile{
		ID:            user.ID,
		Name:          user.Name,
		Nickname:      user.Username,
		Email:         user.Email,
		EmailVerified: user.Verified,
	}, nil
}
```

Laravelは返されたプロフィールの`Provider`と`Token`を自動的に設定します。`User`関数がエラーや空の`ID`を返した場合、ログインは`*social.ProviderError`で失敗し、`502`レスポンスを返します。`EmailVerified`は、プロバイダがユーザーがそのメールアドレスを所有していると明示的に確認した場合にのみ設定してください。[既存アカウントのリンク](#linking-existing-accounts)がこれに依存しています。

<a name="testing"></a>
## テスト

テストはGoogleにログインすべきではありません。テストクライアントの`FakeSocial`メソッドは、プロバイダとのログインをスキップするクライアントを返します。そのクライアントでは、`social.Redirect`はユーザーを偽のURLへ送り、`social.User`はプロバイダに問い合わせたりセッションを確認したりせずに、渡したプロフィールを返します。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/auth/social"
	"go.laravel.com/db"

	"app/tests"
)

func TestPeopleCanSignUpWithGoogle(t *testing.T) {
	client := tests.New(t)
	google := client.FakeSocial(social.Google, &social.Profile{
		ID:            "google-123",
		Name:          "Taylor Otwell",
		Email:         "taylor@laravel.com",
		EmailVerified: true,
	})

	google.Get("/auth/google/redirect").AssertRedirect("https://social.fake/google/authorize")
	google.Get("/auth/google/callback").AssertRedirect("/dashboard")

	client.Get("/dashboard").AssertOK()
	client.AssertDatabaseHas("users", db.Values{
		"email":       "taylor@laravel.com",
		"provider_id": "google-123",
	})
}
```

フェイククライアントは`client`とクッキーを共有するので、ログインしたユーザーは`client`のリクエストでもログイン状態のままです。

フェイクプロフィールの`Raw`は`nil`なので、それを読むコード（[`hd`チェック](#restricting-logins-to-your-organization)など）はクレームを見つけられず、ユーザーを拒否します。プロバイダが送るはずのクレームを`Raw`でフェイクプロフィールに設定してください。

```go
google := client.FakeSocial(social.Google, &social.Profile{
	ID:            "google-123",
	Email:         "taylor@example.com",
	EmailVerified: true,
	Raw:           map[string]any{"hd": "example.com"},
})
```

未検証のメールアドレスで届くユーザーをテストするには、`EmailVerified`をfalseのままにします。キャンセルするユーザーをテストするには、`FakeSocialDenied`を使います。このテストは、[ユーザーがキャンセルした場合](#when-the-user-cancels)のコールバックを期待するもので、そのコールバックはユーザーをログインページへ送り返します。

```go
client.FakeSocialDenied(social.Microsoft).Get("/auth/microsoft/callback").AssertRedirect("/login")
```
