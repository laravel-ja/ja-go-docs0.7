# キュー

- [イントロダクション](#introduction)
    - [接続とキュー](#connections-and-queues)
- [設定](#configuration)
    - [ドライバ](#drivers)
    - [jobsテーブル](#the-jobs-table)
    - [Redis](#redis)
    - [Amazon SQS](#amazon-sqs)
    - [Laravel Cloud](#laravel-cloud)
    - [独自の接続の定義](#defining-your-own-connections)
- [ジョブの作成](#creating-jobs)
    - [ジョブ内のモデル](#models-in-jobs)
    - [ジョブ内のサービス](#services-in-jobs)
    - [ジョブ名](#job-names)
- [ジョブのディスパッチ](#dispatching-jobs)
    - [接続、キュー、遅延](#connections-queues-and-delays)
    - [データベーストランザクション](#jobs-and-database-transactions)
    - [同期的なディスパッチ](#synchronous-dispatching)
    - [ジョブの一括ディスパッチ](#dispatching-jobs-in-bulk)
    - [一意のジョブ](#unique-jobs)
    - [デバウンスされたジョブ](#debounced-jobs)
- [リトライとタイムアウト](#job-options)
    - [エラー数の制限](#limiting-errors)
- [ジョブの内部](#inside-a-job)
    - [リリース、削除、失敗](#releasing-deleting-and-failing)
    - [失敗の処理](#handling-failures)
- [ジョブミドルウェア](#job-middleware)
    - [ミドルウェアの定義](#defining-middleware)
    - [ジョブへのミドルウェアの割り当て](#assigning-middleware-to-jobs)
- [ジョブチェーン](#job-chains)
    - [チェーンへのジョブの追加](#adding-jobs-to-the-chain)
    - [チェーンの失敗](#chain-failures)
- [ジョブバッチ](#job-batches)
    - [バッチ用テーブル](#the-batches-tables)
    - [バッチコールバック](#batch-callbacks)
    - [チェーンとバッチ](#chains-and-batches)
    - [ジョブの追加とバッチのキャンセル](#adding-jobs-and-cancelling-batches)
    - [バッチの検査](#inspecting-batches)
    - [バッチの失敗](#batch-failures)
    - [バッチのプルーニング](#pruning-batches)
- [ワーカの実行](#running-the-worker)
    - [ワーカのオプション](#worker-options)
    - [ワーカの並列処理](#worker-concurrency)
    - [本番環境でのワーカの実行](#running-workers-in-production)
    - [Laravel Cloudでのワーカの実行](#laravel-cloud-workers)
    - [ワーカの再起動](#restarting-workers)
    - [キューの一時停止](#pausing-queues)
    - [ジョブのカウント](#counting-jobs)
- [失敗したジョブ](#failed-jobs)
- [イベント](#events)
- [ドライバの作成](#writing-a-driver)
- [テスト](#testing)
    - [キューのフェイク](#faking-the-queue)
    - [ジョブのテスト](#testing-a-job)
    - [チェーンのテスト](#testing-chains)
    - [バッチのテスト](#testing-batches)
    - [ワーカのテスト](#testing-the-worker)

<a name="introduction"></a>
## イントロダクション

Webアプリケーションを構築していると、アップロードされたポッドキャストのトランスコードやメールの一括送信など、ユーザーを待たせたまま行うには時間がかかりすぎる作業があるかもしれません。キューを使うと、その作業をジョブとして遅延できるため、アプリケーションはすぐに応答し、別のキューワーカプロセスがバックグラウンドで処理します。

Laravelは、データベース、Redis、Amazon SQS、Laravel Cloudのマネージドキューにわたって単一のキューイングAPIを提供するので、あるものから別のものへ移行してもジョブを変更する必要はありません。各ジョブは`Handle`メソッドを持つ構造体で、`laravel queue:work`で起動したワーカがそのジョブをピックアップすると実行されます。

クラッシュで失っても構わない短時間の作業には、[`r.Background`](context.md#background-work)がキューを使わずに現在のプロセス内で実行されます。一部の機能も作業を自動的にキューに入れます。[メール](mail.md#queueing-mail)と[通知](notifications.md#queueing-notifications)は`Send`の代わりに`Queue`を呼ぶとワーカから送信され、[キューに入ったリスナ](events.md#queued-listeners)はイベントのリスナをキュー上で実行します。

<a name="connections-and-queues"></a>
### 接続とキュー

ジョブをディスパッチする前に、接続とキューの違いを理解しておくことが重要です。接続は、データベースやRedisサーバのようにジョブを保持するバックエンドです。キューは接続上の名前付きのジョブのリストで、1つの接続に任意の数のキューを持てます。

キューを指定せずにジョブをディスパッチすると、その接続の`default`キューにプッシュされます。キューを分けると作業に優先順位を付けられます。たとえば、緊急のジョブを`high`キューにプッシュし、ワーカにそれを最初に処理するよう指示できます。

```shell
laravel queue:work --queue=high,default
```

<a name="configuration"></a>
## 設定

既定では、Laravelは`database`キュー接続を使用し、キューのジョブを既定のデータベース接続の`jobs`テーブルに保存します。`DATABASE_URL`のないアプリケーションは代わりに`sync`接続を使用し、これはディスパッチするとすぐに各ジョブを実行します。別の接続を選んだり、環境変数で既定値をカスタマイズしたりできます。

| 変数 | 設定対象 | 既定値 |
| --- | --- | --- |
| `QUEUE_CONNECTION` | 既定の接続 | `database`（データベースがなければ`sync`） |
| `QUEUE_CACHE_STORE` | ワーカシグナル、ジョブのエラー数、一意のジョブのロック、デバウンス状態に使うキャッシュストア | 既定のキャッシュストア |
| `DB_QUEUE_CONNECTION`、`DB_QUEUE_TABLE`、`DB_QUEUE` | `database`接続の[データベース接続](database.md#using-more-than-one-database)、テーブル、既定のキュー | 既定のデータベース、`jobs`、`default` |
| `REDIS_QUEUE_CONNECTION`、`REDIS_QUEUE` | `redis`接続のRedis接続と既定のキュー | `default`と`default` |
| `DB_QUEUE_FAILED_CONNECTION`、`DB_QUEUE_FAILED_TABLE` | [失敗したジョブ](#failed-jobs)の保存先 | 既定のデータベースと`failed_jobs` |

[Amazon SQS](#amazon-sqs)と[Laravel Cloud](#laravel-cloud)の接続には独自の環境変数があります。

<a name="drivers"></a>
### ドライバ

Laravelにはいくつかの組み込みキュードライバがあります。

| ドライバ | 動作 |
| --- | --- |
| `database` | ジョブを[テーブル](#the-jobs-table)に保存する。テーブルは[データベース接続](database.md)の1つにある |
| `redis` | [Redis](#redis)にジョブを保存する |
| `sqs` | [Amazon SQS](#amazon-sqs)のキューにジョブをプッシュする |
| `cloud` | [Laravel Cloudのマネージドキュー](#laravel-cloud)にジョブをプッシュする |
| `sync` | ディスパッチするとすぐに現在のプロセス内で各ジョブを実行し、そのエラーをディスパッチの戻り値として返す |
| `discard` | ディスパッチされたジョブを実行せずに破棄する |

`sync`ドライバは、別のワーカを起動したくないローカル開発時に便利で、Laravelはテストでも既定でこれを使います。キューに入れた作業を完全に無効にするには、`QUEUE_CONNECTION=discard`と設定します。

<a name="the-jobs-table"></a>
### jobsテーブル

`database`ドライバはキューのジョブを`jobs`テーブルに保存し、恒久的に[失敗したジョブ](#failed-jobs)を`failed_jobs`テーブルに移動するので、後で確認したりリトライしたりできます。アプリケーションの`create_jobs_table`マイグレーションは`queue.CreateTables(ctx)`を使ってこのテーブルと[バッチ用テーブル](#the-batches-tables)を作成するので、ジョブをディスパッチする前にマイグレーションを実行してください。

```shell
laravel migrate
```

既存のアプリケーションにキューのテーブルを追加する必要がある場合は、[マイグレーション](migrations.md)内で`queue.CreateTables(ctx)`を呼び出します。設定済みのテーブル名（`DB_QUEUE_TABLE`と`DB_QUEUE_FAILED_TABLE`）を使って`jobs`、`failed_jobs`、`job_batches`、`job_batch_jobs`を作成します。恒久的に失敗したジョブは、どのキュードライバを使っていても`failed_jobs`に書き込まれますが、[Laravel Cloud](#laravel-cloud)ではマネージドキューが失敗したジョブをLaravel Cloudダッシュボードに保持するため、代わりにそこで確認、リトライ、削除ができます。失敗したジョブを保存するより破棄したい場合は、オプションの[`configure`関数](configuration.md#changing-laravels-configuration)で`cfg.Queue.Failed.Discard`を設定します。

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Failed.Discard = true
}
```

<a name="redis"></a>
### Redis

キューのジョブをRedisに保存するには、[Redis接続](redis.md#configuration)を設定し、`QUEUE_CONNECTION=redis`と設定します。`redis`キュー接続は`default`Redis接続を使用し、これは`REDIS_URL`と`REDIS_DB`で設定され、既定では`redis://127.0.0.1:6379`のデータベース0になります。

キューのジョブは[キャッシュ](cache.md)とは別のRedisデータベースに保存してください。キャッシュをフラッシュするとそのデータベース内のすべてのキーが消去されるためです。既定では、`default`Redis接続はデータベース0を、`cache`接続はデータベース1を使います。`REDIS_URL`にデータベース番号が指定されている場合、両方の接続がそれを共有するので、キュー用の専用Redis接続を追加し、`REDIS_QUEUE_CONNECTION`にその名前を設定すべきです。

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Redis.Connections["queues"] = config.RedisConnection{
		URL: env.String("REDIS_QUEUES_URL", "redis://queues.internal:6379"),
	}
}
```

Laravelはキューのキーにプレフィックスを付けないので、別々のアプリケーションは各自のRedisサーバまたはデータベースを使うべきです。失敗したジョブと[バッチ](#job-batches)は依然としてデータベースに保存されるため、これらを使う場合は[ジョブテーブルのマイグレーション](#the-jobs-table)を残してください。

<a name="blocking"></a>
#### ブロッキング

既定では、アイドル状態のワーカは新しいジョブをポーリングする前に`--sleep`秒間スリープします。`BlockFor`を使うと、ワーカは代わりにその時間までRedis上で待機し、ジョブがプッシュされた瞬間に取得します。`configure`関数で`redis`接続に`BlockFor`を設定します。

```go
redisQueue := cfg.Queue.Connections["redis"]
redisQueue.BlockFor = 5 * time.Second
cfg.Queue.Connections["redis"] = redisQueue
```

<a name="amazon-sqs"></a>
### Amazon SQS

キューに[Amazon SQS](https://aws.amazon.com/sqs/)を使うには、`QUEUE_CONNECTION=sqs`と設定します。`sqs`接続は次の環境変数で設定できます。

| 変数 | 説明 | 既定値 |
| --- | --- | --- |
| `SQS_REGION` | キューのAWSリージョン | `AWS_DEFAULT_REGION`、なければ[AWSが検出したリージョン](filesystem.md#aws-credentials)（たとえば`AWS_REGION`） |
| `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN` | AWSの認証情報 | [既定の認証情報チェーン](filesystem.md#aws-credentials)（コンテナのIAMロールなど） |
| `SQS_PREFIX` | キューのベースURL（`https://sqs.us-east-1.amazonaws.com/123456789012`） | 名前で各キューのURLを検索する |
| `SQS_SUFFIX` | すべてのキュー名に付加する接尾辞（`-production`） | なし |
| `SQS_QUEUE` | 接続の既定のキュー | `default` |
| `AWS_ENDPOINT_URL_SQS` | カスタムSQSエンドポイント（ローカルエミュレータなど） | そのリージョンのAWSエンドポイント |
| `SQS_OVERFLOW_ENABLED`、`SQS_OVERFLOW_STORE` | SQSの制限を超えるペイロードをキャッシュストアに保存する | オフ、既定のキャッシュストアを使用 |

各キュー名はSQSキューに直接対応します。上記のプレフィックスと接尾辞を使うと、`emails`キューは`https://sqs.us-east-1.amazonaws.com/123456789012/emails-production`に解決されます。LaravelはSQSキューを作成しないので、先にAWSで作成してください。アイドル状態のワーカが新しいジョブを効率的に待機できるようロングポーリングを有効にするには、AWSで各キューのメッセージ受信待機時間を最大20秒に設定します。

SQSの15分制限を超える遅延でジョブをディスパッチでき、Laravelはその時が来るまで保持します。SQSからの失敗したジョブは[`failed_jobs`テーブル](#the-jobs-table)に書き込まれるので、失敗したジョブを破棄しない限りそのマイグレーションを残してください。

<a name="fifo-queues"></a>
#### FIFOキュー

`.fifo`で終わるキュー名はすべてSQSのFIFOキューとして扱われ、これは各メッセージグループ内のジョブをディスパッチ順に1つずつ処理します。`SQS_SUFFIX`が設定されている場合、Laravelは`.fifo`の前にそれを挿入するので、`orders.fifo`は`orders-production.fifo`になります。`OnGroup`でメッセージグループを割り当てます。グループなしでディスパッチされたジョブは1つのグループを共有します。たとえば、このハンドラは顧客ごとに独自のグループを割り当てるので、ある顧客の注文は注文された順に出荷され、他の顧客の注文はそれと並行して出荷されます。

```go
func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.OnQueue("orders.fifo").
		OnGroup(fmt.Sprintf("customer-%d", order.CustomerID)).
		Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`OnGroup`でディスパッチされた[チェーン](#job-chains)や[バッチ](#job-batches)は、そのすべてのジョブをそのグループに入れます。

SQSのFIFOキューは、重複排除IDが直近5分以内にディスパッチされた別のジョブと一致するジョブを破棄します。既定では、Laravelがディスパッチごとに一意のIDを生成するので、重複するディスパッチは別々に実行されます。代わりにジョブを重複排除するには（たとえば、顧客が「出荷」ボタンを2回クリックした場合）、独自の`DeduplicationID`を渡します。

```go
_, err := queue.OnQueue("orders.fifo").
	DeduplicationID(fmt.Sprintf("ship-order-%d", order.ID)).
	Dispatch(r, jobs.ShipOrder{OrderID: order.ID})
```

重複排除IDは1つのジョブを指します。`DeduplicationID`を付けてディスパッチされたチェーンはそれを先頭のジョブに渡し、`Bulk`や複数のジョブを含むバッチのディスパッチは失敗します。キューはそのうち最初のものだけを保持するためです。

SQSのFIFOキューはメッセージごとの遅延をサポートしないので、遅延ジョブは標準キューにディスパッチしてください。他のドライバは`OnGroup`と`DeduplicationID`を無視します。

<a name="large-payloads"></a>
#### 大きなペイロード

SQSメッセージは1 MiBに制限されており、それより大きなジョブをディスパッチするとエラーが返ります。より大きなペイロードをサポートするには、`SQS_OVERFLOW_ENABLED=true`と設定します。超過したペイロードは[キャッシュ](cache.md)に保存され、SQSメッセージにはキャッシュキーだけが載ります。特定のストアを選ぶには`SQS_OVERFLOW_STORE`を設定し、省略すると既定のストアを使います。すべてのワーカがペイロードを読めるよう、`database`や`redis`などすべてのプロセスが共有するキャッシュストアを使ってください。

<a name="laravel-cloud"></a>
### Laravel Cloud

[Laravel Cloud](https://laravel.com/cloud)では、マネージドキューがAWSのセットアップ不要で、完全マネージドのオートスケーリングキューの基盤を提供します。マネージドキューは突然のジョブの急増を吸収するために自動でスケールするので、SQSキューをプロビジョニングしたり、IAMの認証情報を管理したり、キューサーバのサイズを自分で決めたりする必要はありません。マネージドキューを有効にしたアプリケーションには、事前設定済みの`cloud`接続が自動で付与されます。既定の接続として使うには`QUEUE_CONNECTION=cloud`と設定します。

マネージドキューはSQSを基盤にしているため、[`sqs`ドライバ](#amazon-sqs)のすべての機能をサポートします。[FIFOキュー](#fifo-queues)や[大きなペイロード](#large-payloads)も同様です。ペイロードのオーバーフローはLaravel Cloudのキュー設定から、または`CLOUD_QUEUE_OVERFLOW_ENABLED`と`CLOUD_QUEUE_OVERFLOW_STORE`で有効にできます。Laravel Cloudダッシュボードは各ジョブの進捗を追跡し、恒久的に失敗したジョブを`failed_jobs`テーブルに書き込む代わりに保持するので、ダッシュボードから直接、失敗したジョブを確認、リトライ、削除できます。

<a name="defining-your-own-connections"></a>
### 独自の接続の定義

追加の接続が必要な場合（たとえば、`reporting`[データベース接続](database.md#using-more-than-one-database)の`report_jobs`テーブルにジョブを保存する`reports`接続）、オプションの[`configure`関数](configuration.md#changing-laravels-configuration)で`cfg.Queue.Connections`に追加します。Laravelはアプリケーションとそのテスト用に既定の接続がすでにある状態で`configure`を呼び出すので、複数の接続が異なる設定で同じドライバを共有できます。

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Queue.Connections["reports"] = config.QueueConnection{
		Driver:     "database",
		Connection: "reporting",
		Table:      "report_jobs",
		Queue:      "reports",
	}
}
```

その後、[接続、キュー、遅延](#connections-queues-and-delays)で示すように、名前でその接続にジョブをディスパッチできます。

<a name="creating-jobs"></a>
## ジョブの作成

ジョブは`Handle(ctx context.Context) error`メソッドを持つ構造体です。新しいアプリケーションはジョブを`jobs`パッケージに置き、`jobs.All`に各ジョブ型の値を列挙するので、ワーカは実行時にジョブの型を見つけられます。`make:job`コマンドは新しいジョブを書き出し、そのリストに追加します。

```shell
laravel make:job ProcessPodcast
```

たとえば、アップロードされた各エピソードを公開前に処理するポッドキャスト公開アプリケーションを考えます。このジョブはポッドキャストのIDを受け取り、実行時に`models.Podcast`を読み込みます。

```go
// jobs/process_podcast.go
package jobs

import (
	"context"

	"go.laravel.com/model"

	"app/models"
	"app/store"
)

type ProcessPodcast struct {
	PodcastID int64
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	if err != nil {
		return err
	}

	return store.ProcessPodcast(ctx, podcast)
}
```

手作業でジョブを書く場合は、自分で`jobs.All`に追加します。

```go
// jobs/jobs.go
package jobs

var All = []any{
	ProcessPodcast{},
}
```

ジョブは、ディスパッチするコードの隣にある独自のパッケージに置くこともできます。たとえば、`FulfillOrder`ジョブを`store`に置き、キューに入れる`store.PlaceOrder`関数の隣に置けます。`FulfillOrder`が`jobs`にあると、処理のために`store`をインポートする一方で、`store`はディスパッチのために`jobs`をインポートすることになり、Goはそのインポートサイクルを許可しません。そのようなジョブを書くには、型の前にパッケージ名を付けます。

```shell
laravel make:job store.FulfillOrder
```

コマンドは`store/fulfill_order.go`を書き出し、`jobs.All`に`store.FulfillOrder{}`を列挙します。アプリケーションのパッケージの整理について詳しくは、構造ガイドの[独自のパッケージの追加](structure.md#adding-your-own-packages)のセクションを参照してください。

キューはワーカがジョブを実行するまでジョブのエクスポートされたフィールドをJSONとして保存するので、ジョブにはデータベース接続や開いているファイルではなく、プレーンなデータや[モデル](#models-in-jobs)を持たせるべきです。`json`タグはフィールドの名前を変更し、`json:"-"`はそのフィールドを除外します。

`Handle`はジョブが成功すると`nil`を返し、失敗させるにはエラーを返します。その`ctx`はアプリケーションを保持しているので、コマンドと同じように`ctx`を通じてデータベース、キャッシュ、キュー、設定に到達できますが、HTTPリクエスト、セッション、ログイン済みのユーザーはありません。Laravelは、ジョブをディスパッチしたコンテキストの[ログ値](context.md#adding-to-the-context)（アクティブなテナントなど）をジョブの`ctx`に引き継ぎます。

<a name="models-in-jobs"></a>
### ジョブ内のモデル

IDを保存して自分でレコードを読み込む代わりに、ジョブは[モデル](models.md)をフィールドとして直接保存できます。モデルのフィールドに`queue:"model"`のタグを付けると、キューはモデルのIDだけを保存します。`Handle`の実行前に、ワーカは行を再び読み込むので、ジョブは常に最新のデータで動作します。

```go
// jobs/send_welcome_email.go
package jobs

import (
	"context"

	"app/models"
)

type SendWelcomeEmail struct {
	User models.User `queue:"model"`
}

func (j SendWelcomeEmail) Handle(ctx context.Context) error {
	// j.User.Email にウェルカムメールを送信する

	return nil
}
```

ディスパッチするときは保存済みのモデルを渡します（`jobs.SendWelcomeEmail{User: user}`）。IDのないモデルはディスパッチに失敗するためです。`*models.User`フィールドもユーザーのIDだけを保存し、nilでもかまいません。`[]models.User`フィールドは各ユーザーのIDを保存します。リレーションは保存されないので、`Handle`が必要とするリレーションは`model.Load(ctx, &j.User, "posts")`で読み込んでください。

モデルが[別のデータベース](database.md#using-more-than-one-database)（レポート用データベースなど）にある場合は、タグにその接続名を指定します。

```go
type SummarizeRegion struct {
	Region models.Region `queue:"model,connection=reporting"`
}
```

ジョブの実行時にモデルの行が存在しない場合、ワーカはジョブを実行せずに削除します。たとえば、すでにアカウントを削除したユーザーにウェルカムメールを送る理由はなく、ジョブをリトライしても行は戻ってきません。ワーカはこのように削除した各ジョブを`INFO`レベルでログに記録し、欠落したモデルとそのIDを示します。そしてそのジョブの[`JobProcessed`](#events)イベントは`queue.MissingModels`の結果を報告します。スライスフィールドの場合は、行が存在しないモデルを除外し、残りのモデルでジョブを実行します。

削除されたジョブが[チェーン](#job-chains)の一部である場合、チェーンの残りは実行されず、ジョブが失敗していないため[チェーンの`Catch`コールバック](#chain-failures)も呼ばれません。[バッチ](#job-batches)では、そのジョブとそのチェーンの残りがスキップとして扱われるので、バッチは引き続き完了し、`Then`コールバックを実行できます。

削除された行が何か問題があったことを意味する場合（たとえば、請求書が消えてはいけない決済ジョブや、`Catch`で以前のステップを元に戻す必要があるチェーン）は、`FailWhenMissingModels`オプションを設定して、代わりに`*queue.MissingModelsError`でジョブを恒久的に失敗させます。

```go
func (ChargeInvoice) JobOptions() queue.Options {
	return queue.Options{FailWhenMissingModels: true}
}
```

`FailWhenMissingModels`を使っている場合でも、ワーカはジョブのモデルを読み込んで渡せないので、失敗したジョブの`Failed`メソッドは実行されません。

[キューに入ったリスナ](events.md#queued-listeners)のジョブも`queue:"model"`フィールドにモデルを保持できます。たとえば、`model.Created[models.User]`のキューに入ったリスナは、`e.Model`をジョブの`queue:"model"`フィールドに入れられます。

<a name="services-in-jobs"></a>
### ジョブ内のサービス

ジョブのフィールドはデータとモデルを保持するので、独自のサービス（決済プロバイダのクライアントなど）を必要とするジョブはそれを保持できません。代わりに`services.From`を使って`ctx`からアプリケーションの[サービス](services.md)に到達します。

```go
// jobs/charge_invoice.go
package jobs

import (
	"context"

	"app/services"
)

type ChargeInvoice struct {
	InvoiceID int64
}

func (j ChargeInvoice) Handle(ctx context.Context) error {
	return services.From(ctx).Billing.Charge(ctx, j.InvoiceID)
}
```

ジョブの`Failed`メソッド、ミドルウェア、バッチのコールバックも同様に`ctx`からサービスに到達できます。テストではジョブはテストのアプリケーションで実行されるので、[サービスを置き換える](#testing-a-job)テストはそのジョブに置き換えたサービスを渡します。

ジョブはディスパッチしたユーザーなしで実行されるので、ユーザーが必要な場合はモデルフィールドでジョブに渡してください。ログイン済みユーザーを読むコードやアビリティをチェックするコードを実行するには、[`auth.WithUser`](authentication.md#retrieving-the-logged-in-user)でユーザーをログインさせます。

<a name="job-names"></a>
### ジョブ名

Laravelは各ジョブの名前をキューのペイロードに記録し、ワーカが実行するときにその名前でジョブの型を見つけます。既定では、名前は型のパッケージパスと名前です（たとえば`app/jobs.ProcessPodcast`）。型の名前を変更したり移動したりすると、すでにキューにあるジョブには実行する型がなくなります。リファクタリングを越えてジョブ名を安定させるには、`JobName`メソッドを定義します。

```go
func (ProcessPodcast) JobName() string { return "podcasts.process" }
```

すでにキューにあるジョブは、保存されたときのフィールドをそのまま保持します。新しく追加したフィールドはそれらのジョブではゼロ値として読まれるので、古いジョブの意味に合うゼロ値を選んでください。フィールド名を変更するときは、`json`タグに古い名前を残して、以前にキューに入ったジョブがデコードできるようにします。たとえば、このジョブは`PodcastID`を`EpisodeID`に改名し、`IncludeTimestamps`を追加しました。これはその前にキューに入ったジョブではfalseになります。

```go
type TranscribeEpisode struct {
	EpisodeID         int64 `json:"PodcastID"`
	IncludeTimestamps bool
}
```

ジョブに新しいモデルフィールドを追加する場合は、ポインタかスライスにしてください。既にキューにあるジョブでは、それぞれnilまたは空として読まれます。

<a name="dispatching-jobs"></a>
## ジョブのディスパッチ

ジョブを書いたら、`queue.Dispatch`に渡してディスパッチします。これはジョブを既定のキュー接続にプッシュします。このハンドラはポッドキャストを作成し、バックグラウンド処理のためにキューに入れます。

```go
package podcasts

import (
	"go.laravel.com/model"
	"go.laravel.com/queue"
	"go.laravel.com/web"

	"app/jobs"
	"app/models"
)

func Store(r *web.Request) *web.Response {
	var form struct {
		Title string `json:"title"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}

	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(r, &podcast); err != nil {
		return web.Fail(err)
	}

	if _, err := queue.Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/podcasts")
}
```

`Dispatch`はジョブの`queue.JobID`を返し、[一意のジョブ](#unique-jobs)がすでにそのロックを保持している場合は空の`queue.JobID`を返します。ジョブはハンドラ、コマンド、スケジュールされたタスク、リスナ、または他のジョブからディスパッチできます。ハンドラは`r`を渡し、それ以外は受け取った`ctx`を渡します。

<a name="connections-queues-and-delays"></a>
### 接続、キュー、遅延

ジョブを別の接続やキューに置きたい、または後まで実行したくない場合があります。ディスパッチを`queue.OnConnection`、`queue.OnQueue`、`queue.Delay`で始め、残りを`Dispatch`の前にチェーンします。

```go
_, err := queue.OnConnection("reports").
	OnQueue("podcasts").
	Delay(10*time.Minute).
	Dispatch(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

イベント開始の1時間前のリマインダなど、特定の時刻にジョブを実行したい場合は、自分で遅延を計算せずに`queue.DelayUntil`を使います。遅延はアプリケーションの時計でカウントダウンされるので、[時間を進める](testing.md#time-travel)テストは期待通りの遅延を確認できます。

```go
_, err := queue.DelayUntil(event.StartsAt.Add(-time.Hour)).
	Dispatch(r, jobs.SendReminder{EventID: event.ID})
```

すでに過ぎた時刻を指定すると、待たずにジョブを実行します。`sync`接続は遅延を無視してジョブを即座に実行します。

ジョブのすべてのディスパッチを既定で特定のキューにルーティングするには、ジョブ自体に[`Queue`オプション](#job-options)を設定します（`queue.Options{Queue: "podcasts"}`）。ディスパッチ時に`OnQueue`を呼び出すと、その既定を上書きします。

<a name="jobs-and-database-transactions"></a>
### データベーストランザクション

トランザクションの`ctx`を使って[データベーストランザクション](database.md#transactions)内でジョブをディスパッチすると、Laravelは最外のトランザクションがコミットされるまで待ってからジョブをキューにプッシュし、トランザクションがロールバックされるとジョブを破棄します。これにより、ワーカがデータベースのレコードを見られるようになる前にジョブを処理しようとすることがなくなります。

```go
err := db.Transaction(r, func(ctx context.Context) error {
	podcast := models.Podcast{Title: form.Title}
	if err := model.Create(ctx, &podcast); err != nil {
		return err
	}

	_, err := queue.Dispatch(ctx, jobs.ProcessPodcast{PodcastID: podcast.ID})

	return err
})
```

トランザクション内では、`Dispatch`は`JobID`をすぐに返し、トランザクションがコミットされたらジョブをプッシュします。`Bulk`、[チェーン](#job-chains)、[バッチ](#job-batches)もコミットを待ちます。コミット後にキューへのプッシュが失敗した場合、データはコミットされたままになり、[コミット後の作業](database.md#after-commit-work)で説明するように、`db.Transaction`はエラーを返さずに報告します。

トランザクション内でディスパッチされた[イベント](events.md#database-transactions)も、トランザクションがコミットされるまで待ってから実行されます。

<a name="synchronous-dispatching"></a>
### 同期的なディスパッチ

ジョブをキューにプッシュせずに現在のプロセス内で即座に実行したい場合（たとえば、手作業で実行して終了まで見たいコマンド内などの場合）は、`queue.DispatchSync`を呼び出します。

```go
err := queue.DispatchSync(r, jobs.ProcessPodcast{PodcastID: podcast.ID})
```

ジョブは[ミドルウェア](#job-middleware)を含む通常のライフサイクルで実行され、`DispatchSync`は`Handle`からのエラーを返します。`Dispatch`と異なり、開いているデータベーストランザクション内でも即座に実行されるので、ジョブはそのトランザクションのコミットされていない書き込みを読み取ります。

<a name="dispatching-jobs-in-bulk"></a>
### ジョブの一括ディスパッチ

多数のジョブを一度にキューに入れるには（ポッドキャストの各購読者に1つずつなど）、それらまたは型付きスライスを`queue.Bulk`に渡します。Laravelは各ジョブを個別にプッシュするのではなく、できるだけ少ないバックエンドリクエストでまとめて送信します。

```go
subscriberIDs, err := db.Table("subscribers").
	WhereEq("podcast_id", podcast.ID).
	Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

notify := make([]jobs.NotifySubscriber, len(subscriberIDs))
for i, id := range subscriberIDs {
	notify[i] = jobs.NotifySubscriber{PodcastID: podcast.ID, SubscriberID: id}
}

if _, err := queue.OnQueue("notifications").Bulk(r, notify); err != nil {
	return web.Fail(err)
}
```

`Bulk`はジョブのIDを順番に返します。途中でプッシュが失敗すると、以前のジョブはすでにキューに入っているかもしれません。ジョブのグループをまとめて追跡したり、完了時にコールバックを実行したりする必要がある場合は、代わりに[ジョブバッチ](#job-batches)を使用します。

<a name="unique-jobs"></a>
### 一意のジョブ

ある時点でキューにジョブのインスタンスが1つだけ存在することを保証したい場合があります。`JobOptions`で`Unique: true`を設定すると、既存のインスタンスが待機中または実行中である間、重複するディスパッチを防ぎます。

```go
type UpdateSearchIndex struct{}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{Unique: true}
}

func (UpdateSearchIndex) Handle(ctx context.Context) error {
	// 検索インデックスを更新する

	return nil
}
```

`UpdateSearchIndex`がキュー内または実行中である間、Laravelはすべての接続とキューにわたる追加のディスパッチを黙って無視します。ジョブが完了するか恒久的に失敗すると、ロックは自動的に解放されます。

> [!WARNING]
> 一意のジョブは[アトミックなキャッシュロック](cache.md#atomic-locks)に依存するので、すべてのディスパッチャとワーカは同じ[キューのキャッシュストア](#configuration)（`database`や`redis`など）を共有する必要があります。

<a name="unique-id-and-lock-duration"></a>
#### 一意IDとロック期間

既定では、一意性はジョブ型全体に適用されます。異なるレコードに対して並行ジョブを許可したい場合（たとえば、異なる商品の検索インデックスを同時に更新する場合）、`UniqueID() string`メソッドを定義します。`Unique`の代わりに`UniqueFor`を設定して、ロックが保持される時間を制限することもできます。

```go
type UpdateSearchIndex struct {
	ProductID int64
}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{UniqueFor: time.Hour}
}

func (j UpdateSearchIndex) UniqueID() string {
	return strconv.FormatInt(j.ProductID, 10)
}

func (j UpdateSearchIndex) Handle(ctx context.Context) error {
	// 商品の検索インデックスを更新する

	return nil
}
```

`UniqueFor: time.Hour`を指定すると、Laravelはジョブが完了するか、恒久的に失敗するか、1時間が過ぎるまで（遅延やリトライを含む）、同じ商品の重複するディスパッチを無視します。ロック期間を設定すると、失われたジョブやクリアされたジョブがロックを無期限に保持することも防げます。

[チェーン](#job-chains)内でディスパッチされたジョブは、チェーンの次のジョブがディスパッチされる前にロックを解放します。次のジョブのロックがすでに保持されている場合、チェーンの残りはスキップされます。[バッチ](#job-batches)内のジョブと直接の`DispatchSync`呼び出しは一意性をバイパスします。最初のディスパッチではなく*最新*のディスパッチを保持したい場合は、代わりに[デバウンスされたジョブ](#debounced-jobs)を使用します。

<a name="debounced-jobs"></a>
### デバウンスされたジョブ

ジョブが短時間に繰り返しディスパッチされる可能性がある場合、最新のディスパッチだけを実行したいことがあります。たとえば、投稿が数秒間に3回編集された場合、検索インデックスの更新は1回だけで十分です。`DebounceFor`オプションを設定し、互いを上書きすべきディスパッチをグループ化する`DebounceID`メソッドを追加します。

```go
type UpdateSearchIndex struct {
	PostID int64
}

func (UpdateSearchIndex) JobOptions() queue.Options {
	return queue.Options{DebounceFor: 30 * time.Second}
}

func (j UpdateSearchIndex) DebounceID() string {
	return strconv.FormatInt(j.PostID, 10)
}

func (j UpdateSearchIndex) Handle(ctx context.Context) error {
	// 投稿の検索インデックスを更新する

	return nil
}
```

各ディスパッチは、実行可能になるまで30秒待ちます。その順番が来たとき、同じ投稿のより新しいディスパッチがまだ保留中であれば、ワーカはそれを破棄します。`DebounceID`メソッドがない場合、そのジョブ型のすべてのディスパッチが以前のものを上書きします。

編集が継続的に届くと、各ディスパッチがウィンドウを無限にリセットしてしまいます。合計の遅延を制限するには、`MaxWait`を設定します。最も古い保留中のディスパッチがその経過時間に達すると、次のディスパッチがすぐに実行されます。

```go
return queue.Options{DebounceFor: 30 * time.Second, MaxWait: 2 * time.Minute}
```

Laravelはデバウンス状態を[キューのキャッシュストア](#configuration)で追跡するので、`database`や`redis`のような共有ストアを使ってください。`sync`接続はジョブを即座に実行するため、ディスパッチをデバウンスしません。

<a name="job-options"></a>
## リトライとタイムアウト

既定では、エラーを返すかパニックするジョブは1回だけ試行され、リトライされません。別のサービスを呼び出すジョブは2回目で成功する可能性があるので、`JobOptions`メソッドでリトライ、バックオフ遅延、実行タイムアウトを設定できます。

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "podcasts",
		Tries:   3,
		Backoff: []time.Duration{10 * time.Second, time.Minute},
		Timeout: 2 * time.Minute,
	}
}
```

これらのオプションでは、失敗したジョブは2回目の試行の前に10秒待ち、恒久的に失敗する前の3回目の試行の前に1分待ちます。`Backoff`の各エントリは対応するリトライ前の待機時間を設定し、最後の期間がそれ以降のリトライで繰り返されます。

| オプション | 説明 | 既定値 |
| --- | --- | --- |
| `Queue` | ディスパッチが`OnQueue`を呼ばない場合の既定のキュー | 接続の既定のキュー |
| `Tries` | リリースを含む最大試行回数 | `1` |
| `Backoff` | 各リトライ前の待機時間 | 遅延なし |
| `Timeout` | 1回の試行の最大時間 | 60秒 |
| `RetryFor` | ディスパッチ後にジョブをリトライできる時間枠。`Tries`を置き換える | 制限なし |
| `MaxErrors` | [リトライを停止](#limiting-errors)するまでの最大失敗試行回数 | `Tries`に従う |
| `Unique`、`UniqueFor` | [一意のジョブ](#unique-jobs)の重複ディスパッチを無視する | 重複を許可 |
| `DebounceFor`、`MaxWait` | [デバウンスされたジョブ](#debounced-jobs)の重複排除ウィンドウ | デバウンスなし |
| `FailWhenMissingModels` | [モデルの行が存在しない](#models-in-jobs)ときにジョブを失敗させる | ジョブを削除 |

ワーカはキューから読み込んだジョブで`JobOptions`を呼び出すので、メソッドを更新すると新しいコードをデプロイした時点ですでにキューにあるジョブにも適用されます。メソッドはジョブを受け取るので、ディスパッチするコードが選んだ`Tries`の値など、ジョブのフィールドからオプションを返すこともできます。

ジョブが`Timeout`を超過すると、ワーカは試行の`ctx`を終了させ、`*queue.TimeoutError`で試行を失敗させます。Goは外からゴルーチンを停止できないので、ジョブが行うクエリやリクエストに`ctx`を渡してください。コンテキストが終了するとそれらは停止します。

試行が失敗し、ジョブがリトライされる場合、ワーカはそのエラーを警告としてログに記録します。ジョブが恒久的に失敗すると、ワーカは[失敗したジョブのテーブル](#failed-jobs)に記録し、[`Failed`メソッド](#handling-failures)を呼び出し、エラーを報告します。これはエラーをログに記録し、[エラー報告](errors.md#reporting-errors)に渡します。`RetryFor`を持つジョブは、次の試行より前にその時間枠が終了する時点で恒久的に失敗し、失敗したジョブはその試行のエラーを保持します。

<a name="limiting-errors"></a>
### エラー数の制限

繰り返し[自分自身をリリースする](#releasing-deleting-and-failing)ジョブ（たとえば、外部のレート制限を待っているジョブ）は、予期しないエラーが発生したときにすぐに失敗しつつ、多くの試行を必要とするかもしれません。`RetryFor`を`MaxErrors`と組み合わせると、ジョブは時間枠内でリリースを続けつつ、設定したエラー数に達すると恒久的に失敗します。

```go
func (SyncContacts) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour, MaxErrors: 3}
}
```

ワーカはエラー数を[キューのキャッシュストア](#configuration)で追跡するので、`database`や`redis`のような共有ストアを使ってください。

<a name="inside-a-job"></a>
## ジョブの内部

ジョブは`queue.AttemptOf(ctx)`を呼び出して現在の実行を調べられます。`Number()`は1から始まる試行回数を返し、`ID()`はジョブの`JobID`を返します。

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	attempt := queue.AttemptOf(ctx)
	slog.InfoContext(ctx, "processing podcast", "id", attempt.ID(), "run", attempt.Number())

	// ...

	return nil
}
```

`Name()`、`Connection()`、`Queue()`で現在のジョブの名前、接続、キューも調べられます。

<a name="releasing-deleting-and-failing"></a>
### リリース、削除、失敗

ジョブは`Handle`からキューのエラーの1つを返すことで、自身のライフサイクルも制御できます。たとえば、このジョブはポッドキャストが削除されていれば自身を削除し、音声のアップロードがまだ進行中なら自身をキューに戻します。

```go
func (ProcessPodcast) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j ProcessPodcast) Handle(ctx context.Context) error {
	podcast, err := model.Find[models.Podcast](ctx, j.PodcastID)
	switch {
	case errors.Is(err, sql.ErrNoRows):
		return queue.Delete()
	case err != nil:
		return err
	case !podcast.Uploaded:
		return queue.Release(30 * time.Second)
	}

	// アップロードされたポッドキャストを処理する

	return nil
}
```

- `queue.Release(delay)`はジョブをそのキューに戻し、指定した遅延の後に再実行します。リリースは`Tries`にカウントされるので、頻繁にリリースするジョブは[エラー数の制限](#limiting-errors)で示すように、代わりに`RetryFor`を使うべきです。
- `queue.Delete()`はジョブをリトライせずにキューから削除します。
- `queue.Fail(err)`は`err`でジョブを恒久的に失敗させ、それ以上のリトライは行いません。

その他のエラーは試行を失敗させ、オプションが許せばワーカはジョブをリトライします。唯一の例外は[レート制限](rate-limiting.md#outside-a-request)の`*rate.TooManyAttemptsError`です。これを返すと、レート制限が実行を許すまでジョブをキューに戻し、その待機が`RetryFor`を超える場合は恒久的に失敗させます。

<a name="handling-failures"></a>
### 失敗の処理

ジョブが恒久的に失敗するとき、ユーザーに通知したり部分的な作業をクリーンアップしたりしたい場合があります。`Handle`と一緒に`Failed`メソッドを追加すると、ワーカはジョブを失敗させたエラーでそれを呼び出します。たとえば、このメソッドはポッドキャストにエラーを記録し、アプリケーションがポッドキャストの所有者に何が問題だったかを示せるようにします。

```go
func (j ProcessPodcast) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", j.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

`Failed`は保存されたペイロードからデコードされたジョブの新しいコピーを受け取り、モデルフィールドも再び読み込まれるので、`Handle`が自分のコピーに加えた変更は引き継がれません。ワーカは`Failed`が返すエラーをログに記録します。

<a name="job-middleware"></a>
## ジョブミドルウェア

複数のジョブが同じガードやレート制限のロジック（メールプロバイダの送信制限に収める、未認証ユーザーをスキップするなど）を共有する場合は、すべての`Handle`メソッドで繰り返すのではなく、ジョブミドルウェアに抽出してください。ジョブが自分自身と重複しないようにするには、[キャッシュロック](cache.md#atomic-locks)を基盤にしたミドルウェアを作ります。

<a name="defining-middleware"></a>
### ミドルウェアの定義

ジョブミドルウェアは`queue.Middleware`です。これは試行の`ctx`とジョブの残りを表す`next`関数を受け取る関数です。たとえば、このミドルウェアはすべてのワーカにわたってメールジョブを1秒あたり14件に[レート制限](rate-limiting.md#outside-a-request)します。ジョブが制限を超えると、`rate.Attempt`は`*rate.TooManyAttemptsError`を返し、ワーカは容量が空くまでジョブをキューに戻します。

```go
// jobs/middleware.go
package jobs

import (
	"context"

	"go.laravel.com/rate"
)

func MailRateLimit(ctx context.Context, next func(ctx context.Context) error) error {
	if _, err := rate.Attempt(ctx, "mail", rate.PerSecond(14)); err != nil {
		return err
	}

	return next(ctx)
}
```

`next(ctx)`はジョブの残りを実行してそのエラーを返すので、ミドルウェアは`Handle`の前後にコードを実行したり、完全にスキップしたりできます。ミドルウェアの`ctx`はジョブのものなので、`queue.AttemptOf(ctx)`を呼んだり、`Handle`と同じように`queue.Release`、`queue.Delete`、`queue.Fail`を返したりできます。

ジョブからミドルウェアにデータ（ユーザーIDなど）を渡すには、そのデータを受け取って`queue.Middleware`を返す関数を書きます。そして[ミドルウェアをジョブに割り当てる](#assigning-middleware-to-jobs)ときに、ジョブのフィールドでその関数を呼び出します。`SkipUnverifiedUsers(j.UserID)`のように。たとえば、このミドルウェアはユーザーがメールアドレスを確認していない場合にジョブを削除します。

```go
func SkipUnverifiedUsers(userID int64) queue.Middleware {
	return func(ctx context.Context, next func(ctx context.Context) error) error {
		user, err := model.Find[models.User](ctx, userID)
		switch {
		case errors.Is(err, sql.ErrNoRows):
			return queue.Delete()
		case err != nil:
			return err
		case user.EmailVerifiedAt == nil:
			return queue.Delete()
		}

		return next(ctx)
	}
}
```

ミドルウェアはジョブが返すエラーも横取りできます。たとえば、このミドルウェアは`Handle`が失敗したときに試行を失敗させるのではなく、ジョブをキューに戻します。

```go
func ReleaseOnError(ctx context.Context, next func(ctx context.Context) error) error {
	if err := next(ctx); err != nil {
		slog.WarnContext(ctx, "releasing the job after an error", "error", err)

		return queue.Release(time.Minute)
	}

	return nil
}
```

<a name="assigning-middleware-to-jobs"></a>
### ジョブへのミドルウェアの割り当て

ジョブにミドルウェアを付けるには、それらを返す`Middleware`メソッドを追加します。ワーカはキューから読み込んだジョブでそのメソッドを呼び出すので、メソッドはジョブのフィールドをミドルウェアに渡せます。

```go
type SendNewsletter struct {
	UserID      int64
	RetryErrors bool
}

func (j SendNewsletter) JobOptions() queue.Options {
	return queue.Options{RetryFor: time.Hour}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return []queue.Middleware{SkipUnverifiedUsers(j.UserID), MailRateLimit}
}

func (j SendNewsletter) Handle(ctx context.Context) error {
	// ニュースレターを送信する

	return nil
}
```

ジョブミドルウェアは列挙された順に実行されるので、ここでは`SkipUnverifiedUsers`が最初に実行され、`MailRateLimit`を包み、それが`Handle`を包みます。

`Middleware`はスライスを返すので、他のスライスと同じようにリストを組み立てられます。条件を満たすときだけミドルウェアを適用するには、`if`の中で追加します。

```go
func (j SendNewsletter) Middleware() []queue.Middleware {
	middleware := []queue.Middleware{SkipUnverifiedUsers(j.UserID)}
	if j.RetryErrors {
		middleware = append(middleware, ReleaseOnError)
	}

	return middleware
}
```

一連のミドルウェアを複数のジョブで共有するには、独自の関数からそれを返し、各ジョブの`Middleware`メソッドからその関数を呼び出します。

```go
func Mail() []queue.Middleware {
	return []queue.Middleware{MailRateLimit, ReleaseOnError}
}

func (j SendNewsletter) Middleware() []queue.Middleware {
	return Mail()
}
```

ジョブの[`Timeout`](#job-options)はミドルウェアと`Handle`の両方に適用されます。ミドルウェアはジョブが実行される場所ならどこでも、`sync`接続、`DispatchSync`、[テストの試行](#testing-a-job)でも実行されます。

<a name="job-chains"></a>
## ジョブチェーン

ジョブチェーンを使うと、順番に実行される一連のジョブを指定できます。たとえば、ポッドキャストが公開される前に、アプリケーションはその音声を処理し、次に最適化し、次にポッドキャストをリリースします。各ジョブは前のジョブが成功した後にのみディスパッチされます。いずれかのジョブが失敗すると、チェーンの残りのジョブは実行されません。ジョブを順番に`queue.NewChain`に渡し、チェーンをディスパッチします。

```go
func Publish(r *web.Request) *web.Response {
	podcast, err := model.FromRoute[models.Podcast](r)
	if err != nil {
		return web.Fail(err)
	}

	_, err = queue.NewChain(
		jobs.ProcessPodcast{PodcastID: podcast.ID},
		jobs.OptimizePodcast{PodcastID: podcast.ID},
		jobs.ReleasePodcast{PodcastID: podcast.ID},
	).Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

チェーンのジョブを実行時にしか分からない場合は、チェーンの`Then`メソッドでジョブを追加できます。これはジョブを末尾に追加したチェーンのコピーを返します。たとえば、このハンドラはポッドキャストがまだ文字起こしされていないときだけ文字起こしのステップを追加します。

```go
chain := queue.NewChain(jobs.ProcessPodcast{PodcastID: podcast.ID})
if !podcast.Transcribed {
	chain = chain.Then(jobs.TranscribePodcast{PodcastID: podcast.ID})
}

_, err := chain.Then(jobs.ReleasePodcast{PodcastID: podcast.ID}).Dispatch(r)
```

各ジョブは設定済みの[オプション](#job-options)を保持するので、チェーンが続く前に自分自身でリトライされます。[自分自身をリリースする](#releasing-deleting-and-failing)ジョブは成功するまでチェーンを一時停止し、自分自身を削除するジョブはチェーンを続行させます。[モデルの行が存在しない](#models-in-jobs)ために削除されたジョブは、その後のジョブを実行せずにチェーンを終了します。

既定では、チェーンの各ジョブは自分の接続とキューを使用します。チェーンのすべてのジョブを同じ接続やキューに送るには、`Dispatch`の前に`OnConnection`、`OnQueue`、`Delay`、`DelayUntil`をチェーンします。`Delay`はチェーンの最初のジョブを遅延させます。

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	OnConnection("redis").
	OnQueue("podcasts").
	Dispatch(r)
```

> [!NOTE]
> チェーンの各ジョブは冪等になるよう設計してください。ジョブが成功したが、ワーカがチェーンの次のジョブをキューに入れることに失敗した場合、ワーカは完了したジョブをリトライします。

<a name="adding-jobs-to-the-chain"></a>
### チェーンへのジョブの追加

実行中のジョブは[試行](#inside-a-job)を通じて、アクティブなチェーンにジョブを追加できます。`PrependToChain`は次にすぐ実行する1つ以上のジョブを挿入し、`AppendToChain`はチェーンの末尾に追加します。

```go
func (j ProcessPodcast) Handle(ctx context.Context) error {
	// ...

	attempt := queue.AttemptOf(ctx)

	// 次に実行する
	attempt.PrependToChain(TranscribePodcast{PodcastID: j.PodcastID})

	// チェーンの末尾で実行する
	attempt.AppendToChain(
		NotifyHosts{PodcastID: j.PodcastID},
		UpdatePodcastFeed{PodcastID: j.PodcastID},
	)

	return nil
}
```

`PrependToChain`に複数のジョブを渡すと、チェーンの残りのジョブより前に列挙した順で実行されます。追加したジョブは、現在のジョブが成功するか自分自身を削除した場合にのみキューに入ります。現在のジョブがチェーンの一部でなかった場合、ジョブの追加は新しいチェーンを開始します。

<a name="chain-failures"></a>
### チェーンの失敗

チェーンのジョブが恒久的に失敗すると、残りのジョブは実行されません。チェーンの失敗に反応するには、チェーンの`Catch`にコールバックを渡します。

```go
_, err := queue.NewChain(
	jobs.ProcessPodcast{PodcastID: podcast.ID},
	jobs.OptimizePodcast{PodcastID: podcast.ID},
).
	Catch(jobs.PodcastFailed{PodcastID: podcast.ID}).
	Dispatch(r)
```

ジョブと同様に、コールバックはワーカが必要とするまでLaravelがチェーンと一緒に保存する構造体なので、ジョブと一緒に各コールバックを`jobs.All`に列挙します。失敗したエラーを受け取る`Catch`メソッドを定義します。

```go
// jobs/podcast_failed.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type PodcastFailed struct {
	PodcastID int64
}

func (c PodcastFailed) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("podcasts").
		WhereEq("id", c.PodcastID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

ワーカは失敗したジョブの[`Failed`メソッド](#handling-failures)を実行する前に、`Catch`をすぐに呼び出します。コールバックはキューに入ったジョブとしてではなくインラインで実行されるので、リトライされず、ワーカはそれらが返すエラーをログに記録します。コールバックのモデルの行が削除されている場合、ワーカはコールバックをスキップします。ただし、その`JobOptions`メソッドが`FailWhenMissingModels`を設定して代わりに`*queue.MissingModelsError`をログに記録する場合は除きます。長時間実行するクリーンアップやリトライ可能なクリーンアップには、代わりにコールバックからジョブをディスパッチしてください。

後で[失敗したジョブをリトライ](#failed-jobs)して成功すると、チェーンは残りのジョブで再開します。

<a name="job-batches"></a>
## ジョブバッチ

Laravelのジョブバッチを使うと、ジョブのグループを並列に実行し、バッチ全体が完了したときにコールバックを実行できます。たとえば、ユーザーが300件の連絡先のCSVファイルをアップロードした場合、インポートをそれぞれ100行の3つのジョブに分割し、ワーカ上で並行に処理し、3つすべてが完了したらインポートを完了としてマークできます。

ジョブを`queue.NewBatch`に渡してバッチをディスパッチします。ここで、`ImportCsv`は行の範囲をインポートするジョブです。

```go
func Start(r *web.Request) *web.Response {
	importID, err := r.PathInt("import")
	if err != nil {
		return web.Fail(err)
	}

	batchID, err := queue.NewBatch(
		jobs.ImportCsv{ImportID: importID, From: 1, To: 100},
		jobs.ImportCsv{ImportID: importID, From: 101, To: 200},
		jobs.ImportCsv{ImportID: importID, From: 201, To: 300},
	).
		Name("Import CSV").
		Then(jobs.ImportFinished{ImportID: importID}).
		Catch(jobs.ImportFinished{ImportID: importID}).
		Dispatch(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect(fmt.Sprintf("/imports/%d/batches/%s", importID, batchID))
}
```

`Dispatch`はバッチを保存し、すべてのジョブをディスパッチし、バッチの`queue.BatchID`を返します。これを使って[進捗を確認](#inspecting-batches)できます。バッチ内のジョブは任意の順序で完了します。バッチ内のすべてのジョブをルーティングまたは遅延させるには、`queue.NewBatch(...).OnQueue("imports").Dispatch(r)`のように、`Dispatch`の前に`OnConnection`、`OnQueue`、`Delay`、`DelayUntil`をチェーンします。

<a name="the-batches-tables"></a>
### バッチ用テーブル

Laravelは2つのデータベーステーブル`job_batches`と`job_batch_jobs`でバッチの進捗を追跡します。アプリケーションの`create_jobs_table`マイグレーションは[ジョブテーブル](#the-jobs-table)と一緒に`queue.CreateTables(ctx)`でそれらを作成するので、最初のバッチをディスパッチする前にマイグレーションを実行してください。

バッチのレコードは、どのキュードライバがジョブを実行するかにかかわらず、既定のデータベース接続に保存されます。

<a name="batch-callbacks"></a>
### バッチコールバック

バッチのライフサイクルの3つのポイントに[コールバック](#chain-failures)を登録できます。チェーンのコールバックと同様に、それらは`jobs.All`に列挙された構造体で、ワーカはそのポイントと同じ名前のメソッドを呼び出します。

| メソッド | 呼び出されるタイミング |
| --- | --- |
| `Then(ctx context.Context) error` | バッチのすべてのジョブが成功したとき |
| `Catch(ctx context.Context, err error) error` | バッチの最初のジョブが恒久的に失敗したとき |
| `Finally(ctx context.Context) error` | すべてのジョブが完了したとき（成功、失敗、スキップのいずれでも） |

たとえば、このコールバックはインポートを完了としてマークするか、失敗の理由を記録します。

```go
// jobs/import_finished.go
package jobs

import (
	"context"

	"go.laravel.com/db"
)

type ImportFinished struct {
	ImportID int64
}

func (c ImportFinished) Then(ctx context.Context) error {
	_, err := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"completed": true})

	return err
}

func (c ImportFinished) Catch(ctx context.Context, err error) error {
	_, updateErr := db.Table("imports").
		WhereEq("id", c.ImportID).
		Update(ctx, db.Values{"failure": err.Error()})

	return updateErr
}
```

コールバックがバッチのジョブ数（たとえば、いくつのジョブが失敗したかを記録するため）を必要とする場合、そのメソッドは`ctx`の後に`*queue.Batch`も受け取れます。バッチはコールバックが実行される時点の状態を反映します。

```go
func (c ImportFinished) Finally(ctx context.Context, batch *queue.Batch) error {
	slog.InfoContext(ctx, "import finished",
		"import", c.ImportID,
		"jobs", batch.TotalJobs,
		"failed", batch.FailedJobs,
	)

	return nil
}
```

チェーンのコールバックにはバッチがないので、`*queue.Batch`を受け取る`Catch`メソッドはそこでnilを受け取ります。`Then`、`Catch`、`Finally`は複数回呼び出して追加のコールバックを登録できます。

<a name="chains-and-batches"></a>
### チェーンとバッチ

バッチは[ジョブチェーン](#job-chains)を含められます。各チェーンはそのジョブを順番に実行しつつ、バッチ内の他の項目と並行に実行されます。

```go
_, err := queue.NewBatch(
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 1}, jobs.SendReleaseNotification{PodcastID: 1}),
	queue.NewChain(jobs.ReleasePodcast{PodcastID: 2}, jobs.SendReleaseNotification{PodcastID: 2}),
).Then(jobs.ReleaseFinished{}).Dispatch(r)
```

バッチはチェーン内のステップになることもできます。チェーンはバッチのすべてのジョブが完了すると進みます。

```go
_, err := queue.NewChain(
	jobs.FlushPodcastCache{},
	queue.NewBatch(jobs.ReleasePodcast{PodcastID: 1}, jobs.ReleasePodcast{PodcastID: 2}),
	queue.NewBatch(
		jobs.SendReleaseNotification{PodcastID: 1},
		jobs.SendReleaseNotification{PodcastID: 2},
	),
).Dispatch(r)
```

バッチがキャンセルされると（たとえば、そのジョブの1つが失敗した場合）、外側のチェーンも停止します。

<a name="adding-jobs-and-cancelling-batches"></a>
### ジョブの追加とバッチのキャンセル

バッチ内のジョブは[試行](#inside-a-job)を通じてバッチにジョブを追加できます。大規模なインポートでは、ハンドラはHTTPリクエスト中に何千ものジョブを作るのではなく、ファイルをバックグラウンドで分割する1つの開始ジョブでバッチをディスパッチできます。

```go
// jobs/split_import.go
package jobs

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/queue"
)

type SplitImport struct {
	ImportID int64
}

func (j SplitImport) Handle(ctx context.Context) error {
	total, err := db.Table("imports").WhereEq("id", j.ImportID).Value[int64](ctx, "total_rows")
	if err != nil {
		return err
	}

	attempt := queue.AttemptOf(ctx)
	for from := int64(1); from <= total; from += 100 {
		attempt.AddToBatch(ImportCsv{ImportID: j.ImportID, From: from, To: from + 99})
	}

	return nil
}
```

バッチは、追加されたすべてのジョブも完了するまで開いたままです。ジョブ内からバッチをキャンセルするには、`attempt.CancelBatch()`を呼び出します。ワーカは残りの保留中のジョブをスキップし、バッチの`Then`コールバックは実行されません。ジョブの外では、`queue.CancelBatch(ctx, batchID)`でバッチをキャンセルします。

<a name="inspecting-batches"></a>
### バッチの検査

IDでバッチを検索し、インポートのステータスページで進捗を報告するには、`queue.FindBatch`を使います。一致するバッチが存在しない場合はfalseを返します。

```go
func Show(r *web.Request) *web.Response {
	batch, ok, err := queue.FindBatch(r, queue.BatchID(r.PathValue("batch")))
	switch {
	case err != nil:
		return web.Fail(err)
	case !ok:
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(batch)
}
```

`*queue.Batch`はフィールドと一緒に`processed_jobs`と`progress`をJSONとしてエンコードするので、プログレスバーをポーリングするページに直接返せます。`TotalJobs`、`PendingJobs`、`FailedJobs`を保持し、0から100のパーセンテージを返す`Progress()`、および`Finished()`と`Cancelled()`を提供します。

<a name="batch-failures"></a>
### バッチの失敗

既定では、バッチ内のいずれかのジョブが恒久的に失敗すると、Laravelはバッチをキャンセルし、その`Catch`コールバックを呼び出し、残りのジョブをスキップします。一部が失敗しても残りのジョブの処理を続けるには（きれいにインポートできるすべての行を保持したいインポートなど）、`AllowFailures`を呼び出します。

```go
_, err := queue.NewBatch(importJobs).
	AllowFailures().
	Catch(jobs.ImportFinished{ImportID: importID}).
	Dispatch(r)
```

`AllowFailures`を使うと、`Catch`コールバックは最初の失敗時に実行され、`Then`コールバックはすべての失敗したジョブがリトライされて成功した後にのみ実行されます。バッチのすべての失敗したジョブは`queue:retry-batch`でリトライできます。`AllowFailures`のないバッチは最初の失敗でキャンセルされ、この方法ではリトライできません。

```shell
laravel queue:retry-batch 01a1cd68-56b9-78a0-97cb-35ffb6a41b05
```

リトライされたジョブは、完了したバッチに新しいジョブを追加したり、そのチェーンを再開したりすることがあります。その場合、バッチはそれらのジョブが完了するまで開いたままで、その後`Finally`コールバックを再び実行するので、`Finally`コールバックは冪等に書いてください。

<a name="pruning-batches"></a>
### バッチのプルーニング

完了したバッチのレコードは、プルーニングするまでデータベースに残ります。`queue:prune-batches`は完了から24時間以上経過したバッチを削除します。より長く保持するには`--hours`を渡し、`commands/schedule.go`でそのコマンドを毎日[スケジュール](scheduling.md)します。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("queue:prune-batches --hours=48").Daily()
}
```

`--unfinished=N`を渡すと`N`時間より古い未完了のバッチもプルーニングし、`--cancelled=N`でキャンセルされたバッチを対象にできます。未完了のバッチは削除されるとそのコールバックが二度と実行されないので、リトライする予定のないものだけをプルーニングしてください。

<a name="running-the-worker"></a>
## ワーカの実行

`queue:work`コマンドでキューワーカを起動し、キューのジョブの処理を開始します。

```shell
laravel queue:work
```

ワーカは停止させるまで継続的に実行され、各ジョブの名前（先頭の`app/`を除く）、その結果、所要時間を出力します。

```text
◆ jobs.ProcessPodcast  412.4ms
▲ jobs.SendInvoice retrying  18.2ms
  the payment service timed out
```

ワーカは長命なプロセスなので、再起動するまで起動時のコードを実行し続けます。ローカル開発では、別のワーカ用ターミナルを管理する代わりに`npm run dev`を使えます。これはWebサーバ、キューワーカ、スケジューラ、Vite開発サーバをまとめて起動し、Goのコードや`.env`ファイルが変わるとサーバとワーカを再起動します。

```shell
npm run dev
```

<a name="worker-options"></a>
### ワーカのオプション

既定では、ワーカは既定の接続の既定のキューを処理します。特定の接続名を渡したり、複数のキューを優先順に列挙したりできます。複数のキューを列挙した場合、ワーカは優先度の低いキューから取得する前に、優先度の高いキューを空にします。

```shell
laravel queue:work redis
laravel queue:work --queue=high,default
```

| オプション | 説明 | 既定値 |
| --- | --- | --- |
| `CONNECTION` | 処理するキュー接続 | 既定の接続 |
| `--queue=high,default` | 処理するキュー（優先順） | 接続の既定のキュー |
| `--concurrency=4` | 同時に処理するジョブ数 | `1` |
| `--sleep=3` | 使用可能なジョブがないとき再ポーリングするまでの待機秒数 | `3` |
| `--max-jobs=1000` | この数のジョブを処理したら終了する | 制限なし |
| `--max-time=3600` | この秒数実行したら終了する | 制限なし |
| `--stop-when-empty` | 監視中のすべてのキューが空になったら終了する | オフ |

終了する前に、ワーカは現在処理中のジョブを完了します。

<a name="worker-concurrency"></a>
### ワーカの並列処理

1つのワーカプロセス内で複数のジョブを並行して処理するには、`--concurrency`を渡します。

```shell
laravel queue:work --concurrency=8
```

各ジョブは独自のゴルーチンで実行されるので、並列処理はネットワークやデータベースの待機に時間を費やすジョブに最も効果があります。1つ以上のサーバにわたって複数のワーカプロセスを実行することもできます。各ジョブは1つのワーカだけに取得されます。

<a name="running-workers-in-production"></a>
### 本番環境でのワーカの実行

本番環境では、systemdやSupervisorなどのプロセススーパーバイザの下でキューワーカを実行し、終了したときに自動で再起動されるようにします。

```ini
# /etc/systemd/system/app-worker.service
[Unit]
Description=Queue worker
After=network.target

[Service]
WorkingDirectory=/srv/app
ExecStart=/srv/app/app queue:work --concurrency=4
Restart=always
KillSignal=SIGTERM
TimeoutStopSec=150

[Install]
WantedBy=multi-user.target
```

ワーカが`SIGTERM`を受け取ると、新しいジョブの取得を停止し、処理中のジョブの完了を待ちます。スーパーバイザの停止タイムアウトは、最長ジョブの`Timeout`の2倍より長く設定してください。最終試行でタイムアウトしたジョブが`Failed`メソッドを実行する時間を確保するためです。

ワーカが突然強制終了されたり、そのサーバがクラッシュしたりした場合、別のワーカがおおよそ1分後に処理中のジョブを引き継ぎます。中断された実行は1回の試行として数えられます。

<a name="laravel-cloud-workers"></a>
### Laravel Cloudでのワーカの実行

[マネージドキュー](#laravel-cloud)を使って[Laravel Cloud](https://laravel.com/cloud)にデプロイする場合、systemdやSupervisorを設定したり、ワーカクラスタのサイズを自分で決めたりする必要はありません。Laravel Cloudはキューを継続的に監視し、キューの深さ、ジョブのレイテンシ、スループットに基づいてワーカの並列度を自動的にスケールします。

トラフィックの急増時には、Laravel Cloudは待ち時間が積み上がる前にバックログを解消するための追加のワーカを起動します。キューがアイドル状態のときは、ワーカがゼロまで縮小されることがあるので、急増の合間にアイドルのコンピュートに対して料金を払うことはありません。ワーカはデプロイのたびに自動でロールオーバーされ、Laravel Cloudダッシュボードはキューの深さ、スループット、失敗したジョブをリアルタイムで表示します。

<a name="restarting-workers"></a>
### ワーカの再起動

ワーカは起動時のコードを実行し続けるので、デプロイのたびに再起動してください。`queue:restart`を実行すると、実行中のすべてのワーカにシグナルを送り、現在のジョブを完了して優雅に終了させます。これによりプロセススーパーバイザが新しいリリースでワーカを起動できます。

```shell
laravel queue:restart
```

ワーカは再起動シグナルを[キューのキャッシュストア](#configuration)から読むので、`database`や`redis`のような共有ストアを使ってください。

<a name="pausing-queues"></a>
### キューの一時停止

ワーカを停止せずに特定のキューからのジョブ取得を止めるには（メンテナンス中など）、そのキューを一時停止します。`connection:queue`を指定するか、キューの名前だけを渡して既定の接続を対象にします。

```shell
laravel queue:pause database:emails
laravel queue:pause emails
```

ワーカはすでに実行中のジョブを完了し、一時停止中のキューの新しいジョブには触れずに、`queue:continue`で再開するまでその状態を維持します。

```shell
laravel queue:continue database:emails
```

すべての接続にわたるすべてのキューを一時停止または再開するには、`queue:pause`または`queue:continue`に`--all`を渡します。ワーカは一時停止と再起動のシグナルを同じ[キューのキャッシュストア](#configuration)から読みます。

<a name="counting-jobs"></a>
### ジョブのカウント

キューの深さを監視するには、アプリケーションのキューで`Sizes`を呼び出します（たとえば、キューが滞留したときに警告するスケジュールされたヘルスチェックから）。

```go
sizes, ok, err := queue.From(ctx).Sizes(ctx, "database", "emails")
if err != nil {
	return err
}

if ok {
	slog.InfoContext(ctx, "emails",
		"pending", sizes.Pending,
		"running", sizes.Reserved,
		"total", sizes.Total(),
	)
}
```

`Pending`は実行可能なジョブを報告し、`Delayed`は遅延を待っているジョブを報告し、`Reserved`は現在処理中のジョブを報告します。`ok`はジョブを数えられないドライバではfalseになります。

<a name="failed-jobs"></a>
## 失敗したジョブ

物事は計画通りに進まないことがあります。ジョブが恒久的に失敗すると、Laravelはそれを`failed_jobs`テーブルに記録します。`queue:failed`を実行して失敗したジョブを確認します。新しい順に並びます。

```shell
laravel queue:failed
```

失敗したジョブをリトライするには、そのIDを`queue:retry`に渡すか、`all`を渡してすべての失敗したジョブをリトライします。リトライされたジョブは、新しい試行回数とともに元の接続とキューに戻されます。

```shell
laravel queue:retry 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:retry all
```

[一意のジョブ](#unique-jobs)をリトライすると、Laravelは新しいロックを取得します。別のディスパッチがロックを保持している場合、`queue:retry`は失敗したジョブをそのまま残すので、後でリトライできます。

1つの失敗したジョブを削除するには、そのIDを`queue:forget`に渡します。テーブル全体をクリアするには`queue:flush`を実行するか、`--hours=48`を渡して48時間以上前に失敗したジョブだけを削除します。`queue:flush`を[スケジュール](scheduling.md)してテーブルを管理しやすい状態に保てます。

```shell
laravel queue:forget 01a1cd68-56b9-7d71-b378-e1ee2d238aa1
laravel queue:flush --hours=48
```

キューから保留中のすべてのジョブを削除するには（誤ってキューに入れたメールなど）、`queue:clear`を実行します。

```shell
laravel queue:clear database --queue=emails
```

クリアは元に戻せないので、`queue:clear`は本番環境で確認を求めます。プロンプトをスキップするには`--force`を渡します。

> [!NOTE]
> [Laravel Cloudのマネージドキュー](#laravel-cloud)を使っている場合、恒久的に失敗したジョブはデータベースの`failed_jobs`テーブルではなくLaravel Cloudダッシュボードで追跡されます。エラーの詳細とペイロードを確認し、個別または一括で失敗したジョブをリトライし、サーバに対してコマンドを実行せずにダッシュボードから失敗したレコードを直接削除できます。

<a name="events"></a>
## イベント

ワーカはジョブを処理しながら[イベント](events.md)をディスパッチするので、ジョブの所要時間を記録したり、失敗したジョブを独自のサービスに報告したりできます。`queue.JobProcessed`と`queue.JobFailed`はどちらも、ジョブを表す`queue.JobInfo`型の`Job`フィールドを持ちます。その`ID`、`Name`、`Connection`、`Queue`、および1から始まる`Attempt`番号です。

`JobProcessed`は毎回の試行後に`Duration`と`Outcome`で発火し、これは`queue.Succeeded`、`queue.Released`、`queue.Deleted`、`queue.Debounced`、`queue.MissingModels`、`queue.Retrying`、`queue.Failed`のいずれかです。`queue.Retrying`と`queue.Failed`の結果、およびレート制限がジョブをリリースした場合の`queue.Released`では、`Err`はそのエラーでnil以外になります。それ以外の場合は`Err`は`nil`です。[モデルの行が削除された](#models-in-jobs)ためにワーカが削除したジョブは`queue.MissingModels`を報告するので、失敗させずにそれらのジョブを数えたりアラートを出したりできます。たとえば、このリスナはジョブが30秒より長くかかったときに警告としてログに記録します。

```go
// listeners/warn_about_slow_jobs.go
package listeners

import (
	"context"
	"log/slog"
	"time"

	"go.laravel.com/queue"
)

func WarnAboutSlowJobs(ctx context.Context, e queue.JobProcessed) error {
	if e.Duration > 30*time.Second {
		slog.WarnContext(ctx, "slow job",
			"job", e.Job.Name,
			"queue", e.Job.Queue,
			"duration", e.Duration,
		)
	}

	return nil
}
```

リスナを`laravel.Listen(WarnAboutSlowJobs)`と一緒に`listeners.All`に登録します。これらのリスナを待つものはないので、ワーカはそれらが返すエラーをログに記録します。

`JobFailed`は、`Failed`メソッドが実行された後に、ジョブが恒久的に失敗すると一度だけ発火します。ワーカはすでに失敗したジョブをログに記録するので、カスタムのアラートやメトリクスが必要なときに`JobFailed`をリッスンします。`Job`とともに`Err`を提供し、`errors.AsType`や`errors.Is`で調べられます。

```go
func NotifyOnJobFailure(ctx context.Context, e queue.JobFailed) error {
	reason := "failed"
	if _, ok := errors.AsType[*queue.TimeoutError](e.Err); ok {
		reason = "timed out"
	} else if _, ok := errors.AsType[*queue.MissingModelsError](e.Err); ok {
		reason = "lost its models"
	}

	slog.ErrorContext(ctx, "job "+reason,
		"id", e.Job.ID,
		"job", e.Job.Name,
		"queue", e.Job.Queue,
		"attempt", e.Job.Attempt,
		"error", e.Err,
	)

	return nil
}
```

`Err`で一致させられる一般的なエラー型には次のものがあります。

| エラー型 | 原因 |
| --- | --- |
| `*queue.TimeoutError` | 試行がジョブの設定済み`Timeout`を超過した |
| `*queue.MissingModelsError` | `FailWhenMissingModels`を持つジョブが実行される前に[モデルフィールド](#models-in-jobs)のデータベース行が削除された |
| `*queue.PanicError` | ジョブがパニックした |
| `*rate.TooManyAttemptsError` | レート制限されたジョブが`RetryFor`の時間枠が切れる前に実行できなかった |
| アプリケーションのエラー | `Handle`から返された、または`queue.Fail(err)`に渡された任意のエラー |

`sync`接続と`DispatchSync`はこれらのイベントをディスパッチしません。

<a name="writing-a-driver"></a>
## ドライバの作成

パッケージは、カスタムドライバを追加することでCloudflare Queuesなどの追加のキューバックエンドをサポートできます。`queue.Driver`を実装してジョブのプッシュ、予約、クリアを行い、`queue.Reserved`を実装して各予約ジョブのリースと完了を管理します。Laravelのワーカはリトライ、タイムアウト、失敗したジョブの記録を処理し、`queue.Lease`の期間に対して`queue.Heartbeat`ごとにアクティブな予約を更新するので、ドライバはジョブの保存と予約だけを管理します。

Laravelの[HTTPクライアント](http-client.md)を使った、Cloudflare QueuesのHTTP pull API向けのドライバの例です。

```go
// cloudflare/driver.go
package cloudflare

import (
	"context"
	"fmt"
	"time"

	"go.laravel.com/httpclient"
	"go.laravel.com/queue"
)

type Driver struct {
	accountID string
	token     string
	http      *httpclient.Client
}

func New(accountID, token string) *Driver {
	return &Driver{accountID: accountID, token: token, http: httpclient.New(httpclient.Options{})}
}

func (d *Driver) queueAPI(queue string) *httpclient.Client {
	endpoint := fmt.Sprintf(
		"https://api.cloudflare.com/client/v4/accounts/%s/queues/%s",
		d.accountID,
		queue,
	)

	return d.http.
		BaseURL(endpoint).
		Token(d.token).
		AcceptJSON().
		EnsureSuccessful()
}

type pullResult struct {
	Result struct {
		Messages []struct {
			Body     string `json:"body"`
			Attempts int    `json:"attempts"`
			LeaseID  string `json:"lease_id"`
		} `json:"messages"`
	} `json:"result"`
}

type ackResult struct {
	Result struct {
		AckCount   int `json:"ackCount"`
		RetryCount int `json:"retryCount"`
	} `json:"result"`
}

func (d *Driver) Push(ctx context.Context, queue string, payload []byte, delay time.Duration) error {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{
			"body":          string(payload),
			"content_type":  "text",
			"delay_seconds": int(delay.Seconds()),
		}).
		Post(ctx, "/messages")

	return err
}

func (d *Driver) Reserve(ctx context.Context, queues []string) (queue.Reserved, error) {
	for _, name := range queues {
		res, err := d.queueAPI(name).
			JSON(map[string]any{
				"batch_size":            1,
				"visibility_timeout_ms": queue.Lease.Milliseconds(),
			}).
			Post(ctx, "/messages/pull")
		if err != nil {
			return nil, err
		}

		pulled, err := res.JSON[pullResult]()
		if err != nil {
			return nil, err
		}

		if len(pulled.Result.Messages) > 0 {
			message := pulled.Result.Messages[0]

			return &Job{
				driver:   d,
				queue:    name,
				payload:  []byte(message.Body),
				attempts: message.Attempts,
				leaseID:  message.LeaseID,
			}, nil
		}
	}

	return nil, nil
}

func (d *Driver) Clear(ctx context.Context, queue string) (int64, error) {
	_, err := d.queueAPI(queue).
		JSON(map[string]any{"delete_messages_permanently": true}).
		Post(ctx, "/purge")

	return 0, err
}

type Job struct {
	driver   *Driver
	queue    string
	payload  []byte
	attempts int
	leaseID  string
}

func (j *Job) Queue() string   { return j.queue }
func (j *Job) Payload() []byte { return j.payload }
func (j *Job) Attempts() int   { return j.attempts }

func (j *Job) Renew(ctx context.Context) (bool, error) {
	// Cloudflare Queuesはリースごとに更新するのではなく、pull時に可視性ウィンドウを設定します
	return true, nil
}

func (j *Job) Delete(ctx context.Context) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"acks": []map[string]any{{"lease_id": j.leaseID}},
	})

	return acked.Result.AckCount > 0, err
}

func (j *Job) Release(ctx context.Context, delay time.Duration) (bool, error) {
	acked, err := j.ack(ctx, map[string]any{
		"retries": []map[string]any{{
			"lease_id":      j.leaseID,
			"delay_seconds": int(delay.Seconds()),
		}},
	})

	return acked.Result.RetryCount > 0, err
}

func (j *Job) ack(ctx context.Context, body map[string]any) (ackResult, error) {
	res, err := j.driver.queueAPI(j.queue).JSON(body).Post(ctx, "/messages/ack")
	if err != nil {
		return ackResult{}, err
	}

	return res.JSON[ackResult]()
}
```

予約が失効して別のワーカがジョブを取得した場合、`Renew`、`Delete`、`Release`からfalseを返します。これは現在のワーカにそのジョブを触るのをやめるよう伝えます。バックエンドが失敗したジョブを自分で記録する場合は、バッチプッシュ用に`queue.BulkPusher`を、`queue.Sizes`を報告するために`queue.Sizer`を、予約されたジョブに`queue.Failer`を実装することもできます。

オプションの`Register`関数（`bootstrap/app.go`内、またはパッケージの`Register`メソッド）で、独自のドライバを使う接続を追加します。ドライバが期待する設定は`app.Env()`から読み込みます。

```go
// bootstrap/app.go
Register: func(app *laravel.Registrar) error {
	app.QueueConnection("cloudflare", queue.Connection{
		Driver: cloudflare.New(
			app.Env().String("CLOUDFLARE_ACCOUNT_ID"),
			app.Env().String("CLOUDFLARE_API_TOKEN"),
		),
		Queue: "emails-queue-id",
	})

	return nil
},
```

`QUEUE_CONNECTION=cloudflare`と設定すると、それが既定の接続になります。パッケージはアプリケーションの`Options.Jobs`と並べて、`Registrar.Jobs`で自身のジョブ型を列挙します。

ドライバがワーカの依存する契約を守っているかを確認するには、ドライバのテストで実際のバックエンドに対して`queuetest.TestDriver`を実行します。

```go
func TestTheDriverKeepsTheContract(t *testing.T) {
	driver := cloudflare.New(
		os.Getenv("CLOUDFLARE_ACCOUNT_ID"),
		os.Getenv("CLOUDFLARE_API_TOKEN"),
	)

	queuetest.TestDriver(t, driver)
}
```

> [!NOTE]
> Laravelは各接続のドライバの値を、アプリケーションの存続期間にわたってすべてのディスパッチとすべてのワーカゴルーチンで共有するので、そのメソッドは並行使用に対して安全でなければなりません。TCPプロトコル上に構築されたドライバは接続プールまたは再接続するクライアントを保持すべきで、HTTPクライアント上に構築されたドライバは、例のように`httpclient.New`のクライアントを1つ保持すべきです。これはリクエストを跨いで接続を再利用します。

<a name="testing"></a>
## テスト

ジョブをディスパッチするコードをテストするとき、典型的には、実行せずに正しいジョブがキューに入ったことを確認し、その後ジョブのロジックを個別にテストしたいでしょう。

テストでは、ジョブ、チェーン、バッチ、キューに入った通知が別の接続を指定していても、Laravelは既定ですべてのジョブを`sync`接続にルーティングします。キューをフェイクしない限り、ディスパッチされたジョブは即座に実行されます。[実際のキューに対してテスト](#testing-the-worker)するには、`laraveltest.Queue`でテストにキュー接続を与えます。

<a name="faking-the-queue"></a>
### キューのフェイク

テストのクライアントで`queuetest.New`を呼び出して、ディスパッチされたジョブをプッシュも実行もせずに横取りし、返されたフェイクに対してアサートします。

```go
package feature_test

import (
	"net/url"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/queuetest"

	"app/jobs"
	"app/models"
	"app/tests"
)

func TestUploadingAPodcastQueuesItForProcessing(t *testing.T) {
	client := tests.New(t)
	queued := queuetest.New(client)

	client.Post("/podcasts", url.Values{"title": {"Episode 1"}}).AssertRedirect("/podcasts")

	podcast, err := model.Query[models.Podcast]().WhereEq("title", "Episode 1").First(client.Context())
	if err != nil {
		t.Fatal(err)
	}

	queued.AssertPushed[jobs.ProcessPodcast]()
	queued.AssertPushedTimes[jobs.ProcessPodcast](1)

	queued.AssertPushed(func(job queuetest.Job[jobs.ProcessPodcast]) bool {
		return job.Job.PodcastID == podcast.ID && job.Delay == 0
	})
}
```

マッチ関数は`queuetest.Job`を受け取り、これはジョブを`Job`に保持し、その`ID`、`Connection`、`Queue`、`Delay`も持っています。`Connection`はディスパッチ時に要求された接続を反映し、`Delay`は`time.Duration`なので直接比較できます（`job.Delay == 10*time.Minute`）。同じ任意のマッチ関数を受け取る`AssertNotPushed[T]()`と`AssertNothingPushed()`でもアサートできます。また、`Pushed[T]()`はある型の記録されたジョブを返します。

このフェイクはデータベーストランザクションを尊重し、コミット後にのみジョブを記録します。アプリケーションのキャッシュでロックを取得せずに[一意のジョブ](#unique-jobs)も追跡し、キューと同じように各ジョブを保存して読み戻すので、キューが保存できないジョブはテストを即座に失敗させます。

特定のジョブ型だけをフェイクしたり、特定のジョブ以外をすべてフェイクしたりするには、各型の値とともに`queuetest.Only`または`queuetest.Except`を渡します。フェイクしないジョブは通常どおりディスパッチされます。

```go
queued := queuetest.New(client, queuetest.Only(jobs.ProcessPodcast{}))
queued := queuetest.New(client, queuetest.Except(jobs.SendInvoice{}))
```

<a name="testing-a-job"></a>
### ジョブのテスト

ジョブの`Handle`メソッドを直接テストするには、`client.Attempt`で1回の試行を実行し、結果にアサートします。たとえば、このテストは[`ProcessPodcast`ジョブ](#releasing-deleting-and-failing)がアップロードが完了していないときに自分自身をリリースすることを確認します。

```go
func TestUploadingPodcastsAreReleased(t *testing.T) {
	client := tests.New(t)

	podcast := models.Podcast{Title: "Episode 1"}
	if err := model.Create(client.Context(), &podcast); err != nil {
		t.Fatal(err)
	}

	client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
		AssertReleasedAfter(30 * time.Second)
}
```

ジョブはワーカ上と同じように[ミドルウェア](#job-middleware)を通って実行され、テストアプリケーションの[サービス](#services-in-jobs)に到達します。誰にも請求せずに請求書に課金するジョブをテストするには、[依存関係の置き換え](testing.md#replacing-dependencies)で示すように、請求クライアントをフェイクのプロバイダと通信するものに置き換えます。

```go
client := tests.New(t)
services.From(client.Context()).Billing = fakeBilling

client.Attempt(jobs.ChargeInvoice{InvoiceID: 42}).AssertSucceeded()
```

`queuetest.Number(3)`を渡すと、`Number()`に対して特定のリトライ回数をシミュレートできます。利用可能な結果のアサーションには`AssertSucceeded`、`AssertReleased`、`AssertReleasedAfter`、`AssertDeleted`、`AssertFailed`、および`errors.Is`でエラーをチェックする`AssertFailedWith(target)`があります。テストの試行はリトライも`Failed`の呼び出しもせずに1回だけ実行されます。

<a name="testing-chains"></a>
### チェーンのテスト

[キューのフェイク](#faking-the-queue)は各チェーンをその最初のジョブと一緒に記録します。チェーンの順序を確認するには、最初のジョブの型と各チェーンジョブの型の値とともに`AssertChained`を使います。

```go
queued := queuetest.New(client)

client.Post("/orders/42/ship", nil).AssertRedirect("/orders/42")

queued.AssertChained[jobs.ShipOrder](jobs.RecordShipment{}, jobs.UpdateInventory{})
```

チェーン内の後続ジョブのペイロードを調べるには、`AssertPushed`内で記録されたジョブの`Chain`を読み込みます。

```go
queued.AssertPushed(func(job queuetest.Job[jobs.ShipOrder]) bool {
	if len(job.Chain) == 0 {
		return false
	}

	next, ok := job.Chain[0].(jobs.RecordShipment)

	return ok && next.OrderID == 42
})
```

`AssertPushedWithoutChain[T]()`は、ジョブがその後ろにチェーンを伴わずに単独でディスパッチされたことを確認します。

[チェーンを動的に変更する](#adding-jobs-to-the-chain)ジョブをテストするには、[`client.Attempt`](#testing-a-job)で実行し、追加された各ジョブの型の値とともに実行される順番で`AssertChained`を呼び出します。結果の`Chained`フィールドは追加されたジョブ自体を保持するので、そのフィールドを確認できます。

```go
client.Attempt(jobs.ProcessPodcast{PodcastID: podcast.ID}).
	AssertSucceeded().
	AssertChained(jobs.TranscribePodcast{}, jobs.NotifyHosts{}, jobs.UpdatePodcastFeed{})
```

<a name="testing-batches"></a>
### バッチのテスト

[キューのフェイク](#faking-the-queue)は、バッチテーブルに書き込んだりそのジョブを実行したりせずに、ディスパッチされたバッチを横取りします。ディスパッチされたバッチには`AssertBatched`でアサートします。

```go
queued := queuetest.New(client)

client.Post("/imports/7/start", nil)

queued.AssertBatched(func(batch queue.Batched) bool {
	if batch.Name != "Import CSV" || len(batch.Jobs) != 3 {
		return false
	}

	first, ok := batch.Jobs[0].(jobs.ImportCsv)

	return ok && first.From == 1 && first.To == 100
})
```

マッチ関数の中では、バッチの`Then`、`Catch`、`Finally`コールバックと`AllowFailures`も調べられます。ディスパッチされたバッチの数を確認するには`queued.AssertBatchCount(n)`を、バッチがなかったことを確認するには`queued.AssertNothingBatched()`を呼び出します。

`batch.Jobs`にインデックスでアクセスしたりチェーンを手で展開したりせずにバッチ内のジョブにアサートしたい場合は、`AssertBatchedJob`または`AssertBatchedJobTimes`を使います。これらのアサーションはすべてのディスパッチされたバッチを検索し、バッチ内のチェーンを平坦化します。

```go
queued.AssertBatchedJob[jobs.ImportCsv]()
queued.AssertBatchedJobTimes[jobs.ImportCsv](3)

queued.AssertBatchedJob(func(job jobs.ImportCsv) bool {
	return job.From == 1 && job.To == 100
})
```

ある型のすべてのバッチジョブをディスパッチ順に取得するには、`BatchedJobs[T]()`も呼び出せます。

フェイクはバッチコールバックを実行しないので、コールバックは`client.Context()`でそのメソッドを直接呼び出してテストできます。メソッドが受け取る場合は`*queue.Batch`を構築します。

```go
batch := &queue.Batch{TotalJobs: 3}

if err := (jobs.ImportFinished{ImportID: 7}).Finally(client.Context(), batch); err != nil {
	t.Fatal(err)
}
```

バッチにジョブを追加したりバッチをキャンセルしたりするジョブをテストするには、`client.Attempt`に`queuetest.InBatch()`を渡し、結果の`AddedToBatch`を読むか`AssertBatchCancelled()`を呼び出します。たとえば、このテストは[`SplitImport`](#adding-jobs-and-cancelling-batches)が300行のインポートに対して3つのジョブを追加することと、`ImportCsv`がインポートが削除されたときにバッチをキャンセルすることを確認します。

```go
// インポート7には300行ある

result := client.Attempt(jobs.SplitImport{ImportID: 7}, queuetest.InBatch()).AssertSucceeded()

if len(result.AddedToBatch) != 3 {
	t.Fatalf("SplitImport added %d jobs, want 3", len(result.AddedToBatch))
}

client.Attempt(jobs.ImportCsv{ImportID: 404, From: 1, To: 100}, queuetest.InBatch()).
	AssertBatchCancelled()
```

<a name="testing-the-worker"></a>
### ワーカのテスト

ジョブをエンドツーエンドでテストするには、テストデータベースでマイグレーションを実行し、`laraveltest.Queue`でジョブを`database`接続に送ります。ジョブはディスパッチ時に実行されるのではなく`jobs`テーブルで待機し、テストがワーカを実行するまで待ちます。

```go
func TestQueuedPodcastsAreProcessed(t *testing.T) {
	client := tests.New(t, laraveltest.Queue("database"))

	if _, err := queue.Dispatch(client.Context(), jobs.ProcessPodcast{PodcastID: 42}); err != nil {
		t.Fatal(err)
	}

	client.Command("queue:work --stop-when-empty").AssertSuccessful()
	client.AssertDatabaseCount("jobs", 0)
}
```
