# トレーシング

- [はじめに](#introduction)
- [トレースをエクスポートする](#exporting-traces)
    - [Sentry](#sentry)
    - [サンプリング](#sampling)
- [何がトレースされるか](#whats-traced)
    - [どのスパンがエクスポートされるか](#what-spans-export)
- [独自のスパン](#your-own-spans)
- [サービスをまたぐトレース](#traces-across-services)
- [別の方法でエクスポートする](#exporting-another-way)

<a name="introduction"></a>
## はじめに

ページやAPIエンドポイントが遅いとき、トレースは時間がどこで消費されたかを正確に示します。各リクエストは、すべてのデータベースクエリ、キャッシュ操作、送信HTTPリクエストの計測付きスパンからなるタイムラインを生成するため、どのステップに最も時間がかかったかがわかります。Laravelは[OpenTelemetry](https://opentelemetry.io)を使用して、SentryやGrafanaなどOTLPを受け付けるあらゆるツールにトレースをエクスポートします。

始めるためにアプリケーションを手作業で計装する必要はありません。リクエスト、コンソールコマンド、キューに入れられたジョブ、データベースクエリ、その他[何がトレースされるか](#whats-traced)に挙げられたものはすでにスパンを記録するため、エクスポータのエンドポイントを設定すると、トレースがトレーシングツールに届き始めます。

<a name="exporting-traces"></a>
## トレースをエクスポートする

トレースをエクスポートするには、`.env`ファイルでOpenTelemetryの標準環境変数を設定します。エンドポイントが設定されるとすぐに、Laravelはトレースのエクスポートを開始します。

```ini
OTEL_SERVICE_NAME=storefront
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
```

ローカルでトレースを試すには、Dockerで[Jaeger](https://www.jaegertracing.io)を実行できます。上記のエンドポイントでトレースを受け付け、`http://localhost:16686`でUIを提供します。

```shell
docker run --rm -p 4318:4318 -p 16686:16686 jaegertracing/jaeger
```

ほとんどのアプリケーションが設定する環境変数は次のとおりです。

| 変数 | 役割 |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | トレースの送信先となるベースURL。Laravelは`/v1/traces`を付加します。 |
| `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` | ベースURLに`/v1/traces`を付加する代わりに使う、トレースの送信先となる完全なURL。 |
| `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_EXPORTER_OTLP_TRACES_HEADERS` | リクエストに含めるヘッダ（APIキーなど、例えば`x-api-key=secret`）。 |
| `OTEL_SERVICE_NAME` | トレースツールがトレースをまとめるサービス名。デフォルトは`APP_NAME`。 |
| `OTEL_RESOURCE_ATTRIBUTES` | 追加のサービス属性（例えば`deployment.environment.name=production`）。 |
| `OTEL_SDK_DISABLED` | エンドポイント設定を削除せずにエクスポートを無効にするには`true`を設定します。 |

Laravelはスパンをバックグラウンドでバッチ化してエクスポートするため、受信リクエストがトレーシングツールを待つことはありません。ツールに到達できない場合でも、アプリケーションは実行を続け、警告をログに記録します。コンソールコマンドの終了時やサーバのシャットダウン前に、Laravelは待機中のスパンをすべてエクスポートします。エンドポイントを設定するまで、Laravelはスパンをまったく記録しないため、トレーシングによるアプリケーションへの負荷はゼロです。

<a name="sentry"></a>
### Sentry

[Sentry](https://sentry.io)はOTLP経由でトレースを受け付けます。プロジェクト設定の**Client Keys (DSN)**からプロジェクトのOTLPトレースエンドポイントと公開キーを確認し、`.env`ファイルに追加します。

```ini
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://o123456.ingest.us.sentry.io/api/7891011/integration/otlp/v1/traces
OTEL_EXPORTER_OTLP_TRACES_HEADERS="x-sentry-auth=sentry sentry_key=your-public-key"
```

エラーもSentryに転送するには、ロギングガイドの[Sentry](logging.md#sentry)のセクションを参照してください。

<a name="sampling"></a>
### サンプリング

デフォルトでは、Laravelはすべてのトレースをエクスポートします。トラフィックの多い本番アプリケーションでは、すべてのトレースをエクスポートするとコストが高くなるため、その一部の割合を保持するサンプラを設定できます。

```ini
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
```

この設定では、Laravelは自サービスで生成されたトレースの10%を保持します。リクエストが別のサービスで始まった既存のトレースを継続する場合、Laravelは代わりにそのサービスのサンプリング判断に従うため、トレースが途中で分断されることはありません。

<a name="whats-traced"></a>
## 何がトレースされるか

LaravelはOpenTelemetryのセマンティック規約に従って各スパンに名前を付け、属性を付与します。

| スパン | 名前 |
| --- | --- |
| [ヘルスルート](routing.md#the-health-route)を除く各HTTPリクエスト | メソッドとルート（`GET /users/{user}`）、または標準外のメソッドの場合は`HTTP`とルート |
| [長時間実行コマンド](console.md#long-running-commands)を除く各[コンソールコマンド](console.md) | コマンドの名前（`reports:generate`） |
| [キューに入れられたジョブ](queues.md)の各試行 | ジョブの名前 |
| 各[スケジュールされたタスク](scheduling.md) | タスクの名前 |
| 各[ティック](tasks.md#ticks) | ティックの名前 |
| `r.Background`または`laravel.Background`で開始された各[バックグラウンドタスク](tasks.md#background-work) | `background` |
| [ワークフローの実行](workflows.md#how-a-run-advances)の各進行 | `workflow`とワークフローの名前（`workflow orders.checkout`） |
| [ワークフローステップ](workflows.md#steps)の各試行 | `step`とステップの名前（`step charge card`） |
| [送信HTTPリクエスト](http-client.md)の各試行 | HTTPメソッド（`GET`）、または`HTTP` |
| 各[データベース](database.md)クエリ | SQL操作とテーブル（`SELECT orders`）、テーブルが該当しない場合は操作のみ |
| 開始、コミット、ロールバックされた各[データベーストランザクション](database.md#transactions) | `BEGIN`、`COMMIT`、`ROLLBACK` |
| 各[キャッシュ](cache.md)操作 | 操作名（`cache.get`） |
| 各[Redis](redis.md)コマンド、パイプライン、トランザクション | コマンド名（`GET`）、または`PIPELINE`、`MULTI` |
| レンダして送信された各[メール](mail.md#tracing-and-logging) | `mail.render`または`mail.send` |
| 送信された各[テキストメッセージ](notifications.md#sms-notifications) | `sms.send` |

Laravelは、リクエストが`5xx`ステータスを返した場合、コマンドがエラーで終了した場合、ジョブの試行、スケジュールされたタスク、ティック、バックグラウンドタスク、ワークフローの実行、ワークフローステップのいずれかが失敗した場合、データベースクエリ、キャッシュ操作、Redisコマンド、メール送信、SMS送信が失敗した場合、または送信リクエストが`4xx`もしくは`5xx`レスポンスを得たか、まったく応答を得られなかった場合に、スパンを失敗としてマークします。要求した型としてデコードできない値を返したキャッシュ読み取りも失敗になります。

送信リクエストが再試行されると、各試行はそれぞれ独立したスパンになり、それぞれが独自の`traceparent`を送信します。たとえば、`503`を受け取ってから再試行で`200`を受け取ったリクエストは、失敗した`GET`スパンに続いて成功したスパンとして表示され、2つ目は`http.request.resend_count`を`1`として記録します。

<a name="what-spans-export"></a>
### どのスパンがエクスポートされるか

トレースはしばしばインフラストラクチャを離れてホスト型ツールへ送られるため、Laravelはユーザーのデータをトレースに含めないようにします。スパンには、バインドされたクエリパラメータ、Redisコマンドの引数、キャッシュされた値、メールアドレス、件名、本文、SMSメッセージの電話番号と本文、送信リクエストのレスポンスボディが決して含まれません。

- クエリの`db.query.text`は、各リテラルを`?`に置き換えたSQLであるため、`where email = 'taylor@laravel.com'`は`where email = ?`としてエクスポートされます。`$1`のようなプレースホルダは書いたとおりに残ります。
- 送信リクエストの`url.full`はユーザー名とパスワードを省き、各クエリ文字列の値を`REDACTED`に置き換えるため、`?token=abc`は`?token=REDACTED`としてエクスポートされます。[`httpclient.RedactURL`](http-client.md#authentication)付きで送信されたリクエスト（Slack Webhookやインタラクションへの返信を含む）は、スキームとホストだけを保持します。
- Laravel自身の操作が失敗した場合、スパンは失敗の種類を`error.type`として記録し、データを含まない短い説明を記録します。例えば、PostgreSQLがキャストできなかった値に対する`database error 22P02`、`redis error WRONGTYPE`、`HTTP 404`、`timeout`、`cache decode failed`、`Resend rejected the email with HTTP 422`などです。この同じ説明が、こうした失敗のいずれかをラップしたエラーを持つリクエスト、コマンド、ジョブのスパンでエラーのメッセージを置き換えます（たとえば、`fmt.Errorf("charge: %w", err)`として返したエラー）。
- 処理できなかった値を引用する可能性のあるJSONエラーは、`error.type`を`json`として`JSON error`と記録されます。これには、ペイロードがもはやデコードできないキューに入れられたジョブ、エンコードできないJSONレスポンス、および独自のコードがラップするあらゆる`encoding/json`エラーが含まれます。
- 独自のコードからのその他のエラーは、メッセージ（`the payment gateway timed out`など）をそのまま保持し、`error.type`は`_OTHER`になります。メッセージを書いたのはあなた自身だからです。

完全なエラーは引き続きログと[エラーレポート](errors.md#reporting-errors)に届くため、そこで何が悪かったかを正確に確認できます。

Laravel自身のログ行は、ID、件数、期間、ステータス、名前、および短い説明としてのエラーだけをスパンイベントにエクスポートし、ログのメール送信とSMS送信経由の各メッセージのプレビューはあなたのログにのみ残ります。サードパーティのパッケージが`slog`を通じてログする行もあなたのログに残ります。Laravelはそれらが何を引用しているか判別できないためです。あなた自身がログする行は書いたとおりにエクスポートされ、URLパス、ルートパラメータ、キャッシュキーも同様なので、秘密情報をそこに入れないでください。

クエリが行を返す場合（たとえば`QueryContext`を使用）、そのスパンは行が閉じられるまで開いたままで、スパンがそれらを読み取る時間をカバーします。Redisのスパンはサーバのアドレス、ポート、データベース番号も記録するため、どのサーバが遅いコマンドを実行したかがわかります。

OpenTelemetryトレーシングが有効な場合、JSONログ行にはアクティブなスパンの`trace_id`と`span_id`も含まれるため、ログツールからトレースへ直接リンクできます。

Laravelは渡した`context.Context`を通じて現在のスパンを見つけるため、クエリ、キャッシュ操作、送信リクエストがトレースに現れるのは、リクエスト、コマンド、ジョブ、または[独自のスパン](#your-own-spans)のコンテキストで呼び出した場合だけです。`r`、またはコマンドやジョブが受け取る`ctx`を、実際に作業を行うコードまで渡してください。新しい`context.Background()`はスパンもアプリケーションも引き継がないため、そのクエリはどのトレースにも現れません。

<a name="your-own-spans"></a>
## 独自のスパン

Laravelの組み込みスパンはどのクエリが遅かったかを示しますが、独自のコードのどの部分がそれを引き起こしたかは示しません。独自の関数をトレースに表示するには、`tracing.Start`を使ってカスタムスパンで関数を包みます。あなたのスパンはアクティブなリクエストまたはコマンドのスパンの子になり、`tracing.Start`が返すコンテキストで実行するクエリや送信リクエストはあなたのスパンの子になります。

たとえば、この関数は週次ダイジェストメール用にユーザーの最も人気のある投稿を検索します。

```go
package digest

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/tracing"

	"app/models"
)

func PopularPosts(ctx context.Context, user models.User) ([]models.Post, error) {
	ctx, span := tracing.Start(ctx, "PopularPosts", "user.id", user.ID)
	defer span.End()

	return model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereGt("votes", 100).
		OrderByDesc("votes").
		Limit(5).
		Get(ctx)
}
```

スパンは`tracing.Start`に渡した属性だけを記録します。`slog`のようなキーと値のペア（`"user.id", user.ID`）、`slog.Attr`の値、またはOpenTelemetryの`attribute.KeyValue`の値を渡せます。このスパンはユーザーのIDを記録しますが、ユーザーのメールアドレスのような機密フィールドはトレースに含まれません。返される`tracing.Span`はOpenTelemetryの`trace.Span`の別名なので、作業の進行に合わせて`span.SetAttributes`で属性を追加したり、`span.SetStatus(codes.Error, err.Error())`でスパンを失敗としてマークできます。

スパンのコンテキストで[ログ](logging.md)したメッセージは、設定したログレベル以上のものであれば、そのスパンにイベントとして関連付けられます。[`task`パッケージ](tasks.md)で実行する作業や、`r.Background`または`laravel.Background`で開始する[バックグラウンド作業](context.md#background-work)は、それを開始したスパンの内側に留まります。

[長時間実行コマンド](console.md#long-running-commands)には独自のスパンがないため、Laravelはそのクエリをトレースしません。長時間実行コマンドの内部では、`tracing.Start`は子スパンではなく新しいトレースを開始するため、作業の各パスに対して1つのスパンを開始できます。たとえば、`feeds:watch`コマンドが5分ごとにフィードを更新する場合、各パスで呼び出す関数がスパンを開始でき、各更新は独自のトレースとして現れます。

```go
func refresh(ctx context.Context) error {
	ctx, span := tracing.Start(ctx, "feeds:refresh")
	defer span.End()

	return refreshFeeds(ctx)
}
```

この例では、`refreshFeeds`は各フィードを取得して新しい投稿を保存する、アプリケーション自身のコードを表します。

<a name="traces-across-services"></a>
## サービスをまたぐトレース

あるサービスが別のサービスを呼び出すとき、LaravelはW3C Trace Contextヘッダを使ってトレースを自動的に伝播します。`traceparent`ヘッダを持つ受信リクエストはその上流のトレースを継続し、すべての[送信HTTPリクエスト](http-client.md)は`traceparent`ヘッダを送信するため、下流のサービスがトレースに参加できます。

アプリケーションがパブリックトラフィックを直接処理する場合、クライアントがトレースIDを選び、Laravelがどのリクエストをサンプリングするかに影響を与えられます。受信した`traceparent`と`tracestate`ヘッダを無視するには、`bootstrap/app.go`の`Configure`コールバックで`IgnoreIncomingTraces`を設定します。

```go
Configure: func(cfg *config.Config, _ *config.Env) {
	cfg.Tracing.IgnoreIncomingTraces = true
},
```

Laravelはリクエストコンテキストにすでにあるスパンは引き続き使用します。そうでなければ新しいトレースを開始します。送信リクエストはそのトレースを継続します。

[キューに入れられたジョブ](queues.md)は、別のサーバのワーカがジョブを処理する場合でも、それをディスパッチしたリクエストまたはコマンドのトレースを継続します。[チェーン](queues.md#job-chains)内の各ジョブは、その前のジョブのトレースを継続します。同様に、[スケジューラ](scheduling.md)がスケジュールされたコンソールコマンドを実行すると、Laravelはスケジュールされたタスクの下にコマンドのスパンをリンクするため、`schedule:run`全体が1つのトレースに現れます。`schedule:work`は独自のスパンを持たない長時間実行コマンドなので、それが実行する各タスクは独自のトレースを開始し、その下にタスクのコマンドがリンクされます。Laravelは`TRACEPARENT`と`TRACESTATE`環境変数を通じてトレースコンテキストを渡すため、それらの変数を読む外部プログラムやシェルコマンドも自動的に同じトレースに参加します。

<a name="exporting-another-way"></a>
## 別の方法でエクスポートする

`OTEL_*`環境変数はOTLP-over-HTTPエクスポータを設定します。トレーシングベンダのGoモジュールが提供するものやローカルデバッグ用の標準出力エクスポータなど、別のエクスポータが必要な場合は、独自のOpenTelemetryトレーサプロバイダを構築します。まず、OpenTelemetryのSDKとエクスポータをモジュールに追加します。

```shell
go get go.opentelemetry.io/otel/sdk go.opentelemetry.io/otel/exporters/stdout/stdouttrace
```

次に、`main.go`の`TracerProvider`オプションにプロバイダを設定します。たとえば、次のプロバイダはローカルでスパン属性を確認する間、各スパンをターミナルに出力します。

```go
package main

import (
	"log"

	laravel "go.laravel.com"
	"go.opentelemetry.io/otel/exporters/stdout/stdouttrace"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"

	"app/bootstrap"
)

func main() {
	options := bootstrap.Options()

	exporter, err := stdouttrace.New(stdouttrace.WithPrettyPrint())
	if err != nil {
		log.Fatal(err)
	}
	options.TracerProvider = sdktrace.NewTracerProvider(sdktrace.WithBatcher(exporter))

	laravel.Run(options)
}
```

プロバイダを設定すると、Laravelは`OTEL_*`エクスポータの代わりにそれを使用し、アプリケーションの終了時にクリーンにシャットダウンします。プロバイダを`bootstrap/app.go`ではなく`main.go`で設定すると、テスト中にスパンが出力されるのを防げます。

`main`がLaravelの`.env`の読み取り前にプロバイダを構築するため、OpenTelemetryのSDKは`OTEL_SERVICE_NAME`や`OTEL_TRACES_SAMPLER`のような変数をプロセスの環境からだけ読み取り、`.env`ファイルからは読み取りません。代わりにコードでサービス名を付けるには、`sdktrace.WithResource`を使ってプロバイダにリソースを渡します。
