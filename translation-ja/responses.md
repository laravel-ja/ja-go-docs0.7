# レスポンス

- [イントロダクション](#introduction)
- [レスポンスの生成](#creating-responses)
    - [テキストとJSON](#text-and-json)
    - [HTML](#html)
    - [Inertia](#inertia)
    - [Createdとコンテンツなし](#created-and-no-content)
    - [ステータスコードとヘッダ](#status-codes-and-headers)
    - [クッキー](#cookies)
- [リダイレクト](#redirects)
    - [ルートへのリダイレクト](#redirecting-to-routes)
    - [フラッシュしたセッションデータによるリダイレクト](#redirecting-with-flashed-session-data)
    - [意図したページへのリダイレクト](#redirecting-to-the-intended-page)
    - [リダイレクトのステータスコード](#redirect-status-codes)
- [ファイル](#files)
    - [ファイルダウンロード](#file-downloads)
    - [ファイルレスポンス](#file-responses)
    - [生成されたコンテンツのダウンロード](#downloads-of-generated-content)
- [ストリームレスポンス](#streamed-responses)
    - [ストリームJSONレスポンス](#streamed-json-responses)
    - [イベントストリーム](#event-streams)
- [独自のレスポンス](#responses-of-your-own)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

アプリケーションのすべてのルートとハンドラは、ユーザーのブラウザやAPIクライアントへ返すHTTPレスポンスを返します。Laravelでは、すべての[ハンドラ](handlers.md)が`*web.Response`を返し、`web`パッケージには`web.JSON`、`web.View`、`web.Redirect`など、レスポンスの種類ごとに関数があります。

ハンドラがプレーンテキスト、JSON、レンダしたビュー、リダイレクト、ファイルダウンロード、ライブストリームのいずれを返す場合でも、Laravelがステータスコード、ヘッダ、本文を処理します。各関数はレスポンスを返し、返す前にステータスコードを設定したりヘッダを付けたりして、そのレスポンスを変更し続けられます。

<a name="creating-responses"></a>
## レスポンスの生成

<a name="text-and-json"></a>
### テキストとJSON

最も基本的なレスポンスはプレーンテキストで、`web.Text`で返します。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/", func(r *web.Request) *web.Response {
		return web.Text("Hello World")
	})
}
```

APIを構築するときや構造化データを返すときは、任意の値を`web.JSON`に渡します。Laravelはその値をJSONにエンコードし、`Content-Type`ヘッダを`application/json`に設定します。構造体はその`json`タグに従ってエンコードされます。

```go
package health

import "go.laravel.com/web"

type Health struct {
	Status  string `json:"status"`
	Version string `json:"version"`
}

func Show(r *web.Request) *web.Response {
	return web.JSON(Health{Status: "ok", Version: "1.0.0"})
}
```

構造体を定義しても何も得られないような小さなペイロードでは、代わりにマップを渡してもかまいません。

```go
return web.JSON(map[string]any{"status": "ok", "version": "1.0.0"})
```

[モデル](models.md)は`json`タグを持つ構造体なので、モデルやモデルのスライスも返せます。

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(users)
}
```

`json:"-"`とタグ付けされたフィールドはJSONから除外されます。アプリケーションの`User`モデルは`Password`フィールドと`RememberToken`フィールドにこのタグを付けているため、JSONレスポンスには露出しません。

<a name="html"></a>
### HTML

サーバでHTMLページをレンダしたいときは、`web.View`で[ビュー](views.md)を返します。ビューの名前と、レンダするデータを渡します。

```go
package pages

import "go.laravel.com/web"

func About(r *web.Request) *web.Response {
	return web.View("about", map[string]any{"Company": "Laravel"})
}
```

ビルドステップがMarkdownから生成する利用規約ページのように、信頼できるHTMLをすでに持っている場合があります。`web.HTML`に渡すと、HTMLページとして送信されます。`web.HTML`は渡した文字列をエスケープせずにそのまま送信するので、ユーザーからの値を入れてはいけません。この例では、生成された`terms.html`がハンドラのファイルの隣にあり、`//go:embed`がそれをアプリケーションに組み込みます。

```go
package legal

import (
	_ "embed"

	"go.laravel.com/web"
)

//go:embed terms.html
var terms string

func Terms(r *web.Request) *web.Response {
	return web.HTML(terms)
}
```

<a name="inertia"></a>
### Inertia

別のAPIを構築・維持せずにReact、Vue、Svelteでフロントエンドを構築したい場合は、サーバレンダのビューの代わりに[Inertia](inertia.md)レスポンスを返せます。フロントエンドのページコンポーネントの名前とそのプロパティを`inertia.Render`に渡します。

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

Inertiaページのレンダ、データの共有、フロントエンドでのフォーム処理の詳細は、[Inertiaガイド](inertia.md)を参照してください。

<a name="created-and-no-content"></a>
### Createdとコンテンツなし

JSON APIを構築するときは、通常、リソースの作成後に`201 Created`で、削除後に`204 No Content`で応答します。Laravelは値を`201`ステータスのJSONとしてエンコードする`web.Created`と、空の`204`レスポンスを送信する`web.NoContent`を提供します。

この`posts`ハンドラパッケージでは、`StorePost`が投稿の[バリデーション済み入力](validation.md#defining-the-input)、`Store`がログイン中のユーザーのために投稿を作成し、`Destroy`がルートで指定された投稿を削除します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: &form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.Created(post)
}

func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Delete(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

新しい投稿がどこにあるかクライアントに知らせたい場合は、投稿のURLを持つ`Location`ヘッダを付けます。[`urls.Route`](urls.md#models-and-your-own-types)がルート名と投稿からURLを組み立てます。

```go
link, err := urls.Route(r, "posts.show", &post)
if err != nil {
	return web.Fail(err)
}

return web.Created(post).WithHeader("Location", link)
```

<a name="status-codes-and-headers"></a>
### ステータスコードとヘッダ

バックグラウンドエクスポートをキューに投入した後の`202 Accepted`のように、ハンドラが`200 OK`以外のステータスコードで応答する必要があることがあります。ステータスコードを設定するには、任意のレスポンスに`WithStatus`をチェーンします。

```go
package exports

import (
	"net/http"

	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	// エクスポートをキューに投入する

	return web.Text("Your export is being prepared.").WithStatus(http.StatusAccepted)
}
```

任意のレスポンスにヘッダを付けるには、`WithHeader`をヘッダごとに1回ずつチェーンします。付けたヘッダは、ビューの`Content-Type`のようなデフォルトも含め、同じ名前の既存ヘッダを置き換えます。

```go
func Feed(r *web.Request) *web.Response {
	return web.View("feed", nil).WithHeader("Content-Type", "application/rss+xml")
}

func Report(r *web.Request) *web.Response {
	return web.View("reports.show", nil).
		WithHeader("Cache-Control", "no-store").
		WithHeader("X-Frame-Options", "DENY")
}
```

ヘッダを置き換えるのではなく2つ目の値を追加したい場合は、レスポンスの`Header`フィールドを使います。これは標準の`http.Header`です（例: `res.Header.Add("Link", next)`）。ルート全体にキャッシュヘッダを設定するには、[`CacheHeaders`ミドルウェア](middleware.md#cache-headers)を使用します。

すべての種類のレスポンスは`*web.Response`なので、ハンドラの異なる分岐が異なる種類のレスポンスを返せます。たとえば、このハンドラはAPIクライアントにはJSONで、ブラウザにはビューで応答します。

```go
func Show(r *web.Request) *web.Response {
	report := map[string]any{"title": "Q3 Sales", "total": 1200}

	if r.ExpectsJSON() {
		return web.JSON(report)
	}

	return web.View("reports.show", report)
}
```

エラーステータスで応答するには、ステータスを指定して`web.Abort`を、またはエラーを指定して`web.Fail`を返します。Laravelは[エラー](errors.md)をブラウザにはページとして、APIクライアントにはJSONとしてレンダし、エラーレスポンスにチェーンしたヘッダやクッキーも併せて送信します。

```go
return web.Abort(http.StatusServiceUnavailable).WithHeader("Retry-After", "60")
```

<a name="cookies"></a>
### クッキー

ハンドラがユーザーの好みのカラーテーマなど、小さな値をユーザーのブラウザに保存する必要があることがあります。任意の発信レスポンスに`WithCookie`でクッキーを付け、`WithoutCookie`でブラウザからクッキーを削除できます。`cookie`パッケージがクッキーを組み立て、`cookie.Forever`はブラウザが許す限り保持されるクッキーを作ります。

```go
package settings

import (
	"go.laravel.com/cookie"
	"go.laravel.com/web"
)

func UpdateTheme(r *web.Request) *web.Response {
	return web.Back().WithCookie(cookie.Forever("theme", "dark"))
}

func ForgetTheme(r *web.Request) *web.Response {
	return web.Back().WithoutCookie("theme")
}
```

クッキーの有効期間、属性、Laravelによるクッキーの暗号化の詳細は、[クッキーガイド](cookies.md)を参照してください。

<a name="redirects"></a>
## リダイレクト

フォームを保存したりアクションを完了した後は、通常、ページを直接レンダするのではなく、ユーザーを別のページへ送ります。パスや完全なURL（決済プロバイダのチェックアウトページなど）へリダイレクトするには、`web.Redirect`を返します。ユーザーを元のページへ戻すには、`web.Back`を返します。

```go
func Dashboard(r *web.Request) *web.Response {
	return web.Redirect("/home/dashboard")
}

func Update(r *web.Request) *web.Response {
	// ユーザーの設定を保存する

	return web.Back()
}
```

送信されたフォームが無効な場合、自分でリダイレクトして戻る必要はありません。バリデーションエラーを`web.Fail`に渡すと、Laravelはエラーと入力内容とともにユーザーをフォームへリダイレクトします。詳細は、バリデーションガイドの[バリデーション応答](validation.md#validation-responses)のセクションを参照してください。

<a name="redirecting-to-routes"></a>
### ルートへのリダイレクト

アプリケーションの[名前付きルート](routing.md#named-routes)の1つへリダイレクトするには、ルート名を指定して`web.RedirectRoute`を返します。後でルートのパスを変更しても、リダイレクトはそれに追従します。たとえば、投稿を作成するハンドラは新しい投稿のページへリダイレクトします。

```go
return web.RedirectRoute("posts.show", &post)
```

パラメータの名前を明示的に指定することもできます: `return web.RedirectRoute("posts.show", "post", &post)`。Laravelは`post`パラメータに投稿のIDを入れます。ルートがslugを指定している場合（例: `/posts/{post:slug}`）はslugを入れます。詳細は、URL生成ガイドの[モデルと独自の型](urls.md#models-and-your-own-types)のセクションを参照してください。

`/posts/{post}/comments/{comment}`へリダイレクトするには、`Post`と`Comment`を直接渡してもかまいません。

```go
return web.RedirectRoute("comments.show", &post, &comment)
```

パラメータに名前を付けたい場合は、名前とその値を順に渡します。

```go
return web.RedirectRoute("comments.show", "post", &post, "comment", &comment)
```

`urls.Route`と同様に、`web.RedirectRoute`は[`urls.Params`マップ](urls.md#route-parameters)も受け付けます。

```go
return web.RedirectRoute("comments.show", urls.Params{
	"post":    &post,
	"comment": &comment,
})
```

リダイレクトにクエリパラメータ（アクティブなタブやフィルタなど）を付けるには、`url.Values`で`WithQuery`をチェーンします。投稿のコメントセクションのように、ユーザーを宛先ページの特定のセクションへスクロールするには、`WithFragment`をチェーンします。たとえば、これは`/posts/42?tab=comments#reply`へリダイレクトします。

```go
return web.RedirectRoute("posts.show", &post).
	WithQuery(url.Values{"tab": {"comments"}}).
	WithFragment("reply")
```

<a name="redirecting-with-flashed-session-data"></a>
### フラッシュしたセッションデータによるリダイレクト

新しいページへのリダイレクトと[セッションへのデータのフラッシュ](session.md#flash-data)はよく組み合わされます。たとえばフォームが保存されたことを確認するバナーを表示する場合です。次のリクエストのために値をフラッシュするには、リダイレクトに`With`をチェーンします。

```go
func Update(r *web.Request) *web.Response {
	// ユーザーのプロフィールを更新する

	return web.Back().With("status", "Profile saved.")
}
```

フラッシュされた値は次のリクエストでのみ利用できます。ビューは[`session "status"`](templates.md#session-data)で読み取れます。アプリケーションがInertiaを使用している場合は、代わりに[`inertia.Flash`](inertia.md#flash-data)で値をフラッシュし、次のページがフラッシュデータとして受け取るようにします。

ハンドラ内のチェックが失敗した場合（クーポンの期限切れなど）は、そのフィールドと一緒にエラーを付けてユーザーを戻せます。フィールド名とメッセージを指定してリダイレクトに`WithError`をチェーンし、フォームが[入力を復元できる](requests.md#old-input)ように`WithInput`をチェーンします。

```go
return web.Back().WithError("coupon", "That coupon has expired.").WithInput()
```

さらに`WithError`をチェーンして他のフィールドにもエラーを付けたり、[フォームバリデーション](validation.md)が失敗した後のリダイレクトでは`*web.InputError`を`WithErrors`に渡したりできます。フラッシュデータはセッションに保存されるため、リダイレクトの`With`、`WithInput`、`WithError`、`WithErrors`は`web`ミドルウェアグループのルートでのみ機能します。

<a name="redirecting-to-the-intended-page"></a>
### 意図したページへのリダイレクト

ゲストが認証を必要とするページを訪問すると、[`Authenticate`](authentication.md#redirecting-guests)ミドルウェアがそのページのURLをセッションに保存し、ゲストをログインページへ送ります。ログイン後、`auth.RedirectIntended`が元々リクエストされたページへ送ります。セッションにそのようなページが存在しない場合は、渡したパスへリダイレクトします（名前付きルートへフォールバックするには`auth.RedirectIntendedRoute`を使用します）。

```go
package login

import (
	"go.laravel.com/auth"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	// ユーザーをログインさせる

	return auth.RedirectIntendedRoute("dashboard")
}
```

<a name="redirect-status-codes"></a>
### リダイレクトのステータスコード

デフォルトでは、リダイレクトは`302 Found`ステータスコードで応答します。別のステータスコードが必要な場合は、リダイレクトに`WithStatus`をチェーンします。たとえば`303`には`http.StatusSeeOther`、恒久的に移動したページには`http.StatusMovedPermanently`を使用します。

```go
return web.Redirect("/login").WithStatus(http.StatusSeeOther)

return web.Redirect("/pricing").WithStatus(http.StatusMovedPermanently)
```

古いアドレス用のハンドラが不要な場合は、代わりに[リダイレクトルート](routing.md#redirect-routes)を登録してもかまいません。

アプリケーションがInertiaを使用している場合、Laravelは`PUT`、`PATCH`、`DELETE`リクエストの後に[`302`リダイレクトを自動的に`303`へ変換する](inertia.md#redirects)ため、自分でステータスを設定する必要はありません。

<a name="files"></a>
## ファイル

請求書や所有者だけが閲覧すべきレポートのように、公開してはいけないファイルがあります。ユーザーがアクセス権を持つことを確認した後、ハンドラからディスク上のファイルを返せます。

<a name="file-downloads"></a>
### ファイルダウンロード

ユーザーのブラウザにファイルのダウンロードを促すには、ファイルのパスとブラウザが保存するファイル名を指定して`web.Download`を返します。ファイル自身の名前を保つには、名前として`""`を渡します。

```go
func Report(r *web.Request) *web.Response {
	return web.Download("storage/reports/q3.pdf", "Q3 Report.pdf")
}
```

<a name="file-responses"></a>
### ファイルレスポンス

ファイルをダウンロードせずにブラウザで直接表示する（画像やPDFなど）には、`web.File`を返します。たとえば、このハンドラは`/invoices/{invoice}`のようなルートの請求書を表示します。

```go
package invoices

import (
	"fmt"

	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("invoice")
	if err != nil {
		return web.Fail(err)
	}

	return web.File(fmt.Sprintf("storage/invoices/%d.pdf", id))
}
```

`web.Download`と`web.File`のどちらでも、Laravelはファイルの拡張子から`Content-Type`ヘッダを設定し、条件付きリクエストと範囲リクエストに応答するため、ブラウザはファイルをキャッシュし、中断したダウンロードを再開できます。ファイルが存在しない場合は、Laravelは`404`で応答します。相対パスは、プロセスの作業ディレクトリではなく、アプリケーションの[ベースパス](configuration.md#the-base-path)を基準に解決されます。

> [!WARNING]
> 信頼できないユーザー入力（`r.PathValue`からの生のファイル名など）からファイルのパスを直接組み立てないでください。`..`や先頭の`/`を含むパスは、ユーザーがアプリケーションの読み取れる任意のファイルを読み取れる可能性があります。`r.PathInt`が返すような整数IDを使うか、データベースからパスを引くか、代わりに[ストレージディスク](filesystem.md)からファイルを配信してください。

拡張子なしで保存されるファイルは、`WithHeader`でコンテンツタイプを自分で設定します。

```go
return web.File(fmt.Sprintf("storage/avatars/%d", id)).WithHeader("Content-Type", "image/png")
```

このレスポンスのためだけにディスク上へ一時ファイルを生成した場合（一回限りのエクスポートなど）は、ファイルを削除する関数を`r.AfterResponse`に登録します。Laravelはレスポンスが送信された後にその関数を呼び出します。

```go
path := "storage/exports/tmp-users.csv"

// エクスポートを書き出す

r.AfterResponse(func() { os.Remove(path) })

return web.Download(path, "users.csv")
```

[ストレージディスク](filesystem.md)（S3バケットなど）上のファイルには、`web.DiskFile`と`web.DiskDownload`を使用します。どちらもディスクとディスク上のファイルのパスを受け取り、`storage.From`はアプリケーションのデフォルトディスクを返します。

```go
return web.DiskDownload(storage.From(r), "invoices/2026-11.pdf", "invoice.pdf")
```

> [!NOTE]
> Laravelは`public`ディレクトリのファイルをルートなしで配信します。ハンドラが配信するかどうかを判断するプライベートファイルには、`web.File`と`web.Download`を使用してください。

<a name="downloads-of-generated-content"></a>
### 生成されたコンテンツのダウンロード

CSVエクスポートのように、一時ファイルを先にディスクへ書き出さずに、生成したコンテンツをダウンロードとして提供したいことがあります。ファイル名と任意の`io.Reader`を指定して`web.Attachment`を返すと、Laravelは名前からコンテンツタイプを設定します。

```go
package users

import (
	"encoding/csv"
	"strings"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Export(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().Get(r)
	if err != nil {
		return web.Fail(err)
	}

	var export strings.Builder

	rows := csv.NewWriter(&export)
	rows.Write([]string{"name", "email"})
	for _, user := range users {
		rows.Write([]string{user.Name, user.Email})
	}
	rows.Flush()

	return web.Attachment("users.csv", strings.NewReader(export.String()))
}
```

`web.Attachment`は読み取った内容をそのまま送信するので、メモリに保持せずに別サービスからのダウンロードをそのまま渡すこともできます。たとえば、このハンドラは請求サービスが返した請求書PDFを送信します。Laravelはダウンロードの送信後に請求サービスのレスポンスボディを閉じます。

```go
package invoices

import (
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	invoice, err := httpclient.EnsureSuccessful().
		Stream(r, http.MethodGet, "https://billing.example.com/invoices/7.pdf")
	if err != nil {
		return web.Fail(err)
	}

	return web.Attachment("invoice.pdf", invoice.Body)
}
```

大きなエクスポートでは、ファイル全体をメモリに保持するのは現実的ではありません。代わりに[`web.StreamDownload`](#streamed-responses)を返します。これはコードが書き込むたびに行を送信します。

<a name="streamed-responses"></a>
## ストリームレスポンス

トークンごとに届くAIモデルの返信やデプロイのライブ出力のように、生成に時間がかかるレスポンスがあります。ストリームレスポンスはレスポンス全体が準備できるまで待つ代わりに、コードが書き込んだ時点で各断片をクライアントへ送信します。

レスポンスをストリームするには、本文を書き込む関数とともに`web.Stream`を返します。Laravelはハンドラが戻ったときにその関数を呼び出し、各書き込みをすぐにクライアントへ送信します。

```go
package deploys

import (
	"fmt"
	"io"

	"go.laravel.com/web"
)

func Deploy(r *web.Request) *web.Response {
	return web.Stream(func(w io.Writer) error {
		for _, step := range []string{"Building", "Migrating", "Done"} {
			// ステップを実行する

			if _, err := fmt.Fprintln(w, step); err != nil {
				return err
			}
		}

		return nil
	})
}
```

クライアントが切断すると書き込みは失敗するので、書き込みのエラーを返すと関数は停止します。関数がそれ以外のエラーを返した場合、Laravelはそのエラーを[報告](errors.md#reporting-errors)し、レスポンスを唐突に終了するため、クライアントはストリームが途中で切れたことを認識できます。関数が実行される時点で、Laravelはすでにステータスとヘッダを送信しているので、エラーをエラーページにすることはできません。ユーザーがデプロイを閲覧できるかどうかなど、確認できることはストリームを返す前にハンドラ内で確認してください。

ストリームレスポンスはデフォルトで`text/plain`を使用します。別のコンテンツタイプを送信するには、レスポンスに`WithHeader`をチェーンします。

```go
func Answer(r *web.Request) *web.Response {
	return web.Stream(func(w io.Writer) error {
		_, err := io.WriteString(w, "# Summary\n\nHere is the streamed Markdown reply.")

		return err
	}).WithHeader("Content-Type", "text/markdown")
}
```

ブラウザにストリームをファイルとして保存させたい場合は、代わりに`web.StreamDownload`を返します。ファイルの名前と同じ種類の関数を受け取り、名前からコンテンツタイプを設定します。たとえば、このハンドラはすべての投稿をCSVの行としてストリームし、[`LazyByID`](models.md#chunking-and-streaming)でデータベースから1,000件ずつ投稿を読み取ります。

```go
package posts

import (
	"encoding/csv"
	"io"
	"strconv"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Export(r *web.Request) *web.Response {
	posts := model.Query[models.Post]().LazyByID(r, 1000)

	return web.StreamDownload("posts.csv", func(w io.Writer) error {
		rows := csv.NewWriter(w)
		for post, err := range posts {
			if err != nil {
				return err
			}
			if err := rows.Write([]string{strconv.FormatInt(post.ID, 10), post.Title}); err != nil {
				return err
			}
		}

		rows.Flush()

		return rows.Error()
	})
}
```

ルートの[タイムアウト](routing.md#timeouts)はハンドラに適用されますがストリームには適用されないため、ストリームは送信するものがある限り実行され続けます。

> [!NOTE]
> Laravelはハンドラが戻った後、レスポンス本文を送信する前にセッションを保存します。[セッション](session.md)の変更は、ストリームを返す前のハンドラ内で行ってください。書き込み関数の中では行わないでください。

フロントエンドでは、`@laravel/stream-react`または`@laravel/stream-vue`の`useStream`フックでストリームレスポンスを消費できます。フロントエンド用のパッケージをインストールします。

```shell
npm install @laravel/stream-react
```

`useStream`は`POST`リクエストを送信するので、`routes/web.go`で`route.Post`を使ってルートを登録します。たとえば`route.Post("/deploy", deploys.Deploy)`です。フックは`web`グループが設定する`XSRF-TOKEN`クッキーからCSRFトークンを読み取ります。`send`を呼び出すと、フックは受信する各チャンクを自動的に`data`へ追加します。

```tsx
import { useStream } from "@laravel/stream-react";

export default function Deploy() {
    const { data, isFetching, isStreaming, send } = useStream("/deploy");

    return (
        <div>
            <pre>{data}</pre>
            {isFetching && <p>Connecting...</p>}
            <button onClick={() => send({})} disabled={isStreaming}>
                Deploy
            </button>
        </div>
    );
}
```

<a name="streamed-json-responses"></a>
### ストリームJSONレスポンス

データベース内のすべてのユーザーのような大きなリストをJSONとして返す必要がある場合、リスト全体を一度にメモリへ読み込むのは遅く高コストになりえます。代わりに`web.StreamJSON`を返します。これは項目が届くたびにエンコードして送信します。

`web.StreamJSON`には、モデルクエリの[`LazyByID`](models.md#chunking-and-streaming)のようなイテレータを渡します。これはデータベースから行をバッチで読み取ります。Laravelは項目をJSON配列として送信します。

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Index(r *web.Request) *web.Response {
	return web.StreamJSON(model.Query[models.User]().LazyByID(r, 500)) // [{"id":1,...},...]
}
```

配列をトップレベルのキーの下でJSONオブジェクトにラップしたい場合は、`Key`を指定して`web.JSONStream`を組み立て、その`Response`メソッドを呼び出します。

```go
return web.JSONStream[models.User]{
	Items: model.Query[models.User]().LazyByID(r, 500),
	Key:   "users",
}.Response() // {"users":[{"id":1,...},...]}
```

クエリが途中で失敗した場合、Laravelはエラーを[報告](errors.md#reporting-errors)し、レスポンスを唐突に終了するため、クライアントは完成したように見えるリストではなく不完全なJSONを受け取ります。

フロントエンドでは、`@laravel/stream-react`または`@laravel/stream-vue`の`useJsonStream`フックがストリームレスポンスを読み取り、ストリームが終了したらJSONをパースします。

```tsx
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

export default function Users() {
    const { data, send } = useJsonStream<{ users: User[] }>("/users");

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li key={user.id}>{user.name}</li>
                ))}
            </ul>
            <button onClick={() => send({})}>Load Users</button>
        </div>
    );
}
```

<a name="event-streams"></a>
### イベントストリーム

ライターが投稿を公開するたびに投稿数を表示するダッシュボードのように、サーバで起きたことをリアルタイムにページへ更新をプッシュしたい場合は、1本の長命な接続でサーバ送信イベント（`text/event-stream`）を送信します。`web.StreamEvents`に、各`web.Event`に対して`send`を呼び出し任意のエラーを返す関数を渡します。`Name`のないイベントは`update`イベントとして送信されます。たとえば、このハンドラは5秒ごとに投稿数を送信します。

```go
package posts

import (
	"time"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Count(r *web.Request) *web.Response {
	return web.StreamEvents(func(send func(web.Event) error) error {
		ticker := time.NewTicker(5 * time.Second)
		defer ticker.Stop()

		for {
			count, err := model.Query[models.Post]().Count(r)
			if err != nil {
				return err
			}
			if err := send(web.Event{Data: count}); err != nil {
				return err
			}

			select {
			case <-r.Done():
				return nil
			case <-ticker.C:
			}
		}
	})
}
```

`send`はクライアントが切断すると失敗するので、そのエラーを返すと関数はクリーンに停止します。関数がそれ以外のエラーを返した場合、Laravelはそれを[報告](errors.md#reporting-errors)し、最終的な`</stream>`イベントを送信せずにストリームを終了します。例が`r.Done()`で行っているように、リクエストが終了したら関数を停止させてください。さもないとユーザーがページを離れた後も実行され続けます。失敗しない`iter.Seq[web.Event]`をすでに持っている場合は、代わりに`web.Events`に渡してください。

Laravelはイベントの`Data`を、文字列または`[]byte`の場合はそのまま、それ以外はJSONとして送信します。ブラウザが個別にリッスンできるカスタム名をイベントに付けたい場合は、その`Name`を設定します。HTML（たとえば公開された投稿ごとのテーブル行）を送信するには、ビュー名とそのデータを持つ`web.Partial`を渡すと、Laravelがイベントのためにビューをレンダします。

```go
if err := send(web.Event{
	Name: "post-published",
	Data: web.Partial{View: "posts.row", Data: post},
}); err != nil {
	return err
}
```

フロントエンドでは、`@laravel/stream-react`または`@laravel/stream-vue`の`useEventStream`フックが`update`イベントをリッスンし、到着するたびに`message`を更新します。

```tsx
import { useEventStream } from "@laravel/stream-react";

export default function PostCount() {
    const { message } = useEventStream("/posts/count");

    return <div>{message}</div>;
}
```

イテレータのイベントが尽きると、Laravelは`</stream>`を含む最終的な`update`イベントを送信し、`@laravel/stream`フックがストリームの終了を認識できるようにします。ブラウザの`EventSource` APIで手作業でストリームを消費する場合は、`</stream>`が届いたときに接続を閉じてください。そうしないとブラウザが自動的に再接続します。

```js
const source = new EventSource("/posts/count");

source.addEventListener("update", (event) => {
    if (event.data === "</stream>") {
        source.close();

        return;
    }

    console.log(event.data);
});
```

別の最終イベントを送信したい、または最終イベントを省略したい場合は、`web.EventStream`を組み立ててその`Response`メソッドを呼び出します。

```go
return web.EventStream{
	Events: events,
	End:    &web.Event{Name: "done", Data: "complete"},
}.Response()

return web.EventStream{
	Events:          events,
	WithoutEndEvent: true,
}.Response()
```

イベントが届かない間は、プロキシが接続を閉じないように、Laravelは15秒ごとにコメントを送信します。

<a name="responses-of-your-own"></a>
## 独自のレスポンス

アプリケーションの複数のハンドラが同じ種類のレスポンスを返す場合は、`*web.Response`を返す専用の関数を用意できます。たとえば、バックグラウンド処理をキューに投入するAPIで、ペイロードを`202 Accepted`ステータスのJSONとしてエンコードする`Accepted`関数を定義できます。

```go
package responses

import (
	"net/http"

	"go.laravel.com/web"
)

// Acceptedは処理をキューに投入したリクエストに応答する。
func Accepted(value any) *web.Response {
	return web.JSON(value).WithStatus(http.StatusAccepted)
}
```

ハンドラは`responses.Accepted(job)`を返せるようになり、これが`*web.Response`を返すので、他のレスポンスと同じように`WithHeader`、`WithCookie`、`WithoutCookie`をチェーンできます。

<a name="testing"></a>
## テスト

ルートが返すレスポンスをテストするには、[テストクライアント](testing.md)でリクエストを送信し、各レスポンスにアサーションをチェーンします。たとえば、これらのテストは`/feed`がRSSコンテンツタイプを返すことと、プロフィールの保存がステータスメッセージ付きで元に戻すリダイレクトを行うことを検証します。`From`はリクエスト元のページを設定し、`AssertRedirectBack`はレスポンスがそのページへリダイレクトしたことを検証します。

```go
package feature_test

import (
	"net/url"
	"testing"

	"app/tests"
)

func TestTheFeedIsRSS(t *testing.T) {
	tests.New(t).Get("/feed").
		AssertOK().
		AssertHeader("Content-Type", "application/rss+xml")
}

func TestSavingTheProfileRedirectsBack(t *testing.T) {
	tests.New(t).From("/profile").Post("/profile", url.Values{"name": {"Taylor"}}).
		AssertRedirectBack().
		AssertSessionHas("status", "Profile saved.")
}
```

テストクライアントはストリームレスポンスを最後まで読み切ってから返すので、`AssertSee`はストリームの本文全体を検証します。ステータスコード、ヘッダ、クッキー、リダイレクト、JSONレスポンスのアサーションの詳細は、テストガイドの[利用可能なアサーション](testing.md#available-assertions)のセクションを参照してください。リダイレクト先のページを検査したい場合は、[リダイレクトの追跡](testing.md#following-redirects)を参照してください。
