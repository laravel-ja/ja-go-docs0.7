# デプロイ

- [イントロダクション](#introduction)
- [本番用にビルドする](#building-for-production)
- [サーバに置くもの](#what-goes-on-the-server)
- [環境設定](#environment-configuration)
- [サーバの実行](#running-the-server)
    - [グレースフルな停止](#stopping-gracefully)
    - [ロードバランサの背後](#behind-a-load-balancer)
    - [ヘルスチェック](#health-checks)
    - [接続数の制限](#limiting-connections)
- [マイグレーションの実行](#running-migrations)
- [キューワーカとスケジューラ](#queue-workers-and-the-scheduler)
- [Laravel Cloudへのデプロイ](#deploying-to-laravel-cloud)

<a name="introduction"></a>
## イントロダクション

実際のユーザーにアプリケーションを公開する準備ができたら、本番用にビルドし、本番環境を用意し、サーバ、キューワーカ、スケジューラを動かし続けます。このガイドでは、その各手順を順に説明します。サーバの管理をまったくしたくない場合は、[Laravel Cloud](#deploying-to-laravel-cloud)へ進んでください。Laravel Goアプリケーションをリリースし、スケールさせる最も速い方法です。

<a name="building-for-production"></a>
## 本番用にビルドする

アプリケーションは、マイグレーション、シーダ、[ビュー](views.md)を組み込んだ単一のバイナリにコンパイルされます。先にフロントエンドのアセットをビルドしてから、バイナリをビルドします。

```shell
npm run build
go build -o app .
```

`go build`はバイナリをアプリケーションのディレクトリ内の`app`に書き出します。サーバが開発マシンとは異なるオペレーティングシステムやプロセッサで動作する場合、たとえばMacで作業しながらx86サーバ上のLinuxで動かす場合は、ビルド時に`GOOS`と`GOARCH`を設定してください。

```shell
GOOS=linux GOARCH=amd64 go build -o app .
```

Inertiaの[サーバサイドレンダリング](inertia.md#server-side-rendering)を使用する場合は、代わりに`npm run build:ssr`でビルドし、本番環境で`INERTIA_SSR=true`を設定してください。

<a name="what-goes-on-the-server"></a>
## サーバに置くもの

バイナリにはGoのコード、ビュー、[翻訳](localization.md)が含まれていますが、アプリケーションは実行中にいくつかのディレクトリを読み込みます。これらをサーバ上のバイナリの隣に置いてください。

- `public/`は、`npm run build`が`public/build/`へ書き出すアセットを保持します
- `storage/`は、アップロードやログファイルなど、アプリケーションの書き込み先です
- `bootstrap/ssr/`は、サーバサイドレンダリングを使用する場合に必要です

バイナリは、`public/`と`storage/`を含むアプリケーションのディレクトリから起動してください。プロセスマネージャが別の場所から起動する場合は、[`APP_BASE_PATH`](configuration.md#the-base-path)をアプリケーションのディレクトリに設定してください。

> [!NOTE]
> ローカルの`storage/`ディレクトリは1台のサーバに属しており、多くのホストはデプロイのたびにそれを消去します。本番環境では、代わりにアップロード先を[Laravel Cloud Object Storage](filesystem.md#laravel-cloud-object-storage)や[S3互換ディスク](filesystem.md#s3-compatible-disks)にしてください。

<a name="environment-configuration"></a>
## 環境設定

本番環境には独自の設定が必要で、アプリケーションのディレクトリ内の`.env`ファイルか、ホストの環境変数に設定します。両方が同じ変数を設定している場合、Laravelはホストの値を使用します。最低限、以下を設定してください。

```ini
APP_ENV=production
APP_DEBUG=false
APP_KEY=base64:...
APP_URL=https://example.com
DATABASE_URL=postgres://app:secret@db.internal/example
```

本番では、開発マシンとは別のキーを使用してください。[Laravel Cloud](#deploying-to-laravel-cloud)では、Cloudが各環境に個別のキーを生成します。自前のサーバでは、`./app key:generate --show`でキーを生成してください。アプリケーションが成長すると、[設定ガイド](configuration.md)で、独自の設定を追加してコードの任意の場所から読み取る方法を確認できます。

> [!WARNING]
> 本番環境では、常に`APP_DEBUG`を`false`に設定してください。デバッグモードが有効な場合、サーバエラーのページはエラーのメッセージとパニックのスタックを、アクセスしてきた誰にでも表示します。

<a name="running-the-server"></a>
## サーバの実行

アプリケーションを提供するには、バイナリを引数なしで実行します。

```shell
./app
```

サーバはデフォルトで`127.0.0.1:8000`をリッスンし、自分のマシンからしか到達できません。コンテナ内や、サーバが他のマシンからの接続を受け付ける必要がある場所では、代わりにすべてのインターフェイスでリッスンしてください。

```ini
SERVER_HOST=0.0.0.0
SERVER_PORT=8000
```

サーバは、systemdやコンテナプラットフォームなどのプロセスマネージャの配下で実行し、マシンとともに起動し、停止したら再起動するようにします。新しいバージョンをデプロイするには、バイナリを置き換えてプロセスを再起動します。

<a name="stopping-gracefully"></a>
### グレースフルな停止

プロセスマネージャが`SIGTERM`で古いサーバを停止したとき（またはCtrl+Cを押したとき）、Laravelは新しい接続の受け付けを停止し、処理中のリクエストに完了するための時間を与えます。サーバは最大20秒待機します。この制限を変更するには、`SERVER_SHUTDOWN_TIMEOUT`を、プロセスマネージャがプロセスを強制終了するまでに待つ時間より少し短い秒数に設定し、サーバが先に自発的に終了するようにしてください。

```ini
SERVER_SHUTDOWN_TIMEOUT=30
```

制限時間を使い切った時点でまだ実行中のリクエストがある場合、Laravelはそのリクエストのコンテキストをキャンセルし、`503`で応答します。

サーバの停止中、[イベントストリーム](responses.md#event-streams)は即座に閉じられるため、ブラウザは新しいサーバに再接続します。[ティック](tasks.md#ticks)は新しい実行を開始しなくなり、`RunOnShutdown`が指定されたティックは、処理中のリクエストと[バックグラウンド処理](context.md#background-work)が完了した後に最後に一度だけ実行されます。

<a name="behind-a-load-balancer"></a>
### ロードバランサの背後

ほとんどの本番サーバは、HTTPSを処理するロードバランサの背後に置かれます。`bootstrap/app.go`でLaravelにそのロードバランサを信頼させることで、`r.IP()`が訪問者のアドレスを返し、アプリケーションが生成するURLが`https://`で始まるようになります。

```go
// bootstrap/app.go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.TrustedProxies = []string{"10.0.0.0/8"}
},
```

そのリストに何を入れるかわからない場合は、ミドルウェアガイドの[プロキシの信頼](middleware.md#trusting-proxies)の節で、どのアドレスを列挙すればよいか、また`"*"`で呼び出し元のプロキシを信頼すれば十分な場合について説明しています。

<a name="health-checks"></a>
### ヘルスチェック

ロードバランサやアップタイムモニタは、アプリケーションが稼働しているかを判断する方法を必要とすることがよくあります。アプリケーションは`/up`で応答し、アプリケーションの起動が完了すると`200`を返します。ロードバランサのヘルスチェックはこのURLに向けてください。`/up`が既存のルートの1つと衝突する場合や、ロードバランサが別のパスを期待している場合は、[ルーティングガイド](routing.md#the-health-route)で変更方法を確認できます。

<a name="limiting-connections"></a>
### 接続数の制限

デフォルトでは、Laravelは最大8,192件の同時TCP接続（アイドル状態のkeep-alive接続と開いている[イベントストリーム](responses.md#event-streams)を含む）を受け付けるため、突然のトラフィック急増でサーバのメモリを使い果たすことはありません。サーバがこの上限に達すると、新しい接続は、開いている接続が閉じるまで待機します。遅いクライアントがそれらの接続を占有し続けないよう、Laravelはリクエストヘッダの受信に10秒を超える接続を閉じ、ボディの受信が60秒間止まったリクエストを終了します。

デフォルト値はほとんどのアプリケーションでうまく機能しますが、`SERVER_MAX_CONNECTIONS`環境変数で調整できます。

```ini
SERVER_MAX_CONNECTIONS=2048
```

512 MBのコンテナなどメモリに制約のあるサーバでは上限を下げ、アプリケーションが数千の長時間接続を同時に開いたままにする場合は上限を上げてください。`SERVER_MAX_CONNECTIONS=0`を設定すると、上限を無効にできます。

不安定なモバイルネットワークでの大きなアップロードなど、クライアントがリクエストボディを長い間隔を空けてアップロードする場合は、`SERVER_BODY_TIMEOUT`環境変数（秒）で時間を延ばすことができます。

```ini
SERVER_BODY_TIMEOUT=120
```

`SERVER_BODY_TIMEOUT=0`を設定すると制限がなくなり、ボディの送信を止めたクライアントは、リクエストの[タイムアウト](routing.md#timeouts)が終わらせるまで接続を保持できるようになります。そのタイムアウトはフォームのボディには適用されません。Laravelはルートを照合する前にフォームのボディを読み取るため、サーバの前のプロキシが独自の制限を課していない限り、制限は残しておいてください。

<a name="running-migrations"></a>
## マイグレーションの実行

新しいバージョンがリクエストの処理を開始する前に、各デプロイの一環として[マイグレーション](migrations.md)を実行してください。本番環境では、`migrate`が実行前に確認を求めるため、デプロイスクリプトで`--force`を渡してください。

```shell
./app migrate --force
```

複数のサーバにデプロイする場合は、`migrate`を1台のサーバまたは1つのデプロイステップから実行してください。Laravelはマイグレーション中にデータベースロックを保持するため、2台のサーバが同時に実行しても各マイグレーションは1回だけ実行されます。[Laravel Cloud](#deploying-to-laravel-cloud)では、デプロイコマンドに`./app migrate --force`を記述すると、インスタンスがいくつあっても、Cloudがデプロイごとに1回実行します。

<a name="queue-workers-and-the-scheduler"></a>
## キューワーカとスケジューラ

アプリケーションが[キューに投入されたジョブ](queues.md)をディスパッチする場合は、サーバの隣で、プロセスマネージャの配下に少なくとも1つのキューワーカを実行してください。

```shell
./app queue:work
```

ワーカはビルドされた時点のコードを実行するため、サーバを再起動するのと同じように、デプロイのたびにワーカを再起動してください。バイナリを置き換えた後で`./app queue:restart`を実行します。各ワーカは実行中のジョブを終えて終了し、プロセスマネージャが新しいバイナリで各ワーカを再起動します。詳しくは、キューのガイドの[本番環境でのワーカの実行](queues.md#running-workers-in-production)の節を確認してください。

アプリケーションに[スケジュールされたタスク](scheduling.md)がある場合は、1分ごとにスケジューラを実行するcronエントリを1つ追加してください。

```cron
* * * * * cd /path/to/app && ./app schedule:run >> /dev/null 2>&1
```

スケジュールに[分単位未満のタスク](scheduling.md#sub-minute-tasks)がある場合は、バイナリを置き換えた後で`./app schedule:interrupt`を実行してください。そうすると、それらを繰り返し実行している`schedule:run`が停止し、前のビルドが分の終わりまで実行され続けるのを防げます。

<a name="deploying-to-laravel-cloud"></a>
## Laravel Cloudへのデプロイ

[Laravel Cloud](https://laravel.com/cloud)はLaravelを開発するチームによるフルマネージドプラットフォームで、Laravel Goアプリケーションをリリースしスケールさせる最良の方法です。Gitへプッシュすると、Cloudがアプリケーションをビルドし、マイグレーションを実行し、ダウンタイムなしで新しいバージョンを展開します。

Cloudは、本番環境で正しく構築するのが最も難しい部分を担います。

- トラフィックに追従する[オートスケーリング](https://laravel.com/cloud/docs/compute#autoscaling)と、アプリケーションがアイドル状態のときの[ゼロスケール](https://laravel.com/cloud/docs/compute#scale-to-zero)により、使用した分だけ支払います
- すべてのプルリクエストに対する[プレビュー環境](https://laravel.com/cloud/docs/preview-environments)
- マネージドな[MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql)と[Postgres](https://laravel.com/cloud/docs/resources/databases/postgres)データベース、および[Valkey](https://laravel.com/cloud/docs/resources/caches/valkey)キャッシュ
- 待機中のジョブに応じてワーカがスケールする[マネージドキュー](https://laravel.com/cloud/docs/queues)
- スケジュールされたタスクを実行し、ゼロまでスケールしている場合でもアプリケーションを時刻どおりに起動する組み込みの[スケジューラ](https://laravel.com/cloud/docs/scheduled-tasks)
- アプリケーションのファイル用の[オブジェクトストレージ](https://laravel.com/cloud/docs/resources/object-storage)
- マネージドな[WebSocketサーバ](https://laravel.com/cloud/docs/resources/websockets)
- HTTPS、グローバルな[エッジネットワーク](https://laravel.com/cloud/docs/network)、[ログ](https://laravel.com/cloud/docs/logs)、[メトリクス](https://laravel.com/cloud/docs/metrics/overview)を、設定不要で利用できます

LaravelをCloud向けに設定する必要はありません。アプリケーションがCloud上で起動すると、Cloudから与えられたアドレスとポートをリッスンするため、`SERVER_HOST`や`SERVER_PORT`を設定する必要はなく、[Cloudのプロキシを信頼](middleware.md#trusting-proxies)します。Cloudは各環境に個別の`APP_KEY`も生成します。Cloud環境を作成するときは、そのビルドコマンドにフロントエンドとGoのビルドを、デプロイコマンドにマイグレーションを追加してください。

```shell
# ビルドコマンド
npm ci && npm run build
go build -o app .

# デプロイコマンド
./app migrate --force
```

Cloudはバイナリを実行してアプリケーションを提供します。キューに投入されたジョブには、`QUEUE_CONNECTION=cloud`を設定してCloudの[マネージドキュー](queues.md#laravel-cloud)を使用してください。[ブロードキャスト](broadcasting.md)には、本番環境でローカルの[`reverb:start`](websockets.md)サーバを実行する代わりに、CloudのマネージドReverbを使用してください。

アプリケーションのログ、スケジュールされたコマンドの出力、報告されたサーバエラーは、Cloudの[Logs](https://laravel.com/cloud/docs/logs)ページへ自動的にストリームされます。

Cloudは[スケジュールされたタスク](scheduling.md)も実行するため、cronエントリを管理する必要はありません。Cloudの[スケジュールタスクガイド](https://laravel.com/cloud/docs/scheduled-tasks)に示されるように、環境のAppクラスタで**Scheduler**トグルを有効にすると、Cloudが1分ごとに`schedule:run`を実行します。環境が複数のインスタンスで実行される場合は、1回だけ実行すべきタスクに[`OnOneRunner`](scheduling.md#running-on-one-runner)を指定し、`CACHE_STORE`を`database`などすべてのインスタンスが共有するストアに設定してください。

最初のアプリケーションをデプロイするには、[Laravel Cloudの利用を開始](https://laravel.com/cloud)してください。
