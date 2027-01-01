# ビュー

- [イントロダクション](#introduction)
- [ビューの作成とレンダ](#creating-and-rendering-views)
    - [ネストされたビューディレクトリ](#nested-view-directories)
    - [ビューの存在確認](#determining-if-a-view-exists)
    - [ビューを文字列にレンダ](#rendering-a-view-to-a-string)
- [ビューへのデータ渡し](#passing-data-to-views)
    - [全ビューとのデータ共有](#sharing-data-with-all-views)
    - [マークアップの渡し](#passing-markup)
- [フラグメントのレンダ](#rendering-fragments)
- [ビューのリロードとデプロイ](#reloading-and-deploying-views)
- [パッケージからのビュー](#views-from-packages)
- [ビューのテスト](#testing-views)

<a name="introduction"></a>
## イントロダクション

ルートハンドラからHTMLドキュメント全体を文字列として返すのは実用的ではありません。ビューを使えば、HTMLを`resources/views`配下の専用ファイルに分離でき、ハンドラはページに必要なデータの読み込みに集中できます。

Laravelのビューは[テンプレート](templates.md)で、Goの[`html/template`](https://pkg.go.dev/html/template)を使って書かれており、HTMLテキスト、属性、URLなど、値が表示される位置に応じてすべての値がエスケープされます。たとえば、`resources/views/greeting.html`にあるシンプルなあいさつビューは次のようになります。

```html
<!-- resources/views/greeting.html -->

<html>
    <body>
        <h1>Hello, {{.}}</h1>
    </body>
</html>
```

新しいLaravelアプリケーションはUIの大部分を[Inertia](inertia.md)とReactで構築します。これはインタラクティブなWebアプリケーションに最適です。ビューは、[htmx](https://htmx.org)のようなツールを含め、サーバレンダのHTMLページが必要なときに役立つほか、Inertiaの[ルートビュー](inertia.md#the-root-view)やHTML[メール](mail.md)でも使います。

> [!NOTE]
> ループ、レイアウト、ヘルパなどテンプレート構文の詳細をお探しですか？[テンプレートガイド](templates.md)をご覧ください。

<a name="creating-and-rendering-views"></a>
## ビューの作成とレンダ

ビューを作成するには、`.html`拡張子のファイルを`resources/views`に置き、ハンドラから`web.View`で返します。

```go
package greetings

import "go.laravel.com/web"

func Show(r *web.Request) *web.Response {
	return web.View("greeting", "James")
}
```

第1引数はビューの名前（`resources/views`内のパスから`.html`拡張子を除いたもの）、第2引数はビューに渡すデータで、ビューはこれを`.`として読み取ります。データが不要なビューには`nil`を渡します: `web.View("about", nil)`。

ビューはハンドラが返った直後にレンダされます。ビューが存在しない場合や、データにないフィールドを読み取る場合、Laravelは`500`エラーで応答します。[デバッグモード](errors.md#debug-mode)では、エラーページにビュー名と失敗した行が表示されます。

ハンドラのロジックや独自のデータが不要な静的ページは、`routes/web.go`で[`route.View("/about", "about", nil)`](routing.md#view-and-inertia-routes)を使って直接登録できます。

<a name="nested-view-directories"></a>
### ネストされたビューディレクトリ

ビューは`resources/views`配下のサブディレクトリに整理できます。ネストされたビューを参照するには「ドット」記法を使うため、`resources/views/admin/profile.html`は`admin.profile`としてレンダされます。

```go
return web.View("admin.profile", user)
```

ビューは同じドット記法で他のネストされたビューをインクルードします（`{{template "admin.sidebar" .}}`）。ドットはディレクトリを表すため、ファイル名にはドットを含めないでください。

<a name="determining-if-a-view-exists"></a>
### ビューの存在確認

一部のレコードには専用のビューがあり、残りには共通ビューを使うページがあります。たとえば、一部のプランだけ独自レイアウトを持つ料金ページなどです。レンダする前にビューが存在するかを確認するには、リクエストとビュー名を指定して`view.Exists`を呼びます。アプリケーションのビューと[パッケージ](#views-from-packages)が登録したビューの両方を確認します。

```go
name := "plans." + plan.Slug
if !view.Exists(r, name) {
	name = "plans.default"
}

return web.View(name, plan)
```

<a name="rendering-a-view-to-a-string"></a>
### ビューを文字列にレンダ

HTTPレスポンスではなく、ビューのレンダ済みHTMLが必要になることがあります（たとえば、生成したレポートを[ファイルストレージ](filesystem.md)に保存する場合）。リクエスト、ビュー名、データを指定して`view.Render`を呼ぶと、HTMLがバイト列として返ります。

```go
package reports

import (
	"go.laravel.com/storage"
	"go.laravel.com/view"
	"go.laravel.com/web"
)

type Summary struct {
	Month  string
	Orders int
}

func Store(r *web.Request) *web.Response {
	html, err := view.Render(r, "reports.summary", Summary{Month: "October", Orders: 42})
	if err != nil {
		return web.Fail(err)
	}

	if err := storage.From(r).Put(r, "reports/october.html", html); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/reports")
}
```

[ジョブ](queues.md)や[コマンド](console.md)では、`r`の代わりに受け取った`ctx`を渡します。リクエストがない場合でも、ビューは`route`でリンクを組み立て、`config`を読めますが、リクエストを読むヘルパ（`csrfField`、`auth`、`head`）はレンダを失敗させます。

> [!WARNING]
> サイトのレイアウトは通常`head`を呼ぶため、そのレイアウトを継承するビューはジョブやコマンドからレンダできません。そのようなビューには、リクエストのヘルパを一切呼ばない専用の小さなレイアウトを用意してください。

<a name="passing-data-to-views"></a>
## ビューへのデータ渡し

ビューはハンドラから1つの値を受け取ります。ほとんどのページは複数のもの（タイトルとユーザー一覧など）を表示するため、構造体を渡します。そうすると各フィールドがビューから名前で読み取れる値になります。たとえば、次のハンドラはユーザーを読み込んでタイトルと一緒にビューに渡すので、下のビューは`.Users`をループして`{{.Title}}`をレンダできます。

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type IndexPage struct {
	Title string
	Users []models.User
}

func Index(r *web.Request) *web.Response {
	users, err := model.Query[models.User]().OrderBy("name").Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.View("users.index", IndexPage{Title: "Users", Users: users})
}
```

```html
<!-- resources/views/users/index.html -->

<h1>{{.Title}}</h1>

<ul>
    {{range .Users}}
        <li>{{.Name}}</li>
    {{end}}
</ul>
```

ビューが読み取れるのはエクスポートされたフィールドとメソッドだけなので、大文字で始まる名前にしてください。構造体を定義すると、複数のハンドラが同じビューをレンダするときに、すべてのハンドラが正しいフィールドを渡していることをコンパイラがチェックするため特に便利です。`map[string]any`を渡すこともできますが、キーをスペルミスしてもエラーにならず何もレンダされません。

<a name="sharing-data-with-all-views"></a>
### 全ビューとのデータ共有

アプリケーションのすべてのビューが同じ値（たとえばサポート用メールアドレス）を必要とする場合は、各ハンドラから渡す代わりに、`config`ヘルパで[設定](configuration.md)から読み取ります。

```html
<a href="mailto:{{config.Mail.FromAddress}}">Contact support</a>
```

設定にない値については、それを返す関数を`bootstrap/app.go`の`ViewFuncs`オプションに追加します。方法はテンプレートガイドの[独自の関数](templates.md#functions-of-your-own)の節をご覧ください。

リクエストごとに変わるデータ（たとえばユーザーが作業中のチーム）については、[ミドルウェア](middleware.md)内で`view.Share`を呼びます。`view.Share`は値を持つリクエストのコピーを返すので、そのコピーを`next`に渡します。そのリクエスト中にレンダされるビューだけが共有値を受け取ります。

```go
package teams

import (
	"go.laravel.com/model"
	"go.laravel.com/view"
	"go.laravel.com/web"

	"app/models"
)

func ShareCurrent(r *web.Request, next web.Next) *web.Response {
	id, ok := r.Session().Value[int64]("team_id")
	if !ok {
		return next(r)
	}

	team, err := model.Find[models.Team](r, id)
	if err != nil {
		return web.Fail(err)
	}

	return next(view.Share(r, "team", team))
}
```

`ShareCurrent`を`bootstrap/app.go`の`web`ミドルウェアグループに`m.Web.Append(web.MiddlewareFunc(teams.ShareCurrent))`で追加します。これで、そのリクエストがレンダするすべてのビュー（レイアウトを含む）が`shared`でチームを読めるようになります。これは、そのリクエストがその名前を共有していない場合には何も返しません。

```html
{{with shared "team"}}<span>{{.Name}}</span>{{end}}
```

2つのミドルウェアが同じ名前で値を共有する場合、ビューはハンドラに近い方のミドルウェアの値を受け取ります。ログイン中のユーザーは共有する必要はありません。`{{user}}`がどのビューでもそれを返し、ゲストの場合は何も返さないからです。

<a name="passing-markup"></a>
### マークアップの渡し

ビューは出力するすべての文字列をエスケープするため、ハンドラで構築した生のHTMLは文字どおりのテキストとして表示されます。信頼できるHTMLマークアップ（Markdownから変換した投稿本文など）をレンダしたい場合は、`template.HTML`としてビューに渡します。ここで`renderMarkdown`は、選択したライブラリでMarkdownを変換する独自の関数です。

```go
package posts

import (
	"html/template"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type ShowPage struct {
	Post models.Post
	Body template.HTML
}

func Show(r *web.Request) *web.Response {
	post, err := model.Find[models.Post](r, r.PathValue("post"))
	if err != nil {
		return web.Fail(err)
	}

	return web.View("posts.show", ShowPage{Post: post, Body: template.HTML(renderMarkdown(post.Body))})
}
```

するとビューは`{{.Body}}`をマークアップとして出力します。

> [!WARNING]
> 信頼できないユーザー入力を、まずエスケープまたはサニタイズせずに`template.HTML`へ変換しないでください。エスケープされていないHTMLは書かれたとおりにレンダされ、クロスサイトスクリプティング（XSS）攻撃を許す可能性があります。

<a name="rendering-fragments"></a>
## フラグメントのレンダ

リクエストがページの一部のセクションだけを必要とすることがあります。たとえば、送信後に[htmx](https://htmx.org)がその場で差し替えるフォームなどです。2つ目のビューでマークアップを重複させる代わりに、既存のビューから名前付きブロックを1つレンダします。たとえば、このビューはフォームを`form`ブロックとして定義しています。

```html
<!-- resources/views/posts/create.html -->

{{template "layout" .}}

{{define "content"}}{{template "form" .}}{{end}}

{{define "form"}}
<form method="POST" action="/posts" hx-post="/posts" hx-swap="outerHTML">
    {{csrfField}}
    <input name="title" value="{{old "title" .}}">
    {{with error "title"}}<p class="error">{{.}}</p>{{end}}
</form>
{{end}}
```

レスポンスの`Fragment`を呼ぶと、レイアウトやページの残りは含めず、`form`ブロックだけをレンダします。

```go
return web.View("posts.create", "").Fragment("form")
```

1つのハンドラがページ全体の読み込みと部分更新の両方を扱う場合は、リクエストがページの一部を要求したときだけ`Fragment`を呼びます。htmxは自身のリクエストごとに`HX-Request`ヘッダを送信します。

```go
res := web.View("posts.create", "")
if r.Header.Get("HX-Request") != "" {
	res = res.Fragment("form")
}

return res
```

これで`/posts/create`への通常のアクセスはページ全体をレンダし、htmxは`form`ブロックのみを受け取ります。

htmxがその場で差し替えるフォームが[バリデーション](validation.md)に失敗した場合は、リダイレクトする代わりにエラー付きでフォームを送り返します。バリデーションエラーは`errors.AsType`で取り出し、`WithErrors`でビューに渡すと、ビューの`error`および`errors`ヘルパがそれを表示します。

```go
package posts

import (
	"errors"
	"net/http"

	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type StorePost struct {
	Title string `json:"title"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Title, rule.Required, rule.Max(255)))
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		invalid, ok := errors.AsType[*web.InputError](err)
		if !ok {
			return web.Fail(err)
		}

		return web.View("posts.create", form.Title).
			Fragment("form").
			WithErrors(invalid).
			WithStatus(http.StatusUnprocessableEntity)
	}

	// 投稿を保存

	return web.Redirect("/posts")
}
```

ハンドラがリダイレクトしないため、Laravelは旧入力をフラッシュしません。このハンドラが`form.Title`でしているように、ユーザーが入力した値を自分でビューに渡すと、ビューがそれを`old`のデフォルト値として使います。デフォルトでは、htmxは`422`レスポンスを差し替えないので、[設定してください](https://htmx.org/docs/#response-handling)。

<a name="reloading-and-deploying-views"></a>
## ビューのリロードとデプロイ

[デバッグモード](configuration.md#debug-mode)では、Laravelは`resources/views`のビューをディスクから読み込み、変更されると再度読み込むため、編集内容はアプリケーションを再起動しなくても反映されます。`npm run dev`の実行中は、ビューを保存するとブラウザでもページがリロードされます。

デバッグモード以外では、Laravelはアプリケーションのバイナリにコンパイルされたビューを使います。新しいアプリケーションは`resources/resources.go`で`resources/views`ディレクトリを埋め込み、`bootstrap/app.go`の`Views`オプションとしてLaravelに渡すため、サーバに`resources/views`のコピーは不要です。Laravelはアプリケーションの起動時にすべてのビューを解析するので、構文エラーを含むビューがあると、ファイル名を示すエラーでアプリケーションが停止します。

<a name="views-from-packages"></a>
## パッケージからのビュー

ページやメールを提供する[パッケージ](packages.md)は、独自のビューをモジュールに埋め込んで同梱し、`Register`メソッドの`app.Views`で名前空間に登録します。

```go
//go:embed views
var views embed.FS

func (q *Quotes) Register(app *laravel.Registrar) error {
	files, err := fs.Sub(views, "views")
	if err != nil {
		return err
	}
	app.Views("inspire", files)

	return nil
}
```

パッケージのビューは`namespace::`接頭辞で参照するため、`inspire::quote`はパッケージの`views/quote.html`に解決されます。Laravel自身の[メールコンポーネント](mail.md#mail-components)は`mail`名前空間にあります。

アプリケーションでパッケージのビューを上書きするには、カスタマイズしたビューを`resources/views/vendor/inspire/quote.html`に置きます。Laravelはパッケージのコピーにフォールバックする前にこのファイルを確認します。パッケージのコピーから始めるには、名前空間とビュー名を指定して`vendor:publish`を実行し、書き出されたファイルを編集します。

```shell
laravel vendor:publish inspire quote
```

<a name="testing-views"></a>
## ビューのテスト

[HTTPテスト](testing.md)では、レスポンスがレンダしたビューをアサートし、渡されたデータを検査できます。

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTheUsersPageListsUsers(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.Get("/users").
		AssertOK().
		AssertViewIs("users.index").
		AssertViewHas("Users.0.Name", "Taylor").
		AssertViewWhere("Users", func(users []models.User) bool { return len(users) == 1 })
}
```

`AssertViewHas`、`AssertViewMissing`、`AssertViewPresent`、`AssertViewWhere`はドット区切りの構造体フィールド、マップキー、リストインデックスのパスを受け取り、`web.View`に直接渡されたデータ（ミドルウェアが[共有](#sharing-data-with-all-views)したデータではない）を検査します。レンダされたHTML出力自体をアサートするには`AssertSee`を使います。これはビューがエスケープしたかどうかに関係なくテキストと一致するため、`AssertSee("Tom & Jerry")`は`Tom &amp; Jerry`に一致します。

ページ全体を一度に確認するには、ビュー名と期待するデータを`AssertRenders`に渡します。Laravelはそのビューをレスポンスのリクエストとセッションでレンダし、HTMLを比較して、差分の場所を表示します。

```go
client.Get("/greeting").AssertOK().AssertRenders("greeting", "James")
```
