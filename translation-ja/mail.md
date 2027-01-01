# メール

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [メーラ](#mailers)
    - [Resend](#resend)
        - [テンプレートとトピック](#transport-options)
    - [Amazon SES](#amazon-ses)
    - [フェイルオーバ](#failing-over)
    - [独自のメーラの定義](#defining-your-own-mailers)
- [Mailableの記述](#writing-mailables)
    - [メッセージ](#the-message)
- [メールビュー](#mail-views)
    - [メールコンポーネント](#mail-components)
    - [プレーンテキスト版](#plain-text-versions)
    - [レイアウトのカスタマイズ](#customizing-the-layout)
    - [コンポーネントのカスタマイズ](#customizing-the-components)
    - [メールのプレビュー](#previewing-mail)
- [メール送信](#sending-mail)
    - [受信者](#recipients)
    - [メールのキュー投入](#queueing-mail)
    - [バックグラウンドで送信する](#sending-in-the-background)
- [添付ファイル](#attachments)
    - [インライン画像](#inline-images)
- [トレースとログ](#tracing-and-logging)
- [トランスポートの作成](#writing-a-transport)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

ほとんどのアプリケーションはユーザーにメールを送ります。注文の配送確認、パスワードリセットのリンク、その他の通知です。`mail`パッケージでは、メールの種類ごとにMailableとして表します。Mailableは、`Build`メソッドが送信用のメッセージを返す型で、そのメッセージの本文にはメール[ビュー](views.md)を使います。あとはResend、Amazon SES、または[自分で作成するトランスポート](#writing-a-transport)を通じて配送します。

<a name="configuration"></a>
## 設定

メール設定では、デフォルトのメーラ、送信者、メーラ自体を指定します。まずは`.env`に次の変数を設定してください。

| 変数 | 設定内容 | デフォルト |
| --- | --- | --- |
| `MAIL_MAILER` | デフォルトのメーラ | `log` |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | 独自の送信者を指定しないすべてのメールの送信者 | `hello@example.com`、`APP_NAME`にちなんで付けられた名前 |
| `MAIL_QUEUE_CONNECTION`, `MAIL_QUEUE` | [キューに入れたメール](#queueing-mail)の送信先 | キューのデフォルト接続と、その接続のデフォルトキュー |
| `MAIL_TRIES`, `MAIL_BACKOFF` | ワーカが各[キューに入れたメール](#queueing-mail)を試す回数と、試行間の秒数（カンマ区切り） | `3`と`10,60` |
| `MAIL_LOGO_URL` | [メールヘッダ](#mail-views)に表示する画像 | なし（ヘッダには`APP_NAME`が表示される） |

<a name="mailers"></a>
### メーラ

メーラは、ResendやAmazon SESのように、メールを送る方法に付けた名前です。`MAIL_MAILER`は、送信するコードが別のメーラを指定しない限り、すべてのメールが通るメーラを選びます。Laravelには次のメーラが含まれています。

| メーラ | 説明 |
| --- | --- |
| `resend` | [ResendのAPI](#resend)で送信します。 |
| `ses` | [Amazon SES](#amazon-ses)で送信します。 |
| `log` | メールを送信せず、アプリケーションのログに書き込みます。 |
| `failover` | [フェイルオーバ](#failing-over)のとき、成功するまでメーラを順に試します。 |

`log`メーラがデフォルトなので、プロバイダを選ぶまで新しいアプリケーションは何も送信しません。ローカル開発ではこれをそのまま使ってください。各メールの送信者、受信者、件名、プレーンテキスト本文を`info`レベルに、HTML本文を`debug`レベルに記録するので、アプリケーションが送信するはずの内容を読めます。

レシートはSES、それ以外のメールはResendへ、のように、ある種類のメールだけ別のプロバイダを通したいことがあります。デフォルト以外のメーラで1通のメールを送るには、`mail.To`の代わりに`mail.Use`とメーラ名から始めます。

```go
err := mail.Use("ses").To(customer).Send(r, mails.OrderShipped{Order: order})
```

<a name="resend"></a>
### Resend

[Resend](https://resend.com)はAPIキーだけで使えるので、`log`メーラから実際のメール送信までの最短ルートです。`RESEND_API_KEY`にAPIキーを設定し、メーラを選択します。

```ini
MAIL_MAILER=resend
RESEND_API_KEY=re_123
```

<a name="transport-options"></a>
#### テンプレートとトピック

Resendはメールのデザインをホスト型テンプレートとして保存でき、受信者はトピックごとに配信を停止できます。`mail/resend`パッケージは、`resend`トランスポートだけが読むオプションとしてこの両方を提供します。メッセージの`Options`に列挙します。

```go
import (
	"go.laravel.com/mail"
	"go.laravel.com/mail/resend"
)

welcome := mail.Message{
	Subject: "Welcome to Acme",
	Options: []mail.TransportOption{
		resend.Template{
			ID:        "welcome",
			Variables: map[string]any{"CTA_LINK": "https://acme.test/start"},
		},
	},
}

changelog := mail.Message{
	Subject: "What's new in October",
	View:    "mails.changelog",
	Data:    "October",
	Options: []mail.TransportOption{resend.Topic{ID: "product-updates"}},
}
```

Resendのテンプレートが本文を用意するので、最初のメッセージには`View`、`HTML`、`Text`がありません。他のトランスポートはResendのオプションを無視するため、テンプレートのメールは本文がなくSESでは失敗します。

<a name="amazon-ses"></a>
### Amazon SES

Amazon SESで送信するには、`ses`メーラを選択します。`AWS_DEFAULT_REGION`と異なるリージョンでドメインを検証した場合は、`SES_REGION`をそのリージョンに設定します。すべてのメールに設定セットを使うために`SES_CONFIGURATION_SET`も設定できます。

```ini
MAIL_MAILER=ses
SES_REGION=eu-west-1
SES_CONFIGURATION_SET=transactional
```

`ses`メーラは`AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_SESSION_TOKEN`を読み取ります。これらがなければ、[S3ディスク](filesystem.md#aws-credentials)と同じように認証情報を探します。`AWS_PROFILE`が指すプロファイルや、EC2インスタンス、ECSタスク、EKSポッド上のサーバのIAMロールも含みます。SESは、そのサービスで検証済みのアドレスとドメインからしか送信できません。

<a name="failing-over"></a>
### フェイルオーバ

プロバイダで障害が起きたとき、フェイルオーバメーラはバックアップを通じて送信します。組み込みの`failover`メーラは`resend`、次に`ses`を試し、失敗したときは警告をログに出して次のメーラへ移ります。使うには、デフォルトメーラとして選択します。

```ini
MAIL_MAILER=failover
```

別の順序や別のメーラ間でフェイルオーバするには、`bootstrap/app.go`のオプションの[`configure`関数](configuration.md#changing-laravels-configuration)で、試すメーラを順に列挙します。

```go
// bootstrap/app.go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Mail.Failover = []string{"ses", "resend"}
}
```

<a name="defining-your-own-mailers"></a>
### 独自のメーラの定義

マーケティングメール用の2つ目のResendアカウントなど、デフォルト以外のメーラが必要になったら、`bootstrap/app.go`のオプションの`Register`関数で、送信に使う名前で登録します。`app.Env()`から認証情報を読むと、テストで`.env.testing`と`laraveltest.Env`が尊重されます。

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			app.Mailer("marketing", &resend.Transport{
				Key: app.Env().String("RESEND_MARKETING_KEY"),
			})

			return nil
		},
		// …
	}
}
```

あとは名前を指定してこのメーラから送信できます: `mail.Use("marketing").To(user).Queue(r, mails.Changelog{})`。Laravelが含まないプロバイダのメーラを追加するには、[トランスポートを作成](#writing-a-transport)してください。

<a name="writing-mailables"></a>
## Mailableの記述

Mailableは、1種類のメールを表す型で、通常はアプリケーションの`mails`パッケージに置きます。その`Build`メソッドが送信する`mail.Message`を返します。例として、アプリケーションに`Order`[モデル](models.md)があるとします。

```go
// mails/order_shipped.go
package mails

import (
	"context"
	"fmt"

	"go.laravel.com/mail"

	"app/models"
)

type OrderShipped struct {
	Order models.Order
}

func (m OrderShipped) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Order #%d has shipped", m.Order.ID),
		View:    "mails.order-shipped",
		Data:    m,
	}
}
```

`View`はメールのビューを名前で指定するので、`mails.order-shipped`は`resources/views/mails/order-shipped.html`を描画します。`Data`はビューが表示する内容です。Mailable自体を渡すと、ビューは`{{.Order.ID}}`のように各フィールドを名前で読めます。

LaravelはそのビューをメールのHTML本文として描画し、それと対応する[プレーンテキスト版](#plain-text-versions)を自動的に生成するので、2つのテンプレートを管理しなくても、メールクライアントとスパムフィルタは両方の形式を受け取ります。

メールを送るコードがMailableのフィールドを埋め、そのコードが`Send`または`Queue`を呼んだときにLaravelが`Build`を呼びます。設定を読んだりURLを組み立てたりするには、`Build`が受け取る`ctx`を使います。URLはメールのビューと同じく、`APP_URL`で始まります。

Mailableはメッセージ内で受信者や添付ファイルを自分で指定することもできます。たとえば、必ず対象のユーザーに届く請求書メールです。`To`、`CC`、`BCC`、`ReplyTo`は[アドレス](#recipients)を、`Attachments`は[添付ファイル](#attachments)を受け取ります。

```go
type InvoicePaid struct {
	User   models.User
	Number int
	PDF    []byte
}

func (m InvoicePaid) Build(ctx context.Context) mail.Message {
	return mail.Message{
		To:      []mail.Address{m.User.MailAddress()},
		Subject: fmt.Sprintf("Invoice #%d", m.Number),
		View:    "mails.invoice-paid",
		Data:    m,
		Attachments: []mail.Attachment{
			mail.AttachData(m.PDF, fmt.Sprintf("Invoice-%d.pdf", m.Number)),
		},
	}
}
```

<a name="the-message"></a>
### メッセージ

`mail.Message`はメールに関するすべてを保持し、Mailableはそのメールに必要なフィールドだけを設定します。

| フィールド | 設定内容 |
| --- | --- |
| `From` | `MAIL_FROM_ADDRESS`と`MAIL_FROM_NAME`の代わりに使う送信者。 |
| `ReplyTo` | 返信の送信先となるアドレス。 |
| `To`, `CC`, `BCC` | 受信者。送信するコードが指定した受信者に追加される。 |
| `Subject` | 件名。 |
| `View` | HTML本文を描画するビューの名前と、同じビューから生成されるテキスト本文。 |
| `Data` | `View`と`TextView`が表示する内容。 |
| `TextView` | 生成されたものの代わりにテキスト本文を描画する[`.txt`ビュー](#plain-text-versions)の名前。 |
| `HTML` | `View`を持たないメール用に、自分で組み立てたHTML本文（たとえばMarkdownレンダラで生成したもの）。 |
| `Text` | 生成されたものの代わりに使うプレーンテキスト本文。`Text`を指定して`View`がなければ、メールはテキスト本文だけを持ちます。 |
| `Attachments` | [添付するファイル](#attachments)。 |
| `Inline` | コンテンツIDで指定する[インライン画像](#inline-images)。 |
| `Headers` | `List-Unsubscribe`のようなカスタムヘッダ。 |
| `Tags` | プロバイダがメールと一緒に保存する名前と値。フィルタやWebhookに使う。 |
| `Options` | [Resendテンプレート](#transport-options)のような、プロバイダ1つ分のオプション。 |

`mail.Message`もまたMailableなので、型を定義せずに簡単な1回限りのメールを送れます。たとえば夜間のインポートが終わったことを運用チームに知らせるメモなどです。

```go
err := mail.To(mail.Addr("ops@example.com")).Send(ctx, mail.Message{
	Subject: "Import finished",
	Text:    "The nightly import finished.",
})
```

<a name="mail-views"></a>
## メールビュー

メールビューは`resources/views`にある`html/template`ファイルで、アプリケーションの他の[ビュー](views.md)と同じです。`mail::layout`を描画すると、メールはLaravelのレスポンシブなレイアウトで包まれ、ロゴまたは`APP_NAME`を`APP_URL`にリンクしたヘッダと、フッタが付きます。メールの本文はレイアウトの`content`ブロックに置きます。

```html
<!-- resources/views/mails/order-shipped.html -->

{{template "mail::layout" .}}

{{define "content"}}
<h1>Your order shipped</h1>
<p>
    Thanks for shopping with us! We've packed up order #{{.Order.ID}} and handed it
    to the carrier.
</p>
<p>
    Use the tracking link below for the latest updates. It may take a few hours for
    the first scan to appear.
</p>

{{template "mail::panel" (render "delivery" .)}}

{{template "mail::button" (dict
    "Label" "Track your order"
    "URL" (route "orders.show" "order" .Order.ID)
)}}
{{end}}

{{define "delivery"}}<strong>Estimated delivery</strong><br>{{.Order.ETA}}{{end}}
```

メールはジョブやコマンドから送られることが多いので、ハンドラがメールを送る場合でも、メールビューはリクエストなしで描画されます。`route`、`url`、`config`は引き続き使え、それらのURLは`APP_URL`で始まります。`old`、`csrfField`、`session`のようにリクエストを読む関数は描画を失敗させます。

ヘッダにロゴを表示するには、`MAIL_LOGO_URL`に公開URLを設定します。高さ64ピクセル、幅最大400ピクセルのPNGを使ってください。GmailとOutlookはSVG画像を表示しないためです。

<a name="mail-components"></a>
### メールコンポーネント

![配送予定日の範囲と「Track your order」ボタンを含む注文発送メール](images/mail-order-shipped.webp)

Laravelの組み込みメールコンポーネントは、ほとんどのアプリケーションに合うクリーンでモダンなデザインをメールに与え、メール用HTMLやインラインスタイルとの格闘から解放してくれます。各コンポーネントは値1つを受け取るので、ボタンには`dict`で設定を渡し、内容を包むコンポーネントには上の例のように`render`で自分のブロックを渡します。

| コンポーネント | 表示内容 |
| --- | --- |
| `{{template "mail::button" (dict "Label" "Pay" "URL" .URL)}}` | ボタン風のリンク：黒、または`"Secondary" true`を加えると枠付きの白。位置は`"Align" "center"`または`"Align" "right"`で動かせる。 |
| `{{template "mail::panel" (render "eta" .)}}` | 内容を区切る枠。 |
| `{{template "mail::table" (render "items" .)}}` | HTMLの`<table>`のラッパ。 |
| `{{template "mail::subcopy" (render "link" .)}}` | 本文の下に置く補足。`subcopy`ブロックに置く。 |
| `{{template "mail::header"}}` | `mail::layout`が表示するヘッダ行。 |
| `{{template "mail::footer" "Acme Inc."}}` | `mail::layout`が表示するフッタ。 |

`render`は、渡した値でビュー自身の`{{define}}`ブロックの1つを実行し、そのブロックのHTMLを返します。たとえば、テーブルが包むブロックは注文の商品をループできます。

```html
{{template "mail::table" (render "items" .)}}

{{define "items"}}
<table>
<tr><th>Item</th><th>Qty</th><th>Amount</th></tr>
{{range .Order.Items}}<tr><td>{{.Name}}</td><td>{{.Qty}}</td><td>{{.Amount}}</td></tr>{{end}}
</table>
{{end}}
```

`mail::layout`には次のブロックがあります。

| ブロック | 内容 | デフォルト |
| --- | --- | --- |
| `content` | メールの本文 | 空 |
| `subcopy` | ボタンのURLのような補足 | 空 |
| `header` | ヘッダ行 | `{{template "mail::header"}}` |
| `footer` | フッタ | `© {{config.App.Name}}. All rights reserved.` |
| `head` | `<head>`内の追加タグ | 空 |

レイアウトはアプリケーションの名前、URL、ロゴを`config`で読み出し（たとえば`{{config.App.Name}}`）、自分のメールビューでも同じことができます。

<a name="plain-text-versions"></a>
### プレーンテキスト版

メールをプレーンテキストで読む人もいますし、スパムフィルタはテキスト本文があるメールをより信用します。Laravelはすべてのメールにテキスト本文を生成します。ビューを簡略化したコンポーネントのマークアップでもう一度描画し、そのHTMLをプレーンテキストに変換します。上の注文メールはこうなります。

```text
Acme: https://acme.test

Your order shipped
==================

Thanks for shopping with us! We've packed up order #42 and handed it to the carrier.

Use the tracking link below for the latest updates. It may take a few hours for the first scan to appear.

    Estimated delivery
    November 27–30

Track your order: https://acme.test/orders/42

© Acme. All rights reserved.
```

2回目の描画では`isText`がtrueなので、自分のビューはテキストに置けないマークアップを省けます。たとえば`{{if not isText}}<img src="https://acme.test/images/hero.png" alt="">{{end}}`です。

テキスト本文を自分で書きたい場合は、同じ名前の`.txt`ビュー（たとえば`resources/views/mails/order-shipped.txt`）を追加し、メッセージの`TextView`に`mails.order-shipped`を設定します。`text/template`はファイルを描画し、エスケープを何もしないので、`&`と`<`はそのまま表示されます。

```text
Your order #{{.Order.ID}} shipped, and arrives {{.Order.ETA}}.

Track it at {{route "orders.show" "order" .Order.ID}}
```

ビューをまったく必要としないテキスト本文には、メッセージの`Text`を設定します。

<a name="customizing-the-layout"></a>
### レイアウトのカスタマイズ

すべてのメールに同じフッタ、ヘッダ、追加CSSを持たせるには、自分のベースビューを書きます。`mail::layout`を描画し、変更したいブロックを定義します。

```html
<!-- resources/views/mails/base.html -->

{{template "mail::layout" .}}

{{define "footer"}}{{template "mail::footer" (render "preferences" .)}}{{end}}

{{define "preferences"}}Acme Inc. · <a href="{{url "/settings/email"}}">Email preferences</a>{{end}}

{{define "head"}}<style>.content h1 { font-size: 20px; }</style>{{end}}
```

次に、`mail::layout`の代わりに自分のベースビューを描画します。

```html
<!-- resources/views/mails/order-shipped.html -->

{{template "mails.base" .}}

{{define "content"}}
<h1>Your order shipped</h1>

{{template "mail::button" (dict
    "Label" "Track your order"
    "URL" (route "orders.show" "order" .Order.ID)
)}}
{{end}}
```

1通のメールだけブロックを変えるには、そのメールのビューで定義します。生成されるテキスト本文もあなたのブロックを使います。`head`ブロックのCSSで変更できるのは、見出し、段落、リンク、リスト、テーブルのスタイルです。`<style>`ブロックを無視するメールクライアントがあるため、コンポーネントはスタイルをインラインで設定しており、コンポーネントの色は変更できません。それを変えるには、[コンポーネントをコピー](#customizing-the-components)してください。

<a name="customizing-the-components"></a>
### コンポーネントのカスタマイズ

コンポーネントやレイアウト自体を変えるには、Laravelのビューを`resources/views/vendor/mail/`にコピーして、コピーを編集します。`vendor:publish`コマンドはコンポーネントを1つ（たとえばボタン）コピーします。

```shell
laravel vendor:publish mail button
```

コンポーネント名を付けずにコマンドを実行すると、すべてのコンポーネントとレイアウトをコピーします。その後Laravelは、メールがそのコンポーネントを使う箇所すべてで（Laravel自身のパスワードリセットメールや認証メールも含む）あなたのコピーを描画し、コピーしなかったものにはLaravel自身のビューを使い続けます。

| Laravelのビュー | 自分のコピー |
| --- | --- |
| `mail::button` | `resources/views/vendor/mail/button.html` |
| `mail::layout` | `resources/views/vendor/mail/layout.html` |

各コンポーネントのビューには`{{if isText}}`の分岐があり、テキスト描画用のコンポーネントのマークアップ（たとえばボタンのラベルとURL）を書き出します。コンポーネントのHTMLを変えるときは、この分岐を残してください。

<a name="outlook"></a>
> [!NOTE]
> `html/template`はHTMLコメントを除去するため、Outlookの条件付きコメント（`<!--[if mso]>...<![endif]-->`）を出力するには`{{mso ...}}`を使います。`mso`はエスケープされていないマークアップを書き出すので、ビューに書いたリテラル文字列だけを渡し、ユーザーデータは決して渡さないでください。

<a name="previewing-mail"></a>
### メールのプレビュー

メールをデザインしながら、送信せずにブラウザでプレビューできます。`mail.Render`はトランスポートが受け取るはずの`*mail.Email`を返すので、ローカル環境だけで登録するルートからメールのHTMLを返せます。

```go
// handlers/mailpreview/mailpreview.go
package mailpreview

import (
	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/mails"
	"app/models"
)

func OrderShipped(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	email, err := mail.Render(r, mails.OrderShipped{Order: order})
	if err != nil {
		return web.Fail(err)
	}

	return web.HTML(email.HTML)
}
```

<a name="sending-mail"></a>
## メール送信

Mailableを送るには、`mail.To`で受信者を指定し、`Queue`または`Send`を呼びます。ほとんどのハンドラはメールをキューに入れるべきです。そうすればレスポンスがメールプロバイダを待たず、失敗した送信はキューワーカがリトライできます。たとえば、次のハンドラは注文を発送し、顧客にメールを送ります。

```go
package orders

import (
	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/mails"
	"app/models"
)

func Ship(r *web.Request) *web.Response {
	order, err := model.FromRoute[models.Order](r)
	if err != nil {
		return web.Fail(err)
	}

	customer, err := model.Find[models.User](r, order.UserID)
	if err != nil {
		return web.Fail(err)
	}

	// 注文を発送する

	if err := mail.To(customer).Queue(r, mails.OrderShipped{Order: order}); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("orders.show", &order)
}
```

[キューに入ったジョブ](queues.md)、[コマンド](console.md)、またはアプリケーションのより深い場所にある関数も、このハンドラと同じようにメールを送りますが、`r`の代わりに受け取った`ctx`を渡します。

どちらのメソッドも返る前にメールを描画してチェックするので、描画に失敗するビュー、無効なアドレス、受信者の不足は、何かがメールプロバイダに届く前に呼び出し元でエラーを返します。

- **`Queue`** は描画済みのメールを[キュー](#queueing-mail)にプッシュし、キューワーカが配信するのを待たずにすぐ返ります。リトライはクラッシュやデプロイをまたいで生き残ります。
- **`Send`** はメールをすぐに配信し、プロバイダの返答を待ち、プロバイダが受け付けなければそのエラーを返します。Laravelは失敗した送信をリトライしないので、`Send`はコマンドか、自前でリトライするジョブで使ってください。

```go
err := mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
```

Mailableが[`InvoicePaid`](#writing-mailables)のようにメッセージ内で受信者を既に指定している場合は、`mail.To`を省いて、Mailableを直接`mail.Queue`または`mail.Send`に渡せます。

```go
err := mail.Queue(r, mails.InvoicePaid{User: user, Number: 42, PDF: pdf})
```

<a name="recipients"></a>
### 受信者

`To`、`CC`、`BCC`は、`MailAddress`メソッドを持つ任意の数の値を受け取ります。`mail.Address`も含みます。`User`モデルに`models/user.go`でこのメソッドを与え、ユーザーを直接渡せるようにします。

```go
// models/user.go
func (u User) MailAddress() mail.Address {
	return mail.Address{Name: u.Name, Email: u.Email}
}
```

メールを受け取る他のモデルにも独自の`MailAddress`メソッドを与えてください。たとえば、請求書を請求先アドレスで受け取るチームです。リテラルのメールアドレスには`mail.Addr(email, name...)`を使うと`mail.Address`を組み立てます。各呼び出しは受信者を追加して新しいメーラを返すので、呼び出しを連鎖させたり、メーラを保持して同じ相手に複数のメールを送ったりできます。

```go
mail.To(user)
mail.To(mail.Addr("taylor@laravel.com", "Taylor Otwell"))
mail.To(
	mail.Addr("taylor@laravel.com"),
	mail.Addr("james@laravel.com"),
)
mail.To(user).
	CC(mail.Addr("sales@example.com")).
	BCC(mail.Addr("audit@example.com"))
```

サインイン中のユーザーは`*models.User`で同じメソッドを持つので、ハンドラから直接送れます。例として、アプリケーションが`Welcome`Mailableを定義しているとします。

```go
func ResendWelcome(r *web.Request) *web.Response {
	if err := mail.To(models.CurrentUser(r)).Queue(r, mails.Welcome{}); err != nil {
		return web.Fail(err)
	}

	return web.Text("We've sent the welcome email again.")
}
```

<a name="queueing-mail"></a>
### メールのキュー投入

`Queue`は[キューワーカ](queues.md#running-the-worker)からメールを送り、プロバイダが失敗したときはワーカがリトライします。キューに入れたメールは、`MAIL_QUEUE_CONNECTION`と`MAIL_QUEUE`が指定する接続とキューへ送られます。`Queue`を呼ぶ前に、メールの遅延とジョブの送り先を選べます。上の`Ship`ハンドラでは。

```go
err := mail.To(customer).
	Delay(10*time.Minute).
	OnConnection("redis").
	OnQueue("mail").
	Queue(r, mails.OrderShipped{Order: order})
```

ワーカはキューに入れた各メールの送信を3回試みます。2回目の前に10秒、3回目の前に1分待ちます。メールプロバイダがそれより長く停止していると、メールは[失敗したジョブ](queues.md#failed-jobs)になり、顧客には届きません。もっと長く試し続けるには、`.env`で`MAIL_TRIES`と`MAIL_BACKOFF`を設定します。これらの変数は、Laravelが送るパスワードリセットメールや認証メールを含む、すべてのキューに入れたメールに適用されます。

```ini
MAIL_TRIES=8
MAIL_BACKOFF=10,60,600
```

これらの値では、ワーカは残りの各試行の前に10秒、1分、10分と待ちます。1通のメールだけ別の値にするには、キューに入れる前に`Tries`と`Backoff`を呼びます。

```go
err := mail.To(customer).
	Tries(5).
	Backoff(30*time.Second, 5*time.Minute).
	Queue(r, mails.OrderShipped{Order: order})
```

メールの内容はキューに入れた時点で確定するので、遅延したメールはその時点の注文を表示します。送信時点のデータを表示する必要があるメールは、データを読み込んで`Send`を呼ぶ[ジョブ](queues.md)を自分でディスパッチします。

```go
// jobs/send_delivery_update.go
package jobs

import (
	"context"

	"go.laravel.com/mail"
	"go.laravel.com/model"

	"app/mails"
	"app/models"
)

type SendDeliveryUpdate struct {
	OrderID int64
}

func (j SendDeliveryUpdate) Handle(ctx context.Context) error {
	order, err := model.Find[models.Order](ctx, j.OrderID)
	if err != nil {
		return err
	}

	customer, err := model.Find[models.User](ctx, order.UserID)
	if err != nil {
		return err
	}

	return mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
}
```

<a name="sending-in-the-background"></a>
### バックグラウンドで送信する

メールプロバイダを待たず、キューワーカも動かさずにメールを送りたい場合は、[バックグラウンド作業](context.md#background-work)として送ります。上の`Ship`ハンドラでは、ハンドラはプロバイダを待たずに返ります。

```go
r.Background(func(ctx context.Context) error {
	return mail.To(customer).Send(ctx, mails.OrderShipped{Order: order})
})

return web.RedirectRoute("orders.show", &order)
```

[トランザクション](database.md#transactions)の中では、バックグラウンド送信はトランザクションのコミット後に始まり、ロールバックすると破棄されます。Laravelは失敗した送信を報告し、サーバはシャットダウン時にバックグラウンド送信の完了を待ちます。ただしバックグラウンド作業はどこにも保存されないので、失敗した送信はリトライされず、クラッシュするとメールは失われます。必ず届けたいメールには[`Queue`](#queueing-mail)を使ってください。

> [!NOTE]
> `Queue`は、ディスパッチする前にアクティブな[データベーストランザクション](database.md#transactions)がコミットされるのを自動的に待ちますが、`Send`はすぐに配信します。トランザクションの中で`Send`を呼ぶ場合は、[`db.AfterCommit`](database.md#after-commit-work)で包んでください。

<a name="attachments"></a>
## 添付ファイル

メールにファイルを添付するには、メッセージの`Attachments`に列挙します。たとえば、次のMailableはアプリケーションがレンダリングした請求書PDFと、利用規約を添付します。

```go
type InvoicePaid struct {
	Number int
	PDF    []byte
}

func (m InvoicePaid) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: fmt.Sprintf("Invoice #%d", m.Number),
		View:    "mails.invoice-paid",
		Data:    m,
		Attachments: []mail.Attachment{
			mail.AttachData(m.PDF, fmt.Sprintf("Invoice-%d.pdf", m.Number)),
			mail.AttachFile("resources/terms.pdf"),
		},
	}
}
```

ファイルはメモリ、アプリケーション自身のファイル、ストレージディスク、Webのいずれからでも取り込めます。Laravelにはそれぞれの出所ごとに関数があります。

| 関数 | 添付するもの |
| --- | --- |
| `AttachData(data, name)` | メモリに既にあるバイト列。アプリケーションが生成したPDFなど。 |
| `AttachUpload(upload, name)` | 現在のリクエストで訪問者が[アップロード](requests.md#files)したファイル。 |
| `AttachFile(path)` | アプリケーションに同梱したファイル。相対パスはアプリケーションのベースパスからの相対です。 |
| `AttachDisk(disk, name)` | ディスク名で指定する、アプリケーションの[ストレージディスク](filesystem.md)（S3など）上のファイル。 |
| `AttachFS(fsys, name)` | 埋め込みファイルを含む、任意の`fs.FS`内のファイル。 |
| `AttachURL(url)` | HTTPS URLにあるファイル。Resendは自分で取得し、他のトランスポートはダウンロードします。 |

メールの添付ファイルは合計25 MiBまでです。どの添付にも`As`と`WithMime`を連鎖させて、受信者が見るファイル名とコンテンツタイプを設定できます。デフォルトでは、名前はパスまたはURLの最後の部分で、コンテンツタイプは名前の拡張子に従います。たとえば`Contract.pdf`なら`application/pdf`です。

```go
mail.AttachURL("https://acme.test/guides/onboarding").
	As("Onboarding.pdf").
	WithMime("application/pdf")
```

`AttachFile`、`AttachDisk`、`AttachFS`、`AttachURL`はメールを送るときにファイルを読みます。キューに入れたメールのジョブはそれらのファイルがどこにあるかだけを保存するので、ワーカがメールを送るときにもファイルが存在していなければなりません。また`Queue`は、ジョブが保存できない`AttachFS`からの添付ではエラーを返します。`AttachData`と`AttachUpload`は例外で、ジョブがバイト列を保持します。

Laravelはレスポンスを送った後にアップロードファイルを削除するので、`AttachUpload`は`Send`または`Queue`を呼んだ時点でファイルを読みます。コンテンツタイプは、訪問者のブラウザの申告を信じず、ファイルの内容から検出します。たとえば、次のハンドラはユーザーがアップロードした署名済みコントラクトのコピーをメールで送ります。

```go
func StoreContract(r *web.Request) *web.Response {
	var form struct {
		Contract *web.Upload `json:"contract"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}
	if form.Contract == nil {
		return web.Invalid("contract", "Choose the signed contract to upload.")
	}

	err := mail.To(models.CurrentUser(r)).Queue(r, mail.Message{
		Subject:     "Your signed contract",
		Text:        "Here's a copy of the contract you signed.",
		Attachments: []mail.Attachment{mail.AttachUpload(form.Contract, "Contract.pdf")},
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

ファイル名は訪問者のブラウザが決めるので、添付には自分で付けた名前（`Contract.pdf`など）を渡すか、訪問者の名前を残すには`contract.Name`を渡してください。ジョブはワーカがメールを送るまでファイル全体を保持するので、大きなファイルでは[アップロードを保存](requests.md#keeping-uploaded-files)してワーカから届くディスクに置き、代わりに`AttachDisk`で添付します。メールとすべてのリトライが送られるまでファイルがディスクに残るようにし、古い添付はストレージのライフサイクルルールや[スケジュールタスク](scheduling.md)で掃除してください。

<a name="inline-images"></a>
### インライン画像

画像を添付ファイルではなくメール内に表示するには、メッセージの`Inline`にコンテンツIDをキーとして入れます。

```go
mail.Message{
	Subject: "Welcome to Acme",
	View:    "mails.welcome",
	Inline:  map[string]mail.Attachment{"logo": mail.AttachFile("resources/images/logo.png")},
}
```

するとビューは`cid:`URLとその同じコンテンツIDで画像を表示します。

```html
<img src="cid:logo" alt="Acme">
```

<a name="tracing-and-logging"></a>
## トレースとログ

アプリケーションが[トレースを書き出す](tracing.md)とき、Laravelは各メールを`mail.render`スパンと`mail.send`スパンでトレースし、それらは送信元のリクエスト、コマンド、ジョブのスパンの中に置きます。スパンはMailableの型、メーラ、トランスポート、メールのID、受信者数を持ちますが、アドレス、件名、本文は決して持ちません。ResendとSESのメーラはLaravelの[HTTPクライアント](http-client.md)を使うので、各`mail.send`スパンにはプロバイダへのリクエストの子スパンが含まれ、[HTTPクライアントのフェイク](http-client.md#testing)がテストでそれらのリクエストを横取りします。送信が成功するたびに、`debug`レベルでメーラ、メールのID、Mailableの型を記した`mail sent`行も書き出されます。

<a name="writing-a-transport"></a>
## トランスポートの作成

Postmarkなど別のプロバイダでメールを配信するには、トランスポートを書きます。トランスポートは`Send(ctx, *mail.Email) error`メソッドを持つ任意の型です。たとえば、次のPostmarkトランスポートはLaravelの[HTTPクライアント](http-client.md)を使うので、HTTPクライアントのフェイクでテストできます。

```go
// mails/postmark.go
package mails

import (
	"context"
	"strings"

	"go.laravel.com/httpclient"
	"go.laravel.com/mail"
)

type Postmark struct {
	Token string
}

func (p Postmark) Send(ctx context.Context, email *mail.Email) error {
	var to []string
	for _, address := range email.To {
		to = append(to, address.String())
	}

	_, err := httpclient.Header("X-Postmark-Server-Token", p.Token).
		JSON(map[string]any{
			"From":     email.From.String(),
			"To":       strings.Join(to, ","),
			"Subject":  email.Subject,
			"HtmlBody": email.HTML,
			"TextBody": email.Text,
		}).
		EnsureSuccessful().
		Post(ctx, "https://api.postmarkapp.com/email")

	return err
}
```

トランスポートが受け取るメールは、Laravelが描画してチェック済みのものです。生のメッセージを受け取るプロバイダには、`email.MIME(ctx)`が添付ファイル付きのメールをMIME形式で返します。プロバイダのエラーは`Send`から返してください。そうすればメールを送ったコードが受け取り、キューワーカが失敗した配信をリトライします。`EnsureSuccessful`から返る`4xx`応答のうち、`408`、`409`、`429`以外は、同じリクエストを繰り返しても同じ拒否を受け取るだけなので、キューに入れたメールはリトライせず即座に失敗します。

トランスポートをメーラとして登録するには、`bootstrap/app.go`のオプションの`Register`関数で、`MAIL_MAILER`が選ぶ名前で登録します。この例は`app.Env()`を通じて`POSTMARK_TOKEN`変数からAPIトークンを読みます。

```go
// bootstrap/app.go
func Options() laravel.Options {
	return laravel.Options{
		Register: func(app *laravel.Registrar) error {
			app.Mailer("postmark", mails.Postmark{
				Token: app.Env().String("POSTMARK_TOKEN"),
			})

			return nil
		},
		// …
	}
}
```

次にメーラを選択し、`.env`でトークンを用意します。

```ini
MAIL_MAILER=postmark
POSTMARK_TOKEN=pm_123
```

Laravelの組み込みメーラ（`ses`など）の名前でメーラを登録すると、Laravelのメーラが置き換わります。[パッケージ](packages.md)で再利用可能なトランスポートを配布する場合は、代わりにパッケージの`Register`メソッドで`app.Mailer("postmark", transport)`を使ってメーラを追加します。同じ名前のアプリケーション自身のメーラが優先されます。

カスタムトランスポートは、Resendのテンプレートやトピックのように、プロバイダ固有のオプションも定義できます。オプションは、`TransportOption`メソッドがその名前を返す型です。キューに入れたメールはオプションをJSONとして保持するので、オプションの型はJSONにエンコードできる必要があります。

```go
type MessageStream struct {
	ID string `json:"id"`
}

func (MessageStream) TransportOption() string { return "postmark.message_stream" }
```

メッセージの`Options`にオプションを列挙し、トランスポートの`Send`の中で、メールの`Option`メソッドで読み取ります。このメソッドはメールにそのオプションがあるかどうかも返します。

```go
// メッセージを組み立てるとき
mail.Message{
	Subject: "Product updates",
	View:    "mails.updates",
	Options: []mail.TransportOption{MessageStream{ID: "broadcast"}},
}

// PostmarkのSendの中
stream, ok, err := email.Option[MessageStream]()
if err != nil {
	return err
}
if !ok {
	stream.ID = "outbound"
}
```

<a name="testing"></a>
## テスト

メールを送るコードをテストするときは、プロバイダに届かずに、どのメールを誰に送ったかを知りたいはずです。`mailtest.New`はテストのアプリケーションに、メールを送信せず記録するフェイクメーラを与えます。フェイクは各Mailableを描画されたメールと一緒に保持するので、検証ではビューだけでなくMailableのフィールドもチェックでき、描画に失敗するビューはテストを失敗させます。

```go
package feature_test

import (
	"strings"
	"testing"

	"go.laravel.com/mail"
	"go.laravel.com/mailtest"

	"app/mails"
	"app/tests"
)

func TestShippingAnOrderEmailsTheCustomer(t *testing.T) {
	client := tests.New(t)
	emails := mailtest.New(client)

	// ユーザーと注文42を作成する

	client.Post("/orders/42/ship", nil).AssertRedirect("/orders/42")

	emails.AssertQueued(func(m mails.OrderShipped, email mail.QueuedEmail) bool {
		return m.Order.ID == 42 && email.HasTo("taylor@laravel.com")
	})
}
```

`Send`は送信済み、`Queue`はキュー済みとして数えられます。フェイクはキューに入れる代わりにキューに入れたメールを記録するので、テストにワーカは不要です。検証メソッドはMailableの型と、Mailableとメールを受け取る任意の関数を取ります。関数を渡すと、Goが型を関数の第1引数から推論します。

| メソッド | 検証または返す内容 |
| --- | --- |
| `AssertSent[T](match...)`, `AssertQueued[T](match...)` | 型`T`のMailableが送信またはキュー投入され、`match`を渡したときは一致した |
| `AssertSentTimes[T](count)`, `AssertQueuedTimes[T](count)` | 型`T`のMailableがちょうど`count`個、送信またはキュー投入された |
| `AssertNotSent[T]()` | 型`T`のMailableは送信もキュー投入もされなかった |
| `AssertNothingSent()` | メールは送信もキュー投入もされなかった |
| `Sent[T]()`, `Queued[T]()` | 型`T`の送信またはキュー投入された各Mailableとそのメールを順に返す |
| `Emails()`, `QueuedEmails()` | 送信またはキュー投入されたすべてのメールを順に返す |

マッチ関数に渡されるメールは、トランスポートが読むフィールド（`Subject`、`HTML`、`Text`、`Attachments`など）を持ち、`HasTo`、`HasCC`、`HasBCC`メソッドで受信者を確認できます。

```go
emails.AssertSent(func(m mails.OrderShipped, email *mail.Email) bool {
	return m.Order.ID == 42 &&
		email.HasTo("taylor@laravel.com") &&
		email.HasCC("sales@example.com") &&
		email.Subject == "Order #42 has shipped" &&
		strings.Contains(email.HTML, "Track your order")
})
```

キューに入れたメールでは、`AssertQueued`のマッチ関数は`mail.QueuedEmail`を受け取ります。これは`Connection`、`Queue`、`Delay`も保持し、これらはメールのキュー投入時に指定したものです。空の`Connection`や`Queue`はデフォルトを意味します。

```go
emails.AssertQueued(func(m mails.OrderShipped, email mail.QueuedEmail) bool {
	return email.Connection == "redis" && email.Queue == "mail" && email.Delay == 10*time.Minute
})
```

ルートを通さずにMailable単体をテストするには、`mail.Render`で描画し、返されたメールを検査します。

```go
email, err := mail.Render(client.Context(), mails.OrderShipped{Order: order})
if err != nil {
	t.Fatal(err)
}

if !strings.Contains(email.Text, "We've packed up order #42") {
	t.Errorf("text body = %q", email.Text)
}
```
