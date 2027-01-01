# HTTPクライアント

- [イントロダクション](#introduction)
- [リクエストの作成](#making-requests)
    - [レスポンス](#responses)
    - [リクエストデータ](#request-data)
    - [ファイルの添付](#attaching-files)
    - [ヘッダ](#headers)
    - [認証](#authentication)
    - [ベースURLと再利用可能なクライアント](#base-urls-and-reusable-clients)
    - [URLパラメータ](#url-parameters)
    - [タイムアウト](#timeouts)
    - [再試行](#retries)
    - [エラー処理](#error-handling)
- [同時リクエスト](#concurrent-requests)
- [ストリーミングレスポンス](#streaming-responses)
    - [サーバ送信イベント](#server-sent-events)
- [クライアントの設定](#configuring-the-client)
    - [トランスポートオプション](#transport-options)
    - [専用クライアント](#dedicated-clients)
- [ログ](#logging)
- [テスト](#testing)
    - [レスポンスのfake](#faking-responses)
    - [レスポンスのシーケンス](#response-sequences)
    - [fakeコールバック](#fake-callbacks)
    - [ストリーミングレスポンスのfake](#faking-streamed-responses)
    - [リクエストの検査](#inspecting-requests)
    - [はぐれリクエスト](#stray-requests)

<a name="introduction"></a>
## イントロダクション

ほとんどのアプリケーションは他のサービスのAPIを呼び出します。たとえば、ユーザーのGitHubプロフィールを取得したり、決済プロバイダを通じてカードに課金したり、顧客のWebhookに投稿したりします。LaravelのHTTPクライアントは、すべてのリクエストにタイムアウトを設定し、指示すればリクエストを再試行し、失敗を`web.Fail`で返せるエラーに変換します。テストではすべてのレスポンスをfakeできるため、テストスイートがネットワークに触れることはありません。

クライアントは`httpclient`パッケージにあり、`net/http`上に構築されています。

<a name="making-requests"></a>
## リクエストの作成

リクエストを送るには、コンテキストとURLを指定して`Get`、`Post`、`Put`、`Patch`、`Delete`、または`Head`を呼び出します。たとえば次のハンドラはGitHubプロフィールを取得します。

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Get(r, "https://api.github.com/users/taylorotwell")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

リクエストを送ると、レスポンスボディ全体が読み込まれます。ステータスに関係なくレスポンスが返るため、`404`や`500`はエラーになりません。エラーがnon-nilになるのは、リクエストを送信できなかったか、レスポンスをまったく受け取れなかった場合だけです。失敗したステータスをエラーとして扱うには、[エラー処理](#error-handling)の節を参照してください。その他のHTTPメソッドには`Send(ctx, method, url)`を使用します。

リクエストはハンドラ、コンソールコマンド、キューに入れられたジョブ、リスナから送信できます。コンテキストがアプリケーションのクライアントを運ぶので、[設定](#configuring-the-client)とテストの[fake](#testing)はすべてのリクエストに適用されます。ハンドラは`r`を渡し、ジョブ、リスナ、コマンドは受け取った`ctx`を渡します。自分でゴルーチン内で処理を実行する場合は、[`task.Run`](tasks.md#running-work-concurrently)を使用し、それが渡す`ctx`で各リクエストを送信してください。

<a name="responses"></a>
### レスポンス

`*httpclient.Response`はレスポンスの`Status`、`Header`、`Body`、最終的な`URL`をフィールドとして保持します。レスポンスを検査するための次のメソッドもあります。

| メソッド | 戻り値 |
| --- | --- |
| `Successful()` | ステータスが2xxかどうか |
| `Redirect()` | ステータスが3xxかどうか |
| `Failed()` | ステータスが4xxまたは5xxかどうか |
| `ClientError()`, `ServerError()` | ステータスが4xx、または5xxかどうか |
| `Text()` | ボディを文字列として返す |
| `JSON[T]()` | デコードされた値、ボディが`T`に適合するJSONでない場合はエラー |
| `EnsureSuccessful()` | ステータスが2xxでない場合に`*StatusError` |

JSONボディを読むには、自分で定義した構造体にデコードします。構造体のフィールドに`json`タグを付けてください。Laravelは`encoding/json/v2`でJSONをデコードし、名前を完全一致で照合するためです。フィールドを1つか2つだけ必要な場合は、代わりに`map[string]any`にデコードしてもかまいません。

```go
type GitHubUser struct {
	Login string `json:"login"`
	Name  string `json:"name"`
}

user, err := res.JSON[GitHubUser]()
if err != nil {
	return web.Fail(err)
}

raw, err := res.JSON[map[string]any]()
if err != nil {
	return web.Fail(err)
}

name := raw["name"]
```

2xxのJSONレスポンスを期待し、ヘッダやステータスコードを自分で検査する必要がない場合は、`GetJSON`、`PostJSON`、`PutJSON`、`PatchJSON`、または`DeleteJSON`を呼び出します。各メソッドは2xx以外のステータスで`*StatusError`で失敗し、ボディをターゲットの型にデコードします。

```go
user, err := httpclient.Token(token).
	GetJSON[GitHubUser](r, "https://api.github.com/user")
```

<a name="request-data"></a>
### リクエストデータ

ほとんどのAPIはJSONを受け取ります。JSONボディを送るには`JSON`を使用します。`encoding/json/v2`がエンコードできる任意の値を受け取ります。

```go
res, err := httpclient.JSON(map[string]string{"name": "Steve", "role": "Network Administrator"}).
	Post(r, "https://example.com/users")
```

クエリパラメータを追加するには、個々のパラメータに`QueryParam`をチェーンするか、`Query`に`url.Values`を渡します。各呼び出しは、URLにすでにあるパラメータの後にそのパラメータを追加します。

```go
res, err := httpclient.QueryParam("name", "Taylor").
	QueryParam("page", "2").
	Get(r, "https://example.com/users")
```

JSONの代わりにフォームを送るには`Form`を使用します。任意のコンテンツタイプの生ボディには`Body`を使用します。ファイル全体をメモリに読み込まずにディスクからファイルを送るには`BodyFile`を使用します。これは相対パスをアプリケーションのベースパスから解決します。

```go
res, err := httpclient.Form(url.Values{"name": {"Sara"}, "role": {"Privacy Consultant"}}).
	Post(r, "https://example.com/users")

res, err = httpclient.Body([]byte("Remember the milk."), "text/plain").
	Put(r, "https://example.com/notes/1")

res, err = httpclient.BodyFile("storage/app/backup.zip", "application/zip").
	Put(r, "https://example.com/backups/latest")
```

<a name="attaching-files"></a>
### ファイルの添付

APIによっては、保存するレポートや処理する画像など、ファイルを受け取ります。ファイルをマルチパートフォームとしてアップロードするには、`Attach`にフォームフィールド名と`httpclient.Attachment`を渡します。クライアントは`Form`のフィールドもファイルと一緒に送信します。

```go
res, err := httpclient.Attach("report", httpclient.AttachFile("storage/app/reports/q3.pdf")).
	Form(url.Values{"quarter": {"Q3"}}).
	Post(r, "https://example.com/reports")
```

`httpclient.AttachFile`はディスクからファイルをストリームし、相対パスをアプリケーションのベースパスから解決します。`httpclient.AttachData(data, "avatar.png")`はメモリにすでにあるバイト列を、指定したファイル名で送信します。クライアントはファイル名から各ファイルのコンテンツタイプを推測します。別の名前やコンテンツタイプを送るには、`As`と`WithMime`を使用します。

```go
httpclient.AttachFile("storage/app/exports/1234.tmp").As("export.csv").WithMime("text/csv")
```

ユーザーがアップロードしたファイルを転送するには、アップロードの`Attachment()`を添付します。添付ファイルはユーザーが付けたファイル名と、ファイルのバイトから判明するコンテンツタイプを保持します。たとえば次のハンドラは、アップロードされた写真をストレージサービスへ送ります。

```go
type PhotoForm struct {
	Photo *web.Upload `json:"photo"`
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[PhotoForm]()
	if err != nil {
		return web.Fail(err)
	}

	_, err := httpclient.EnsureSuccessful().
		Attach("photo", form.Photo.Attachment()).
		Post(r, "https://storage.example.com/photos")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

アップロードされたファイルは、キューに入れられたジョブや`r.Background`ではなくハンドラ内で転送してください。Laravelがレスポンス送信後にアップロードを[削除する](requests.md#keeping-uploaded-files)ためです。

<a name="headers"></a>
### ヘッダ

APIの多くは、テナントや冪等キーなど専用のヘッダを求めます。ヘッダを追加するには`Header`を使用します。複数を一度に追加するには`Headers`を使用します。各ヘッダは同じ名前の以前のヘッダを置き換えます。

```go
res, err := httpclient.Headers(map[string]string{"X-Tenant": "acme", "X-Locale": "en"}).
	Header("Idempotency-Key", "user-1234").
	JSON(map[string]string{"name": "Taylor"}).
	Post(r, "https://example.com/users")
```

返してほしいコンテンツタイプを伝えるには`Accept`、JSONなら`AcceptJSON`を使用します。

```go
res, err := httpclient.AcceptJSON().Get(r, "https://example.com/users")

res, err = httpclient.Accept("text/csv").Get(r, "https://example.com/reports/monthly")
```

<a name="authentication"></a>
### 認証

ほとんどのAPIは各リクエストにキーまたはトークンを求めます。`Authorization`ヘッダ（`Authorization: Bearer <token>`）でベアラートークンを送るには、`Token`を使用します。

```go
res, err := httpclient.Token("your-token").Get(r, "https://api.github.com/user")
```

APIがHTTPベーシック認証を使う場合は、ユーザー名とパスワードを`BasicAuth`に渡します。

```go
res, err := httpclient.BasicAuth("taylor@laravel.com", "secret").Get(r, "https://example.com/user")
```

APIが独自のヘッダでキーを期待する場合は、`Header`でヘッダを送信します。

```go
res, err := httpclient.Header("X-Api-Key", "your-api-key").Get(r, "https://api.example.com/events")
```

DiscordやSlackの受信Webhookなど、シークレットをURLパスに直接含めるサービスもあります。`RedactURL`を呼び出すと、トレース、デバッグログ、エラーメッセージはパスを記録せず、URLのスキームとホスト（`https://discord.com`など）だけを保持します。

```go
_, err := httpclient.RedactURL().JSON(message).EnsureSuccessful().Post(r, webhookURL)
```

本番アプリケーションでは、キーやトークンをソースコードに含めないでください。`services.New`で[独自の設定](configuration.md#your-own-settings)から各キーを読み取り、アプリケーションのサービスに保存します。

```go
// services/services.go
type Services struct {
	GitHubToken string
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{GitHubToken: env.String("GITHUB_TOKEN")}
}
```

ハンドラは[`services.From(r)`](handlers.md#handlers-with-dependencies)でトークンを読み取ります。

```go
package profiles

import (
	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).GitHubToken).Get(r, "https://api.github.com/user")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

<a name="base-urls-and-reusable-clients"></a>
### ベースURLと再利用可能なクライアント

同じAPIを複数の場所から呼び出す場合は、クライアントを一度設定します。各オプションは新しいクライアントを返し、呼び出した元のクライアントを変更しないので、設定済みのクライアントは、そのAPIへのすべてのリクエストの出発点となるテンプレートになります。クライアントはゴルーチン間で共有しても安全なので、[サービス](services.md)でベースURL、トークン、エラー処理を設定して一度作成できます。

```go
// services/services.go
type Services struct {
	GitHub *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		GitHub: httpclient.BaseURL("https://api.github.com").
			Token(env.String("GITHUB_TOKEN")).
			AcceptJSON().
			EnsureSuccessful(),
	}
}
```

テンプレートは`httpclient.New`ではなく、ここでの`BaseURL`のように`httpclient`パッケージの関数から開始してください。そうするとテンプレートのリクエストは、送信時に使ったコンテキスト内のアプリケーションのクライアントを通るので、[テスト](#testing)で引き続きfakeできます。

ハンドラでは、ベースURLに対して解決される相対URLでテンプレートからリクエストを送ります。

```go
func Dashboard(r *web.Request) *web.Response {
	github := services.From(r).GitHub

	user, err := github.Get(r, "/user")
	if err != nil {
		return web.Fail(err)
	}

	repos, err := github.Query(url.Values{"per_page": {"100"}}).Get(r, "/user/repos")
	if err != nil {
		return web.Fail(err)
	}

	// …
}
```

<a name="url-parameters"></a>
### URLパラメータ

ユーザー入力を`fmt.Sprintf`でURLに組み込まないでください。`../admin`のような値がリクエストするパスを変えてしまうためです。代わりにURLに`{name}`プレースホルダを書き、`URLParameters`に各プレースホルダ名とその値を続けて渡します。クライアントは各値を単一のパスセグメントとしてエンコードします。

```go
res, err := httpclient.URLParameters("owner", "laravel", "repo", "framework").
	Get(r, "https://api.github.com/repos/{owner}/{repo}")
```

値をエンコードせずに挿入する（ベースURL全体など）には、`{+name}`と書きます。たとえば、`{+api}/users`に`"api", "https://api.example.com/v2"`を渡すと`https://api.example.com/v2/users`をリクエストします。

<a name="timeouts"></a>
### タイムアウト

遅いサービスでユーザーを永遠に待たせるべきではありません。デフォルトでは、リクエストはレスポンス全体を最大30秒待ち、接続を最大10秒待ちます。1つのリクエストの制限を変えるには、`Timeout`を使用します。

```go
res, err := httpclient.Timeout(3*time.Second).Get(r, "https://example.com")
```

タイムアウトしたリクエストは`*httpclient.ConnectionError`を返し、その`Timeout()`メソッドは`true`を返します。接続を待つ時間を変更するには`ConnectTimeout`を使用します。リクエストはコンテキストが終了したとき（たとえば訪問者がページを離れたとき）にも停止します。すべてのリクエストのデフォルトを変更するには、[クライアントを設定](#configuring-the-client)します。

<a name="retries"></a>
### 再試行

サービスは一時的に失敗することがあり（デプロイ中や高負荷時など）、同じリクエストが1秒後に成功することもあります。接続できないとき、または2xx以外のステータスを受け取ったときにリクエストを再試行するには、`Retry`を使用します。`Retry`には試行回数と、その間の待機時間を渡します。複数の待機時間を渡した場合、クライアントは順番に使い、最後の待機時間を繰り返します。

```go
res, err := httpclient.JSON(map[string]string{"event": "order.shipped"}).
	Retry(3, 100*time.Millisecond).
	Post(r, "https://example.com/webhooks")

res, err = httpclient.Retry(
	5,
	100*time.Millisecond,
	200*time.Millisecond,
	400*time.Millisecond,
	800*time.Millisecond,
).Get(r, "https://example.com")
```

すべての試行が失敗した場合、リクエストは最後の試行のエラーを返します。

レート制限中や過負荷のサービスは、いつ再試行すべきかを伝えることがよくあります。`429`または`503`レスポンスに`Retry-After`ヘッダ（秒数または日付）がある場合、クライアントはその待機時間がリクエストの[タイムアウト](#timeouts)または`TotalTimeout`の範囲内に収まる限り、次の試行前に少なくともその時間だけ待ちます。そうでない場合、クライアントは再試行を停止しレスポンスのエラーを返すので、そのエラーを処理したり後で再試行したりできます。

各試行には独自の[タイムアウト](#timeouts)があるため、何度も再試行するとページを想定よりずっと長く待たせてしまいます。試行回数とその間の待機時間をまとめて制限するには、`TotalTimeout`を使用します。

```go
res, err := httpclient.Timeout(2*time.Second).
	Retry(5, 200*time.Millisecond, 400*time.Millisecond, 800*time.Millisecond).
	TotalTimeout(5*time.Second).
	Get(r, "https://api.github.com/users/taylorotwell")
```

`TotalTimeout`が5秒の場合、残りが3秒なら3秒の`Retry-After`を尊重します。各試行には2秒しかかからない場合でもです。`Retry-After`が24時間の場合は、すぐにエラーを返します。

一部の失敗だけを再試行するには、`RetryWhen`を使用します。その関数は失敗した試行のエラーと、1から数えた試行番号を受け取ります。たとえば、次のリクエストは接続できない場合だけ再試行します。

```go
res, err := httpclient.Retry(3, 100*time.Millisecond).
	RetryWhen(func(err error, attempt int) bool {
		_, unreachable := errors.AsType[*httpclient.ConnectionError](err)

		return unreachable
	}).
	Get(r, "https://example.com")
```

> [!WARNING]
> 再試行は同じリクエストを再送信します。読み取りや冪等キー付きの決済など、繰り返しても安全なリクエストのみ再試行してください。

<a name="error-handling"></a>
### エラー処理

4xxや5xxレスポンスはそれ自体ではエラーではありません。ただし通常は、成功レスポンスなしにコードを続行できません。失敗したステータスをエラーとして扱うには、クライアントで`EnsureSuccessful`を呼び出します。すると送信は2xx以外のステータスで`*httpclient.StatusError`を返します。

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")
```

すでに検査したレスポンスに対して`res.EnsureSuccessful()`を呼び出すこともできます。クライアントは次のエラーを返します。

| エラー | 発生する場合 |
| --- | --- |
| `*httpclient.ConnectionError` | ホストに到達できない、TLSが失敗した、またはリクエストがタイムアウトしたためレスポンスが届かなかった |
| `*httpclient.StatusError` | `EnsureSuccessful`または`Retry`でステータスが2xx以外だった。その`Response`フィールドはレスポンスを保持する |
| `*httpclient.DecodeError` | `JSON`がボディを指定した値にデコードできなかった |
| その他のエラー | リクエストを送信できなかった（たとえば、無効なURLやヘッダ） |

タイムアウトや存在しないユーザーなど特定の失敗を処理するには、`errors.As`でエラーを照合します。

```go
res, err := httpclient.EnsureSuccessful().Get(r, "https://api.github.com/users/taylorotwell")

var failed *httpclient.ConnectionError
var status *httpclient.StatusError
switch {
case errors.As(err, &failed) && failed.Timeout():
	// …
case errors.As(err, &status) && status.Response.Status == http.StatusNotFound:
	// …
case err != nil:
	return web.Fail(err)
}
```

ハンドラが`web.Fail(err)`を返すと、Laravelはエラーを[報告](errors.md)し、`500`で応答します。レポートにはURLとレスポンスボディの先頭が表示されます。

```text
httpclient: the request to https://api.example.com/users returned 404 Not Found: {"message":"Not found"}
```

<a name="concurrent-requests"></a>
## 同時リクエスト

互いに依存しない複数のレスポンスが必要なことがあります。リポジトリとその最新リリースなどです。リクエストを順番に送ると、ユーザーは各リクエストを順番に待つことになります。代わりに各リクエストの関数を[`task.Run`](tasks.md#running-work-concurrently)に渡します。これは関数を同時に実行し、すべてが返ったときに返ります。各関数は受け取った`ctx`でリクエストを送信します。

```go
package releases

import (
	"context"

	"go.laravel.com/httpclient"
	"go.laravel.com/task"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	var repo, release *httpclient.Response
	err := task.Run(r,
		func(ctx context.Context) (err error) {
			repo, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework")
			return err
		},
		func(ctx context.Context) (err error) {
			release, err = httpclient.EnsureSuccessful().
				Get(ctx, "https://api.github.com/repos/laravel/framework/releases/latest")
			return err
		},
	)
	if err != nil {
		return web.Fail(err)
	}

	// …
}
```

1つのリクエストが失敗すると、`task.Run`は他の関数のコンテキストを終了するので、まだ待っているリクエストは途中で停止し、`task.Run`は失敗したリクエストのエラーを返します。

多数のリクエストを送る場合、APIをあふれさせないために同時に実行する数を制限したいことがあります。[`task.Map`](tasks.md#limiting-how-many-run-at-once)は各項目の関数を呼び出し、指定した数まで同時に実行して、項目の順序で結果を返します。

```go
orgs := []string{"laravel", "golang", "kubernetes"}
responses, err := task.Map(
	r,
	orgs,
	5,
	func(ctx context.Context, org string) (*httpclient.Response, error) {
		return httpclient.URLParameters("org", org).Get(ctx, "https://api.github.com/orgs/{org}")
	},
)
if err != nil {
	return web.Fail(err)
}
```

<a name="streaming-responses"></a>
## ストリーミングレスポンス

リクエストを送るとボディ全体がメモリに読み込まれます。大きなダウンロードや、AIモデルが返信をストリームするような断片的に応答するAPIには、代わりに`Stream`を使用します。`Stream`はURLと同様にHTTPメソッドを受け取り、ヘッダが届き次第標準の`*http.Response`を返すので、ボディが届くそばから読めます。完了したらボディを閉じてください。

たとえば次のハンドラは、エクスポート全体をメモリに保持せずに、大きなエクスポートを[`local`ディスク](filesystem.md#streaming-large-files)に書き込みます。

```go
res, err := httpclient.EnsureSuccessful().
	Stream(r, http.MethodGet, "https://example.com/exports/orders.csv")
if err != nil {
	return web.Fail(err)
}
defer res.Body.Close()

if err := storage.Use("local").WriteStream(r, "exports/orders.csv", res.Body); err != nil {
	return web.Fail(err)
}
```

ストリームする場合、[タイムアウト](#timeouts)はボディ全体ではなく、追加のボディを待つ各待機を制限するので、送り続ける長いストリームはタイムアウトしません。ストリームが送信を止めると、次の読み取りは`*httpclient.ConnectionError`で失敗します。

<a name="server-sent-events"></a>
### サーバ送信イベント

多くのAIやリアルタイムAPIは応答を[サーバ送信イベント](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)としてストリームするので、チャットページはモデルが書くそばから各単語を表示できます。`httpclient.Events`はボディからイベントを読み取り、各イベントが完了した時点で渡します。各イベントは`Data`を保持し、その`JSON`メソッドがデータをデコードします。

たとえば次のハンドラはOpenAIに俳句を求め、返信の各部分を独自の[イベントストリーム](responses.md#event-streams)としてブラウザに渡します。ハンドラはイベントが送信される前に返るので、`web.StreamEvents`に渡す関数が返信完了後にOpenAIのボディを閉じます。

```go
package chat

import (
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/web"

	"app/services"
)

type completionChunk struct {
	Choices []struct {
		Delta struct {
			Content string `json:"content"`
		} `json:"delta"`
	} `json:"choices"`
}

func Show(r *web.Request) *web.Response {
	res, err := httpclient.Token(services.From(r).OpenAIKey).
		JSON(map[string]any{
			"model":    "gpt-6.2-sol",
			"stream":   true,
			"messages": []map[string]string{{"role": "user", "content": "Write a haiku about Go."}},
		}).
		EnsureSuccessful().
		Stream(r, http.MethodPost, "https://api.openai.com/v1/chat/completions")
	if err != nil {
		return web.Fail(err)
	}

	return web.StreamEvents(func(send func(web.Event) error) error {
		defer res.Body.Close()

		for event, err := range httpclient.Events(res.Body) {
			if err != nil {
				return err
			}
			if event.Data == "[DONE]" {
				return nil
			}

			chunk, err := event.JSON[completionChunk]()
			if err != nil || len(chunk.Choices) == 0 {
				continue
			}

			if err := send(web.Event{Data: chunk.Choices[0].Delta.Content}); err != nil {
				return err
			}
		}

		return nil
	})
}
```

<a name="configuring-the-client"></a>
## クライアントの設定

アプリケーションが送信するすべてのリクエストは、`httpclient.Get`から始まるものもサービスのテンプレートから始まるものも、アプリケーションのクライアントを通ります。1つのクライアントを共有することで、アプリケーション全体のリクエストが接続、デフォルトのタイムアウト、フックを再利用できます。クライアントは次のデフォルトで始まり、ほとんどのアプリケーションに適しています。

| 設定 | デフォルト |
| --- | --- |
| タイムアウト | 30秒 |
| 接続タイムアウト | 10秒 |
| リダイレクト | 最大10回 |
| `User-Agent` | `Laravel-Go/`とフレームワークのバージョン |

すべてのリクエストでこれらの設定を変更するには、`bootstrap/app.go`の`laravel.Options`で`HTTP`を設定します。関数はLaravelのクライアントを受け取り、アプリケーションが使うクライアントを返します。

```go
HTTP: func(client *httpclient.Client) *httpclient.Client {
	return client.
		Timeout(10 * time.Second).
		ConnectTimeout(5 * time.Second).
		UserAgent("Acme/1.0").
		BeforeSending(func(req *http.Request) error {
			req.Header.Set("X-Tenant", "acme")

			return nil
		}).
		AfterResponse(func(res *httpclient.Response) {
			slog.Debug("API response", "status", res.Status)
		})
},
```

返すクライアントは`httpclient.New`からではなく、受け取ったクライアントから構築してください。そうすればテストで引き続きそのリクエストをfakeできます。

フックを使うと、クライアントを通るすべてのリクエストとレスポンスを検査または変更できます。`BeforeSending`フックは追加した順に、各試行の送信前に実行され、エラーを返すフックはリクエストを失敗させます。`AfterResponse`フックは、再試行された各試行へのレスポンスやテストのfakeレスポンスを含む、返ってきたすべてのレスポンスを見ます。フックがボディに署名する場合は、`req.GetBody`でボディを読んでください。そうすればリクエストに送信するボディが残ります。

`BeforeSending`フックを1つのAPIだけに適用したい場合（認証情報を追加するフックなど）は、リクエストを変更する前にリクエストのURLを確認します。

```go
client.BeforeSending(func(req *http.Request) error {
	if req.URL.Host == "api.example.com" {
		req.Header.Set("Authorization", "Bearer secret")
	}

	return nil
})
```

<a name="transport-options"></a>
### トランスポートオプション

APIがプロキシ、プライベート認証局、クライアント証明書などの接続オプションを必要とする場合は、`Transport`にそれらのオプションを設定した独自の`*http.Transport`を渡します。`Transport`は、メトリクスを記録するものなど、別のものをラップする任意の`http.RoundTripper`も受け取ります。クライアントのリダイレクト追跡方法を変更するには、`CheckRedirect`にポリシーを渡します。これは`http.Client`の`CheckRedirect`フィールドと同様に動作します。リダイレクトを追跡しない場合、`http.ErrUseLastResponse`を返します。

```go
transport := http.DefaultTransport.(*http.Transport).Clone()
transport.TLSClientConfig = &tls.Config{RootCAs: pool}

api := httpclient.Transport(transport).CheckRedirect(func(*http.Request, []*http.Request) error {
	return http.ErrUseLastResponse
})
```

独自のトランスポートを持つクライアントは、アプリケーションの他のリクエストとは別に独自の接続を保持します。

<a name="dedicated-clients"></a>
### 専用クライアント

単一の連携に、独自の`User-Agent`やより長いタイムアウト、プライベート証明書、すべてのリクエストには設定したくないリダイレクトポリシーが必要なことがあります。その場合は`httpclient`パッケージの関数から専用クライアントを構築し、その連携のリクエストをそこから送信します。

独自のトランスポートを持つクライアントは独自の接続を保持するので、各ハンドラ内で構築しないでください。代わりに[サービス](services.md)で一度構築し、必要な場所で読み取ります。

```go
// services/services.go
type Services struct {
	Reports *httpclient.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Reports: httpclient.BaseURL("https://reports.example.com").
			Timeout(60 * time.Second).
			UserAgent("Acme Reports/1.0").
			EnsureSuccessful(),
	}
}
```

```go
func Monthly(r *web.Request) *web.Response {
	res, err := services.From(r).Reports.Get(r, "/monthly")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Text())
}
```

専用クライアントを通るリクエストでも、[テスト](#testing)では引き続きfakeされます。

<a name="logging"></a>
## ログ

各リクエストは、そのメソッド、URL、ステータス、`duration_ms`、または失敗したエラーを表示する`debug`行をログに記録します。これらの行を見るには、`LOG_LEVEL=debug`を設定します。ログとエラーメッセージ内のURLは、認証情報とクエリ文字列（APIキーが現れやすい）を省略します。

[トレースをエクスポート](tracing.md#traces-across-services)すると、各リクエストとその再試行は1つのスパンを形成します。各試行はW3Cの`traceparent`ヘッダを送るので、呼び出すサービスはトレースに参加できます。

<a name="testing"></a>
## テスト

<a name="faking-responses"></a>
### レスポンスのfake

テストは別のサービスを待ったり実際のカードに課金したりすべきではありません。`httpclienttest.New`はテストのアプリケーションにfakeをインストールします。fakeはネットワークに触れずにアプリケーションのリクエストに応答し、各リクエストを記録してアサーションで使えるようにします。デフォルトでは、すべてのリクエストが空の`200`を受け取ります。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/httpclienttest"

	"app/tests"
)

func TestShowsAGitHubProfile(t *testing.T) {
	client := tests.New(t)
	github := httpclienttest.New(client)

	client.Get("/profile").AssertOK()

	github.AssertSentCount(1)
}
```

各テストのアプリケーションは独自のfakeを持つので、並行実行されるテストがfakeを共有することはありません。1つのアプリケーションはfakeを1つだけ受け取り、同じテストクライアントに対して`httpclienttest.New`を2回呼び出すとテストが失敗します。そのため、その単一のfakeにテストが呼び出す各APIのパターンを与えてください。fakeはテスト自身が`client.Context()`で送るリクエスト（たとえばジョブの`Handle`を呼ぶ場合）にも応答します。

特定のURLをfakeするには、URLパターンを`Respond`に渡します。パターンはURLの任意の箇所に一致してよく、`*`は任意のものに一致します。各リクエストは最初に一致したパターンの応答を受け取ります。`httpclienttest.Status`、`Text`、`JSON`はレスポンスを作成し、`WithStatus`、`WithHeader`、`WithBody`はレスポンスを変更します。

```go
github := httpclienttest.New(client).
	Respond("api.github.com/users/*", httpclienttest.JSON(map[string]string{
		"login": "taylorotwell",
		"name":  "Taylor Otwell",
	})).
	Respond("api.stripe.com/*", httpclienttest.JSON(map[string]string{
		"error": "card_declined",
	}).WithStatus(402)).
	Respond("example.com/health", httpclienttest.Status(503)).
	Respond("*", httpclienttest.Text("Hello World"))
```

ホストに到達できない場合の動作をテストするには、`httpclienttest.FailedConnection()`を使用します。そのパターンに一致するリクエストは`*httpclient.ConnectionError`で失敗します。

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.FailedConnection())
```

fakeされたリクエストは実際のリクエストと同様にクライアントのフックと再試行を通りますが、再試行間は待機しません。

> [!NOTE]
> fakeはLaravelのHTTPクライアントで送信されたリクエストに応答します。独自の`http.Client`を持つSDKなど、自身でリクエストを行うライブラリはfakeしません。そのようなライブラリをテストが起動するサーバに向ける方法は、テストガイドの[依存関係の置き換え](testing.md#replacing-dependencies)の節を参照してください。

<a name="response-sequences"></a>
### レスポンスのシーケンス

再試行するコードをテストするには、URLが数回失敗してから成功することを望むことがあります。`httpclienttest.NewSequence`は各リクエストに順番に次の応答を返します。

```go
github := httpclienttest.New(client).Respond("api.github.com/*", httpclienttest.NewSequence(
	httpclienttest.FailedConnection(),
	httpclienttest.Status(503),
	httpclienttest.JSON(map[string]string{"login": "taylorotwell"}),
))
```

シーケンスを使い切ると、そのリクエストは`httpclient.ErrNotFaked`で失敗します。代わりに応答を続けるには、`WhenEmpty`に以降のすべてのリクエストへの応答を渡します。`WhenEmpty`はレスポンス、`FailedConnection()`、または[`AnswerFunc`](#fake-callbacks)を含む任意の応答を受け取ります。

```go
httpclienttest.NewSequence(httpclienttest.Text("Hello World")).
	WhenEmpty(httpclienttest.JSON(map[string]string{"error": "not_found"}).WithStatus(404))
```

<a name="fake-callbacks"></a>
### fakeコールバック

リクエストに応じて応答が変わることがあります。リクエストが送るトークンによってステータスが変わる場合などです。`httpclienttest.AnswerFunc`を使用します。その関数はリクエストを受け取り、任意の応答を返します。

```go
api := httpclienttest.New(client).Respond(
	"api.example.com/*",
	httpclienttest.AnswerFunc(func(req *httpclienttest.Request) httpclienttest.Answer {
		if req.HasHeader("Authorization", "Bearer secret") {
			return httpclienttest.Status(200)
		}

		return httpclienttest.Status(401)
	}),
)
```

関数は、アサーションが使うのと同じ[`Request`のフィールドとメソッド](#inspecting-requests)で、リクエストの任意の部分を検査できます。

<a name="faking-streamed-responses"></a>
### ストリーミングレスポンスのfake

fakeは他のリクエストと同様に`Stream`に応答します。サーバ送信イベントのストリームをfakeするには、レスポンスにイベントストリーム形式のボディを与えます。たとえば次のテストは、[チャットハンドラ](#server-sent-events)に対するOpenAIの返信をfakeします。ハンドラは返信の各部分を独自のイベントとしてブラウザに送るので、テストは各イベントの`data:`行を探します。

```go
func TestChatRepliesStream(t *testing.T) {
	client := tests.New(t)
	httpclienttest.New(client).Respond("api.openai.com/*", httpclienttest.Text(
		"data: {\"choices\":[{\"delta\":{\"content\":\"Hel\"}}]}\n\n"+
			"data: {\"choices\":[{\"delta\":{\"content\":\"lo!\"}}]}\n\n"+
			"data: [DONE]\n\n",
	).WithHeader("Content-Type", "text/event-stream"))

	client.Get("/chat").AssertOK().AssertSee("data: Hel").AssertSee("data: lo!")
}
```

<a name="inspecting-requests"></a>
### リクエストの検査

fakeはアプリケーションが送るすべてのリクエストを、各再試行も含めて記録します。`AssertSent`は各リクエストを受け取る関数を取り、少なくとも1つのリクエストに対して関数が`true`を返したときに成功します。

```go
github.AssertSent(func(req *httpclienttest.Request) bool {
	return req.Method == http.MethodPost &&
		req.URL == "https://example.com/users" &&
		req.HasHeader("X-Tenant", "acme") &&
		req.Data()["name"] == "Taylor"
})

github.AssertNotSent(func(req *httpclienttest.Request) bool {
	return strings.Contains(req.URL, "/posts")
})
github.AssertSentCount(5)
github.AssertNothingSent()
```

`*httpclienttest.Request`は`AssertSent`の関数と[fakeコールバック](#fake-callbacks)の両方で、リクエスト全体を保持します。

| フィールドまたはメソッド | 説明 |
| --- | --- |
| `Method` | HTTPメソッド（たとえば`GET`） |
| `URL` | ベースURLとクエリ文字列を含む完全なURL |
| `Header` | すべてのヘッダ（`http.Header`） |
| `HasHeader(name, value)` | ヘッダがまさにこの値で送信されたかどうか |
| `Body` | 生のボディ（`[]byte`） |
| `Data()` | JSONオブジェクトのボディまたはフォームのフィールド（`map[string]any`） |
| `JSON[T]()` | JSONボディを独自の型にデコードする |
| `Files` | マルチパートフォームに添付されたファイル |
| `HasFile(field, name)` | このフォームフィールドにこのファイル名でファイルが添付されたかどうか |

たとえば、`HasFile`でマルチパートアップロードを確認します。

```go
github.AssertSent(func(req *httpclienttest.Request) bool { return req.HasFile("report", "q3.pdf") })
```

その他の確認には、`Sent()`がすべてのリクエストを返します。`Recorded()`は各リクエストをそのfakeレスポンスとペアにします。レスポンスを受け取らなかったリクエストではnilです。

```go
recorded := github.Recorded()
if recorded[0].Response.Status != 500 {
	t.Errorf("the first request got %d", recorded[0].Response.Status)
}
```

<a name="stray-requests"></a>
### はぐれリクエスト

どのパターンにも一致しないリクエストは空の`200`を受け取ります。テストが期待するすべてのリクエストをfakeしていることを確かめるには、`PreventStrayRequests`を呼び出します。どのパターンにも一致しないリクエストは`httpclient.ErrNotFaked`で失敗し、エラーにはリクエストのメソッドとURLが示されます。

```go
github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	PreventStrayRequests()
```

テストが起動するサーバへのリクエストなど、一部のリクエストをネットワークに通すには、`AllowStrayRequests`でそのURLパターンを許可します。途中で停止したり壊れたりするストリームをテストする方法もこれです。

```go
server := httptest.NewServer(handler)
t.Cleanup(server.Close)

github := httpclienttest.New(client).
	Respond("api.github.com/*", httpclienttest.JSON(map[string]string{"login": "taylorotwell"})).
	AllowStrayRequests(server.URL + "/*")
```
