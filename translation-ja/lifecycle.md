# リクエストライフサイクル

- [イントロダクション](#introduction)
- [起動](#starting-up)
    - [アプリケーションの作成](#creating-the-application)
    - [コマンドの実行](#running-a-command)
- [リクエストの処理](#handling-a-request)
    - [カーネル](#the-kernel)
    - [グローバルミドルウェアとルーティング](#global-middleware-and-routing)
    - [ルート](#the-route)
    - [レスポンスの送信](#sending-the-response)
- [シャットダウン](#shutting-down)
- [スタートアップコードを置く場所](#where-your-startup-code-goes)

<a name="introduction"></a>
## イントロダクション

ツールの仕組みを理解すると、そのツールを自信を持って使えるようになります。このガイドでは、Laravelアプリケーションを高レベルで一通り案内します：どのように起動するのか、リクエストがハンドラに届くまでに何が起きるのか、そしてレスポンスがどのようにブラウザへ戻るのかを説明します。その過程で、サービスを構築する場所、ミドルウェアを追加する場所、エラーを処理する場所も確認できます。聞き慣れない用語があっても心配はいりません。各用語はそれを解説するガイドへリンクしており、全体をざっと把握するだけで始められます。

<a name="starting-up"></a>
## 起動

<a name="creating-the-application"></a>
### アプリケーションの作成

アプリケーションは`bootstrap/app.go`で記述します。その中で`Options`関数が`laravel.Options`の値を返します。オプションにはルート、ミドルウェア、マイグレーション、コマンド、その他の設定を並べますが、まだ何も実行されません。`main.go`の`main`関数がそれらを`laravel.Run`へ渡します。

```go
func main() {
	laravel.Run(bootstrap.Options())
}
```

アプリケーションを構築する前に、`laravel.Run`は`.env`ファイルの変数をプロセスの環境へコピーします。これにより、`os.Getenv`を呼び出すライブラリは`services.New`が実行されるとすぐにそれらを読み取れます。

テストでは、`tests/tests.go`の`tests.New`関数を通じて、同じオプションから同じアプリケーションを構築します。

アプリケーションがリクエストを処理している場合でもテストを実行している場合でも、Laravelは次の順序でアプリケーションを組み立てます。

1. **設定。** Laravelはアプリケーションのルートディレクトリを見つけ、環境と`.env`ファイルから[設定](configuration.md)を読み込み、2つ目のデータベースのように環境変数ではうまく扱えない設定のために、[`Configure`](configuration.md#changing-laravels-configuration)関数があればそれを実行します。
2. **パッケージの登録。** 各[パッケージ](packages.md)が最終的な設定を読み取り、ルート、ミドルウェア、ビュー、マイグレーション、コマンドを追加します。
3. **アプリケーションの登録。** `bootstrap/app.go`に`Register`関数を用意すると、Laravelはパッケージの後にそれを呼び出すので、`app.Env()`を使ってカスタムのストア、メーラ、キュー接続、OAuthプロバイダを追加できます。次にLaravelは[デフォルトミドルウェア](middleware.md#laravels-default-middleware)を構築し、パッケージにそのリストを修正させ、それを`Middleware`関数へ渡すので、あなたの変更が最後に来ます。`routes/`のルートファイルはパッケージのルートの後に実行されます。Laravelはまた、設定が記述する[データベース](database.md)、キャッシュ、セッション、キューを準備しますが、最初のクエリまでデータベースには接続しません。
4. **Laravelによる結果の確認。** 無効な環境変数や、同じリクエストに応答する2つのルートなどの誤りがあると、アプリケーションは停止します。Laravelはすべての問題を一度に列挙し、`laravel.Run`はそれらを出力して、アプリケーションが1つのリクエストも受け付ける前に終了します。

最後に、Laravelは`services.New`を呼び出します。これはアプリケーション自身の[サービス](services.md)（呼び出すAPIのクライアントなど）を構築します。サービスは一度だけ構築され、それ以降はすべてのリクエスト、ジョブ、コマンドがそれらを共有します。

Laravelはアプリケーションの状態をグローバル変数に一切保持しません。代わりに、実行する各リクエスト、ジョブ、コマンドの[コンテキスト](context.md)にアプリケーションを入れます。そのため、各テストは独自のルート、セッション、設定を持つ独自のアプリケーションを構築でき、他のテストと並行して実行できます。

<a name="running-a-command"></a>
### コマンドの実行

アプリケーションが構築されると、`laravel.Run`はアプリケーションのロガーをデフォルトの`slog`ロガーにし、コマンドラインからコマンド名を読み取ります。

コマンド名がなければ、`laravel.Run`は`serve`を実行し、デフォルトでは`127.0.0.1:8000`でアプリケーションを提供します。`laravel route:list`やアプリケーションが定義する[コンソールコマンド](console.md)を指定すると、`laravel.Run`は同じ設定、データベース、サービスを使って代わりにそのコマンドを実行します。

<a name="handling-a-request"></a>
## リクエストの処理

<a name="the-kernel"></a>
### カーネル

すべてのリクエストはまずLaravelのHTTPカーネルに入ります。GoのHTTPサーバは標準の`*http.Request`でアプリケーションを呼び出し、カーネルはそれを[`web.Request`](requests.md)でラップします。カーネルは、リクエストが[信頼できるプロキシ](middleware.md#trusting-proxies)を通ってきた場合にだけ、訪問者のアドレスとスキームを`X-Forwarded-*`ヘッダから読み取ります。リクエストにはログ用の[リクエストID](logging.md#request-ids)を付与し、パスから末尾のスラッシュを取り除くので、`/users/`は`/users`のルートに届きます。また、アプリケーションをリクエストの[コンテキスト](context.md#where-each-context-comes-from)に入れるので、`r`を渡すコードは設定、データベース、サービスに到達できます。

アプリケーションに`/up`のような[ヘルスルート](routing.md#the-health-route)がある場合、カーネルはこの時点で、ミドルウェアが実行される前にそれに応答します。

<a name="global-middleware-and-routing"></a>
### グローバルミドルウェアとルーティング

次に、リクエストはすべてのリクエストで実行されるグローバル[ミドルウェア](middleware.md)を通過します。これらはセキュリティヘッダを追加し、アプリケーションが提供しないホストを拒否し、CORSリクエストに応答し、フォーム入力の文字列をトリムします。ルーティングの前に実行されるため、[メソッドスプーフィング](routing.md#form-method-spoofing)によってHTMLフォームの`POST`を、ルートが期待する`PUT`や`DELETE`に変換できます。

次に、ルータがリクエストに一致するルートを見つけます。パスに一致するルートがあっても、そのどれもがリクエストのメソッドを受け付けない場合、レスポンスは`405`です。一致するルートがまったくない場合、Laravelは`public/`から一致するファイルを提供します。一致するファイルもない場合は、[フォールバックルート](routing.md#fallback-routes)がリクエストを処理するか、`404`のレスポンスになります。

<a name="the-route"></a>
### ルート

Laravelがルートを見つけると、ルートの[タイムアウト](routing.md#timeouts)が始まり、リクエストはルートのミドルウェアを通り、次にそのハンドラを通ります。

1. **ルートファイルのミドルウェアグループ。** `routes/web.go`のルートは`web`[ミドルウェアグループ](middleware.md#laravels-default-middleware)のミドルウェアを実行します。これらはクッキーを復号し、セッションを開始し、CSRFトークンを検証します。アプリケーションはさらに、セッション認証とInertiaミドルウェアを`bootstrap/app.go`の`web`グループに追加します。`routes/api.go`のルートは代わりに`api`ミドルウェアグループを実行します。
2. **ルート自身のミドルウェア。** ルートや、それを含むルートグループに[割り当てたミドルウェア](middleware.md#assigning-middleware-to-routes)で、`auth.Authenticate`などです。
3. **ハンドラ。** Laravelは最初にリクエストのボディを読み取るので、壊れていたり[大きすぎたり](routing.md#request-limits)するボディは、あなたのコードが見る前に失敗します。次に[ハンドラ](handlers.md)がアプリケーションの作業を行い、`*web.Response`を返します。

<a name="sending-the-response"></a>
### レスポンスの送信

レスポンスは逆順でルートのミドルウェアを通って外へ戻るので、各ミドルウェアはそのステータス、ヘッダ、クッキーを検査したり変更したりできます。ハンドラが`web.Fail(err)`を返すかパニックを起こすと、Laravelはまずエラーをレスポンスとして[レンダ](errors.md)します。するとルートのミドルウェアは、ハンドラが成功したときと同じように、`404`や`500`ページなどの通常のレスポンスを受け取ります。

代わりにミドルウェアが失敗したりパニックを起こしたりした場合も、Laravelはそれをエラーレスポンスに変換します。失敗した1つのリクエストがサーバを停止させることはありません。

最も外側のミドルウェアが戻ると、カーネルは登録された[`laravel.OnFinish`](context.md#finish-callbacks)コールバックを実行し、レスポンスを書き込みます。この時点でセッションは保存済みなので、[ストリームレスポンス](responses.md#streamed-responses)やファイルはそれ以降に送信を開始します。最後に、カーネルはハンドラが[`r.AfterResponse`](context.md#running-work-after-the-response)で登録した関数を実行し、リクエストをそのステータスと所要時間とともにログに記録します。

<a name="shutting-down"></a>
## シャットダウン

サーバが`SIGTERM`を受け取るか、Ctrl+Cを押すと、新しい接続の受け付けを停止し、開いている[イベントストリーム](responses.md#event-streams)を閉じ、リクエスト、[ティック](tasks.md#ticks)、[バックグラウンド処理](context.md#background-work)が完了するまで最大`SERVER_SHUTDOWN_TIMEOUT`（デフォルトでは20秒）待ってから、`RunOnShutdown`が指定されたティックを実行します。詳しくは、デプロイガイドの[グレースフルな停止](deployment.md#stopping-gracefully)のセクションを参照してください。

<a name="where-your-startup-code-goes"></a>
## スタートアップコードを置く場所

パッケージは上記の各ステップに、その`Register`メソッドを通じて参加します。このメソッドはルート、ミドルウェア、サービス、コマンドを追加し、アプリケーションが起動するときに[セットアップを確認](packages.md#checks-at-startup)できます。アプリケーションは独自のパッケージを持つ必要はありません。`bootstrap/app.go`のオプションに`Configure`、`Register`、`Middleware`、`Services`など同じフックがあり、Laravelはそれらを常にすべてのパッケージの後に適用するからです。アプリケーション自身のスタートアップコードはそこに置いてください。

公開してコミュニティと共有したいLaravelパッケージを書く場合は、`Register`を実装して、環境からパッケージの設定を読み、ルート、ミドルウェア、コマンドを追加し、アプリケーションが`bootstrap/app.go`で行うその他のことをすべて行います。[パッケージ開発ガイド](packages.md)でその方法を説明しています。
