# バリデーション

- [イントロダクション](#introduction)
- [バリデーションクイックスタート](#validation-quickstart)
    - [入力の定義](#defining-the-input)
    - [リクエストの処理](#handling-the-request)
    - [オプションのフィールド](#optional-fields)
    - [リクエストが省略できるフィールド](#fields-a-request-may-leave-out)
    - [入力フィールドの変換](#transforming-input-fields)
    - [フィールドの最初の失敗で停止する](#bail)
    - [バリデーションのレスポンス](#validation-responses)
- [エラーと以前の入力の表示](#errors-and-old-input)
    - [複数のフォームがあるページ](#pages-with-several-forms)
- [リクエストからの認可とルール](#request-hooks)
    - [リクエストの認可](#authorizing-the-request)
    - [リクエストからのルール追加](#adding-rules-from-the-request)
- [Precognitionによるライブバリデーション](#precognition)
- [ハンドラ内でのバリデーション](#validating-in-a-handler)
    - [ハンドラ内でのルール追加](#adding-rules-in-the-handler)
    - [バリデーション後のエラー追加](#adding-errors-after-validation)
- [利用できるルール](#rules)
    - [テキストと選択肢](#text-and-choices)
    - [サイズと数値](#sizes-and-numbers)
    - [日付と時刻](#dates-and-times)
    - [フォーマット](#formats)
    - [存在と承諾](#presence-and-acceptance)
    - [データベースレコード](#database-records)
    - [パスワード](#passwords)
    - [現在のパスワード](#current-password)
    - [ファイル](#files)
- [条件付きルール](#conditional-rules)
- [ネストされたオブジェクト](#nested-objects)
- [リストのバリデーション](#validating-lists)
    - [ContainsとDistinct](#contains-and-distinct)
- [カスタムメッセージとラベル](#custom-messages-and-labels)
- [カスタムルール](#custom-rules)
    - [データベースへのクエリ](#querying-the-database)
- [リクエストを使わないデータのバリデーション](#validating-data-without-a-request)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

バリデーションを使うと、アプリケーションが受け取る入力を使う前にチェックできます。たとえば、会員登録フォームにはメールアドレスが含まれているべきですし、APIクライアントが商品を`-3`個注文できるべきではありません。Laravelでは、期待する入力をGoの構造体として記述し、そのフィールドにルールを設定します。ハンドラは1回の呼び出しでリクエストから構造体を埋め、入力がすべてのルールを通過した後だけ処理を続けます。通過しない場合、Laravelはユーザーをフォームにリダイレクトして修正が必要な箇所を表示します。APIクライアントには代わりにエラーを列挙したJSONレスポンスが返ります。

Laravelにはテキスト、数値、日付、メールアドレスのようなフォーマット、ファイル、データベースレコードのためのルールが用意されており、独自のルールも書けます。各部分がどのように組み合わさるかを見るために、フォームをバリデーションする完全な例を見てみましょう。

<a name="validation-quickstart"></a>
## バリデーションクイックスタート

たとえば、アプリケーションでユーザーがブログ投稿を書けるとします。`routes/web.go`では、あるルートが新規投稿のフォームを表示し、別のルートがユーザーがフォームを送信した後に投稿を保存します。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/routing"

	"app/handlers/posts"
)

func Web(route *routing.Router, cfg *config.Config) {
	route.Get("/posts/create", posts.Create).Name("posts.create")
	route.Post("/posts", posts.Store).Name("posts.store")
}
```

<a name="defining-the-input"></a>
### 入力の定義

次に、投稿用のハンドラを保持するパッケージで、フォームの入力を`json`タグ付きの構造体として記述します。[`r.Bind`](requests.md#retrieving-input)の場合と同じです。続いて、`validation.For`と`rule.Field`でフィールドにルールを関連付ける`Rules`メソッドを構造体に定義します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.Body, rule.Required),
	)
}
```

Laravelは記述した順序で各フィールドのルールをチェックし、入力を読み取るときとエラーを報告するときに、各フィールドポインタをその`json`タグ名と対応付けます。各フィールドはその構造体ポインタ（`&f.Title`）で参照されるため、フィールド名を打ち間違えるとコンパイルに失敗します。利用できるルールについて詳しくは、[利用できるルール](#rules)をご覧ください。

フィールドのGoの型に対してルールを書く必要はありません。Laravelが型をチェックしてくれるからです。`string`フィールドはテキストのみを受け付け、`int`フィールドは整数のみを受け付けます。たとえば、`age=abc`は"The age field must be an integer."で失敗し、そのフィールドの他のルールは実行されません。

<a name="handling-the-request"></a>
### リクエストの処理

続いて、`Store`ハンドラで構造体の型を指定して`r.Validate`を呼び出します。`Validate`はリクエストから構造体を埋め、ルールに対して入力をチェックします。入力が失敗した場合、`Validate`はエラーを返すので、それをそのまま`web.Fail`に渡します。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

`Store`ハンドラの残りの部分は、入力が構造体に適合しすべてのルールを通過したときだけ実行されます。適合しない場合、`web.Fail`はエラーを添えてユーザーをフォームに戻し、ハンドラは投稿を決して作成しません。

許可する各フィールドは、このハンドラが`Title`と`Body`に対して行うように、自分でモデルにコピーしてください。書いた構造体リテラルが、リクエストが設定できる唯一のカラムを列挙するので、ユーザーがフォームに`is_admin=1`を追加して、表示したこともないカラムを変更することはできません。モデル構造体そのものにバリデーションして入力してはいけません。そうすると、リクエストがモデルのすべてのフィールドを設定できてしまいます。詳しくは、モデルガイドの[フォームからの値の取得](models.md#taking-values-from-a-form)の節をご覧ください。

<a name="optional-fields"></a>
### オプションフィールド

ユーザーがフィールドを空のままにできる場合（投稿の抜粋など）、`rule.Required`を省略します。Laravelのデフォルトの`TrimStrings`と`ConvertEmptyStrings`[ミドルウェア](middleware.md#laravels-default-middleware)は、バリデーションが実行される前に空のテキスト入力を`null`に変換します。ユーザーが実際にフィールドへ入力した場合は、そのフィールドの他のルールが引き続き値をチェックします。

```go
type StorePost struct {
	Title   string  `json:"title"`
	Excerpt *string `json:"excerpt"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Excerpt, rule.Max(500)),
	)
}
```

`Max`や`Date`のような通常のルールは、存在しない、空、または`null`のフィールドをスキップします。空の値を失敗させる場合は`rule.Required`を追加します。ハンドラで、ユーザーが空のままにしたフィールドと空文字列を区別する必要がある場合は、`Excerpt`のようにフィールドをポインタとして宣言します。ユーザーがフィールドを空のままにした場合、ポインタは`nil`です。

<a name="fields-a-request-may-leave-out"></a>
### リクエストが省略できるフィールド

ポインタでは、リクエストが省略したフィールドと、空で送信したフィールドを区別できません。HTMLフォームはすべてのフィールドを送信するので、通常は問題ありません。JSONの`PATCH`リクエストや、変更されたものだけを送信するInertiaフォームは、ユーザーが触っていないフィールドを省略します。その場合、存在しないフィールドは一般に「現在の値を保持する」ことを意味し、`null`は「クリアする」ことを意味します。

そのようなフィールドは`validation.Sometimes[T]`として宣言します。リクエストがフィールドを省略した場合、その`Present`は`false`で、バリデーションは`rule.Required`を含むすべてのルールをスキップします。リクエストがフィールドを送信した場合、`Present`は`true`、`Value`は送信された値を持ち、ルールは通常どおり実行されます。

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type EditProfile struct {
	Name validation.Sometimes[string]  `json:"name"`
	Bio  validation.Sometimes[*string] `json:"bio"`
}

func (f *EditProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Bio, rule.Max(1000)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[EditProfile]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{
		"name": form.Name,
		"bio":  form.Bio,
	}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

| リクエスト | `Name` | `Bio` |
| --- | --- | --- |
| 両方のフィールドを省略 | 存在しない | 存在しない |
| `name`を`"Taylor"`として送信 | 存在する、`"Taylor"` | 存在しない |
| `bio`を`null`または空で送信 | 存在しない | 存在する、`nil` |
| `name`を`null`または空で送信 | 失敗: "The name field is required." | 存在しない |

したがって、`Sometimes`フィールドの`rule.Required`は「送信された場合、空でないこと」を意味します。`null`を保持できないフィールド（たとえば`Sometimes[int]`の数量）は、リクエストが`null`を送信したときに必須として失敗します。そうでなければルールは`null`をスキップし、ハンドラが`Min`で一度もチェックしていない`0`を書き込んでしまうからです。`null`でフィールドをクリアしたい場合は、`Bio`のようにポインタとして宣言します。`Sometimes`フィールドは[`db.Values`](models.md#updating-only-the-fields-a-request-sends)に直接渡せます。Laravelはリクエストが送信したフィールドを書き込み、送信しなかったフィールドを省略します。フィールドを自分で調べる必要がある場合、`Get`はその値と、リクエストがそのフィールドを送信したかどうかを返します。`Sometimes`フィールドが構造体を保持している場合、フィールドが欠けていればその構造体のルールもスキップされるので、`Address`のルールはリクエストが`address`を送信したときにだけ適用されます。

<a name="transforming-input-fields"></a>
### 入力フィールドの変換

フィールドの大文字小文字をバリデーションや保存の前に正規化したい場合があります。たとえば、データベースのユニークインデックスがユーザーの入力方法に関係なく一致するようにメールアドレスを小文字にする、国コードやクーポンコードを大文字にする、などです。入力構造体の任意の文字列フィールドに`transform:"lowercase"`または`transform:"uppercase"`タグを追加できます。

```go
package auth

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type RegisterUser struct {
	Name    string `json:"name"`
	Email   string `json:"email" transform:"lowercase"`
	Country string `json:"country" transform:"uppercase"`
}

func (f *RegisterUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
		rule.Field(&f.Country, rule.Required, rule.Size(2)),
	)
}
```

Laravelはリクエストを構造体へバインドする間に`transform`タグを実行します。`Rules`、バリデーションルール、そしてハンドラが値を見るのはその前です。ユーザーが`Taylor@Example.com`を送信した場合、`model.Unique`はデータベースに`taylor@example.com`を問い合わせ、ハンドラは`taylor@example.com`を受け取ります。ブラウザフォームがバリデーションに失敗した場合、以前の入力はユーザーが最初に入力した内容を保持します。

`transform`タグは`string`フィールド（および定義された文字列型）のほか、ポインタ、`validation.Sometimes`、スライス、配列、文字列のマップをサポートします。`r.Validate`、`r.Bind`、`r.Query`とそれぞれの`*Into`バリアントに適用されます。バインドする構造体に関係なくすべてのリクエストでフィールドを変換するには、代わりに[`r.Transform`](requests.md#transforming-input)を使うミドルウェアを使用してください。

<a name="bail"></a>
### フィールドの最初の失敗で停止する

フィールドの最初の失敗後にチェックを止めて、すでに長すぎるタイトルに対するデータベースクエリをスキップしたい場合があります。そのためには、フィールドのルールの先頭に`rule.Bail`を置きます。この例では、タイトルが255文字を超えている場合、`Unique`ルールはデータベースに問い合わせません。

```go
rule.Field(&f.Title,
	rule.Bail,
	rule.Required,
	rule.Max(255),
	model.Unique[models.Post](),
)
```

`Bail`はそのフィールドだけを停止します。他のフィールドはバリデーションを続けるので、ユーザーは修正が必要なすべてのフィールドを引き続き見られます。`rule.Required`のような[存在ルール](#presence-and-acceptance)が失敗した場合、Laravelは`Bail`がなくてもそのフィールドの残りのルールをスキップします。

<a name="validation-responses"></a>
### バリデーションのレスポンス

バリデーションが失敗し、エラーを`web.Fail`に渡すと、Laravelはリクエストの種類に基づいて応答します。

- `web`グループのルートへのブラウザからのフォーム送信には、前のページへ戻るリダイレクトが返ります。エラーと送信された入力はセッションに入るので、フォームはそれらを[表示できます](#errors-and-old-input)。
- [Inertia](inertia.md#validation-errors)フォームにも同じリダイレクトが返り、ページは`errors`プロップでエラーを受け取ります。
- [JSONを期待する](requests.md#content-negotiation)リクエスト、または`api`グループのルートには、エラーをJSONとして含む`422 Unprocessable Content`が返ります。
- セッションを持たないルートへのブラウザリクエストは、リダイレクトでエラーを運べないので、`422`エラーページが返ります。

JSONレスポンスは、最初のエラーと残りの件数を含む`message`と、各フィールドのメッセージを含む`errors`オブジェクトを持ちます。ネストされたフィールドはキーにドットを使います。

```json
{
    "message": "The title field is required. (and 1 more error)",
    "errors": {
        "title": ["The title field is required."],
        "author.name": ["The author.name field is required."]
    }
}
```

<a name="errors-and-old-input"></a>
## エラーと以前の入力の表示

Webルートでバリデーションが失敗すると、Laravelはバリデーションエラーとともにユーザーを元のページへリダイレクトするので、ページは各フィールドの隣やフォームの上の要約にエラーを表示できます。

#### Inertia

アプリケーションが[Inertia](inertia.md#validation-errors)を使用している場合、Laravelはユーザーの入力をそのまま保持しつつ、ページの`errors`プロップに自動的に値を設定します。Inertiaの`<Form>`コンポーネントはrenderプロップを通じて`errors`を公開するので、個々のフィールドのメッセージを表示したり、フォームのすべてのエラーをループしたりできます。

```tsx
import { Form } from "@inertiajs/react";

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="title">Title</label>
                    <input id="title" name="title" />
                    {errors.title && <p className="error">{errors.title}</p>}
                </>
            )}
        </Form>
    );
}
```

#### テンプレート

サーバ側の[ビュー](views.md)をレンダするとき、Laravelはエラーと送信された入力を次のリクエスト用にセッションへフラッシュします。`error`でフィールドの最初のエラーを読み取り、`old`でユーザーが入力した内容をフィールドへ戻します。

```html
<!-- resources/views/posts/create.html -->

<form method="POST" action="{{route "posts.store"}}">
    {{csrfField}}

    <label for="title">Title</label>
    <input id="title" name="title" value="{{old "title"}}">

    {{with error "title"}}<p class="error">{{.}}</p>{{end}}

    <button>Publish</button>
</form>
```

ビューはセッションからエラーと以前の入力を読むので、フォームを表示するハンドラはそれらをビューに渡しません。

```go
func Create(r *web.Request) *web.Response {
	return web.View("posts.create", nil)
}
```

`old`は2番目の引数としてデフォルト値を受け取ります。編集フォームはこれを使ってレコードの現在の値を使います。`{{old "title" .Post.Title}}`のようにです。フィールドはユーザーがフォームを送信するまでその値を表示し、失敗した送信の後はユーザーが入力した内容を表示します。

ビューでは`errors`で、フォームの構造体がフィールドを宣言した順序のまま、すべてのエラーを読むこともできます。フォームの上にすべてのメッセージを列挙するには、フィールドとそのメッセージをループします。

```html
{{with errors}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

エラーを表示する完全なフォーム（selectメニューやチェックボックスを含む）を見るには、テンプレートガイドの[バリデーションエラーと以前の入力](templates.md#validation-errors-and-old-input)の節をご覧ください。

ハンドラでエラーや以前の入力が必要な場合、`r.Session().Errors("")`がエラーを返し、`r.Session().OldInput("title")`がフィールドの送信された値とリクエストがそれを送信したかどうかを返します。

以前の入力にパスワードやアップロードされたファイルが含まれることはないので、ユーザーはそれらを再度入力します。Laravelは`password`、`password_confirmation`、`current_password`という名前のフィールドを除外します。カード番号のような他のフィールドをセッションに残さない場合は、[`DontFlash`](errors.md#keeping-input-out-of-old-input)に列挙してください。

<a name="pages-with-several-forms"></a>
### 複数のフォームがあるページ

ページに同じフィールドを持つ2つのフォームがある場合（たとえば、ログインフォームと登録フォームの両方に`email`フィールドがある場合）、それぞれのフォームのエラーに固有のバッグを与えて分けてください。`r.ValidateIn`とバッグの名前でバリデーションします。

```go
form, err := r.ValidateIn[Login]("login")
if err != nil {
	return web.Fail(err)
}
```

#### Inertia

Inertiaのページは、名前付きバッグのエラーをその名前の下で受け取ります（たとえば`errors.login.email`）。`<Form>`に`errorBag`を渡すと、その`errors`renderプロップがそのフォームに自動的にスコープされます。

```tsx
import { Form } from "@inertiajs/react";

export default function LoginForm() {
    return (
        <Form action="/login" method="post" errorBag="login">
            {({ errors }) => (
                <>
                    {Object.keys(errors).length > 0 && (
                        <ul className="errors">
                            {Object.entries(errors).map(([field, message]) => (
                                <li key={field}>{message}</li>
                            ))}
                        </ul>
                    )}

                    <label htmlFor="email">Email</label>
                    <input id="email" name="email" type="email" />
                    {errors.email && <p className="error">{errors.email}</p>}
                </>
            )}
        </Form>
    );
}
```

#### テンプレート

テンプレートでは、そのフォームのメッセージを読むために`error`または`errors`にバッグの名前を渡します。名前を渡さない場合、`r.Validate`がエラーを入れるデフォルトのバッグを読みます。

```html
{{with error "email" "login"}}<p class="error">{{.}}</p>{{end}}
```

名前付きフォームのすべてのメッセージを列挙するには、`errors`にバッグの名前を渡します。

```html
{{with errors "login"}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

エラーバッグが分けるのはメッセージであり、以前の入力ではありません。したがって、同じページの2つのフォームがどちらも`old`で値を復元する場合は、別々のフィールド名を使用してください。

#### ハンドラエラーのスコープ設定

`r.ValidateIn`の後にハンドラが報告する追加のエラーは、同じバッグに入ります。たとえば、`auth.Attempt`がログインフォームのパスワードを拒否した場合や、[レート制限](rate-limiting.md)の`On`メソッドが試行回数超過をエラーにした場合、メッセージはフォームの他のエラーと並んで`login`バッグに入ります。

#### 動的なフォーム名

ページがアイテムごとに1つのフォームを繰り返す場合（たとえば、各コメントのインライン編集フォーム）、`comment-42`のような一意の名前を持つ隠し`_form`入力を含めます。`r.Validate`は自動的に`_form`をエラーバッグとして使用し、以前の入力から除外します。JSONレスポンスではバッグに名前を付けません。

<a name="request-hooks"></a>
## リクエストからの認可とルール

フォームに固定のルールだけでなく、より多くのものが必要になる場合があります。たとえば、チーム名を変更するフォームは、そのチーム名を変更する権限がユーザーにあるかチェックすべきですし、ルールが要求者によって変わることもあります。そのロジックを、フォームをバリデーションするすべてのハンドラではなく、フォームのルールの隣に置くために、フォームの型に`Authorize`メソッドと、リクエストを受け取る`Rules`メソッドの、いずれかまたは両方を定義します。

`Validate`は入力をバインドする前にまず`Authorize`を呼び出し、入力がバインドされると`Rules`を呼び出します。各`User`が`IsAdmin`フラグと`IsPremium`プランを持つとします。チーム名を変更できるのは管理者だけであり、プレミアムのチームはより長い名前を使えます。

```go
package teams

import (
	"go.laravel.com/auth"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateTeam struct {
	Name string `json:"name"`
}

func (UpdateTeam) Authorize(r *web.Request) error {
	user := r.User[models.User]()

	return auth.Allow(user != nil && user.IsAdmin)
}

func (f *UpdateTeam) Rules(r *web.Request) (validation.Rules, error) {
	limit := 50
	if user := r.User[models.User](); user != nil && user.IsPremium {
		limit = 255
	}

	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(limit)),
	), nil
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateTeam]()
	if err != nil {
		return web.Fail(err)
	}

	// 管理者だけが、プランに合った名前でここに到達する

	return web.Back()
}
```

どちらのメソッドも任意で、フォームは1つの`Rules`メソッドを持ち、そのメソッドはリクエストを受け取るか、何も受け取りません。`Rules`がルールを構築できない場合（たとえばクエリが失敗した場合）、そのメソッドはエラーを返し、`Validate`もそのエラーを返します。

<a name="authorizing-the-request"></a>
### リクエストの認可

`Authorize`はバリデーションの前に実行されます。エラーを返した場合、`Validate`は入力をバリデーションせずにそのエラーを返すので、フォームを送信した部外者はバリデーションエラーではなく`403`を受け取ります。`auth.Allow(false)`は`403`と"This action is unauthorized."というメッセージで失敗します。

リクエストを拒否した理由をユーザーに伝えるには、独自のメッセージを持つ`auth.Deny`を返します。たとえば、このフォームはチームの所有者だけにチーム名の変更を許可し、ルートの`{team}`パラメータからチームを取得します。

```go
func (RenameTeam) Authorize(r *web.Request) error {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return err
	}

	user := r.User[models.User]()
	if user == nil || user.ID != team.OwnerID {
		return auth.Deny("Only the team's owner can rename it.")
	}

	return nil
}
```

ログイン済みのユーザーなら誰でもフォームを送信できる場合（コメントフォームなど）は、`auth.Authenticated(r)`を返します。ゲストは[`auth.Authenticate`ミドルウェア](authentication.md#redirecting-guests)と同じ応答を受け取ります。つまりログインページへのリダイレクト、またはJSONを期待するリクエストには`401`です。

```go
func (StoreComment) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}
```

<a name="authorizing-with-a-policy"></a>
#### ポリシーによる認可

[ポリシー](authorization.md)がフォームを送信できる人物を決める場合、`Authorize`からそのポリシーのアビリティを持つ`auth.Authorize`を返します。`PUT /posts/{post}`のようなルートでは、投稿を取得してから、現在のユーザーがそれを更新できるかをチェックします。

```go
func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}
```

拒否されるとポリシーのレスポンス（たとえばそのメッセージを含む`403`）を受け取ります。詳しくは、認可ガイドの[フォームの認可](authorization.md#authorizing-a-form)の節をご覧ください。

<a name="adding-rules-from-the-request"></a>
### リクエストからのルール追加

ルールがURLで指定されたレコードを必要とすることがあります。たとえば、顧客が`POST /products/{product}/orders`で商品を注文し、各`Product`が`Stock`フィールドを持つとします。注文は在庫以上に多くを要求すべきではありません。`Rules`メソッドで商品を取得するには、ルートパラメータの名前で`model.FromRoute`を呼び出します。

```go
package orders

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreOrder struct {
	Quantity int `json:"quantity"`
}

func (f *StoreOrder) Rules(r *web.Request) (validation.Rules, error) {
	product, err := model.FromRoute[models.Product](r)
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(product.Stock)),
	), nil
}
```

URLのIDを持つ商品が存在しない場合、リクエストは`404`を受け取ります。

`Validate`は`Rules`を呼び出す前に入力をバインドするので、`Rules`はフォーム自身のフィールドも読めます。たとえば、稼働監視は、HTTP監視の場合は対象をURLとしてチェックし、ping監視の場合はホスト名としてチェックします。

```go
type StoreMonitor struct {
	Kind   string `json:"kind"`
	Target string `json:"target"`
}

func (f *StoreMonitor) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Kind, rule.Required, rule.In("http", "ping")),
		rule.Field(&f.Target,
			rule.Required,
			rule.When(f.Kind == "http", rule.URL),
			rule.When(f.Kind != "http", rule.Regex(`^[A-Za-z0-9.-]+$`)),
		),
	)
}
```

<a name="precognition"></a>
## Precognitionによるライブバリデーション

アプリケーションが[Inertia](inertia.md)を使用している場合、Laravel Precognitionを使うと、ユーザーがフォームに入力している最中にフィールドをリアルタイムでバリデーションできます。たとえば、誰かが投稿を書いているときに、本文を書き終える前にタイトルがすでに使われていることを知らせることができ、投稿を保存せずに`StorePost`のルールに対してチェックできます。

<a name="enabling-precognition-on-a-route"></a>
#### ルートでPrecognitionを有効にする

`routes/web.go`で、フォームを処理するルートに`Precognitive`を呼び出します。

```go
route.Post("/posts", posts.Store).Precognitive()
```

[ルートグループ](routing.md#route-groups)に`Precognitive`を呼び出して、グループ内のすべてのルートでライブバリデーションを有効にすることもできます。

```go
route.Precognitive().Group(func(route *routing.Router) {
	route.Post("/posts", posts.Store)
	route.Patch("/posts/{post}", posts.Update)
})
```

フロントエンドがライブバリデーションリクエスト（`Precognition: true`ヘッダで識別されます）を送信すると、Laravelはルートをマッチし、そのミドルウェアを実行し、通常の送信と同じようにハンドラへ入ります。ハンドラ内では、`r.Validate`が認可チェックを実行し、チェック対象のフィールドのバリデーションルールを評価します。

それらのフィールドが成功した場合でも、ライブチェック中は`r.Validate`が非nilのセンチネルエラーを返すので、ハンドラはデータベースに何も保存する前に停止します。そのエラーを`web.Fail(err)`に渡すと、成功したチェックは空の`204 No Content`レスポンスになり、失敗したチェックはエラーメッセージを含む`422` JSONレスポンスになり、Inertiaがフォームの入力の隣にそれらを表示できます。

```go
form, err := r.Validate[StorePost]()
if err != nil {
	return web.Fail(err)
}

// form.Titleとform.Bodyを使って投稿を保存する
```

> [!WARNING]
> `r.Validate`または`r.ValidateInto`より前のコードは、すべてのライブチェックで実行されます。データベースへの書き込みやその他の副作用はエラーチェックの後に置き、[ルートグループ](routing.md#route-groups)のすべてのハンドラがこのパターンに従う場合にだけ`Precognitive`を呼び出してください。

<a name="validating-form-fields"></a>
#### フォームフィールドのバリデーション

Inertiaの[`useForm`](https://laravel.com/inertia/docs/forms)ヘルパはPrecognitionを組み込みでサポートしているので、フィールドをライブでバリデーションするために追加のJavaScriptパッケージは不要です。`useForm`にHTTPメソッドとエンドポイントURLを渡し、そのフィールドをバックエンドのルールに対してチェックしたいときはいつでもフィールド名を指定して`form.validate`を呼び出します。たとえば、ユーザーが入力からフォーカスを外したとたんに投稿のタイトルをバリデーションできます。

```tsx
import { useForm } from "@inertiajs/react";

export default function PostTitle() {
	const form = useForm("post", "/posts", { title: "", body: "" });

	return (
		<label>
			Title
			<input
				value={form.data.title}
				onChange={event => form.setData("title", event.target.value)}
				onBlur={() => form.validate("title")}
			/>
			{form.errors.title && <span>{form.errors.title}</span>}
		</label>
	);
}
```

`form.validate("title")`が実行されると、Inertiaはフォームの現在の値を`Precognition-Validate-Only: title`ヘッダとともに`/posts`へ送信します。フォームデータの残りも送信することで、他のフィールドに依存するルール（パスワード確認や条件付きルールなど）も機能し続け、そのヘッダがLaravelに、尋ねられたフィールドのエラーだけを報告するよう伝えます。`items.*.sku`のようなネストされたパスも渡せますし、ユーザーが最終的にフォームを送信したときは、Laravelが通常どおりすべてのフィールドをバリデーションします。`GET`と`DELETE`リクエストはデータをリクエストボディではなくクエリストリングに置くので、ルートには`POST`、`PUT`、`PATCH`のいずれかを使用してください。

ユーザーがまだ1つのフィールドしか入力していなくても、ライブチェック中にLaravelが[`Rules`メソッド](#adding-rules-from-the-request)を実行することに注意してください。フォームの構造体の別のフィールドがまだ空や入力途中の場合、`Rules`メソッドの実行中にそのフィールドはゼロ値（たとえば空の整数入力なら`0`）を保持していることがあります。

<a name="handling-file-uploads"></a>
#### ファイルアップロードの処理

Inertiaはデフォルトでライブバリデーションリクエストからファイル入力を除外するので、ユーザーがフィールド間をタブ移動するたびに大きなアップロードが送信されることはありません。フォームがアップロードされたファイルを必須とする場合（投稿のカバー画像など）、[`Rules`メソッド](#adding-rules-from-the-request)で`r.IsPrecognitive()`を使用して、フォームが実際に送信されたときにだけファイルを必須にします。

```go
package posts

import (
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type StorePost struct {
	Title string      `json:"title"`
	Cover *web.Upload `json:"cover"`
}

func (f *StorePost) Rules(r *web.Request) (validation.Rules, error) {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Cover,
			rule.When(!r.IsPrecognitive(), rule.Required),
			rule.Image,
			rule.Max(2048),
		),
	), nil
}
```

アップロードされたファイルをライブでバリデーションしたい場合（たとえば、ユーザーがフォームを送信する前に画像のファイルタイプやサイズをチェックしたい場合）は、Inertiaフォームで`validateFiles`を呼び出します。

```tsx
const form = useForm("post", "/posts", {
	title: "",
	cover: null as File | null,
});

form.validateFiles();
```

<a name="managing-middleware-side-effects"></a>
#### ミドルウェアの副作用の管理

Precognitionは停止する前にルートのミドルウェアを実行するので、ユーザーアクティビティの記録や分析カウンタのインクリメントのように、ライブバリデーション中に実行されるべきでない副作用を行なうミドルウェアがないかチェックすべきです。ルートミドルウェアでは、その処理をスキップするために`r.IsPrecognitive()`を呼び出します。

```go
package activity

import "go.laravel.com/web"

type RecordActivity struct{}

func (RecordActivity) Handle(r *web.Request, next web.Next) *web.Response {
	if !r.IsPrecognitive() {
		// ユーザーのアクティビティを記録する
	}

	return next(r)
}
```

グローバルミドルウェアはLaravelがルートをマッチする前に実行されるので、この時点では`r.IsPrecognitive()`はまだわかりません。グローバルミドルウェアでは、代わりに`r.IsAttemptingPrecognition()`を呼び出して、クライアントが`Precognition: true`ヘッダを送信したかをチェックします（ただし、ヘッダだけでは、マッチしたルートがPrecognitionを有効にしていることを保証しません）。

<a name="testing-precognition"></a>
#### Precognitionのテスト

[HTTPテスト](testing.md)でライブバリデーションをテストするには、テストクライアントで`WithPrecognition`を呼び出します。`WithPrecognition`を呼び出すと、Inertiaがブラウザから送信する内容に一致する`Precognition: true`と`Accept: application/json`ヘッダが付きます。

フォームの残りがまだ空のまま、1つのフィールドがバリデーションを通過することを確認するには、`Precognition-Validate-Only`ヘッダを含めて`AssertSuccessfulPrecognition()`を呼び出します。このアサーションは、Laravelが`204 No Content`と、`Precognition: true`および`Precognition-Success: true`ヘッダで応答したこと、つまりそのフィールドがバリデーションを通過しハンドラの残りが実行されなかったことを確認します。

```go
client.WithPrecognition().
	WithHeader("Precognition-Validate-Only", "title").
	PostJSON("/posts", map[string]string{"title": "A day in Kyoto", "body": ""}).
	AssertSuccessfulPrecognition()
```

チェックされたフィールドがバリデーションに失敗すると、Laravelは要求されたフィールドのエラーだけを含む`422`レスポンスを返し、触れられていないフィールドのエラーはレスポンスに含めません。

```go
client.WithPrecognition().
	WithHeader("Precognition-Validate-Only", "title").
	PostJSON("/posts", map[string]string{"title": "", "body": ""}).
	AssertStatus(422).
	AssertInvalid("title").
	AssertValid("body")
```

<a name="validating-in-a-handler"></a>
## ハンドラ内でのバリデーション

ほとんどのハンドラはバリデーションエラーを`web.Fail`に渡します。バリデーションに失敗したときの動作を自分で決めたい場合は、`errors.AsType`で`*web.InputError`を探します。たとえば、ページのサイドバーにあるクーポンフォームは、前のページではなくショッパーのカートへ送るかもしれません。このハンドラはエラーと入力をフラッシュしてから`/cart`へリダイレクトします。

```go
package coupons

import (
	"errors"

	"go.laravel.com/web"
)

func Apply(r *web.Request) *web.Response {
	form, err := r.Validate[ApplyCoupon]()

	if invalid, ok := errors.AsType[*web.InputError](err); ok {
		return web.Redirect("/cart").WithErrors(invalid).WithInput()
	}
	if err != nil {
		return web.Fail(err)
	}

	// formを使ってクーポンを適用する

	return web.Redirect("/cart")
}
```

`InputError`の`Fields`はフィールドエラーを保持し、`Bag`はフォームの[バッグ](#pages-with-several-forms)の名前を付けます。リダイレクトに`WithErrors`をチェーンすると、それらのエラーを次のリクエスト用にセッションへフラッシュします。それ以外のエラーは、バリデーションを完了できなかったことを意味します（たとえば、[`Unique`ルール](#database-records)中のデータベース障害）。そのエラーを`web.Fail`に渡し、Laravelに報告させてください。

<a name="adding-rules-in-the-handler"></a>
### ハンドラ内でのルール追加

ルールがハンドラだけが持つ値（ハンドラが読み込んだチームなど）を必要とすることもあれば、小さなエンドポイントがパッケージレベルのフォーム構造体を必要としないこともあります。`rule.Field`の引数を`r.ValidateInto`に直接渡して、ハンドラの値をキャプチャするルールを持つインラインの構造体をバリデーションします。たとえば、このハンドラは新しい名前がユニークであるかをチェックする際に、チーム自身の行を無視します。

```go
package teams

import (
	"go.laravel.com/model"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

func Rename(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return web.Fail(err)
	}

	var form struct {
		Name string `json:"name"`
	}
	err = r.ValidateInto(&form,
		rule.Field(&form.Name,
			rule.Required,
			rule.Max(255),
			model.Unique[models.Team]().Ignore(team),
		),
	)
	if err != nil {
		return web.Fail(err)
	}

	// チーム名を変更する

	return web.Back()
}
```

独自の`Rules`と`Authorize`メソッドを持つ名前付きのフォーム構造体を好む場合は、読み込んだ値用の非公開フィールドを追加して構造体に設定し、追加の引数なしで`r.ValidateInto(&form)`を呼び出します。バインドは非公開フィールドに手を付けないので、`Authorize`と`Rules`は設定した値を読みます。（`ValidateIntoBag`は[名前付きエラーバッグ](#pages-with-several-forms)用にポインタの前にバッグ名を受け取り、`r.QueryInto`も同じようにインラインの`rule.Field`引数を受け付けます。）

バリデーションに失敗した場合、Laravelはエラーとユーザーの入力とともにブラウザをフォームへ戻し、APIクライアントにはエラーを列挙した`422` JSONレスポンスを返します。

<a name="adding-errors-after-validation"></a>
### バリデーション後のエラー追加

ルールは一度に1つのフィールドをチェックするので、アプリケーションのビジネスロジックのすべてを表現することはできません。たとえば、ホテルの部屋が空いているかどうかは、ゲストが選んだ2つの日付と、データベースにすでにある予約の両方に依存します。

そのようなチェックには、ルールでできる範囲をバリデーションし、残りはハンドラで行ないます。入力がチェックに失敗した場合は、フィールドとメッセージを指定して`web.Invalid`を返します。ユーザーはバリデーション失敗時と同じレスポンスを受け取ります。つまり、エラーとユーザーの入力とともにフォームへ戻るリダイレクト、またはAPIクライアントには`422` JSONレスポンスです。

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreBooking struct {
	RoomID   int64     `json:"room_id"`
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoomID, rule.Required, model.Exists[models.Room]()),
		rule.Field(&f.StartsOn, rule.Required),
		rule.Field(&f.EndsOn, rule.Required, rule.After(&f.StartsOn)),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreBooking]()
	if err != nil {
		return web.Fail(err)
	}

	taken, err := model.Query[models.Booking]().
		WhereEq("room_id", form.RoomID).
		WhereLt("starts_on", form.EndsOn).
		WhereGt("ends_on", form.StartsOn).
		Exists(r)
	if err != nil {
		return web.Fail(err)
	}

	if taken {
		return web.Invalid("starts_on", "The room is already booked for some of those dates.")
	}

	// 予約を保存する

	return web.RedirectRoute("bookings.index")
}
```

ネストされたフィールドにエラーを追加するには、ドットで区切ったパスでフィールドを指定します（たとえば`items.0.quantity`）。

見つけた問題ごとにエラーを集めたい場合は、`validation.Errors`を宣言し、フィールドのパスとメッセージを指定して`Add`を呼び出します。1つのフィールドに複数のメッセージが付くことがあります。集めたエラーを`web.InvalidErrors`に渡すと、Laravelは追加したすべてのエラーとともにユーザーをフォームへ戻すか、APIクライアントにはそれらを列挙した`422` JSONレスポンスを返します。

たとえば、このハンドラは注文の各アイテムを、その商品の在庫と照らしてチェックします。

```go
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreOrder]()
	if err != nil {
		return web.Fail(err)
	}

	var invalid validation.Errors
	for i, item := range form.Items {
		product, err := model.Find[models.Product](r, item.ProductID)
		if err != nil {
			return web.Fail(err)
		}

		if item.Quantity > product.Stock {
			invalid.Add(
				fmt.Sprintf("items.%d.quantity", i),
				fmt.Sprintf("Only %d are left in stock.", product.Stock),
			)
		}
	}

	if len(invalid) > 0 {
		return web.InvalidErrors(invalid)
	}

	// 注文を保存する

	return web.RedirectRoute("orders.index")
}
```

ページに[複数のフォーム](#pages-with-several-forms)がある場合、エラーの`Bag`をフォームのバッグに設定します：`&web.InputError{Bag: "booking", Fields: invalid}`。

クエリストリングのパラメータ（不正な値を破棄する検索フィルタや、必須のOAuthコールバックパラメータなど）をバリデーションするには、[`r.Query`](requests.md#query-string-input)を使用してください。

<a name="rules"></a>
## 利用できるルール

以下の節では、Laravelが含むすべてのルールを、各ルールがチェックする値の種類ごとにまとめて列挙します。ルールは`go.laravel.com/validation/rule`パッケージにあります。設定を取るルールは関数として（`rule.Max(100)`）、設定を取らないルールは値として（`rule.Required`）呼び出します。

```go
func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(100)),
		rule.Field(&f.Status, rule.Required, rule.In("draft", "published")),
	)
}
```

ほとんどのルールは存在しない、空、または`null`のフィールドをスキップするので、値が必ず必要なフィールドには`rule.Required`を追加してください。

<a name="text-and-choices"></a>
### テキストと選択肢

| ルール | 値が次の場合に通過 |
| --- | --- |
| `Min(3)` | `string`フィールドのテキストが3文字以上 |
| `Max(255)` | `string`フィールドのテキストが255文字以下 |
| `In("draft", "published")` | 選択肢のいずれか。リストは各アイテムが選択肢のいずれかであれば通過 |
| `NotIn("admin", "root")` | 選択肢のいずれでもない |
| `Confirmed` | `<name>_confirmation`フィールド（たとえば`password_confirmation`）と同じ |
| `Same(&f.Email)` | 別のフィールドと同じ |
| `Different(&f.Username)` | 別のフィールドと異なる |
| `Alpha` | 任意の言語の文字のみ（たとえば`José`） |
| `AlphaNum` | 任意の言語の文字と数字 |
| `AlphaDash` | 任意の言語の文字、数字、ダッシュ、アンダースコア |
| `ASCII` | ASCII文字のみ。`jane_doe`のようなユーザー名のために`AlphaDash`に追加 |
| `Lowercase` | すでに小文字 |
| `Uppercase` | すでに大文字 |
| `StartsWith("+1", "+44")` | いずれかの接頭辞で始まる |
| `EndsWith(".jpg", ".png")` | いずれかの接尾辞で終わる |
| `DoesntStartWith("_")` | いずれの接頭辞でも始まらない |
| `DoesntEndWith(".exe")` | いずれの接尾辞でも終わらない |
| `Digits(4)` | ちょうど4桁の数字 |
| `DigitsBetween(4, 6)` | 4桁から6桁の数字 |
| `MinDigits(4)` | 4桁以上の数字 |
| `MaxDigits(6)` | 6桁以下の数字 |
| `String` | `any`型のフィールドのテキスト。`string`フィールドはすでにこのルールを持つ |

長さはバイトではなく文字を数え、上限は包含です。

`In`と`NotIn`は列挙型の定数も受け取ります：`rule.In(StatusDraft, StatusPublished)`。ルールは各定数をリクエストが送信する形で比較するので、`MarshalText`メソッドのない`int`の列挙型は`0`と`1`を受け付けます。選択肢が`[]string`にある場合は、`rule.In(kinds...)`でスライスを`In`に展開します。

<a name="sizes-and-numbers"></a>
### サイズと数値

| ルール | 値が次の場合に通過 |
| --- | --- |
| `Min(1)` | 1以上 |
| `Max(100)` | 100以下 |
| `Between(1, 99)` | 1から99まで、両端を含む |
| `Size(12)` | ちょうど12 |
| `GT(&f.Minimum)` | 別のフィールドより大きい |
| `GTE(&f.Minimum)` | 別のフィールド以上 |
| `LT(&f.Price)` | 別のフィールドより小さい |
| `LTE(&f.Price)` | 別のフィールド以下 |
| `Decimal(2)` | 小数点以下がちょうど2桁の数値 |
| `DecimalBetween(2, 4)` | 小数点以下が2桁から4桁の数値 |
| `MultipleOf(12)` | 12の倍数 |
| `Numeric`、`Integer`、`Boolean` | `any`または`string`型のフィールドの数値、整数、または真偽値 |

サイズのルール（`Min`、`Max`、`Between`、`Size`）と比較ルールは、Goの型に応じてフィールドを測ります。`string`なら文字数、数値ならその値、スライスやマップならアイテム数、アップロードならキロバイトです。したがって、タイトルに対する`rule.Max(100)`は100文字を許可し、`int`に対するものは100までを許可します。フォームの`"12"`のようにテキストとして送信された数値も受け付けます。たとえば、このフォームは1個から100個の注文と、0から5のオプションの評価を受け付けます。

```go
type StoreOrder struct {
	Quantity int      `json:"quantity"`
	Rating   *float64 `json:"rating"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity, rule.Required, rule.Min(1), rule.Max(100)),
		rule.Field(&f.Rating, rule.Between(0, 5)),
	)
}
```

<a name="comparing-numeric-fields"></a>
`GT`、`GTE`、`LT`、`LTE`は常に別のフィールドへのポインタを取り、リテラルの数値を取ることはありません。固定の上限には`Min`、`Max`、`Between`を使用してください。比較は、もう一方のフィールドが存在しない場合に失敗するので、クライアントがそのフィールドを必ず送信する必要がある場合は`rule.Required`を追加してください。

```go
type PriceRange struct {
	Minimum int `json:"minimum"`
	Maximum int `json:"maximum"`
}

func (f *PriceRange) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Minimum, rule.Required, rule.Min(0)),
		rule.Field(&f.Maximum, rule.Required, rule.GTE(&f.Minimum)),
	)
}
```

<a name="decimal-places-and-multiples"></a>
#### 小数点以下と倍数

`Decimal`はユーザーが書いた小数点以下の桁数を数えます。`rule.Decimal(2)`では`"12.50"`は通過しますが、`"12"`、`"12.5"`、`"12.500"`は失敗します。`MultipleOf`は浮動小数点の丸めなしで正確に割るので、`rule.MultipleOf(0.01)`は`"19.99"`を通過します。価格が負にならない場合は`rule.Min(0)`を追加します。

```go
package products

import (
	"go.laravel.com/numeric"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreProduct struct {
	Price    numeric.Decimal `json:"price"`
	Quantity int             `json:"quantity"`
}

func (f *StoreProduct) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Price, rule.Required, rule.Decimal(2), rule.Min(0)),
		rule.Field(&f.Quantity, rule.Required, rule.MultipleOf(12)),
	)
}
```

金額やその他の正確な値では、フィールドを`float64`ではなく`numeric.Decimal`として宣言します。`Validate`はフォームのテキストとJSONの数値を丸めずに`numeric.Decimal`へ読み込みますが、`float64`フィールドは近似値を受け取ります。

<a name="dates-and-times"></a>
### 日付と時刻

| ルール | 値が次の場合に通過 |
| --- | --- |
| `Date` | 実際のカレンダー上の日付（たとえば`2024-02-29`） |
| `DateTime` | 秒とUTCオフセットを持つタイムスタンプ（たとえば`2024-02-29T09:30:00Z`） |
| `DateFormat("02/01/2006")` | いずれかのレイアウトのテキスト |
| `Timezone` | タイムゾーン名（たとえば`America/Chicago`） |
| `After(&f.StartsOn)` | 別のフィールドの日付または時刻より後、または固定の`date.Date`もしくは`time.Time`より後 |
| `AfterOrEqual(&f.StartsOn)` | 別のフィールドの日付または時刻と同じか後、または固定の`date.Date`もしくは`time.Time`と同じか後 |
| `Before(&f.EndsOn)` | 別のフィールドの日付または時刻より前、または固定の`date.Date`もしくは`time.Time`より前 |
| `BeforeOrEqual(&f.EndsOn)` | 別のフィールドの日付または時刻と同じか前、または固定の`date.Date`もしくは`time.Time`と同じか前 |
| `DateEquals(&f.StartsOn)` | 別のフィールドの日付または時刻、または固定の`date.Date`もしくは`time.Time`と同じ |
| `AfterToday` | 今日より後の日付 |
| `TodayOrAfter` | 今日またはそれより後の日付 |
| `BeforeToday` | 今日より前の日付 |
| `TodayOrBefore` | 今日またはそれより前の日付 |

HTMLの`<input type="date">`は`2024-02-29`のような日付を送信します。フィールドを`go.laravel.com/date`の[`date.Date`](time.md#calendar-dates)として宣言すると、Laravelは`Date`ルールと同じように値が実際のカレンダー上の日付かをチェックします。ハンドラは型付きの日付を受け取ります。

```go
package bookings

import (
	"go.laravel.com/date"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type StoreBooking struct {
	StartsOn date.Date `json:"starts_on"`
	EndsOn   date.Date `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsOn, rule.Required, rule.TodayOrAfter),
		rule.Field(&f.EndsOn, rule.Required, rule.AfterOrEqual(&f.StartsOn)),
	)
}
```

この例では、ゲストは今日以降に始まり、開始日と同じ日かそれ以降に終わる滞在を予約できます。Laravelはアプリケーションの時計からUTCの今日の日付と比較するので、世界の別の地域のユーザーにとっては今日がすでに明日である可能性があります。テストでは、テストクライアントの[`TravelTo`](testing.md#time-travel)で今日を移動できます。

`Timezone`は`America/Chicago`や`UTC`のようなIANAタイムゾーンデータベースの名前を受け付けます。フィールドを`string`として宣言し、ユーザーのタイムゾーンで時刻を表示したい場合には`time.LoadLocation`へ渡します。たとえば、`date.TodayIn(r, loc)`はそのゾーンの現在の日付を返します。詳しくは、日付と時刻ガイドの[タイムゾーン](time.md#timezones)の節をご覧ください。

<a name="date-times"></a>
#### 日時

`DateTime`は秒とUTCオフセットを持つRFC 3339タイムスタンプを要求します（`2024-02-29T09:30:00Z`または`2024-02-29T09:30:00-05:00`）。`time.Time`フィールドは`DateTime`ルールと同じように自力でこの形式をチェックし、ハンドラはその値が表す時点を受け取ります。`After`のようなルールが2つのタイムスタンプを比較するときは、書かれた時計の時刻ではなく、それらが表す時点を比較します。たとえば、`2024-02-29T09:30:00-05:00`は`2024-02-29T10:00:00Z`より後です。ニューヨークの9:30はUTCでは14:30だからです。

```go
type StoreAppointment struct {
	StartsAt time.Time `json:"starts_at"`
	EndsAt   time.Time `json:"ends_at"`
}

func (f *StoreAppointment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsAt, rule.Required),
		rule.Field(&f.EndsAt, rule.Required, rule.After(&f.StartsAt)),
	)
}
```

> [!NOTE]
> HTMLの`<input type="datetime-local">`はオフセットなしの時刻（`2024-02-29T09:30`など）を送信するので、`time.Time`フィールドはそれを読み取れません。フィールドを`string`として宣言し`rule.DateFormat("2006-01-02T15:04")`を付け、ハンドラで選択したタイムゾーンと`time.ParseInLocation`を使って解析してください。

<a name="date-formats"></a>
#### 日付フォーマット

`Date`と`DateTime`ルールは、ブラウザの日付入力やほとんどのAPIが送信する標準のフォーマット（`2024-02-29`）だけを受け付けます。日付が別のフォーマットで届くことがあります。たとえば、ユーザーが誕生日をプレーンテキスト入力に`29/02/2024`と入力する場合です。そのようなフィールドでは、代わりに`DateFormat`を、期待するレイアウトとともに[`time.Parse`](https://pkg.go.dev/time#pkg-constants)用に書いて使用します（たとえば`02/01/2006`）。テキストはまさにそのレイアウトの実際の日付でなければならないので、`02/01/2006`は`29/02/2023`も`1/02/2024`も拒否します。

テキストが標準のフォーマットではないので、フィールドを`string`として宣言し、バリデーションの後に日付へ解析します。

```go
package profile

import (
	"time"

	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateProfile struct {
	Birthday string `json:"birthday"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Birthday, rule.Required, rule.DateFormat("02/01/2006")),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	birthday, err := time.Parse("02/01/2006", form.Birthday)
	if err != nil {
		return web.Fail(err)
	}

	// 誕生日を保存する

	return web.Back()
}
```

`After`や`TodayOrAfter`を含む日付の比較ルールは、フィールドをその`DateFormat`で読み取るので、別のフォーマットで届く日付も比較できます。

```go
type StoreBooking struct {
	StartsOn string `json:"starts_on"`
	EndsOn   string `json:"ends_on"`
}

func (f *StoreBooking) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.StartsOn, rule.Required, rule.DateFormat("02/01/2006")),
		rule.Field(&f.EndsOn, rule.Required, rule.DateFormat("02/01/2006"), rule.After(&f.StartsOn)),
	)
}
```

<a name="formats"></a>
### フォーマット

| ルール | 値が次の場合に通過 |
| --- | --- |
| `Email` | メールアドレス |
| `URL` | `http`または`https`のURL |
| `URLSchemes("https", "wss")` | いずれかのスキームを持つURL |
| `UUID` | ハイフン付き形式のUUID |
| `UUIDVersion(7)` | バージョン7のUUID |
| `ULID` | ULID |
| `IP` | IPv4またはIPv6アドレス |
| `IPv4` | IPv4アドレス |
| `IPv6` | IPv6アドレス |
| `MACAddress` | MACアドレス |
| `HexColor` | `#1e90ff`のような色 |
| `JSON` | JSONテキスト |
| `Base64` | パディング付きのBase64テキスト |
| `Regex("^[A-Z]{3}$")` | パターンに一致するテキスト |
| `NotRegex("(?i)admin")` | パターンに一致しないテキスト |

たとえば、このフォームは連絡先のメールアドレス、オプションのWebサイト、およびHTTPSを使わなければならないコールバックURLをチェックします。

```go
type UpdateContact struct {
	Email    string `json:"email"`
	Website  string `json:"website"`
	Callback string `json:"callback"`
}

func (f *UpdateContact) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Website, rule.URL),
		rule.Field(&f.Callback, rule.URLSchemes("https")),
	)
}
```

IPアドレスについては、`IP`ルールを使う代わりにフィールドを`netip.Addr`として宣言できます。Laravelはルールと同じように値の形式をチェックし、形式が間違っている場合はルールのエラーメッセージを表示します。ハンドラは解析済みのアドレスを受け取ります。

<a name="regular-expressions"></a>
#### 正規表現

パターンはGoの[`regexp`構文](https://pkg.go.dev/regexp/syntax)を使用し、`/`デリミタは付けません。パターンはテキストのどこにでも一致するので、値全体に一致させるには`^`と`$`でアンカーしてください。

```go
rule.Field(&f.SKU, rule.Required, rule.Regex(`^[A-Z]{3}-[0-9]{4}$`))
```

Goの`regexp`構文は先読み・後読みや後方参照をサポートしません。

<a name="presence-and-acceptance"></a>
### 存在と承諾

| ルール | フィールドが次の場合に通過 |
| --- | --- |
| `Required` | 存在し、空でない。`0`と`false`は通過 |
| `Filled` | 存在する場合、空でない |
| `Present` | 存在する、空であっても |
| `Missing` | 存在しない。`null`でも失敗 |
| `Prohibited` | 存在しない、または空 |
| `Accepted` | `"yes"`、`"on"`、`"1"`、`1`、`true`、または`"true"` |
| `Declined` | `"no"`、`"off"`、`"0"`、`0`、`false`、または`"false"` |

空の値とは`null`、空白のテキスト、または空のリストです。他のルールと違い、これらのルールは存在しない、または空のフィールドをチェックします。そのいずれかが失敗すると、Laravelはそのフィールドの後ろのルールをスキップします。これを行なわない唯一のルールが`Prohibited`です。ユーザーが送るべきでないフィールドが不正な形式でもある場合、ユーザーは両方のエラーを見ます。条件が成り立つときにだけ適用されるルールについて詳しくは、[条件付きルール](#conditional-rules)をご覧ください。

ユーザーがチェックしなければならないチェックボックス（利用規約への同意など）には`Accepted`を使用します。ブラウザはチェックされていないチェックボックスをまったく送信しないので、オプションのチェックボックスにはルールは不要です。チェックされていない場合、その`bool`フィールドは`false`です。

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email      string `json:"email"`
	Password   string `json:"password"`
	Terms      bool   `json:"terms"`
	Newsletter bool   `json:"newsletter"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
		rule.Field(&f.Terms, rule.Accepted),
	)
}
```

<a name="database-records"></a>
### データベースレコード

`model.Unique`は、[モデル](models.md)のテーブルのどの行にも送信された値（たとえば、すでに使われているスラッグやメールアドレス）がすでに存在しないことをチェックします。`model.Exists`は、モデルのテーブルのある行が送信された値（ユーザーが選んだカテゴリのIDなど）を持つことをチェックします。

```go
type StorePost struct {
	Slug       string  `json:"slug"`
	CategoryID int64   `json:"category_id"`
	TagIDs     []int64 `json:"tag_ids"`
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Slug, rule.Required, rule.Max(255), model.Unique[models.Post]()),
		rule.Field(&f.CategoryID, rule.Required, model.Exists[models.Category]()),
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}
```

カラム名を省略すると、`model.Unique`はバリデーション対象フィールドの名前に対応するカラム（`Slug`なら`slug`）をチェックし、`model.Exists`はモデルの`ID`カラム（`id`）をチェックします。フォームのフィールドとカラムの名前が異なる場合は、カラム名を明示的に渡します。

```go
rule.Field(&f.NewEmail, rule.Required, rule.Email, model.Unique[models.User]("email")),
rule.Field(&f.CategorySlug, rule.Required, model.Exists[models.Category]("slug")),
```

どちらのルールもカラム名をモデルの構造体フィールドと照合するので、カラム名を打ち間違えると即座にpanicします。

モデルのないテーブルでは、テーブル名とカラム名を`rule.Unique`または`rule.Exists`に渡します。

```go
rule.Field(&f.Slug, rule.Required, rule.Max(255), rule.Unique("posts", "slug")),
rule.Field(&f.CategoryID, rule.Required, rule.Exists("categories", "id")),
```

どちらのペアのルールもリクエストの[データベース](database.md)に問い合わせ、リクエストにトランザクションがある場合はその中で実行します。失敗すると、ユーザーは"The slug has already been taken."や"The selected category id is invalid."のようなメッセージを見ます。

各ルールは1つの値をチェックします。リストの各IDをチェックするには、この例の`TagIDs`のように`model.Exists`を`rule.Each`の中に置きます。これはアイテムごとに1回のクエリを実行するので、`rule.Max`でリストが保持できるアイテム数を制限してください。

比較はカラムの照合順序に従います。大文字小文字を区別しない照合順序のMySQLカラムは、行に`taylor@example.com`があれば`Taylor@example.com`を見つけますが、PostgreSQLとSQLiteはテキストを厳密に比較します。大文字小文字をバリデーションと保存の前に正規化したいフィールド（メールアドレスなど）には、[入力フィールドの変換](#transforming-input-fields)で説明するように`transform:"lowercase"`を追加してください。ユーザーの元の大文字小文字（ユーザー名や表示名など）を保持しつつ、すべてのデータベースで大文字小文字を区別しない重複を拒否したい場合は、`model.Unique`または`rule.Unique`で`IgnoreCase()`を呼び出します。

```go
rule.Field(&f.Username, rule.Required, model.Unique[models.User]().IgnoreCase())
```

<a name="ignoring-a-row"></a>
#### 行の無視

ユーザーがプロフィールを更新するとき、現在のメールアドレスはすでに`users`テーブルにあるので、単純な`Unique`ルールはそれを使用済みとして報告します。`Ignore`を使って、指定したモデルやIDをチェックからスキップします。この例では、ルートは[`auth.Authenticate`ミドルウェア](authentication.md#protecting-routes)の背後で実行されるので、`Rules`はリクエストからログイン済みのユーザーを読み、その行を無視します。

```go
package profile

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateEmail struct {
	Email string `json:"email"`
}

func (f *UpdateEmail) Rules(r *web.Request) (validation.Rules, error) {
	user := r.User[models.User]()

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.User]().Ignore(user),
		),
	), nil
}
```

`model.Unique`の`Ignore`はモデル（値またはポインタ）かその生のIDを受け取り、モデルのIDカラムに一致する行をスキップします。`rule.Unique`では、`Ignore`はIDを受け取り、`id`カラムが一致する行をスキップします。別のレコードを編集するページも同じ問題を抱えます。`PUT /teams/{team}`ではチーム自身の行がすでに現在の名前を保持しているので、[`RenameTeam`フォーム](#adding-rules-in-the-handler)が行なうように、代わりにそのチームを渡します。

<a name="filtering-rows"></a>
#### 行のフィルタリング

アーカイブされていないカテゴリのように、一部の行だけが対象になることがあります。`Where`は`Unique`または`Exists`ルールを、カラムがその値を持つ行（値が`nil`の場合はnullの行）に限定します。たとえば、このルールはアーカイブされていないカテゴリだけを受け付けます。

```go
rule.Field(&f.CategoryID,
	rule.Required,
	model.Exists[models.Category]().Where("archived_at", nil),
)
```

`Where`で表現できない条件には、`WhereGroup`がそれを[モデルクエリ](models.md#filtering-models)（または`rule.Unique`と`rule.Exists`では`*db.Query`）に追加する関数を受け取ります。Laravelは条件を括弧で包むので、`OrWhere`もその中に収まります。たとえば、リクエストを受け取る`Rules`メソッドでは、このルールは公開カテゴリまたはユーザーが所有するカテゴリを受け付けます。

```go
user := r.User[models.User]()

categories := model.Exists[models.Category]().WhereGroup(
	func(q *model.Builder[models.Category]) *model.Builder[models.Category] {
		return q.WhereEq("visibility", "public").OrWhereEq("owner_id", user.ID)
	},
)
```

条件がルートパラメータを必要とする場合は、リクエストからルールを構築します。ここでは、招待のメールアドレスはすべてのチームをまたいでではなく、ルートのチームの中でユニークでなければなりません。

```go
package invitations

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StoreInvitation struct {
	Email string `json:"email"`
}

func (f *StoreInvitation) Rules(r *web.Request) (validation.Rules, error) {
	team, err := r.PathInt("team")
	if err != nil {
		return validation.Rules{}, err
	}

	return validation.For(f,
		rule.Field(&f.Email,
			rule.Required,
			rule.Email,
			model.Unique[models.Member]().Where("team_id", team),
		),
	), nil
}

// POST /teams/{team}/invitations
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreInvitation]()
	if err != nil {
		return web.Fail(err)
	}

	// form.Emailへ招待を送信する

	return web.Back()
}
```

<a name="passwords"></a>
### パスワード

登録やパスワードリセットのように新しいパスワードを受け付けるフォームでは`rule.Password`を使用します。

```go
package auth

import (
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type Register struct {
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *Register) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Password, hash.Password, rule.Confirmed),
	)
}
```

デフォルトでは、`rule.Password`は少なくとも8文字を要求します。アプリケーションのパスワード要件を1か所で設定するには、`bootstrap/app.go`の`laravel.Options`で`Password`を設定します。

```go
return laravel.Options{
	// …
	Password: rule.Password.Min(8).Letters().MixedCase().Numbers(),
}
```

| メソッド | 要求 |
| --- | --- |
| `Min(8)` | 少なくとも8文字 |
| `Max(64)` | 64文字以下 |
| `Letters()` | 少なくとも1つの文字 |
| `MixedCase()` | 少なくとも1つの大文字と1つの小文字 |
| `Numbers()` | 少なくとも1つの数字 |
| `Symbols()` | 少なくとも1つの記号、句読点、またはスペース |

特定のフォームがアプリケーションのデフォルトとは異なる要件を必要とする場合（たとえば、管理者パスワードに12文字と記号を要求する場合）は、それらのメソッドをそのフィールドの`rule.Password`に直接チェーンします。

```go
rule.Field(&f.Password, rule.Required, rule.Password.Min(12).Symbols(), hash.Password, rule.Confirmed)
```

複数の要件を満たさないパスワードは、要件ごとにメッセージを報告します。単一のメッセージに置き換えるには`Message`を呼び出します。

<a name="current-password"></a>
### 現在のパスワード

`auth.CurrentPassword`は、フィールドがログイン済みユーザーのパスワードと一致することをチェックします。ユーザーのパスワードやメールアドレスを変更するフォームで使用します。

```go
package profile

import (
	"go.laravel.com/auth"
	"go.laravel.com/hash"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
)

type UpdatePassword struct {
	CurrentPassword string `json:"current_password"`
	Password        string `json:"password"`
}

func (f *UpdatePassword) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.CurrentPassword, rule.Required, auth.CurrentPassword),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}
```

このルールは、パスワードが間違っている場合とゲストの場合に"The password is incorrect."で失敗します。ユーザーはセッションまたは[リクエストガード](authentication.md#stateless-authentication)から読み取ります。

このフォームが行なうように、すべての新しいパスワードに[`hash.Password`](hashing.md#password-length)ルールを付けてください。パスワードをbcryptがハッシュする72バイト以内に収めます。

<a name="files"></a>
### ファイル

[アップロードされたファイル](requests.md#files)をバリデーションするには、`*web.Upload`フィールドとして宣言し、そのフィールドにファイル用のルールを設定します。ハンドラはバリデーション済みの構造体でファイルを受け取るので、ファイルを保存できます。たとえば、`User`モデルに`avatar_path`カラムがあるとします。

```go
package profile

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type UpdateProfile struct {
	Name   string      `json:"name"`
	Avatar *web.Upload `json:"avatar"`
	Resume *web.Upload `json:"resume"`
}

func (f *UpdateProfile) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
		rule.Field(&f.Resume, rule.Mimes("pdf"), rule.Max(10240)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateProfile]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"avatar_path": path}); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`*web.Upload`フィールドは、リクエストがファイルを送信しない場合は`nil`なので、オプションの`Resume`フィールドには追加のルールは不要です。`<input type="file" name="photos[]" multiple>`の場合は、フィールドを`[]*web.Upload`として宣言します。`rule.Each`の外のルールはファイル数を数え、`rule.Each`の中のルールは各ファイルをチェックします：`rule.Field(&f.Photos, rule.Max(5), rule.Each(rule.Image, rule.Max(5120)))`。

| ルール | フィールドが次の場合に通過 |
| --- | --- |
| `File` | アップロードされたファイル |
| `Image` | JPEG、PNG、GIF、BMP、またはWebP画像 |
| `Mimes("pdf", "video/*")` | 拡張子（`pdf`）またはMIMEタイプ（あらゆる動画なら`video/*`）で指定したこれらの種類のいずれかのファイル |
| `Extensions("csv")` | 名前がこれらの拡張子のいずれかで終わるファイル |
| `Min(10)` | 10キロバイト以上のファイル |
| `Max(2048)` | 2,048キロバイト以下のファイル |

`Image`と`Mimes`は、ユーザーが付けた名前やブラウザが主張するタイプではなくファイルの内容をチェックするので、名前を変更した実行ファイルは`Image`に失敗します。SVGはスクリプトを運べるので、`Image`に失敗します。

`Extensions`はファイル名の末尾（`.csv`）だけを見るので、`contacts.csv`という名前のファイルが本当にCSVかどうかを判別できません。形式が重要な場合は、`Extensions`と`Mimes`を組み合わせてください。

デフォルトでは、リクエストは最大16 MiBで、最大20ファイルをアップロードできます。それより大きなフォームは、バリデーションが読み取る前にLaravelが拒否します。ルートでより大きなファイルを受け付けるには、ルーティングガイドの[リクエスト制限](routing.md#request-limits)の節をご覧ください。

<a name="conditional-rules"></a>
## 条件付きルール

別のフィールドが特定の値を持つときにだけ意味を持つフィールドがあります。配送先住所は顧客が配送を望むときに必要で、そのとき受取手順は意味をなしません。`Validate`は`Rules`を呼び出す前に入力を構造体へバインドするので、あらゆるGoの条件を`rule.When`に渡せます。

```go
type StoreShipment struct {
	Delivery    string `json:"delivery"`
	Address     string `json:"address"`
	PickupNotes string `json:"pickup_notes"`
}

func (f *StoreShipment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Delivery, rule.Required, rule.In("ship", "pickup")),
		rule.Field(&f.Address, rule.When(f.Delivery == "ship", rule.Required)),
		rule.Field(&f.PickupNotes, rule.When(f.Delivery == "ship", rule.Prohibited)),
	)
}
```

`rule.When`は条件が`true`のときにだけルールを適用し、`false`のときはスキップします。`rule.Bail`や`rule.Each`を含む複数のルールを`rule.When`に渡せますし、条件にはあらゆるGoの式を書けます。

`r.Bind`はフォームのチェックボックス（`"on"`、`"yes"`、`"1"`）とJSONの真偽値を`bool`フィールドへデコードするので、`rule.When(f.Gift, rule.Required)`のようにチェックボックスフィールドを直接チェックできます。フィールドがそもそも送信されたかをチェックするには、[`validation.Sometimes`](#fields-a-request-may-leave-out)として宣言して`f.Email.Present`をチェックします。オプションのネストされた構造体ポインタの中のフィールドをチェックするには、まず`nil`をガードします。

```go
rule.Field(&f.Phone,
	rule.When(f.Billing != nil && f.Billing.Country == "US", rule.Required),
)
```

<a name="nested-objects"></a>
## ネストされたオブジェクト

リクエストが関連するフィールドをオブジェクトの中にネストすることがあります。チェックアウトの配送先住所と請求先住所などです。JSONクライアントは各住所をオブジェクトとして送信し（`{"shipping": {"city": "Chicago"}}`）、HTMLフォームは住所のフィールドを角括弧で示します（`<input name="shipping[city]">`）。Laravelはどちらも同じ構造体へ読み込みます。

ネストされたオブジェクトをバリデーションするには、それを独自の構造体として宣言し、その構造体に独自の`Rules`メソッドを与えます。Laravelはフォーム自身の`Rules`メソッドと並べて、バリデーション対象のフォーム内のすべての`Address`をそのルールでチェックします。

```go
type Checkout struct {
	Email    string   `json:"email"`
	Shipping Address  `json:"shipping"`
	Billing  *Address `json:"billing"`
}

func (c *Checkout) Rules() validation.Rules {
	return validation.For(c,
		rule.Field(&c.Email, rule.Required, rule.Email),
	)
}

type Address struct {
	Street  string `json:"street"`
	City    string `json:"city"`
	Country string `json:"country"`
	State   string `json:"state"`
}

func (a *Address) Rules() validation.Rules {
	return validation.For(a,
		rule.Field(&a.Street, rule.Required, rule.Max(255)),
		rule.Field(&a.City, rule.Required),
		rule.Field(&a.Country, rule.Required, rule.Size(2)),
		rule.Field(&a.State, rule.When(a.Country == "US", rule.Required)),
	)
}
```

配送先住所に都市が欠けていれば、Laravelは`shipping.city`の下でエラーを報告するので、フォームは適切な入力の隣にそれを表示できます。Laravelはバインドされた各住所に`Address`の`Rules`メソッドを実行するので、`a.Country == "US"`はその住所自身の国をチェックします。`Billing`はポインタなので、顧客は請求先住所を省略して配送先住所に請求できます。リクエストが請求先住所を含む場合、Laravelは同じ`Address`ルールでチェックします。

<a name="validating-lists"></a>
## リストのバリデーション

多くのフォームはリストを送信します。注文のアイテムや投稿のタグなどです。独自の`Rules`メソッドを持つ構造体のスライス（`[]OrderItem`など）は、すべてのアイテムをそのルールでバリデーションします。テキスト、数値、その他の単一値のリストでは、各アイテムのルールを`rule.Each`の中に置きます。

```go
type StoreOrder struct {
	Items []OrderItem `json:"items"`
	Tags  []string    `json:"tags"`
}

func (f *StoreOrder) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Items, rule.Required, rule.Max(50)),
		rule.Field(&f.Tags,
			rule.Max(10),
			rule.Each(rule.Required, rule.Max(50), rule.Distinct),
		),
	)
}

type OrderItem struct {
	ProductID int64   `json:"product_id"`
	Quantity  int     `json:"quantity"`
	Price     float64 `json:"price"`
	Cost      float64 `json:"cost"`
}

func (i *OrderItem) Rules() validation.Rules {
	return validation.For(i,
		rule.Field(&i.ProductID, rule.Required, model.Exists[models.Product]()),
		rule.Field(&i.Quantity, rule.Required, rule.Between(1, 99)),
		rule.Field(&i.Price, rule.GT(&i.Cost)),
	)
}
```

`rule.Each`の外のルールはリスト自体に適用されるので、`rule.Max(10)`は保持できるタグの数を制限し、`rule.Required`は空のリストを拒否します。Laravelはアイテムのエラーを、リスト内のアイテムの位置を添えた「ドット」記法で報告します（3番目のアイテムの数量なら`items.2.quantity`、4番目のタグなら`tags.3`）。フォームは角括弧でリストを送信し（`tags[]=go`または`items[0][quantity]=2`）、JSONクライアントは配列を送信します。

`OrderItem`のルールの`GT(&i.Cost)`は、各アイテムの価格をそのアイテム自身のコストと比較します。

| ルール | リストが次の場合に通過 |
| --- | --- |
| `Min(1)` | 少なくとも1つのアイテムを持つ |
| `Max(10)` | 10個以下のアイテムを持つ |
| `Distinct` | `rule.Each`の中で使われた場合、重複するアイテムがない |
| `Contains("editor")` | 列挙した値のすべてを含む |
| `DoesntContain("admin")` | 列挙した値のいずれも含まない |
| `List` | キー`0`、`1`、`2`、…を順番に持つ |
| `AllowedKeys("theme", "locale")` | キーがすべてこれらのいずれかであるマップ |
| `RequiredKeys("theme")` | これらのキーをすべて持つマップ |

たとえば、ユーザーの設定が設定項目のマップとして届くかもしれません。アプリケーションが知らないキーを保存したくはありませんし、すべてのユーザーにテーマが必要です。`AllowedKeys`は予期しないキーを拒否し、`RequiredKeys`は一部のキーが存在することを要求します。

```go
type UpdatePreferences struct {
	Preferences map[string]string `json:"preferences"`
}

func (f *UpdatePreferences) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Preferences,
			rule.Required,
			rule.AllowedKeys("theme", "locale"),
			rule.RequiredKeys("theme"),
		),
	)
}
```

`{"preferences": {"theme": "dark"}}`は通過します。`admin`キーは`AllowedKeys`に失敗し、`locale`だけを送信すると`RequiredKeys`に失敗します。マップの各値をバリデーションするには、スライスの場合と同じように、マップフィールドで`rule.Each`を使用します。

<a name="contains-and-distinct"></a>
### ContainsとDistinct

`Contains`、`DoesntContain`、`Distinct`はアイテムを厳密に比較します。テキストは大文字小文字を区別し、`1`と`"1"`は異なるので、`rule.Contains("1")`はJSONの数値`1`を通過させません。`Distinct`は別のアイテムを繰り返すすべてのアイテムを報告するので、`["member", "owner", "member"]`は`roles.0`と`roles.2`でエラーになります。

```go
type UpdateRoles struct {
	Roles []string `json:"roles"`
}

func (f *UpdateRoles) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Roles,
			rule.Required,
			rule.Contains("member"),
			rule.DoesntContain("owner"),
			rule.Each(rule.Distinct),
		),
	)
}
```

<a name="custom-messages-and-labels"></a>
## カスタムメッセージとラベル

すべての組み込みルールには、フィールド名が埋め込まれた英語のメッセージがあります（"The email field is required."など）。メッセージに別の名前（"email"の代わりに"email address"）を表示するには、`rule.Field`に`Label`をチェーンします。ルールのメッセージを置き換えるには、ルール自体に`Message`をチェーンします。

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

欠けているemailは"Please enter your email address."と読まれ、無効なものは"The email address field must be a valid email address."と読まれます。ラベルが変更するのはメッセージだけで、`errors`のフィールドキーではありません。ユーザーの言語でメッセージとラベルを表示するには、[ローカライズ](localization.md#validation-messages)ガイドで説明するように翻訳を追加します。

ルールのメッセージが別のフィールドに言及する場合、そのフィールドのラベルも使用します。たとえば、`StartsOn`に`Label("arrival date")`、`EndsOn`に`Label("departure date")`がある場合、`EndsOn`の`After(&f.StartsOn)`ルールは"The departure date field must be a date after arrival date."で失敗します。

`rule.Each`でバリデーションするリストでは、`rule.Each`に`Label`を、各アイテムのルールに`Message`をチェーンします。

```go
type StoreArticle struct {
	Tags []string `json:"tags"`
}

func (f *StoreArticle) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Tags,
			rule.Max(10).Message("Choose at most :max tags."),
			rule.Each(
				rule.Required.Message("Tag #:position can't be blank."),
				rule.Distinct.Message("Tag #:position is listed twice."),
			).Label("tag"),
		),
	)
}
```

メッセージはこれらのプレースホルダを使用できます。

| プレースホルダ | 値 |
| --- | --- |
| `:attribute` | フィールドのラベル |
| `:Attribute`、`:ATTRIBUTE` | 先頭文字を大文字にしたラベル、またはすべて大文字のラベル |
| `:min`、`:max`、`:size`、`:value`、`:digits`、`:decimal` | ルールの上限 |
| `:other`、`:date` | ルールが比較するフィールドのラベル |
| `:values` | ルールが比較する値 |
| `:format` | `DateFormat`のレイアウト |
| `:unexpected` | `AllowedKeys`が拒否したキー |
| `:index`、`:position` | リストアイテムの0から始まるインデックス、または1から始まる位置 |

フィールドの型も、ルールがなくてもその値をチェックします。たとえば、`int`フィールドは`"two"`を拒否し、`date.Date`フィールドは有効な日付でないテキストを拒否します。そのチェックのメッセージを置き換えるには、`rule.Field`に`Invalid`をチェーンします（リストアイテムでは`rule.Each`に）。

```go
type StoreTickets struct {
	Quantity int `json:"quantity"`
}

func (f *StoreTickets) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Quantity).Invalid("Enter a whole number of tickets."),
	)
}
```

`Invalid`はフィールドの型に適合しない値に対するメッセージだけを置き換えます。フィールドに与えた`Required`や`Max`のようなルールの失敗は、それぞれ自身のメッセージを保持します。

<a name="custom-rules"></a>
## カスタムルール

組み込みルールがカバーしないチェックには、独自のルールを書きます。ルールとは、`Validate(ctx context.Context, field validation.Field) error`メソッドを持つ任意の型です。値を受理するには`nil`を返し、拒否するにはメッセージを添えて`field.Fail`を返します。あとは組み込みルールと同じように、そのルールをフォームのルールに追加します。どこにも登録する必要はありません。

```go
package rules

import (
	"context"
	"strings"

	"go.laravel.com/validation"
)

type Slug struct{}

func (Slug) Validate(ctx context.Context, field validation.Field) error {
	slug := field.String()
	if slug == "" || strings.Trim(slug, "abcdefghijklmnopqrstuvwxyz0123456789-") != "" {
		return field.Fail("The :attribute field must be a slug.")
	}

	return nil
}
```

```go
rule.Field(&f.Slug, rule.Required, rule.Max(100), rules.Slug{})
```

1つのフォームだけが必要とするチェックでは、代わりにインラインで書けます。`rule.Func`は関数をルールにします。

```go
rule.Field(&f.Username, rule.Func(func(ctx context.Context, field validation.Field) error {
	if field.String() == "admin" {
		return field.Fail("The :attribute is reserved.")
	}

	return nil
}))
```

`validation.Field`はルールがチェックに必要とするものを与えます。

- `Value`は構造体上のバインドされたGoの値、アップロードなら`validation.File`、フィールドが存在しないか`null`なら`nil`です。`String`、`Number`、`File`でも読めます。複数のフィールド型を扱うルールを書くときに便利です。
- `Path`はフィールドのパスです（たとえば`items.7.slug`）。
- `Other("country")`は同じ構造体の別のフィールドを返します。[ネストされた構造体のルール](#nested-objects)では、`Other("country")`は同じ住所の国を読みます。ネストされたオブジェクトへ入るには`Other("shipping.country")`のように「ドット」記法を使います。
- `Rules()`はフィールドに宣言されたルールを返します。
- `Input()`はリクエスト全体の入力を返し、現在の構造体の外のフィールドを読むのに使います（注文アイテムのルールの中からトップレベルの`currency`を読むなど）。

`Fail`のメッセージは、フィールドのラベルに`:attribute`を、リストのアイテムに`:index`と`:position`を使えます。特定のフィールドでカスタムルールのメッセージを置き換えるには、`rule.Message(rules.Slug{}, "Choose a valid :attribute.")`でルールをラップします。独自のプレースホルダを追加するには、`Replace`がそれらを埋める`*validation.Failure`を返します。

```go
return &validation.Failure{
	Rule:    "slug",
	Message: "The :attribute may only hold :allowed.",
	Replace: map[string]string{"allowed": "lowercase letters, numbers, and dashes"},
}
```

組み込みルールと同様に、カスタムルールは存在しない、空、または`null`のフィールドをスキップします。それらの値もチェックするには、`true`を返す`Implicit() bool`メソッドをルールに持たせます。

<a name="querying-the-database"></a>
### データベースへのクエリ

ルールはリクエストのコンテキストを受け取るので、データベースに問い合わせたり別のサービスを呼び出したりできます。たとえば、このルールは存在し有効期限が切れていないクーポンコードを通過させます。

```go
package rules

import (
	"context"

	"go.laravel.com/date"
	"go.laravel.com/db"
	"go.laravel.com/validation"
)

type ValidCoupon struct{}

func (ValidCoupon) Validate(ctx context.Context, field validation.Field) error {
	exists, err := db.Table("coupons").
		WhereEq("code", field.String()).
		WhereGt("expires_at", date.Now(ctx)).
		Exists(ctx)
	if err != nil {
		return err
	}

	if !exists {
		return field.Fail("The :attribute isn't a valid coupon.")
	}

	return nil
}
```

`db.Table`はリクエストのデータベースに問い合わせ、リクエストにトランザクションがある場合はその中で実行します。安いルールを先に置き`rule.Bail`を追加して、すでに無効な入力がクエリに到達しないようにします。`field.Fail`以外のエラー（たとえば失敗したクエリ）はそのまま返します。バリデーションを停止し、フィールドエラーとして現れるのではなくエラーハンドラへ届きます。

<a name="validating-data-without-a-request"></a>
## リクエストを使わないデータのバリデーション

コンソールコマンドがインポートするCSVファイルの各行のように、HTTPリクエストから来なかったデータをバリデーションするには、構造体を埋めてそのポインタを`validation.Validate`に渡します。フォームに対する`r.Validate`と同じように、構造体のフィールドを直接読み、その`Rules`メソッドを実行します。`Unique`と`Exists`は`ctx`が運ぶデータベースに問い合わせます。

```go
package imports

import (
	"context"

	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"

	"app/models"
)

type ImportedUser struct {
	Name  string `json:"name"`
	Email string `json:"email"`
}

func (f *ImportedUser) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email, model.Unique[models.User]()),
	)
}

func checkRow(ctx context.Context, row []string) (ImportedUser, validation.Errors, error) {
	user := ImportedUser{
		Name:  row[0],
		Email: row[1],
	}

	failed, err := validation.Validate(ctx, &user)

	return user, failed, err
}
```

構造体が`Rules`メソッドを定義していない場合、または代わりに使い捨てのルールでチェックしたい場合は、`rule.Field`の引数を`validation.Validate`に直接渡します。

```go
failed, err := validation.Validate(ctx, &user,
	rule.Field(&user.Name, rule.Required, rule.Max(255)),
	rule.Field(&user.Email, rule.Required, rule.Email, model.Unique[models.User]()),
)
```

`Validate`は失敗したフィールドを構造体が宣言した順序で返し、行が通過した場合は空のリストを返します。非nilの`err`は、不正なデータではなく、ルールが完了できなかったことを意味します（失敗したデータベースクエリなど）。リクエストデータがない場合、空文字列、`nil`のポインタやスライス、ゼロ値の`time.Time`のようなゼロ値は、`rule.Required`に対して存在しないものとして扱われます。

コマンドやバックグラウンドジョブで失敗を調べるには、`failed.All`をループして各フィールドとそのメッセージを順番に訪れるか、`failed.Messages`を呼び出して1つのフィールドのメッセージを読みます。

```go
if err != nil {
	return err
}

for field, messages := range failed.All() {
	for _, message := range messages {
		fmt.Printf("%s: %s\n", field, message)
	}
}

emailErrors := failed.Messages("email")
```

HTTPハンドラの中で`validation.Validate`を呼び出す場合は、`r`をコンテキストとして渡し、失敗を`web.InvalidErrors`で返します。Laravelはエラーとともにブラウザをフォームへ戻すか、APIクライアントにはそれらを列挙した`422` JSONレスポンスを返します。

```go
func Import(r *web.Request) *web.Response {
	user := ImportedUser{
		Name:  "Taylor",
		Email: "not-an-email",
	}

	failed, err := validation.Validate(r, &user)
	if err != nil {
		return web.Fail(err)
	}

	if len(failed) > 0 {
		return web.InvalidErrors(failed)
	}

	// ユーザーを保存する

	return web.RedirectRoute("users.index")
}
```

<a name="testing"></a>
## テスト

テストクライアントのレスポンスには、バリデーションエラー用のアサーションがあります。それらはJSONレスポンスから、またはリダイレクト後のセッションからエラーを読み取ります。

```go
package feature_test

import (
	"testing"

	"app/tests"
)

func TestAPostNeedsATitle(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/posts", map[string]any{"title": "", "body": "Hello, world."}).
		AssertStatus(422).
		AssertInvalid("title").
		AssertInvalidMessage("title", "is required").
		AssertValid("body")
}
```

`AssertInvalidMessage`はフィールドのメッセージの1つがそのテキストを含むことをチェックします。フィールドを指定しない`AssertValid()`は、エラーがまったくなかったことをチェックします。[複数のフォーム](#pages-with-several-forms)があるページでは、`AssertInvalidIn("login", "email")`、`AssertInvalidMessageIn`、`AssertValidIn`で名前付きバッグのエラーをチェックします。

バリデーションに失敗したブラウザフォームは、元のページへ戻ります。したがって、フォームをテストするには、そのページを`From`にしてリクエストを送り、リダイレクト、エラー、およびLaravelがセッションへフラッシュした入力をチェックします。

```go
import "net/url"

client.From("/posts/create").
	Post("/posts", url.Values{"title": {""}, "body": {"Hello, world."}}).
	AssertRedirectBackWithErrors("title").
	AssertSessionHasInput("body", "Hello, world.")
```

詳しくは、テストガイドの[元のページへのリダイレクト](testing.md#redirecting-back)の節をご覧ください。
