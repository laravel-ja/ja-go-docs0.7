# レート制限

- [イントロダクション](#introduction)
    - [キャッシュ設定](#cache-configuration)
- [ルートのスロットル](#throttling-routes)
    - [リクエストのカウント方法](#how-requests-are-counted)
    - [複数の制限](#several-limits)
    - [すべてのクライアントで1つの制限](#one-limit-for-every-client)
    - [リクエストごとに制限を選ぶ](#choosing-a-limit-for-each-request)
    - [レスポンス](#responses)
- [独自のコードを制限する](#limiting-your-own-code)
    - [試行のクリア](#clearing-attempts)
    - [一部の試行のみをカウントする](#counting-only-some-attempts)
    - [リクエスト外](#outside-a-request)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

レート制限を使用すると、指定された時間ウィンドウ内でアクションが発生できる頻度に上限を設けられます。たとえば、各ユーザーが1分あたり60件のメッセージを投稿できるようにできます。ユーザーがその制限を超えると、Laravelは以降のリクエストを`429 Too Many Requests`レスポンスで拒否します。

レート制限は、ブルートフォースによるログイン試行からアプリケーションを保護し、大量のAPIクライアントが他のユーザーのためにアプリケーションの速度を低下させるのを防ぎ、バックグラウンドジョブを呼び出すサードパーティAPIのクォータ内に収めるのにも役立ちます。

<a name="cache-configuration"></a>
### キャッシュ設定

Laravelはアプリケーションのデフォルトの[キャッシュストア](cache.md)でレート制限の試行を追跡します。`memory`、`database`、`redis`ストアはすべてレート制限をサポートしています。`memory`ストアは単一プロセスに対してローカルで、プロセスが再起動するとリセットされるため、ローカル開発とテストにのみ使用してください。本番環境では`database`または`redis`ストアを使用して、レート制限のカウントがデプロイを経ても保持され、すべてのアプリケーションサーバがそれを共有するようにしてください。`discard`ストアはカウントを一切保持しないため、`discard`ストアではLaravelは何もスロットルしません。

<a name="throttling-routes"></a>
## ルートのスロットル

クライアントがルートを呼び出せる頻度を制限するには、ルートファイルで`middleware`パッケージのスロットルミドルウェアをアタッチします。たとえば、このルートは各クライアントが1分あたり最大60件のメッセージを投稿できるようにします。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/handlers/messages"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Post("/messages", messages.Store).
		Middleware(middleware.ThrottlePerMinute(60))
}
```

`middleware.ThrottlePerMinute`に加えて、`middleware.ThrottlePerSecond`、`middleware.ThrottlePerHour`、`middleware.ThrottlePerDay`、または独自の期間を指定する`middleware.ThrottlePer`（`middleware.ThrottlePer(100, 5*time.Minute)`）を使用できます。いずれも、チェーンメソッドで調整できる`middleware.Throttle`値を返します。

制限はウィンドウの終了時に一斉にリセットされるわけではありません。代わりに、Laravelは[トークンバケット](https://en.wikipedia.org/wiki/Token_bucket)アルゴリズムを使用します。クライアントは割り当て全体をバーストで使い切ることができ、その後時間の経過とともに試行を着実に取り戻します。1分あたり60リクエストの制限では、数秒間に60リクエストを送信したクライアントは、およそ1秒後に次のリクエストを行え、その後は毎秒1回ずつ行えます。

`Throttle`は通常の[ミドルウェア](middleware.md)であるため、ルートグループやミドルウェアグループにアタッチすることもできます。APIのすべてのルートにレート制限を掛けるには、`bootstrap/app.go`の`api`ミドルウェアグループにスロットルを追加します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.API.Append(middleware.ThrottlePerMinute(60))
},
```

同じ制限を持つルートは、各クライアントのカウントを共有します。たとえば、上記の`/messages`に60リクエストを送信したクライアントは、1分あたり60にスロットルされた他のすべてのルートでもリクエストを使い果たしています。ルートに独自のカウントを与えるには、バケット名を指定して`WithBucket`をチェーンします。

```go
route.Post("/uploads", uploads.Store).
	Middleware(middleware.ThrottlePerMinute(60).WithBucket("uploads"))
```

ルートがそれぞれスロットルを持つ複数のグループ内にある場合、すべてのスロットルがリクエストをカウントします。グループのスロットルを1つのルート（監視サービスがポーリングするヘルスチェックなど）で無効にするには、ルートで[`Without`](middleware.md#excluding-middleware)を呼び出します。

```go
route.Get("/status", status.Show).Without(middleware.Throttle{})
```

<a name="how-requests-are-counted"></a>
### リクエストのカウント方法

ログイン済みユーザーの場合、LaravelはデバイスとIPアドレスをまたいでユーザーIDごとにリクエストをカウントします。ゲストの場合、Laravelは[信頼されたプロキシ](middleware.md#trusting-proxies)が報告するクライアントアドレスを使用します。各IPv4アドレスには独自の制限があります。同じ`/64`ネットワーク上のIPv6アドレスは1つの制限を共有するため、そのネットワーク内でアドレスを変更してもカウントはリセットされません。

Laravelはセッション、またはAPIトークンを読み取る`apitokens.User`ガードのような[リクエストガード](authentication.md#stateless-authentication)からログイン済みユーザーを見つけます。リクエストガードは`auth.Via`の内部でユーザーをログインさせるため、スロットルがユーザーをゲストとしてカウントするのではなくユーザーを識別できるよう、`auth.Via`の後にスロットルを配置してください。

```go
import "go.laravel.com/auth"

route.Middleware(auth.Via(apitokens.User), middleware.ThrottlePerMinute(60)).
	Get("/me", users.Me)
```

<a name="several-limits"></a>
### 複数の制限

単一のウィンドウでは足りないことがあります。たとえば、エクスポートルートが1分あたり10件のエクスポートのバーストを許可しつつ、1日あたりの総使用量を100に制限する場合です。追加の`rate.Limit`値を指定して`WithLimits`をチェーンします。リクエストはすべての制限内に収まる場合にのみハンドラに到達します。

```go
route.Prefix("/exports").
	Middleware(middleware.ThrottlePerMinute(10).WithLimits(rate.PerDay(100))).
	Group(func(route *routing.Router) {
		// …
	})
```

<a name="one-limit-for-every-client"></a>
### すべてのクライアントで1つの制限

一部の制限はユーザーごとではなくアプリケーション全体を保護します。たとえば、すべてのトラフィックを通じた1分あたりの総サインアップ数の上限です。`Globally`をチェーンしてすべてのクライアントで1つのカウントを共有し、`WithBucket`でスロットルにバケット名を付けて、そのカウントが他のグローバルスロットルと衝突しないようにします。

```go
route.Post("/signups", signups.Store).
	Middleware(middleware.ThrottlePerMinute(1000).WithBucket("signups").Globally())
```

<a name="choosing-a-limit-for-each-request"></a>
### リクエストごとに制限を選ぶ

適切な制限が呼び出し元によって異なる場合（たとえば、有料プランでより高いAPIクォータを提供する場合）、リクエストごとに`Throttle`を構築してその`Handle`メソッドを呼び出す[ミドルウェア](middleware.md#defining-middleware)を書いてください。

たとえば、各`models.User`が`models.Team`に属し、そのプランが`APIRequestsPerMinute`を設定しているとします。このミドルウェアは`WithKey`をチェーンしてログイン済みユーザーのチームのすべてのメンバーで1つのカウントを共有し、ゲストにはより低い制限を設定します。

```go
package teams

import (
	"fmt"

	"go.laravel.com/auth"
	"go.laravel.com/middleware"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

// ThrottleAPIは各チームのAPIリクエストをプランの制限内に制限します。
type ThrottleAPI struct{}

func (ThrottleAPI) Handle(r *web.Request, next web.Next) *web.Response {
	if !auth.Check(r) {
		return middleware.ThrottlePerMinute(10).Handle(r, next)
	}

	user := r.User[models.User]()

	team, err := model.Find[models.Team](r, user.TeamID)
	if err != nil {
		return web.Fail(err)
	}

	return middleware.ThrottlePerMinute(team.APIRequestsPerMinute).
		WithKey(fmt.Sprintf("team:%d", team.ID)).
		Handle(r, next)
}
```

`WithBucket`がカウント対象の機能またはルートグループに名前を付けるのに対し、`WithKey`はログイン済みユーザーやクライアントネットワークの代わりにカウントが追跡するリクエストの持ち主を選び、`Globally`はすべてのクライアントで1つのカウントを共有します。`WithBucket`と`WithKey`を組み合わせて、同じキーで機能ごとに別々のカウントを保つことができます。バケットはまた、プランの制限が変わったときにチームの使用量を引き継ぎます。バケット付きのスロットルは、制限ではなくカウントに名前を付けるからです。

次に、`routes/web.go`のルートまたはルートグループに`teams.ThrottleAPI`をアタッチします。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/projects"
	"app/teams"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Prefix("/api").
		Middleware(teams.ThrottleAPI{}).
		Group(func(route *routing.Router) {
			route.Get("/projects", projects.Index)
			route.Post("/projects", projects.Store)
		})
}
```

<a name="responses"></a>
### レスポンス

Laravelはスロットルされたルートからのすべてのレスポンスに2つのヘッダを追加し、ルートの制限とクライアントに残っている試行回数を示します。

```text
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 42
```

制限を超えるリクエストはハンドラに到達しません。代わりに、Laravelは`429 Too Many Requests`と`Retry-After`ヘッダで応答し、そのヘッダは、クライアントが再試行する前に待つべき秒数を示します。

`429`レスポンスは`*rate.TooManyAttemptsError`[エラー](errors.md)から来るため、LaravelはJSONを期待するリクエストにはJSONをレンダリングし、それ以外にはエラーページをレンダリングします。残り待機時間を表示するInertiaページなど独自のレスポンスをレンダリングするには、`bootstrap/app.go`の`Errors`オプションの`Render`関数内でエラーを確認します。Laravelは引き続きあなたのレスポンスにレート制限ヘッダを追加します。

```go
import (
	"errors"
	"math"

	"go.laravel.com/inertia"
	"go.laravel.com/rate"
	"go.laravel.com/web"
)

Errors: web.Errors{
	Render: func(r *web.Request, err error) *web.Response {
		tooMany, ok := errors.AsType[*rate.TooManyAttemptsError](err)
		if !ok || r.ExpectsJSON() {
			return nil
		}

		seconds := max(int(math.Ceil(tooMany.RetryAfter.Seconds())), 1)

		return inertia.Render("Errors/TooManyAttempts", inertia.Props{"seconds": seconds}).
			WithStatus(429)
	},
},
```

<a name="limiting-your-own-code"></a>
## 独自のコードを制限する

すべてのレート制限がルート全体に属するわけではありません。より広いハンドラの内部でユーザーが1分あたり5メッセージを送信することを制限したり、バックグラウンドジョブからサードパーティAPIへの呼び出しをスロットルしたりできます。これらの場合は、`rate`パッケージの関数を直接呼び出します。各関数は最初にコンテキスト（ハンドラではリクエスト）を取り、次に制限対象に名前を付けるキー文字列（たとえば`messages:`の後にユーザーIDを続けたもの）を取ります。

`rate.Attempt`は試行を記録し、その試行が制限内かどうかを確認します。試行が許可されたときに残っている`rate.Quota`を返し、スロットルされたときは`*rate.TooManyAttemptsError`を返します。ハンドラではエラーを`web.Fail`に渡します。すると、スロットルされた呼び出しは`Throttle`が送るのと同じ`429`レスポンスを受け取ります。ログイン済みユーザーを必要とするルート上のこのハンドラは、各ユーザーが1分あたり5メッセージを送信できるようにします。

```go
package messages

import (
	"fmt"

	"go.laravel.com/rate"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	user := r.User[models.User]()

	if _, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5)); err != nil {
		return web.Fail(err)
	}

	// メッセージを送信

	return web.Back()
}
```

同じアクションに対して複数のウィンドウを適用するには（ルートミドルウェアの`WithLimits`と同様に）、最初の制限の後に追加の制限を渡します。試行はすべての制限内に収まる場合にのみ許可されます。キーは期間ごとに1つのカウントを保持するため、各制限に異なる期間を指定してください。

```go
_, err := rate.Attempt(r, fmt.Sprintf("messages:%d", user.ID), rate.PerMinute(5), rate.PerDay(100))
```

<a name="clearing-attempts"></a>
### 試行のクリア

成功したアクションがクライアントのレート制限をリセットすべき場合があります。たとえば、Laravelは[ログイン試行を制限](authentication.md#throttling-login-attempts)し、パスワードが一致するとカウントをクリアします。独自の制限をリセットするには、アクションが成功した後に同じキーを`rate.Clear`に渡します。

```go
if err := rate.Clear(r, fmt.Sprintf("invitations:%d", user.ID)); err != nil {
	return web.Fail(err)
}
```

<a name="counting-only-some-attempts"></a>
### 一部の試行のみをカウントする

一方、有効なリクエストで以前の失敗がクリアされないようにしつつ、失敗した試行のみをカウントしたい場合もあります。たとえばクーポンコードを引き換えるとき、有効なコードはユーザーの制限にカウントされるべきではなく、有効なコードで失敗した推測がリセットされるべきでもありません。試行をカウントせずに残りの容量を確認するには`rate.Check`を呼び出し、試行が失敗したときにのみ`rate.Hit`を呼び出します。

このハンドラは各ユーザーに1時間あたり5つの無効なクーポンコードを許可します。

```go
package coupons

import (
	"errors"
	"fmt"

	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/rate"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type RedeemCoupon struct {
	Code string `json:"code"`
}

func (f *RedeemCoupon) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Code, rule.Required, rule.Max(64)),
	)
}

func Store(r *web.Request) *web.Response {
	user := r.User[models.User]()

	form, err := r.Validate[RedeemCoupon]()
	if err != nil {
		return web.Fail(err)
	}

	limit := rate.PerHour(5)
	key := fmt.Sprintf("coupon-failures:%d", user.ID)

	if _, err := rate.Check(r, key, limit); err != nil {
		return web.Fail(err)
	}

	coupon, err := model.Query[models.Coupon]().
		WhereEq("code", form.Code).
		First(r)
	if _, missing := errors.AsType[*db.NotFoundError](err); missing {
		if hitErr := rate.Hit(r, key, limit); hitErr != nil {
			return web.Fail(hitErr)
		}

		return web.Invalid("code", "That coupon code is invalid.")
	}
	if err != nil {
		return web.Fail(err)
	}

	// クーポンを適用

	return web.Back()
}
```

<a name="outside-a-request"></a>
### リクエスト外

[クエージョブ](queues.md)の内部では、`Handle`から`*rate.TooManyAttemptsError`を返すと、ジョブを失敗させる代わりに、レート制限で実行が許可されるまでジョブをキューに戻します。たとえば、このジョブは何個のワーカが実行しても、メールプロバイダの1秒あたり14送信の制限内に収まります。

```go
package jobs

import (
	"context"
	"time"

	"go.laravel.com/queue"
	"go.laravel.com/rate"
)

type SendNewsletter struct {
	UserID int64
}

func (SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	if _, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14)); err != nil {
		return err
	}

	// ニュースレターを送信

	return nil
}
```

レート制限されたジョブは実行されるまでに何度もリリースされる可能性があるため、ジョブには固定の試行回数ではなく`RetryFor`を与えます。次に利用可能な試行がジョブの`RetryFor`を超える場合、ワーカはジョブを待機させるのではなく、`*rate.TooManyAttemptsError`で直ちにジョブを失敗させます。リリースを許可しつつ実際の失敗にも上限を設けるには、[エラーの制限](queues.md#limiting-errors)で説明されているように`MaxErrors`を設定します。

ジョブがレート制限に達したときのカスタム動作（たとえばニュースレターを破棄するなど）が必要な場合は、エラーを返すのではなく`errors.AsType`でエラーを確認します。`nil`を返すと、何も送信せずにジョブを終了します。

```go
_, err := rate.Attempt(ctx, "newsletter", rate.PerSecond(14))
if _, ok := errors.AsType[*rate.TooManyAttemptsError](err); ok {
	return nil
}
if err != nil {
	return err
}

// ニュースレターを送信
```

<a name="testing"></a>
## テスト

各テストは空の`memory`キャッシュで独自のアプリケーションを構築するため、レート制限のカウントがテスト間で漏れることはありません。時間の経過とともに制限が回復することを確認するには、スリープする代わりに[時間を進め](testing.md#time-travel)てください。

```go
package feature_test

import (
	"testing"
	"time"

	"app/tests"
)

func TestMessagesAreThrottled(t *testing.T) {
	client := tests.New(t)

	for range 60 {
		client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
	}

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).
		AssertTooManyRequests().
		AssertHeader("X-RateLimit-Remaining", "0")

	client.Travel(2 * time.Minute)

	client.PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
}
```

テストリクエストはデフォルトで`192.0.2.1`から来ます。複数のゲストクライアントをシミュレートするには`WithIP`を、ユーザーごとの制限をテストするには`ActingAs`を使用します。

```go
client.WithIP("203.0.113.7").PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()

client.ActingAs(&user).PostJSON("/api/messages", map[string]any{"body": "Hello"}).AssertOK()
```
