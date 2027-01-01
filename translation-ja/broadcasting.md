# ブロードキャスト

- [イントロダクション](#introduction)
- [設定](#configuration)
- [イベントのブロードキャスト](#broadcasting-events)
    - [チャンネル](#channels)
    - [ペイロード](#the-payload)
    - [カスタムブロードキャスト](#custom-broadcasts)
- [サブスクリプションの認可](#authorizing-subscriptions)
- [ブロードキャストの受け取り](#receiving-broadcasts)
    - [Echoのインストール](#installing-echo)
    - [イベントのリッスン](#listening-for-events)
    - [パブリックチャンネルとプレゼンスチャンネル](#public-and-presence-channels)
    - [クライアントイベント](#client-events)
    - [接続状況](#connection-status)
- [ディスパッチオプション](#dispatch-options)
- [単発ブロードキャスト](#one-off-broadcasts)
- [キューとトランザクション](#delivery-and-transactions)
- [テスト](#testing)


<a name="introduction"></a>
## イントロダクション

多くの現代的なWebアプリケーションでは、WebSocketがリアルタイムに更新されるユーザーインターフェイスを支えています。注文が出荷され、デプロイが完了し、またはチームメイトがルームに参加すると、アプリケーションは[イベント](events.md)をWebSocket接続経由でブラウザにブロードキャストでき、ページがサーバに変更をポーリングする必要がなくなります。

倉庫が荷物を梱包している間、顧客が注文ページを開いたままにしている場面を想像してください。注文が出荷されると、アプリケーションは`OrderShipped`イベントをディスパッチし、そのリスナが追跡番号をメールで送信します。ブロードキャストを使用すると、同じイベントが顧客のブラウザにも届き、ページは更新なしで追跡番号を表示します。

Laravelはブロードキャストイベントを[Reverb](https://reverb.laravel.com)サーバに公開し、そのサーバがユーザーのWebSocket接続を維持します。各イベントは1つ以上の名前付きチャンネルに公開され、各ページは必要なチャンネルをLaravel EchoまたはInertiaの[ライブプロパティ](inertia.md#live-props)を使ってサブスクライブします。誰でもパブリックチャンネルをサブスクライブできます。アプリケーションはプライベートチャンネルとプレゼンスチャンネルへのサブスクリプションを認可します。プレゼンスチャンネルはさらに、他に誰が現在サブスクライブしているかをサブスクライバに伝えます。

<a name="configuration"></a>
## 設定

`BROADCAST_CONNECTION`環境変数は、Laravelがブロードキャストを公開する方法を制御します。

| 接続 | 動作 |
| --- | --- |
| `reverb` | イベントをReverbサーバに公開します。 |
| `log` | 公開せずに、各ブロードキャストのイベント名、チャンネル、ペイロードをログに書き込みます。新しいアプリケーションはローカル開発でこれを使用します。 |
| `discard` | ログを記録せずにすべてのブロードキャストを破棄します。`BROADCAST_CONNECTION`が未設定の場合に選択されます。 |

サブスクリプションに署名できるのはReverbサーバのみであるため、`log`または`discard`では、コールバックが許可していても、Laravelはプライベートチャンネルまたはプレゼンスチャンネルへのすべてのサブスクリプションを`403`で拒否します。ブラウザでプライベートチャンネルを試すには、Reverbをローカルで実行し、`reverb`接続に切り替えてください。

ローカルマシン上のブラウザにイベントをブロードキャストするには、実行中のReverbサーバが必要です。Laravelには`reverb:start`コマンドによるローカルReverbサーバが含まれています。まず、`BROADCAST_CONNECTION`を`reverb`に切り替え、`.env`ファイルで認証情報を選択します。ローカルReverbサーバは`reverb`ブロードキャスト接続と同じ`REVERB_APP_ID`、`REVERB_APP_KEY`、`REVERB_APP_SECRET`変数を読み取るため、次のような値は追加の設定なしでローカル開発にそのまま使えます。

```ini
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=my-app
REVERB_APP_KEY=my-key
REVERB_APP_SECRET=my-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http
```

`REVERB_APP_SECRET`はサーバに保持してください。ブラウザに必要なのはアプリケーションキーのみです。

ローカルReverbサーバは`reverb:start`コマンドで起動します。

```shell
laravel reverb:start
```

ローカルサーバの設定と実行の詳細については、[WebSocketガイド](websockets.md)を参照してください。本番環境では、`reverb:start`を実行するのではなく、Laravel Cloudのマネージド[Reverbサーバ](https://laravel.com/cloud/docs/resources/websockets)を使用してください。

Laravelは[キュー](queues.md)を通じてブロードキャストを配信します。イベントがローカルでブラウザに届くには、アプリケーション、[キューワーカ](queues.md#running-the-worker)、および`laravel reverb:start`がすべて実行されている必要があります。`laravel dev`はアプリケーション、キューワーカ、Viteを起動するため、`laravel dev`と並行して別のターミナルで`laravel reverb:start`を実行してください。`BROADCAST_QUEUE_CONNECTION`と`BROADCAST_QUEUE`を使って専用のキュー接続やキュー名を選択できます。これらはデフォルトでアプリケーションのデフォルトのキュー接続とキューになります。ブロードキャストをワーカを待たずにブラウザに届ける必要がある場合は、[即座に公開](#delivery-and-transactions)できます。

<a name="broadcasting-events"></a>
## イベントのブロードキャスト

任意の[イベント](events.md#defining-events)は、そのチャンネルを返す`BroadcastOn`メソッドを定義することでブロードキャストできます。たとえば、アプリケーションの`events`パッケージにある次の`OrderShipped`イベントは、その注文用のプライベートチャンネルでブロードキャストします。

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"tracking_number"`
	InternalNote   string `json:"-"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}
```

通常どおりイベントをディスパッチします。たとえば、注文を出荷済みとしてマークするハンドラから行います。

```go
package orders

import (
	"go.laravel.com/event"
	"go.laravel.com/web"

	"app/events"
)

func Ship(r *web.Request) *web.Response {
	// 注文を出荷する

	err := event.Dispatch(r, events.OrderShipped{
		OrderID:        42,
		TrackingNumber: "TRACK-123",
		InternalNote:   "Packed by warehouse B",
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

これは`OrderShipped`イベントを、ペイロードに`order_id`と`tracking_number`を含めて`private-orders.42`チャンネルに公開します。イベントに登録された[リスナ](events.md#defining-listeners)は通常どおり実行されます。Laravelはリスナを実行する前にイベントをブロードキャストし、ブロードキャストが失敗してもリスナは停止しないため、Reverbの障害で顧客が追跡メールを受け取れなくなることはありません。`event.Dispatch`はリスナのエラーと結合されたブロードキャストのエラーを引き続き返します。

<a name="channels"></a>
### チャンネル

各チャンネルの可視性を選択するには、`broadcast.Public`、`broadcast.Private`、または`broadcast.Presence`を使用します。いずれも`private-`または`presence-`プレフィックスを含まないチャンネル名を受け取ります。注文自身のチャンネル、その顧客のチャンネル、パブリックの配送ボードなど、複数のチャンネルでブロードキャストするには、それぞれを返します。

```go
type OrderShipped struct {
	OrderID int64 `json:"order_id"`
	UserID  int64 `json:"user_id"`
}

func (e OrderShipped) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{
		broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID)),
		broadcast.Private(fmt.Sprintf("users.%d", e.UserID)),
		broadcast.Public("shipping"),
	}
}
```

ユーザー固有または注文固有の更新にはプライベートチャンネルを使用してください。パブリックチャンネルは誰でもサブスクライブできるためです。チャンネル名の各部分はドットで区切ってください（`orders.42`）。名前には英字、数字、および`_ - = @ , . ;`のみを含められます。

<a name="the-payload"></a>
### ペイロード

LaravelはイベントのJSONエンコードからブロードキャストペイロードを構築するため、イベントの`json`タグがブラウザに届く内容を決定します。タグはフィールド名を変更し、`json:"-"`はフィールドを省略し、エクスポートされていないフィールドは送信されません。

```go
type OrderShipped struct {
	OrderID        int64  `json:"order_id"`
	TrackingNumber string `json:"trackingNumber"`
	Warehouse      string `json:"-"`
	internalNote   string
}
```

この例では、`order_id`と`trackingNumber`がブラウザに送信され、`Warehouse`と`internalNote`は省略されます。

チャンネル上のすべてのサブスクライバは同じペイロードを受け取るため、認可されたすべてのサブスクライバが見ることを許可されているデータのみを含めてください。

<a name="custom-broadcasts"></a>
### カスタムブロードキャスト

イベントのフィールドが適切なペイロードでない場合や、特定の条件でのみブロードキャストしたい場合があります。Laravelはイベント上のいくつかのオプションのメソッドを探します。`BroadcastWith`はペイロードを返し、`BroadcastAs`はイベント名を返し、`BroadcastWhen`は`false`を返してブロードキャストをスキップします。

```go
package events

import (
	"fmt"

	"go.laravel.com/broadcast"
)

type OrderUpdated struct {
	OrderID int64
	Status  string
	Notify  bool
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastWith() any {
	return map[string]any{"id": e.OrderID, "status": e.Status}
}

func (e OrderUpdated) BroadcastAs() string {
	return "order.updated"
}

func (e OrderUpdated) BroadcastWhen() bool {
	return e.Notify
}
```

`BroadcastWith`はJSONオブジェクトとしてエンコードされる値を返す必要があります。`BroadcastWhen`が`false`を返す場合、または`BroadcastOn`がチャンネルを返さない場合、Laravelはイベントのリスナを実行しつつブロードキャストをスキップします。デフォルトでは、イベントはその型の名前（`OrderUpdated`など）でブロードキャストされます。Echoで[イベントをリッスンする](#listening-for-events)ときは、ドットを含むカスタム名の先頭にドットを付けてください（`'.order.updated'`）。

更新された値をInertiaのライブプロパティにプッシュするには、[Inertiaガイド](inertia.md#broadcast-new-values)で説明されているとおり、イベントに`BroadcastProps`メソッドを定義してください。プロパティはペイロードと共に送信されるため、すべてのサブスクライバもそれらを受け取ります。

<a name="authorizing-subscriptions"></a>
## サブスクリプションの認可

ブラウザがプライベートチャンネルまたはプレゼンスチャンネルをサブスクライブする前に、Echoは認可リクエストをアプリケーションに送信し、現在のユーザーがリッスンしてよいかを確認します。新しいアプリケーションはチャンネルを`routes/channels.go`に登録し、`bootstrap/app.go`がそれを`Routes.Channels`として渡して`POST /broadcasting/auth`でEchoのリクエストを処理します。各チャンネルはパターンを認可コールバックと組み合わせ、コールバックはリクエストを受け取るため、[ハンドラ](handlers.md)と同じようにサインイン済みのユーザーとチャンネルのパラメータを読み取れます。

たとえば、アプリケーションに`Order`[モデル](models.md)があり、各ユーザーが`TeamID`フィールドを持つとします。次のチャンネル定義は、ユーザーが自分の注文とチームのプレゼンスチャンネルをサブスクライブできるようにします。

```go
package routes

import (
	"strconv"

	"go.laravel.com/broadcast"
	"go.laravel.com/model"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"app/models"
)

func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", order)
	channel.Presence("teams.{team}", team)
}

func order(r *web.Request, user *models.User) (bool, error) {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return false, err
	}

	return order.UserID == user.ID, nil
}

func team(r *web.Request, user *models.User) (*broadcast.Member, error) {
	if strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
		return nil, nil
	}

	return &broadcast.Member{
		ID:   strconv.FormatInt(user.ID, 10),
		Info: map[string]any{"id": user.ID, "name": user.Name},
	}, nil
}
```

Laravelはコールバックを実行する前に未認証のゲストを`403`で拒否するため、`user`が`nil`になることはありません。プライベートチャンネルのコールバックは、サブスクリプションを認可するには`true`を、拒否するには`false`を返します。プレゼンスチャンネルのコールバックは、チャンネル上の他のサブスクライバに表示されるメンバーデータを持つ`*broadcast.Member`を返すか、サブスクリプションを拒否するには`nil`を返します。チャンネル上のすべてのサブスクライバが見てよいメンバーフィールドのみを含め、それらはサインイン済みのユーザーから取得してください。リクエストの入力から取得しないでください。

チャンネルパターンは`private-`または`presence-`プレフィックスを省略し、各`{parameter}`はドットで区切られた1つのセグメントに一致します。コールバックは`r.PathValue`でそれを読み取るか、`model.FromRoute`でモデルにバインドします。ブラウザは、登録されていないプライベートチャンネルまたはプレゼンスチャンネルをサブスクライブできません。

コールバックが`401`、`403`、または`404`で応答するようなエラー（たとえば`auth.Authorize`や存在しないモデルによるもの）を返す場合、Laravelはログインページにリダイレクトするのではなく、`403`でサブスクリプションを拒否します。その他のエラーは、ハンドラの場合と同じようにリクエストを失敗させます。ブラウザは拒否されたことのみを知るため、Laravelは理由をチャンネル名と共にログに記録します。

新しいアプリケーションには、任意のサインイン済みユーザーを認可するサンプルの`example-channel`が`routes/channels.go`に含まれています。ご自身のチャンネルに置き換えてください。ユーザーモデルなしで認証するチャンネル（署名付きチェックアウトトークンや、アプリケーションのユーザー型を認識しない再利用可能な[パッケージ](packages.md#routes)など）には、`channel.PrivateRequest`または`channel.PresenceRequest`を使用します。これらは`*web.Request`のみを渡し、ゲストのチェックはコールバックに任せます。

<a name="receiving-broadcasts"></a>
## ブロードキャストの受け取り

ブラウザでは、[Laravel Echo](https://github.com/laravel/echo)がチャンネルをサブスクライブし、イベントをリッスンします。EchoはLaravelのReactフロントエンドときれいに統合するReactフックを提供します。

ページがイベント到着時にInertiaプロパティをリロードまたは更新するだけでよい場合は、Echoリスナを手作業で書く代わりに[ライブプロパティ](inertia.md#live-props)を使用してください。

<a name="installing-echo"></a>
### Echoのインストール

ReverbはPusherプロトコルを使用するため、`laravel-echo`と`pusher-js`に加えてEchoのReactパッケージをインストールします。

```shell
npm install @laravel/echo-react laravel-echo pusher-js
```

EchoはViteの環境変数からReverbサーバのアドレスを読み取ります。アプリケーションの`.env`ファイルはこれらの値をViteに公開し、ブラウザが接続できるようにします（共有するのはアプリケーションキーのみで、シークレットは決して共有しません）。

```ini
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

次に、`resources/js/app.tsx`の先頭でEchoを一度設定します。

```js
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});
```

デフォルトでは、Echoはイベント名に`App.Events`というプレフィックスを付けますが、Laravelのイベントではこれを利用しません。`namespace: false`を設定するとそのプレフィックスが無効になり、イベントがブロードキャストする正確な名前（`'OrderShipped'`など）でリッスンできます。

最後に、`npm run build`でアセットを再ビルドするか、ローカル開発中は`laravel dev`を実行します。

<a name="listening-for-events"></a>
### イベントのリッスン

チャンネル名、イベント名、コールバックを指定してコンポーネントで`useEcho`を呼び出します。Echoはプライベートチャンネルのサブスクリプションを自動的に認可し、コンポーネントがアンマウントされるとチャンネルを離れます。

```js
import { useEcho } from '@laravel/echo-react';

export function OrderStatus({ order }) {
    useEcho(`orders.${order.id}`, 'OrderShipped', (event) => {
        console.log(event.tracking_number);
    });

    // …
}
```

コールバックはイベントのペイロードを受け取ります。同じチャンネルで複数のイベントをリッスンするには、イベント名の配列を渡します。

```js
useEcho(`orders.${order.id}`, ['OrderShipped', 'OrderCancelled'], (event) => {
    console.log(event.order_id);
});
```

TypeScriptでは、イベントペイロードに型を付けるために型パラメータを渡します。

```ts
type OrderShippedPayload = {
    order_id: number;
    tracking_number: string;
};

useEcho<OrderShippedPayload>(`orders.${order.id}`, 'OrderShipped', (event) => {
    console.log(event.tracking_number);
});
```

`useEcho`は、リッスンの一時停止、リッスンの再開、またはチャンネルから早期に離れるためのヘルパも返します。

```js
const { stopListening, listen, leaveChannel } = useEcho(
    `orders.${order.id}`,
    'OrderShipped',
    (event) => {
        console.log(event.tracking_number);
    },
);

// チャンネルを離れずにリッスンを停止する
stopListening();

// 再びリッスンを開始する
listen();

// チャンネルを離れる
leaveChannel();
```

> [!WARNING]
> `namespace: false`でも、Echoはイベント名内のドットをバックスラッシュに変換します。ドットを含むイベント名には先頭にドットを付けてください（`'.order.updated'`や`'.export.progress'`など）。そうすればEchoは書かれたままの名前を使用します。

<a name="public-and-presence-channels"></a>
### パブリックチャンネルとプレゼンスチャンネル

`useEcho`はデフォルトでプライベートチャンネルをサブスクライブします。パブリックチャンネルをサブスクライブするには、`useEchoPublic`を使用します。

```js
import { useEchoPublic } from '@laravel/echo-react';

useEchoPublic('deploys', 'DeployFinished', (event) => {
    console.log(event.environment);
});
```

プレゼンスチャンネルは現在サブスクライブしているユーザーも追跡します。`useEchoPresence`でサブスクライブし、チャンネルに`here`、`joining`、`leaving`コールバックをアタッチします。`here`はすでに存在するメンバーのリストを受け取り、`joining`と`leaving`はユーザーの参加や退出時に1人のメンバーを受け取ります。各メンバーオブジェクトは、チャンネル認可コールバックが返す`Info`です。

```js
import { useEffect, useState } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function TeamMembers({ team }) {
    const [members, setMembers] = useState([]);
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()
            ?.here((members) => setMembers(members))
            .joining((member) => setMembers((members) => [...members, member]))
            .leaving((member) =>
                setMembers((members) =>
                    members.filter((other) => other.id !== member.id),
                ),
            );
    }, [channel]);

    return members.map((member) => <span key={member.id}>{member.name}</span>);
}
```

<a name="client-events"></a>
### クライアントイベント

ブラウザがアプリケーションサーバに接続せずに他のブラウザへ直接通知する必要がある場合があります。たとえば「入力中」インジケーターの表示などです。クライアントイベントは`whisper`でReverb経由で送信し、`listenForWhisper`で受信します。クライアントイベントはプライベートチャンネルとプレゼンスチャンネルで動作します。

```js
import { useEffect } from 'react';
import { useEchoPresence } from '@laravel/echo-react';

export function MessageBox({ team, user }) {
    const { channel } = useEchoPresence(`teams.${team.id}`);

    useEffect(() => {
        channel()?.listenForWhisper('typing', (event) => {
            console.log(`${event.name} is typing...`);
        });
    }, [channel]);

    const typing = () => channel()?.whisper('typing', { name: user.name });

    return <textarea onChange={typing} />;
}
```

<a name="connection-status"></a>
### 接続状況

ブラウザがReverbに接続しているかどうかを表示するには、`useConnectionStatus`を呼び出します。これは`connected`、`connecting`、`reconnecting`、`disconnected`、または`failed`を返します。

```js
import { useConnectionStatus } from '@laravel/echo-react';

export function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

<a name="dispatch-options"></a>
## ディスパッチオプション

多くの場合、アクションをトリガーしたブラウザはすでに変更を反映しており、ブロードキャストを受け取る必要がありません。現在のユーザーのブラウザタブを除外するには、`broadcast.ToOthers`が返すコンテキストでイベントをディスパッチします。

```go
import (
	"go.laravel.com/broadcast"
	"go.laravel.com/event"
)

err := event.Dispatch(broadcast.ToOthers(r), events.OrderShipped{
	OrderID:        42,
	TrackingNumber: "TRACK-123",
	InternalNote:   "Packed by warehouse B",
})
```

`ToOthers`はリクエストの`X-Socket-ID`ヘッダからソケットIDを読み取り、そのブラウザタブのみを除外し、ユーザーの他の開いているタブはサブスクライブしたままにします。リクエストにソケットIDが含まれていない場合、`ToOthers`は誰も除外しません。

すべてのInertiaリクエストでソケットIDを送信するには、`resources/js/app.tsx`でInertiaにEchoから読み取るよう指示します。

```js
import { socketId } from '@inertiajs/react';
import { configureEcho, echo } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

socketId.resolveUsing(() => echo().socketId());
```

`fetch`でリクエストを行う場合は、Echoの`useSocketId`フックからソケットIDを読み取り、`X-Socket-ID`ヘッダで渡します。リクエストの外（たとえばキューに入れられたジョブ内）では、`broadcast.ExceptSocket(ctx, "123.456")`で特定のソケットを直接除外できます。

イベントは、次のオプションのメソッドを定義することでブロードキャストの伝達方法を選択することもできます。

| メソッド | 効果 |
| --- | --- |
| `BroadcastVia() string` | `cfg.Broadcasting.Connections`で指定された名前の接続を通じて公開します。 |
| `BroadcastQueue() (connection, queue string)` | 指定されたキュー接続またはキューを通じてブロードキャストを配信します。空文字列はデフォルトを維持します。 |

たとえば、次のイベントはブロードキャストを専用のキューに保持するため、処理の多いフィードがアプリケーションの他のジョブを遅延させません。

```go
func (OrderShipped) BroadcastQueue() (connection, queue string) {
	return "", "broadcasts"
}
```

<a name="one-off-broadcasts"></a>
## 単発ブロードキャスト

長時間実行されるエクスポートの進捗更新など、専用のイベント型を必要としないメッセージもあります。チャンネル、イベント名、ペイロードを`broadcast.Send`に渡して、チャンネルに直接公開できます。たとえば、レポートをエクスポートする[ジョブ](queues.md)は、その`ExportID`を使って進捗をブロードキャストできます。

```go
package jobs

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
)

type ExportReport struct {
	ExportID int64
}

func (j ExportReport) Handle(ctx context.Context) error {
	// 最初の行をエクスポートする

	return broadcast.Send(
		ctx,
		broadcast.Private(fmt.Sprintf("exports.%d", j.ExportID)),
		"export.progress",
		map[string]any{"percent": 75},
	)
}
```

ペイロードはJSONオブジェクトとしてエンコードされる必要があります。`Send`はブロードキャストイベントと同様にキューを通じて配信し、`SendNow`は即座に公開します。どちらも、`ToOthers`または`ExceptSocket`が返すコンテキストを渡すと、そのブラウザを除外します。接続またはキューを選択するには、`broadcast.Via`、`broadcast.OnConnection`、または`broadcast.OnQueue`から開始します（たとえば`broadcast.OnQueue("exports").Send(...)`）。上記のイベント名はドットを含むため、Echoでは先頭にドットを付けてリッスンします: `'.export.progress'`。

単発ブロードキャストはアプリケーションイベントをディスパッチしないため、リスナは実行されません。

<a name="delivery-and-transactions"></a>
## キューとトランザクション

ブロードキャストイベントをディスパッチすると、チャンネルとペイロードが準備され、それらを公開するジョブがキューにプッシュされます。Reverbに一時的に到達できない場合、ジョブは自動的に再試行します。Reverbがブロードキャストを拒否した場合（たとえば無効な`REVERB_APP_SECRET`が原因）、ジョブはReverbのエラーメッセージとともに即座に失敗します。[データベーストランザクション](database.md#transactions)内では、ブロードキャストは最も外側のトランザクションがコミットするまで待機し、ロールバックすると破棄されるため、ブラウザがロールバックされたデータの更新を受け取ることはありません。

```go
err := db.Transaction(r, func(ctx context.Context) error {
	_, err := db.Table("orders").
		WhereEq("id", 42).
		Update(ctx, db.Values{"status": "shipped"})
	if err != nil {
		return err
	}

	return event.Dispatch(ctx, events.OrderShipped{OrderID: 42})
})
```

キューを使用せずに公開するには、`true`を返す`BroadcastNow`メソッドをイベントに定義します。するとディスパッチは即座に公開し、Reverbのエラーを直接返します。トランザクション内では、ブロードキャストは依然としてコミットを待ちます。その時点で失敗した場合、データはコミットされたままで、`db.Transaction`はエラーを返すのではなく`*db.AfterCommitError`として報告します。

```go
func (OrderShipped) BroadcastNow() bool {
	return true
}
```

ほとんどのアプリケーションでは、Reverbの障害が受信リクエストを失敗させないよう、ブロードキャストをキューに残すべきです。`BroadcastNow`は、キューワーカを待たずに更新をブラウザに届ける必要がある場合にのみ使用してください。

<a name="testing"></a>
## テスト

テストのクライアントで`broadcasttest.New`を呼び出して、ブロードキャストをキューに入れたり公開したりする代わりにメモリ内に記録します。イベントのリスナは通常どおり実行されます。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/broadcast"
	"go.laravel.com/broadcasttest"

	"app/events"
	"app/tests"
)

func TestShippingAnOrderBroadcastsIt(t *testing.T) {
	client := tests.New(t)
	broadcasts := broadcasttest.New(client)

	client.Post("/orders/42/ship", nil).AssertNoContent()

	broadcasts.AssertBroadcasted(func(_ events.OrderShipped, b broadcasttest.Broadcast) bool {
		return b.Channels[0] == broadcast.Private("orders.42") &&
			b.Payload()["tracking_number"] == "TRACK-123" &&
			b.Payload()["InternalNote"] == nil
	})
}
```

関数はイベントと、そのブロードキャスト内容を表す`Broadcast`を受け取ります。これはサブスクライバが受け取ったはずのチャンネルとペイロードを保持します。`Payload`はペイロードを`map[string]any`にデコードします（JSON数値は`float64`としてデコードされます）。または`b.JSON[T]()`を呼び出して型付き構造体にデコードします。ブロードキャストフェイクは`AssertBroadcastedTimes`、`AssertNotBroadcasted`、`AssertNothingBroadcasted`も提供し、`AssertBroadcasted`はイベントの型のみで呼び出すこともできます: `broadcasts.AssertBroadcasted[events.OrderShipped]()`。単発ブロードキャストを検査するには、イベント名で検索します。

```go
progress := broadcasts.Named("export.progress")
if len(progress) != 1 || progress[0].Payload()["percent"] != 75.0 {
	t.Errorf("the export's progress was broadcast as %v", progress)
}
```

[イベントのフェイク](events.md#testing-events)はイベントをブロードキャストせずに記録するため、ブロードキャストをテストするときは`broadcasttest.New`を単独で使用してください。テストが[キュー](queues.md#testing)もフェイクする場合は、ブロードキャストフェイクもインストールしてください。そうしないとキューフェイクが各ブロードキャストのジョブを実行せずに保持してしまいます。
