# リクエスト

- [イントロダクション](#introduction)
- [リクエストへのアクセス](#accessing-the-request)
- [リクエストのパス、ホスト、メソッド](#request-path-host-and-method)
- [リクエストヘッダ](#request-headers)
- [コンテンツネゴシエーション](#content-negotiation)
- [クッキー](#cookies)
- [入力](#input)
    - [入力の取得](#retrieving-input)
    - [クエリ文字列の入力](#query-string-input)
    - [生のボディとJSON](#the-raw-body-and-json)
    - [以前の入力](#old-input)
- [ファイル](#files)
    - [アップロードされたファイルの取得](#retrieving-uploaded-files)
    - [ファイル名、種類、拡張子](#file-names-types-and-extensions)
    - [アップロードされたファイルの保存](#keeping-uploaded-files)
- [型付きのバリデーション済み入力](#typed-validated-input)
- [ミドルウェアでの入力](#input-in-middleware)
    - [入力の変換](#transforming-input)

<a name="introduction"></a>
## イントロダクション

Laravelの`web.Request`を使うと、アプリケーションが現在処理しているHTTPリクエストを扱えます。これを通じて、リクエストのURL、ヘッダ、クッキーを読み取れるほか、クライアントが送信した入力やファイルも読み取れます。たとえば、サインアップフォームのハンドラはユーザーが入力した名前とメールアドレスを読み取り、APIエンドポイントはクライアントが送信したJSONを読み取ることがあります。

ほとんどのフォームとAPIエンドポイントでは、フィールドを1つずつ読み取る必要はありません。代わりに、期待する入力を構造体として記述すると、Laravelがその構造体に値を埋め、入力をバリデーションします。

<a name="accessing-the-request"></a>
## リクエストへのアクセス

すべての[ハンドラ](handlers.md)と[ミドルウェア](middleware.md)は現在のリクエストを最初の引数として受け取るので、ヘッダ、クッキー、ルートパラメータ、入力は`r`から読み取ります。

```go
package users

import (
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id := r.PathValue("user")
	agent := r.Header.Get("User-Agent")

	// …
	return web.Text(id + " (" + agent + ")")
}
```

Laravelはハンドラが実行される前にリクエストのボディを読み取るので、JSONとフォームの入力はすぐに使えます。`web.Request`はGoの`*http.Request`を埋め込んでいるので、`net/http`でおなじみのフィールドとメソッドは、`r.Method`、`r.URL`、`r.Header`、`r.PathValue`など通常の名前のまま使えます。ライブラリが標準のリクエストを受け取る場合は、`r.Request`を渡せます。

リクエストは`context.Context`でもあります。クエリを実行したり、キャッシュを呼び出したり、`ctx`を受け取る自作の関数を呼び出したりするときは、`r`をそのまま渡します。

<a name="request-path-host-and-method"></a>
## リクエストのパス、ホスト、メソッド

ハンドラは、リクエストがどこへ送られたかを知る必要がよくあります。たとえば、リクエストのパスに基づいてナビゲーション内の現在のページを強調表示したり、完全なURLからリンクを組み立てたりできます。パスとメソッドは標準リクエストのフィールドであり、リクエストにはURLとホストを読み取るためのメソッドがいくつか用意されています。

```go
import "net/http"

r.URL.Path     // "/users/1"
r.FullURL()    // "https://example.com/users/1?tab=posts"
r.Root()       // "https://example.com"
r.Host         // "example.com"（URLにポートがある場合はポート付き）
r.Hostname()   // "example.com"（ポートなし）
r.IsSecure()   // HTTPSで行われたかどうか
r.IP()         // クライアントのIPアドレス（例 "203.0.113.5"）
r.IPNetwork()  // IPv4アドレスまたはIPv6ネットワーク（例 "2001:db8::/64"）

if r.Method == http.MethodPost {
	// …
}
```

パスがパターンに一致するかを確認するには、`r.Is`を使います。`*`はパスの任意の部分に一致するので、`admin/*`は`/admin/users`と`/admin/users/1`に一致します。複数のパターンを渡した場合、`r.Is`はパスがいずれかに一致したときに`true`を返します。

```go
if r.Is("admin/*") {
	// …
}
```

アプリケーションがロードバランサの背後で実行されている場合、`r.IP`、`r.Host`、`r.IsSecure`はクライアントの元のリクエストではなく、ロードバランサからアプリケーションへのリクエストを表します。[ロードバランサをプロキシとして信頼する](middleware.md#trusting-proxies)と、代わりにクライアントのリクエストを表すようになります。

現在のページへのリンクを、別のクエリ文字列で作りたいことがあります（たとえば、リストを並べ替えるときやページ間を移動するときです）。クエリパラメータを追加または置き換えるには`r.FullURLWithQuery`を、削除するには`r.FullURLWithoutQuery`を使います。たとえば、`https://example.com/users?page=2`では次のとおりです。

```go
import "net/url"

r.FullURLWithQuery(url.Values{"sort": {"name"}}) // "https://example.com/users?page=2&sort=name"
r.FullURLWithoutQuery("page")                    // "https://example.com/users"
```

`/users/{user}`の`{user}`のようなルートパラメータを読み取るには、`r.PathValue`または`r.PathInt`を使います。ルートパラメータや、`r.RouteIs`でリクエストに一致したルートを確認する方法について詳しくは、ルーティングガイドの[ルートパラメータ](routing.md#route-parameters)と[現在のルートへのアクセス](routing.md#accessing-the-current-route)のセクションを参照してください。

<a name="request-headers"></a>
## リクエストヘッダ

クライアントが送信したヘッダ（ブラウザの`User-Agent`など）を読み取るには、標準の`r.Header.Get`を使います。クライアントがヘッダを送信しなかった場合は`""`を返します。APIがクライアントをトークンで認証する場合、`r.BearerToken`は`Authorization: Bearer`ヘッダからトークンを読み取り、ヘッダがない場合も同様に`""`を返します。

```go
agent := r.Header.Get("User-Agent")

token := r.BearerToken()
```

クライアントが送信したすべてのヘッダが必要になることがあります。たとえば、Webhookプロバイダとの連携を設定している間に、プロバイダが送ってくる内容をログに記録する場合です。`r.Header`は標準の`http.Header`で、各ヘッダ名からその値へのマップなので、ループできます。

```go
import "log/slog"

for name, values := range r.Header {
	slog.InfoContext(r, "Webhook header.", "header", name, "values", values)
}
```

クライアントは1つのヘッダ名に対して複数の値を送ることがあります（`Accept`ヘッダを複数回送る場合など）。`r.Header.Get`は最初の値だけを返します。すべてを読み取るには、`r.Header.Values`を使います。

```go
for _, value := range r.Header.Values("Accept") {
	// …
}
```

<a name="content-negotiation"></a>
## コンテンツネゴシエーション

1つのURLが、HTMLページを求めるブラウザとJSONを求めるスクリプトなど、複数の種類のクライアントに応答することがあります。各クライアントは処理できるレスポンスの種類を`Accept`ヘッダに列挙し、リクエストにはそのリストを読み取るためのメソッドがいくつか用意されています。

クライアントがその種類をそもそも受け付けられるかを確認するには、`r.Accepts`を使います。たとえば、レポートのCSVエクスポートを提供する前に、クライアントがCSVを受け取れるかを確認できます。

```go
if r.Accepts("text/csv") {
	// CSVエクスポートを提供
}
```

クライアントが好む形式で応答するには、提供する種類を`r.Prefers`に渡します。これはクライアントの`Accept`ヘッダの順序と品質値に従い、クライアントが提供するどの種類も受け付けない場合は`""`を返します。`Accept`ヘッダのないリクエストは、列挙した最初の種類を好むとみなされます。たとえば、このハンドラはMarkdownを要求するAIエージェントにはドキュメントページをMarkdownとして提供し、ブラウザにはHTMLとして提供します。

```go
package docs

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	markdown := "# Installation\n\nRun `laravel new example-app`."

	if r.Prefers("text/html", "text/markdown") == "text/markdown" {
		return web.Text(markdown).WithHeader("Content-Type", "text/markdown")
	}

	return web.View("docs.page", map[string]any{"markdown": markdown})
}
```

JSONで応答すべきかだけを知りたい場合は、`r.ExpectsJSON`を使います。これは`routes/api.go`のルートへのすべてのリクエストに対して`true`を返します。`curl`のようなAPIクライアントが`Accept`ヘッダを送らない場合でも同様で、`Accept`ヘッダがJSONを好むあらゆるリクエストも対象です。LaravelはエラーをJSONとしてレンダするかどうかを決めるときにも同じチェックを行うので、`routes/web.go`と`routes/api.go`の両方に登録するハンドラには`ExpectsJSON`を使います。たとえば、このハンドラはAPIクライアントには投稿をJSONとして返し、それ以外にはページとして返します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	posts, err := model.Query[models.Post]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	if r.ExpectsJSON() {
		return web.JSON(posts)
	}

	return web.View("posts.index", posts)
}
```

ブラウザやInertiaを含む一部のフロントエンドライブラリは、ユーザーがリンクをクリックする前にページを読み込むことがあるので、クリックしたときにページが即座に表示されます。これらのリクエストは`Sec-Purpose: prefetch`または`Purpose: prefetch`ヘッダを伴い、`r.IsPrefetch`はそれらに対して`true`を返します。ユーザーがプリフェッチされたページを見ることはないかもしれません。そのため、ページビューのカウントなどの副作用はスキップしてください。

```go
if !r.IsPrefetch() {
	// ページビューを数える
}
```

<a name="cookies"></a>
## クッキー

クッキーの値（たとえば、ユーザーが選んだカラーテーマ）を読み取るには、`r.CookieValue`を使います。ブラウザがクッキーを送信しなかった場合は`""`を返すので、デフォルト値として`cmp.Or`と組み合わせられます。

```go
theme := cmp.Or(r.CookieValue("theme"), "light")
```

`*http.Cookie`自体を調べたり、空のクッキーと存在しないクッキーを区別したりするには、`r.Cookie`を使います。ブラウザがクッキーを送信しなかった場合、`http.ErrNoCookie`を返します。

```go
if c, err := r.Cookie("theme"); err == nil {
	// …
}
```

`web`ミドルウェアグループのルートでは、Laravelがクッキーを暗号化するので、`r.CookieValue`と`c.Value`は復号した値を保持します。ブラウザがクッキーの値を変更した場合、`r.CookieValue`は`""`を返し、`r.Cookie`はブラウザがクッキーを送信しなかったかのように`http.ErrNoCookie`を返します。クッキーの設定と削除について詳しくは、クッキーガイドの[クッキーの送信](cookies.md#sending-cookies)のセクションを参照してください。

<a name="input"></a>
## 入力

<a name="retrieving-input"></a>
### 入力の取得

リクエストのボディ入力は、JSONオブジェクト、URLエンコードされたフォーム、または`multipart/form-data`のボディから取得します。ボディ入力は、期待するフィールドに対して`json`タグを付けた構造体を定義して読み取ります。そうすれば、ハンドラは要求したフィールドだけを見ることができ、クエリ文字列のパラメータがフォームやJSONのボディに混入することもありません。それらのフィールドに最大長などのバリデーションルールが必要な場合は、[`r.Validate`](#typed-validated-input)を使います。バリデーションルールが不要な場合は、`r.Bind`でボディを直接デコードします。

```go
package users

import "go.laravel.com/web"

type newUser struct {
	Name      string   `json:"name"`
	Email     string   `json:"email"`
	Roles     []string `json:"roles"`
	Subscribe bool     `json:"subscribe"`
}

func Store(r *web.Request) *web.Response {
	input, err := r.Bind[newUser]()
	if err != nil {
		return web.Fail(err)
	}

	// ユーザーを保存

	return web.RedirectRoute("users.index")
}
```

`r.Bind`はフォームのテキストを、フィールドが求める型として読み取ります。たとえば、`age=42`は`int`に値を入れ、チェックされたチェックボックスの`on`は`bool`に`true`を入れます。ネストしたフォームのフィールドはネストした構造体とスライスに値を入れるので、`address[city]`は`Address`構造体の`City`フィールドに値を入れ、`items[0][sku]`は`Items`スライスの最初の要素の`SKU`に値を入れます。リクエストがフィールドを送信しない場合、構造体のフィールドはゼロ値を保ちます。すでに値が入っている構造体にバインドする必要がある場合は、`r.BindInto(&input)`を呼び出します。

値がフィールドの型に合わない場合（`age=abc`など）、`r.Bind`は[不正な入力](errors.md#invalid-input)エラーを返し、そのエラーは「The age field must be an integer.」のようなメッセージとともに、誤っているすべてのフィールドを挙げます。エラーはそのまま`web.Fail`に渡します。Laravelはバリデーションの失敗と同じように応答します。つまり、ブラウザをフォームへリダイレクトして戻し、他のクライアントには`422`レスポンスを返します。メッセージを変更したい場合や、フィールドに分かりやすい名前を付けたい場合は、代わりに[`r.Validate`](#typed-validated-input)を使います。

Laravelのデフォルトミドルウェアは、パスワードを除くすべての入力文字列から空白をトリムし、空文字列を`nil`に変えるので、ユーザーが空欄のままにしたフィールドは欠落しているものとして読み取られます。これはクエリ文字列とボディの両方に同様に適用されます。どちらかを無効にする方法やフィールドを除外する方法について詳しくは、ミドルウェアガイドの[デフォルトのカスタマイズ](middleware.md#customizing-the-defaults)のセクションを参照してください。

<a name="query-string-input"></a>
### クエリ文字列の入力

検索ページや一覧ページは、通常`/products?status=archived&max_price=50`のようにクエリ文字列からフィルタを読み取ります。パラメータを`json`タグ付きの構造体として記述し、`r.Query`または`r.QueryInto`を呼び出します。これらはクエリ文字列だけを読み取り、リクエストが持つボディは無視して、テキストを日付、数値、スライス、その他の型付きフィールドへパースします。

```go
package products

import (
	"fmt"

	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type ProductFilters struct {
	Q        string     `json:"q"`
	Page     int        `json:"page"`
	Status   string     `json:"status"`
	MaxPrice *float64   `json:"max_price"`
	Since    *date.Date `json:"since"`
}

func (f *ProductFilters) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Page, rule.Min(1)),
		rule.Field(&f.Status, rule.In("active", "archived")),
	)
}

func Index(r *web.Request) *web.Response {
	filters := ProductFilters{Page: 1}
	if err := r.QueryInto(&filters); err != nil {
		return web.Fail(err)
	}

	// 製品を一覧する

	return web.Text(fmt.Sprintf("Page %d for %q", filters.Page, filters.Q))
}
```

`r.Query`と`r.QueryInto`は任意のフィールドに対して寛容です。訪問者が空の検索フォーム（`?q=&page=`）を送信したり、古いブックマーク（`?status=deleted&page=abc&page=0`）を開いたりすると、Laravelは不正なパラメータを破棄し、ページを失敗させる代わりにフィールドのゼロ値（または上の`Page: 1`のような`r.QueryInto`の初期値）を保ちます。

クエリパラメータが必須の場合（OAuthコールバックの`code`と`state`など）は、`Rules()`に`rule.Required`を追加します。必須パラメータが欠落している、空である、または無効な場合、`r.Query`は`*web.InputError`をラップした`400 Bad Request`エラーを返します。APIクライアントは各フィールドのエラーを列挙した`400` JSONレスポンスを受け取り、ブラウザはリダイレクトではなく`400`エラーページを受け取ります。

```go
type OAuthCallback struct {
	Code  string `json:"code"`
	State string `json:"state"`
}

func (f *OAuthCallback) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Code, rule.Required),
		rule.Field(&f.State, rule.Required),
	)
}

func Callback(r *web.Request) *web.Response {
	params, err := r.Query[OAuthCallback]()
	if err != nil {
		return web.Fail(err)
	}

	// params.Codeを交換し、params.Stateを検証する
	return web.Redirect("/")
}
```

<a name="the-raw-body-and-json"></a>
### 生のボディとJSON

`r.Validate`と`r.Bind`は名前付きフィールドしか読み取らないので、トップレベルが配列や単一の値であるJSONボディ（たとえば`[{"sku": "A-1", "quantity": 2}]`）は読み取れません。JSONボディを任意の型へ直接デコードするには、`r.JSON[T]()`を呼び出します。これは空または不正なJSONに対して`400`エラーを返し、`r.Body`を再び読み取り可能な状態にします（既存の値へデコードするには`r.JSONInto(&dst)`を使います）。

```go
package orders

import (
	"fmt"

	"go.laravel.com/web"
)

type item struct {
	SKU      string `json:"sku"`
	Quantity int    `json:"quantity"`
}

func Import(r *web.Request) *web.Response {
	items, err := r.JSON[[]item]()
	if err != nil {
		return web.Fail(err)
	}

	// アイテムをインポートする

	return web.Text(fmt.Sprintf("Imported %d items", len(items)))
}
```

クライアントが送信した正確なバイト列が必要になることがあります。たとえば、StripeからのWebhookの署名を検証する場合です。LaravelはフォームやJSONのボディをハンドラの実行前に読み取りますが、ボディのバイト列はそのまま残すので、通常のGoプログラムと同じように`r.Body`を読み取れます。これはLaravelが空白をトリムする前の、クライアントが送信したとおりのボディを保持します。JSONボディの場合はJSONのテキスト（`{"name":"  Taylor  "}`）です。URLエンコードされたフォームの場合はエンコードされたテキスト（`name=++Taylor++`）です。`multipart/form-data`のボディでは、Laravelがアップロードされたファイルをメモリに保持するのではなく読み取りながらディスクへ保存するので、`r.Body`は空です。

```go
import "io"

payload, err := io.ReadAll(r.Body)
if err != nil {
	return web.Fail(err)
}

signature := r.Header.Get("Stripe-Signature")

// ペイロードに対して署名を検証する
```

<a name="old-input"></a>
### 以前の入力

フォームがバリデーションに失敗すると、Laravelはフォームの入力を[セッション](session.md#flash-data)にフラッシュするので、ユーザーが入力した内容でフォームを再入力できます。ビューは通常、この以前の入力を`old`で読み取ります。詳しくは、テンプレートガイドの[バリデーションエラーと以前の入力](templates.md#validation-errors-and-old-input)のセクションを参照してください。

代わりにハンドラで以前の入力を読み取りたい場合は、セッションの`OldInput`メソッドを使います。フィールドの値と、以前の入力にそのフィールドが含まれていたかどうかを返します。

```go
email, ok := r.Session().OldInput("email")
```

自分で入力をフラッシュするには（たとえば、独自のチェックが失敗した後）、リクエストの入力とともにリダイレクトで戻ります。Laravelは`password`、`password_confirmation`、`current_password`フィールドを以前の入力に保持しません。

```go
return web.Back().WithInput()
```

> [!NOTE]
> アプリケーションが[Inertia](inertia.md)を使用している場合、以前の入力は必要ありません。Inertiaのフォームはユーザーの入力をブラウザ内に保持します。

<a name="files"></a>
## ファイル

<a name="retrieving-uploaded-files"></a>
### アップロードされたファイルの取得

ユーザーがアバターをアップロードしたり、投稿に写真を添付したりすると、ファイルは`multipart/form-data`のボディで届くので、フォームには`enctype="multipart/form-data"`が必要です。入力構造体の各アップロードを`*web.Upload`フィールド（または`<input type="file" name="photos[]" multiple>`のような複数ファイル入力には`[]*web.Upload`）として宣言し、`r.Validate`または`r.Bind`で読み取ります。`*web.Upload`フィールドは、ユーザーがファイルを選択しなかった場合に`nil`です。

```go
package avatars

import "go.laravel.com/web"

type UpdateAvatar struct {
	Avatar *web.Upload   `json:"avatar"`
	Photos []*web.Upload `json:"photos"`
}

func Update(r *web.Request) *web.Response {
	form, err := r.Bind[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	if form.Avatar != nil {
		// …
	}

	for _, photo := range form.Photos {
		// …
	}

	return web.Back()
}
```

使用する前にファイルの種類とサイズを確認するには、`Rules()`にファイルルールを追加し、`r.Validate`を呼び出します。詳しくは、バリデーションガイドの[ファイルのバリデーション](validation.md#files)のセクションを参照してください。

デフォルトでは、アップロードを含むフォームは最大16 MiBで、アップロードできるファイルは最大20個です。ルートがより大きなファイルを受け付ける場合は、`Limits`で上限を引き上げます。たとえば、100 MiBにするには`.Limits(web.Limits{Uploads: 100 << 20})`とします。より多くのファイルを許可するには、`SERVER_MAX_FILE_UPLOADS`環境変数を設定します。どちらかの上限を超えたフォームは、ハンドラが実行される前に`413`レスポンスを受け取ります。詳しくは、ルーティングガイドの[リクエスト制限](routing.md#request-limits)のセクションを参照してください。

<a name="file-names-types-and-extensions"></a>
### ファイル名、種類、拡張子

`*web.Upload`は、ユーザーがアップロードしたファイルについて、サイズや種類などの情報を提供します。

```go
avatar.Name          // "Taylor's photo.PNG"
avatar.Size          // バイト単位
avatar.ContentType() // "image/png"
avatar.Extension()   // "png"
```

Laravelは`ContentType`と`Extension`を、ユーザーが付けた名前を信頼するのではなく、ファイル自体のバイト列を読んで判定します。そのため、受け付けるかどうかは`ContentType`から判断してください。Laravelがファイルの種類を認識できない場合、`ContentType`は`application/octet-stream`を返し、`Extension`は`""`を返します。

> [!WARNING]
> `Name`はユーザーのブラウザが送信した名前からディレクトリ部分を取り除いたものです。ファイルが何であるかを決めるためにこれを信頼しないでください。また、パスとしても決して使わないでください。

アップロードされたファイルの内容を自分で読み取りたくなることがあります。たとえば、CSVファイルの連絡先をインポートする場合です。Laravelは各アップロードを一時ファイルに保存し、`Open`はそのファイルを読み取り用に開きます。たとえば、このハンドラはアップロードされたCSVファイルを1行ずつ読み取るので、大きなファイルでも一度にすべてがメモリに載ることはなく、各行を`contacts`テーブルに追加します。

```go
package contacts

import (
	"encoding/csv"
	"errors"
	"io"
	"net/http"

	"go.laravel.com/db"
	"go.laravel.com/web"
)

func Import(r *web.Request) *web.Response {
	var form struct {
		Contacts *web.Upload `json:"contacts"`
	}
	if err := r.BindInto(&form); err != nil {
		return web.Fail(err)
	}
	if form.Contacts == nil {
		return web.Abortf(http.StatusUnprocessableEntity, "Choose a CSV file to import.")
	}

	file, err := form.Contacts.Open()
	if err != nil {
		return web.Fail(err)
	}
	defer file.Close()

	rows := csv.NewReader(file)
	rows.FieldsPerRecord = 2

	for {
		row, err := rows.Read()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return web.Abortf(
				http.StatusUnprocessableEntity,
				"Each row needs a name and an email address.",
			)
		}

		contact := db.Values{"name": row[0], "email": row[1]}
		if err := db.Table("contacts").Insert(r, contact); err != nil {
			return web.Fail(err)
		}
	}

	return web.Back()
}
```

ライブラリがファイル自体を読み取る場合（ファイル名を受け取る画像処理ライブラリなど）は、一時ファイルの場所を返す`Path`を渡します。

```go
path := upload.Path()
```

<a name="keeping-uploaded-files"></a>
### アップロードされたファイルの保存

Laravelは各アップロードを一時ファイルに保存し、レスポンスが送信されると削除します。アップロードを保持するには、ハンドラが返る前に`Store`で[ストレージディスク](filesystem.md)のいずれかに保存します。リクエスト、ディスク、ファイルを保存するディレクトリを渡すと、Laravelはファイルに適切な拡張子を付けた一意でランダムに生成した名前を付与します。

```go
import "go.laravel.com/storage"

path, err := avatar.Store(r, storage.Use("public"), "avatars")
```

`Store`はディスク上のファイルのパスを返します。後でファイルを見つけられるように、これをデータベースに保存できます。

ファイル名を自分で選びたい場合は、`StoreAs`を使い、ディレクトリの後に名前を渡します。

```go
path, err := avatar.StoreAs(r, storage.Use("public"), "avatars", "profile.png")
```

アップロードの保存について、先にアップロードをバリデーションする方法も含めて詳しくは、ファイルストレージガイドの[ファイルのアップロード](filesystem.md#file-uploads)のセクションを参照してください。

<a name="typed-validated-input"></a>
## 型付きのバリデーション済み入力

フォームの入力を独自の型として受け取るには、フィールドを`json`タグ付きの構造体として記述し、その構造体に`Rules`メソッドを与え、ハンドラで`r.Validate`を呼び出します。たとえば、このハンドラは新しいユーザーの名前とメールアドレスを受け取ります。

```go
package users

import (
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type NewUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *NewUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(100)),
		rule.Field(&f.Email, rule.Required, rule.Email),
	)
}

func Store(r *web.Request) *web.Response {
	user, err := r.Validate[NewUser]()
	if err != nil {
		return web.Fail(err)
	}

	// ユーザーを保存

	return web.RedirectRoute("users.index")
}
```

入力がルールを通過すると、`Validate`が構造体に値を入れ、ハンドラの処理が続きます。そうでない場合は、エラーをそのまま`web.Fail`に渡します。Laravelはエラーとユーザーが入力した内容を伴ってブラウザをフォームへリダイレクトし、APIクライアントにはエラーを列挙した`422` JSONレスポンスを返します。使用できるルールについて詳しくは、[バリデーションガイド](validation.md)を参照してください。

<a name="input-in-middleware"></a>
## ミドルウェアでの入力

[ミドルウェア](middleware.md)もリクエストを受け取り、ハンドラと同じメソッドで入力を読み取ります。`r.Bind`または`r.Validate`の最初の呼び出しがボディを読み取るので、ルートミドルウェアはハンドラと同じようにフォームやJSONボディのフィールドを見られます。たとえば、このミドルウェアはすべてのログイン試行のメールアドレスをログに記録します。

```go
package auth

import (
	"log/slog"

	"go.laravel.com/web"
)

type LogLoginAttempts struct{}

func (LogLoginAttempts) Handle(r *web.Request, next web.Next) *web.Response {
	var form struct {
		Email string `json:"email"`
	}
	if err := r.BindInto(&form); err == nil && form.Email != "" {
		slog.InfoContext(r, "Login attempt.", "email", form.Email)
	}

	return next(r)
}
```

ボディ入力を読み取るのは、ルートまたはグループに付けたミドルウェア内だけにしてください。[グローバルミドルウェア](middleware.md#global-middleware)はLaravelがルートの[リクエスト制限](routing.md#request-limits)を適用する前に実行されるので、そこでボディ入力を読み取ると、すべてのルートがデフォルトの制限に縛られることになります。ボディを読み込ませずにグローバルミドルウェアで入力を正規化するには、[`r.Transform`](#transforming-input)を使います。

<a name="transforming-input"></a>
### 入力の変換

ミドルウェアは、ボディを読み込ませずに、すべてのルートにわたってフィールドが読み取られるたびにその値を変更したいことがあります。そのためには`r.Transform`を使います。Laravelは各値の「ドット」記法のキーと値で関数を呼び出し、関数が返す値を使います。関数はリクエストが現時点で持っている入力に対して実行され、リクエストがボディのフィールドを読み取った時点でそれらに対しても再び実行されます。Laravel自身の`TrimStrings`と`ConvertEmptyStrings`ミドルウェアもこのように動作します。たとえば、このミドルウェアは`email`フィールドを小文字にします。

```go
package input

import (
	"strings"

	"go.laravel.com/web"
)

type LowercaseEmails struct{}

func (LowercaseEmails) Handle(r *web.Request, next web.Next) *web.Response {
	r.Transform(func(key string, value any) any {
		if email, ok := value.(string); ok && key == "email" {
			return strings.ToLower(email)
		}

		return value
	})

	return next(r)
}
```

入力構造体の特定のフィールドを小文字または大文字にするだけなら、ミドルウェアを書く代わりに、それらのフィールドに`transform:"lowercase"`または`transform:"uppercase"`を直接タグ付けできます。詳しくは、バリデーションガイドの[入力フィールドの変換](validation.md#transforming-input-fields)のセクションを参照してください。
