# ミドルウェア

- [イントロダクション](#introduction)
- [ミドルウェアの定義](#defining-middleware)
    - [ミドルウェアとレスポンス](#middleware-and-responses)
- [ミドルウェアの登録](#registering-middleware)
    - [グローバルミドルウェア](#global-middleware)
    - [ルートへのミドルウェアの割り当て](#assigning-middleware-to-routes)
    - [ミドルウェアグループ](#middleware-groups)
    - [ミドルウェアの除外](#excluding-middleware)
    - [実行順序](#ordering)
- [設定付きミドルウェア](#middleware-with-settings)
- [Laravelのデフォルトミドルウェア](#laravels-default-middleware)
    - [デフォルトのカスタマイズ](#customizing-the-defaults)
    - [プロキシの信頼](#trusting-proxies)
    - [ホストの信頼](#trusting-hosts)
    - [セキュリティヘッダ](#security-headers)
- [レート制限](#rate-limiting)
- [キャッシュヘッダ](#cache-headers)
- [標準ミドルウェア](#standard-middleware)

<a name="introduction"></a>
## イントロダクション

ミドルウェアは、アプリケーションに入ってくるHTTPリクエストを検査し、フィルタできます。たとえばLaravelには、ユーザーがログインしているか確認するミドルウェアが含まれています。ログインしていなければ、ミドルウェアはユーザーをアプリケーションのログインページへリダイレクトします。ログインしていれば、ミドルウェアはリクエストをハンドラへ続けます。

認証以外のさまざまなタスクのために、独自のミドルウェアを書けます。たとえば、あるミドルウェアはユーザーが有料サブスクリプションを持っているか確認し、別のミドルウェアはすべてのレスポンスにヘッダを追加するかもしれません。Laravelにはセッションを開始するものや、フォームをクロスサイトリクエストフォージェリから保護するものなど、独自のミドルウェアがいくつか含まれています。独自のミドルウェアは通常、その機能が属するパッケージに置きます。たとえばサブスクリプションの確認なら`billing`パッケージです。

Laravelはまた、各リクエストのボディの大きさと、各リクエストにかけられる時間も制限します。これらの制限はミドルウェアではなくルートで設定します。詳しくは、ルーティングガイドの[リクエスト制限](routing.md#request-limits)と[タイムアウト](routing.md#timeouts)のセクションを参照してください。

<a name="defining-middleware"></a>
## ミドルウェアの定義

ミドルウェアは`Handle`メソッドを持つ型です。`Handle`はリクエストと、リクエストをアプリケーションの残りの部分へ渡す関数である`next`を受け取り、レスポンスを返します。各ミドルウェアはその機能のパッケージにあるので、それを使うルートは明確に読めます：`billing.Subscribed{}`。たとえば、次のミドルウェアはサブスクリプションのないユーザーを料金ページへ送ります。

```go
package billing

import (
	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Subscribed は有効なサブスクリプションのないユーザーを料金ページへ送る
type Subscribed struct{}

func (Subscribed) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	subscribed, err := store.HasSubscription(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if !subscribed {
		return web.Redirect("/pricing")
	}

	return next(r)
}
```

ユーザーがサブスクリプションを持っていなければ、ミドルウェアはリダイレクトで応答し、`next`を呼ばないので、ハンドラは実行されません。検索に失敗した場合は、ハンドラの場合と同じく、`web.Fail(err)`がエラーを[エラーレスポンス](errors.md)に変換します。それ以外の場合、`next(r)`はリクエストをアプリケーションのより深い部分へ渡し、ミドルウェアは返ってきたレスポンスを返します。

ミドルウェアはハンドラと同じく、必要なものを`r`から読み取ります：ヘッダと入力、`r.PathValue`を使ったルートパラメータ、`r.User`を使ったログイン済みユーザー、そして`services.From(r)`を使ったアプリケーションの[サービス](services.md)です。`Subscribed`はログイン済みユーザーを読むので、`auth.Authenticate`の後ろにあるルートで実行する必要があることに注意してください。ハンドラへ値を渡すには（サブドメインが示すアカウントのように）、その値をリクエストのコンテキストに入れます。方法を学ぶには、コンテキストガイドの[独自の値を追加する](context.md#adding-values-of-your-own)のセクションを参照してください。

> [!NOTE]
> この例はユーザーを読むだけです。ボディ入力を読むこと（たとえば`r.Bind`を使う）はリクエストのボディを読み、グローバルミドルウェアはLaravelがルートのリクエスト制限を読む前に実行されます。入力を安全に読み取り変換する方法を学ぶには、リクエストガイドの[ミドルウェアでの入力](requests.md#input-in-middleware)のセクションを参照してください。

独自の型を作るにはあまりに短いミドルウェアもあります。そのようなミドルウェアは関数として書き、`web.MiddlewareFunc`で変換できます。たとえば、このミドルウェアは検索エンジンにプレビューページをインデックスさせないよう求めます。

```go
func noIndex(r *web.Request, next web.Next) *web.Response {
	return next(r).WithHeader("X-Robots-Tag", "noindex")
}

route.Get("/preview", preview.Show).Middleware(web.MiddlewareFunc(noIndex))
```

<a name="middleware-and-responses"></a>
### ミドルウェアとレスポンス

ハンドラの後に処理を行うミドルウェアもあります。たとえばすべてのレスポンスにヘッダを追加するようなものです。`next`より前のコードはハンドラの前に実行され、その後のコードはレスポンスの準備ができてから実行されます。たとえば、このミドルウェアはリクエストにかかった時間を測定し、レスポンスに`Server-Timing`ヘッダを追加します。

```go
package metrics

import (
	"fmt"
	"time"

	"go.laravel.com/web"
)

// Timing はアプリケーションの所要時間をServer-Timingヘッダで報告する
type Timing struct{}

func (Timing) Handle(r *web.Request, next web.Next) *web.Response {
	start := time.Now()

	res := next(r)
	res.Header.Set("Server-Timing", fmt.Sprintf("app;dur=%d", time.Since(start).Milliseconds()))

	return res
}
```

`next`はハンドラが失敗しても常にレスポンスを返します。その時点でLaravelはすでにハンドラのエラーをエラーページに変換しているので、ミドルウェアは`res.Status`で`404`や`500`などのステータスを見ることになり、追加したヘッダはエラーページにも届きます。

ミドルウェアがステータスコードや`Retry-After`、`Set-Cookie`などのヘッダを落とさずにレスポンスのボディを置き換える必要がある場合は、`WithBody`を呼び出します。これは古いボディに関する古いヘッダ（`Content-Length`、`Content-Type`、`ETag`など）を取り除き、代わりに新しいボディのヘッダを適用します。

```go
func wrapNotFound(r *web.Request, next web.Next) *web.Response {
	res := next(r)
	if res.Status != http.StatusNotFound {
		return res
	}

	return res.WithBody(web.JSON(map[string]any{"error": "Not found"})).
		WithHeader("Content-Type", "application/problem+json")
}
```

ミドルウェア内でLaravelのエラーハンドラが生成したレスポンスを検査または再整形するには、`res.Cause()`を呼び出します。エラーレスポンスのカスタマイズについてさらに学ぶには、[エラーハンドリングガイド](errors.md#formatting-json-error-responses)を参照してください。

レスポンスが送信された後に何かを行うには（たとえば一時ファイルの削除）、`r.AfterResponse`で関数を登録します。詳しくは、コンテキストガイドの[レスポンス後に作業を実行する](context.md#running-work-after-the-response)のセクションを参照してください。

<a name="registering-middleware"></a>
## ミドルウェアの登録

<a name="global-middleware"></a>
### グローバルミドルウェア

上の`metrics.Timing`ミドルウェアのように、アプリケーションへのすべてのHTTPリクエストでミドルウェアを実行するには、それをグローバルミドルウェアに追加します。`bootstrap/app.go`の`Middleware`オプションを使います。このオプションの関数はLaravelのデフォルトミドルウェアを受け取ります。

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/metrics"
)

func Options() laravel.Options {
	return laravel.Options{
		// …

		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Global.Append(metrics.Timing{})
		},
	}
}
```

`Append`はミドルウェアをグローバルミドルウェアの末尾（ハンドラに最も近い位置）に追加し、`Prepend`は先頭に追加します。関数の第2引数はアプリケーションの[設定](configuration.md)なので、特定の環境でのみミドルウェアを追加できます。たとえば、これはデバッグモードがオンのときだけタイミングヘッダを追加します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	if cfg.App.Debug {
		m.Global.Append(metrics.Timing{})
	}
},
```

<a name="assigning-middleware-to-routes"></a>
### ルートへのミドルウェアの割り当て

ほとんどのミドルウェアはすべてのルートではなく一部のルートに属します。単一のルートにミドルウェアを割り当てるには、ルートファイルでルートの定義に`Middleware`をチェーンします。

```go
import (
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/profile"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/profile", profile.Show).Middleware(auth.Authenticate{})
}
```

複数のルートにミドルウェアを割り当てるには、ルータで`Middleware`を呼び出します。これは、すべてのルートがそのミドルウェアを実行する[ルートグループ](routing.md#route-groups)を返します。

```go
account := route.Middleware(auth.Authenticate{})

account.Get("/profile", profile.Show)
account.Get("/invoices", invoices.Index)
```

複数のミドルウェアを一度に割り当てるには、すべてを`Middleware`に渡します。Laravelはそれらを列挙した順に実行するので、この例では`auth.Authenticate`がユーザーがログインしていることを確認してから、`auth.RequireVerifiedEmail`がメールアドレスを確認します。

```go
route.Get("/billing", subscriptions.Edit).Middleware(auth.Authenticate{}, auth.RequireVerifiedEmail{})
```

<a name="middleware-groups"></a>
### ミドルウェアグループ

複数のルートが同じミドルウェアの集合を共有する場合（ログイン済みで検証済みのサブスクリプションを必要とするレポートなど）、ミドルウェアを独自の関数にまとめられます。このようなグループには登録は必要ありません。関数からリストを返し、それを`Middleware`に渡します。

```go
func subscribers() []web.Middleware {
	return []web.Middleware{auth.Authenticate{}, auth.RequireVerifiedEmail{}, billing.Subscribed{}}
}

route.Prefix("/reports").Middleware(subscribers()...).Group(func(route *routing.Router) {
	// …
})
```

Laravelには、各[ルートファイル](routing.md#the-default-route-files)に1つずつ、独自のミドルウェアグループが2つあります。`routes/web.go`のルートは`web`グループ内で実行され、`routes/api.go`のルートは`api`グループ内で実行されます。どちらかのグループにミドルウェアを追加するには、`bootstrap/app.go`の`Middleware`オプションで追加します。ここでは、すべてのWebページにタイミングヘッダが付き、すべてのAPIリクエストはAPIキーを運ぶ必要があり、それを独自の`apikeys.Required`ミドルウェアが確認します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Web.Append(metrics.Timing{})
	m.API.Append(apikeys.Required{})
},
```

<a name="excluding-middleware"></a>
### ミドルウェアの除外

ときには、ルートがそのグループのミドルウェアの1つを実行すべきでないこともあります。たとえば、サブスクリプションが期限切れのユーザーは、更新のために請求ページに到達する必要があります。そのルートに`Without`をチェーンします。

```go
account := route.Middleware(auth.Authenticate{}, billing.Subscribed{})

account.Get("/invoices", invoices.Index)
account.Get("/billing", subscriptions.Edit).Without(billing.Subscribed{})
```

`Without`は`web`と`api`グループのミドルウェアも削除します。たとえば、StripeはWebhookリクエストでCSRFトークンを送れないので、Webhookルートは`web`グループの[CSRF保護](csrf.md#excluding-uris-from-protection)をスキップする必要があります。複数のルートに同じ例外が必要な場合（すべてのWebhookなど）は、代わりにルータで`Without`を呼び出します。返されたルータに登録するすべてのルートがそのミドルウェアをスキップします。

```go
import "go.laravel.com/middleware"

hooks := route.Prefix("/webhooks").Without(middleware.ValidateCSRFToken{})

hooks.Post("/stripe", webhooks.Stripe)
hooks.Post("/github", webhooks.GitHub)
```

`Without`は型でミドルウェアを一致させるので、`Without(billing.Plan{})`は[`billing.Plan`](#middleware-with-settings)をその`Name`に関係なく除外します。関数として書いたミドルウェアを除外するには、同じ関数をもう一度変換します：`Without(web.MiddlewareFunc(noIndex))`。

`Without`はグローバルミドルウェアを除外できません。グローバルミドルウェアはLaravelがルートを一致させる前に実行されるからです。グローバルミドルウェアを変更するには、それを[置き換えるか削除](#customizing-the-defaults)します。

<a name="ordering"></a>
### 実行順序

リクエストがルートに到達すると、そのミドルウェアは次の順序で実行されます。

1. グローバルミドルウェア。すべてのリクエストで実行されます。
2. `web`または`api`ミドルウェアグループ。ルートが`routes/web.go`と`routes/api.go`のどちらで定義されているかによります。[素のルート](routing.md#the-default-route-files)はこの手順をスキップします。
3. ルートを含む[ルートグループ](routing.md#route-groups)に割り当てたミドルウェア。グループがネストされている場合、外側のグループのミドルウェアが内側のグループより先に実行されます。
4. ルートの定義に直接付けられたミドルウェア。`route.Get(...).Middleware(auth.Authenticate{})`のようなものです。

各手順の中では、ミドルウェアは追加した順に実行されます。戻る際には、逆順でレスポンスを見ます。

グローバルミドルウェアはLaravelがルートを一致させる前に実行されるので、どのルートにも一致しないリクエストでも実行されます。また`web`グループがセッションを開始する前に実行されるので、[現在のルート](routing.md#accessing-the-current-route)、セッション、ログイン済みユーザーを読めません。これらのいずれかを必要とするミドルウェアは、ルートか`web`グループに置きます。ルート上のミドルウェアは常に`StartSession`と`auth.Session`の後に実行されます。`web`グループにミドルウェアを追加する場合は、`bootstrap/app.go`で`auth.Session`を追加する行の後に追加してください。

ルートでの順序を確認するには、ミドルウェアとともにルートを一覧表示します。各ルートのミドルウェアはハンドラの下に、実行される順に、グローバルミドルウェアを除いて表示されます。

```shell
laravel route:list --middleware
```

<a name="middleware-with-settings"></a>
## 設定付きミドルウェア

ミドルウェアの中には、それを使うルートから値が必要なものがあります。ページを見るためにユーザーが必要とするプランのようなものです。これらの設定はミドルウェアのフィールドに保持します。たとえば、このミドルウェアはログイン済みユーザーのプランが`Name`フィールドのものでなければ`403`で応答します。

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"

	"app/models"
	"app/store"
)

// Plan はプランがNameでないユーザーを拒否する
type Plan struct {
	Name string
}

func (m Plan) Handle(r *web.Request, next web.Next) *web.Response {
	user := r.User[models.User]()

	plan, err := store.PlanOf(r, user.ID)
	if err != nil {
		return web.Fail(err)
	}
	if plan != m.Name {
		return web.Abort(http.StatusForbidden)
	}

	return next(r)
}
```

`Plan`をルートで使うには、その`Name`をルートが要求するプランに設定します。たとえば`billing.Plan{Name: "team"}`です。`Plan`はログイン済みユーザーを読むので、`auth.Authenticate`の後に記述します。この例では、teamプランのユーザーはチームのメンバーを見ることができ、enterpriseプランのユーザーだけが監査ログを見ることができます。

```go
import "go.laravel.com/auth"

team := route.Middleware(auth.Authenticate{})

team.Get("/team/members", members.Index).Middleware(billing.Plan{Name: "team"})
team.Get("/team/audit-log", auditlog.Index).Middleware(billing.Plan{Name: "enterprise"})
```

<a name="laravels-default-middleware"></a>
## Laravelのデフォルトミドルウェア

新しいLaravelアプリケーションには、すでに登録済みのミドルウェアがいくつかあります。フォーム入力の空白をトリムしたり、APIへのクロスオリジンリクエストに応答するものなど、すべてのリクエストで実行されるものがあります。ほかのものは`web`グループのルートでのみ実行され、セッションを開始し、クッキーを暗号化し、フォームをクロスサイトリクエストフォージェリから保護します。それらを自分でセットアップする必要はありませんが、それぞれが何をするかを知っておくと役立ちます。一覧の順に実行され、それぞれが`middleware`パッケージの型です。

| ミドルウェア | 場所 | 動作 |
| --- | --- | --- |
| 信頼できるプロキシ | すべてより前 | リクエストが[信頼できるプロキシ](#trusting-proxies)を通ってこない限り、`X-Forwarded-*`ヘッダを削除します。 |
| `SecurityHeaders` | グローバル | すべてのレスポンスに[セキュリティヘッダ](#security-headers)を追加します。 |
| `TrustHosts` | グローバル | [アプリケーションが提供していないホスト](#trusting-hosts)へのリクエストを拒否します。 |
| `HandleCORS` | グローバル | APIへの[クロスオリジンリクエスト](routing.md#cors)に応答します。 |
| `SpoofMethods` | グローバル | [HTMLフォーム](routing.md#form-method-spoofing)が`PUT`、`PATCH`、`DELETE`リクエストを送れるようにします。 |
| `TrimStrings` | グローバル | パスワードを除く文字列入力から空白をトリムします。 |
| `ConvertEmptyStrings` | グローバル | 空の文字列入力を`nil`に変換し、空のフィールドが欠落として読まれるようにします。 |
| `EncryptCookies` | `web` | 設定した[クッキー](cookies.md)を暗号化し、戻ってきたときに復号します。 |
| `StartSession` | `web` | リクエストの前に[セッション](session.md)を読み込み、後に保存します。 |
| `ValidateCSRFToken` | `web` | [CSRF保護](csrf.md)で説明するように、状態を変更するクロスサイトリクエストを拒否します。 |

新規アプリケーションはまた、`bootstrap/app.go`で`web`グループに2つのミドルウェアを追加します。[`auth.Session`](authentication.md#the-session-middleware)はログイン済みユーザーを見つけ、[`inertia.Middleware`](inertia.md#the-inertia-middleware)はInertiaページをレンダリングします。

<a name="customizing-the-defaults"></a>
### デフォルトのカスタマイズ

デフォルトミドルウェアに別の設定が必要だったり、まったく不要だったりすることがあります。たとえば、Webhook以外のすべてでCSRF保護を有効にしたい、ユーザーのbioをトリムしたくない、空文字列を文字列のままにしたい、などです。`m.Replace`は元のミドルウェアの位置に別の設定のミドルウェアを差し替え、`m.Remove`はミドルウェアを取り除きます。どちらもグローバルミドルウェアと`web`・`api`グループを探すので、グループを指定する必要はありません。ミドルウェアが複数の場所に現れる場合は、それぞれで置き換えまたは削除されます。

```go
import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/middleware"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.ValidateCSRFToken{Except: []string{"webhooks/*"}})
	m.Replace(middleware.TrimStrings{Except: []string{"profile.bio"}})

	m.Remove(middleware.ConvertEmptyStrings{})
},
```

`TrimStrings`と`ConvertEmptyStrings`は、そのままにしておくフィールドを`Except`で受け取ります。ネストしたフィールドはドットで指定します。したがって`profile.bio`は`profile`内の`bio`フィールドです。

あなたの`Middleware`関数はすべての[パッケージ](packages.md#middleware)がミドルウェアを追加した後に実行されるので、パッケージのミドルウェアにも`m.Replace`と`m.Remove`を使えます。

<a name="trusting-proxies"></a>
### プロキシの信頼

アプリケーションがTLSを終端するロードバランサの背後で実行される場合、ロードバランサは元のリクエストを`X-Forwarded-*`ヘッダで記述します。訪問者のIPアドレスや、HTTPSを使ったかどうかです。どのクライアントもそれらのヘッダを送れるので、Laravelは信頼するプロキシを通ってこない限りそれらを無視します。信頼できるプロキシがなければ、`r.IP()`はロードバランサのアドレスを返し、アプリケーションが生成するURLは`http://`で始まります。

ロードバランサのIPアドレスまたはネットワークを`bootstrap/app.go`の`Middleware`オプションに列挙します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.TrustedProxies = []string{"10.0.0.0/8"}
},
```

ロードバランサのアドレスがわからない場合（たとえばアドレスが変わるクラウドロードバランサの背後など）は、`"*"`でアプリケーションを呼び出すどのプロキシでも信頼できます。その場合、訪問者のIPアドレスは`X-Forwarded-For`の最後にある、そのプロキシ自身ではないアドレスです。Laravelはそれより前のアドレスを無視します。訪問者が送った可能性があるからです。

[Laravel Cloud](https://laravel.com/cloud)では何も設定する必要はありません。自分でプロキシを列挙しない限り、Laravelはそこであなたのアプリケーションを呼び出すプロキシを、`"*"`と同じように信頼します。

デフォルトで、Laravelは信頼できるプロキシが送るすべての`X-Forwarded-*`ヘッダを信じます。これにはリクエストのホストを置き換える`X-Forwarded-Host`も含まれます。プロキシによっては`X-Forwarded-For`は自分で設定するものの、`X-Forwarded-Host`は訪問者が送ったままそっくり通すので、訪問者がアプリケーションの生成するURLのホストを選べてしまいます。プロキシがそうしている場合は、それが設定するヘッダを`m.TrustedHeaders`に列挙します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.TrustedProxies = []string{"10.0.0.0/8"}
	m.TrustedHeaders = []string{"X-Forwarded-For", "X-Forwarded-Proto"}
},
```

Laravelは除外した転送ヘッダをすべてのリクエストから削除します。この例では`r.IP()`は引き続き訪問者のアドレスを返し、`r.Host`はプロキシが`Host`ヘッダで送ったホストのままです。

> [!WARNING]
> リクエストが複数のプロキシ（ロードバランサの前のCDNなど）を通る場合、`"*"`はCDNのアドレスを報告します。代わりにすべてのプロキシのネットワークを列挙して、Laravelがそれらすべてをスキップして訪問者を見つけられるようにしてください。

<a name="trusting-hosts"></a>
### ホストの信頼

Laravelはリクエストのホストから絶対URL（パスワードリセットリンクなど）を組み立てるので、偽造された`Host`ヘッダがそれらのリンクを別のサイトへ向ける可能性があります。本番環境では、Laravelは`APP_URL`のホストとそのサブドメインへのリクエストにのみ応答し、ほかのホストには`400 Bad Request`を返します。`local`および`testing`環境では、Laravelはホストをチェックしないので、どのアドレスでも開発できます。

アプリケーションがほかのホストにもサービスを提供する場合は、`TrustHosts`をそれらを列挙するものに置き換えます。このリストはデフォルトを置き換えるので、`APP_URL`のホストも含めてください。`*.example.com`は`example.com`のすべてのサブドメインを意味しますが、`example.com`自体は含みません。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Replace(middleware.TrustHosts{
		Hosts: []string{"example.com", "*.example.com", "example.org"},
	})
},
```

<a name="security-headers"></a>
### セキュリティヘッダ

Laravelは、クリックジャッキングやコンテンツスニッフィングから訪問者を保護するため、エラーページや`public`ディレクトリのファイルを含むすべてのレスポンスに2つのセキュリティヘッダを追加します。

| ヘッダ | 動作 |
| --- | --- |
| `X-Frame-Options: SAMEORIGIN` | ほかのサイトがあなたのページを`<iframe>`で表示するのを阻止します。自分のページは表示できるままです。 |
| `X-Content-Type-Options: nosniff` | ブラウザに、レスポンスの型を内容から推測せず、あなたが送る`Content-Type`を使うよう伝えます。 |

レスポンスがすでにどちらかのヘッダを設定している場合、Laravelはあなたの値を保持します。ロードバランサやCDNがすでにこれらのヘッダを追加している場合は、`m.Remove(middleware.SecurityHeaders{})`でミドルウェアを削除できます。

ときには、顧客が埋め込むウィジェットのように、1つのページをほかのサイトに表示させる必要があります。`SecurityHeaders`はグローバルミドルウェアなので、ルートは`Without`でそれをスキップできません。代わりに、`bootstrap/app.go`で`SecurityHeaders`を`web`グループへ移動し、APIのレスポンスにヘッダを残したいなら`api`グループにも移動します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Remove(middleware.SecurityHeaders{})

	m.Web.Prepend(middleware.SecurityHeaders{})
	m.API.Prepend(middleware.SecurityHeaders{})
},
```

次に、`routes/web.go`でウィジェットのルートから`SecurityHeaders`を除外します。

```go
route.Get("/widget", widget.Show).Without(middleware.SecurityHeaders{})
```

`SecurityHeaders`が`web`と`api`グループで実行されるようになると、`public`のファイルや、どのルートにも一致しないパスの`404`ページは、これらのヘッダを含まなくなることに注意してください。

<a name="rate-limiting"></a>
## レート制限

コンタクトフォームがメールを送るような、またはAPIエンドポイントが高価な処理を行うような、悪用されやすいルートがあります。それらを保護するには、ルートに`Throttle`ミドルウェアを追加して、クライアントごとに出せるリクエスト数を制限できます。クライアントが制限を超えると、Laravelは十分な時間が経過するまで`429 Too Many Requests`で応答します。たとえば、このルートはクライアントごとに1分あたり最大60件のメッセージを受け付けます。

```go
import "go.laravel.com/middleware"

route.Post("/messages", messages.Store).Middleware(middleware.ThrottlePerMinute(60))
```

ユーザーごとに個別に制限する方法や、1つのルートに複数の制限を設定する方法を含め、詳しくは[レート制限のドキュメント](rate-limiting.md)を参照してください。

<a name="cache-headers"></a>
## キャッシュヘッダ

料金ページに表示されるプランのリストなど、すべての訪問者に同じに見えるレスポンスがあります。ブラウザやCDNにルートのレスポンスをキャッシュさせるには、ルートまたはグループに`CacheHeaders`を追加します。`CacheHeaders`は`GET`および`HEAD`リクエストへの成功レスポンスに`Cache-Control`ヘッダを設定するので、エラーページは決してキャッシュされません。たとえば、`routes/api.go`のこのルートは、任意のキャッシュにプランを1時間保持させます。

```go
import (
	"time"

	"go.laravel.com/middleware"
)

route.Get("/plans", plans.Index).Middleware(middleware.CacheHeaders{
	Public: true,
	MaxAge: time.Hour,
	ETag:   true,
})
```

`Public`はCDNのような共有キャッシュにレスポンスを保存させ、`Private`は訪問者のブラウザだけに保存させます。`MaxAge`はレスポンスを新鮮に保つ時間です。ほかのフィールド（`NoStore`、`SharedMaxAge`など）は残りの`Cache-Control`ディレクティブを設定します。

`ETag`があると、レスポンスの現在のバージョンをすでに持っているブラウザは、ボディの代わりに空の`304 Not Modified`を受け取ります。ハンドラは引き続き実行されるので、ETagは帯域を節約しますが、レスポンスを組み立てる作業は節約しません。

> [!WARNING]
> `web`グループはそのレスポンスにクッキー（セッションクッキーなど）を設定し、共有キャッシュはクッキーを設定するレスポンスを保持すべきではありません。`Public`は`web`グループの外のルート（APIなど）にのみ使い、ログイン済みユーザーに関する何かを見せるレスポンスには決して使わないでください。

<a name="standard-middleware"></a>
## 標準ミドルウェア

Goのミドルウェアの多くは`net/http`向けに、`http.Handler`を受け取って別の1つを返す関数として書かれています。これらの関数を1つLaravelのミドルウェアとして使うには、`web.WrapMiddleware`でラップします。ラップされたミドルウェアは、このページでミドルウェアを使うどの場所でも使えます。たとえば、これは`unrolled/secure`パッケージを使ってすべてのレスポンスに`Referrer-Policy`と`Permissions-Policy`ヘッダを追加します。

```go
import (
	"github.com/unrolled/secure"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/web"
)

Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	headers := secure.New(secure.Options{
		ReferrerPolicy:    "strict-origin-when-cross-origin",
		PermissionsPolicy: "camera=(), microphone=(), geolocation=()",
	})

	m.Global.Append(web.WrapMiddleware(headers.Handler))
},
```

Laravelはラップされたミドルウェアを、ラップした関数によって区別します。ラップされたミドルウェアを[除外](#excluding-middleware)または[削除](#customizing-the-defaults)するには、同じ関数をもう一度ラップします：`Without(web.WrapMiddleware(headers.Handler))`。

> [!NOTE]
> ラップされたミドルウェアは、ハンドラがメモリ内に組み立てるレスポンスのボディを変更でき、ファイルやストリーミングレスポンスのヘッダも変更できます。

代わりに標準の`http.Handler`をルートから提供したい場合は、ハンドラガイドの[標準ハンドラ](handlers.md#standard-handlers)のセクションを参照してください。
