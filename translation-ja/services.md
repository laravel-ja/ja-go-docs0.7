# サービス

- [イントロダクション](#introduction)
- [サービスの構築](#building-your-services)
    - [他のサービスへの依存](#depending-on-other-services)
    - [インターフェイスと具象型](#interfaces-and-concrete-types)
    - [再利用可能なHTTPクライアント](#reusable-http-clients)
- [サービスの使用](#using-services)
    - [ハンドラとミドルウェア内で](#in-handlers-and-middleware)
    - [ジョブ、コマンド、ドメインパッケージ内で](#in-jobs-commands-and-domain-packages)
- [アプリケーションの成長に合わせたサービスの整理](#organizing-services-as-your-application-grows)
    - [`Services`に置くべきもの](#what-belongs-on-services)
    - [インポートサイクルの回避](#avoiding-import-cycles)
- [共有状態と並行性](#shared-state-and-concurrency)
- [サービスを使ったテスト](#testing-with-services)

<a name="introduction"></a>
## イントロダクション

ほとんどのアプリケーションは、決済プロバイダのクライアント、検索クライアント、ジオコーダなど、起動時に一度構築して多くのハンドラやジョブで共有する依存関係に頼っています。リクエストごとにクライアントを構築すると接続を浪費し、環境の検索を繰り返すことになります。一方で、すべての依存関係をルートファイル、ジョブの構造体、ヘルパ関数を通して渡すと、あらゆるシグネチャに雑多なものが加わります。

アプリケーションは、`services/services.go`にある`services`パッケージでこれを解決できます。このパッケージは、アプリケーションの共有依存関係を保持する`Services`構造体、起動時に環境からそれらを一度構築する`New`関数、そして任意のリクエストや[コンテキスト](context.md)からそれらを取り出す`From`関数を定義します。

```go
// services/services.go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct{}

func New(env *config.Env, app *laravel.App) Services {
	return Services{}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

`bootstrap/app.go`では、`Services: laravel.BuildServices(services.New)`がコンストラクタをアプリケーションに登録します。Laravelは独自のサブシステム（データベース、キャッシュ、キュー、トレーシングなど）を構築した後に`services.New`を一度呼び出し、その結果の`*Services`をアプリケーションにアタッチします。サービスはパッケージレベルのグローバルではなくアプリケーション上に存在するため、各テストは独立した`Services`を構築し、並行して実行されている他のテストに影響を与えずにフィールドを差し替えられます。

Laravelの組み込みサブシステム（データベース、キャッシュ、メーラ、ストレージディスク、キュー）は、`db.Table`や`mail.To`のような独自のパッケージを通じてすでにコンテキストにアタッチされています。`services.Services`に追加するのは、アプリケーション独自のクライアント、SDK、カスタム設定だけです。

<a name="building-your-services"></a>
## サービスの構築

アプリケーションがStripeのような外部サービスと通信する場合、クライアントを`billing`のような専用パッケージに書き、そのインスタンスを`services/services.go`で接続します。たとえばこの`billing`パッケージは、決済プロバイダを`Client`型の背後にラップします。

```go
// billing/client.go
package billing

import (
	"context"
	"errors"
	"net/url"
	"strconv"

	"go.laravel.com/httpclient"
)

type Client struct {
	key      string
	currency string
}

func NewClient(key, currency string) *Client {
	return &Client{key: key, currency: currency}
}

func (c *Client) Charge(ctx context.Context, cents int64) error {
	if c.key == "" {
		return errors.New("billing: STRIPE_KEY is not set")
	}

	_, err := httpclient.Token(c.key).
		Form(url.Values{
			"amount":   {strconv.FormatInt(cents, 10)},
			"currency": {c.currency},
		}).
		EnsureSuccessful().
		Post(ctx, "https://api.stripe.com/v1/payment_intents")

	return err
}
```

次に、`Services`に`Billing`フィールドを追加し、`services.New`の中でクライアントを構築します。Laravelは自身の設定を読むのと同じ`*config.Env`を渡すので、ローカルでは`.env`から、本番環境ではプロセス環境から変数を取得します。

```go
// services/services.go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/billing"
)

type Services struct {
	Billing *billing.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY"),
			env.String("BILLING_CURRENCY", "usd"),
		),
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

環境変数が無効な値、たとえば`env.Int`が数値を期待している場所にテキストが入っているような場合、Laravelは起動時に停止して問題を列挙します。`env`から型付き変数を読む方法の詳細は、設定ガイドの[独自の設定](configuration.md#your-own-settings)のセクションを参照してください。

> [!NOTE]
> `services.New`ではシークレットを`env.String`で読み、キーなしでクライアントが呼ばれた場合にエラーを返してください。Laravelはすべてのコンソールコマンドのためにサービスを構築するので、`services.New`の途中で失敗すると、まだ`.env`ファイルがない新規クローンで`laravel key:generate`のようなコマンドが実行できなくなります。

<a name="depending-on-other-services"></a>
### 他のサービスへの依存

あるサービスが別のサービスを必要とする場合、最初の依存関係を`services.New`で構築し、2つ目のサービスのコンストラクタに渡します。たとえば、`billing.Client`がカードに課金する前に消費税を計算する`tax.Calculator`を必要とするなら、先に`taxCalculator`を構築し、それを`billing.NewClient`に渡します。

```go
// services/services.go
func New(env *config.Env, app *laravel.App) Services {
	taxCalculator := tax.NewCalculator(env.String("TAX_API_KEY"))

	billingClient := billing.NewClient(
		env.String("STRIPE_KEY"),
		env.String("BILLING_CURRENCY", "usd"),
		taxCalculator,
	)

	return Services{
		Tax:     taxCalculator,
		Billing: billingClient,
	}
}
```

依存関係を明示的に渡すことで、依存関係のグラフが1か所で見える状態に保たれ、アプリケーションが実行される前にGoコンパイラが引数の不足を検出できます。

<a name="interfaces-and-concrete-types"></a>
### インターフェイスと具象型

まずは`Services`で`*billing.Client`のような具象ポインタ型を使います。実装が複数ある場合や、テストでHTTPテストサーバを起動せずに軽量なインメモリのフェイクを差し込みたい場合に、インターフェイスのフィールドを検討してください。

たとえば`geo`パッケージは、Mapboxの実装と並べて小さな`Geocoder`インターフェイスを定義できます。

```go
// geo/geocoder.go
package geo

import "context"

type Coordinates struct {
	Latitude  float64
	Longitude float64
}

type Geocoder interface {
	Locate(ctx context.Context, address string) (Coordinates, error)
}
```

`services/services.go`では、フィールドを`geo.Geocoder`インターフェイスとして型付けし、`New`で本番用の実装を接続します。

```go
// services/services.go
type Services struct {
	Billing  *billing.Client
	Geocoder geo.Geocoder
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY"),
			env.String("BILLING_CURRENCY", "usd"),
		),
		Geocoder: geo.NewMapbox(env.String("MAPBOX_TOKEN")),
	}
}
```

<a name="reusable-http-clients"></a>
### 再利用可能なHTTPクライアント

統合が必要とするのが設定済みのベースURL、ベアラートークン、タイムアウトだけなら、独自のラッパーパッケージは必要ありません。再利用可能な`*httpclient.Client`テンプレートを`Services`に直接保存します。

```go
// services/services.go
type Services struct {
	GitHub *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		GitHub: httpclient.BaseURL("https://api.github.com").
			Token(env.String("GITHUB_TOKEN")).
			AcceptJSON().
			EnsureSuccessful(),
	}
}
```

テンプレートを`httpclient.BaseURL`から開始すると、`Get`や`Post`に渡すコンテキスト内のアプリケーションを通してリクエストが送られるので、テストでは引き続き`httpclienttest`がそれをインターセプトできます。詳細は、HTTPクライアントガイドの[ベースURLと再利用可能なクライアント](http-client.md#base-urls-and-reusable-clients)のセクションを参照してください。

<a name="using-services"></a>
## サービスの使用

<a name="in-handlers-and-middleware"></a>
### ハンドラとミドルウェア内で

ハンドラや[ミドルウェア](middleware.md)でリクエスト`r`を`services.From`に渡すと、アプリケーションのサービスを読み取れます。

```go
// handlers/invoices/invoices.go
package invoices

import (
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	if err := services.From(r).Billing.Charge(r, 2000); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

<a name="in-jobs-commands-and-domain-packages"></a>
### ジョブ、コマンド、ドメインパッケージ内で

ハンドラの外では、関数は`*web.Request`の代わりに`ctx context.Context`を受け取ります。その`ctx`を`services.From(ctx)`に渡すことで、キューに入れられたジョブ、イベントリスナ、コンソールコマンド、スケジュールされたタスク、またはハンドラからそのコードが動作します。たとえば次のキューのジョブは、同じ`Billing`クライアントを使って請求書に課金します。

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	AmountCents int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.AmountCents)
}
```

インストールされたLaravelパッケージは独自のサービスを別に登録し、`inspire.From(r)`のような独自の`From`ヘルパを公開します。独自のサービスを持つパッケージの書き方については、パッケージ開発ガイドの[サービス](packages.md#services)のセクションを参照してください。

<a name="organizing-services-as-your-application-grows"></a>
## アプリケーションの成長に合わせたサービスの整理

小さなアプリケーションでは、小さな設定構造体や短いヘルパファイルを`services`ディレクトリに置いても問題ありません。アプリケーションが成長するにつれて、`services`パッケージは薄く保ち、`services/services.go`が`Services`構造体、`New`、`From`に集中できるようにします。そして、実際の統合やドメイン領域ごとに、ルート直下の独自パッケージへ置きます。

```text
bootstrap/
    app.go              # Services: laravel.BuildServices(services.New)を登録
services/
    services.go         # Services、New、Fromを保持
billing/
    client.go           # Stripeクライアントと型
    middleware.go       # billing.Subscribedミドルウェア
search/
    client.go           # 検索インデックスクライアント
geo/
    geocoder.go         # Geocoderインターフェイス
    mapbox.go           # Mapboxの実装
orders/
    place.go            # orders.Place(ctx, ...)などのドメイン関数
handlers/
    orders/             # orders.Place(r, ...)を呼ぶHTTPハンドラ
jobs/
    charge_invoice.go   # services.From(ctx)やordersを呼ぶキューのジョブ
```

`services/`内のすべてのファイルは同じGoパッケージ（`package services`）の一部です。10の統合を1つのディレクトリに置くと、名前が衝突しないようにすべての型とヘルパに接頭辞を付ける必要があります（`StripeClient`、`StripeError`、`SearchClient`、`SearchError`）。各統合を独自のパッケージにすれば、名前が簡潔に保たれ（`billing.Client`、`search.Client`、`geo.Geocoder`）、各パッケージが関連するコードをまとめて置けます。たとえば`billing.Subscribed`ミドルウェアを`billing.Client`の隣に置けます。

<a name="what-belongs-on-services"></a>
### `Services`に置くべきもの

値が起動時の設定、外部SDKや接続プール、再利用可能な`httpclient.Client`、またはバッファ付きのメトリクスライタのようなプロセス内の共有状態を必要とする場合は、`services.Services`にフィールドを追加します。

ステートレスなドメインロジックは、構造体も`Services`のフィールドも必要としません。フィールドのない`OrderService`構造体を作って`services.New`で登録する代わりに、`orders`のようなドメインパッケージに、最初の引数として`ctx context.Context`を受け取る普通の関数を書きます。それらの関数は、データベースにクエリし、イベントをディスパッチし、`services.From(ctx)`を直接呼び出せます。

```go
// orders/place.go
package orders

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/services"
)

func Place(ctx context.Context, userID int64, totalCents int64) (models.Order, error) {
	if err := services.From(ctx).Billing.Charge(ctx, totalCents); err != nil {
		return models.Order{}, err
	}

	order := models.Order{
		UserID:     userID,
		TotalCents: totalCents,
	}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	return order, nil
}
```

ログイン中のユーザーや現在のテナントなど、1つのリクエストにスコープされた値も`Services`に置くべきものではありません。ユーザーは`r.User`（または`ctx`から`auth.User`）で読み取るか、[独自の値の追加](context.md#adding-values-of-your-own)で説明しているように、リクエスト全体の値をリクエストのコンテキストにアタッチします。

<a name="avoiding-import-cycles"></a>
### インポートサイクルの回避

Goはパッケージの循環インポートを禁止しているため、アプリケーションのパッケージは一方向の依存関係の流れに従います。

```text
bootstrap -> handlers, jobs, commands -> orders -> services -> billing, search, geo
```

- `bootstrap`はルート、ハンドラ、ジョブ、コマンド、`services`をインポートします。
- `handlers`、`jobs`、`commands`、`listeners`、および`orders`のようなドメインパッケージは、`services.From(ctx)`を呼ぶために`services`をインポートします。
- `services`は、`services.New`が構築できるように、`billing`、`search`、`geo`のような統合パッケージをインポートします。

`services`が`billing`をインポートしているため、`billing`パッケージは`services`をインポートしてはいけません。`billing`が別のサービスを必要とする場合は、[他のサービスへの依存](#depending-on-other-services)で示すように、`billing.NewClient`のパラメータとして受け取り、`services.New`から渡します。統合パッケージを`services`から独立させることは、単体テストで直接テストしやすくもします。

<a name="shared-state-and-concurrency"></a>
## 共有状態と並行性

すべてのHTTPリクエスト、キューのジョブ、リスナ、コンソールコマンドは、`services.New`が構築した同じ`*services.Services`インスタンスを共有します。そのため、`Services`に保存する各サービスは、複数のゴルーチンから同時に呼び出しても安全でなければなりません。

ログイン中のユーザーやリクエストのロケールなど、リクエストごとの値をサービス構造体のフィールドに保存しないでください。リクエスト固有の値はメソッドの引数として渡すか、代わりに`ctx`引数から読み取ります。サービスがキャッシュのマップやメトリクスのバッファのような可変のインメモリ状態を持つ場合は、その状態を`sync.Mutex`やアトミック値で保護し、`go test -race ./...`でテストスイートを実行してデータ競合を早期に検出します。

<a name="testing-with-services"></a>
## サービスを使ったテスト

`tests.New(t)`を呼ぶ各テストは、テストの環境（`.env.testing`または`.env`、さらに`tests/tests.go`の上書きとテストごとの`laraveltest.Env`）から作成された新しい`*services.Services`インスタンスで、独自のアプリケーションを構築します。どのテストも他のテストとサービスを共有しないため、機能テストで外部依存関係を制御するクリーンな方法が3つあります。

1. **テスト用の環境変数を指定する。** テストが`services.New`で読まれる特定の設定を必要とする場合は、`laraveltest.Env`を`tests.New`に渡します。たとえば`laraveltest.Env(map[string]string{"BILLING_CURRENCY": "eur"})`です。
2. **`services.From(client.Context())`のフィールドを置き換える。** リクエストを送る前に、フェイク実装や`httptest.Server`を指すクライアントを、テストアプリケーションの`Services`構造体に直接代入します。たとえば`services.From(client.Context()).Geocoder = &fakeGeocoder{}`です。テストが終了したときに復元するものは何もありません。
3. **`httpclienttest`でHTTPリクエストをフェイクする。** サービスがLaravelの`httpclient`パッケージを通じてリクエストを送る場合は、サービスを置き換えずに、`httpclienttest.New(t, client)`で送信されるHTTP呼び出しをフェイクします。

テストでサービスを差し替えたりHTTPレスポンスをフェイクしたりする完全な例は、テストガイドの[依存関係の置き換え](testing.md#replacing-dependencies)のセクションと、HTTPクライアントガイドの[テスト](http-client.md#testing)のセクションを参照してください。
