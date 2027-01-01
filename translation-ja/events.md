# イベント

- [イントロダクション](#introduction)
- [イベントの定義](#defining-events)
- [リスナの定義](#defining-listeners)
    - [リスナの登録](#registering-listeners)
    - [複数のイベントをリッスン](#listening-for-several-events)
    - [パッケージからのリスナ](#listeners-from-packages)
    - [リスナの一覧](#listing-listeners)
- [イベントのディスパッチ](#dispatching-events)
    - [失敗](#failures)
    - [バックグラウンドでディスパッチする](#dispatching-in-the-background)
- [キューに入れたリスナ](#queued-listeners)
    - [キューオプション](#queue-options)
    - [ジョブのメソッド](#job-methods)
    - [リスナのデバウンス](#debouncing-listeners)
- [データベーストランザクション](#database-transactions)
    - [トランザクション内でリスナを実行する](#running-listeners-in-the-transaction)
- [イベントのテスト](#testing-events)
    - [選択したイベントのフェイク](#faking-selected-events)
    - [リスナのテスト](#testing-a-listener)
    - [キューに入れたリスナのテスト](#testing-queued-listeners)

<a name="introduction"></a>
## イントロダクション

イベントを使うと、アプリケーションの各部分を分離できるので、1つのアクションが複数の副作用を引き起こせます。顧客が注文したとき、領収書をメールで送り、監査ログのエントリを記録し、倉庫に通知したいかもしれません。新しい手順が増えるたびに注文のコードを肥大化させる代わりに、`OrderPlaced`イベントをディスパッチし、独立したリスナに反応させましょう。

イベントは素のGo構造体で、リスナはコンテキストとイベントを受け取る関数です。リスナは`listeners.All`に列挙し、コードは`event.Dispatch`でイベントをディスパッチします。モデルも作成、更新、削除のときに[モデルイベント](models.md#events)をディスパッチし、[ブロードキャスト](broadcasting.md)を使うとWebSocketでイベントをブラウザにプッシュできます。

<a name="defining-events"></a>
## イベントの定義

イベントは、リスナが知る必要があるデータを保持する構造体です。イベントは`events`パッケージに置くとよいでしょう。

```go
// events/order_placed.go
package events

type OrderPlaced struct {
	OrderID int64
	Email   string
	Total   int64
}
```

イベントにメソッドやタグは不要です。リスナが必要とするIDや値は`*web.Request`ではなくイベントにコピーしてください。そうすれば、コマンドやテストがイベントをディスパッチしたときにもリスナが動作します。

<a name="defining-listeners"></a>
## リスナの定義

リスナは`context.Context`とイベントを受け取り、`error`を返す関数です。新しいアプリケーションはリスナを`listeners`パッケージに置きます。たとえば、このリスナは`OrderReceipt`[Mailable](mail.md#writing-mailables)を顧客にメールで送ります。

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

func SendReceipt(ctx context.Context, e events.OrderPlaced) error {
	receipt := mails.OrderReceipt{OrderID: e.OrderID}

	return mail.To(mail.Addr(e.Email)).Send(ctx, receipt)
}
```

リスナは`ctx`を通じてアプリケーションの残りの部分に到達します。ハンドラが`r`を通じて行うのと同じです。`ctx`を伴うクエリやモデルの書き込みはデータベース上で実行され、`config.From(ctx)`は設定を返し、[`services.From(ctx)`](services.md)は独自のサービス（支払いプロバイダのクライアントなど）を返します。リスナはイベントがディスパッチされたときのコンテキストを受け取るので、リクエスト中は[`auth.User`](authentication.md#retrieving-the-logged-in-user)がログイン済みユーザーを返します。

<a name="registering-listeners"></a>
### リスナの登録

リスナは登録して初めて実行されます。新しいアプリケーションはリスナを`listeners.All`に列挙し、`bootstrap.Options`がそれをアプリケーションに渡します。各関数を`laravel.Listen`で包みます。これは関数の第2引数からイベントの型を取得します。

```go
// listeners/listeners.go
package listeners

import laravel "go.laravel.com"

var All = []laravel.Listener{
	laravel.Listen(SendReceipt),
	laravel.Listen(RecordAuditEntry),
}
```

1つのイベントには任意の数のリスナを登録できます。リスナは列挙した順に1つずつ実行されます。

<a name="listening-for-several-events"></a>
### 複数のイベントをリッスン

ユーザーが行うすべての変更について監査エントリを記録する場合など、1つのリスナが複数の種類のイベントに反応すべきことがあります。リスナのイベント型がインターフェイスの場合、リスナはそのインターフェイスを実装するすべてのイベントを受け取ります。たとえば、監査対象の各イベントが`AuditEntry`メソッドを持つなら、1つのリスナでそれらすべてを記録できます。

```go
// listeners/record_audit_entry.go
package listeners

import (
	"context"

	"go.laravel.com/db"
)

type Auditable interface {
	AuditEntry() string
}

func RecordAuditEntry(ctx context.Context, e Auditable) error {
	return db.Table("audit_entries").Insert(ctx, db.Values{"entry": e.AuditEntry()})
}
```

`any`のリスナは、アプリケーションがディスパッチするすべてのイベントを受け取ります。

<a name="listeners-from-packages"></a>
### パッケージからのリスナ

[パッケージ](packages.md)もアプリケーションのイベントに反応できます（たとえば、新しいユーザーごとに見積を送る）。パッケージは`Register`メソッドの中で`app.Listeners`を使ってリスナを登録します。

```go
func (q *Quotes) Register(app *laravel.Registrar) error {
	app.Listeners(laravel.Listen(q.QuoteOnSignUp))

	return nil
}
```

パッケージのリスナは、同じイベントのアプリケーション自身のリスナより先に実行されます。

<a name="listing-listeners"></a>
### リスナの一覧

`event:list`[コンソールコマンド](console.md)は、登録されたすべてのリスナをイベントの下に、実行される順で一覧表示します。[ディスパッチ時](#running-listeners-in-the-transaction)に実行されるリスナと[キューに入れたリスナ](#queued-listeners)には印を付けます。

```shell
laravel event:list
```

名前はパッケージ名とシンボル名に短縮されます。`-vv`を渡すと完全なパスを表示し、`--event`を渡すと名前に指定のテキストを含むイベントだけを表示し、`--json`を渡すとリスナをJSONで出力します。

```shell
laravel event:list --event=OrderPlaced
```

同じリスナが2回現れると2回実行されますが、`event:list`を使えばそれに気付きやすくなります。

<a name="dispatching-events"></a>
## イベントのディスパッチ

イベントのリスナに通知するには、コンテキストと一緒にイベントを`event.Dispatch`に渡します。たとえば、`Order`[モデル](models.md)があるとき、次の関数は注文を作成し、`OrderPlaced`をディスパッチします。

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	if err := model.Create(ctx, &order); err != nil {
		return models.Order{}, err
	}

	err := event.Dispatch(ctx, events.OrderPlaced{
		OrderID: order.ID,
		Email:   customer.Email,
		Total:   total,
	})

	return order, err
}
```

`Dispatch`はイベントのリスナを1つずつ実行し、すべて終わると返ります。ハンドラは`r`（`context.Context`）を渡して`PlaceOrder`を呼び、[コマンド](console.md)やジョブは受け取った`ctx`を渡します。

注文の明細をリスナのためだけに読み込む必要がある場合は、`event.HasListeners`を使って、リスナが登録されていないときにクエリをスキップできます。

```go
if event.HasListeners[events.OrderPlaced](ctx) {
	// 明細を読み込む
}
```

<a name="failures"></a>
### 失敗

リスナがエラーを返すと、そのイベントの残りのリスナは実行されず、`Dispatch`はそのエラーを返します。エラーを`web.Fail`に渡すハンドラは[エラーレスポンス](errors.md)で応答します。注文はすでに保存されているので、失敗したリスナでリクエストを失敗させないためには、エラーを返す代わりに`laravel.Report`で報告します。

```go
err := event.Dispatch(ctx, events.OrderPlaced{
	OrderID: order.ID,
	Email:   customer.Email,
	Total:   total,
})
if err != nil {
	laravel.Report(ctx, err)
}

return order, nil
```

[データベーストランザクション](#database-transactions)の中では、リスナはトランザクションがコミットされた後に実行されるので、代わりに`db.Transaction`がリスナのエラーを報告します。

<a name="dispatching-in-the-background"></a>
### バックグラウンドでディスパッチする

呼び出し元がリスナを待つ必要がない場合（分析サービスにpingを送るだけの場合など）は、イベントを[バックグラウンド処理](context.md#background-work)としてディスパッチします。`laravel.Background`はディスパッチを独自のゴルーチンで実行し、すぐに返ります。

```go
placed := events.OrderPlaced{OrderID: order.ID, Email: customer.Email, Total: total}

laravel.Background(ctx, func(ctx context.Context) error {
	return event.Dispatch(ctx, placed)
})
```

ハンドラでは、同じ関数を`r.Background`で呼びます。誰もリスナを待たないので、Laravelはリスナのエラーを[報告](errors.md#reporting-errors)します。[データベーストランザクション](#database-transactions)の中では、バックグラウンド処理はトランザクションがコミットされた後にだけ始まり、ロールバックすると破棄されます。サーバが[シャットダウン](lifecycle.md#shutting-down)するとき、`SERVER_SHUTDOWN_TIMEOUT`までバックグラウンド処理を待ちます。

> [!WARNING]
> バックグラウンド処理はメモリ内にしか保持されず、リトライもされないので、クラッシュや再起動で失われることがあります。確実に完了する必要がある作業には、[キューに入れたリスナ](#queued-listeners)を使ってください。

<a name="queued-listeners"></a>
## キューに入れたリスナ

リスナがメールの送信や別のサービスの呼び出しなど遅い作業を行う場合は、代わりに[キュー](queues.md)で実行します。キューはワーカが実行するまで作業を保存するので、キューに入れたリスナには2つの部分があります。作業に必要なデータをフィールドに保持し、実際の作業を`Handle`メソッドで行う[ジョブ](queues.md#creating-jobs)と、イベントからそのジョブを組み立てる関数です。たとえば、次のキューに入れたリスナは、[リスナの定義](#defining-listeners)の`SendReceipt`関数に置き換わるものです。

```go
// listeners/send_receipt.go
package listeners

import (
	"context"

	"go.laravel.com/mail"

	"app/events"
	"app/mails"
)

type SendReceipt struct {
	OrderID int64
	Email   string
}

func QueueReceipt(e events.OrderPlaced) SendReceipt {
	return SendReceipt{OrderID: e.OrderID, Email: e.Email}
}

func (j SendReceipt) Handle(ctx context.Context) error {
	receipt := mails.OrderReceipt{OrderID: j.OrderID}

	return mail.To(mail.Addr(j.Email)).Send(ctx, receipt)
}
```

リスナは`laravel.ListenQueued`で登録します。これは関数の引数からイベントの型を取得します。

```go
var All = []laravel.Listener{
	laravel.ListenQueued(QueueReceipt),
}
```

`OrderPlaced`をディスパッチすると`SendReceipt`ジョブがプッシュされるので、[キューワーカ](queues.md#running-the-worker)がリスナの作業を実行します。一方、イベントの他のリスナはディスパッチの中で従来どおり実行されます。Laravelはキューに入れた各リスナのジョブ型をキューのジョブに追加するので、`jobs.All`に列挙する必要はありません。データベーストランザクションの中では、他の[キューに入れたジョブ](queues.md#jobs-and-database-transactions)と同様に、ジョブはトランザクションがコミットされた後にだけプッシュされます。

このジョブは普通のジョブなので、その`Handle`は実行を[リリース、削除、または失敗](queues.md#releasing-deleting-and-failing)させられます。キューはジョブのフィールドをJSONとして保存するので、`QueueReceipt`がしているように、作業に必要なIDや値をイベントからコピーします。ジョブのフィールドは[モデル](queues.md#models-in-jobs)も保持でき、ワーカは`Handle`が実行される前にデータベースからモデルを読み直します。その時点でモデルの行が削除されていた場合、ジョブのオプションで`FailWhenMissingModels`が設定されていない限り、ワーカはジョブを実行せずに削除します。

<a name="queue-options"></a>
### キューオプション

領収書のメールは`emails`キューに載せるべきで、メールプロバイダが停止している場合に備えて数回リトライしたいかもしれません。ジョブに`JobOptions`メソッドを与えて、[他のジョブ](queues.md#job-options)と同様にキュー、試行回数、バックオフ、タイムアウトを選びます。

```go
func (SendReceipt) JobOptions() queue.Options {
	return queue.Options{
		Queue:   "emails",
		Tries:   3,
		Backoff: []time.Duration{time.Minute},
	}
}
```

別の接続にジョブをプッシュしたり、遅延したりするには、`listeners.All`で登録するときにリスナの`Connection`と`Delay`を呼びます。

```go
laravel.ListenQueued(QueueReceipt).Connection("redis").Delay(10 * time.Minute)
```

キューはジョブをその型の名前（たとえば`app/listeners.SendReceipt`）で保存します。ジョブがまだ待っている可能性があるキューに入れたリスナの名前を変更したり移動したりする前に、古い名前を返す[`JobName`](queues.md#job-names)メソッドをジョブに定義してください。

<a name="job-methods"></a>
### ジョブのメソッド

キューに入れたリスナが`Handle`以外を必要とする場合は、そのジョブに次の表にある`Handle`以外の任意のメソッドを定義します。

| メソッド | 目的 |
| --- | --- |
| `Handle(ctx) error` | ワーカ上でリスナの作業を実行する。 |
| `Failed(ctx, err) error` | ジョブが[完全に失敗](queues.md#handling-failures)したときに後片付けをする。 |
| `ShouldQueue() bool` | `false`を返すと、このイベントでジョブをプッシュしない。 |
| `JobOptions() queue.Options` | ジョブのキュー、試行回数、バックオフ、タイムアウト、[デバウンス](#debouncing-listeners)を選ぶ。 |
| `Middleware() []queue.Middleware` | `Handle`を包む[ジョブミドルウェア](queues.md#job-middleware)を返す。 |
| `DebounceID() string` | [デバウンス](#debouncing-listeners)された実行をグループ化する。 |

たとえば、次のリスナは50ドル以上の注文にギフトカードを付与し（`Total`はセント単位）、すべての試行が失敗したら警告をログに記録します。

```go
// listeners/reward_gift_card.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/events"
	"app/models"
)

type RewardGiftCard struct {
	OrderID int64
	Total   int64
}

func QueueGiftCard(e events.OrderPlaced) RewardGiftCard {
	return RewardGiftCard{OrderID: e.OrderID, Total: e.Total}
}

func (j RewardGiftCard) ShouldQueue() bool {
	return j.Total >= 5000
}

func (RewardGiftCard) JobOptions() queue.Options {
	return queue.Options{Queue: "rewards", Tries: 3}
}

func (j RewardGiftCard) Handle(ctx context.Context) error {
	return model.Create(ctx, &models.GiftCard{OrderID: j.OrderID, Amount: 500})
}

func (j RewardGiftCard) Failed(ctx context.Context, err error) error {
	slog.WarnContext(ctx, "Couldn't reward a gift card.", "order", j.OrderID, "error", err)

	return nil
}
```

`ShouldQueue`はジョブがプッシュされる前に実行されるので、スキップされたイベントはキューに届きません。

<a name="debouncing-listeners"></a>
### リスナのデバウンス

イベントが短時間に繰り返し発火するとき、最後の発火だけを処理したいことがあります。たとえば、ユーザーが1分間にプロフィールを5回保存しても、確認メールは5通ではなく1通だけ受け取るべきです。[`model.Updated[models.User]`](models.md#events)イベントをリッスンし、ジョブに`DebounceFor`オプションと、関連するイベントをグループ化する`DebounceID`メソッドを与えます。

```go
// listeners/send_profile_updated_email.go
package listeners

import (
	"context"
	"strconv"
	"time"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/queue"

	"app/mails"
	"app/models"
)

type SendProfileUpdatedEmail struct {
	User models.User `queue:"model"`
}

func QueueProfileUpdatedEmail(e model.Updated[models.User]) SendProfileUpdatedEmail {
	return SendProfileUpdatedEmail{User: e.Model}
}

func (SendProfileUpdatedEmail) JobOptions() queue.Options {
	return queue.Options{DebounceFor: time.Minute}
}

func (j SendProfileUpdatedEmail) DebounceID() string {
	return strconv.FormatInt(j.User.ID, 10)
}

func (j SendProfileUpdatedEmail) Handle(ctx context.Context) error {
	return mail.To(j.User).Send(ctx, mails.ProfileUpdated{User: j.User})
}
```

これで各ユーザーは、最後の更新から1分後にメールを1通だけ受け取ります。`DebounceID`がないと、すべての`SendProfileUpdatedEmail`ジョブがユーザー全体にわたって前のジョブを置き換えてしまいます。ユーザーが保存を続けてもメールが届くようにするには、`MaxWait`で待ち時間の上限を決めます: `queue.Options{DebounceFor: time.Minute, MaxWait: 5 * time.Minute}`。

キューはデバウンスされたジョブをデフォルトの[キャッシュ](cache.md)ストアで追跡するので、`database`や`redis`のようにすべてのサーバが共有するストアを使ってください。デバウンスのオプションを詳しく知りたい場合は、キューのガイドの[デバウンスされたジョブ](queues.md#debounced-jobs)の節を参照してください。

<a name="database-transactions"></a>
## データベーストランザクション

[データベーストランザクション](database.md#transactions)の中でディスパッチされたイベントは、最も外側のトランザクションがコミットされるまでリスナを実行しません。トランザクションがロールバックされると、Laravelは保留中のイベントを破棄するので、リスナが領収書を送ったり、保存されなかった行を読んだりすることはありません。トランザクションの外では、`Dispatch`はすぐにリスナを実行します。[ジョブ](queues.md#jobs-and-database-transactions)と[ブロードキャスト](broadcasting.md#delivery-and-transactions)もトランザクションのコミットを待ちます。

たとえば、このバージョンの`PlaceOrder`は注文と支払いを一緒に保存し、両方がコミットされてから`OrderPlaced`をディスパッチします。

```go
// store/orders.go
package store

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/event"
	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func PlaceOrder(ctx context.Context, customer models.User, total int64) (models.Order, error) {
	order := models.Order{UserID: customer.ID, Total: total}
	err := db.Transaction(ctx, func(ctx context.Context) error {
		if err := model.Create(ctx, &order); err != nil {
			return err
		}

		payment := models.Payment{OrderID: order.ID, Amount: total}
		if err := model.Create(ctx, &payment); err != nil {
			return err
		}

		return event.Dispatch(ctx, events.OrderPlaced{
			OrderID: order.ID,
			Email:   customer.Email,
			Total:   total,
		})
	})

	return order, err
}
```

トランザクションの中では、`Dispatch`はすぐに`nil`を返し、コミットまでイベントを保留します。保留されたリスナがコミット後に失敗した場合、注文はすでに保存されているので、`db.Transaction`がリスナのエラーを[報告](errors.md#reporting-and-carrying-on)して`nil`を返します。コミットを待つ作業について詳しく知りたい場合は、データベースガイドの[コミット後の作業](database.md#after-commit-work)の節を参照してください。

`db.Transaction`が関数に渡す`ctx`でディスパッチしてください。関数の外のコンテキスト（ハンドラの`r`など）はトランザクション内にないので、そのディスパッチはコミット前にすぐリスナを実行します。

<a name="running-listeners-in-the-transaction"></a>
### トランザクション内でリスナを実行する

在庫を予約して注文と一緒に成功またはロールバックすべきリスナなど、トランザクションそのものに参加しなければならないリスナもあります。そのようなリスナは`laravel.ListenAtDispatch`で登録し、コミットを待たずにイベントのディスパッチ時にすぐ実行されるようにします。

```go
// listeners/reserve_stock.go
package listeners

import (
	"context"

	"go.laravel.com/model"

	"app/events"
	"app/models"
)

func ReserveStock(ctx context.Context, e events.OrderPlaced) error {
	return model.Create(ctx, &models.Reservation{OrderID: e.OrderID})
}
```

```go
var All = []laravel.Listener{
	laravel.ListenAtDispatch(ReserveStock),
	laravel.ListenQueued(QueueReceipt),
}
```

リスナはディスパッチの`ctx`を受け取りますが、それはトランザクション内にあるので、その書き込みは注文と一緒にコミットまたはロールバックします。リスナのエラーは`Dispatch`を失敗させ、そのエラーをトランザクションの関数から返すとトランザクションがロールバックされます。イベントの他のリスナは依然としてコミットを待ちます。これらのリスナが実行されている間、トランザクションは行ロックを保持するので、リスナは速く保ってください。

イベント全体をトランザクション内に収めたい場合もあります。たとえば`StockReserved`イベントで、すべてのリスナが注文と一緒にロールバックすべき行を書き込む場合です。`laravel.Listen`で登録したものも含め、イベントのすべてのリスナをディスパッチ時に実行するには、`true`を返す`AtDispatch`メソッドをイベントに持たせます。

```go
type StockReserved struct {
	OrderID int64
}

func (StockReserved) AtDispatch() bool {
	return true
}
```

<a name="testing-events"></a>
## イベントのテスト

イベントをディスパッチするコードをテストするときは、通常、正しいイベントをディスパッチしたかを確認し、リスナは単独でテストしたいはずです。`eventtest.New`はテストのアプリケーションにフェイクをインストールし、リスナを実行する代わりにディスパッチされたイベントを記録します。テストクライアントを渡し、返るフェイクに対してアサーションを行います。

```go
// tests/feature/orders_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/eventtest"

	"app/database/factories"
	"app/events"
	"app/tests"
)

func TestPlacingAnOrderDispatchesAnEvent(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	dispatched := eventtest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	dispatched.AssertDispatched[events.OrderPlaced]()

	dispatched.AssertDispatched(func(e events.OrderPlaced) bool {
		return e.Email == user.Email && e.Total == 2500
	})

	dispatched.AssertDispatchedTimes[events.OrderPlaced](1)
}
```

`AssertNotDispatched`（型または一致関数を取る）や`AssertNothingDispatched()`も呼べます。記録されたイベントを直接調べるには、`dispatched.Dispatched[events.OrderPlaced]()`がディスパッチされた順にイベントを返します。

フェイクはモデルイベントも記録します。ファクトリが作成したユーザーの`model.Created[models.User]`イベントも含みます。上のテストのように、フェイクをインストールする前にテストが必要な行を作成してください。そうすればフェイクはリクエストがディスパッチしたものだけを記録します。各テストは`tests.New`で独自のアプリケーションを構築するので、並行して実行されるテストが互いのイベントを見ることはありません。

<a name="faking-selected-events"></a>
### 選択したイベントのフェイク

他のすべてのイベントは通常どおりリスナを実行しつつ、特定のイベントだけをフェイクするには、`eventtest.Only`でそれらを指定します。

```go
dispatched := eventtest.New(client,
	eventtest.Only(events.OrderPlaced{}, events.OrderCancelled{}),
)
```

特定のイベントを除くすべてのイベントをフェイクするには、`eventtest.Except`を使います（`eventtest.New(client, eventtest.Except(events.OrderShipped{}))`）。

<a name="testing-a-listener"></a>
### リスナのテスト

同じイベントの他のリスナを実行せずに1つのリスナをテストするには、`client.Context()`とイベントを渡してリスナを呼びます。コンテキストはテスト対象のアプリケーションを運ぶので、リスナのクエリはテストのデータベース上で実行され、クライアントにインストールしたフェイク（[メールのフェイク](mail.md#testing)など）もリスナに適用されます。

```go
func TestReservingStock(t *testing.T) {
	client := tests.New(t)

	if err := listeners.ReserveStock(client.Context(), events.OrderPlaced{OrderID: 42}); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseHas("reservations", db.Values{"order_id": 42})
}
```

[`RefreshDatabase`](testing.md#refreshing-the-database)を使うと、コミットを待つリスナも、アプリケーション自身のトランザクションがコミットされた時点で実行されます。テストはその後にすべてをロールバックしますが、関係ありません。

<a name="testing-queued-listeners"></a>
### キューに入れたリスナのテスト

キューに入れたリスナはジョブをプッシュします。イベントをディスパッチするとリスナのジョブがキューに入ったことを検証するには、[キューのフェイク](queues.md#faking-the-queue)を使います。

```go
func TestPlacingAnOrderQueuesTheReceipt(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	queued := queuetest.New(client)

	client.ActingAs(&user).
		PostJSON("/api/orders", map[string]any{"total": 2500}).
		AssertCreated()

	queued.AssertPushed(func(job queuetest.Job[listeners.SendReceipt]) bool {
		return job.Job.Email == user.Email && job.Queue == "emails"
	})
}
```

イベントのフェイクはリスナがまったく実行されないようにするので、両方のフェイクをインストールするとキューに何も届きません。キューに入れたリスナをテストするときは、キューのフェイクだけを使ってください。

ジョブの作業（リリースや失敗など）をテストするには、自分の関数でジョブを組み立て、[`client.Attempt`](queues.md#testing-a-job)で1回の試行を実行します。

```go
job := listeners.QueueReceipt(events.OrderPlaced{
	OrderID: 42,
	Email:   "taylor@example.com",
	Total:   2500,
})

client.Attempt(job).AssertSucceeded()
```
