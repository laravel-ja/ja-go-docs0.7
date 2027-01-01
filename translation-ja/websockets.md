# WebSockets

- [イントロダクション](#introduction)
    - [Pusherプロトコル](#the-pusher-protocol)
- [設定](#configuration)
    - [アプリケーション認証情報](#application-credentials)
    - [サーバアドレス](#server-address)
    - [TLS](#tls)
    - [オリジンの許可](#allowed-origins)
    - [接続タイムアウトと制限](#connection-timeouts-and-limits)
    - [クライアントイベント](#client-events)
    - [レート制限](#rate-limiting)
    - [複数アプリケーションへの対応](#serving-multiple-applications)
- [サーバの実行](#running-the-server)
    - [デバッグ](#debugging)
    - [ミドルウェア](#middleware)
- [本番環境](#production)

<a name="introduction"></a>
## イントロダクション

Laravelには、ローカルのWebSocketサーバであるReverbが同梱されているため、外部サービスを実行しなくても、お使いのマシンで[ブロードキャスト](broadcasting.md)とLaravel Echoによるリアルタイム機能を開発できます。

例えば、注文追跡ページを構築している間、アプリケーションと一緒にReverbを起動し、ハンドラから`OrderShipped`イベントをディスパッチすれば、更新がローカルのWebSocket接続を経由してブラウザに届く様子を確認できます。

このサーバはローカル開発用です。本番環境にデプロイする際は、[Laravel Cloud](https://laravel.com/cloud)のマネージドReverbに認証情報を切り替えてください。イベントのブロードキャスト、プライベートチャンネルとプレゼンスチャンネルの認可、Echoを使ったブラウザからのサブスクライブ方法については、[ブロードキャストガイド](broadcasting.md)を参照してください。

<a name="the-pusher-protocol"></a>
### Pusherプロトコル

Reverbは、生のWebSocketワイヤフォーマットではなくPusherプロトコルを実装しています。そのため、メッセージフレーミング、再接続の処理、チャンネルルーティングを自分で構築する必要はありません。Laravel Echo、`pusher-js`、その他Pusher互換のクライアントライブラリは、カスタムアダプタなしでReverbに接続でき、環境変数を更新するだけで、ローカルの`reverb:start`から[Laravel Cloud](https://laravel.com/cloud)のマネージドReverbへ移行できます。

個々のソケット間で直接メッセージをやり取りするのではなく、このプロトコルは名前付きチャンネルとクライアントイベントを中心に接続を整理します。

- **パブリックチャンネル**は、接続中のどのクライアントでも認可なしにサブスクライブでき、デプロイ通知やライブスコアといったブロードキャストイベントを受信できます。
- **プライベートチャンネル**（`private-*`）は、注文ステータスの変更などユーザー固有の更新を、認可されたサブスクライバに限定します。Laravelでは、`routes/channels.go`で`true`または`false`を返す単一のコールバックにより、[プライベートチャンネルを認可](broadcasting.md#authorizing-subscriptions)します。
- **プレゼンスチャンネル**（`presence-*`）は、プライベートチャンネルを基に、現在サブスクライブしているユーザーを追跡します。Reverbは新しいサブスクライバに現在のメンバーリストを送信し、メンバーの参加や離脱を他のサブスクライバに通知します。`routes/channels.go`でメンバーの詳細を持つ`*broadcast.Member`を返して[プレゼンスチャンネルを認可](broadcasting.md#authorizing-subscriptions)し、オンラインのユーザーはEchoの[`useEchoPresence`](broadcasting.md#public-and-presence-channels)フックで追跡します。
- **キャッシュチャンネル**（`cache-*`、`private-cache-*`、`presence-cache-*`）は、そのチャンネルに公開された最新のイベントを記憶し、新しいクライアントがサブスクライブするとすぐに再生します。
- **クライアントイベント**（`client-*`）は、サブスクライブ中のブラウザが、入力中インジケーターなどのメッセージを、アプリケーションへHTTPリクエストを送信せずにReverbを直接経由してプライベートチャンネルまたはプレゼンスチャンネルの他のサブスクライバへ送信できるようにします。送受信にはEchoの[`whisper`](broadcasting.md#client-events)ヘルパを使用します。

Reverbは、データベースやセッションへのアクセスを必要としません。ブラウザがプライベートチャンネルまたはプレゼンスチャンネルをサブスクライブすると、Echoは`POST /broadcasting/auth`でアプリケーションに問い合わせ、Laravelは`REVERB_APP_SECRET`で認可に署名するため、Reverbはそれを直接検証できます。アプリケーションも同じシークレットを使って、ブロードキャストイベントをReverbへ公開するHTTPリクエストに署名します。

<a name="configuration"></a>
## 設定

Reverbは、サーバアドレスとアプリケーション設定を`.env`ファイルの環境変数から読み取ります。ほとんどのローカル環境では、アプリケーション認証情報だけを設定すればよく、その他はデフォルトのままでかまいません。

<a name="application-credentials"></a>
### アプリケーション認証情報

ブラウザやアプリケーションがReverbと通信できるようになるには、双方が同じアプリケーション認証情報を持っている必要があり、これを使ってWebSocket接続と署名付きブロードキャストリクエストを検証します。`.env`ファイルに`REVERB_APP_ID`、`REVERB_APP_KEY`、`REVERB_APP_SECRET`を追加してください。

```ini
REVERB_APP_ID=my-app-id
REVERB_APP_KEY=my-app-key
REVERB_APP_SECRET=my-app-secret
```

`reverb:start`は、`reverb`[ブロードキャスト接続](broadcasting.md#configuration)が使用するのと同じ3つの変数を読み取るため、認証情報を重複させることなく、アプリケーションとローカルのReverbサーバの設定が一致した状態を保てます。サーバを起動する前に3つの値をすべて設定してください。設定しない場合、`reverb:start`はエラーで終了します。

`REVERB_APP_SECRET`はサーバに保持してください。ブラウザに必要なのは`REVERB_APP_KEY`だけで、`.env`ファイルはこれを`VITE_REVERB_APP_KEY`としてViteに公開します。`BROADCAST_CONNECTION=reverb`の有効化とブラウザでのEchoの設定については、[ブロードキャストガイド](broadcasting.md#installing-echo)を参照してください。

<a name="server-address"></a>
### サーバアドレス

デフォルトでは、Reverbは`0.0.0.0`とポート`8080`で待ち受けるため、すべてのネットワークインターフェイスで接続を受け付けます。マシン上でポート`8080`がすでに使われている場合や、ループバックにのみバインドしたい場合は、`.env`ファイルで`REVERB_SERVER_HOST`と`REVERB_SERVER_PORT`を設定してください。

`REVERB_SERVER_HOST`と`REVERB_SERVER_PORT`は、`REVERB_HOST`と`REVERB_PORT`とは別のものとして扱ってください。`REVERB_SERVER_HOST`と`REVERB_SERVER_PORT`は`reverb:start`にバインド先のアドレスを指示し、`REVERB_HOST`と`REVERB_PORT`はアプリケーションとブラウザに接続先を指示します。例えば、Reverbは`0.0.0.0:8080`で待ち受けつつ、アプリケーションとブラウザは`localhost:8080`に接続する場合があります。

```ini
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080

REVERB_HOST=localhost
REVERB_PORT=8080
```

ローカル環境の構成上必要であれば、`.env`で2つのオプションのサーバ設定も行えます。

| 変数 | デフォルト | 目的 |
| --- | --- | --- |
| `REVERB_SERVER_PATH` | 空 | リバースプロキシがサブパスをReverbへ転送する場合などに、`/reverb`のようなパスをすべてのReverbルートの先頭に付けます。 |
| `REVERB_MAX_REQUEST_SIZE` | `10000` | Reverbが受け付けるHTTP APIリクエストボディの最大サイズをバイト単位で設定します。それより大きなリクエストには`413`レスポンスを返します。 |

<a name="tls"></a>
### TLS

ローカルアプリケーションがHTTPSでページを配信している場合、ブラウザはそのページからの安全でない`ws://`接続をブロックします。`.env`ファイルで`REVERB_SERVER_TLS_CERT`をPEM証明書ファイルに設定すると、`reverb:start`に`wss://`と`https://`を直接提供させられます。

アプリケーションの`reverb`ブロードキャスタはオペレーティングシステムの証明書ストアを信頼するため、ローカルで信頼された認証局が署名した証明書は、ブラウザとアプリケーションの両方で動作します。例えば、[mkcert](https://github.com/FiloSottile/mkcert)を使ってローカルの認証局をインストールし、アプリケーションのルートディレクトリに`localhost`証明書を生成できます。

```shell
mkcert -install
mkcert localhost
```

`mkcert localhost`は`localhost.pem`と`localhost-key.pem`を作成します。`.env`で`REVERB_SERVER_TLS_CERT`と`REVERB_SERVER_TLS_KEY`をこれらのファイルに設定し、`REVERB_HOST`を証明書が対象とするホスト名に設定し、`REVERB_SCHEME`を`https`に設定してください。

```ini
REVERB_SERVER_TLS_CERT=localhost.pem
REVERB_SERVER_TLS_KEY=localhost-key.pem

REVERB_HOST=localhost
REVERB_SCHEME=https
```

`REVERB_SCHEME=https`を設定すると、Echoは`wss://`で接続し、アプリケーションは`https://`でブロードキャストを公開します。`REVERB_SERVER_TLS_CERT`が設定されている場合、`reverb:start`はそのポートでTLS接続のみを受け付け、起動時に`Reverb running at wss://...`と出力します。

相対パスはアプリケーションのベースパスを基準に解決されます。また、証明書ファイルにはサーバの証明書に続けて中間証明書を含められます。`REVERB_SERVER_TLS_KEY`が必要になるのは、秘密鍵が別ファイルにある場合だけです。`REVERB_SERVER_TLS_KEY`が未設定の場合、`reverb:start`は証明書ファイルから鍵を読み取ります。証明書ファイルに鍵が含まれていない場合、`reverb:start`は`REVERB_SERVER_TLS_KEY`を設定するよう指示するエラーで終了します。

<a name="allowed-origins"></a>
### オリジンの許可

デフォルトでは、Reverbは任意のオリジン（`*`）からのWebSocket接続を受け付けます。ローカルでの開発時に、より厳しいオリジンルールを同じように適用したい場合は、`REVERB_APP_ALLOWED_ORIGINS`にホスト名のカンマ区切りリストを設定してください。

```ini
REVERB_APP_ALLOWED_ORIGINS=localhost,*.myapp.test
```

Reverbは各エントリをブラウザの`Origin`ヘッダのホスト名と照合するため、スキームやポートを含む完全なURLではなくホスト名を列挙してください。`*`ワイルドカードはホスト名内の任意の文字列に一致します。例えば、`*.myapp.test`は`http://app.myapp.test:5173`を許可し、`https://myapp.test`と`Origin`ヘッダのない接続はどちらも拒否します。

<a name="connection-timeouts-and-limits"></a>
### 接続タイムアウトと制限

Reverbは、アイドル状態の接続が生きているかを確認し、アプリケーションごとにメッセージサイズとサブスクリプションを制限します。デフォルト値はほとんどのローカル開発に適しており、`.env`でいずれも上書きできます。

| 変数 | デフォルト | 目的 |
| --- | --- | --- |
| `REVERB_APP_PING_INTERVAL` | `60` | Reverbが接続にpingを送るまで、接続が沈黙していられる秒数。接続がさらに同じ時間沈黙した場合、Reverbはその接続を閉じます。 |
| `REVERB_APP_ACTIVITY_TIMEOUT` | `30` | ブラウザがReverbから何も受信せずにpingを送るまで待機する秒数。 |
| `REVERB_APP_MAX_MESSAGE_SIZE` | `10000` | ブラウザが送信できるWebSocketメッセージの最大サイズ（バイト）。 |
| `REVERB_APP_MAX_CONNECTIONS` | 制限なし | アプリケーションで同時に開けるWebSocket接続の最大数。 |
| `REVERB_APP_MAX_CHANNELS_PER_CONNECTION` | `1000` | 1つのブラウザ接続が同時にサブスクライブできるチャンネルの最大数。 |

<a name="client-events"></a>
### クライアントイベント

ブラウザがEchoの`whisper`メソッドで入力中インジケーターなどの[クライアントイベント](broadcasting.md#client-events)を送信すると、Reverbはそれらの`client-`イベントをチャンネル上の他のサブスクライバへ直接中継します。`REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM`変数は、どの接続からの送信を許可するかを制御します。

- `members`（デフォルト）: チャンネルをサブスクライブしている接続だけに、クライアントイベントの送信を許可します。プレゼンスチャンネルでは、Reverbが送信者のプレゼンス`user_id`を付加するため、ブラウザは別のメンバーになりすませません。
- `all`: チャンネルをサブスクライブしていない場合でも、開いている任意の接続からクライアントイベントを送信できるようにします。
- `none`: クライアントイベントを無効にし、送信された各イベントにエラーで応答します。

例えば、ローカルアプリケーションでクライアントイベントを無効にするには、`.env`でこの変数を`none`に設定します。

```ini
REVERB_APP_ACCEPT_CLIENT_EVENTS_FROM=none
```

<a name="rate-limiting"></a>
### レート制限

Reverbは、各ブラウザ接続が一定の時間枠内に送信できるメッセージ数を制限できます。レート制限はデフォルトで無効で、スロットリングされた接続をフロントエンドがどう扱うかをテストする際に`.env`で有効にできます。

```ini
REVERB_APP_RATE_LIMITING_ENABLED=true
REVERB_APP_RATE_LIMIT_MAX_ATTEMPTS=60
REVERB_APP_RATE_LIMIT_DECAY_SECONDS=60
REVERB_APP_RATE_LIMIT_TERMINATE=false
```

各時間枠は接続が最初のメッセージを送信したときに始まり、`REVERB_APP_RATE_LIMIT_DECAY_SECONDS`秒（デフォルト`60`）続きます。時間枠内で、接続は最大`REVERB_APP_RATE_LIMIT_MAX_ATTEMPTS`件のメッセージ（デフォルト`60`）を送信できます。接続が制限を超えると、Reverbはレート制限エラーで応答し、デフォルトでは接続を開いたままにします。代わりに接続を閉じるには、`REVERB_APP_RATE_LIMIT_TERMINATE=true`を設定してください。

<a name="serving-multiple-applications"></a>
### 複数アプリケーションへの対応

環境変数で設定できるのは1つのアプリケーションですが、ほとんどのプロジェクトはこれで足ります。マシン上で2つのアプリケーション（例えばストアフロントと管理ダッシュボード）を並行して開発する場合、2つ目のアプリケーションを[設定ガイド](configuration.md#changing-laravels-configuration)で説明しているように`bootstrap/app.go`の`Configure`関数に登録すれば、1つのローカルReverbサーバで両方を提供できます。

`configure`が実行される時点で、`cfg.Reverb`にはすでに`.env`から読み込んだプライマリアプリケーションが入っています。追加の各`config.ReverbApp`を`config.NewReverbApp`で構築し、必要なフィールドを調整してから、`cfg.Reverb.Apps`に追加してください。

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
	admin := config.NewReverbApp(
		env.Require("ADMIN_REVERB_APP_ID"),
		env.Require("ADMIN_REVERB_APP_KEY"),
		env.Require("ADMIN_REVERB_APP_SECRET"),
	)
	admin.AllowedOrigins = []string{"admin.myapp.test"}
	admin.ClientEvents = config.ClientEventsFromNone

	cfg.Reverb.Apps = append(cfg.Reverb.Apps, admin)
}
```

<a name="running-the-server"></a>
## サーバの実行

`.env`に認証情報を設定したら、`reverb:start`コマンドを使ってローカルのReverbサーバを起動します。

```shell
laravel reverb:start
```

Reverbはデフォルトで`0.0.0.0:8080`で待ち受け、準備ができたらWebSocketのURLを出力します。サーバを停止するにはCtrl+Cを押してください。Reverbは終了する前に開いている接続を閉じます。

`.env`を変更せずに、1回の実行だけ別のホストやポートを使いたい場合は、`--host`または`--port`を渡します。

```shell
laravel reverb:start --host=127.0.0.1 --port=9000
```

Reverbをパスプレフィックスの下で提供する構成の場合は、`--path`を渡してその実行だけ`REVERB_SERVER_PATH`を上書きします。

```shell
laravel reverb:start --path=/reverb
```

Laravelはデフォルトでキューを通じてブロードキャストイベントを配信するため、`laravel reverb:start`と並行して、別のターミナルでWebサーバと[キューワーカ](queues.md#running-the-worker)を実行してください。[`laravel dev`](development.md#running-your-application-locally)を実行すると、Webサーバ、キューワーカ、Viteが一緒に起動します。

<a name="debugging"></a>
### デバッグ

デフォルトでは、Reverbは起動時のアドレスだけを出力します。見逃したイベントや失敗したサブスクリプションを調査する場合は、`--debug`を渡してサーバのライブな動きを確認してください。

```shell
laravel reverb:start --debug
```

`--debug`を有効にすると、Reverbは接続の開始と終了、チャンネルのサブスクリプションとサブスクリプション解除、whisper、受信者数付きの公開イベント、プロトコルエラーを出力します。

<a name="middleware"></a>
### ミドルウェア

`reverb:start`は独自のHTTPサーバを実行するため、アプリケーションの[ミドルウェア](middleware.md)は自動的にReverbの前では実行されません。Reverbの前にミドルウェアを実行するには、`bootstrap/app.go`で`m.Reverb`に登録します。`m.Global`と同じミドルウェアを受け付けるので、アプリケーションとReverbの間でミドルウェアを共有できます。

例えば、シークレットヘッダを付加するリバースプロキシの背後でReverbを実行している場合、プロキシを経由しないリクエストを拒否できます。

```go
import (
	"net/http"
	"os"

	"go.laravel.com/web"
)

func ensureProxied(r *web.Request, next web.Next) *web.Response {
	secret := os.Getenv("PROXY_SECRET")

	if secret == "" || r.Header.Get("X-Proxy-Secret") != secret {
		return web.Abort(http.StatusForbidden)
	}

	return next(r)
}
```

次に、`bootstrap/app.go`の`Middleware`コールバックにミドルウェアを登録します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	// …
	m.Reverb.Append(web.MiddlewareFunc(ensureProxied))
},
```

Reverbはこのミドルウェアを、WebSocketのアップグレード（`/app/{key}`）、パブリッシュAPI（`/apps`）、`/up`ヘルスチェックを含むすべての受信リクエストで実行します。実行されるのはWebSocket接続が開いたときの1回で、メッセージごとではありません。`/up`のような特定のエンドポイントでチェックをスキップしたい場合は、`r.URL.Path`を調べてください。`next`を呼び出す前にレスポンスを返すと、接続をアップグレードせずに通常のHTTPレスポンスを送信します。

アプリケーションのグローバル、`web`、`api`ミドルウェアはここでは実行されないため、Reverbのミドルウェアにはセッションやサインイン済みのユーザーがありません。それでも`config.From(r)`を読み取り、アプリケーションの[サービス](services.md)にアクセスできます。`web.Abort(403)`を返すと、そのステータスコードと空のボディを送信します。Laravelは引き続きサーバエラーとパニックを[レポートフック](errors.md#reporting-errors)へ報告します。

<a name="production"></a>
## 本番環境

`reverb:start`サーバはローカル開発用です。単一プロセスで動作し、すべての接続とチャンネルの状態をメモリ内に保持するため、複数のサーバにまたがってスケールできません。

本番環境では、[Laravel Cloud](https://laravel.com/cloud)のマネージドReverbを使用してください。TLSとスケーリングはLaravel Cloudが対応します。本番環境の`REVERB_APP_ID`、`REVERB_APP_KEY`、`REVERB_APP_SECRET`、`REVERB_HOST`、`REVERB_PORT`、`REVERB_SCHEME`変数をLaravel CloudのReverbクラスタに向けて設定すれば、アプリケーションは`reverb:start`を実行しなくてもそこへ公開できます。
