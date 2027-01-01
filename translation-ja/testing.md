# テスト

- [イントロダクション](#introduction)
- [テストの作成](#writing-tests)
    - [テストの実行](#running-tests)
- [テストの設定](#configuring-your-tests)
- [リクエストの送信](#making-requests)
    - [名前付きルート](#named-routes)
    - [リクエストヘッダのカスタマイズ](#customizing-request-headers)
    - [入力の送信](#sending-input)
    - [ファイルのアップロード](#uploading-files)
    - [クッキーとセッション](#cookies-and-sessions)
    - [ユーザーとしての操作](#acting-as-a-user)
    - [リダイレクトの追跡](#following-redirects)
    - [元のページへのリダイレクト](#redirecting-back)
- [利用可能なアサート](#available-assertions)
    - [ステータスのアサート](#status-assertions)
    - [リダイレクトのアサート](#redirect-assertions)
    - [ヘッダとダウンロードのアサート](#header-and-download-assertions)
    - [コンテンツのアサート](#content-assertions)
    - [バリデーションのアサート](#validation-assertions)
    - [レスポンスを直接検査する](#inspecting-responses-directly)
- [JSON APIのテスト](#testing-json-apis)
    - [FluentなJSONアサート](#fluent-json-assertions)
- [Inertiaページのテスト](#testing-inertia-pages)
- [ビューのテスト](#testing-views)
- [headメタデータのテスト](#testing-head-metadata)
- [エラーのテスト](#testing-errors)
- [データベースのテスト](#testing-the-database)
    - [データベースのリフレッシュ](#refreshing-the-database)
    - [データベースのシード](#seeding-the-database)
    - [データベースのアサート](#database-assertions)
- [フェイク](#fakes)
- [依存関係の置き換え](#replacing-dependencies)
- [タイムトラベル](#time-travel)
- [コードを直接呼び出す](#calling-your-code-directly)
- [コンソールコマンドのテスト](#testing-console-commands)

<a name="introduction"></a>
## イントロダクション

Laravelはテストを念頭に置いて作られています。サーバを起動せずに、アプリケーションのミドルウェア、ルーティング、ハンドラを通じてHTTPリクエストを送信し、数行のコードでレスポンスを確認できます。

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestTheWelcomePageRenders(t *testing.T) {
	client := tests.New(t)

	client.Get("/").AssertOK()
}
```

このテストでは、`tests.New`がアプリケーションを構築し、そのクライアントを返します。`Get`はブラウザからのリクエストに相応しく、ミドルウェア、ルーティング、エラーハンドリングを通じて`GET`リクエストを送信し、`AssertOK`は`200`ステータスコードを確認します。リクエストを送信するテストはルート、ミドルウェア、ハンドラをまとめて確認するので、ほとんどのテストはこのテストのようになります。

ハンドラが[バックグラウンドの処理](context.md#background-work)を開始すると、その処理が終わった時点でリクエストが返るので、テストはその処理が行ったことを確認できます。

<a name="writing-tests"></a>
## テストの作成

Laravelのテストは普通のGoテストなので、普段のツールで実行できます。テストは名前が`Test`で始まる関数で、ファイル名は`_test.go`で終わります。

アプリケーションのテストは`tests/feature`ディレクトリの`feature_test`パッケージに置きます。新しいアプリケーションには、ウェルカムページを確認する`tests/feature/welcome_test.go`が最初から入っています。アプリケーションの各部分ごとに、その隣にファイルを追加します（例えば投稿の`posts_test.go`を追加します）。各テストは`tests.New`でアプリケーションを構築します。これは`tests/tests.go`で定義されています。

```go
package tests

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/bootstrap"
)

func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{
			"APP_ENV":              "testing",
			"APP_DEBUG":            "true",
			"BCRYPT_ROUNDS":        "4",
			"BROADCAST_CONNECTION": "discard",
			"CACHE_STORE":          "memory",
			"FEATURE_STORE":        "memory",
			"INERTIA_SSR":          "false",
			"MAIL_MAILER":          "log",
			"OTEL_SDK_DISABLED":    "true",
			"QUEUE_CONNECTION":     "sync",
			"SESSION_DRIVER":       "memory",
			"SMS_SENDER":           "log",
			"WORKFLOW_STORE":       "memory",
		}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

`laraveltest.New`は`main.go`と同じように、[`bootstrap.Options`](structure.md#configuring-your-application)から[サービス](services.md)を含めてアプリケーションを構築します。`with`の各オプションは1つのテストのためにアプリケーションを変更します（例えば[`laraveltest.FakeDisk("public")`](filesystem.md#testing)）。アプリケーションの`tests.New`は[`RefreshDatabase`](#refreshing-the-database)を追加するので、各テストは専用のデータベースを手に入れます。すべてのテストが必要とするものは`tests.New`に置き、各テストは変更するものだけを挙げるようにします。ジョブ、リスナ、コマンドのテストも`tests.New`を使うので、これらも`tests/feature`に属します。

値を計算するだけのコード（例えば注文の価格を計算する関数）はアプリケーションを必要としません。同じパッケージのコードの隣に、普通のGoテストとして書いてテストします。

```go
package orders

import "testing"

func TestShippingIsFreeOverFiftyDollars(t *testing.T) {
	if got := Shipping(Order{Subtotal: 6000}); got != 0 {
		t.Errorf("shipping was %d, want 0", got)
	}
}
```

アサートが失敗すると、期待したことと受け取ったレスポンスを添えてテストに失敗を報告し、テストは続行します。各アサートはレスポンスを返すので、連結できます。

```go
client.Get("/").AssertOK().AssertSee("Laravel").AssertHeader("Content-Type", "text/html; charset=utf-8")
```

`tests.New`の各呼び出しは、独自のサービス、クロック、セッション、設定を持つ新しいアプリケーションを構築するので、あるテストが他のテストの見えるものを変えることはなく、テストは`t.Parallel()`で並行実行できます。

<a name="running-tests"></a>
### テストの実行

Goのテストランナーでテストを実行します。一部だけを実行するには、パッケージを指定し、テスト名の一部に一致するパターンを渡します。

```shell
go test ./...

go test ./tests/feature -run Invitations
```

テスト対象のアプリケーションはテストにログを出力するので、失敗したテストは送信した各リクエストとアプリケーションが報告した各エラーを表示します。パスするテストのログも見るには`-v`を渡します。CIサーバでは、`-race`を追加してGoのレース検出器付きでテストを実行します。これはロックなしでデータを共有するハンドラを見つけます。

<a name="configuring-your-tests"></a>
## テストの設定

`laraveltest.New`は`.env`ファイルを読み込み（シェルで設定された変数が優先されます）、`APP_ENV`を`testing`に設定し、`tests/tests.go`の`laraveltest.Env`で渡されたオーバーライドを適用します。`tests/tests.go`がオーバーライドしない`.env`の変数は、`DATABASE_URL`やアプリケーション独自のAPIキーなど、通常どおり有効になります。

`.env`の変数が存在しないか空の場合（例えば、`.env`ファイルのないCIでの`APP_KEY`）、`laraveltest.New`は新しい`APP_KEY`と、`tests/tests.go`が設定するのと同じ高速なメモリ内フォールバックを埋めて、テストが引き続き実行できるようにします。

すべてのテストについて変数を変更するには、`tests/tests.go`の`laraveltest.Env`にエントリを追加または編集します。`tests/tests.go`のオーバーライドではなく`.env`の値が有効になるようにするには（例えば、`.env`で設定されたRedisキャッシュに対してテストする場合）、そのエントリを`tests/tests.go`から取り除きます。

プロジェクトのルートに`.env.testing`ファイルを作成することもできます。`.env.testing`が存在する場合、`laraveltest.New`は`.env`の代わりにそれを読み込み、`tests/tests.go`のオーバーライドはその上に引き続き適用されます。

1つのテストだけで変数をオーバーライドするには、`tests.New`に`laraveltest.Env`を渡します。後の`laraveltest.Env`オプションは前のものの上に重ねられ、Laravelの設定と、[サービス](services.md)や[パッケージ](packages.md#testing-packages)が読む設定の両方を構成します。例えば、このテストは本番環境と同じように、デバッグモードをオフにしてページを確認します。

```go
func TestErrorsHideTheirDetailsInProduction(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_DEBUG": "false",
	}))

	client.Get("/reports/broken").AssertStatus(500).AssertDontSee("connection refused")
}
```

同じオプションは、独自のサービスが`services.New`の`env`から読む変数も設定します。

```go
func TestPricesAreShownInEuros(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"BILLING_CURRENCY": "eur",
	}))

	client.Get("/pricing").AssertSee("€")
}
```

`.env`から継承した変数を1つのテストでクリアするには、空文字列（`"STRIPE_KEY": ""`）を渡します。

<a name="making-requests"></a>
## リクエストの送信

クライアントはHTTPメソッドごとにメソッドを持ちます。それぞれがクエリ文字列を含んでもよいパスを受け取り、[アサート](#available-assertions)を連結できるよう`*webtest.Response`を返します。

```go
func TestPostsAreListed(t *testing.T) {
	client := tests.New(t)

	client.Get("/posts?page=2").AssertOK().AssertSee("Posts")
}
```

`Post`、`Put`、`Patch`は送信するフォームを受け取り、`Delete`と`Head`はパスのみを受け取ります。クライアントは独自のページに対してブラウザがするように、各リクエストに`Sec-Fetch-Site: same-origin`を送信するので、そのリクエストはトークンなしで[CSRF保護](csrf.md)を通過します。

<a name="named-routes"></a>
### 名前付きルート

名前付きルートを訪問するには`client.GetRoute`を使います。1つのパラメータを持つルートには、モデルまたはそのキーを渡します。URL自体が必要な場合は、`client.Route`、`client.SignedRoute`、`client.TemporarySignedRoute`を使います。それぞれ、ルート名またはパラメータが無効ならテストを失敗させます。

```go
post := client.Create(factories.Post)

client.GetRoute("posts.show", &post).AssertOK()

link := client.TemporarySignedRoute("invitations.accept", time.Hour, &invitation)
client.Get(link).AssertOK()
```

`client.GetRoute("posts.show", "post", &post)`や`client.Route("posts.show", "post", &post)`のように、パラメータ名を明示的に渡すこともできます。クライアントは`urls.Route`と同じ[ルートパラメータ](urls.md#route-parameters)を受け付け、複数のモデルも含みます。例えば、`Post`と`Comment`で`/posts/{post}/comments/{comment}`を訪問するには、次のようにします。

```go
client.GetRoute("comments.show", &post, &comment).AssertOK()
```

<a name="customizing-request-headers"></a>
### リクエストヘッダのカスタマイズ

`WithHeader`は、すべてのリクエストでヘッダを送信するクライアントを返します。

```go
client.WithHeader("Accept-Language", "fr").Get("/").AssertSee("Bienvenue")
```

ベアラートークンでAPIリクエストを認証するには、`Authorization`ヘッダを設定する`WithToken`を呼びます。

```go
client.WithToken("test-token").GetJSON("/api/user").AssertOK()
```

`WithHeader`や`WithToken`が返すクライアントは、元のクライアントとクッキーを共有するので、セッションを失わずに1つのリクエストだけにヘッダを追加できます。

リクエストは`192.0.2.1`のアドレスから送信されます。[信頼されたプロキシ](middleware.md#trusting-proxies)や[レート制限](rate-limiting.md#testing)をテストするときなど、別のIPアドレスから送るには`WithIP`を使います。

```go
client.WithIP("203.0.113.7").Post("/login", nil).AssertRedirect("/login")
```

<a name="sending-input"></a>
### 入力の送信

`Post`、`Put`、`Patch`はブラウザがフォームを送信するようにフォームを送るので、バリデーションに失敗したフォームはエラーを添えて元のページへリダイレクトします。フォームはフォームフィールドのための標準ライブラリの型である`url.Values`で、`nil`は入力を送りません。代わりにAPIへJSONを送るには、[JSON APIのテスト](#testing-json-apis)で扱う`PostJSON`、`PutJSON`、`PatchJSON`を使います。

```go
func TestUsersCanSignUp(t *testing.T) {
	client := tests.New(t)

	client.Post("/sign-up", url.Values{
		"name":                  {"Taylor"},
		"email":                 {"taylor@laravel.com"},
		"password":              {"secret123"},
		"password_confirmation": {"secret123"},
	}).AssertRedirect("/dashboard")

	client.PostJSON("/api/users", map[string]any{"name": "Abigail", "email": "abigail@laravel.com"}).
		AssertCreated()
}
```

書いたとおりの生のボディ（署名されたWebhookペイロードなど）を送るには、コンテンツタイプとバイトを添えて`PostBody`、`PutBody`、`PatchBody`を使います。

```go
client.WithHeader("Stripe-Signature", signature).
	PostBody("/webhooks/stripe", "application/json", []byte(`{"type": "invoice.paid"}`)).
	AssertOK()
```

その他のHTTPメソッドやカスタムのリクエスト設定には、`httptest.NewRequest`で`*http.Request`を構築し、`Do`で送ります。

```go
request := httptest.NewRequest("POST", "/webhooks/stripe", strings.NewReader(`{"type": "invoice.paid"}`))
request.Header.Set("Content-Type", "application/json")

client.Do(request).AssertOK()
```

<a name="uploading-files"></a>
### ファイルのアップロード

ファイルアップロードをテストするには`Upload`を呼びます。これは渡したフィールドとファイルでマルチパートフォームを`POST`リクエストで送ります。`webtest.File`はフォームフィールド名、ファイル、ファイルの内容を指定し、内容は`testdata`ディレクトリのフィクスチャから読めます。

```go
png, err := os.ReadFile("testdata/avatar.png")
if err != nil {
	t.Fatal(err)
}

client.Upload("/profile/avatar", url.Values{"caption": {"Me"}}, webtest.File{
	Field:   "avatar",
	Name:    "avatar.png",
	Content: png,
}).AssertRedirect("/profile")
```

リポジトリにフィクスチャファイルを置かずにサイズ制限や画像アップロードをテストするには、そのサイズのファイルを作る`webtest.FakeFile(field, name, kilobytes)`、またはその寸法の有効なPNGを作る`webtest.FakeImage(field, name, width, height)`を使います。

```go
client.Upload("/profile/avatar", nil, webtest.FakeImage("avatar", "avatar.png", 640, 480)).
	AssertRedirect("/profile")

client.Upload("/documents", nil, webtest.FakeFile("document", "report.pdf", 6000)).
	AssertInvalid("document")
```

`FakeFile`はファイルをゼロで埋めるので、ファイルの中身を確認するバリデーションルール（`rule.Image`と`rule.Mimes`）はそれを拒否します。

<a name="cookies-and-sessions"></a>
### クッキーとセッション

クライアントは受け取ったクッキーを保持し、ブラウザがするように後のリクエストで送ります。そのため1つのテストで訪問者を複数のリクエストにわたって追え、セッションはリクエストごとに次へ引き継がれます。

```go
func TestTheCartRemembersItsItems(t *testing.T) {
	client := tests.New(t)

	client.Post("/cart", url.Values{"product": {"42"}}).AssertRedirect("/cart")

	client.Get("/cart").AssertOK().AssertSee("1 item")
}
```

各テストはセッションなしで始まります。すでにデータの入ったセッションで始める（前のページが保存したクーポンなど）には、`WithSession`を呼びます。その後、`AssertSessionHas`と`AssertSessionMissing`でハンドラが保存したもの、または[フラッシュした](session.md#flash-data)ものを確認します。

```go
client.WithSession(map[string]any{"coupon": "WELCOME10"}).
	Post("/checkout", nil).
	AssertRedirect("/orders").
	AssertSessionHas("status", "Order placed!").
	AssertSessionMissing("coupon")
```

セッションのキーはドット記法（`settings.theme`）を使えます。キーに値があることだけを確認するには`AssertSessionPresent`、独自の関数で値を確認するには`AssertSessionWhere`を使い、関数の引数の型は値を読み取る型になります。

```go
client.Post("/cart", url.Values{"product": {"7"}}).
	AssertSessionPresent("cart").
	AssertSessionWhere("cart", func(cart []int) bool { return slices.Contains(cart, 7) })
```

セッションのアサートは、`routes/web.go`のルートのように、セッションミドルウェアを実行するルートでのみ動作します。

独自のクッキーを送るには、ルートが[クッキーを暗号化する](cookies.md#cookies-and-encryption)場合でも、`WithCookie`に平文の値を渡して呼びます。レスポンスでは、`AssertCookie`が暗号化前にアプリケーションが設定したクッキーの値を確認し、`AssertCookieExpired`はレスポンスがクッキーを削除することを確認します。`AssertCookiePresent`と`AssertCookieMissing`はレスポンスがクッキーを設定するかどうか自体を確認します。

```go
client.WithCookie("theme", "dark").Get("/").AssertSee("dark")

client.Post("/theme", url.Values{"theme": {"dark"}}).AssertCookie("theme", "dark")

client.Post("/tour/dismiss", nil).AssertCookieExpired("tour")
```

クライアントは1つのブラウザとして振る舞います。`WithHeader`、`WithCookie`、`From`、`ActingAs`でクライアントから作ったすべてのクライアントは、そのクッキーを共有し、したがってセッションも共有します。2人目の訪問者、または同じユーザーの2台目の端末を追うには、`NewBrowser`を呼びます。これは同じアプリケーション、同じデータベース、クロック、フェイクを持ち、独自のクッキージャーを持つクライアントを返します。例えば、このテストはパスワードの変更が他の端末でユーザーをログアウトさせることを確認します。

```go
func TestChangingThePasswordLogsOutOtherDevices(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Email = "taylor@laravel.com" })
	login := url.Values{"email": {"taylor@laravel.com"}, "password": {"password"}}

	laptop := client
	laptop.Post("/login", login).AssertAuthenticated()
	phone := client.NewBrowser()
	phone.Post("/login", login).AssertAuthenticated()

	laptop.Put("/settings/password", url.Values{
		"current_password":      {"password"},
		"password":              {"new-password"},
		"password_confirmation": {"new-password"},
	}).AssertValid()

	laptop.Get("/dashboard").AssertOK()
	phone.Get("/dashboard").AssertRedirect("/login")
}
```

`tests.New`を2回呼んでも2つ目のブラウザにはなりません。独自の暗号化キー、データベーストランザクション、クロックを持つ別のアプリケーションを構築します。

<a name="acting-as-a-user"></a>
### ユーザーとしての操作

アプリケーションのほとんどのページは、ダッシュボードのようにログインしたユーザー向けです。ユーザーとしてリクエストを送るには、[ファクトリ](factories.md)でユーザーを作成し、`ActingAs`に渡します。このメソッドはそのユーザーのリクエストを行うクライアントを返します。

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestUsersSeeTheirDashboard(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.ActingAs(&user).Get("/dashboard").AssertOK()
}
```

ログイン、登録、ログアウトのリクエストの後に誰がログインしているかを確認するには、`AssertAuthenticated`、`AssertAuthenticatedAs(&user)`、`AssertGuest`を使います。これらはリクエストが残したセッションを読むので、ハンドラがユーザーをログインさせない限り、`ActingAs`で送ったリクエストはゲストのものとして扱われます。ファクトリのユーザーはパスワード`password`を持ちます。

```go
client.Post("/login", url.Values{"email": {user.Email}, "password": {"password"}}).
	AssertRedirect("/dashboard").
	AssertAuthenticatedAs(&user)

client.NewBrowser().Post("/login", url.Values{"email": {user.Email}, "password": {"wrong"}}).
	AssertGuest()
```

詳しくは、認証ガイドの[テスト](authentication.md#testing)の節を参照してください。

<a name="following-redirects"></a>
### リダイレクトの追跡

フォームはたいていリダイレクトで応答し、訪問者はリダイレクト先のページを見ます。クライアントはブラウザがするように各リダイレクトを追跡し、受け取ったクッキーで`GET`リクエストを送るので、1つのリクエストで両方の手順を確認できます。`AssertRedirect`は送ったリクエストがどこへリダイレクトしたかを確認し、その後のアサートは訪問者がたどり着くページを確認します。これには[フラッシュメッセージ](session.md#flash-data)も含みます。

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).
	AssertRedirect("/posts").
	AssertOK().
	AssertSee("Post created!")
```

バリデーションとセッションのアサートは、クライアントがリダイレクトを追跡する前、送ったリクエストが残した状態のセッションを読むので、フラッシュされたエラーとデータを引き続き見ることができます。

クライアントは決済プロバイダのチェックアウトなど、別サイトへのリダイレクトで止まり、そのリダイレクトを`AssertRedirect`で確認するために返します。リダイレクト自体のステータスやヘッダを確認するには、`WithoutRedirects`でリクエストを送ります。

```go
client.WithoutRedirects().Post("/posts", url.Values{"title": {"Hello"}}).
	AssertFound().
	AssertHeader("Location", "/posts")
```

<a name="redirecting-back"></a>
### 元のページへのリダイレクト

バリデーションに失敗したフォームはブラウザを元のページへ送り返し、エラーと送られた入力データをフラッシュします。リクエストがどのページから来たかを`From`でテストクライアントに伝え、`AssertRedirectBackWithErrors`でリダイレクトを確認します。

```go
func TestSignUpsNeedAValidEmail(t *testing.T) {
	client := tests.New(t)

	form := url.Values{"name": {"Taylor"}, "email": {"taylor"}, "password": {"secret123"}}

	client.From("/sign-up").Post("/sign-up", form).
		AssertRedirectBackWithErrors("email").
		AssertSessionHasInput("email", "taylor").
		AssertSessionMissingInput("password")
}
```

`From`はリクエストの`Referer`ヘッダを設定します。`AssertRedirectBack`はリダイレクトだけを確認し、`AssertRedirectBackWithoutErrors`はバリデーションの成功も確認します。`AssertSessionHasInput`は次のページのフォームが表示する[以前の入力](validation.md#errors-and-old-input)を確認し、パスワードフィールドはフラッシュされません。

<a name="available-assertions"></a>
## 利用可能なアサート

レスポンスの各アサートはレスポンスを返すので、複数の確認を連結できます。下記のアサート以外にも、[クッキーとセッション](#cookies-and-sessions)、[認証](#acting-as-a-user)、[JSON](#testing-json-apis)、[Inertia](#testing-inertia-pages)、[ビュー](#testing-views)、[headメタデータ](#testing-head-metadata)、[エラー](#testing-errors)の専用の節があります。

<a name="status-assertions"></a>
### ステータスのアサート

ステータスコードを指定して`AssertStatus`を使うか、一般的なHTTPステータスの名前付きアサートのいずれかを呼びます。

```go
client.Get("/posts").AssertOK()
client.PostJSON("/api/posts", map[string]any{"title": "Hello"}).AssertCreated()
client.Delete("/api/posts/1").AssertNoContent()
client.Get("/missing").AssertNotFound()
client.Get("/custom").AssertStatus(http.StatusTeapot)
```

| アサート | 確認内容 |
| --- | --- |
| `AssertStatus(status)` | 正確なステータスコード |
| `AssertOK()`, `AssertCreated()`, `AssertAccepted()`, `AssertNoContent()` | 空のボディで`200`、`201`、`202`、`204` |
| `AssertSuccessful()`, `AssertClientError()`, `AssertServerError()` | 任意の`2xx`、`4xx`、`5xx`ステータス |
| `AssertBadRequest()`, `AssertUnauthorized()`, `AssertPaymentRequired()`, `AssertForbidden()`, `AssertNotFound()` | `400`、`401`、`402`、`403`、`404` |
| `AssertMethodNotAllowed()`, `AssertNotAcceptable()`, `AssertRequestTimeout()`, `AssertConflict()`, `AssertGone()` | `405`、`406`、`408`、`409`、`410` |
| `AssertUnsupportedMediaType()`, `AssertUnprocessable()`, `AssertFailedDependency()`, `AssertTooManyRequests()` | `415`、`422`、`424`、`429` |
| `AssertInternalServerError()`, `AssertServiceUnavailable()` | `500`、`503` |

<a name="redirect-assertions"></a>
### リダイレクトのアサート

リクエストがどこへリダイレクトしたかを確認するには、パスまたはURLを`AssertRedirect`に渡します。名前付きルートへリダイレクトしたことを確認するには、[`urls.Route`](urls.md)が受け取るのと同じように、ルート名とパラメータを`AssertRedirectToRoute`に渡します。`AssertRedirectToSignedRoute`は、URLに有効で期限切れでない[署名](urls.md#signed-urls)があることも確認します。

```go
client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

client.Post("/orders", url.Values{"plan": {"pro"}}).AssertRedirectToRoute("orders.show", "order", 1)

client.Post("/invitations", url.Values{"email": {"abigail@laravel.com"}}).
	AssertRedirectToSignedRoute("invitations.accept", "invitation", 7)
```

| アサート | 確認内容 |
| --- | --- |
| `AssertRedirect(location)`, `AssertRedirectContains(text)` | 送ったリクエストがそのパスまたはURLへ、またはテキストを含むロケーションへリダイレクトしたこと |
| `AssertRedirectToRoute(name, params...)` | 名前付きルートへのリダイレクト |
| `AssertRedirectToSignedRoute(name, params...)` | 名前付きルートの有効な[署名付きURL](urls.md#signed-urls)へのリダイレクト |
| `AssertRedirectBack()`, `AssertRedirectBackWithErrors(fields...)`, `AssertRedirectBackWithoutErrors()` | リクエストの[元のページ](#redirecting-back)へのリダイレクト |
| `AssertMovedPermanently()`, `AssertFound()`, `AssertNotModified()`, `AssertTemporaryRedirect()`, `AssertPermanentRedirect()` | `301`、`302`、`304`、`307`、`308`。これらは[リダイレクトを追跡しない](#following-redirects)場合にのみ見えます |

<a name="header-and-download-assertions"></a>
### ヘッダとダウンロードのアサート

レスポンスのヘッダを確認したり、レスポンスがファイルをダウンロードすることを確認したりするには、ヘッダとダウンロードのアサートを使います。

```go
client.Get("/api/posts").
	AssertHeader("X-Request-Id", "req_123").
	AssertHeaderContains("Cache-Control", "no-store").
	AssertHeaderPresent("ETag").
	AssertHeaderMissing("X-Powered-By")

client.Get("/invoices/1/download").AssertOK().AssertDownload("invoice-1.pdf")
```

| アサート | 確認内容 |
| --- | --- |
| `AssertHeader(key, value)`, `AssertHeaderContains(key, text)` | ヘッダの正確な値、またはその一部 |
| `AssertHeaderPresent(key)`, `AssertHeaderMissing(key)` | レスポンスがそのヘッダを持つこと、または持たないこと |
| `AssertDownload(name)` | レスポンスがその名前のファイルをダウンロードすること |

<a name="content-assertions"></a>
### コンテンツのアサート

レスポンスのボディのテキストやHTMLを確認するには、コンテンツのアサートを使います。

```go
client.Get("/posts").
	AssertOK().
	AssertSee("Taylor's Post").
	AssertDontSee("Draft Post").
	AssertSeeInOrder("First Post", "Second Post").
	AssertSeeHTML("<h1>Posts</h1>")
```

| アサート | 確認内容 |
| --- | --- |
| `AssertSee(text)`, `AssertDontSee(text)` | ボディがテキストを含むこと、または含まないこと（書かれたまま、またはテンプレートがエスケープしたまま） |
| `AssertSeeInOrder(texts...)` | ボディがテキストを順に含むこと |
| `AssertSeeText(text)`, `AssertDontSeeText(text)` | ボディのテキストがテキストを含むこと（または含まないこと）。タグを無視し、文字参照をデコードし、空白を畳みます。タグが先に取り除かれるので、マークアップがないことをアサートするには`AssertDontSeeHTML`を使います |
| `AssertSeeTextInOrder(texts...)` | ボディのテキストが各文字列を順に含むこと |
| `AssertSeeHTML(markup)`, `AssertDontSeeHTML(markup)` | ボディがマークアップを書かれたとおり正確に含むこと、または含まないこと |

<a name="validation-assertions"></a>
### バリデーションのアサート

どのフィールドがバリデーションに失敗または成功したかを確認するには、バリデーションのアサートを使います。これらは`422`のJSONレスポンスから、またはフォームが送り返された場合はセッションからエラーを読みます。

```go
client.Post("/sign-up", url.Values{"name": {"Taylor"}, "email": {"not-an-email"}}).
	AssertInvalid("email", "password").
	AssertValid("name").
	AssertInvalidMessage("email", "valid email")

client.Post("/settings/password", url.Values{"password": {"short"}}).
	AssertInvalidIn("password", "password")
```

| アサート | 確認内容 |
| --- | --- |
| `AssertInvalid(fields...)` | 各フィールドにエラーがあってバリデーションが失敗したこと |
| `AssertValid(fields...)` | どのフィールドにもエラーがないこと、またはフィールドを指定しなければバリデーションが成功したこと |
| `AssertInvalidMessage(field, text)` | そのフィールドのエラーメッセージの1つがテキストを含むこと |
| `AssertInvalidIn(bag, fields...)`, `AssertInvalidMessageIn(bag, field, text)`, `AssertValidIn(bag, fields...)` | エラーを[名前付きバッグ](validation.md#pages-with-several-forms)に置くフォームに対する、同じ確認 |

<a name="inspecting-responses-directly"></a>
### レスポンスを直接検査する

アサートがカバーしない確認には、レスポンスの`Status`、`Header`、`Body`フィールドを読み、他のGoテストのよう`t.Errorf`で報告します。`Cookie(name)`はレスポンスが設定したクッキーを復号した値で返し、`JSON[T]()`はボディを型`T`の値にデコードします。`Request`フィールドは、どのルートが応答したかも含め、アプリケーションが受け取ったままのリクエストを保持します。

```go
res := client.Get("/users/7").AssertOK()

if name := res.Request.Route().Name; name != "users.show" {
	t.Errorf("the route was %q", name)
}

t.Log(res.Body)
```

Goはテストがログを出力した内容を、テストが失敗したときか、`go test`に`-v`を渡したときだけ表示します。

<a name="testing-json-apis"></a>
## JSON APIのテスト

`GetJSON`はJSONを求める`GET`リクエストを送ります。`PostJSON`、`PutJSON`、`PatchJSON`も同様に、あなたの値（構造体やマップなど）をJSONボディとして送ります。`DeleteJSON`はJSONを求める`DELETE`リクエストを、オプションのJSONボディとともに送ります。

`AssertJSON`はボディが値を含むことを確認します。気になるフィールドまで構造を写し、Laravelは挙げていないオブジェクトのキー（`id`、`email`、`meta`）と、挙げた項目より後のリストの項目を無視します。リストの項目は最初から順に比較されます。例えば、`/api/users`が次のように返すとします。

```json
{
	"data": [
		{ "id": 1, "name": "Taylor", "email": "taylor@laravel.com" },
		{ "id": 2, "name": "Abigail", "email": "abigail@laravel.com" }
	],
	"meta": { "total": 2 }
}
```

確認したいキーだけを挙げる必要があります。

```go
func TestUsersAreListed(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users").AssertOK().AssertJSON(map[string]any{
		"data": []any{
			map[string]any{"name": "Taylor"},
			map[string]any{"name": "Abigail"},
		},
	})
}
```

アサートが失敗すると、失敗はJSONが最初に異なる場所（例えば`data.1.name`）を示します。

ドットパスで1つの値を確認するには`AssertJSONPath`を呼びます。パスのセグメントはオブジェクトのキーとリストのインデックスなので、`data.0.name`は最初のユーザーの名前を読みます。リストやオブジェクトの項目数を数えるには`AssertJSONCount`を使い、パス`""`はボディ自体を数えます。

```go
client.GetJSON("/api/users").
	AssertJSONPath("data.0.name", "Taylor").
	AssertJSONCount("data", 2)
```

独自のコードで値を確認するには`AssertJSONPathWhere`に関数を渡し、その引数の型は値を読み取る型になります。パスに値がないことを確認するには`AssertJSONMissingPath`を使います。

```go
client.GetJSON("/api/users").
	AssertJSONPathWhere("meta.total", func(total int) bool { return total >= 2 }).
	AssertJSONMissingPath("data.0.password")
```

ボディ全体を、他のキーや項目なしで一致させるには`AssertExactJSON`を、任意の順序のリストを受け入れるには`AssertSimilarJSON`を使います。

`AssertJSON`がボディの先頭から一致させるのに対し、`AssertJSONFragment`はオブジェクトがボディのどこかに現れることを（リストの1ユーザーのように）確認し、`AssertJSONMissing`はそれがどこにも現れないことを確認します。

```go
client.GetJSON("/api/users").
	AssertJSONFragment(map[string]any{"name": "Taylor", "role": "admin"}).
	AssertJSONMissing(map[string]any{"name": "Jess"})
```

値を固定せずにボディのキーと入れ子を確認するには`AssertJSONStructure`を使います。リストは必須のキーを並べ、マップは各キーの値の構造を与え、キー`*`はリストの各項目の構造を与えます。

```go
client.GetJSON("/api/users").AssertJSONStructure(map[string]any{
	"data": map[string]any{"*": []any{"id", "name", map[string]any{"team": []any{"id", "name"}}}},
	"meta": []any{"total"},
})
```

構造が挙げていないキーもテストを失敗させるべきなら`AssertExactJSONStructure`を使います。

ボディを独自の型として扱うには`JSON[T]()`でデコードします。ボディがその型の有効なJSONでないとき、テストを失敗させます。フィールドは名前が完全に一致するキーだけに一致するので、各フィールドに`json`タグを付けてください。

```go
type usersResponse struct {
	Data []struct {
		Name string `json:"name"`
	} `json:"data"`
}

body := client.GetJSON("/api/users").AssertOK().JSON[usersResponse]()
```

<a name="fluent-json-assertions"></a>
### FluentなJSONアサート

APIレスポンスは、モデルに追加された機密カラムなど、誰も送るつもりがなかったフィールドを送り始めることがあります。`AssertJSONMatches`はボディを`*webtest.JSON`として独自の関数に渡し、`Etc`で残りを許可しない限り、ボディのいずれかのキーが未確認のままなら失敗します。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/webtest"

	"app/tests"
)

func TestUsersAreShownWithoutTheirPassword(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/users/1").AssertJSONMatches(func(j *webtest.JSON) {
		j.Equals("id", 1).
			Equals("name", "Taylor").
			Missing("password").
			Scope("team", func(team *webtest.JSON) { team.Has("id").Etc() })
	})
}
```

パスのオブジェクトやリストを確認するには`Scope`を、関数内のパスはその場所から始まるものとして使います。リストの最初の項目を確認するには`First`、すべての項目を確認するには`Each`、確認しないキーを許可するには`Etc`を使います。

```go
client.GetJSON("/api/users").AssertJSONMatches(func(j *webtest.JSON) {
	j.Count("data", 2).
		First("data", func(user *webtest.JSON) { user.Equals("name", "Taylor").Etc() }).
		Each("data", func(user *webtest.JSON) {
			user.Where("id", func(id int) bool { return id > 0 }).Missing("password").Etc()
		}).
		Etc()
})
```

| メソッド | 確認内容 |
| --- | --- |
| `Has(path)`, `HasAny(paths...)`, `Missing(path)` | パスに値があること、いずれかのパスにあること、またはないこと |
| `Equals(path, want)` | パスの値 |
| `Where(path, check)` | パスの値が独自の確認を通過すること（関数の引数の型として読み取る） |
| `Contains(path, item)` | リストまたはオブジェクトがその項目を持つこと |
| `Count(path, n)`, `CountBetween(path, least, most)` | リストまたはオブジェクトが持つ項目数 |
| `Scope(path, check)`, `First(path, check)`, `Each(path, check)` | パスの値、リストの最初の項目、または各項目を、それぞれの関数で |
| `Etc()` | なし。関数が確認しないキーを許可します |

<a name="testing-inertia-pages"></a>
## Inertiaページのテスト

[Inertia](inertia.md)ページをテストするには、ページのコンポーネントを指定して`AssertInertia`を呼び、`AssertProp`と`AssertPropMissing`でドットパスによりプロパティを確認します。

```go
client.Get("/users/1").
	AssertOK().
	AssertInertia("Users/Show").
	AssertProp("user.name", "Taylor").
	AssertPropMissing("user.password")
```

プロパティの項目数を数えるには`AssertPropCount`を使います。例えば、ページがユーザーのリストを受け取る場合、最初のユーザーを調べる前にそのサイズを確認できます。

```go
client.Get("/users").
	AssertPropCount("users", 3).
	AssertProp("users.0.name", "Taylor")
```

遅延プロパティ、フラッシュデータ、部分リロード、および`AssertInertiaMatches`ですべてのプロパティを確認する方法については、Inertiaガイドの[ページのテスト](inertia.md#testing-pages)の節を参照してください。

<a name="testing-views"></a>
## ビューのテスト

[ビュー](views.md)をレンダしたレスポンスはビューの名前とハンドラが渡したデータを保持するので、HTMLを一致させずにそれらを確認できます。`AssertViewIs`は名前を確認し、`AssertViewHas`はマップのキー、エクスポートされた構造体フィールド、引数なしのエクスポートされたメソッド（ペジネータの`Items`など）、スライスのインデックス（`Users.0.Name`や`Posts.Items.0.Title`）にまたがるドットパスの値を確認します。

```go
func TestTheUserListShowsEachUser(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get("/users").
		AssertOK().
		AssertViewIs("users.index").
		AssertViewHas("Users.0.Name", "Taylor")
}
```

期待するデータからレンダしたビューとページ全体を比較するには`AssertRenders`を使います。これはビューガイドの[ビューのテスト](views.md#testing-views)の節で説明しています。

<a name="testing-head-metadata"></a>
## headメタデータのテスト

ページの[headメタデータ](head.md)（タイトルやソーシャルタグなど）を確認するには、`AssertTitle`、`AssertMeta`、`AssertMetaMissing`を使います。これらはHTMLページの`<head>`やInertiaページの`head`プロパティを読むので、1つのテストが両方で動作します。

```go
client.Get("/posts/1").
	AssertOK().
	AssertTitle("Hello World · Laravel").
	AssertMeta("og:title", "Hello World · Laravel").
	AssertMetaMissing("robots")
```

構造化データ、正規URLなどのリンク、その他のheadのアサートについては、headガイドの[headのテスト](head.md#testing-the-head)の節を参照してください。

<a name="testing-errors"></a>
## エラーのテスト

[エラー](errors.md)のためにレンダされたレスポンスはその元のエラーを保持するので、ページのテキストを一致させる代わりにエラー自体を確認できます。例えば、カードが拒否されたときチェックアウトのハンドラが`store.ErrCardDeclined`で失敗するとします。`AssertError`は`errors.Is`がするようにレスポンスのエラーを確認し、`AssertErrorWhere`は`errors.As`がするようにある型のエラーを見つけてそのフィールドを確認します。

```go
client.Post("/checkout", nil).AssertPaymentRequired().AssertError(store.ErrCardDeclined)

client.Post("/checkout", nil).AssertErrorWhere(func(err *store.DeclinedError) bool {
	return err.Reason == "insufficient funds"
})
```

`AssertReported`はリクエストが一致するエラーを[報告した](errors.md)ことを確認します。リクエストがそのエラーで失敗したからでも、コードがそれを`r.Report`に渡したからでもです。`AssertNotReported`はリクエストが一致するエラーを報告しなかったことを確認し、`AssertNothingReported`はエラーをまったく報告しなかったことを確認します。

`laravel.Report`がジョブなどリクエストの外でエラーを報告する場合、そのエラーを保持するレスポンスはありません。代わりにクライアントの`AssertReported`を呼びます。これはテスト中にアプリケーションが報告したすべてのエラーを確認します。詳しくは、エラーハンドリングガイドの[エラーのテスト](errors.md#testing-errors)の節を参照してください。

<a name="testing-the-database"></a>
## データベースのテスト

ユーザーを登録したり注文したりするテストには、テーブルがあり、前のテストの行が残っていないデータベースが必要です。Laravelは各テストにマイグレーションが構築したデータベースを与え、テストが終わるとそのテストが書いたものをロールバックします。

<a name="refreshing-the-database"></a>
### データベースのリフレッシュ

アプリケーションの`tests.New`は`laraveltest.New`に`laraveltest.RefreshDatabase`を渡すので、それが構築する各テストはデータベースを持ちます。

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/db"

	"app/tests"
)

func TestPublishingAPostSavesIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/posts", url.Values{"title": {"Hello"}}).AssertRedirect("/posts")

	client.AssertDatabaseHas("posts", db.Values{"title": "Hello"})
}
```

テストは`DATABASE_URL`が示すデータベースに対して実行されません。開発用データを変更してしまうからです。代わりに、各テストパッケージはその隣のテストデータベースの番号付きコピーを借り、他の実行中のパッケージはそれを使わないので、`go test ./...`はパッケージを同時に実行できます。例えば、`DATABASE_URL`が`postgres://postgres@127.0.0.1/laravel`のとき、テストは`laravel_test_1`、`laravel_test_2`などを使います。`RefreshDatabase`は`.env`か`.env.testing`ファイル、シェルの環境変数、または`laraveltest.Env`から`DATABASE_URL`を使います。PostgreSQLとMySQLではコピーを作成するので、データベースユーザーにはデータベースを作成する権限が必要です。SQLiteでは代わりに各クライアントがメモリ内の新しいデータベースを手に入れます。

コピーはテスト実行の間保持されるので、テストは毎回マイグレーションを待ちません。アプリケーションのコードやパッケージのテストが変更されたとき、マイグレーションを含めて、Laravelはすべての[マイグレーション](migrations.md)からパッケージのコピーを再構築します。[マイグレーションをスカッシュ](migrations.md#squashing-migrations)してスキーマファイルにしている場合、Laravelはまずそのファイルを読み込み、その後追加した分のマイグレーションだけを実行するので、何百ものマイグレーションがあるときにテストデータベースをずっと速く構築します。スキーマファイルを変更してもコピーは再構築されます。

アプリケーションにデータベースがない場合は、`tests/tests.go`から`laraveltest.RefreshDatabase`を取り除けば、テストにデータベースサーバは不要です。

各クライアントはコミットされないトランザクションで実行されるので、テストが終わると変更は消えます。クライアントのリクエスト、そのファクトリ、[`client.Context()`](#calling-your-code-directly)で呼ぶコードはすべてそのトランザクションを使い、アプリケーション自身のトランザクションはその中のセーブポイントとして実行されます。次の違いに注意してください。

- ロールバックは自動増分IDをリセットしないので、自動増分IDはテストからテストへと続けて数えられます。固定の`1`ではなく、アプリケーションが返すIDをアサートしてください。
- テーブルはテストではなくマイグレーションで作成してください。MySQLでは`CREATE TABLE`のような文がトランザクションをコミットします。
- テストが書き込んだ行は、他の接続（例えば自分で起動したキューワーカ）からは見えません。

テストに必要な行を与えるには、[ユーザーとしての操作](#acting-as-a-user)のように、クライアントの`Create`と[モデルファクトリ](factories.md)で作成します。`Create`はクライアントのトランザクションを通じてモデルを挿入し、挿入が失敗するとテストを失敗させます。

<a name="seeding-the-database"></a>
### データベースのシード

テストが1、2件のレコードだけを必要とするなら、シーダよりも[モデルファクトリ](factories.md)を選んで、各テストが依存するデータを明示します。

```go
user := client.Create(factories.User)

posts := client.CreateMany(3, factories.Post.For(user))
```

テストがより多くの行を必要とするときは、[シーダ](seeding.md)の名前を指定してクライアントの`Seed`を呼びます。これはクライアントのトランザクション内で実行されるので、その行はテストが終わると消えます。名前なしで呼ぶと、`db:seed`がするようにすべてのシーダを実行します。

```go
func TestTheArchiveListsEveryPost(t *testing.T) {
	client := tests.New(t)

	client.Seed("posts").Get("/archive").AssertOK().AssertSee("Archive")
}
```

ほとんどのテストが同じ行（ロールなど）を必要とするときは、代わりにテストデータベースの各コピーを一度だけシードします。`tests/tests.go`の`RefreshDatabase`の隣に`laraveltest.SeedOnce`を追加します。

```go
func New(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	with = append([]laraveltest.Option{
		laraveltest.RefreshDatabase,
		laraveltest.SeedOnce("roles"),
	}, with...)

	return laraveltest.New(t, bootstrap.Options(), with...)
}
```

シーダはマイグレーションがコピーを再構築した直後に実行され、その行はコミットされます。各テストは自分の変更だけをロールバックするので、すべてのテストは行を数えたり一覧表示したりするテストも含めて、シードされた行で始まります。マイグレーションと同様に、シーダはコードやテストが変更されたときに再実行され、テストのフェイクなしで実行されます。

パッケージのテストは1つのコピーを共有するので、パッケージのすべてのテストが同じ`SeedOnce`を必要とします。だから`tests.New`がその場所なのです。他のシーダを渡すテストは失敗し、そのコピーが持つシーダを教えます。

`Seed`と`SeedOnce`はどちらも`RefreshDatabase`を必要とするので、テストがシードデータを開発用データベースに書き込むことはできません。

<a name="database-assertions"></a>
### データベースのアサート

アプリケーションが何を書いたかを確認するには、クライアントの`AssertDatabaseHas`とその他のデータベースのアサートを使います。それぞれがクライアントのトランザクションを通じてテーブルを読みます。

```go
func TestCancellingAnImportFailsIt(t *testing.T) {
	client := tests.New(t)

	client.Post("/imports/7/cancel", nil).AssertRedirect("/imports")

	client.AssertDatabaseHas("imports", db.Values{"id": 7, "status": "failed"})
	client.AssertDatabaseMissing("imports", db.Values{"id": 7, "failed_at": nil})
	client.AssertDatabaseEmpty("import_chunks")
}
```

| アサート | 確認内容 |
| --- | --- |
| `AssertDatabaseHas(table, values)` | ある行が指定したすべてのカラム値を持つこと |
| `AssertDatabaseMissing(table, values)` | 指定したすべてのカラム値を持つ行がないこと |
| `AssertDatabaseCount(table, count)` | テーブルがちょうど`count`行を持つこと |
| `AssertDatabaseEmpty(table)` | テーブルに行がないこと |
| `AssertModelExists(&model)` | モデルの行がIDで見つかって存在すること |
| `AssertModelMissing(&model)` | モデルの行が存在しないこと |

`nil`の値はNULLに一致します。`AssertDatabaseHas`が失敗すると、テーブルの最初の数行を表示するので、代わりにアプリケーションが何を書いたかを見られます。

アサートはデフォルトのデータベースを読みます。アプリケーションが[名前付き接続](database.md#using-more-than-one-database)（例えば`reporting`データベースの監査行）に書き込む場合は、まず接続名を指定して`OnConnection`を呼びます。

```go
client.OnConnection("reporting").AssertDatabaseCount("audits", 1)
```

日時や計算された値を確認するには、`client.Find`で主キーによりモデルを読み込みます。すでにモデルがある場合は、`client.Refresh`がリクエスト後にその場で再読み込みします。どちらも検索が失敗するとテストを失敗させます。

```go
imported := client.Find[models.Import](importID)
client.Post(client.Route("imports.cancel", &imported), nil).AssertRedirect("/imports")
client.Refresh(&imported)

if imported.FailedAt == nil {
	t.Error("the import has no failed_at time")
}
```

リクエストがモデルを削除するときは、再読み込みする代わりに`client.AssertModelMissing(&post)`で行が消えたことを確認します。

<a name="fakes"></a>
## フェイク

テストで外部APIを呼んだり、実際のメールを送ったり、外部プロセスを動かしたりする代わりに、Laravelはアプリケーションが送ったものを記録して確認できるフェイクを提供します。まずクライアントを構築し、それをそのフェイクの`New`に渡します。これはそのクライアントのアプリケーションにフェイクをインストールして返します。リクエストを実行した後、フェイク自身のアサートで送ったものを確認します。

```go
func TestPlacingAnOrder(t *testing.T) {
	client := tests.New(t)
	dispatched := eventtest.New(client)
	emails := mailtest.New(client)

	client.Post("/orders", url.Values{"total": {"2500"}}).AssertRedirect("/orders")

	emails.AssertSent[mails.OrderConfirmed]()
	dispatched.AssertDispatched[events.OrderPlaced]()
}
```

各サブシステムのガイドがそのフェイクとアサートを扱っています。

- [ブロードキャスト](broadcasting.md#testing)（`broadcasttest.New`）
- [イベント](events.md#testing-events)（`eventtest.New`）
- [HTTPクライアント](http-client.md#testing)（`httpclienttest.New`）
- [メール](mail.md#testing)（`mailtest.New`）
- [通知](notifications.md#testing)（`notificationtest.New`）
- [プロセス](processes.md#testing)（`processtest.New`）
- [キュー](queues.md#faking-the-queue)（`queuetest.New`）
- [Slack](notifications.md#testing-slack-notifications)（`slacktest.New`）
- [SMS](notifications.md#sending-a-text-without-a-notification)（`smstest.New`）

いくつかのフェイクは、リクエストが送るものではなく読むものを変えます。`laraveltest.FakeDisk("public")`オプションは[ストレージディスク](filesystem.md#testing)を一時ディレクトリに置き換え、`feature.Fake(client.Context(), features.NewAPI, true)`は[フィーチャーフラグ](feature-flags.md#testing)を値に固定します。

> [!NOTE]
> アプリケーションは各種類のフェイクを1つだけ持つので、同じパッケージの`New`を1つのクライアントに対して2回呼ぶとテストは失敗します。最初の呼び出しが返したフェイクを保持してください。

<a name="replacing-dependencies"></a>
## 依存関係の置き換え

決済プロバイダなど外部システムと通信するコードをテストするには、アプリケーションが使うサービスを、プロセスの外に出ないものに置き換えます。ハンドラとジョブは`services.From(ctx)`からサービスを取得し、これは`services.New`がアプリケーションのために構築したサービスを返します。各テストは独自のアプリケーションを構築するので、テストはサービスを置き換えられ、後で戻すものはありません。

サービスがLaravelの[HTTPクライアント](http-client.md#base-urls-and-reusable-clients)でリクエストを送る場合は、[フェイク](#fakes)で示すように`httpclienttest`でフェイクします。自分でリクエストを行うクライアント（プロバイダのSDKなど）は、テストが起動するサーバに向けます。例えば、`billing.Client`が`BaseURL`フィールドのアドレスでプロバイダを呼ぶとします。このテストは標準ライブラリの`httptest`パッケージで偽のプロバイダを起動し、`services.From(client.Context())`が返すサービスの`Billing`フィールドを設定します。

```go
package feature_test

import (
	"io"
	"net/http"
	"net/http/httptest"
	"testing"

	"app/billing"
	"app/services"
	"app/tests"
)

func TestInvoicesAreListed(t *testing.T) {
	provider := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		io.WriteString(w, `[{"id": 1, "total": 4200}]`)
	}))
	t.Cleanup(provider.Close)

	billingClient := billing.NewClient("sk_test_key", "usd")
	billingClient.BaseURL = provider.URL

	client := tests.New(t)
	services.From(client.Context()).Billing = billingClient

	client.Get("/invoices").AssertOK().AssertSee("4200")
}
```

アプリケーションはリクエストごとにサービスを読むので、次のリクエストは置き換えを使い、他のサービスは`services.New`が構築したままです。

サービスがインターフェイス（住所の座標を調べる`Geocoder`など）の場合、フェイクはそのインターフェイスを実装する独自の小さな型にできます。このフェイクは固定の座標を返し、尋ねられた各住所を記録するので、テストは本物のジオコーディングサービスを呼びません。

```go
package feature_test

import (
	"context"
	"slices"
	"testing"

	"app/geo"
	"app/services"
	"app/tests"
)

type fakeGeocoder struct {
	addresses []string
}

func (g *fakeGeocoder) Locate(ctx context.Context, address string) (geo.Coordinates, error) {
	g.addresses = append(g.addresses, address)

	return geo.Coordinates{Latitude: 41.8781, Longitude: -87.6298}, nil
}

func TestStoresAreFoundNearTheAddress(t *testing.T) {
	client := tests.New(t)
	geocoder := &fakeGeocoder{}
	services.From(client.Context()).Geocoder = geocoder

	client.Get("/stores?address=Chicago").AssertOK()

	if !slices.Equal(geocoder.addresses, []string{"Chicago"}) {
		t.Errorf("geocoded %v, want [Chicago]", geocoder.addresses)
	}
}
```

> [!WARNING]
> サービスはそれを使う最初のリクエストの前に置き換え、リクエストの実行中には変更しないでください。

<a name="time-travel"></a>
## タイムトラベル

後で起きること（例えば招待の期限切れ）をテストするには、待つ代わりにアプリケーションの時刻を進めます。例えば、招待リンクが1日だけ有効だとします。

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestInvitationsExpireAfterADay(t *testing.T) {
	client := tests.New(t)

	type invitationResponse struct {
		Link string `json:"link"`
	}
	invitation := client.PostJSON("/invitations", nil).AssertCreated().JSON[invitationResponse]()

	client.Travel(25 * time.Hour)

	client.Get(invitation.Link).AssertForbidden()
}
```

`Travel`は`time.Duration`だけ時刻を進めます。進めた後、`TravelBack`を呼ぶまでアプリケーションの時刻は止まります。各メソッドはクライアントを返すので、その後にリクエストを連結できます。次のメソッドも呼べます。

- `TravelTo(t)`は`time.Time`へ進めます。1か月や1年なら、現在の時刻に加えます：`client.TravelTo(client.Now().AddDate(0, 1, 0))`。
- `Now()`はアプリケーションの現在の時刻を返し、アプリケーションが自分の時刻と比較する時刻（例えば2時間後に予約された投稿：`client.Now().Add(2 * time.Hour)`）を組み立てるのに使います。
- `Freeze()`は時刻をその場で止めます。
- `FreezeSecond()`は現在の秒の先頭で時刻を止めるので、テストが比較する時刻がデータベースに秒単位で保存されたものと正確に一致します。
- `TravelBack()`は現在に戻ります。

Laravelはセッション、キャッシュの値、[署名付きURL](urls.md#signed-urls)、[レート制限](rate-limiting.md)、遅延ジョブ、モデルのタイムスタンプなど、時刻を確認するところでは進められた時刻を読みます。各テストのアプリケーションは独自のクロックを持つので、並行実行のテストが互いの時刻を進めることはありません。独自のコードでは`time.Now()`ではなく[`date.Now(ctx)`](time.md#the-current-time)で時刻を読み、テストが進められるようにしてください。

<a name="calling-your-code-directly"></a>
## コードを直接呼び出す

リスナ、モデルのフック、投稿をランク付けする関数など、リクエストを通すより直接呼んだ方がテストしやすいコードもあります。普通のGo関数のように呼び、コンテキストを受け取るところには`client.Context()`を渡します。そのコンテキストはクライアントのアプリケーションを持ち運ぶので、コードはクライアントのリクエストと同じ設定、サービス、フェイクに届き、クエリはクライアントのトランザクション内で実行されます。

例えば、アプリケーションに、ユーザーの最も投票された投稿を返す関数を持つ`digest`パッケージがあるとします。

```go
package digest

import (
	"context"

	"go.laravel.com/model"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	return model.Query[models.Post]().WhereEq("user_id", user.ID).OrderByDesc("votes").Limit(5).Get(ctx)
}
```

このテストは2つの投稿を作成し、クライアントのコンテキストで関数を呼びます。

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/digest"
	"app/models"
	"app/tests"
)

func TestPopularPostsStartWithTheMostVoted(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	client.Create(factories.Post.For(user), func(p *models.Post) { p.Votes = 10 })
	popular := client.Create(factories.Post.For(user), func(p *models.Post) { p.Votes = 150 })

	posts, err := digest.PopularPosts(client.Context(), user)
	if err != nil {
		t.Fatal(err)
	}

	if len(posts) != 2 || posts[0].ID != popular.ID {
		t.Errorf("got %v, want the post with 150 votes first", posts)
	}
}
```

`auth.User`でログイン中のユーザーを読むコードには、そのユーザーとして振る舞うクライアントからコンテキストを取得します：`client.ActingAs(&user).Context()`。キューに入ったジョブの1回の試行をワーカのようにミドルウェアを通じて実行するには、`client.Attempt`を使います。これはキューのガイドの[ジョブのテスト](queues.md#testing-a-job)の節で扱っています。

> [!NOTE]
> `t.Context()`や`context.Background()`ではなく`client.Context()`を渡してください。それらはアプリケーションを持ち運ばないので、Laravelの関数はパニックし、渡すべきコンテキストを教えます。

<a name="testing-console-commands"></a>
## コンソールコマンドのテスト

[コンソールコマンド](console.md)をテストで実行するには、`laravel`の後に打つようにコマンドラインを指定してクライアントの`Command`を呼びます。コマンドはクライアントのアプリケーションとトランザクション内で実行され、Laravelはその出力と終了ステータスを確認できるように捕捉します。

```go
func TestStaleDraftsArePruned(t *testing.T) {
	client := tests.New(t)

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")
}
```

`Line`と`Table`の結果は標準出力に行くので`AssertOutputContains`で確認します。`Info`、`Success`、`Warn`、`Error`のメッセージと、`Run`が返すエラーは標準エラーに行くので`AssertErrorOutputContains`で確認します。出力がないことも`AssertOutputMissing`、`AssertErrorOutputMissing`、`AssertNoOutput`で確認できます。

コマンドのプロンプトに答えるには、コマンドが尋ねる順に、それぞれのプロンプトに`laraveltest.Answer`を渡します。

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

詳しくは、コンソールガイドの[コマンドのテスト](console.md#testing-commands)の節を参照してください。
