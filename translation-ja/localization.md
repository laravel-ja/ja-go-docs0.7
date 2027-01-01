# ローカライゼーション

- [イントロダクション](#introduction)
- [設定](#configuration)
- [翻訳の作成](#writing-translations)
- [テキストの翻訳](#translating-text)
    - [プレースホルダの置き換え](#replacing-placeholders)
    - [複数形](#plurals)
    - [テンプレート内での翻訳](#translating-in-templates)
- [リクエストの言語の選択](#choosing-the-language-of-a-request)
- [Laravelのメッセージの翻訳](#translating-laravels-messages)
- [バリデーションメッセージ](#validation-messages)
    - [フィールドラベルの翻訳](#translating-field-labels)
- [キューのジョブとメール](#queued-jobs-and-emails)
    - [受信者の言語で書く](#recipient-languages)
- [パッケージの翻訳](#package-translations)

<a name="introduction"></a>
## イントロダクション

> [!NOTE]
> デフォルトでは、新しいLaravelアプリケーションは`lang`ディレクトリを含みません。言語を追加したり、Laravelの組み込みメッセージを翻訳したりする準備ができたら、ディレクトリを作成するか、`laravel lang:publish`コマンドを実行してください。

Laravelのローカライゼーション機能は、さまざまな言語で文字列を取得する便利な方法を提供し、ページのテキスト、バリデーションエラー、通知、メールなど、アプリケーション全体で複数の言語をサポートできるようにします。

翻訳文字列は、アプリケーションの`lang`ディレクトリ内のJSONファイルに保存されます。アプリケーションがサポートする各言語には、対応するJSONファイルがあります。

```text
lang/
    es.json
    fr.json
```

各ファイルは、アプリケーションが表示する英語のテキストをその翻訳に対応付けます。たとえば、`lang/es.json`はスペイン語の翻訳を定義します。

```json
{
    "Dashboard": "Tablero",
    "Welcome back, :name!": "¡Bienvenido de nuevo, :name!"
}
```

次に、`lang.Get`で翻訳された文字列を取得します。英語のテキストがキーも兼ねているため、翻訳がない文字列も英語で書かれたとおりに表示されます。

```go
import "go.laravel.com/lang"

title := lang.Get(r, "Dashboard")
```

<a name="configuration"></a>
## 設定

アプリケーションのデフォルト言語は`en`です。これと、翻訳が存在しない場合にLaravelがフォールバックする言語は、`.env`ファイルで変更できます。

```ini
APP_LOCALE=en
APP_FALLBACK_LOCALE=en
```

翻訳は、[ビュー](views.md)と同様に、アプリケーションのバイナリにコンパイルされます。`lang:publish`が自動で作成する`lang/lang.go`にファイルを埋め込みます。

```go
// lang/lang.go
package lang

import "embed"

//go:embed *.json
var Files embed.FS
```

次に、`bootstrap/app.go`の`Translations`オプションで登録します。

```go
import "app/lang"

func Options() laravel.Options {
	return laravel.Options{
		// …

		Translations: lang.Files,
	}
}
```

<a name="writing-translations"></a>
## 翻訳の作成

各ファイルには言語にちなんだ名前を付けます。たとえば`es.json`、`fr.json`、ブラジルポルトガル語なら`pt_BR.json`です。英語の文字列を（プレースホルダや句読点も含めて）そのままキーにし、翻訳した文字列を値にします。

```json
{
    "Dashboard": "Tablero",
    "Your order has shipped.": "Tu pedido ha sido enviado."
}
```

現在の言語にテキストの翻訳がない場合、または翻訳が空の場合は、Laravelは地域部分を除いた言語を探すので、`pt_BR`は`pt.json`を参照し、次に`APP_FALLBACK_LOCALE`を参照します。どのファイルもテキストを翻訳していない場合、Laravelは英語のテキストをそのまま使います。

Laravelはアプリケーションの起動時に翻訳ファイルを読み込みます。[デバッグモード](configuration.md#debug-mode)が有効な間は、ファイルを編集すると再び読み込まれるため、サーバを再起動する必要はありません。ファイルが有効でない場合、起動に失敗し、そのファイル名を示すエラーが出力されます。

<a name="translating-text"></a>
## テキストの翻訳

[コンテキスト](context.md)と英語のテキストを`lang.Get`に渡すと、現在の言語で取得できます。ハンドラでは、コンテキストはリクエストの`r`です。ジョブ、コマンド、またはMailableでは、Laravelが渡す`ctx`です。次のハンドラは、プロフィールを保存した後に翻訳されたステータスメッセージをフラッシュします。

```go
import (
	"go.laravel.com/lang"
	"go.laravel.com/web"
)

func Update(r *web.Request) *web.Response {
	// プロフィールを保存

	r.Session().Flash("status", lang.Get(r, "Your profile has been saved."))

	return web.Redirect("/profile")
}
```

<a name="replacing-placeholders"></a>
### プレースホルダの置き換え

`:`を先頭に付けてプレースホルダを翻訳文字列に定義できます（例：`:name`）。`lang.Get`で翻訳を取得するときは、各プレースホルダの名前と値をテキストの後に続けて渡します。

```go
greeting := lang.Get(r, "Welcome back, :name!", "name", user.Name)
```

先頭を大文字にしたプレースホルダ（`:Name`など）は値の最初の文字を大文字にし、すべて大文字のプレースホルダ（`:NAME`など）は値全体を大文字にします。

```go
// "Welcome, Taylor!"
greeting := lang.Get(r, "Welcome, :Name!", "name", "taylor")

// "Welcome, TAYLOR!"
shout := lang.Get(r, "Welcome, :NAME!", "name", "taylor")
```

翻訳では、対象の言語が必要とする位置にプレースホルダを並べ替えられます。

```json
{
    ":count items in :folder": "En :folder hay :count elementos"
}
```

<a name="plurals"></a>
### 複数形

言語によって、数え方に基づく文字列の複数形のルールが異なります。数に依存するメッセージを翻訳するには、数と英語の単数形・複数形を`lang.Choice`に渡します。Laravelは`:count`プレースホルダを、指定した数に自動で置き換えます。

```go
// "1 comment" または "5 comments"
comments := lang.Choice(r, count, ":count comment", ":count comments")
```

`lang.Get`と同様に、複数形のテキストの後ろに追加のプレースホルダを渡せます。

```go
summary := lang.Choice(
	r,
	count,
	":name left :count comment",
	":name left :count comments",
	"name", user.Name,
)
```

言語のJSONファイルでは、英語の複数形の文字列をキーとするエントリを定義し、その値として、その言語が必要とする各複数形を含むオブジェクトを指定します。たとえば、チェコ語の翻訳ファイル（`lang/cs.json`）では、ゼロ、1、2〜4（`few`）、5以上（`other`）の個別の形を定義する場合があります。

```json
{
    ":count comments": {
        "=0": "Žádné komentáře",
        "one": ":count komentář",
        "few": ":count komentáře",
        "other": ":count komentářů"
    }
}
```

利用できるキーは[Unicodeの複数形カテゴリ](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html)に従っており、`zero`、`one`、`two`、`few`、`many`、`other`です。対象の言語が使うカテゴリ（スペイン語なら`one`と`other`）だけを含めれば十分ですが、デフォルトのフォールバックとして`other`は常に含めてください。

特定の数に特別な表現を使いたい場合は、`=0`のようなキーを追加します。これは、`lang/en.json`で英語の文字列を定義する場合にも機能します。

```json
{
    ":count comments": {
        "=0": "No comments yet",
        "one": ":count comment",
        "other": ":count comments"
    }
}
```

<a name="translating-in-templates"></a>
### テンプレート内での翻訳

[テンプレート](templates.md)内では、`__`関数を使って翻訳された文字列を取得し、各プレースホルダの名前と値をテキストの後に続けて渡せます。

```html
<h1>{{__ "Welcome back, :name!" "name" .User.Name}}</h1>
```

テンプレート内で[複数形](#plurals)を扱うには、`transChoice`関数を使います。

```html
<p>{{transChoice .Count ":count comment" ":count comments"}}</p>
```

テンプレート内の他の値と同じく、翻訳されたテキストはエスケープされるため、ユーザーの名前によってページにHTMLが追加されることはありません。

ページの`<html>`タグの`lang`属性を設定するには、`htmlLang`関数を使います。これは、`pt_BR`に対して`pt-BR`のように、HTMLが期待する形式で現在の言語を返します。

```html
<html lang="{{htmlLang}}">
```

<a name="choosing-the-language-of-a-request"></a>
## リクエストの言語の選択

受信するすべてのリクエストは、設定した`APP_LOCALE`で開始します。訪問者に別の言語で応答するには、ハンドラが実行される前に`lang.WithLocale`を呼び出し、返されたコンテキストを引き渡します。選択したロケールは現在のリクエストにだけ適用されるため、同時実行されるリクエストが互いに干渉することはありません。

よく使う方法は、`r.PreferredLocale()`を使ってブラウザの`Accept-Language`ヘッダから言語をネゴシエートするものです。このメソッドはヘッダを`APP_LOCALE`と`lang`ディレクトリの翻訳ファイルに照合するため、`es-MX`を要求するブラウザは自動的に`lang/es.json`に一致します。`locales/locales.go`にミドルウェアを作成すれば、すべてのリクエストに適用できます。

```go
package locales

import (
	"go.laravel.com/lang"
	"go.laravel.com/web"
)

func Negotiate(r *web.Request, next web.Next) *web.Response {
	return next(r.WithContext(lang.WithLocale(r, r.PreferredLocale())))
}
```

次に、`bootstrap/app.go`のグローバルミドルウェアに追加すると、すべてのリクエストで実行されます。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Global.Append(web.MiddlewareFunc(locales.Negotiate))
},
```

ユーザーが設定で言語を選ぶ場合は、代わりにその言語を設定します。たとえば、`users`テーブルの`locale`カラムから設定します。ログイン中のユーザーを読み取るミドルウェアは、`m.Global`ではなく`m.Web`の、`auth.Session`の後、`inertia.Middleware`の前に置きます。現在の言語を読み取るには、`lang.Locale`を呼び出します。

```go
locale := lang.Locale(r)
```

<a name="translating-laravels-messages"></a>
## Laravelのメッセージの翻訳

Laravelには、バリデーションエラー、ログイン失敗、ペジネーションリンク、パスワードリセットメールといった機能のための組み込みメッセージが含まれています。それらの文字列を翻訳用の言語ファイルに書き出すには、言語コードを指定して`lang:publish`コマンドを実行します。

```shell
laravel lang:publish es
```

このコマンドはすべてのメッセージを空の翻訳とともに`lang/es.json`に追加するので、翻訳を記入してください。ファイルがない場合は作成します。初回は`lang/lang.go`も作成し、[翻訳の登録](#configuration)を促します。メッセージを翻訳するまでは、フォールバック言語または英語で表示されます。

Laravelをアップグレードした後は、新しいメッセージを追加するためにコマンドをもう一度実行してください。ファイルはアルファベット順に並べ替えられ、記入済みの翻訳が変更されることはありません。

<a name="validation-messages"></a>
## バリデーションメッセージ

[バリデーション](validation.md)のエラーメッセージは、アプリケーションの他の部分と同じJSONファイルを通じて翻訳されます。組み込みのメッセージテンプレートを1つずつ手作業で調べて入力する代わりに、`laravel lang:publish <locale>`を実行すると、組み込みのバリデーションテンプレートがすべて言語ファイルに入るので、翻訳を記入します。

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "The :attribute field must be accepted.": "El campo :attribute debe ser aceptado."
}
```

`.Message(...)`で英語で書いたカスタムメッセージや、カスタムルール内で`field.Fail(...)`に渡したメッセージも、英語のテキストによって翻訳されるため、英語で定義した[カスタムメッセージとラベル](validation.md#custom-messages-and-labels)はどの言語でも機能します。

```go
type StoreUser struct {
	Email string `json:"email"`
}

func (f *StoreUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required.Message("Please enter your :attribute."),
			rule.Email,
		).Label("email address"),
	)
}
```

```json
{
    "Please enter your :attribute.": "Por favor, ingresa tu :attribute.",
    "email address": "correo electrónico"
}
```

<a name="translating-field-labels"></a>
### フィールドラベルの翻訳

バリデーションルールが失敗すると、Laravelはエラーメッセージの`:attribute`プレースホルダをフィールドの表示名に置き換えます。デフォルトでは、その名前はフィールドの識別子を単語に変換したもの（`last_name`フィールドなら`"last name"`）か、`.Label("...")`で指定したカスタムラベル（`"email address"`など）です。

フィールド名の翻訳がない場合、スペイン語のバリデーションエラーには英語の属性名が残ったままになります（`"El campo email address es obligatorio."`のように）。フィールド名も翻訳するには、各英語ラベルを独自のキーとしてJSONファイルに追加します。

```json
{
    "The :attribute field is required.": "El campo :attribute es obligatorio.",
    "email address": "correo electrónico",
    "last name": "apellido"
}
```

Laravelは`:attribute`を埋める前にメッセージテンプレートとフィールドラベルを別々に翻訳するため、メールフィールドが欠けている場合は`"El campo correo electrónico es obligatorio."`と表示されます。

<a name="queued-jobs-and-emails"></a>
## キューのジョブとメール

メールと通知は、それらを送信するリクエストの言語に翻訳されます。ジョブは、ディスパッチされたときに使用されていた言語で実行されます。これには、[パスワードリセット](passwords.md)や[メール確認](verification.md)のリンクなど、Laravelが送信するメールも含まれます。

<a name="recipient-languages"></a>
### 受信者の言語で書く

Laravelでは、メールや[通知](notifications.md)を、リクエストの現在のロケールとは別のロケールで送信でき、メッセージがキューに入れられたときもそのロケールが保持されます。送信時に`Locale`を呼び出すと、Mailableや通知が評価される間は目的の言語に切り替わり、終了するとリクエストのロケールに戻ります。

```go
err := mail.To(&user).
	Locale("es").
	Queue(r, mails.OrderShipped{OrderID: order.ID})

err = notification.Locale("es").
	Queue(r, notifications.InvoicePaid{Invoice: invoice}, &user)
```

Laravelが受信者のロケールに切り替えるのはメッセージを組み立てている間だけなので、テキストはキューに入れるハンドラではなく、Mailableのテンプレート、その`Build`メソッド、または通知の`Messages`メソッドの中で翻訳してください。

```go
import (
	"context"

	"go.laravel.com/lang"
	"go.laravel.com/mail"
)

type OrderShipped struct {
	OrderID int64
}

func (m OrderShipped) Build(ctx context.Context) mail.Message {
	return mail.Message{
		Subject: lang.Get(ctx, "Order #:id has shipped", "id", m.OrderID),
		Text:    lang.Get(ctx, "Your order is on the way."),
	}
}
```

<a name="user-preferred-locales"></a>
#### ユーザーが優先するロケール

アプリケーションによっては、各ユーザーが優先するロケールをアカウントに保存しています。`User`モデルに`PreferredLocale`メソッドを用意すると、そのユーザーにメールや通知を送るときにLaravelが自動的にそのロケールを使用します。

```go
// models/user.go
func (u User) PreferredLocale() string {
	return u.Locale
}
```

モデルにこのメソッドがあれば、送信のたびに`Locale`を呼び出す必要はなくなります。

```go
err := mail.To(&user).Queue(r, mails.OrderShipped{OrderID: order.ID})
```

このメソッドが空文字列を返した場合、Laravelはメッセージを送信するリクエストまたはジョブのロケールを使用します。

複数の受信者に通知すると、それぞれの人が自分の優先する言語で通知を受け取ります。1通のメールを複数の受信者に送る場合は、すべての受信者が同じロケールを共有している場合にだけ、Laravelは彼らの優先する言語を使用します。

<a name="package-translations"></a>
## パッケージの翻訳

[パッケージ](packages.md)は独自の翻訳ファイルを同梱できます。パッケージのJSONファイルをその`lang`ディレクトリに置き、`Register`メソッドで、コンパイル済みバイナリに含まれるように埋め込んで登録します。

```go
//go:embed lang/*.json
var translations embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(translations, "lang")
	if err != nil {
		return err
	}
	app.Translations(files)

	return nil
}
```

アプリケーション自身のファイルが同じテキストを翻訳している場合は、アプリケーション側の翻訳が優先されるため、パッケージを編集せずに文言を変更できます。
