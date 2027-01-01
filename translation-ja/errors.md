# エラー処理

- [イントロダクション](#introduction)
- [デバッグモード](#debug-mode)
- [エラーを返す](#returning-errors)
    - [独自のエラーを定義する](#defining-your-own-errors)
    - [独自のステータスを持つエラー](#errors-with-their-own-status)
    - [独自のレスポンスを組み立てるエラー](#errors-that-build-their-own-response)
    - [コンテキストを追加する](#adding-context)
- [HTTPエラー](#http-errors)
    - [ヘッダ](#headers)
- [無効な入力](#invalid-input)
- [失敗と想定される結果](#failures-and-expected-outcomes)
    - [報告して処理を続ける](#reporting-and-carrying-on)
    - [パニック](#panics)
- [エラーページ](#error-pages)
- [エラーハンドラのカスタマイズ](#customizing-the-error-handler)
    - [エラーの報告](#reporting-errors)
    - [エラーを無視する](#ignoring-errors)
    - [エラーのレンダリング](#rendering-errors)
    - [すべてのエラーレスポンスを調整する](#adjusting-every-error-response)
    - [JSONエラーレスポンスの書式](#formatting-json-error-responses)
    - [入力を以前の入力に含めない](#keeping-input-out-of-old-input)
    - [パッケージからのエラー](#errors-from-packages)
    - [エラーを検査する](#inspecting-errors)
- [エラーのテスト](#testing-errors)

<a name="introduction"></a>
## イントロダクション

新しいLaravelプロジェクトを作成すると、エラー処理はすでに設定されています。ハンドラがエラーで失敗する（たとえば、リクエストされた投稿が存在しない、またはデータベースクエリが失敗する）たびに、LaravelはそのエラーをHTTPレスポンスに変換します。APIクライアントにはJSONを、ブラウザにはエラーページを返します。エラーがサーバの[失敗](#failures-and-expected-outcomes)である場合、Laravelはそれをログに記録するので、何が問題だったかを調査できます。

アプリケーションがエラーを報告またはレンダリングする方法をカスタマイズする必要がある場合は、`bootstrap/app.go`の`Errors`オプションを設定します。

<a name="debug-mode"></a>
## デバッグモード

`APP_DEBUG`環境変数は、サーバの失敗が発生したときにLaravelが公開する詳細の量を制御します。`APP_DEBUG=true`の場合、失敗のエラーページには、エラーのメッセージとそのGoの型、失敗またはパニックした行の前後のソース、ラップしているエラー、リクエストのヘッダとルート、さらにパニックの場合はスタックが表示されます。JSONレスポンスには`error`キーにその型、パニックの場合は`trace`キーにスタックが含まれます。型は`fmt.Errorf`で追加したコンテキストの下にあるものなので、`*db.QueryError`を`loading post 7: %w`としてラップしても、`*db.QueryError`として表示されます。

`APP_DEBUG=false`の場合、Laravelは失敗のメッセージを"Server Error"に置き換えるので、ログ用に書いた内部メッセージがユーザーに漏れることはありません。唯一の例外は、`web.Abort`や`web.Abortf`（たとえば`web.Abortf(http.StatusServiceUnavailable, "We're upgrading. Back in a minute.")`）でクライアント向けに意図的に発生させた失敗で、そのメッセージはJSONレスポンスに含まれます。設定にかかわらず、Laravelはエラー全体を[ログ](logging.md)に記録します。デバッグモードは有効にしない限りオフで、新しいアプリケーションはローカル開発用に`.env`で有効にしています。

```ini
APP_DEBUG=true
```

> [!WARNING]
> 本番環境では常に`APP_DEBUG`を`false`に設定してください。デバッグページは、クエリやファイルパスなど、スタックトレースと内部エラーメッセージをユーザーに公開します。

<a name="returning-errors"></a>
## エラーを返す

ハンドラとミドルウェアは`*web.Response`を返します。ハンドラが呼び出したコードからエラーを受け取ったときは、`web.Fail(err)`を返してそのエラーで失敗します。エラーがステータスコードを指定していない限り、Laravelは`500 Internal Server Error`で応答します。

```go
package users

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

データベースクエリが失敗すると、`model.FromRoute`は`500`で応答するエラーを返します。ルートのIDに一致するユーザーがない場合は`*db.NotFoundError`を返し、これは[独自のステータス](#errors-with-their-own-status)を持っているので`404`で応答します。

エラーをレスポンスに変換するのはハンドラだけです。ハンドラが呼び出すコード（たとえば、ジョブも呼び出す[独自のパッケージ](structure.md#adding-your-own-packages)内の関数）は、通常の`error`を返します。単発のエラーを返したい場合は、`errors.New`または`fmt.Errorf`で作成します。

```go
func headerRow(contents string) (string, error) {
	header, _, _ := strings.Cut(contents, "\n")
	if header == "" {
		return "", errors.New("the import file has no header row")
	}

	return header, nil
}
```

ハンドラがこのエラーで失敗すると、Laravelはそれを`500`の失敗として扱い、メッセージをログに記録しつつ、デバッグモード外のユーザーには"Server Error"を表示します。

<a name="defining-your-own-errors"></a>
### 独自のエラーを定義する

コードを呼ぶ側が、ある失敗と別の失敗を区別する必要がある場合（カードの拒否とデータベースの障害など）は、その失敗に独自のエラーを与えます。詳細が不要な失敗には`errors.New`でセンチネルエラーを宣言します。カードが拒否された理由など詳細を運ぶ失敗には、`Error`メソッドを持つ型を定義します。

```go
package billing

import "errors"

// ErrBelowMinimum は金額が少なすぎて請求できないことを意味する
var ErrBelowMinimum = errors.New("The amount is below the minimum.")

// DeclinedError はカード発行会社が請求を拒否したことを意味する
type DeclinedError struct {
	Reason string
}

func (e *DeclinedError) Error() string {
	return "The card was declined: " + e.Reason
}
```

呼び出し側はセンチネルエラーを`errors.Is`で、エラー型を`errors.As`または`errors.AsType`で確認します。どちらも、探しているエラーを[ラップ](#adding-context)しているすべてのエラーをたどります。

```go
if declined, ok := errors.AsType[*billing.DeclinedError](err); ok {
	// declined.Reason を顧客に表示する
}
```

<a name="errors-with-their-own-status"></a>
### 独自のステータスを持つエラー

カードの拒否に対する`402 Payment Required`のように、エラーにHTTPステータスコードを関連付けるには、そのエラーに`StatusCode`メソッドを与えます。そのエラーで失敗するすべてのハンドラは、エラー自体を変換することなく、そのステータスで応答します。

```go
func (e *DeclinedError) StatusCode() int {
	return http.StatusPaymentRequired
}
```

`errors.New`のセンチネルエラーには独自のメソッドがないので、ステータスが必要なセンチネルは代わりに非公開型の値にします。

```go
// ErrBelowMinimum は金額が少なすぎて請求できないことを意味する
var ErrBelowMinimum = belowMinimum{}

type belowMinimum struct{}

func (belowMinimum) Error() string   { return "The amount is below the minimum." }
func (belowMinimum) StatusCode() int { return http.StatusUnprocessableEntity }
```

ライブラリのエラーには`StatusCode`メソッドがなく、追加もできません。そのようなエラーに返す時点でステータスを与えるには、ステータスと`Err`フィールドにそのエラーを持つ`web.Error`でラップします。たとえば、このハンドラは検索サービスが停止しているときに`503`で応答します。

```go
results, err := search.Posts(r, filters.Query)
if err != nil {
	return web.Fail(&web.Error{Status: http.StatusServiceUnavailable, Err: err})
}
```

<a name="errors-that-build-their-own-response"></a>
### 独自のレスポンスを組み立てるエラー

失敗によっては、常にユーザーを同じ場所へ送るものがあります。たとえば、機能がサブスクリプションを必要とする場合、ブラウザをプランページへリダイレクトし、APIクライアントには`402`を返すかもしれません。エラーは`web.Responder`を実装してレスポンス全体を組み立てられるので、そのエラーで失敗するすべてのハンドラが同じレスポンスを送ります。

```go
package billing

import (
	"net/http"

	"go.laravel.com/web"
)

// ErrSubscriptionRequired はユーザーをプランページへ送る
var ErrSubscriptionRequired = subscriptionRequired{}

type subscriptionRequired struct{}

func (subscriptionRequired) Error() string { return "A subscription is required." }

func (subscriptionRequired) Respond(r *web.Request) *web.Response {
	if r.ExpectsJSON() {
		return web.Abort(http.StatusPaymentRequired)
	}

	return web.RedirectRoute("billing.plans")
}
```

アプリケーションがInertiaを使用している場合、`Respond`メソッドはエラーを独自のページとしてレンダリングすることもあります。詳しくは、Inertiaガイドの[エラーをページとしてレンダリングする](inertia.md#rendering-an-error-as-a-page)の節を参照してください。

<a name="adding-context"></a>
### コンテキストを追加する

`connection refused`のような低レベルのエラーは、それが起きたときにアプリケーションが何をしていたかをほとんど説明しません。ログ用にコンテキストを添えるには、`fmt.Errorf`と`%w`でエラーをラップします。

```go
post, err := model.FromRoute[models.Post](r)
if err != nil {
	return web.Fail(fmt.Errorf("loading post %s for editing: %w", r.PathValue("post"), err))
}
```

コンテキストはメッセージの先頭になるので、ログには`loading post 42 for editing: ...`と読めるように出て、その後に元のエラーのメッセージが続きます。ラップされたエラーは元のエラーのステータスを保つので、コンテキスト付きの`404`も`404`のままで、`errors.Is`と`errors.As`も元のエラーを見つけられます。

コンテキストはエンドユーザーではなく開発者のためのものです。Laravelはメッセージ全体をログに記録して報告しますが、レスポンスが表示するのはステータスを選んだエラーのメッセージだけなので、IDやテナント名を安心して含められます。コンテキスト付きの`404`も"Not Found"で応答します。ユーザーが目にするページをカスタマイズするには、[エラーページ](#error-pages)をカスタマイズします。

<a name="http-errors"></a>
## HTTPエラー

ときには、ハンドラが処理を止めて`404 Not Found`や`403 Forbidden`のようにHTTPステータスで直接応答する必要があります。`web.Abort`は与えたステータスコードのエラーレスポンスを返します。たとえば、このハンドラは投稿の作者だけに削除を許可します。

```go
package posts

import (
	"net/http"

	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Destroy(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if post.UserID != models.CurrentUser(r).ID {
		return web.Abort(http.StatusForbidden)
	}

	// 投稿を削除する

	return web.RedirectRoute("posts.index")
}
```

ユーザーは"Forbidden"のようなステータスの標準テキストを見ます。代わりに独自のメッセージを表示するには、`web.Abortf`を使います。これは`fmt.Errorf`と同じようにメッセージを書式化します。

```go
return web.Abortf(http.StatusConflict, "The name %q is taken.", user.Name)
```

`web.Abort`と`web.Abortf`はレスポンスを返すので、ハンドラかミドルウェアだけが返せます。ハンドラより下のコードは代わりに`error`を返します。たとえば、すでに解決済みのチケットを解決しようとするのは競合です。`web.Abortf`と同じステータスとメッセージを受け取る`web.Errorf`を返します。

```go
func Resolve(ctx context.Context, ticket *models.Ticket) error {
	if ticket.Status == models.StatusResolved {
		return web.Errorf(http.StatusConflict, "Ticket #%d is already resolved.", ticket.ID)
	}

	// チケットを解決する

	return nil
}
```

ハンドラは他のエラーと同じようにそのエラーを`web.Fail`に渡し、ユーザーはメッセージ付きの`409`を受け取ります。`Resolve`を呼ぶジョブは、テキストがそのメッセージである通常のエラーを受け取ります。

複数のハンドラで再利用できる権限チェックには、通常は各ハンドラで条件を繰り返すより、[ポリシー](authorization.md)の方が明確です。

<a name="headers"></a>
### ヘッダ

エラーレスポンスは`503 Service Unavailable`のレスポンスにおける`Retry-After`のようにヘッダを運ぶことがあり、LaravelはエラーがJSONまたはHTMLとしてレンダリングされるかどうかにかかわらずそれを含めます。ハンドラでは、`web.Abort`が返すレスポンスに`WithHeader`をチェーンします。

```go
return web.Abort(http.StatusServiceUnavailable).WithHeader("Retry-After", "60")
```

ハンドラより下のコードはレスポンスではなくエラーを返すので、ヘッダをエラー自体に設定します。たとえば、エクスポート関数がユーザーがデータをエクスポートできる頻度を制限するとします。`web.Error`を組み立ててその`Header`フィールドを設定し、ハンドラは通常どおりそのエラーを`web.Fail`に渡します。

```go
return &web.Error{
	Status:  http.StatusTooManyRequests,
	Message: "You've already exported your data this minute. Try again shortly.",
	Header:  http.Header{"Retry-After": {"60"}},
}
```

<a name="invalid-input"></a>
## 無効な入力

バリデーションルールは、ハンドラが処理する前にほとんどの無効な入力を捕まえます。すでに招待されたメールアドレスなど、ルールでは表現できない問題をハンドラが発見した場合は、フィールド名とメッセージを指定して`web.Invalid`を返します。

```go
return web.Invalid("email", "That email is already invited.")
```

Laravelはこのエラーを失敗した[バリデーション](validation.md#adding-errors-after-validation)として扱います。ブラウザのフォーム送信では、Laravelはエラーと以前の入力を持ってフォームへリダイレクトします。APIリクエストでは、Laravelは`422 Unprocessable Content`と各フィールドのエラーを列挙したJSONペイロードで応答します。

```json
{
    "message": "That email is already invited.",
    "errors": {
        "email": ["That email is already invited."]
    }
}
```

バリデーションルールの定義とバリデーションエラーの返し方の詳細については、[バリデーションガイド](validation.md)をご覧ください。

<a name="failures-and-expected-outcomes"></a>
## 失敗と想定される結果

LaravelはHTTPステータスコードに応じてエラーを異なる方法で扱います。

- **失敗**は`5xx`のサーバステータス（`500`、`503`など）を持ちます。Laravelはエラーをログに記録して[報告フック](#reporting-errors)に渡すことで報告し、デバッグモード外のユーザーからそのメッセージを隠します。
- **想定される結果**はその他のステータス、通常は`4xx`のクライアントステータス（`404`、`403`、`422`など）を持ちます。Laravelはこれらを報告しません。JSONレスポンスはエラーのメッセージを含み、HTMLエラーページはそのステータスを表示します。

`web.Abort`、`web.Abortf`、または`Err`フィールドのない`web.Error`で選んだステータスは障害ではないので、`503`であってもLaravelは報告しません。ステータスの背後で何か問題が起きた場合は、`%w`または`Err`フィールドでエラーに原因を与えると、Laravelはその原因とともに失敗を報告します。

<a name="reporting-and-carrying-on"></a>
### 報告して処理を続ける

失敗がリクエスト全体を壊すべきでないこともあります。たとえば、商品ページはレコメンデーションなしでもレンダリングできますが、レコメンデーションサービスが停止していることは知りたいでしょう。`r.Report`を呼ぶと、ハンドラを続けながらエラーをログに記録して報告します。

このハンドラは[HTTPクライアント](http-client.md)でレコメンデーションを取得します。リクエストが失敗すると、エラーを報告し、空のリストでページをレンダリングします。

```go
package products

import (
	"fmt"

	"go.laravel.com/httpclient"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	product, err := model.FromRoute[models.Product](r)
	if err != nil {
		return web.Fail(err)
	}

	var recommendations []map[string]any

	url := fmt.Sprintf("https://recommendations.example.com/products/%d", product.ID)
	res, err := httpclient.EnsureSuccessful().Get(r, url)
	if err == nil {
		recommendations, err = res.JSON[[]map[string]any]()
	}
	if err != nil {
		r.Report(err)
	}

	return web.View("products.show", map[string]any{
		"Product":         product,
		"Recommendations": recommendations,
	})
}
```

`r.Report`はリクエストの[コンテキスト](logging.md#adding-context)とともにエラーをログに記録し、報告フックに渡します。想定される結果はスキップするので、`404`を報告しても何も起きません。

ハンドラより下のコード（ジョブや、ハンドラとコマンドの両方が呼ぶ関数など）は、リクエストではなく`ctx`を持ちます。そのコードは`laravel.Report`で報告します。これはリクエスト、ジョブ、コマンド、リスナ、スケジュールされたタスクで動作します。

```go
if err := search.Index(ctx, post); err != nil {
	laravel.Report(ctx, fmt.Errorf("indexing post %d for search: %w", post.ID, err))
}
```

<a name="panics"></a>
### パニック

ハンドラまたはミドルウェアがパニックすると、Laravelはパニックを回復し、パニックの値とスタックを保持する`*web.PanicError`を報告し、アプリケーションが他のリクエストを処理し続ける間に`500`レスポンスをレンダリングします。それでも、予期する失敗にはエラーを返し、パニックはバグのために取っておいてください。

> [!WARNING]
> Laravelは自分で起動したゴルーチン内のパニックを回復しないので、そのパニックはプロセス全体を終了させます。作業はパニックを回復して報告する[`r.Background`](context.md#background-work)で開始するか、ゴルーチン内で自分で回復してください。

<a name="error-pages"></a>
## エラーページ

[JSONを期待する](requests.md#content-negotiation)リクエストと、`routes/api.go`のルートへのすべてのリクエストは、たとえば`{"message": "Not Found"}`のようにエラーをJSONで受け取ります。それ以外のすべてのリクエストはHTMLエラーページを受け取ります。

JSONでは、メッセージはステータスコードを設定したエラーから来ます。`web.Abortf`または`web.Errorf`に渡されたものでも、[`StatusCode`メソッド](#errors-with-their-own-status)を持つエラーの`Error`メソッドが返したものでも同じです。

```go
return web.Abortf(http.StatusNotFound, "That post doesn't exist.")
```

たとえば、`*billing.DeclinedError`（`402`）で失敗すると、コンテキストでラップしていても"The card was declined: insufficient funds"を生みます。`web.Abort`はステータスの理由フレーズ（"Not Found"や"Service Unavailable"など）を生み、データベースの行が見つからない場合はデバッグモード外で"Not Found"を生みます。サーバの失敗は、デバッグモードが有効か、`web.Abort`または`web.Abortf`を使わない限り"Server Error"を生みます。

HTMLエラーページは、デバッグモードが有効でも無効でも、ステータスコードと理由フレーズ（"404 Not Found"や"503 Service Unavailable"など）を表示します。`403`のページは代わりにエラーのメッセージを表示するので、[ポリシーの拒否](authorization.md#denying-with-a-message)がアクセスを拒否した理由を説明できます。デバッグモードが有効なとき、サーバの失敗は代わりにデバッグページをレンダリングします。

エラーページをカスタマイズするには、ステータスコードにちなんだ名前の[ビュー](views.md)を作成します。たとえば`resources/views/errors/404.html`です。`errors/4xx.html`と`errors/5xx.html`にフォールバックビューを作成して、専用のビューがないステータスを扱うこともできます。各ビューは`web.ErrorPage`を受け取ります。これは`Status`、その`Title`（"Not Found"など）、ページが表示する`Message`を持ちます。

```html
{{template "layout" .}}

{{define "content"}}
	<h1>{{.Status}}</h1>
	<p>{{.Message}}</p>
{{end}}
```

アプリケーションが[Inertia](inertia.md)を使用している場合は、代わりにフロントエンドのページコンポーネントでエラーをレンダリングできます。`bootstrap/app.go`の`inertia.Middleware`の`ErrorPage`フィールドにコンポーネント名を指定します。新しいアプリケーションでは`ErrorPage: "Error"`としています。詳しくは、Inertiaガイドの[エラーページ](inertia.md#error-pages)の節を参照してください。

エラーページにタイトルやその他のメタデータを設定する方法の詳細については、headメタデータガイドの[エラーページ](head.md#error-pages)の節を参照してください。

<a name="customizing-the-error-handler"></a>
## エラーハンドラのカスタマイズ

アプリケーションがエラーを報告およびレンダリングする方法をカスタマイズするには、`bootstrap/app.go`の`Errors`オプションを設定します。`web.Errors`の各フィールドは省略可能なので、必要なものだけを設定できます。

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/web"
)

func Options() laravel.Options {
	return laravel.Options{
		Errors: web.Errors{
			Ignore:  ignoreError,
			Report:  reportError,
			Render:  renderError,
			Respond: finishError,
		},

		// …
	}
}
```

以下の節では、これらの関数をそれぞれ`bootstrap`パッケージで定義します。

<a name="reporting-errors"></a>
### エラーの報告

Laravelはすべてのサーバの失敗を自動的に`error`レベルでログに記録します。失敗を外部サービスにも送るには、`Report`関数を設定します。Laravelは報告された各エラーと、それが報告されたコンテキストとともにこの関数を呼びます。リクエスト中は、コンテキストは`*web.Request`そのものなので、リクエストのルートを読めます。ジョブやコマンドから`laravel.Report`が報告するエラーにはリクエストがなく、[コマンド](console.md#exit-status)、[キューに入れられたジョブ](queues.md)、[スケジュールされたタスク](scheduling.md)が失敗するエラーにもありませんが、それらもLaravelは報告します。

```go
func reportError(ctx context.Context, err error) {
	if r, ok := ctx.(*web.Request); ok {
		// エラーを r.Route().Name でタグ付けする
	}

	// エラーをエラートラッカーに送る
}
```

失敗をSentryに送るには、完全な`Report`フックの例として、ロギングガイドの[Sentry](logging.md#sentry)の節を参照してください。

Laravelは報告された各エラーのGoの`type`をログに記録します。`location`フィールドは、ハンドラまたはミドルウェアが`web.Fail`、`web.Abort`、`web.Abortf`を呼んだファイルと行を示します。

```text
level=ERROR msg="charge failed: connection refused" method=POST path=/orders location=/srv/app/handlers/orders/orders.go:42 type=*net.OpError request_id=6f1c0a9d2b3e4f5a8c7d9e0f1a2b3c4d
```

データベースクエリが失敗すると、`*db.QueryError`がスタックトレースを持つので、`location`とSentryの両方がクエリを実行した行を指します。

<a name="ignoring-errors"></a>
### エラーを無視する

想定される失敗をログとエラートラッカーに入れないようにするには、Laravelが報告すべきでない各エラーについて`Ignore`から`true`を返します。たとえば、検索サービスを別の場所で既に監視しているアプリケーションは、そのサービスのエラーを無視するかもしれません。

```go
func ignoreError(err error) bool {
	return errors.Is(err, search.ErrUnavailable)
}
```

無視したエラーも通常どおりレスポンスをレンダリングします。

<a name="rendering-errors"></a>
### エラーのレンダリング

一部のエラーを独自の方法でレンダリングするには、`Render`関数を設定します。これはリクエストとエラーを受け取り、送るレスポンスを返すか、Laravelのデフォルトのレンダリングにフォールバックする場合は`nil`を返します。Laravelはどのルートにも一致しないパスの`404`を含むすべてのエラーで、エラー自身の[`Respond`メソッド](#errors-that-build-their-own-response)より前に`Render`を呼びます。

たとえば、ブログが独自のドメインへ移った場合、この関数は古い`/blog/`のアドレスを新しいドメインへリダイレクトし、それ以外のエラーはLaravelに任せます。

```go
func renderError(r *web.Request, err error) *web.Response {
	if web.StatusOf(err) == http.StatusNotFound && strings.HasPrefix(r.URL.Path, "/blog/") {
		return web.Redirect("https://blog.example.com" + strings.TrimPrefix(r.URL.Path, "/blog"))
	}

	return nil
}
```

Laravelは`Render`が返すレスポンスをそのまま送るので、エラーを示すときは`WithStatus`でそのステータスを設定してください。そうしないとレスポンスは`200 OK`になります。`Render`が独自のページを組み立てるときは、エラーを`err.Error()`ではなく`web.PublicMessage(r, err)`で表示してください。そうすればページにコンテキストが含まれず、デバッグモード外の失敗には"Server Error"と表示されます。

アプリケーションがInertiaを使用している場合、CSRFトークンが期限切れになったときにメッセージ付きでユーザーをフォームへリダイレクトするために、`middleware.ErrCSRFTokenMismatch`と合わせて`Render`を使うこともできます。詳しくは、Inertiaガイドの[期限切れページ](inertia.md#expired-pages)の節を参照してください。

<a name="adjusting-every-error-response"></a>
### すべてのエラーレスポンスを調整する

レンダリングされたすべてのエラーレスポンスを変更するには、`Respond`関数を設定します。これはリクエスト、レンダリングされたレスポンス、エラーを受け取り、`Render`がレスポンスを組み立てた場合でもLaravelが組み立てた場合でも、送るレスポンスを返します。たとえば、この関数はブラウザとプロキシがエラーページをキャッシュするのを防ぎます。

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	return res.WithHeader("Cache-Control", "no-store")
}
```

<a name="formatting-json-error-responses"></a>
### JSONエラーレスポンスの書式

APIがすべてのエラーに共通のスキーマ（RFC 7807 Problem Detailsなど）に従うことを求める場合は、`Respond`で`web.PublicMessage`と`res.WithBody`を使います。`PublicMessage`を呼ぶと、開発者向けのコンテキストやデバッグモード外での内部失敗の詳細を含まない、クライアントに安全なメッセージが得られ、`WithBody`はステータスコードや`Retry-After`のようなヘッダを保ちながらボディを置き換えます。

```go
func finishError(r *web.Request, res *web.Response, err error) *web.Response {
	if !r.ExpectsJSON() {
		return res
	}

	body := map[string]any{
		"type":   "about:blank",
		"title":  http.StatusText(res.Status),
		"status": res.Status,
		"detail": web.PublicMessage(r, err),
	}
	if invalid, ok := errors.AsType[*web.InputError](err); ok {
		body["errors"] = invalid.Fields
	}

	return res.WithBody(web.JSON(body)).WithHeader("Content-Type", "application/problem+json")
}
```

特定のルートでのみレンダリングされたエラーを検査または再整形するには、ルートミドルウェア内で`res.Cause()`を呼びます。これはLaravelの組み込みエラーレスポンスを生成したエラーを返し、通常のレスポンスには`nil`を返します。一致しない`404`と`405`のリクエストはルートミドルウェアをスキップするので、API全体で1つの書式を使いたい場合は`Errors.Respond`を選んでください。

<a name="keeping-input-out-of-old-input"></a>
### 入力を以前の入力に含めない

無効なフォームがリダイレクトして戻るとき、Laravelは送信されたフィールドを[以前の入力](validation.md#errors-and-old-input)としてセッションにフラッシュします。Laravelは`password`、`password_confirmation`、`current_password`を決してフラッシュしません。その他の機密フィールドを除外するには、ネストしたフィールドに"ドット"記法を使って`DontFlash`フィールドに列挙します。

```go
Errors: web.Errors{
	DontFlash: []string{"ssn", "card.number", "card.cvc"},
},
```

Laravelは、[リダイレクト](responses.md#redirecting-with-flashed-session-data)で`WithInput`を使って自分で入力をフラッシュするときも、これらのフィールドを省きます。

<a name="errors-from-packages"></a>
### パッケージからのエラー

パッケージは、パッケージの`Register`メソッドで`app.Errors`に`web.Errors`を渡すことで独自のエラーを設定します。アプリケーションの`Errors`オプションはすべてのパッケージの後に適用されるので、`Render`はパッケージのものより先に実行され、`Respond`は最後にレスポンスを見ます。パッケージでのエラーの登録の詳細については、パッケージ開発ガイドの[エラー](packages.md#errors)の節を参照してください。

<a name="inspecting-errors"></a>
### エラーを検査する

エラーハンドラの関数内とテストでは、次の関数でエラーを検査できます。

| 関数 | 返すもの |
| --- | --- |
| `web.StatusOf(err)` | エラーが応答するステータス（`402`など）。ステータスを選ばないエラーの場合は`500`。 |
| `web.PublicMessage(r, err)` | エラーのレスポンスがユーザーに表示するメッセージ。 |
| `errors.Is(err, billing.ErrBelowMinimum)` | エラーが`billing.ErrBelowMinimum`であるか、またはそれをラップしているか。 |
| `errors.AsType[*billing.DeclinedError](err)` | 元になる`*billing.DeclinedError`（ある場合）。 |
| `err.Error()` | そのメッセージ全体（ラップしたコンテキストも含む）。 |

<a name="testing-errors"></a>
## エラーのテスト

[HTTPテスト](testing.md)では、各レスポンスがレンダリング元のエラーを保持するので、HTMLのテキストを照合する代わりにエラーを直接アサートできます。`AssertError`でレンダリングされたエラーを`errors.Is`で確認し、`AssertReportedWhere`でリクエストが指定した型のエラーを報告したこと（`r.Report`に渡したものも含む）を確認し、`AssertNothingReported`で失敗がまったく報告されなかったことを検証します。

```go
package feature_test

import (
	"fmt"
	"net/http"
	"net/url"
	"strings"
	"testing"

	"go.laravel.com/httpclient"
	"go.laravel.com/httpclienttest"
	"go.laravel.com/model"

	"app/billing"
	"app/models"
	"app/tests"
)

func TestASmallChargeIsRejected(t *testing.T) {
	client := tests.New(t)

	client.Post("/checkout", url.Values{"amount": {"10"}}).
		AssertStatus(http.StatusUnprocessableEntity).
		AssertError(billing.ErrBelowMinimum).
		AssertNothingReported()
}

func TestProductsShowWithoutRecommendations(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).
		Respond("recommendations.example.com/*", httpclienttest.FailedConnection())

	product := models.Product{Name: "Desk lamp"}
	if err := model.Create(client.Context(), &product); err != nil {
		t.Fatal(err)
	}

	client.Get(fmt.Sprintf("/products/%d", product.ID)).
		AssertOK().
		AssertReportedWhere(func(err *httpclient.ConnectionError) bool {
			return strings.HasPrefix(err.URL, "https://recommendations.example.com/")
		})
}
```

`AssertReportedWhere`は、`errors.AsType`がするように、その関数が受け取る型の報告されたエラーを見つけ、関数が`true`を返すと通ります。レスポンスがレンダリング元にしたエラーの型とフィールドを確認するには、`AssertErrorWhere`を使います。報告されたエラーを`errors.Is`で確認するには`AssertReported`を、報告すべきでないエラーには`AssertNotReported`を使います。

```go
client.Post("/checkout", url.Values{"card": {"4000000000000002"}}).
	AssertErrorWhere(func(err *billing.DeclinedError) bool {
		return err.Reason == "insufficient funds"
	}).
	AssertNotReported(billing.ErrBelowMinimum)
```

テストが`client.Attempt`で実行するジョブなどから、`laravel.Report`がリクエストの外でエラーを報告する場合、そのエラーを保持するレスポンスはありません。代わりにテストクライアントの`AssertReported`を呼びます。これはテスト中にアプリケーションが報告したすべてのエラーを記録します。

```go
client.Attempt(jobs.PublishPost{PostID: post.ID}).AssertSucceeded()
client.AssertReported(search.ErrUnavailable)
```

テスト中のアプリケーションはデバッグモードで実行され、テストへログを記録するので、予期しない`500`でリクエストが失敗したときは、テストの出力がその原因のエラーを表示します。
