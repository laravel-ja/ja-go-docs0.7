# 通知

- [イントロダクション](#introduction)
- [通知の作成](#writing-notifications)
- [通知対象](#notifiables)
- [通知の送信](#sending-notifications)
    - [通知のキューイング](#queueing-notifications)
    - [オンデマンド通知](#on-demand-notifications)
- [通知対象ごとのチャンネル選択](#choosing-channels)
- [メール通知](#mail-notifications)
- [SMS通知](#sms-notifications)
    - [Telnyxの設定](#configuring-telnyx)
    - [通知を使わずにテキストを送信する](#sending-a-text-without-a-notification)
- [Slack通知](#slack-notifications)
    - [Slackアプリのセットアップ](#setting-up-a-slack-app)
    - [Slack通知のルーティング](#routing-slack-notifications)
    - [Slackメッセージの作成](#writing-slack-messages)
    - [ボタンとメニュー](#buttons-and-menus)
    - [ユーザーのワークスペースへの投稿](#posting-to-your-users-workspaces)
- [パッケージチャンネル](#package-channels)
    - [パッケージチャネル経由で送信する](#sending-through-a-package-channel)
    - [チャネルの作成](#writing-a-channel)
- [テスト](#testing)
    - [メール通知](#testing-mail-notifications)
    - [SMS通知](#testing-sms-notifications)
    - [Slack通知](#testing-slack-notifications)
    - [パッケージチャネル](#testing-package-channels)

<a name="introduction"></a>
## イントロダクション

顧客が請求書を支払うとき、メールを送り、テキストメッセージを送り、その支払いをチームのSlackチャンネルに投稿したいかもしれません。通知はそのイベントを一度だけ記述して各チャンネル用のメッセージを組み立て、Laravelがそれらのメッセージを指定したすべてのユーザーまたはチームに配信します。

Laravelは[メール](#mail-notifications)、[SMS](#sms-notifications)、[Slack](#slack-notifications)、およびDiscordのような[パッケージチャンネル](#package-channels)を通じて通知を配信します。このガイドの前半では、すべての通知に共通する内容を説明します。その後のセクションでは各チャンネルのセットアップとメッセージを扱うので、使うものだけを読めば済みます。

通知は短く、情報を伝えるものに保ってください。独自のレイアウトと添付ファイルを備えた1通のメール（注文の領収書など）は、[mailable](mail.md)を直接送ってください。

<a name="writing-notifications"></a>
## 通知の作成

通知は、そのメッセージが必要とするデータを保持する型です。その`Messages`メソッドは`notification.Messages`を返し、これがメールを`Mail`フィールドに、他のすべてのチャンネルのメッセージ（たとえばテキストメッセージ）を`Channels`フィールドに保持します。通知は`app/notifications`のようなパッケージに、1つ1つを1ファイルにして置くとよいでしょう。

たとえば、アプリケーションに`Invoice`[モデル](models.md)と`InvoicePaidEmail`[mailable](#mail-notifications)があるとします。この通知は、請求書が支払われたときにユーザーへ知らせます。

```go
// notifications/invoice_paid.go
package notifications

import (
	"context"
	"fmt"

	"go.laravel.com/notification"
	"go.laravel.com/sms"

	"app/mails"
	"app/models"
)

type InvoicePaid struct {
	Invoice models.Invoice
}

func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			sms.Text{Body: fmt.Sprintf("Invoice #%d is paid. Thanks!", n.Invoice.ID)},
		},
	}, nil
}
```

このメソッドの第2引数はメッセージを受け取る通知対象で、ここでは`*models.User`であり、その型が通知を誰に送れるかを決めます。同じ知らせをチームにも送るには、`Messages`メソッドが`*models.Team`を受け取る2つ目の通知型を書きます。[Slackの例](#slack-notifications)がそうしています。

Laravelは、通知を送信するハンドラまたはジョブの中で、何かを送る前に、通知対象ごとに1回`Messages`を呼び出します。その`ctx`を使ってURLを組み立てたり設定を読んだりできます。必要なモデルは通知を送る前に読み込み、通知にそれぞれのフィールドを用意してください。`Messages`内のクエリは通知対象ごとに再実行されるからです。`Messages`がエラーを返すと、送信はメッセージが1通も出る前に停止します。

<a name="notifiables"></a>
## 通知対象

通知対象とは、通知を受け取る型で、`*models.User`や`*models.Team`などです。サポートする各チャンネルについて、通知対象は`MailAddress`、`SMSNumber`、または`SlackRoute`メソッドを持ち、メールアドレス、電話番号、または[Slackルート](#routing-slack-notifications)を返します。usersテーブルに`phone`カラムもあり、[電話番号](#phone-numbers)がないユーザーではそれが空だとします。

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}

func (u User) SMSNumber() string {
	return u.Phone
}
```

これらのメソッドのいずれかがゼロ値（空の電話番号など）を返すと、送信はその通知対象についてそのチャンネルをエラーなしでスキップします。電話番号なしで登録したユーザーでも、メールは受け取ります。

通知対象は、その通知が組み立てるすべてのチャンネルのメソッドを必要とします。仮に`User`に`SMSNumber`メソッドがなければ、テキストメッセージを組み立てる`InvoicePaid`を送るときにパニックし、実装すべきインターフェイス、ここでは`sms.Notifiable`を示します。

<a name="sending-notifications"></a>
## 通知の送信

通知を送るには、リクエスト、通知、およびその通知対象を`notification.Queue`または`notification.Send`に渡します。ほとんどのハンドラは、HTTPレスポンスが外部プロバイダを待たないよう、通知を[キュー](#queueing-notifications)に入れるべきです。このハンドラは請求書を課金し、顧客に通知します。

```go
// handlers/invoices/pay.go
package invoices

import (
	"go.laravel.com/model"
	"go.laravel.com/notification"
	"go.laravel.com/web"

	"app/models"
	"app/notifications"
)

func Pay(r *web.Request) *web.Response {
	invoice, err := model.FromRoute[models.Invoice](r)
	if err != nil {
		return web.Fail(err)
	}
	customer, err := model.Find[models.User](r, invoice.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// 請求書を課金する

	if err := notification.Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Send`はメッセージを即座に配信し、各プロバイダがそれを受け入れるのを待ちます。[コマンド](console.md)、ジョブ、またはリスナは、`r`の代わりに受け取った`ctx`を渡します。どちらの関数も任意の数の通知対象を受け取り、クエリ結果のモデルのスライス（`[]models.Team`など）がある場合は、それを直接`notification.QueueAll`または`notification.SendAll`に渡します。

```go
err := notification.SendAll(ctx, notifications.WeeklySummary{Report: report}, teams)
```

<a name="queueing-notifications"></a>
### 通知のキューイング

`Queue`は[キューワーカ](queues.md#running-the-worker)からメッセージを送り、ワーカはプロバイダが失敗したときに各メッセージをリトライするので、通知をキューに入れる前にワーカを起動してください。`notification.Delay`、`notification.OnQueue`、または`notification.OnConnection`で始めて他のものを`Queue`の前にチェーンすれば、メッセージを遅延させ、ジョブの送り先キューを選べます。

```go
err := notification.OnQueue("notifications").
	Delay(5*time.Minute).
	Queue(r, notifications.InvoicePaid{Invoice: invoice}, &customer)
```

`Queue`はすべてのメッセージをその場で組み立ててレンダするので、テンプレートエラーがあれば何もキューに入りません。次に、[キューに入ったメール](mail.md#queueing-mail)と同様に、通知対象とチャンネルの組み合わせごとに1つのジョブをディスパッチします。3人のユーザーと2つのチャンネルなら6つのジョブになり、失敗したテキストメッセージはそのテキストメッセージだけをリトライし、メールは決して再送しません。

`OnConnection`と`OnQueue`を指定しない場合、メールのジョブは`MAIL_QUEUE_CONNECTION`と`MAIL_QUEUE`を、テキストメッセージのジョブは`SMS_QUEUE_CONNECTION`と`SMS_QUEUE`を、Slackとパッケージチャンネルのジョブは既定の接続とキューを使います。メールのジョブは[`MAIL_TRIES`と`MAIL_BACKOFF`](mail.md#queueing-mail)にも従います。

[データベーストランザクション](database.md#transactions)の内部で通知をキューに入れ、トランザクションの`ctx`を渡すと、Laravelはトランザクションがコミットするまでジョブのディスパッチを待ちます。トランザクションがロールバックすると、キューに入った通知は破棄されるので、保存されなかった変更をユーザーに通知することはありません。`Send`はコミットを待たないので、トランザクション内で送る通知はキューに入れてください。

<a name="on-demand-notifications"></a>
### オンデマンド通知

モデルの1つではない相手、たとえば運用チームのメールボックスに通知したいことがあります。`notification.Routes`は、各チャンネルの名前をそのチャンネル上のアドレスに対応付ける通知対象です。たとえば、データをインポートする[コマンド](console.md)が、インポート完了時に運用チームへ知らせられます。

```go
ops := notification.Routes{
	"mail":  mail.Addr("ops@example.com", "Operations"),
	"slack": slack.Route{Channel: "C0123ABCDEF"},
}

err := notification.Send(ctx, notifications.ImportFinished{Rows: count}, ops)
```

`"mail"`には`mail.Address`を、`"sms"`には電話番号の文字列を、`"slack"`には`slack.Route`を使います。Laravelはルートが名前を挙げていないチャンネルをスキップします。オンデマンドで送る通知は、`Messages`の引数として`notification.Routes`を受け取ります。

```go
func (n ImportFinished) Messages(ctx context.Context, ops notification.Routes) (notification.Messages, error) {
	return notification.Messages{
		Mail:     mail.Message{Subject: fmt.Sprintf("Imported %d rows", n.Rows)},
		Channels: []any{slack.Message{Text: slack.Markdownf("Imported %d rows", n.Rows)}},
	}, nil
}
```

<a name="choosing-channels"></a>
## 通知対象ごとのチャンネル選択

既定では、通知対象は`Messages`がそのために埋めるすべてのチャンネルでメッセージを受け取ります。しかし、個々のユーザーに特定のチャンネルへの参加・不参加を選ばせたい、または通知のデータに基づいて使うチャンネルを決めたい場合があります。`Messages`は通知対象を受け取るので、その受信者についてチャンネルのメッセージを除くことができます。たとえば、usersテーブルに設定ページで構成される`sms_alerts`カラムがあるとします。

```go
func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	messages := notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
	}

	if user.SMSAlerts && n.Invoice.Total >= 10_000 {
		text := sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)}
		messages.Channels = append(messages.Channels, text)
	}

	return messages, nil
}
```

この例では、すべてのユーザーがメールを受け取り、テキストアラートをオンにしたユーザーだけがテキストを受け取り、しかも$100以上の請求書に対してのみです。

<a name="mail-notifications"></a>
## メール通知

通知メールは、[メール](mail.md#configuration)ガイドで設定したメーラを通じて送られます。`notification.Messages`の`Mail`フィールドは、1つの通知対象が受け取るメールを保持します。独自の[mailable](mail.md#writing-mailables)でも、`mail.Message`（これもmailable）でもかまいません。`InvoicePaidEmail`は、`Name`と`InvoiceID`を使って`resources/views/mails/invoice-paid.html`をレンダするmailableです。

```go
// mails/invoice_paid.go
package mails

import (
	"context"
	"fmt"

	"go.laravel.com/mail"
)

type InvoicePaidEmail struct {
	Name      string
	InvoiceID int64
}

func (m InvoicePaidEmail) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Invoice #%d is paid", m.InvoiceID),
		View:    "mails.invoice-paid",
		Data:    m,
	}
}
```

Laravelは自動的にメールを通知対象の[メールアドレス](#notifiables)宛てにするので、mailableは受信者を名指ししません。ビュー、件名、添付について詳しくは[mailableの作成](mail.md#writing-mailables)を参照してください。

<a name="sms-notifications"></a>
## SMS通知

テキストメッセージはメールを見ていないユーザーに届くので、サインインコードや緊急のアラートに適しています。Laravelは本番環境では[Telnyx](https://telnyx.com)を通じてテキストメッセージを送り、開発環境ではログに書き込みます。

テキストメッセージは通知の`Channels`内の`sms.Text`です。Laravelはその`Body`を`SMS_FROM`番号から送ります。別の番号から送るには、テキストの`From`を設定します。

```go
sms.Text{Body: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID), From: "+15555550199"}
```

テキストは短く保ってください。Telnyxは長いメッセージをセグメントに分割し、セグメントごとに課金します。1セグメントは160文字、絵文字やその他の特殊文字を含む場合は70文字です。

<a name="configuring-telnyx"></a>
### Telnyxの設定

新しいアプリケーションはテキストメッセージをログに書き込むので、誤って誰かにテキストを送ることはありません。ログには各受信者が表示されますが、メッセージは表示されません。開発中にメッセージを読むには、SMSのログレベルを上げます。

```ini
LOG_LEVEL=info,sms=debug
```

実際のテキストメッセージを送るには、TelnyxポータルでAPIキーを作成し、`telnyx`送信者を選択します。

```ini
SMS_SENDER=telnyx
SMS_FROM=+15555550100
TELNYX_KEY=KEY0123
```

Telnyxはメッセージがどの番号から来るかを知る必要があるので、`SMS_FROM`、`TELNYX_MESSAGING_PROFILE_ID`、またはその両方を設定します。メッセージングプロファイルだけの場合は、Telnyxがプロファイルの番号プールから番号を選びます。

Telnyxがメッセージを受け入れた時点で送信は成功しますが、キャリアが配信を拒否することはあります。たとえば米国のキャリアは、10DLCに登録されていない番号からのメッセージをブロックします。そうした失敗は、LaravelのエラーではなくTelnyxポータルで確認できます。

<a name="phone-numbers"></a>
#### 電話番号

ユーザーの電話番号を保存するときは、`+15555550123`のように`+`と国コードを必ず含めてください。これがなければLaravelは番号がどの国に属するかを判断できず、メッセージの送信は失敗します。ただし残りの部分の書式は気にしなくてかまいません。`+1 (555) 555-0123`のようなものでも問題ありません。

ユーザーが番号を保存するとき、`sms.Normalize`は保存すべき形式でそれを返すか、有効でない場合はエラーを返します。そのエラーを使って、ユーザーに何を直すべきかを伝えます。

```go
phone, err := sms.Normalize(form.Phone)
if err != nil {
	return web.Invalid(
		"phone",
		"Enter your phone number with its country code, such as +1 555 555 0123.",
	)
}
```

<a name="sending-a-text-without-a-notification"></a>
### 通知を使わずにテキストを送信する

通知を必要としないテキストもあります。たとえば、常に1つの電話番号にしか送られないサインインコードです。番号を`sms.To`に渡し、`Send`または`Queue`を呼び出します。

```go
err := sms.To("+15555550123").Send(r, "Your sign-in code is 913642.")

err = sms.To("+15555550123").Queue(r, "Your order shipped.")
```

キューに入ったテキストはアプリケーションキーで暗号化されるので、サインインコードをキューに入れられます。他のすべてのジョブと同様に、現在の[データベーストランザクション](queues.md#jobs-and-database-transactions)がコミットするのを待ち、ロールバックすれば破棄されます。リトライでも顧客に2回テキストが届くことはありません。すべての試行がTelnyxに同じ冪等キーを送るからです。

2つ目のTelnyxアカウントまたはメッセージングプロファイルから送るには、`bootstrap/app.go`のオプションの[`Configure`関数](configuration.md#changing-laravels-configuration)に名前付き送信者を追加します。

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.SMS.Senders = map[string]config.Telnyx{
		"alerts": {
			Key:                env.String("TELNYX_ALERTS_KEY"),
			MessagingProfileID: "40017f8e-49bd-4f6a-a7a2-9c1b5d7a2f61",
			From:               "+15555550150",
		},
	}
}
```

送信者の`From`番号は、そのメッセージについて`SMS_FROM`を置き換え、空の場合は`SMS_FROM`にフォールバックします。メッセージ自体で番号を設定すると、両方を上書きします。

次に、テキストを送るときに送信者の名前を指定します。通知では、代わりにその`sms.Text`の`Sender`フィールドを設定します。

```go
err := sms.Use("alerts").To("+15555550123").Send(ctx, "The deploy finished.")
```

テストでは、`smstest.New`が送信せずにテキストを記録するフェイクをインストールします。

```go
texts := smstest.New(client)

client.Post(fmt.Sprintf("/orders/%d/ship", order.ID), nil).AssertRedirectBack()

texts.AssertSent(func(message sms.Message) bool {
	return message.To == "+15555550123" && strings.Contains(message.Text, "has shipped")
})
```

キューに入れるテキストには、代わりに`AssertQueued`を使います。何も送られておらずキューにも入っていないことを確認するには、`AssertNothingSent`を使います。

<a name="slack-notifications"></a>
## Slack通知

多くのチームはデプロイ、支払い、運用上のアラートのためにすでにSlackを監視しているので、通知の配信先として自然です。Laravelはそれらを[Block Kit](https://docs.slack.dev/block-kit)メッセージとして送り、セクション、フィールド、画像、そしてクリックされるとアプリケーションのコードを実行するインタラクティブボタン（たとえば、支払いアラートから請求書を返金する）を含められます。

Slackメッセージは通知の`Channels`内の`slack.Message`です。Slackメッセージは通常1人のユーザーではなくチームのチャンネルに送られるので、この例は`*models.Team`に通知します。

```go
// notifications/team_invoice_paid.go
package notifications

import (
	"context"

	"go.laravel.com/notification"
	"go.laravel.com/slack"
	"go.laravel.com/urls"

	"app/models"
)

type TeamInvoicePaid struct {
	Invoice models.Invoice
}

func (n TeamInvoicePaid) Messages(ctx context.Context, team *models.Team) (notification.Messages, error) {
	link, err := urls.Route(ctx, "invoices.show", n.Invoice.ID)
	if err != nil {
		return notification.Messages{}, err
	}
	amount := slack.Markdownf("$%.2f", float64(n.Invoice.Total)/100)

	return notification.Messages{
		Channels: []any{slack.Message{
			Text: slack.Markdownf("Invoice #%d is paid", n.Invoice.ID),
			Blocks: []slack.Block{
				slack.Section{
					Text:   "Invoice paid.",
					Fields: []slack.Field{{Label: "Amount", Value: amount}},
				},
				slack.Actions{Elements: []slack.Element{
					slack.Button{Label: "View invoice", URL: link},
				}},
			},
		}},
	}, nil
}
```

送る前に、[Slackアプリをセットアップ](#setting-up-a-slack-app)し、Laravelに[各チームが使うチャンネル](#routing-slack-notifications)を伝えてください。

<a name="setting-up-a-slack-app"></a>
### Slackアプリのセットアップ

Slackアプリはメッセージを投稿するボットで、そのトークンは`SLACK_BOT_TOKEN`に入れます。自分のワークスペース（チーム宛てのアラートなど）に投稿するには。

1. [Your Apps](https://api.slack.com/apps)を開き、**Create New App**、続いて**From scratch**を選択します。アプリに名前を付け、ワークスペースを選びます。
2. **OAuth & Permissions**を開きます。**Bot Token Scopes**の下で、`chat:write`を追加します。
3. **Install to Workspace**を選択し、続いて**Allow**をクリックします。
4. **Bot User OAuth Token**（`xoxb-`で始まる）をコピーして、`SLACK_BOT_TOKEN`に入れます。
5. 投稿先の各チャンネルで`/invite @YourApp`と入力して、アプリをチャンネルに招待します。

招待なしで任意のパブリックチャンネルに投稿するには、`chat:write.public`スコープも追加します。プライベートチャンネルには常に招待が必要です。

メッセージにボタンやメニューを含める場合は、[インタラクションの受信](#receiving-interactions)のために`SLACK_SIGNING_SECRET`も設定します。顧客のワークスペースにだけ投稿する場合は、`SLACK_BOT_TOKEN`を未設定のままにして、代わりに[ユーザーのワークスペースへの投稿](#posting-to-your-users-workspaces)に従ってください。

<a name="routing-slack-notifications"></a>
### Slack通知のルーティング

通知対象の`SlackRoute`メソッドは`slack.Route`を返し、これがそのSlackメッセージの送り先を表します。teamsテーブルに、チャンネルを選んでいないチームでは空になる`slack_channel_id`カラムがあるとします。

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	return slack.Route{Channel: t.SlackChannelID}
}
```

ルートの`Channel`はチャンネルID（`C0123ABCDEF`）または名前（`#ops`）を受け取ります。誰かがチャンネルの名前を変えても機能し続けるので、IDを好んで使ってください。チャンネルのIDはSlackのその詳細の下部で確認できます。ユーザーID（`U0123ABCDEF`など）は、Slackアプリの設定で**App Home**の下の**Messages Tab**をオンにすると、そのユーザーとのアプリのダイレクトメッセージに投稿します。

ボットトークンを管理したくない場合は、代わりにルートの`Webhook`をSlackの[受信Webフック](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks)のURLに設定します。これにより、顧客はWebフックURLを自分の通知設定に貼り付けられます。各Webフックは作成時に選んだ1つのチャンネルに投稿し、常にアプリの名前とアイコンを使います。

<a name="writing-slack-messages"></a>
### Slackメッセージの作成

すべてのメッセージはプレーンテキストで始まります。メッセージにブロックもある場合、Slackはデスクトップとモバイルのアラートでこのテキストを表示し、スクリーンリーダにも渡すので、ブロックと同じ内容を述べるべきです。

```go
message := slack.Message{Text: "Invoice #42 was paid by Taylor"}
```

<a name="blocks"></a>
#### ブロック

シンプルなアラートには1行のテキストで十分ですが、もっと構造が欲しいメッセージもあります。Slackメッセージはブロックから組み立てられ、ブロックとはヘッダ、セクション、画像、ボタンの列などの部品です。たとえば、支払われた請求書に関するメッセージは、金額とプランを並べて表示し、その下に請求書を表示するボタンを置けます。

![金額とプランのフィールド、および請求書を表示・請求を開くボタンを備えた請求書支払い済みのSlackメッセージ](images/slack-invoice-paid.webp)

メッセージにブロックを追加するには、`Blocks`にそれらを列挙します。Slackは列挙した順に上から下へ表示します。

```go
message := slack.Message{
	Text: "Invoice #42 was paid",
	Blocks: []slack.Block{
		slack.Header{Text: "Invoice paid"},
		slack.Section{
			Text: "Taylor paid invoice *#42*.",
			Fields: []slack.Field{
				{Label: "Amount", Value: "$1,200"},
				{Label: "Plan", Value: "Pro"},
			},
			Accessory: slack.Image{URL: "https://example.com/avatars/taylor.png", AltText: "Taylor"},
		},
		slack.Divider{},
		slack.Image{URL: "https://example.com/charts/revenue.png", AltText: "Revenue this month"},
		slack.Actions{Elements: []slack.Element{
			slack.Button{
				Label: "View invoice",
				URL:   "https://example.com/invoices/42",
				Style: slack.Primary,
			},
			slack.Button{Label: "Billing", URL: "https://example.com/billing"},
		}},
		slack.Context{Elements: []slack.ContextElement{slack.Markdown("Sent by Example")}},
	},
}
```

| ブロック | 追加するもの |
| --- | --- |
| `slack.Header` | 大きく太字のプレーンテキスト |
| `slack.Section` | Markdownテキスト、最大10個の2カラムフィールド、1つのアクセサリ（ボタン、メニュー、または画像） |
| `slack.Divider` | ブロック間の区切り線 |
| `slack.Image` | 画像 |
| `slack.Actions` | 並んだボタンとメニュー |
| `slack.Context` | 小さなテキストと画像（`slack.Markdown("Deployed by Taylor")` の隣の`slack.Image`など） |
| `slack.JSONBlock` | 任意の[Block Kitブロック](https://docs.slack.dev/reference/block-kit/blocks)。ここに型のないブロック（`rich_text`など）向けにSlackのJSONで記述する |

`URL`を持つ`slack.Button`はURLを開き、`Action`を持つものは[インタラクティブアクション](#writing-actions)を実行します。緑のボタンには`Style: slack.Primary`、赤のボタンには`slack.Danger`を設定し、アクションの実行前に確認を求めるには`Confirm: &slack.Confirm{Text: "Refund $1,200?"}`を設定します。

> [!NOTE]
> 設計中にメッセージのレイアウトを確認するには、`message.BuilderURL()`が返すリンクを出力してください。SlackのBlock Kit Builderがあなたのブロックを読み込んだ状態で開きます。

<a name="text-and-escaping"></a>
#### テキストとエスケープ

Slackは`&`、`<`、`>`をマークアップとして解釈します。たとえば`<!channel>`はチャンネル全体に通知し、`<https://example.com|click>`はリンクです。メッセージのテキスト、セクションのテキスト、セクションのフィールドは`slack.Markdown`で、Laravelはそれをそのまま送るので、コードに書くテキストではSlackの書式（`*bold*`、`_italic_`、`` `code` ``など）を使えます。

それ以外の場所からのテキスト（顧客の名前など）はエスケープする必要があり、`<!channel>`と名乗る顧客がチャンネル全体に通知することはできません。Goは`string`変数を`slack.Markdown`フィールドに入れないので、次の関数でmarkdownを組み立てます。

| 関数 | 返すもの |
| --- | --- |
| `slack.Markdownf("*%s* paid", name)` | `fmt.Sprintf`のように整形するMarkdown。`slack.Markdown`でない限り各引数をエスケープする |
| `slack.Escape(text)` | `&`、`<`、`>`をエスケープしたテキスト |
| `slack.Mention(userID)` | ユーザーに通知するメンション（たとえば`<@U0123ABCDEF>`） |
| `slack.Link(url, label)` | エスケープされたラベルを持つリンク |
| `slack.Date(t)` | 各読者が自分のタイムゾーンで見る日付と時刻 |

`Markdownf`でそれらを組み合わせます。すでに`slack.Markdown`なので、各値はそのまま残されます。

```go
text := slack.Markdownf(
	"%s deployed %s at %s",
	slack.Mention("U0123ABCDEF"),
	slack.Link("https://forge.test", "forge.test"),
	slack.Date(date.Now(ctx)),
)
```

`<!here>`のような自前のマークアップを送るには、定数を変換します: `slack.Markdown("<!here> The deploy failed.")`。ユーザーが書いたテキストは決して変換しないでください。

<a name="message-options"></a>
#### メッセージのオプション

ブロックの他に、メッセージにはスレッドとリンクプレビュー用のフィールドがあります。メッセージのタイムスタンプを`Thread`に設定するとそのスレッド内で返信し、`ReplyBroadcast`で返信をチャンネルにも表示し、`HideLinkPreviews`または`HideMediaPreviews`でSlackの自動プレビューをオフにします。

別の名前やアイコン（たとえばロケット付きの"Deploy bot"）で投稿するには、`Username`、および`IconEmoji`または`IconURL`を設定します。これらのフィールドには`chat:write.customize`スコープが必要で、Webフックはそれらを無視します。

```go
message := slack.Message{
	Text:             "Deploy finished.",
	Thread:           "1700000000.000100",
	HideLinkPreviews: true,
	Username:         "Deploy bot",
	IconEmoji:        ":rocket:",
}
```

Slackはメッセージのサイズを制限します。たとえば50ブロック、セクション内のテキスト3,000文字です。Laravelは何かを送る前にこれらの制限を検査するので、大きすぎるメッセージはテストでも失敗します。

Slackが別の理由でメッセージを拒否した場合、送信は`channel_not_found`や`not_in_channel`のようなSlackのエラーで失敗します。

<a name="buttons-and-menus"></a>
### ボタンとメニュー

応答を求めるメッセージもあります。たとえば**Refund**ボタンのある支払いアラートや、優先度を設定するメニューのあるインシデントです。誰かがボタンをクリックするかメニューから選ぶと、Slackはあなたのアプリケーションにリクエストを送ります。LaravelはSlackがそのリクエストに署名したことを検証し、次にボタンのアクションを実行します。アクションはメッセージを更新したり、クリックした人に返信したりできます。

<a name="receiving-interactions"></a>
#### インタラクションの受信

インタラクションのエンドポイントが必要なのは、メッセージに`Action`を持つボタンやメニューを含める場合だけです。一方向の通知や`URL`を持つボタンだけを送るなら、このセットアップを省略できます。

1. `routes/api.go`に`slack.Interactions`をマウントします。このルートはCSRF保護をスキップします。

    ```go
    // routes/api.go
    route.Handle("POST /slack/interactions", slack.Interactions{})
    ```

2. アプリの設定で、**Interactivity & Shortcuts**を開き、**Interactivity**をオンにします。**Request URL**にルートのURL、たとえば`https://example.com/api/slack/interactions`を設定します。**Socket Mode**が有効な場合は、まず**Settings**でそれをオフにします。`slack.Interactions`はHTTPでリクエストを受け取るからです。
3. **Basic Information**から**Signing Secret**をコピーして`SLACK_SIGNING_SECRET`に入れます。

Slackは3秒以内の応答を期待するので、`slack.Interactions`は各アクションをキューに入れてすぐに応答します。[キューワーカを実行](queues.md#running-the-worker)するか、開発では`QUEUE_CONNECTION=sync`を設定してリクエスト中にアクションを実行します。

<a name="writing-actions"></a>
#### アクションの作成

アクションは、そのフィールドがデータである型です。その`Handle`メソッドは`ctx`と`*slack.Interaction`を受け取ります。アクションはボタンをレンダする通知の隣に定義しても、アプリケーションが大きくなるにつれて`actions`パッケージにグループ化してもかまいません。

たとえば、usersテーブルに`slack_id`と`is_admin`カラムがあり、invoicesテーブルにNULL可能な`refunded_at`カラムがあるとします。このアクションは、管理者がボタンをクリックしたときに請求書を返金します。

```go
// actions/refund.go
package actions

import (
	"context"
	"database/sql"
	"errors"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"

	"app/models"
)

type Refund struct {
	InvoiceID int64 `json:"invoice_id"`
}

func (a Refund) Handle(ctx context.Context, interaction *slack.Interaction) error {
	user, err := model.Query[models.User]().WhereEq("slack_id", interaction.UserID).First(ctx)
	if errors.Is(err, sql.ErrNoRows) {
		return interaction.Reply(ctx, slack.Message{
			Text: "Connect your Slack account to refund invoices.",
		})
	}
	if err != nil {
		return err
	}

	if !user.IsAdmin {
		return interaction.Reply(ctx, slack.Message{Text: "Only admins can refund invoices."})
	}

	_, err = db.Table("invoices").
		WhereEq("id", a.InvoiceID).
		Update(ctx, db.Values{"refunded_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	text := slack.Markdownf("Invoice #%d refunded by %s", a.InvoiceID, slack.Mention(interaction.UserID))

	return interaction.Update(ctx, slack.Message{Text: text})
}
```

キューワーカがSlackから送り返されたときにアクションを見つけられるよう、各アクション型の値を`bootstrap/app.go`のアプリケーションのオプションに列挙します。列挙されていないアクション型をクリックしても何も起きません。

```go
SlackActions: []slack.Action{actions.Refund{}},
```

アクションをボタンに入れると、Slackはクリックのたびにそれを送り返します。

```go
slack.Button{
	Label:   "Refund",
	Action:  actions.Refund{InvoiceID: 42},
	Style:   slack.Danger,
	Confirm: &slack.Confirm{Text: "Refund $1,200?"},
}
```

`Handle`は`error`を返し、エラーが他のジョブを失敗させるのと同じように、そのアクションのジョブを失敗させます。

メッセージはアクションのフィールドをJSONとして保存するので、ID程度に保ち、残りは`Handle`で読み込んでください。Slackが各リクエストに署名するので誰もフィールドを変更できませんが、メッセージを見られる人なら誰でもボタンをクリックできます。`Handle`では、クリックした人がアクションの行うことを行ってよいか必ず確認してください。上の`Refund`がそうしています。

アクションは[キューに入ったジョブ](queues.md)として実行されるので、アクションは[他のジョブ](queues.md#job-options)と同じ`JobOptions`メソッドを持てます。たとえば、独自のキューと数回の試行を設定できます。

```go
func (Refund) JobOptions() queue.Options {
	return queue.Options{Queue: "slack", Tries: 3}
}
```

Slackはクリックのたびにアクションの名前も送り返します。既定では、その名前は`app/actions.Refund`のように型のパッケージパスと名前なので、型を移動したり改名したりすると、すでに送ったメッセージのボタンが壊れます。アクションの名前を変える前に、古い名前を返す`ActionName`メソッドを付けてください。たとえば、`Refund`を`IssueRefund`に改名する場合。

```go
func (IssueRefund) ActionName() string { return "app/actions.Refund" }
```

> [!NOTE]
> ユーザーの`slack_id`を埋めるには、ほとんどのアプリケーションが、Slackの[`users.lookupByEmail`](https://docs.slack.dev/reference/methods/users.lookupByEmail) Web APIメソッド（`users:read.email`ボットスコープが必要）でメールから検索してユーザーにIDを保存するか、ユーザーがOAuthでSlackアカウントを接続したときに保存します。

<a name="replying-to-the-user"></a>
#### ユーザーへの返信

誰かがボタンをクリックした後、その人は何が起きたかを知りたがります。上の`Refund`アクションは2つの方法でそれを行います。その人が請求書を返金する権限を持たない場合、`Reply`を呼び、その人にしか見えないメッセージを送ります。返金が完了した場合は`Update`を呼び、ボタンを含む元のメッセージを置き換えるので、チャンネル全体が結果を見ます。

`Refund`はどちらのメソッドにもテキストだけを渡しますが、`slack.Message`はブロックも持てます。

```go
err := interaction.Update(ctx, slack.Message{
	Text:   "Invoice #42 refunded",
	Blocks: []slack.Block{slack.Section{Text: "Invoice *#42* has been refunded."}},
})
```

代わりに元のメッセージを削除するには、`interaction.Delete(ctx)`を呼びます。Slackは各クリックに対して30分以内に最大5件の応答を受け付けます。それ以降は別の通知を送ってください。

<a name="menus"></a>
#### メニュー

複数の選択肢を提供するには、`Actions`ブロックにメニューを追加するか、セクションのテキストの隣にその`Accessory`として置きます。`slack.Select`は最大100個の選択肢のドロップダウンを表示し、各選択肢は誰かが選んだときに実行するアクションを保持します。たとえば、アプリケーションが`IncidentID`と`Level`を持つ`SetPriority`アクションを定義しているとします。

```go
priority := slack.Select{Placeholder: "Set priority", Options: []slack.Option{
	{Label: "Low", Action: actions.SetPriority{IncidentID: 7, Level: "low"}},
	{Label: "High", Action: actions.SetPriority{IncidentID: 7, Level: "high"}},
}}

message := slack.Message{
	Text:   "Incident #7 opened",
	Blocks: []slack.Block{slack.Actions{Elements: []slack.Element{priority}}},
}
```

Slackには他のメニューもあります。

| メニュー | 表示するもの |
| --- | --- |
| `slack.Overflow` | 最大5個の`Options`を持つコンパクトな"⋯"ボタン。`Select`のものと同じように記述する |
| `slack.UsersSelect` | ワークスペースのユーザー。`Handle`で`interaction.SelectedUser`から選ばれたユーザーのIDを読む。 |
| `slack.ConversationsSelect` | ワークスペースのチャンネルと会話。`Handle`で`interaction.SelectedConversation`から選ばれたもののIDを読む。 |

`UsersSelect`と`ConversationsSelect`はそれぞれ1つの`Action`を受け取り、選択が行われた後に実行されます。

<a name="posting-to-your-users-workspaces"></a>
### ユーザーのワークスペースへの投稿

顧客に通知するプラットフォーム（たとえば各チームのチャンネルにデプロイメッセージを投稿する）は、各顧客のワークスペースにアプリを必要とします。各顧客はSlackのOAuthフローを通じてアプリを追加し、それによりアプリケーションはそのワークスペース用のボットトークンを得ます。

<a name="distributing-your-app"></a>
#### アプリの配布

1. アプリの設定で、**OAuth & Permissions**を開きます。**Redirect URLs**の下に、コールバックURL、たとえば`https://example.com/slack/callback`を追加します。HTTPSを使う必要があります。
2. アプリが必要とするボットトークンスコープ、たとえば`chat:write`と`incoming-webhook`を追加します。`incoming-webhook`があると、アプリを追加する人がSlackの同意画面でチャンネルを選びます。
3. **Manage Distribution**を開き、公開配布を有効にします。これで他のワークスペースはSlack Marketplaceに掲載されていなくてもアプリを追加できます。
4. **Basic Information**から**Client ID**と**Client Secret**をコピーし、`.env`ファイルに追加します。

```ini
SLACK_CLIENT_ID=1234567890.1234567890
SLACK_CLIENT_SECRET=your-client-secret
```

Laravelが両方の値を読み込み、次のセクションの`slack`関数もそれらを使うので、アプリケーションが自分でそれらを持ち回る必要はありません。

<a name="adding-the-app-to-a-workspace"></a>
#### アプリをワークスペースに追加する

2つのハンドラがアプリを追加します。1つは顧客をSlackへ送り、もう1つはSlackが顧客を送り返す先です。最初のものは[セッション](session.md)にランダムな`state`を保存し、2つ目がそれを検査するので、別のサイトが自分のワークスペースを顧客のチームに接続することはできません。

各ユーザーに`team_id`カラムがあり、teamsテーブルに`slack_channel_id`カラムと、`slack_bot_token`という名前のNULL可能な`text`カラムがあるとします。ボットトークンを持つ人なら誰でも顧客のワークスペースであなたのアプリとして投稿できるので、[そのカラムを暗号化してください](encryption.md#encrypting-model-columns)。

```go
// models/team.go
type Team struct {
	ID             int64                    `json:"id"`
	Name           string                   `json:"name"`
	SlackChannelID string                   `json:"slack_channel_id"`
	SlackBotToken  *crypt.Encrypted[string] `json:"-"`
	CreatedAt      time.Time                `json:"created_at"`
	UpdatedAt      time.Time                `json:"updated_at"`
}
```

`slack.AuthorizeURL`は、クライアントID、スコープ、stateを含むSlackの同意画面のアドレスを返します。顧客がアプリを許可した後、`slack.Install`はSlackが送り返したコードを、ワークスペースのボットトークンと顧客が選んだチャンネルと交換します。コールバックはその両方をチームに保存します。

```go
// handlers/slackapp/slackapp.go
package slackapp

import (
	"crypto/rand"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/slack"
	"go.laravel.com/web"

	"app/models"
)

func Connect(r *web.Request) *web.Response {
	state := rand.Text()

	r.Session().Put("slack.state", state)

	return web.Redirect(slack.AuthorizeURL(r, state, "chat:write", "incoming-webhook"))
}

func Callback(r *web.Request) *web.Response {
	var params struct {
		State string `json:"state"`
		Code  string `json:"code"`
	}
	if err := r.QueryInto(&params); err != nil {
		return web.Fail(err)
	}

	state, _ := r.Session().Pull[string]("slack.state")
	if state == "" || state != params.State {
		return web.Abort(http.StatusForbidden)
	}

	if params.Code == "" {
		return web.Abort(http.StatusBadRequest)
	}

	installation, err := slack.Install(r, params.Code)
	if err != nil {
		return web.Fail(err)
	}

	team, err := model.Find[models.Team](r, r.User[models.User]().TeamID)
	if err != nil {
		return web.Fail(err)
	}

	err = model.Update(r, &team, db.Values{
		"slack_channel_id": installation.Webhook.ChannelID,
		"slack_bot_token":  installation.BotToken,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings/notifications")
}
```

顧客がキャンセルすると、Slackは`code`の代わりに`error`クエリパラメータを付けて顧客を送り返すので、コールバックは`400`で応答します。

認証済みユーザー向けに、両方のハンドラを`routes/web.go`に登録し、セッションミドルウェアが有効になるようにします。

```go
// routes/web.go
route.Middleware(auth.Authenticate{}).Group(func(route *routing.Router) {
	route.Get("/slack/connect", slackapp.Connect)
	route.Get("/slack/callback", slackapp.Callback)
})
```

次に、チームの設定ページの**Add to Slack**ボタンで最初のルートへリンクします。

```html
<a href="/slack/connect">Add to Slack</a>
```

<a name="routing-to-an-installation"></a>
#### インストールへのルーティング

チームがワークスペースを接続したら、チームの`SlackRoute`メソッドを更新し、`SLACK_BOT_TOKEN`ではなくそのチーム自身のボットトークンで各通知を投稿します。`SlackBotToken`は`crypt.Encrypted[string]`なので、Laravelはモデルの読み込み時にそれを復号するため、その`Value`をルートの`Token`として渡せます。

```go
// models/team.go
func (t Team) SlackRoute() slack.Route {
	if t.SlackBotToken == nil || t.SlackChannelID == "" {
		return slack.Route{}
	}

	return slack.Route{Channel: t.SlackChannelID, Token: t.SlackBotToken.Value}
}
```

あなたのアプリを追加していないチームは空のルートを受け取るので、そのチームはSlackメッセージを受け取りません。

チームは後で別のチャンネルにメッセージを欲しがることがよくあります。設定ページで選ぶチャンネルなどです。代わりにそのチャンネルのIDを`slack_channel_id`に保存し、チームに`/invite @YourApp`でチャンネルへのアプリの招待を依頼してください。アプリが`chat:write.public`スコープを持つ場合、パブリックチャンネルに招待は不要です。

<a name="package-channels"></a>
## パッケージチャンネル

ユーザーはLaravelにチャンネルのない場所、たとえばDiscordでの通知を欲しがることがあります。パッケージがそのチャンネルを追加でき、通知はそのメッセージをメールやテキストメッセージの隣に組み立てます。

<a name="sending-through-a-package-channel"></a>
### パッケージチャンネル経由で送信する

パッケージチャンネル経由で送るには、そのチャンネルのメッセージを通知の`Channels`に追加します。Laravelはメッセージの型でチャンネルを見つけます。たとえば、`github.com/example/discord`パッケージが、`discord.Message`をWebフックURLへ送るチャンネルを提供しているとします。

```go
func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error) {
	return notification.Messages{
		Mail: mails.InvoicePaidEmail{Name: user.Name, InvoiceID: n.Invoice.ID},
		Channels: []any{
			discord.Message{Content: fmt.Sprintf("Invoice #%d is paid.", n.Invoice.ID)},
		},
	}, nil
}
```

通知対象はそのパッケージの`discord.Notifiable`インターフェイスを実装し、その`DiscordWebhookURL`メソッドがWebフックURLを返します。usersテーブルにNULL可能な`discord_webhook_url`カラムがあるとします。

```go
// models/user.go
func (u User) DiscordWebhookURL() string {
	if u.DiscordWebhook == nil {
		return ""
	}

	return *u.DiscordWebhook
}
```

組み込みのチャンネルと同様に、`DiscordWebhookURL`がURLを返す限りユーザーはDiscordメッセージを受け取ります。ユーザーに[チャンネルを選ばせる](#choosing-channels)には、オフにしたユーザーについて`Channels`からDiscordメッセージを除きます。

<a name="writing-a-channel"></a>
### チャンネルの作成

チャンネルは、名前、通知対象がそのルートを提供するために実装するメソッド、および1つのメッセージを1つのルートへ送り、プロバイダがメッセージを受け入れたら返す関数を持ちます。`notification.NewChannel`はこれら3つの部品からチャンネルを組み立てます。これはパッケージが提供するDiscordチャンネルで、各メッセージをLaravelの[HTTPクライアント](http-client.md)で投稿します。

```go
// discordパッケージはLaravel通知をDiscordウェブフックへ送る
package discord

import (
	"context"
	"errors"

	"go.laravel.com/httpclient"
	"go.laravel.com/notification"
)

// NotifiableはウェブフックURLでDiscord通知を受け取る
type Notifiable interface {
	DiscordWebhookURL() string
}

// MessageはDiscordメッセージ
type Message struct {
	Content string `json:"content"`
}

// ValidateはメッセージをDiscordの制限に対して検査する
func (m Message) Validate() error {
	if len([]rune(m.Content)) > 2000 {
		return errors.New("a Discord message holds at most 2,000 characters")
	}

	return nil
}

// Channelは各通知対象のウェブフックURLへDiscordメッセージを送る
var Channel = notification.NewChannel("discord", Notifiable.DiscordWebhookURL, send)

func send(ctx context.Context, webhookURL string, message Message) error {
	_, err := httpclient.RedactURL().JSON(message).EnsureSuccessful().Post(ctx, webhookURL)

	return err
}
```

送信関数の引数の型がチャンネルのルートとメッセージの型になります。キューに入ったジョブは両方をJSONとして保存するので、文字列や`json`タグ付きの構造体がそうであるように、JSONにエンコードでき、元に戻してデコードできる必要があります。送信関数はワーカまたは送信者の`ctx`を受け取るので、設定やアプリケーションのサービス（たとえばAPIトークン）を読めます。

メッセージ型が`Message`のように`Validate() error`メソッドを持つ場合、Laravelは通知がメッセージを組み立てるときに各メッセージでそれを呼びます。プロバイダが拒否するメッセージは、キューワーカ上ではなく、それを送るコードやテストの中で失敗します。Discordの2,000文字のようにプロバイダが文書化している制限に使ってください。

送信関数が失敗すると、エラーがtrueを返す`Permanent() bool`メソッドを持たない限り、キューに入ったジョブは再試行されます。削除されたWebフックの`404`に対して`EnsureSuccessful`が返すエラーはすでにそのメソッドを持つので、上のDiscordチャンネルは独自のコードなしで再試行を停止します。

パッケージチャンネル用に通知をキューに入れるとき、Laravelはそのチャンネルの名前（ここでは`"discord"`）をキューに入ったジョブに記録し、ワーカがどのチャンネルの送信関数を呼ぶべきかを知れるようにします。パッケージが使用された後は名前を同じに保ち、すでにキューにあるジョブが実行され続けるようにしてください。

パッケージはその`Register`メソッドでチャンネルを登録し、パッケージをインストールするすべてのアプリケーションがそれを通じて送信できるようになります。

```go
func (p *Package) Register(app *laravel.Registrar) error {
	app.NotificationChannels(Channel)

	return nil
}
```

代わりに自分のアプリケーション内でチャンネルを書く場合は、`bootstrap/app.go`のアプリケーションのオプションに列挙します（`NotificationChannels: []notification.Channel{discord.Channel}`）。2つのチャンネルが名前またはメッセージ型を共有すると、アプリケーションは起動に失敗します。

<a name="testing"></a>
## テスト

ほとんどのテストは、プロバイダが配信したことではなく、あなたのコードが通知を送ったことを確認すべきです。`notificationtest.Fake`は通知を送る代わりに記録します。クライアントを構築し、それを`notificationtest.New`に渡します。これがクライアントのアプリケーションにフェイクをインストールします。フェイクは実際の送信と同じように各メッセージを組み立て、レンダし、検証するので、テンプレートエラーや長すぎるDiscordメッセージはテストを失敗させます。

```go
package feature_test

import (
	"fmt"
	"testing"

	"go.laravel.com/model"
	"go.laravel.com/notificationtest"

	"app/models"
	"app/notifications"
	"app/tests"
)

func TestPayingAnInvoiceNotifiesTheCustomer(t *testing.T) {
	client := tests.New(t)
	sent := notificationtest.New(client)

	customer := models.User{Name: "Taylor", Email: "taylor@laravel.com"}
	if err := model.Create(client.Context(), &customer); err != nil {
		t.Fatal(err)
	}

	invoice := models.Invoice{UserID: customer.ID, Total: 120_000}
	if err := model.Create(client.Context(), &invoice); err != nil {
		t.Fatal(err)
	}

	client.Post(fmt.Sprintf("/invoices/%d/pay", invoice.ID), nil).AssertRedirectBack()

	sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
		return paid.Notification.Invoice.ID == invoice.ID && paid.Mail != nil
	})
}
```

関数は`notificationtest.Sent`を受け取ります。その`Notification`フィールドは元の通知で、その`Queued`フィールドはキューに入れられたかすぐに送られたかを示します。各チャンネルのメッセージも、以下のセクションが示すように利用できます。

フェイクのアサーションは通知の型を受け取ります。`AssertSent`と`AssertSentTo`は、各`notificationtest.Sent`を受け取る任意の関数も受け取り、それを渡すとGoがその型を推論します。上の例がそうしています。渡さない場合は、型を名指しします: `sent.AssertSentTo[notifications.InvoicePaid](&customer)`。

フェイクには次のアサーションがあり、送信済みとキュー済みの両方の通知を数えます。

| メソッド | アサートまたは返すもの |
| --- | --- |
| `AssertSent[T](match...)` | 型`T`の通知が少なくとも1回送信またはキューに入り、`match`を渡した場合は一致する |
| `AssertSentTo[T](notifiable, match...)` | 型`T`の通知がこの通知対象に送信またはキューに入り、`match`を渡した場合は一致する |
| `AssertNotSentTo[T](notifiable)` | 型`T`の通知がこの通知対象に送信またはキューに入っていない |
| `AssertSentTimes[T](count)` | 型`T`の通知がちょうど`count`の通知対象に届いた |
| `AssertNotSent[T]()` | 型`T`の通知が送信もキューもされていない |
| `AssertNothingSent()` | 通知が送信もキューもされていない |
| `Sent[T]()` | 型`T`の各`notificationtest.Sent`を、その通知とともに順に返す |

フェイクは通知対象をそのアドレスとルートで区別するので、テスト自身の`customer`はハンドラが読み込んだユーザーと一致します。キューに入れた通知はキューに入れる代わりに記録するのでテストにワーカは不要で、トランザクション内でキューに入れた通知はトランザクションがコミットするときに記録されます。

通知フェイクが有効な間、通知は[メールフェイク](mail.md#testing)や[SMSフェイク](#sending-a-text-without-a-notification)に届きません。それがなければ、それらのフェイクは通知メッセージを他のメールやテキストメッセージと並べて記録します。

<a name="testing-mail-notifications"></a>
### メール通知

ユーザーが受け取るメールを確認するには、`Mail`からレンダされたメールを読むか、それを組み立てたmailableとして`Mailable`を呼びます。ユーザーがメールを受け取っていない場合、`Mail`は`nil`です。

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	if paid.Mail == nil {
		return false
	}
	email, ok := paid.Mailable[mails.InvoicePaidEmail]()

	return ok &&
		paid.Mail.Subject == fmt.Sprintf("Invoice #%d is paid", invoice.ID) &&
		email.Name == customer.Name
})
```

<a name="testing-sms-notifications"></a>
### SMS通知

テキストメッセージを確認するには、`sms.Text`型で`Message`を呼びます。テストでユーザーに電話番号が必要で、なければLaravelはテキストをスキップし、`Message`は`false`を返します。

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	text, ok := paid.Message[sms.Text]()

	return ok && strings.Contains(text.Body, "Thanks!")
})
```

<a name="testing-slack-notifications"></a>
### Slack通知

Slackメッセージを確認するには、`slack.Message`型で`Message`を呼び、その`Text`または`Blocks`を読みます。ここで`team`は`SlackChannelID`を持つ`models.Team`です。

```go
sent.AssertSentTo(&team, func(paid notificationtest.Sent[notifications.TeamInvoicePaid]) bool {
	message, ok := paid.Message[slack.Message]()

	return ok && strings.Contains(string(message.Text), fmt.Sprintf("Invoice #%d", invoice.ID))
})
```

Slackが受け取るJSONを確認するには、通知ではなく[HTTPクライアント](http-client.md#testing)のフェイクを使い、`slack.com/api/chat.postMessage`へのリクエストのボディを読みます。

アクションをテストするには、独自の`Interaction`でその`Handle`メソッドを呼ぶとよいでしょう。`slacktest.Fake`はアクションの応答をSlackへ送る代わりに記録し、応答の`Response`フィールドを`slack.Replied`、`slack.Updated`、または`slack.Deleted`に設定します。たとえば、このテストは[`Refund`](#writing-actions)アクションが管理者ではないユーザーを断ることを確認します。

```go
func TestOnlyAdminsCanRefundInvoices(t *testing.T) {
	client := tests.New(t)
	posts := slacktest.New(client)

	// 管理者ではなく、Slack ID U0123ABCDEFを持つユーザーを作成する

	interaction := &slack.Interaction{UserID: "U0123ABCDEF", ChannelID: "C0123ABCDEF"}

	err := actions.Refund{InvoiceID: 42}.Handle(client.Context(), interaction)
	if err != nil {
		t.Fatal(err)
	}

	posts.AssertSent(func(post slack.Post) bool {
		return post.Response == slack.Replied && post.Message.Text == "Only admins can refund invoices."
	})
}
```

<a name="testing-package-channels"></a>
### パッケージチャンネル

パッケージチャンネルも同じように機能します。パッケージが定義するメッセージ型で`Message`を呼びます。

```go
sent.AssertSentTo(&customer, func(paid notificationtest.Sent[notifications.InvoicePaid]) bool {
	message, ok := paid.Message[discord.Message]()

	return ok && strings.Contains(message.Content, fmt.Sprintf("Invoice #%d", invoice.ID))
})
```
