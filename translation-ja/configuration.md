# 設定

- [イントロダクション](#introduction)
- [環境設定](#environment-configuration)
    - [現在の環境の判定](#determining-the-current-environment)
    - [組み込み設定](#the-built-in-settings)
- [Laravelの設定を変更する](#changing-laravels-configuration)
    - [環境変数の読み取り](#reading-environment-variables)
    - [設定値へのアクセス](#accessing-configuration-values)
- [独自の設定](#your-own-settings)
- [デバッグモード](#debug-mode)
- [ベースパス](#the-base-path)
- [テストでの設定](#configuration-in-tests)

<a name="introduction"></a>
## イントロダクション

アプリケーションには、マシンとサーバで異なる設定が必要です。データベースの認証情報、メールサーバ、呼び出すサービスのキーなどです。Laravelはこれらの設定のほとんどを環境変数から読み取るため、設定コードを書く必要はほとんどありません。

設定に変数以上のものが必要な場合（2つ目のデータベース接続など）、独自の`Configure`関数で変更します。Laravelはコードに設定を型付きの`config.Config`構造体として渡すので、設定名のスペルミスは空の値を静かに読み取るのではなくコンパイルエラーになります。

<a name="environment-configuration"></a>
## 環境設定

アプリケーションを実行する場所に応じて異なる設定を使えると便利なことがよくあります。たとえば、マシンではメモリキャッシュを使用し、本番環境ではRedisを使用できます。

Laravelはアプリケーションのルートディレクトリにある`.env`ファイルから環境変数を読み取ります。新規アプリケーションには最も一般的な変数を含む`.env.example`ファイルが含まれ、インストーラがそれを`.env`にコピーします。チームで作業する場合は、プレースホルダの値で`.env.example`を最新の状態に保ち、アプリケーションが必要とする変数を誰もが確認できるようにしてください。

サーバやプロセスマネージャが設定する変数は`.env`より優先されるため、本番環境では代わりにそちらで設定できます。アプリケーションの起動時、Laravelは`.env`ファイルの変数をプロセスの環境にもコピーするため、`os.Getenv`を呼び出すライブラリ（決済プロバイダのSDKなど）もそれらを参照できます。

> [!WARNING]
> `.env`ファイルには暗号化キーやデータベースのパスワードなどの機密情報が含まれているため、ソース管理にコミットしないでください。

スペースを含む値は二重引用符で囲みます。値は`${NAME}`のように別の変数を参照できます。値に`$`（たとえばパスワード）が含まれる場合は、書かれたままにするために単一引用符で囲みます。

```ini
APP_NAME="My Application"
MAIL_FROM_NAME="${APP_NAME} Support"
DATABASE_URL='postgres://app:s3cr$t@127.0.0.1/app'
```

<a name="determining-the-current-environment"></a>
### 現在の環境の判定

`APP_ENV`変数は、アプリケーションを実行する環境の名前を指定します。マシンでは`local`、サーバでは`production`に設定します。`APP_ENV`が設定されていない場合、アプリケーションは`production`として実行されます。

Laravelは本番環境ではより慎重に動作します。たとえば。

- データを破壊する可能性がある[`migrate`](migrations.md#running-migrations-in-production)のようなコマンドは、実行前に確認を求めます。
- Laravelは`APP_URL`のホストとそのサブドメインからの[リクエストにのみ応答します](middleware.md#trusting-hosts)。

また、特定の環境でのみ[スケジュールされたタスクを実行する](scheduling.md#additional-constraints)こともできます。テストは常に`testing`環境で実行されます。

環境は、ハンドラなど、コードがコンテキストを持てる場所ならどこでも確認できます。`config`パッケージには`local`、`testing`、`staging`、`production`の定数があります。

```go
env := config.From(r).App.Env

if env == config.Local {
	// 環境はlocal
}

if env == config.Local || env == config.Staging {
	// 環境はlocalまたはstaging
}
```

<a name="the-built-in-settings"></a>
### 組み込み設定

フレームワークの各部分には`config.Config`のセクションがあり、その各フィールドは環境変数を読み取ります。ほとんどのアプリケーションが変更する設定は次のとおりです。

| フィールド | 変数 | デフォルト | 設定内容 |
| --- | --- | --- | --- |
| `App.Name` | `APP_NAME` | `Laravel` | アプリケーションの名前。 |
| `App.Env` | `APP_ENV` | `production` | アプリケーションが実行される[環境](#determining-the-current-environment)。 |
| `App.Debug` | `APP_DEBUG` | `false` | エラーページが[詳細](#debug-mode)を表示するかどうか。 |
| `App.URL` | `APP_URL` | `http://localhost` | アプリケーションが提供されるURL。 |
| `App.Key` | `APP_KEY` | なし | [暗号化キー](encryption.md#configuration)。 |
| `Server.Host` | `SERVER_HOST` | `127.0.0.1` | サーバが待ち受けるアドレス。 |
| `Server.Port` | `SERVER_PORT` | `8000` | サーバが待ち受けるポート。 |
| `Database.URL` | `DATABASE_URL` | なし | 接続する[データベース](database.md#configuration)。 |
| `Database.WriteURL` | `DB_WRITE_URL` | `DATABASE_URL` | 接続に[リードレプリカ](database.md#read-and-write-connections)がある場合に、書き込みとトランザクションが使用するデータベース。 |
| `Database.ReadHosts` | `DB_READ_HOSTS` | なし | [リードレプリカ](database.md#read-and-write-connections)。カンマ区切りのホストまたは完全なURL。 |
| `Database.Sticky` | `DB_STICKY` | `config.StickyAfterWrites` | 書き込み後の読み取りが[リクエストの残りの間](database.md#read-and-write-connections)プライマリを使用するかどうか。`DB_STICKY`を`false`に設定すると`config.NeverSticky`になります。 |
| `Session.Driver` | `SESSION_DRIVER` | `cookie` | [セッション](session.md#configuration)データが保存される場所。 |
| `Session.Lifetime` | `SESSION_LIFETIME` | `120` 分 | アイドルセッションの持続時間。 |
| `Cache.Store` | `CACHE_STORE` | `memory` | [キャッシュ](cache.md#configuration)が値を保持する場所。 |
| `Cache.Connection` | `DB_CACHE_CONNECTION` | デフォルトのデータベース | [`database`キャッシュストア](cache.md#the-database-store)の接続。[`cfg.Database.Connections`](database.md#using-more-than-one-database)のいずれか。 |
| `Cache.LockConnection` | `DB_CACHE_LOCK_CONNECTION` | `Cache.Connection` | `database`キャッシュストアの[ロック](cache.md#atomic-locks)の接続。 |
| `Filesystems.Default` | `FILESYSTEM_DISK` | `local` | デフォルトの[ストレージディスク](filesystem.md#configuration)。 |
| `Log.Level` | `LOG_LEVEL` | `info` | Laravelが書き込む最小の[ログレベル](logging.md#log-levels)。 |
| `Log.Channels` | `LOG_CHANNEL` | `stderr` | Laravelが[ログ行](logging.md#channels)を書き込む場所: `stderr`、`stdout`、`daily`、またはそれらのカンマ区切りリスト。 |
| `Mail.Mailer` | `MAIL_MAILER` | `log` | メールを送信する[メーラ](mail.md#mailers)。 |
| `Queue.Default` | `QUEUE_CONNECTION` | `DATABASE_URL`が設定されている場合は`database`、それ以外は`sync` | Laravelが[ジョブ](queues.md#connections-and-queues)をプッシュする接続。 |
| `Redis.Connections["default"]` | `REDIS_URL` | `redis://127.0.0.1:6379` | コード、セッション、キューが使用する[Redis接続](redis.md#configuration)。 |
| `Inertia.SSR` | `INERTIA_SSR` | `false` | Inertiaページが最初に[サーバでレンダ](inertia.md#server-side-rendering)するかどうか。 |

`config`パッケージのドキュメントには、読み取る変数とともにすべてのフィールドが記載されており、各機能のガイドが独自の設定を扱っています。

<a name="changing-laravels-configuration"></a>
## Laravelの設定を変更する

環境変数はほとんどの設定をカバーしますが、2つ目のデータベース接続や独自のストレージディスクなど、コードが必要な設定もあります。その場合は`bootstrap/app.go`のオプションに`Configure`関数を指定します。Laravelは環境から構築した設定でその関数を呼び出し、関数は必要なフィールドだけを変更します。

たとえば、レポート用データベースの2つ目の接続を追加するには、`cfg.Database.Connections`に接続を追加します。

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// …
	}
}

func configure(cfg *config.Config, env *config.Env) {
	cfg.Database.Connections = map[string]config.Connection{
		"reporting": {URL: env.String("REPORTING_DATABASE_URL")},
	}
}
```

`configure`が実行される時点で、`cfg`にはすでに`DATABASE_URL`からのデフォルト接続と、環境が設定するその他すべての設定が含まれています。[データベースガイド](database.md#using-more-than-one-database)が接続を詳しく説明しています。

Laravelはテストでも[テスト設定](#configuration-in-tests)に対して`configure`を実行するので、テストはアプリケーションと同じ接続とディスクを持ちます。

<a name="reading-environment-variables"></a>
### 環境変数の読み取り

`configure`関数は`env`引数を通じて変数を読み取ります。変数が存在しないか空（`SESSION_DOMAIN=`）の場合、`String`は`""`を返し、`Int`は`0`を返し、`Bool`は`false`を返します。

```go
domain := env.String("SESSION_DOMAIN")
retries := env.Int("IMPORT_RETRIES")
debug := env.Bool("APP_DEBUG")
```

2番目の引数として別のデフォルトを渡せます。

```go
name := env.String("APP_NAME", "Laravel")
lifetime := env.Int("SESSION_LIFETIME", 120)
secure := env.Bool("SESSION_SECURE_COOKIE", true)
```

アプリケーションの起動に必須の変数には`Require`を使用します。変数が存在しない場合、Laravelは起動時に他の無効な変数とともにそれを報告します。カンマ区切り値を文字列のスライスとして読み取るには`List`を使用します。

```go
key := env.Require("STRIPE_KEY")
roles := env.List("ADMIN_ROLES") // ADMIN_ROLES=admin,editor gives ["admin", "editor"]
```

独自の型を持つ設定（時間の長さなど）では、`env.Value`は変数のテキストを解析する関数を受け取ります。

```go
timeout := env.Value("REPORTING_TIMEOUT", 10*time.Second, time.ParseDuration)
```

変数に意味のない値（`APP_DEBUG=maybe`など）がある場合、アプリケーションは起動を拒否し、独自コードが読み取る変数内の問題も含め、すべての問題を列挙します。

```text
config: APP_DEBUG is set to "maybe", which isn't true or false
config: SERVER_PORT is set to "http", which isn't a port from 1 to 65535
```

<a name="accessing-configuration-values"></a>
### 設定値へのアクセス

アプリケーションのどこでも（ハンドラ、ミドルウェア、ジョブ、コマンド）、コードが受け取る[コンテキスト](context.md)を`config.From`に渡して設定を読み取れます。フレームワークの各部分には独自のセクション（`App`、`Session`、`Mail`など）があり、各設定はそのフィールドです。ハンドラではリクエストを渡します。

```go
package welcome

import (
	"go.laravel.com/config"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return web.Text("Welcome to " + config.From(r).App.Name)
}
```

独自のアプリケーション用に追加する設定（Stripeキーなど）は、[独自の設定](#your-own-settings)で説明するように、代わりにアプリケーションのサービスにあります。

[ルート](routing.md)を登録する関数や[ミドルウェアをカスタマイズする](middleware.md#customizing-the-defaults)関数は例外です。それらはリクエストが到着する前にLaravelがアプリケーションを構築する間に実行されるため、`config.From`に渡すコンテキストがありません。代わりに、第2引数として設定を受け取ります。その時点で設定は完成しているので、ルート関数は登録内容を決めるためにそれを使えます。たとえば、マシンでのみ必要なルートなどです。

```go
// routes/web.go
func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", welcome.Show)

	if cfg.App.Env == config.Local {
		route.Get("/mail-preview", mailpreview.Show)
	}
}
```

すべてのリクエストは同じ`config.Config`を共有するため、アプリケーションが構築された後は読み取り専用として扱ってください。フィールドを変更するハンドラは、他のすべてのリクエストの設定も変更してしまいます。

<a name="your-own-settings"></a>
## 独自の設定

Stripeなどのサードパーティサービスを呼び出す場合、アプリケーションにはサービスのキーが必要であり、レスポンスを待つ時間のような独自の設定も必要になることがあります。それらの設定はLaravelが読み取る同じ環境から読み取るようにすると、マシンでは`.env`から、サーバではプロセスの環境から取得できます。

Laravelはその環境を、アプリケーションの[サービス](services.md)を構築する`services/services.go`の関数である`services.New`に渡します。各設定は、それを使用するサービスを構築する場所で読み取ります。専用のクライアントがない少数の設定については、`services/services.go`に小さな構造体を直接定義し、`Services`にフィールドを追加して環境から設定できます。

```go
// services/services.go
package services

import (
	"context"
	"time"

	laravel "go.laravel.com"
	"go.laravel.com/config"
)

type Services struct {
	Stripe Stripe
}

type Stripe struct {
	// KeyはStripeのシークレットキー
	Key string
	// Timeoutは諦める前にStripeを待つ時間
	Timeout time.Duration
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Stripe: Stripe{
			Key:     env.String("STRIPE_KEY"),
			Timeout: time.Duration(env.Int("STRIPE_TIMEOUT", 10)) * time.Second,
		},
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

新規アプリケーションにはすでに`From`関数があり、コンテキストからサービスを返します。`env`引数には`configure`のそれと同じ[メソッド](#reading-environment-variables)があります。変数に読み取れない値（`STRIPE_TIMEOUT=soon`など）が含まれている場合、アプリケーションは起動を拒否し、問題を列挙します。インテグレーションが独自の完全なクライアントに成長したら、独自のパッケージに移動し、[アプリケーションの成長に伴うサービスの整理](services.md#organizing-services-as-your-application-grows)に関するサービスガイドのセクションで説明するように`services.New`で接続します。

`Timeout`フィールドは時間の長さを読み取る方法を示します。環境変数はプレーンテキストなので、`time.Second`は`STRIPE_TIMEOUT=30`が30秒を意味すると述べています。変数がない場合、タイムアウトは10秒です。このフィールドは常に`time.Duration`を保持し、下のハンドラが行うように[HTTPクライアント](http-client.md)に直接渡せます。

ハンドラで設定を使用するには、リクエストを`services.From`に渡します。

```go
package payments

import (
	"net/url"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Store(r *web.Request) *web.Response {
	stripe := services.From(r).Stripe

	_, err := httpclient.Token(stripe.Key).
		Timeout(stripe.Timeout).
		Form(url.Values{"amount": {"2000"}, "currency": {"usd"}}).
		EnsureSuccessful().
		Post(r, "https://api.stripe.com/v1/payment_intents")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

その他の場所（[ジョブ](queues.md#services-in-jobs)やコマンドなど）では、コードが受け取る`ctx`を渡します。

```go
key := services.From(ctx).Stripe.Key
```

> [!NOTE]
> `STRIPE_KEY`のようなシークレットは`env.String("STRIPE_KEY")`で読み取り、それが必要なコードが空を見つけたときは、変数名を明示したエラーを返してください。Laravelはすべてのコマンドのためにサービスを構築するため、`services.New`で失敗すると、まだ`.env`ファイルがない新しいクローンで`key:generate`を実行できなくなります。

<a name="debug-mode"></a>
## デバッグモード

`APP_DEBUG`は問題が発生したときにユーザーがどれだけ見えるかを制御します。デバッグモードがオンの場合、サーバエラーの[エラーページ](errors.md#debug-mode)はエラーのメッセージと型を表示し、パニックの場合はスタックを表示します。デバッグモードがオフの場合、ページは「Server Error」とだけ表示します。デバッグモードは再起動なしでビューの変更も反映します。アプリケーションの`.env.example`はローカル開発のためにデバッグモードをオンにします。

> [!WARNING]
> 本番環境では必ず`APP_DEBUG`を`false`に設定してください。デバッグページはアプリケーションに関する機密情報をユーザーに表示する可能性があります。

<a name="the-base-path"></a>
## ベースパス

アプリケーションはファイルを`public`と`storage`ディレクトリに保持します。そのいずれかのディレクトリ内のファイルへのパスを構築するには、`App`セクションの`StoragePath`と`PublicPath`メソッドを使用します。これらは引数をディレクトリに連結します。

```go
app := config.From(ctx).App

invoice := app.StoragePath("app", "invoices", "1234.pdf")
logo := app.PublicPath("images", "logo.svg")
```

Laravelはこれらのディレクトリをアプリケーションのベースパスから探し、[`web.File`と`web.Download`](responses.md#files)に渡す相対パスもそこから解決します。開発中、ベースパスは`go.mod`ファイルを含むディレクトリで、`laravel`や`go test`をどのディレクトリから実行しても同じです。デプロイされたバイナリの隣には`go.mod`ファイルがないため、そのベースパスはバイナリを起動したディレクトリです。

プロセスマネージャがバイナリを別の場所から起動する場合は、`APP_BASE_PATH`を`public`と`storage`を含むディレクトリに設定します。

```ini
APP_BASE_PATH=/var/www/app
```

`APP_BASE_PATH`はサーバの環境または`.env`ファイルで設定できます。Laravelは`.env`を、ベースパスではなく`go.mod`を含むディレクトリ、またはデプロイされたバイナリを起動したディレクトリから読み取ります。

<a name="configuration-in-tests"></a>
## テストでの設定

各テストは独自の設定を取得するため、あるテストで設定を変更しても別のテストに影響しません。テストは`.env`ファイル（存在する場合は`.env.testing`）を読み取り、`tests/tests.go`のオーバーライドを適用します。[テストガイド](testing.md#configuring-your-tests)には、新規アプリケーションが最初から持つオーバーライドが記載されています。

1つのテスト用に変数を変更するには、`laraveltest.Env`を`tests.New`に渡します。これはLaravelの設定と[独自の設定](#your-own-settings)の両方に適用されます。たとえば、次のテストはウェルカムページがアプリケーション名を表示することを確認します。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"

	"app/tests"
)

func TestTheWelcomePageShowsTheApplicationName(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"APP_NAME": "Bookings",
	}))

	client.Get("/").AssertOK().AssertProp("name", "Bookings")
}
```

`laraveltest.Env`は指定した変数だけを変更します。他のすべての設定は`.env`と`tests/tests.go`の値を維持します。
