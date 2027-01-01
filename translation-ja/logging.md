# ログ

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [ログレベル](#log-levels)
    - [フォーマット](#formats)
    - [チャンネル](#channels)
    - [チャンネルごとのレベルとフォーマット](#channel-levels-and-formats)
- [ログメッセージの書き込み](#writing-log-messages)
    - [構造化フィールド](#structured-fields)
- [リクエストコンテキスト](#request-context)
    - [リクエストID](#request-ids)
    - [コマンド、ジョブ、スケジュールタスク](#command-context)
    - [コンテキストの追加](#adding-context)
- [エラーとパニック](#errors-and-panics)
- [フレームワークのログ行](#framework-log-lines)
- [ログを別の場所に送信する](#sending-logs-elsewhere)
    - [Sentry](#sentry)

<a name="introduction"></a>
## イントロダクション

アプリケーション内で何か問題が起きたときに何が起こっているかを理解できるよう、Laravelは構造化ログを標準で提供しています。ログメッセージは、標準エラー出力、日次ログファイル、またはその両方に、プレーンテキストまたはJSONとして書き込めます。Laravelはすべてのログ行に、それを書き込んだリクエスト、コマンド、またはジョブを自動的にタグ付けするため、忙しい本番環境のログからでも単一の操作を追跡できます。

ログメッセージは、Goの構造化ロガーである`log/slog`で書き込みます。アプリケーションの起動時に、Laravelは自身のロガーをデフォルトの`slog`ロガーにするため、`slog`でログを記録するすべてのパッケージが、同じチャンネルに同じフォーマットで書き込みます。

<a name="configuration"></a>
## 設定

新しいアプリケーションの`.env`ファイルは、`info`以上のメッセージを標準エラー出力へ書き込むようLaravelを設定しています。`daily`チャンネルを有効にしない限り、Laravelはログファイルを書き込みません。

```ini
LOG_CHANNEL=stderr
LOG_LEVEL=info
```

Laravelはログを設定するときに次の環境変数を読み取ります。

| 変数 | 設定する内容 | デフォルト |
| --- | --- | --- |
| `LOG_LEVEL` | 書き込むメッセージの[レベル](#log-levels)。`info,sms=debug`のようなパッケージごとのオーバーライドを任意で指定できます | `info` |
| `LOG_FORMAT` | [フォーマット](#formats): `text`または`json` | `text` |
| `LOG_CHANNEL` | 書き込み先の[チャンネル](#channels)（たとえば`stderr,daily`） | `stderr` |
| `LOG_DAILY_LEVEL`、`LOG_STDERR_LEVEL`、`LOG_STDOUT_LEVEL` | [チャンネル自身のレベル](#channel-levels-and-formats) | `LOG_LEVEL` |
| `LOG_DAILY_FORMAT`、`LOG_STDERR_FORMAT`、`LOG_STDOUT_FORMAT` | [チャンネル自身のフォーマット](#channel-levels-and-formats) | `LOG_FORMAT` |
| `LOG_DAILY_DAYS` | `daily`チャンネルが保持するファイルの日数、またはすべて保持する場合は`0` | `14` |

<a name="log-levels"></a>
### ログレベル

ログレベルは、Laravelが記録するメッセージを制御します: `debug`、`info`、`warning`、または`error`です。Laravelは設定されたレベル以上のメッセージを書き込むため、`info`は`info`、`warning`、`error`のメッセージを記録し、`debug`メッセージは破棄します。

レベルは、自分のメッセージにもLaravel自身のメッセージにも同様に適用されます。たとえば、`LOG_LEVEL=debug`を設定すると、アプリケーションが実行する各データベースクエリも表示され、Laravelが`debug`レベルで書き込むその他の[フレームワークのログ行](#framework-log-lines)も表示されます。

`LOG_LEVEL`にカンマ区切りの`package=level`エントリを追加することで、特定のパッケージに別のレベルを設定することもできます。各パッケージ名は、完全なインポートパスまたはその末尾のパスセグメントのいずれかに一致します。たとえば、この設定はほとんどのログを`info`のままにし、`app/orders`の`debug`ログを有効にし、`sms`を`warning`に引き上げます。

```ini
LOG_LEVEL=info,app/orders=debug,sms=warning
```

<a name="formats"></a>
### フォーマット

`text`フォーマットは各メッセージを`key=value`ペアの1行として書き込むため、ローカル開発中にターミナルで読みやすくなります。`json`フォーマットは1行につき1つのJSONオブジェクトを書き込むため、ログサービスがフィールドを収集してインデックス化する本番環境に適しています。

```ini
LOG_FORMAT=json
```

各JSON行は、UTCのそのメッセージの`time`、小文字の`level`（`debug`、`info`、`warning`、または`error`）、および`message`で始まり、続いてレコードの構造化フィールドと、アクティブなリクエスト、コマンド、ジョブ、またはタスクのタグが続きます。`log.With`で[コンテキストに追加](#adding-context)した値は`context`の下に現れます。たとえば、リクエスト中に注文をログに記録するハンドラは、このJSONオブジェクトを1行で書き込みます（ここでは読みやすさのために複数行に整形しています）。

```json
{
    "time": "2026-11-10T03:53:15.478213Z",
    "level": "info",
    "message": "Order placed.",
    "order": 1042,
    "total": 4999,
    "request_id": "ab42b08da41e7b2ddd21a1bf552b06d7",
    "context": {
        "tenant": "acme"
    }
}
```

[Laravel Cloud](https://laravel.com/cloud)では、`laravel-cloud-socket`チャンネルがこれらの同じJSON行をCloudのLogsページへ送信します。[トレーシング](tracing.md)が有効でスパンがアクティブな場合、JSON行には`trace_id`と`span_id`も含まれるため、ログとトレースの間を行き来できます。

<a name="channels"></a>
### チャンネル

チャンネルは、Laravelがログを書き込む場所を制御します。

| チャンネル | 送信先 |
| --- | --- |
| `stderr` | 標準エラー出力。プロセス管理ツールやコンテナがログを収集する場所です。デフォルト。 |
| `stdout` | 標準出力。 |
| `daily` | `storage/logs`にある日次ごとのファイル（たとえば`laravel-2026-11-12.log`）。 |

一度に複数のチャンネルへ書き込むには、`LOG_CHANNEL`でチャンネル名をカンマで区切ります。

<a name="channel-levels-and-formats"></a>
### チャンネルごとのレベルとフォーマット

デフォルトでは、`LOG_LEVEL`と`LOG_FORMAT`がすべてのチャンネルに適用されます。特定のチャンネルに異なる最小レベルを設定するには、`LOG_DAILY_LEVEL`、`LOG_STDERR_LEVEL`、または`LOG_STDOUT_LEVEL`を設定します。

警告とエラーのローカルコピーを保持したい場合は、`.env`ファイルの`LOG_CHANNEL`に`daily`を追加します。この設定は`info`以上のメッセージを標準エラー出力に残しつつ、警告とエラーだけをディスクに保存します。

```ini
LOG_CHANNEL=stderr,daily
LOG_LEVEL=info
LOG_DAILY_LEVEL=warning
```

チャンネルに独自のフォーマットを設定するには、`LOG_DAILY_FORMAT`、`LOG_STDERR_FORMAT`、または`LOG_STDOUT_FORMAT`を設定します。たとえば、この設定は`stderr`をテキストのままにして、日次ファイルをJSONとして書き込みます。

```ini
LOG_CHANNEL=stderr,daily
LOG_FORMAT=text
LOG_DAILY_FORMAT=json
```

<a name="writing-log-messages"></a>
## ログメッセージの書き込み

アプリケーションのどこからでも、`log/slog`の関数を使ってログメッセージを書き込めます。ログレベルごとに1つの関数があります。

```go
slog.DebugContext(ctx, "Looking up the user.")
slog.InfoContext(ctx, "Order placed.")
slog.WarnContext(ctx, "The mail provider is slow.")
slog.ErrorContext(ctx, "The welcome email couldn't be sent.")
```

ハンドラではリクエスト`r`をコンテキストとして渡し、それ以外の場所ではコードが受け取る`ctx`を渡します。すると各メッセージには、アクティブなリクエスト、コマンド、またはジョブの[コンテキスト](#request-context)が自動的に含まれるため、リクエストIDを手作業でログに記録する必要はありません。コンテキストなしで記録されたメッセージ（たとえば`slog.Info`を使った場合）にはそのコンテキストが含まれないため、必ず名前が`Context`で終わる関数を使用してください。

<a name="structured-fields"></a>
### 構造化フィールド

注文やユーザーなど、特定のレコードを参照するログメッセージでは、詳細をメッセージのテキストに埋め込むのではなく、構造化フィールドとして渡します。テキストが決して変わらないメッセージは、検索して集計できるメッセージです。各フィールドはキーとそれに続く値です。たとえば、このハンドラは顧客が行う各注文をログに記録します。

```go
package orders

import (
	"log/slog"

	"go.laravel.com/web"

	"app/store"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Product int `json:"product"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	order, err := store.PlaceOrder(r, form.Product)
	if err != nil {
		return web.Fail(err)
	}

	slog.InfoContext(r, "Order placed.", "order", order.ID, "total", order.Total)

	return web.Created(order)
}
```

`text`フォーマットでは、フィールドはメッセージの後に現れます。`json`フォーマットでは、各フィールドがJSONのキーになるため、ログサービスは注文`1042`に関連するすべての行を検索できます。

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7
```

まとめて1つのキー（たとえば顧客のIDとメールアドレス）の下にネストしたい複数のフィールドには、`slog.Group`を使用します。`text`フォーマットでは、グループの名前がそれぞれのキーの前に付きます（`customer.id=7`）。

```go
slog.InfoContext(r, "Order placed.",
	"order", order.ID,
	slog.Group("customer", "id", order.UserID, "email", order.Email),
)
```

<a name="request-context"></a>
## リクエストコンテキスト

アプリケーションは多数のリクエストを同時に処理するため、異なるリクエストのログ行は混ざり合います。単一のリクエストを追跡できるよう、Laravelは各リクエストにIDを付与し、アプリケーションからであれパッケージからであれ、そのリクエストのコンテキストで記録されたすべてのメッセージに`request_id`として追加します。

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Looking up the user." request_id=4bf92f3577b34da6a3ce929d0e0e4736
```

リクエストが完了すると、Laravelはその[ステータスと所要時間](#framework-log-lines)を記録する行も書き込みます。

<a name="request-ids"></a>
### リクエストID

すべてのレスポンスには`X-Request-Id`ヘッダでリクエストIDが含まれるため、ユーザーがエラーを報告したときは、そのIDでログを検索できます。リクエストがすでに`X-Request-Id`ヘッダ付きで到着した場合（たとえばロードバランサから）、Laravelはそれを保持します。ハンドラ内でリクエストIDを読み取るには、`r.ID()`を呼び出します。

```go
func Show(r *web.Request) *web.Response {
	return web.Text("Your request was " + r.ID())
}
```

ハンドラが呼び出すサービスなど、コンテキストだけを受け取るコードでは、代わりに`web.RequestID(ctx)`を使用します。

<a name="command-context"></a>
### コマンド、ジョブ、スケジュールタスク

HTTPリクエストの外で実行される処理もタグ付けされます。[コンソールコマンド](console.md)のコンテキストで記録されたすべての行には、コマンド名が記録されます。

```text
time=2026-11-10T04:00:00.112Z level=INFO msg="Generating the monthly report." command=reports:generate
```

`serve`、`schedule:work`、`queue:work`のような[長時間実行コマンド](console.md#long-running-commands)は、自身の名前で行をタグ付けしません。代わりに、それらが実行する個々のリクエスト、[スケジュールタスク](scheduling.md)、[ティック](tasks.md#ticks)、[キュージョブ](queues.md)、または[ワークフロー](workflows.md)が独自の行をタグ付けします: スケジュールタスクは自身の名前を`task`として記録し、ティックは自身の名前を`tick`として記録し、ジョブは自身の名前とIDを`job`と`job_id`として記録し、ワークフローは自身の名前と実行IDを`workflow`と`workflow_run`として記録します（ステップ実行中はさらに`step`と`attempt`）。

<a name="adding-context"></a>
### コンテキストの追加

リクエスト中に書き込まれるすべてのログ行に、マルチテナントアプリケーションの現在のテナントのような共通情報を含めたい場合があります。Laravelの`log`パッケージの`log.With`でリクエストのコンテキストに追加した値は、そのコンテキストで記録される以降のすべての行に自動的に付与されます。[ミドルウェア](middleware.md)はそれを追加するのに適した場所です。

```go
package middleware

import (
	"strings"

	"go.laravel.com/log"
	"go.laravel.com/web"
)

func IdentifyTenant(r *web.Request, next web.Next) *web.Response {
	tenant, _, _ := strings.Cut(r.Host, ".")

	return next(r.WithContext(log.With(r, "tenant", tenant)))
}
```

その値は、リクエストが呼び出すコードの行、リクエストが報告するエラー、およびリクエストがディスパッチする[キュージョブ](queues.md)にも届きます。`text`フォーマットではその値はメッセージ自身のフィールドの後に現れ、`json`フォーマットでは`context`の下に現れます。

```text
time=2026-11-10T03:53:15.478Z level=INFO msg="Order placed." order=1042 total=4999 request_id=ab42b08da41e7b2ddd21a1bf552b06d7 tenant=acme
```

Laravelは完了した各リクエストの行を、そのリクエストが開始した時点のコンテキストで書き込むため、その行にはリクエストIDが含まれますが、ミドルウェアが追加した値は含まれません。値をログに書き込まずに保存するには、代わりに[`log.WithHidden`](context.md#hidden-values)を使用します。詳しくは、コンテキストガイドの[ログ行とジョブ向けの値](context.md#adding-to-the-context)のセクションを参照してください。

<a name="errors-and-panics"></a>
## エラーとパニック

[エラーハンドラ](errors.md)は、すべての`5xx`サーバ失敗を`error`レベルで記録し、エラーのメッセージとGoの`type`、リクエストのメソッドとパス、およびリクエストコンテキストを記録します。`location`フィールドは、ハンドラまたはミドルウェアが`web.Fail`を呼び出したファイルと行を示します。`*db.QueryError`の場合は、代わりにクエリを実行した行を指します。ハンドラがパニックすると、`location`はパニックした行を指し、ログにはその行から始まるパニックの`stack`が含まれます。

```text
time=2026-11-10T03:53:15.478Z level=ERROR msg="charge declined" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*errors.errorString request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
time=2026-11-10T03:54:02.031Z level=ERROR msg="panic: runtime error: index out of range [3] with length 3" method=GET path=/reports location=/srv/app/handlers/reports/reports.go:27 type=*web.PanicError stack="goroutine 34 [running]:\n…" request_id=0b7e2d4c9a1f4e6b8d3c5a7f9e1b2d4c
```

エラーハンドラは`5xx`の失敗のみをログに記録します。`404`やバリデーションの失敗のようなクライアントエラーは想定される結果であり、`error`行を生成しません。特定のサーバエラーもログから除外するには、[それを無視](errors.md#ignoring-errors)します。

エラーを処理して処理を続ける場合は、自分でログに記録するのではなく、それを報告してください。ハンドラでは[`r.Report`](errors.md#reporting-and-carrying-on)を呼び出し、それ以外のコードでは`laravel.Report(ctx, err)`を呼び出すと、Laravelがエラーをログに記録し、エラートラッカーへ渡します。

<a name="framework-log-lines"></a>
## フレームワークのログ行

Laravelは自身の活動もログに記録します。これらの行のほとんどは`debug`レベルで書き込まれるため、デフォルトの`info`レベルでは静かなままです。それらを検査するには、`LOG_LEVEL`を`debug`に設定します。

```ini
LOG_LEVEL=debug
```

| メッセージ | レベル | 記録する内容 |
| --- | --- | --- |
| メソッド、パス、ステータス（たとえば`GET /users/7 200`） | ローカルでは`info`、それ以外では`debug` | 完了した各リクエスト（`status`と`duration_ms`を含む）。[ヘルスルート](routing.md#the-health-route)へのリクエストは常に`debug`で記録されます。 |
| `command finished` | `debug` | 完了した各[コンソールコマンド](console.md)（`exit_code`と`duration_ms`を含む） |
| ジョブまたはタスクのエラー | `error` | [キュージョブ](queues.md)の失敗した各試行（`attempt`を含む）、および失敗した各[スケジュールタスク](scheduling.md) |
| `a workflow step failed and will be tried again` | `warning` | 再試行される、失敗した各[ワークフロー](workflows.md)のステップ試行（`workflow`、`workflow_run`、`step`、`attempt`、`error`を含む） |
| メソッド、URL、ステータス（たとえば`GET https://api.example.com/rates 200`） | `debug` | 完了した各[送信リクエスト](http-client.md#logging)（`status`または`error`と`duration_ms`を含む） |
| `cache hit`、`cache missed`、`cache written`、`cache forgotten` | `debug` | [キャッシュ](cache.md#logging)が読み取り、書き込み、または削除する各キー |
| `mail sent` | `debug` | [メーラ](mail.md#tracing-and-logging)が送信する各メール（`mailer`、`id`、`mailable`を含む） |
| `SMS sent` | `debug` | [SMS](notifications.md#sms-notifications)送信者によって送信される各テキストメッセージ（`sender`と`id`を含む） |
| `Slack message posted` | `debug` | 投稿された各[Slack](notifications.md#slack-notifications)メッセージ（`route`を含む） |
| `process finished` | `debug` | アプリケーションが実行する各[プロセス](processes.md)（`program`、`exit_code`、`duration_ms`を含む） |
| `query` | `debug` | 各[データベース](database.md#logging-queries)ステートメント（`sql`と`duration_ms`を含む） |

開発中、`APP_ENV=local`かつ`text`フォーマットの場合、Laravelは標準エラー出力と標準出力のリクエスト行を、メソッド、ステータス、パス、所要時間へと短縮します。日次ファイルはすべてのフィールドを保持します。

```text
GET     200  /users/7  1.5ms
```

リクエスト行を隠したい場合は、`LOG_LEVEL`を`warning`に引き上げます。報告されたエラーはすべて引き続き表示されます。

リクエスト行が`info`で記録されるのは、`APP_ENV`が`local`の間だけです。本番環境では、ホスティングプラットフォームのアクセスログが通常すでに各リクエストを記録しているため、Laravelはすべてのリクエストを二重に書き込まないよう、これらの行を`debug`で記録します。アプリケーションの前段にアクセスログを保持するものがない場合は、行を再び有効にできます。

```ini
LOG_LEVEL=info,web=debug
```

<a name="sending-logs-elsewhere"></a>
## ログを別の場所に送信する

チャンネルが標準出力やローカルファイルに書き込む一方で、チームに通知する外部トラッカーへエラーを転送したい場合もあります。`slog.Handler`を提供するサービスであれば、`bootstrap/app.go`の`LogHandler`オプションを通じてログを受け取れます。あなたの関数はアプリケーション自身のハンドラを`next`として受け取り、各レコードを`next`とサービス双方へ渡すハンドラを返します。[Sentry](#sentry)の例を参照してください。

チャンネルを完全に置き換えたい場合は、`Logger`オプションでアプリケーション専用のロガーを指定します。そのハンドラを`web.LogHandler`でラップすると、リクエストID、コマンド、ジョブ、またはタスク、および[追加した値](#adding-context)が各行に付与されます。独自に指定したロガーは`LOG_`変数を無視します。

```go
Logger: slog.New(web.LogHandler(slog.NewJSONHandler(os.Stdout, nil))),
```

[パッケージ](packages.md)も、その`Register`メソッドで`app.LogHandler`を使ってハンドラを追加できます。パッケージからハンドラを追加する方法の詳細は、パッケージ開発ガイドの[ログ](packages.md#logging)のセクションを参照してください。ログメッセージではなく分散トレースをエクスポートしたい場合は、[トレーシングガイド](tracing.md)をご覧ください。

<a name="sentry"></a>
### Sentry

エラーとログを[Sentry](https://sentry.io)へ送信するには、SentryのGo SDK、その`slog`ハンドラ、およびそのOpenTelemetryモジュールをアプリケーションに追加します。

```shell
go get github.com/getsentry/sentry-go \
    github.com/getsentry/sentry-go/slog \
    github.com/getsentry/sentry-go/otel
```

次に、Sentryを初期化し、その`slog`ハンドラを`bootstrap/app.go`の`LogHandler`で登録します。

```go
package bootstrap

import (
	"context"
	"log/slog"
	"time"

	"github.com/getsentry/sentry-go"
	sentryotel "github.com/getsentry/sentry-go/otel"
	sentryslog "github.com/getsentry/sentry-go/slog"

	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/log"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		LogHandler: errorTracking,
		Errors:     web.Errors{Report: reportError},

		// ...
	}
}

func errorTracking(next slog.Handler, env *config.Env) (slog.Handler, error) {
	transport := sentry.NewHTTPSyncTransport()
	transport.Timeout = 3 * time.Second

	err := sentry.Init(sentry.ClientOptions{
		Dsn:         env.String("SENTRY_DSN"),
		Environment: env.String("APP_ENV", "production"),
		Transport:   transport,
		Integrations: func(integrations []sentry.Integration) []sentry.Integration {
			return append(integrations, sentryotel.NewOtelIntegration())
		},
	})
	if err != nil {
		return nil, err
	}

	logs := sentryslog.Option{
		LogLevel: []slog.Level{slog.LevelInfo, slog.LevelWarn, slog.LevelError},
	}.NewSentryHandler(context.Background())

	return slog.NewMultiHandler(next, web.LogHandler(logs)), nil
}
```

Sentryは`services.New`ではなく`LogHandler`で初期化してください。Laravelはサービスより前にロガーを構築するためです。`SENTRY_DSN`が空の場合（たとえば開発中やテスト中）、Sentryは何も送信しません。Sentryの`slog`ハンドラを`web.LogHandler`でラップすると、リクエストID、コマンド、ジョブ、またはタスク、およびすべての[コンテキスト値](#adding-context)が各ログ行に付与されます。

Sentryの`slog`ハンドラはログ行を記録するだけで、イシューは作成しません。報告された各失敗に対してSentryイシューを作成するには、上で配線した[レポートフック](errors.md#reporting-errors)からエラーを転送します。

```go
func reportError(ctx context.Context, err error) {
	hub := sentry.CurrentHub()

	hub.WithScope(func(scope *sentry.Scope) {
		if id := web.RequestID(ctx); id != "" {
			scope.SetTag("request_id", id)
		}
		for _, attr := range log.Attrs(ctx) {
			scope.SetTag(attr.Key, attr.Value.String())
		}

		hub.Client().CaptureException(err, &sentry.EventHint{Context: ctx}, scope)
	})
}
```

`EventHint`に`ctx`を渡すと、OpenTelemetry統合が[Sentryへのトレースのエクスポート](tracing.md#sentry)を行っているとき、各イシューを失敗したリクエスト、コマンド、またはジョブのトレースにリンクできます。`NewHTTPSyncTransport`を使用すると、各イシューがフックの戻り前に送信を完了するため、シャットダウンやデプロイ中にエラーが失われません。
