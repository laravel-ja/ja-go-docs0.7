# API認証

- [イントロダクション](#introduction)
- [はじめに](#getting-started)
    - [トークンテーブル](#the-tokens-table)
- [トークンの発行](#issuing-tokens)
    - [トークンのスコープ](#token-scopes)
    - [トークンの有効期限](#token-expiration)
- [ルートの保護](#protecting-routes)
    - [スコープのチェック](#checking-scopes)
- [トークンの取り消し](#revoking-tokens)
    - [期限切れトークンのプルーニング](#pruning-expired-tokens)
- [モバイルアプリの認証](#mobile-apps)
    - [ログアウト](#logging-out)
- [シングルページアプリの認証](#single-page-apps)
    - [ログインとCSRF保護](#spa-logging-in)
    - [サブドメイン間でのセッション共有](#sharing-the-session)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

Laravelは、`routes/api.go`のルートを認証するための、組み込みの個人アクセストークンとクッキーに基づくセッション認証を提供します。モバイルアプリケーション、スクリプト、サードパーティのインテグレーション、独自のシングルページアプリのいずれから呼び出される場合でも、既存のユーザープロバイダと`auth.Authenticate`ミドルウェアを使用します。

GitHubの個人アクセストークンに着想を得たLaravelでは、OAuthの複雑さなしに、各ユーザーがアカウント設定画面から自分のアカウント用のAPIトークンを複数生成できます。トークンごとに実行できることを制限するスコープを付与でき、個々のトークンはいつでも取り消せます。トークンは単一のデータベーステーブルにハッシュとして保存され、受信リクエストは`Authorization: Bearer`ヘッダを通じて認証されます。

> [!NOTE]
> Laravelの組み込みの個人アクセストークンを使用する必要はありません。独自のAPIトークン形式、キーヘッダ、または署名付き認証情報のスキームを好む場合は、カスタムの[リクエストガード](authentication.md#stateless-authentication)を登録し、アプリケーションの要件に応じて受信APIリクエストを認証できます。

<a name="getting-started"></a>
## はじめに

個人アクセストークンを有効にするには、`bootstrap/app.go`の`Middleware`関数内で、`m.Tokens`を[セッションミドルウェア](authentication.md#the-session-middleware)と併せて`true`に設定します。トークンは既存の[データベース接続](database.md#configuration)とユーザープロバイダを自動的に再利用します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
	m.Tokens = true
	m.TokenPrefix = "acme_"
},
```

`TokenPrefix`フィールドは省略可能です。特徴的なプレフィックスを付けておくと、誰かが誤ってリポジトリにコミットしたトークンをシークレットスキャナに認識させられます。プレフィックスを変更しても、影響するのは新しいトークンだけです。

<a name="the-tokens-table"></a>
### トークンテーブル

次に、`personal_access_tokens`テーブルの[マイグレーション](migrations.md)を作成します。

```shell
laravel make:migration create_personal_access_tokens_table
```

`database/migrations`内の生成されたファイルの内容を次のコードに置き換えてから、`laravel migrate`を実行します。

```go
package migrations

import (
	"context"

	"go.laravel.com/auth"
)

func createPersonalAccessTokensTable(ctx context.Context) error {
	return auth.CreateTokensTable(ctx)
}
```

このマイグレーションは、ユーザーが整数型のIDを持っていることを前提としています。UUIDや別のテーブル名を使用する場合は、代わりにマイグレーションを自分で書き、`user_id`カラムとその外部キーをユーザーに合わせて調整できます。

```go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPersonalAccessTokensTable(ctx context.Context) error {
	return schema.Create(ctx, "personal_access_tokens", func(table *schema.Blueprint) {
		table.ID()

		table.ForeignID("user_id").Index().Constrained().CascadeOnDelete()

		table.String("name")
		table.Char("token").Length(64)
		table.Text("scopes")
		table.Timestamp("last_used_at").Nullable()
		table.Timestamp("expires_at").Nullable().Index()
		table.Timestamp("created_at")
	})
}
```

<a name="issuing-tokens"></a>
## トークンの発行

ユーザーがアカウント設定ページからAPIトークンを作成できるようにするには、`POST`ルートを`routes/web.go`に登録し、トークンの作成にブラウザセッションを必須にします。ハンドラでは、ログイン中のユーザーとトークンの名前を`auth.CreateToken`に渡します。

```go
type CreateToken struct {
	Name string `json:"name"`
}

func (CreateToken) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *CreateToken) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[CreateToken]()
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "plain_text_token", token.PlainText())

	return web.Back()
}
```

`auth.CreateToken`を呼び出すと、`auth.NewAccessToken`へのポインタが返ります。その`PlainText()`メソッドはトークン文字列を返し、`Token`フィールドは保存された`auth.PersonalAccessToken`を保持します。平文トークンを[`inertia.Flash`](inertia.md#flash-data)でフラッシュすると、設定ページでモーダルやバナーに一度だけ表示でき、ブラウザ履歴には保存されません。

Laravelは認証情報のSHA-256ハッシュを保存します。平文を取得できるのは`auth.NewAccessToken`だけなので、ページを離れる前に安全な場所へコピーするようユーザーに伝えてください。

<a name="token-scopes"></a>
### トークンのスコープ

デフォルトでは、個人アクセストークンにすべてのスコープが付与されます。トークンに許可することを制限したい場合は、作成時に`auth.WithScopes(...)`を渡します。

```go
token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name,
	auth.WithScopes("orders:read"),
)
if err != nil {
	return web.Fail(err)
}
```

スコープの名前は自分で決め、それを必要とするルート上や、ハンドラやポリシーの中で[チェック](#checking-scopes)します。

アカウント設定のUIでは、通常、利用可能なスコープをチェックボックスとして表示し、新しいトークンに付与する権限をユーザーに選ばせます。送信されたリストは、`auth.WithScopes`に渡す前にアプリケーションで許可しているスコープと照合してバリデーションしてください。

```go
type CreateToken struct {
	Name   string   `json:"name"`
	Scopes []string `json:"scopes"`
}

func (CreateToken) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *CreateToken) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Scopes, rule.Required, rule.Min(1),
			rule.Each(rule.Required, rule.Distinct,
				rule.In("orders:read", "orders:create", "orders:delete"))),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[CreateToken]()
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.CreateToken(r, models.CurrentUser(r), form.Name,
		auth.WithScopes(form.Scopes...),
	)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Flash(r, "plain_text_token", token.PlainText())

	return web.Back()
}
```

<a name="token-expiration"></a>
### トークンの有効期限

トークンは、ユーザーがパスワードを変更したりリセットしたりしても、取り消すまで機能し続けます。一時的なインテグレーションには、作成時にトークンの有効期間を設定できます。たとえば、次のトークンはユーザーが30日間にわたり注文をインポートできるようにします。

```go
token, err := auth.CreateToken(r, models.CurrentUser(r), "Trial import",
	auth.WithScopes("orders:create"),
	auth.ExpiresIn(30*24*time.Hour),
)
if err != nil {
	return web.Fail(err)
}
```

<a name="protecting-routes"></a>
## ルートの保護

`routes/api.go`のルートを保護するには、Webルートで使用しているのと同じ`auth.Authenticate`ミドルウェアを使用します。

```go
func API(route *routing.Router, cfg *config.Config) {
	route.Get("/user", me).Middleware(auth.Authenticate{})
}

func me(r *web.Request) *web.Response {
	return web.JSON(models.CurrentUser(r))
}
```

クライアントは、各リクエストでHTTPS経由で`Authorization`ヘッダにトークンを送信します。

```shell
curl https://example.com/api/user -H "Authorization: Bearer $TOKEN"
```

Laravelはトークンを検索し、その所有者をユーザープロバイダに問い合わせます。有効なトークンがあれば、セッションを開始しなくても`models.CurrentUser(r)`、`auth.User[models.User](ctx)`、`r.User[models.User]()`を通じてユーザーを利用できます。ベアラートークンでユーザーが`web`ルートにログインすることはありません。

Laravelが`401`レスポンスを返した場合、クライアントは`WWW-Authenticate`ヘッダを確認して次に何をするか決められます。値が`Bearer`であれば、クライアントにトークンの送信が求められています。クライアントが無効、期限切れ、または取り消し済みのトークンを送信した場合、ヘッダは`Bearer error="invalid_token"`になります。リクエストを再試行する前に、新しいトークンをユーザーに求めてください。

<a name="checking-scopes"></a>
### スコープのチェック

トークンに[スコープ](#token-scopes)を割り当てたら、`auth.RequireScopes`ミドルウェアを使ってルート上で直接それを強制できます。たとえば、読み取り専用のインテグレーションに注文の一覧表示を許可しつつ、新しい注文の作成は防ぎたいとします。リスト内のすべてのスコープを必須にするには`auth.RequireScopes`を、少なくとも1つを必須にするには`auth.RequireAnyScope`を使用します。

```go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/orders", orders.Index).
		Middleware(auth.RequireScopes("orders:read"))

	route.Post("/orders", orders.Store).
		Middleware(auth.RequireAnyScope("orders:create", "orders:admin"))
})
```

トークンに必要なスコープがない場合、Laravelは`403`レスポンスを返し、その`WWW-Authenticate`ヘッダでルートが要求するスコープをクライアントに伝えます。たとえば`Bearer error="insufficient_scope", scope="orders:read"`のようになります。スコープ付きルートにアクセスしたゲストには`401`レスポンスが返り、その`WWW-Authenticate`ヘッダも同じスコープを示します。

また、`auth.TokenCan(r, ...)`で認証済みユーザーの個々のスコープをチェックしたり（特定のユーザーには`auth.TokenCanFor(ctx, user, ...)`）、`auth.CurrentToken(r)`で現在のトークンを調べたりできます。

```go
if auth.TokenCan(r, "orders:create") {
	// …
}
```

スコープはトークンが所有者の代理として実行できることを制限するものなので、ユーザー自身の権限を検証するには引き続き[ポリシー](authorization.md)を使用してください。ブラウザセッションで認証されたリクエストでは、`auth.TokenCanFor(ctx, user, ...)`が常に`true`を返すため、同じポリシーでWeb UIとAPIルートの両方を保護できます。

```go
func UpdateOrder(order *models.Order) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		return auth.Allow(user.ID == order.UserID && auth.TokenCanFor(ctx, user, "orders:update"))
	}
}
```

<a name="revoking-tokens"></a>
## トークンの取り消し

ユーザーの設定ページでは、`auth.Tokens`でそのユーザーのトークンを一覧表示できます。

```go
tokens, err := auth.Tokens(r, models.CurrentUser(r))
if err != nil {
	return web.Fail(err)
}
```

これらのレコードは、認証情報やそのハッシュを公開することなく、InertiaページやJSONレスポンスへ渡せます。各レコードにはトークンのID、名前、スコープ、および`created_at`、`last_used_at`、`expires_at`のタイムスタンプが含まれます。Laravelは`last_used_at`を最大でも1分に1回しか更新しないため、ユーザーはどのデバイスがまだアクティブかを確認できます。

単一のトークンを取り消すには、ログイン中のユーザーを通じてそれを検索します。たとえば、`web`ルートの`DELETE /tokens/{id}`のハンドラは次のようになります。

```go
func Destroy(r *web.Request) *web.Response {
	if err := auth.Authenticated(r); err != nil {
		return web.Fail(err)
	}

	id, err := r.PathInt("id")
	if err != nil {
		return web.Fail(err)
	}

	token, err := auth.FindToken(r, models.CurrentUser(r), id)
	if err != nil {
		return web.Fail(err)
	}
	if token == nil {
		return web.Abort(404)
	}

	if err := token.Revoke(r); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

IDが別のユーザーに発行されたものであれば、`auth.FindToken`は`nil, nil`を返し、ハンドラは`404`で応答します。ユーザーに属するすべてのトークンを一度に取り消すには、`auth.RevokeAllTokens`を呼び出します。

```go
if _, err := auth.RevokeAllTokens(r, models.CurrentUser(r)); err != nil {
	return web.Fail(err)
}
```

<a name="pruning-expired-tokens"></a>
### 期限切れトークンのプルーニング

期限切れのトークンは即座に機能しなくなりますが、削除するまでデータベースに残ります。`auth:prune-tokens`コマンドは、期限切れから24時間以上経過したトークンを削除します。保持期間は`--hours`で変更できますし、`commands/schedule.go`でコマンドを毎日実行するよう[スケジュール](scheduling.md)することもできます。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("auth:prune-tokens").Daily()
}
```

<a name="mobile-apps"></a>
## モバイルアプリの認証

ユーザーにトークンを携帯電話へコピーしてもらう代わりに、メールアドレスとパスワードでサインインできるようにできます。`routes/api.go`にログインルートを、`auth.Authenticate`で保護されたルートの外側に登録します。Laravelは[パスワードの試行回数を制限](authentication.md#throttling-login-attempts)してくれます。

```go
route.Post("/tokens", tokens.Store)
```

アプリは、ユーザーが設定ページで見覚えのある名前（たとえば「Taylor's iPhone」）も送信する必要があります。

`auth.Validate`はメールアドレスとパスワードだけをチェックするため、アプリケーションが[二要素認証](two-factor-authentication.md)に対応している場合はオプションの`Code`フィールドを含めます。ユーザーが二要素認証を有効にしていて、リクエストにコードが含まれていなかった場合は、`{"two_factor": true}`で応答して、アプリが認証アプリまたはリカバリコードの入力を促し、`code`を付けてリクエストを再送信できるようにします。そのコードは`auth.VerifyTwoFactor(r, user, form.Code)`で検証します。

```go
type Login struct {
	Email      string `json:"email" transform:"lowercase"`
	Password   string `json:"password"`
	DeviceName string `json:"device_name"`
	Code       string `json:"code"`
}

func (f *Login) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required),
		rule.Field(&f.DeviceName, rule.Required, rule.Max(255)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[Login]()
	if err != nil {
		return web.Fail(err)
	}

	user, err := auth.Validate[models.User](r, form.Email, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	if auth.HasTwoFactor(user) {
		if form.Code == "" {
			return web.JSON(map[string]bool{"two_factor": true})
		}

		if _, err := auth.VerifyTwoFactor(r, user, form.Code); err != nil {
			return web.Fail(err)
		}
	}

	token, err := auth.CreateToken(r, user, form.DeviceName)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]string{"token": token.PlainText()})
}
```

`auth.VerifyTwoFactor`は認証アプリのコードとリカバリコードの両方をチェックし、コードを使用済みとして記録し、Webのチャレンジと同じ1分あたり5回の試行制限を適用します。認証情報やコードが無効な場合は`422`バリデーションエラーを返し、試行回数が多すぎる場合は`429`を返します。アプリがトークンを受け取ったら、デバイスの安全なストレージに保存し、以降のリクエストでは[ベアラートークン](#protecting-routes)として送信します。

<a name="logging-out"></a>
### ログアウト

ユーザーが携帯電話でログアウトするときは、その携帯電話が送信したトークンだけを取り消します。保護された`DELETE /tokens/current` APIルートのハンドラでは、`auth.CurrentToken(r)`で現在のトークンを取得します。

```go
func Destroy(r *web.Request) *web.Response {
	token := auth.CurrentToken(r)
	if token == nil {
		return web.Abort(401)
	}

	if err := token.Revoke(r); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

これでアプリはトークンのコピーを破棄できます。`auth.Logout(r)`を呼び出すとブラウザセッションが終了し、セッションを必要とするため、Webのログアウトルート用に取っておいてください。

<a name="single-page-apps"></a>
## シングルページアプリの認証

Laravel APIと通信する、Next.js、Nuxt.js、React、Vueなどのフロントエンドでシングルページアプリを構築している場合、個人アクセストークンは必要ありません。代わりに、Laravel組み込みのクッキーに基づくセッション認証でフロントエンドを認証できます。これは[CSRF保護](csrf.md)を提供し、認証情報をブラウザストレージへ保存しないようにします。

`routes/api.go`へのリクエストをフロントエンドのセッションクッキーで認証できるようにするには、`bootstrap/app.go`の`Middleware`関数で`m.StatefulAPI`を`true`に設定します。APIを呼び出すのが独自のフロントエンドだけである場合、`m.Tokens`を設定したり`personal_access_tokens`テーブルを作成したりする必要はありません。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(auth.Session[models.User]{})
	m.StatefulAPI = true
},
```

通常の[ログインルート](authentication.md#attempting-a-login)からユーザーをサインインさせ、APIルートを`auth.Authenticate`で保護します。ユーザーのセッションが期限切れになると、保護されたAPIルートは`401`レスポンスを返すため、フロントエンドはユーザーをログインページへリダイレクトできます。

<a name="spa-logging-in"></a>
### ログインとCSRF保護

フロントエンドがLaravelの`web`ルートでレンダリングされるのではなくLaravelとは別に配信される場合、ログインルートへPOSTする時点でブラウザにはまだCSRFクッキーがありません。`routes/web.go`に`GET`ルートを追加し、フロントエンドが最初にそれを呼び出して`XSRF-TOKEN`クッキーを受け取れるようにします。

```go
route.Get("/csrf-cookie", func(*web.Request) *web.Response {
	return web.NoContent()
})
```

HTTPクライアントを設定してクッキーを含め、状態を変更するリクエストでは、URLデコードした`XSRF-TOKEN`クッキーの値を`X-XSRF-TOKEN`ヘッダで送信します。`fetch`を使う場合は、ログイン認証情報をPOSTする前にCSRFクッキーをリクエストし、APIリクエストには`credentials: 'include'`を含めます。

```js
await fetch('https://api.example.com/csrf-cookie', {
	credentials: 'include',
});

const xsrfToken = decodeURIComponent(
	document.cookie
		.split('; ')
		.find((row) => row.startsWith('XSRF-TOKEN='))
		?.split('=')[1] ?? '',
);

await fetch('https://api.example.com/login', {
	method: 'POST',
	credentials: 'include',
	headers: {
		'Content-Type': 'application/json',
		'X-XSRF-TOKEN': xsrfToken,
	},
	body: JSON.stringify({ email, password }),
});

const orders = await fetch('https://api.example.com/api/orders', {
	credentials: 'include',
}).then((response) => response.json());
```

<a name="sharing-the-session"></a>
### サブドメイン間でのセッション共有

フロントエンドとAPIが同じオリジンを共有する場合は、セッションクッキーのドメインを未設定のままにできます。`app.example.com`が`api.example.com`を呼び出すといった別のサブドメインのフロントエンドでは、`SESSION_DOMAIN=.example.com`を`.env`で設定してサブドメイン間でクッキーを共有します。

`bootstrap/app.go`で、フロントエンドのオリジンを完全一致で許可し、`AllowCredentials`を`true`に設定し、ログイン、ログアウト、`/csrf-cookie`の各ルートを`api/*`と共に[CORSパス](routing.md#cors)に含めます。

```go
m.Replace(middleware.HandleCORS{
	Paths:            []string{"api/*", "csrf-cookie", "login", "logout"},
	AllowedOrigins:   []string{"https://app.example.com"},
	AllowCredentials: true,
})
```

> [!WARNING]
> クッキーを共有するのは、自分が管理しているサブドメインだけにしてください。一致するすべてのサブドメインがセッションクッキーを受け取ります。共用ホスティングでは、自分が所有するドメインを使用するか、アプリケーションとAPIの両方を同じホストから配信してください。

<a name="testing"></a>
## テスト

特定のスコープを持つトークンが呼び出せるルートをテストするには、[機能テスト](testing.md)で`ActingAs`と`WithScopes`を使用します。テストでトークンを作成する必要はありません。

```go
func TestTheExportCannotCreateOrders(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).
		WithScopes("orders:read").
		PostJSON("/api/orders", nil).
		AssertForbidden()
}
```

`WithScopes`を指定しない場合、ユーザーにはすべてのスコープが付与されます。
