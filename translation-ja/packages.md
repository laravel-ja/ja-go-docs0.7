# パッケージ開発

- [イントロダクション](#introduction)
- [パッケージの作成](#creating-a-package)
- [Registerメソッド](#the-register-method)
    - [パッケージが追加できるもの](#what-a-package-can-add)
    - [追加パッケージの登録](#registering-additional-packages)
    - [カスタムレジストラビルダ](#custom-registrar-builders)
- [パッケージのインストール](#installing-a-package)
    - [モジュールの追加](#adding-the-module)
    - [パッケージをリストに載せる](#listing-the-package)
- [設定](#configuration)
- [サービス](#services)
- [ルート](#routes)
- [ミドルウェア](#middleware)
- [ビュー](#views)
- [アセット](#assets)
    - [Viteによるアセットのビルド](#building-assets-with-vite)
- [マイグレーション](#migrations)
    - [シーダ](#seeders)
- [コマンドとスケジュールされたタスク](#commands)
- [フィーチャーフラグ](#feature-flags)
- [エラー](#errors)
- [ログ](#logging)
- [起動時のチェック](#checks-at-startup)
- [パッケージのテスト](#testing-packages)

<a name="introduction"></a>
## イントロダクション

パッケージは、Laravelを再利用可能な機能で拡張する主な方法です。支払いプロバイダ向けのクライアントから、独自のルート、ビュー、データベーステーブルを持つ完全な管理パネルまで、さまざまなものがあります。

支払いプロバイダ向けのSDKのような汎用のGoモジュールは、どのGoプログラムでも動作し、いつもどおり`go get`で追加できます。Laravelパッケージはその一歩先を行きます。Laravelパッケージは`laravel.Package`を実装する型を持つ普通のGoモジュールで、その型の[`Register`メソッド](#the-register-method)を通じて、インストールするすべてのアプリケーションに設定、サービス、ルート、ビュー、アセット、マイグレーションを追加します。

各部分を説明するために、`github.com/example/inspire`を構築します。独自の設定、サービス、ルート、ミドルウェア、ビュー、スタイルシートで名言を提供するパッケージです。

<a name="creating-a-package"></a>
## パッケージの作成

パッケージ用のモジュールを作成し、そこにLaravelを追加します。

```shell
go mod init github.com/example/inspire
go get go.laravel.com
```

<a name="the-register-method"></a>
## Registerメソッド

パッケージとは、`*laravel.Registrar`を受け取る`Register`メソッドを持つ任意の型です。そのメソッドは、パッケージがアプリケーションに追加するすべてのものの入口です。名言パッケージは名言を`Quotes`型に保持し、その`New`関数はアプリケーションがインストールする値を返します。

```go
// inspireパッケージはLaravelアプリケーションで名言を提供する
package inspire

import (
	"math/rand/v2"

	laravel "go.laravel.com"
)

// Quotes は名言の集まり。laravel.Options.Packages でインストールする
type Quotes struct {
	all []string
}

// New はパッケージを返す
func New() *Quotes {
	return &Quotes{}
}

// Register はアプリケーションにパッケージをインストールする
func (q *Quotes) Register(app *laravel.Registrar) error {
	// 設定を読んでから、ルート、ミドルウェア、ビュー、コマンドなどを追加する

	return nil
}

// Random は名言の1つを返す
func (q *Quotes) Random() string {
	return q.all[rand.IntN(len(q.all))]
}
```

Laravelはアプリケーションの起動時に、リクエストを処理したりコマンドを実行したりする前に、インストールされた各パッケージの`Register`メソッドを呼び出します。パッケージは`Register`の先頭で[設定](#configuration)を読むので、それを用いて何を追加するか決められます。エラーを返すとアプリケーションの起動が止まり、これによりデプロイ時に[不正な設定を検出](#checks-at-startup)できます。

<a name="what-a-package-can-add"></a>
### パッケージが追加できるもの

`Register`の内部では、`*laravel.Registrar`が、アプリケーションが`bootstrap/app.go`で設定する各オプションに対応するメソッドを持っています。

| メソッド | 追加するもの | `laravel.Options`での対応 |
| --- | --- | --- |
| `Env()`, `Config()` | なし。[自分の設定](#configuration)を読むための環境と、アプリケーションの最終的な設定を返します。 | `Env`, `Config` |
| `Packages` | パッケージに同梱される[追加パッケージ](#registering-additional-packages) | `Packages` |
| `Services` | パッケージの[サービス](#services)。ジョブやアプリケーションのハンドラはコンテキストを通じてそれを見つけます | `Services` |
| `Web`, `API`, `Bare` | WebグループまたはAPIグループの[ルート](#routes)。あるいはプレフィックスもグループミドルウェアもない素のルート | `Routes.Web`, `Routes.API`, `Routes.Bare` |
| `Channels` | パッケージの[ブロードキャストチャンネル](#routes)を購読できるユーザー | `Routes.Channels` |
| `Middleware` | グローバル、Web、APIの[ミドルウェア](#middleware) | `Middleware` |
| `Views`, `ViewFuncs` | [ビュー](#views)の名前空間と、すべてのビューが呼び出せる[関数](templates.md#functions-of-your-own) | `Views`, `ViewFuncs` |
| `Assets` | `/vendor/<namespace>/`で配信される埋め込み[アセット](#assets) | なし |
| `Migrations`, `Seeders` | `migrate`が実行する[マイグレーション](#migrations)と、`db:seed`が実行する[シーダ](#seeders) | `Migrations`, `Seeders` |
| `Commands` | [コンソールコマンド](#commands) | `Commands` |
| `Jobs`, `Workflows`, `Schedule` | [キューに入るジョブとスケジュールされたタスク](#commands)、および永続的な[ワークフロー](workflows.md) | `Jobs`, `Workflows`, `Schedule` |
| `Listeners` | [イベントリスナ](events.md#listeners-from-packages) | `Listeners` |
| `Ticks` | 各サーバプロセス内で繰り返される[ティック](tasks.md#ticks) | `Ticks` |
| `Features` | [フィーチャーフラグ](#feature-flags) | `Features` |
| `Errors` | カスタムの[エラー](#errors)の報告とレンダリング | `Errors` |
| `LogHandler` | すべてのレコードを見る[ログハンドラ](#logging) | `LogHandler` |
| `CacheStore`, `SessionStore`, `FeatureStore`, `WorkflowStore` | アプリケーションが名前で選択するカスタムストア（[カスタムキャッシュストア](cache.md#cache-stores-of-your-own)や[カスタムセッションストア](session.md#session-stores-of-your-own)など） | `CacheStores`, `SessionStores`, `FeatureStore`, `WorkflowStore` |
| `StorageDriver` | `config.CustomDisk`ディスクと`storage.Build`用のカスタム[ストレージドライバ](filesystem.md#custom-drivers) | `StorageDrivers` |
| `Mailer`, `QueueConnection`, `NotificationChannels`, `SlackActions` | [メーラ](mail.md#writing-a-transport)、[キューコネクション](queues.md#writing-a-driver)、[通知チャンネル](notifications.md#package-channels)、または[Slackアクション](notifications.md#writing-actions) | `Mailers`, `QueueConnections`, `NotificationChannels`, `SlackActions` |
| `SearchEngine` | `SEARCH_ENGINE`が選択する[検索エンジン](search.md#custom-engines) | `SearchEngines` |

パッケージがストアを追加するときは、`vault`のように固有の名前を付けてください。アプリケーションは、Laravel組み込みのストアに使うのと同じ設定でそのストアを選択します（たとえば`CACHE_STORE=vault`）。

<a name="registering-additional-packages"></a>
### 追加パッケージの登録

大きなパッケージは、機能ごとにより小さなパッケージに分割されていたり、アプリケーションが1つずつ組み込まなくて済むよう補助パッケージを同梱していたりします。たとえば監視パッケージが、ヘルスチェックと稼働時間追跡を別々のパッケージに分割しつつ、アプリケーションがインストールする単一の入口を公開する場合があります。こうした子パッケージは、パッケージの`Register`メソッドから`app.Packages`で登録できます。

```go
package monitoring

import (
	laravel "go.laravel.com"

	"github.com/example/monitoring/health"
	"github.com/example/monitoring/uptime"
)

type Monitoring struct{}

func New() *Monitoring {
	return &Monitoring{}
}

func (m *Monitoring) Register(app *laravel.Registrar) error {
	app.Packages(health.New(), uptime.New())

	return nil
}
```

利用するアプリケーションは`bootstrap/app.go`に`monitoring.New()`をリストするだけで済みます。Laravelは追加された各パッケージの`Register`メソッドを、親の直後、リストした順に実行し、起動時のエラーは失敗した子パッケージに帰属させます。子パッケージもさらにパッケージを登録できます。追加されたパッケージの型はそれぞれ最大1回だけ実行されるので、2つのパッケージが同じ共有パッケージを同梱している場合や、アプリケーションが`Options.Packages`にそのパッケージをすでにリストしている場合、Laravelは重複をスキップします。

<a name="custom-registrar-builders"></a>
### カスタムレジストラビルダ

他のパッケージや利用するアプリケーションが起動中に拡張する必要があるパッケージを作っている場合があります。たとえばヘルスチェックパッケージが、Laravelがパッケージに`app.Web`でルートを、`app.Commands`でコマンドを追加させるのと同じように、アプリケーションと他のパッケージが独自のチェックを登録できるようにする場合です。

`Register`や`Options.Register`の内部で`laravel.Builder[T](app)`を呼び出すと、初回呼び出しで`new(T)`を割り当てて変更可能な`*T`を返します。呼び出し元にきれいなAPIを提供するため、パッケージの`From`ヘルパの隣にあるヘルパ関数で`laravel.Builder`をラップしてください。

```go
package health

import (
	"context"

	laravel "go.laravel.com"
)

type Check struct {
	Name string
	Run  func() bool
}

type Checks struct {
	checks []Check
}

func (c *Checks) Add(name string, run func() bool) *Checks {
	c.checks = append(c.checks, Check{Name: name, Run: run})

	return c
}

func (c *Checks) Failing() []string {
	var failed []string
	for _, check := range c.checks {
		if !check.Run() {
			failed = append(failed, check.Name)
		}
	}

	return failed
}

// For は起動時登録中にアプリケーションのChecksビルダを返す
func For(app *laravel.Registrar) *Checks {
	return laravel.Builder[Checks](app)
}

// From は登録済みのChecksをctxから返す
func From(ctx context.Context) *Checks {
	return laravel.ServicesOf[*Checks](ctx)
}
```

他のパッケージと利用するアプリケーションは、自身の`Register`メソッドや`Options.Register`コールバックの中で`health.For(app)`を呼び出せます。

```go
func (q *QueuePackage) Register(app *laravel.Registrar) error {
	health.For(app).Add("queue", func() bool { return true })

	return nil
}
```

```go
// bootstrap/app.go（利用するアプリケーション内）
laravel.Options{
	Register: func(app *laravel.Registrar) error {
		health.For(app).Add("disk", func() bool { return true })

		return nil
	},
}
```

すべてのパッケージと`Options.Register`コールバックの実行が完了すると、Laravelは各ビルダを`*T`型のサービスとして登録します（`Options.Register`が`app.Services`で`*T`を明示的に置き換えていない場合）。ハンドラ、ジョブ、コマンドはその後、パッケージの`From`ヘルパを通じてそれを取得できます。

```go
func Show(r *web.Request) *web.Response {
	if len(health.From(r).Failing()) > 0 {
		return web.Abort(http.StatusServiceUnavailable)
	}

	return web.Text("OK")
}
```

> [!NOTE]
> Laravelは、登録中に何かが`laravel.Builder[T](app)`を呼び出した場合にのみ、ビルダをサービスとして登録します。アプリケーションがチェックを1つも登録していなくても`health.From(r)`が動作するよう、パッケージ自身の`Register`メソッド内で`health.For(app)`を呼び出してください。

<a name="installing-a-package"></a>
## パッケージのインストール

Laravelパッケージをアプリケーションにインストールするには、明示的な2つの手順が必要です。アプリケーションにモジュールを追加することと、パッケージを`bootstrap/app.go`にリストすることです。パッケージを明示的にリストすることで、アプリケーションの起動処理が透明になり、アプリケーションが読み込むすべてのパッケージを1か所で確認できます。

<a name="adding-the-module"></a>
### モジュールの追加

アプリケーションのルートディレクトリで、`go get`を使ってパッケージを追加します。

```shell
go get github.com/example/inspire
```

Goは最新バージョンを解決し、`go.mod`の`require`ブロックにモジュールを追加します。

```text
require github.com/example/inspire v0.1.0
```

アプリケーションと並行してパッケージを開発する場合は、アプリケーションのディレクトリで`go work init . ../inspire`を実行してワークスペースを作成し、代わりにローカルのチェックアウトをGoに参照させられます。

<a name="listing-the-package"></a>
### パッケージをリストに載せる

モジュールを追加するとその型をインポートできるようになりますが、まだアプリケーションには何も追加されません。パッケージの設定、サービス、ルート、ビュー、ミドルウェア、マイグレーションを有効にするには、パッケージを`bootstrap/app.go`の`Packages`に追加します。

```go
package bootstrap

import (
	"github.com/example/inspire"
	laravel "go.laravel.com"
)

func Options() laravel.Options {
	return laravel.Options{
		Packages: []laravel.Package{inspire.New()},
		// …
	}
}
```

Laravelはパッケージをリストした順に登録するので、後からリストしたパッケージは、前のパッケージのミドルウェアの後に自身のミドルウェアを追加します。アプリケーション自身のオプション（`Middleware`、`Commands`、`Errors`など）は常にすべてのパッケージの後に適用されるので、アプリケーションはパッケージが追加したものを変更したり削除したりできます。テストも同じ`bootstrap.Options`からアプリケーションを構築するので、テストでもパッケージがインストールされます。

<a name="configuration"></a>
## 設定

ほとんどのパッケージは、APIキーや機能が有効かどうかなど、各アプリケーションが選択する設定を公開します。パッケージに`Config`型を用意し、`Register`の先頭で`app.Env()`からその値を埋めます。これはLaravelが自身の設定を読むのと同じ環境なので、パッケージの設定は開発者のマシンでは`.env`から、サーバではプロセスの環境から取得されます。

```go
// Config はパッケージの設定
type Config struct {
	// Header はすべてのWebレスポンスにX-Inspirationヘッダを追加する
	// INSPIRE_HEADER で設定し、設定しない場合は有効
	Header bool
	// Quotes は組み込みの名言に追加される。INSPIRE_QUOTES で設定し、
	// | で区切る
	Quotes []string
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	env := app.Env()
	cfg := Config{
		Header: env.Bool("INSPIRE_HEADER", true),
		Quotes: strings.FieldsFunc(env.String("INSPIRE_QUOTES"), func(c rune) bool {
			return c == '|'
		}),
	}
	q.all = slices.Concat(builtIn, cfg.Quotes)

	// …

	return nil
}
```

ここで、`builtIn`はパッケージ独自の名言リストです。`INSPIRE_HEADER=maybe`のように解析できない値が変数に含まれている場合、アプリケーションは起動を拒否し、そのエラーにはLaravel自身の無効な設定と並べてパッケージの設定が表示されます。

アプリケーションが、環境ではなくコードで値を設定する必要がある場合があります。たとえば独自の名言を追加する場合です。それをサポートするには、パッケージが環境から設定を読んだ後に設定を変更する関数を`New`に受け取らせます。

```go
// Quotes は名言の集まり。laravel.Options.Packages でインストールする
type Quotes struct {
	configure []func(cfg *Config)
	all       []string
}

// New はパッケージを返す。各configure関数は、パッケージが環境から
// 読み取った設定を変更する
func New(configure ...func(cfg *Config)) *Quotes {
	return &Quotes{configure: configure}
}
```

`Register`内では、環境を読んだ後、設定を使う前に、それらの関数をそれぞれ呼び出します。

```go
for _, change := range q.configure {
	change(&cfg)
}
q.all = slices.Concat(builtIn, cfg.Quotes)
```

パッケージをインストールするアプリケーションは、`bootstrap/app.go`で変更を`inspire.New`に渡し、それ以外の設定はパッケージが環境から読んだ値を保ちます。

```go
Packages: []laravel.Package{
	inspire.New(func(cfg *inspire.Config) {
		cfg.Quotes = append(cfg.Quotes, "Ship it. - Taylor")
	}),
},
```

<a name="services"></a>
## サービス

`New`が返す`*Quotes`値は名言を保持しているので、パッケージのサービスでもあります。パッケージのルートは`Register`内でその値を直接使えますが、[ジョブ](#commands)は使えません。ワーカはキューに入れられたデータから各ジョブを構築するからです。その値を`app.Services`で登録し、コンテキストからその値を返す`From`関数をパッケージに用意してください。

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)

	// …

	return nil
}

// From はctxのアプリケーションがインストールしたQuotesを返す
func From(ctx context.Context) *Quotes {
	return laravel.ServicesOf[*Quotes](ctx)
}
```

`laravel.ServicesOf`はコンテキストが運ぶアプリケーションの中で型によってサービスを探すので、パッケージに属する型を登録してください。2つのパッケージが同じ型のサービスを登録すると、アプリケーションは起動を拒否します。ジョブは受け取った`ctx`から名言に到達でき、アプリケーションのハンドラはリクエストから到達できます。

```go
quote := inspire.From(r).Random()
```

アプリケーションが`bootstrap.Options`にパッケージをリストしていない場合、`From`はパニックします。その誤りは個々のリクエストではなくアプリケーションのセットアップにあるからです。

<a name="routes"></a>
## ルート

Webグループにルートを追加するには`app.Web`を、`/api`の下のAPIグループに追加するには`app.API`を使います。`/api`プレフィックスを持たせたくない、あるいはWebグループのセッションやCSRFミドルウェアを実行したくないエンドポイント（支払いプロバイダのWebhookなど）には`app.Bare`を使います。各メソッドは、アプリケーションのルートファイルにあるものと同じ形の関数を受け取ります。その関数はルータとアプリケーションの設定を受け取り、ルートは追加したグループのミドルウェアを実行します。

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Web(func(route *routing.Router, cfg *config.Config) {
		route.Get("/inspire", q.Show).Name("inspire")
		route.Get("/inspire/page", q.Page).Name("inspire.page")
	})

	return nil
}

// Show はGET /inspireにランダムな名言で応答する
func (q *Quotes) Show(r *web.Request) *web.Response {
	return web.Text(q.Random())
}
```

ルート名はアプリケーションのルートと衝突しないよう、`inspire.page`のようにパッケージ名で始めてください。アプリケーションはパッケージのルートを名前で参照します（たとえば`urls.Route(r, "inspire.page")`）。

パッケージがプライベートチャンネルやプレゼンスチャンネルで[ブロードキャスト](broadcasting.md)する場合（たとえば各請求書のステータスを所有者にプッシュする請求パッケージ）、`app.Channels`でそれらのチャンネルを認可します。アプリケーションの`Routes.Channels`と同じ形の関数を受け取ります。Laravelはアプリケーションのパターンより先にパッケージのパターンを照合するので、各パターンはパッケージ名で始めてください。

```go
app.Channels(func(channel *routing.Channels) {
	channel.PrivateRequest("billing.invoices.{invoice}", b.AuthorizeInvoice)
})
```

<a name="middleware"></a>
## ミドルウェア

パッケージは`app.Middleware`でグローバル、Web、APIの[ミドルウェア](middleware.md)を追加できます。これはアプリケーションの`Middleware`オプションと同じ`*laravel.Middleware`を受け取ります。パッケージは`Register`の先頭で設定を読むので、リクエストごとに設定を確認する代わりに、`Header`が有効なときだけ`AddInspiration`をアタッチできます。

```go
if cfg.Header {
	app.Middleware(func(m *laravel.Middleware) {
		m.Web.Append(AddInspiration{Quotes: q})
	})
}
```

ここで、`AddInspiration`はパッケージのミドルウェアで、各レスポンスのヘッダに名言を追加します。アプリケーションは自身の`Middleware`オプションをすべてのパッケージの後に実行するので、`bootstrap/app.go`で`m.Remove(inspire.AddInspiration{})`を使ってパッケージのミドルウェアを削除することもできます。

<a name="views"></a>
## ビュー

デプロイされたLaravelアプリケーションは、しばしばパッケージのソースファイルを隣に持たない単一のバイナリなので、パッケージの[ビュー](views.md)を`//go:embed`で埋め込み、`app.Views`で名前空間に登録します。

```go
//go:embed views
var views embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(views, "views")
	if err != nil {
		return err
	}
	app.Views("inspire", files)

	return nil
}
```

パッケージのビューは`html/template`ファイルで、`csrfField`、`route`、`vendorAsset`など[Laravelのヘルパ](templates.md#laravels-helpers)のすべてを呼び出せます。

```html
<!-- views/quote.html -->

<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
<blockquote>{{.}}</blockquote>
<a href="{{route "inspire.page"}}">Another</a>
```

名前空間付きのビューは`inspire::quote`のように名前空間と名前でレンダリングします。

```go
// Page はGET /inspire/pageにページ上の名言で応答する
func (q *Quotes) Page(r *web.Request) *web.Response {
	return web.View("inspire::quote", q.Random())
}
```

アプリケーションは`resources/views/vendor/inspire/quote.html`にファイルを置くことで、パッケージのビューを上書きできます。ビューのコピーから始めるには、開発者が`laravel vendor:publish inspire quote`を実行します。アプリケーションのコピーが動作し続けるよう、各ビューが受け取るデータを文書化してください。

<a name="assets"></a>
## アセット

スタイルシート、スクリプト、画像を`//go:embed`で埋め込み、`app.Assets`で登録します。Laravelはそれらを`/vendor/<namespace>/<path>`で配信します。

```go
//go:embed public
var public embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(public, "public")
	if err != nil {
		return err
	}
	app.Assets("inspire", files)

	return nil
}
```

ビューでは[`vendorAsset`](urls.md#package-assets)関数でパッケージのアセットを参照します。

```html
<link rel="stylesheet" href="{{vendorAsset "inspire" "inspire.css"}}">
```

Goコードでは、たとえばハンドラでは、代わりに`view.VendorAsset(r, "inspire", "inspire.css")`を呼び出します。Laravelはキャッシュバスティングのため、URLにファイル内容のハッシュを付加します（`/vendor/inspire/inspire.css?id=34b6aba934cd2bfe`）。アプリケーションは`public/vendor/inspire/`に置き換えファイルを置くことで、任意のアセットを上書きできます。

<a name="building-assets-with-vite"></a>
### Viteによるアセットのビルド

パッケージがViteでJavaScriptやCSSをコンパイルする場合（たとえば管理ダッシュボードのスクリプト）、リリース前にアセットをビルドし、ビルド済みディレクトリをコミットして`//go:embed`で埋め込んでください。そうすればパッケージをインストールするアプリケーションにNodeやViteは不要です。

単一のエントリポイントの場合、このVite 8の設定は、ビルド間で同じファイル名を出力します（`dist/app.js`と`dist/style.css`）。

```js
import { defineConfig } from 'vite';

export default defineConfig({
	base: '/vendor/dashboard/',
	publicDir: false,
	build: {
		outDir: 'dist',
		cssCodeSplit: false,
		rolldownOptions: {
			input: 'resources/js/app.js',
			output: {
				entryFileNames: 'app.js',
				assetFileNames: '[name][extname]',
				codeSplitting: false,
			},
		},
	},
});
```

JavaScriptのエントリポイントからCSSをインポートし（`import '../css/app.css'`）、相対的なフォントや画像のURLが解決されるよう`base`を`/vendor/<namespace>/`に設定します。ビルドディレクトリを登録し、ビューからアセットをリンクします。

```go
//go:embed dist
var dist embed.FS

func (d *Dashboard) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(dist, "dist")
	if err != nil {
		return err
	}
	app.Assets("dashboard", files)

	return nil
}
```

```html
<link rel="stylesheet" href="{{vendorAsset "dashboard" "style.css"}}">
<script type="module" src="{{vendorAsset "dashboard" "app.js"}}"></script>
```

アプリケーションはリポジトリからモジュールをダウンロードするので、コミットしたファイルだけを受け取ります。ビルド済みファイルは通常`.gitignore`に入りますが、`dist`はコミットし、各リリースをタグ付けする前に再ビルドしてください。

```shell
npx vite build
git add dist
git commit -m "Build assets"
git tag v0.2.0
```

<a name="migrations"></a>
## マイグレーション

データベーステーブルを保存するパッケージ（請求パッケージの請求書など）は[マイグレーション](migrations.md)を同梱できます。モジュール内の`migrations`パッケージに置いてください。アプリケーションの`database/migrations`パッケージがそうするように`All`変数にリストし、`app.Migrations`で登録します。

```go
app.Migrations(migrations.All...)
```

アプリケーションで`migrate`を実行すると、パッケージとアプリケーションのマイグレーションが名前順にまとめて実行され、`laraveltest.RefreshDatabase`もテストデータベースにそれらを構築します。`make:migration`がそうするように、各マイグレーションの名前は作成した時刻で始めてください（たとえば`2026_11_11_090000_create_invoices_table`）。そうすれば依存するテーブルの後に実行されます。

<a name="seeders"></a>
### シーダ

アプリケーションが動作する前にテーブルへ行が必要な場合（請求パッケージが提供するプランなど）、それらの行を書き込む[シーダ](seeding.md)を同梱し、`app.Seeders`で登録します。

```go
app.Seeders(laravel.Seeder{Name: "billing:plans", Run: seedPlans})
```

`db:seed`はアプリケーション自身のシーダよりも先にパッケージのシーダを実行するので、アプリケーションのシーダはパッケージが書き込んだ行を使えます。`billing:plans`のように、各シーダの名前はパッケージ名で始めてください。アプリケーションは同じ名前のシーダを追加することで、パッケージのシーダを置き換えられます。

<a name="commands"></a>
## コマンドとスケジュールされたタスク

パッケージは独自の[コンソールコマンド](console.md#writing-commands)を登録できるので、アプリケーションはパッケージをインストールするとすぐに新しいコマンドを得られます。コマンドの`Run`メソッドはアプリケーションを運ぶ`ctx`を受け取るので、コマンドはルートと同じ設定とデータベースを読みます。名言など、コマンドがパッケージから必要とするその他のものには、コマンドにフィールドを用意します。

```go
// ListQuotes はすべての名言をリストする
type ListQuotes struct {
	quotes *Quotes
}

func (*ListQuotes) Name() string        { return "inspire:list" }
func (*ListQuotes) Description() string { return "List every inspiring quote" }

func (l *ListQuotes) Run(ctx context.Context, c *console.Console) error {
	for _, quote := range l.quotes.all {
		c.Line(quote)
	}

	return nil
}
```

コマンドを登録するには、`Register`で`app.Commands`を呼び出し、そのフィールドにパッケージ自身の値を渡します。

```go
app.Commands(&ListQuotes{quotes: q})
```

`inspire:list`のように、コマンド名はパッケージ名で始めてください。そうすれば`laravel list`にまとめて表示されます。アプリケーションが同じ名前のコマンドを定義した場合、アプリケーションのコマンドがパッケージのコマンドを置き換えます。

パッケージが定期的な処理を実行する必要がある場合（たとえば毎朝購読者に今日の名言をメールするなど）、その処理を[キューに入るジョブ](queues.md#creating-jobs)として書き、`app.Schedule`でスケジュールします。アプリケーションの[スケジュール](scheduling.md#scheduling-from-packages)と同じ形の関数を受け取ります。アプリケーションのワーカが実行方法を知るよう、ジョブの型の値を`app.Jobs`でも登録してください。型を登録し忘れると、ジョブをディスパッチしたときにエラーが返ります。

```go
// SendDailyQuote は今日の名言を購読者にメールする
type SendDailyQuote struct{}

func (SendDailyQuote) Handle(ctx context.Context) error {
	quote := From(ctx).Random()

	// 名言をメールする
	_ = quote

	return nil
}

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Services(q)
	app.Jobs(SendDailyQuote{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Job(SendDailyQuote{}).DailyAt("08:00")
	})

	return nil
}
```

スケジュールされたパッケージのタスクは、アプリケーションがスケジューラを実行するたびに自動的に実行され、Laravelはアプリケーション自身のタスクより先にそれらを定義します。

<a name="feature-flags"></a>
## フィーチャーフラグ

新しい名言ピッカーなど、パッケージの変更を段階的にロールアウトするには、そのための[フィーチャーフラグ](feature-flags.md)を定義し、`app.Features`で登録します。

```go
var NewPicker = feature.Define(
	"inspire.new_picker",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)

func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Features(NewPicker)

	return nil
}
```

ハンドラは、アプリケーションのハンドラがするように`feature.Active(r, NewPicker)`でフラグを確認します。同じ名前のフラグが2つあるとアプリケーションは起動を拒否するので、各フラグの名前はパッケージ名で始めてください。

<a name="errors"></a>
## エラー

パッケージのエラーの中には、顧客の銀行がカードを拒否した場合など、バグではなくユーザーの問題であるものがあります。それは`500`ではなく`402`としてブラウザに届くべきです。アプリケーションが各エラーを自分でマッピングしなくて済むよう、エラー型に`StatusCode`メソッドを用意してください。

```go
// CardDeclined は顧客の銀行が拒否した支払い
type CardDeclined struct{}

func (CardDeclined) Error() string { return "The card was declined." }

func (CardDeclined) StatusCode() int { return http.StatusPaymentRequired }
```

追加のエラーハンドリングには、`Register`で`web.Errors`を`app.Errors`に渡します。アプリケーションの[`Errors`オプション](errors.md#customizing-the-error-handler)と同じフィールドを受け取ります。たとえば請求パッケージは、想定される拒否を報告対象から外し、カード番号を[旧入力](validation.md#errors-and-old-input)に残さず、カードが拒否されたAPIクライアントには理由をJSONで返すかもしれません。

```go
func (b *Billing) Register(app *laravel.Registrar) error {
	app.Errors(web.Errors{
		Ignore:    func(err error) bool { return errors.Is(err, CardDeclined{}) },
		DontFlash: []string{"card.number", "card.cvc"},
		Render: func(r *web.Request, err error) *web.Response {
			if !errors.Is(err, CardDeclined{}) || !r.ExpectsJSON() {
				return nil
			}

			body := map[string]string{
				"error":   "card_declined",
				"message": err.Error(),
			}

			return web.JSON(body).WithStatus(http.StatusPaymentRequired)
		},
	})

	return nil
}
```

アプリケーションは自身の`Errors`オプションをすべてのパッケージの後に適用するので、アプリケーションの`Render`が先に実行され、同じエラーではパッケージのものより優先されます。アプリケーションの`Render`が`nil`を返したとき、Laravelはパッケージの`Render`を順に試します。

<a name="logging"></a>
## ログ

パッケージは`app.LogHandler`を通じて、アプリケーションのログを独自の場所（エラートラッカーなど）に送れます。アプリケーションの`slog`ハンドラを受け取り、すべてのレコードを最初に見るハンドラを返す関数を受け取ります。アプリケーションのログチャンネも引き続き受け取れるよう、各レコードはアプリケーションのハンドラにも渡してください。`slog.NewMultiHandler`は各レコードを両方に送ります。

```go
func (t *Tracker) Register(app *laravel.Registrar) error {
	if t.key == "" {
		return nil
	}

	app.LogHandler(func(next slog.Handler) slog.Handler {
		return slog.NewMultiHandler(next, t.Handler(slog.LevelError))
	})

	return nil
}
```

ここで、`t.Handler`はパッケージ独自の`slog.Handler`を表し、指定されたレベル以上のレコードをトラッカーに送ります。ハンドラは各レコードを、ログが記録されたときのコンテキストとともに受け取るので、`web.RequestID(ctx)`はそのレコードを記録したリクエストのIDを返します。Laravelがどのようなレコードをログするか（各リクエストごとの1行を含む）を知るには、[ログガイド](logging.md)を参照してください。

<a name="checks-at-startup"></a>
## 起動時のチェック

`Register`からエラーを返すとアプリケーションの起動が止まるので、最初のリクエスト時ではなくデプロイ時に設定ミスを検出できます。たとえば改行を含む名言はヘッダで送れないので、ヘッダが有効なとき、名言パッケージは`Register`の最後にすべての名言をチェックします。

```go
if !cfg.Header {
	return nil
}

i := slices.IndexFunc(q.all, func(quote string) bool {
	return strings.ContainsFunc(quote, unicode.IsControl)
})
if i >= 0 {
	return fmt.Errorf(
		"the quote %q can't be sent in a header: turn off INSPIRE_HEADER, or remove the quote",
		q.all[i],
	)
}

return nil
```

起動時のエラーにはパッケージの型名が含まれるので、開発者は失敗したパッケージをすぐに特定できます。

Laravelは同じ値に対して`Register`を複数回呼ぶことがあります。たとえばテストがアプリケーションを構築する前にアプリケーションのマイグレーションを調べる場合です。各呼び出しが同じようにパッケージをセットアップするよう、`q.all = slices.Concat(...)`のように設定とリストを`Register`で代入してください。前の呼び出しが残したものに追記してはいけません。

<a name="testing-packages"></a>
## パッケージのテスト

パッケージのテストは、コードの隣の`_test.go`ファイル（たとえば`inspire_test.go`）に、`inspire_test`パッケージとして置きます。Goは`_test`パッケージを別にコンパイルするので、テストはアプリケーションが使うのと同じく、パッケージのエクスポートされたAPIを通じてパッケージを実行します。

アプリケーションと違い、パッケージには`bootstrap/app.go`も`tests/tests.go`もありません。パッケージをインストールした`laravel.Options`を`laraveltest.New`に渡す`newApp`のようなヘルパ関数を抽出し、可変長の`laraveltest.Option`値を受け取って個々のテストが設定を上書きできるようにします。

```go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/laraveltest"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	return laraveltest.New(t, laravel.Options{
		Packages: []laravel.Package{inspire.New()},
	}, with...)
}

func TestTheRouteAnswersWithAQuote(t *testing.T) {
	client := newApp(t)

	client.Get("/inspire").AssertOK().AssertHeaderPresent("X-Inspiration")
	client.Get("/vendor/inspire/inspire.css").AssertOK()
}
```

ヘルパを抽出し、共有のアプリケーションインスタンスは使わないでください。`newApp`を呼び出すたびに、独自のセッション、キャッシュ、フェイク、クロック、設定を持つ新しいアプリケーションが構築されるので、テストは互いに影響を与えませんし、`t.Parallel()`で並行実行できます。`t.Helper()`を呼び出すと、セットアップの失敗が`newApp`の内部ではなく呼び出し元のテストの行で報告されます。

テストスイートが複数のファイルにまたがって大きくなるにつれて、`newApp`を`package inspire_test`内の`helpers_test.go`のようなファイルに移し、パッケージ内のすべての`*_test.go`ファイルから呼べるようにします。モジュールに同じテストアプリケーションを必要とする複数のGoパッケージがある場合は、ヘルパを`internal/testapp`パッケージに置いてください。

パッケージのすべてのテストに共有のセットアップ（データベースドライバとパッケージマイグレーション用の[`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database)、デフォルトの環境変数、パッケージミドルウェアを検証するためのホストルートなど）が必要な場合は、そのセットアップを`newApp`の内部に追加します。共有の`laraveltest.Option`値を`with...`より前に置いて、個々のテストが渡すオプションがデフォルトを上書きするようにします。

```go
// helpers_test.go
package inspire_test

import (
	"testing"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/db"
	"go.laravel.com/db/sqlite"
	"go.laravel.com/laraveltest"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"github.com/example/inspire"
)

func newApp(t testing.TB, with ...laraveltest.Option) *laraveltest.Client {
	t.Helper()

	with = append([]laraveltest.Option{
		laraveltest.Env(map[string]string{"DATABASE_URL": "sqlite::memory:"}),
		laraveltest.RefreshDatabase,
	}, with...)

	return laraveltest.New(t, laravel.Options{
		Drivers:  []db.Driver{sqlite.Driver},
		Packages: []laravel.Package{inspire.New()},
		Routes: laravel.Routes{
			Web: func(route *routing.Router, _ *config.Config) {
				route.Get("/host", func(r *web.Request) *web.Response {
					return web.Text("ok")
				})
			},
		},
	}, with...)
}
```

パッケージのリポジトリに`.env`ファイルがない場合、パッケージの設定はフォールバック値を保ちます。個々のテストで設定を変更する必要がある場合は、`newApp`に`laraveltest.Env`を渡します。

```go
func TestTurningOffTheHeaderSkipsTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.Env(map[string]string{"INSPIRE_HEADER": "off"}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

個々のテストで`laravel.Options`を直接調整する必要がある場合（たとえば利用するアプリケーションがパッケージのミドルウェアを削除できることを確認する場合など）は、`newApp`に`laraveltest.OptionFunc`を渡します。

```go
func TestAnApplicationCanRemoveTheMiddleware(t *testing.T) {
	client := newApp(t, laraveltest.OptionFunc(func(_ testing.TB, options *laravel.Options) {
		options.Middleware = func(m *laravel.Middleware, _ *config.Config) {
			m.Remove(inspire.AddInspiration{})
		}
	}))

	client.Get("/inspire").AssertOK().AssertHeaderMissing("X-Inspiration")
}
```

`laraveltest.New`はアプリケーションが起動できないとテストを失敗させるので、[起動時のチェック](#checks-at-startup)をテストするには`laravel.New`を自分で呼び出し、エラーが返ることをアサートします。

```go
func TestAQuoteWithALineBreakStopsTheApplication(t *testing.T) {
	_, err := laravel.New(laravel.Options{
		Config: laraveltest.Config(),
		Env:    config.NewEnv(nil),
		Packages: []laravel.Package{
			inspire.New(func(cfg *inspire.Config) {
				cfg.Quotes = append(cfg.Quotes, "Line one\nLine two")
			}),
		},
	})

	if err == nil || !strings.Contains(err.Error(), "can't be sent in a header") {
		t.Fatalf("got %v, want an error about the header", err)
	}
}
```

パッケージのテストは`go test ./...`で実行します。テストクライアントが提供する追加のリクエスト、アサーション、フェイクを調べるには、[テストガイド](testing.md)を参照してください。
