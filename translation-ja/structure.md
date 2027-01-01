# ディレクトリ構造

- [イントロダクション](#introduction)
- [ルートディレクトリ](#the-root-directory)
    - [`resources`ディレクトリ](#the-resources-directory)
    - [`storage`ディレクトリ](#the-storage-directory)
    - [`tests`ディレクトリ](#the-tests-directory)
- [アプリケーションのパッケージ](#your-applications-packages)
    - [アプリケーションの設定](#configuring-your-application)
    - [ルート、ハンドラ、ミドルウェア](#routes-handlers-and-middleware)
    - [モデル](#models)
    - [サービスと設定](#services-and-settings)
    - [コンソールコマンドとスケジュール](#console-commands-and-the-schedule)
    - [イベントとリスナ](#events-and-listeners)
    - [ジョブ](#jobs)
    - [独自のパッケージの追加](#adding-your-own-packages)

<a name="introduction"></a>
## イントロダクション

新しいLaravelアプリケーションには、ルート、ハンドラ、モデル、ページコンポーネントの置き場所がすでに用意されているため、あなた、チームメイト、そして一緒にコードを書くエージェントは、それぞれの部分をどこで見つけるか分かります。

作業を進めると、Gitが無視するパスがいくつか現れます。`go build`が書き出す`app`バイナリ、`node_modules/`、Viteが`public/build/`にビルドするアセット、`bootstrap/ssr/`のSSRバンドル、そして`.env`ファイルです。

<a name="the-root-directory"></a>
## ルートディレクトリ

| パス | 内容 |
| --- | --- |
| `go.mod`, `go.sum` | モジュールの名前と依存関係（Laravelを含む）。 |
| `main.go` | アプリケーションを起動して実行する、プログラムのエントリポイント。 |
| `.env` | データベースURLや暗号化キーを含む[環境設定](configuration.md#environment-configuration)。 |
| `package.json` | フロントエンドの依存関係とnpmスクリプト（`npm run dev`など）。 |
| `vite.config.ts` | プラグイン、フロントエンドのエントリポイント、`npm run check`で適用されるフォーマットとリントのルールを含むViteの設定。 |
| `database/migrations/` | アプリケーションの[データベースマイグレーション](migrations.md)。 |
| `database/schema/` | マイグレーションをスカッシュするときに`schema:dump`で生成される[スキーマダンプ](migrations.md#squashing-migrations)。 |
| `database/seeders/` | 初期データやテストデータを投入するための、アプリケーションの[データベースシーダ](seeding.md)。 |
| `database/factories/` | テストデータやシードデータを生成するための[モデルファクトリ](factories.md)。 |
| `bootstrap/`, `routes/`, `handlers/`, `models/`など | アプリケーションの[Goパッケージ](#your-applications-packages)。 |
| `resources/` | ページコンポーネント、ビュー、スタイルを含む[フロントエンドのソース](#the-resources-directory)。 |
| `public/` | `favicon.ico`や`public/build/`にあるコンパイル済みのViteバンドルなど、公開して配信される静的アセット。 |
| `storage/` | アップロードやログなど、[アプリケーションが生成するファイル](#the-storage-directory)。 |
| `bootstrap/ssr/` | `npm run build:ssr`がビルドする[サーバサイドレンダリング](inertia.md#server-side-rendering)バンドル。 |
| `tests/` | [テスト](#the-tests-directory)。 |

`go.mod`はモジュールに`app`という名前を付けるため、パッケージは`app`で始まるパスで互いをインポートします（たとえば`app/models`）。追加したディレクトリ、たとえば`billing`はパッケージ`app/billing`になります。

<a name="the-resources-directory"></a>
### `resources`ディレクトリ

`resources`ディレクトリは、Viteが`public/build/`にビルドするフロントエンドのソースと、ビューを保持します。

| パス | 内容 |
| --- | --- |
| `resources/js/app.tsx` | Inertiaを開始する、フロントエンドのエントリポイント。 |
| `resources/js/pages/` | [Inertia](inertia.md)のページコンポーネント。ハンドラは名前でページをレンダするため、`inertia.Render("Welcome", ...)`は`Welcome.tsx`をレンダします。`Error.tsx`はアプリケーションの[エラーページ](inertia.md#error-pages)をレンダします。 |
| `resources/views/app.html` | [ルートビュー](inertia.md#the-root-view)であり、すべてのページがその中にレンダされるHTMLドキュメントです。他の[ビュー](views.md)も`resources/views`に置かれます。 |
| `resources/css/app.css` | Tailwindをインポートするスタイル。 |
| `resources/resources.go` | `resources/views`をバイナリに埋め込む`Views`変数。1つのファイルとしてデプロイできます。 |

<a name="the-storage-directory"></a>
### `storage`ディレクトリ

`storage`ディレクトリはアプリケーションが書き込むファイルを保持し、Gitはその中身を無視します。`storage/app/`はアップロードなど、アプリケーションが保持するファイル用です。`public`[ディスク](filesystem.md)はファイルを`storage/app/public`に保存し、Laravelはそれらを`/storage`で[配信する](filesystem.md#the-public-disk)ため、ユーザーは`avatars/1.png`に保存されたアバターを`/storage/avatars/1.png`からダウンロードできます。`local`ディスクは非公開ファイルを`storage/app/private`に保持します。

本番環境では通常、代わりにアップロードをオブジェクトストレージに保存するため、すべてのサーバが同じファイルを参照でき、再デプロイ後もファイルが残ります。[Laravel Cloud Object Storage](filesystem.md#laravel-cloud-object-storage)は何もインストールせずにすぐ動作し、`.env`ファイルの`AWS_*`変数を埋めることで任意の[S3互換ディスク](filesystem.md#s3-compatible-disks)も使用できます。

`storage/logs/`は`daily`[ログチャンネル](logging.md#channels)のファイルを保持します。新しいアプリケーションは標準エラーにのみログを出力するため、このディレクトリは`.env`ファイルの`LOG_CHANNEL`に`daily`を追加するまで空のままです。

<a name="the-tests-directory"></a>
### `tests`ディレクトリ

`tests`ディレクトリは[テスト](testing.md)を保持します。これらは`tests/feature`にあり、`feature_test`パッケージに属するため、他のパッケージと同様にパスでアプリケーションのパッケージをインポートします（`app/models`や`app/tests`）。アプリケーションには最初から2つ用意されています。`welcome_test.go`はウェルカムページをテストし、`api_test.go`は`/api/version`ルートをテストします。`go test ./...`で実行します。これらにはPostgreSQLデータベースが必要です。[データベースのリフレッシュ](testing.md#refreshing-the-database)で説明しています。

<a name="your-applications-packages"></a>
## アプリケーションのパッケージ

コードのほとんどは、アプリケーションのルートにあるGoパッケージに置かれます。各パッケージは1種類のコードを保持します。ルートファイル用の`routes`、モデル用の`models`などです。

<a name="configuring-your-application"></a>
### アプリケーションの設定

`bootstrap/app.go`はアプリケーションを設定します。その`Options`関数はルートファイル、ビュー、[データベースドライバ](database.md#drivers)、サービスを指定し、Webルートに[セッション認証](authentication.md)と[Inertiaミドルウェア](inertia.md#the-inertia-middleware)を追加します。また、`migrations.All`や`commands.All`など、他のパッケージが保持するリストを収集します。[デフォルトミドルウェアの変更](middleware.md#customizing-the-defaults)や[エラー処理のカスタマイズ](errors.md#customizing-the-error-handler)を行うときは、必ずここに戻ることになります。

`main.go`はその設定を`laravel.Run(bootstrap.Options())`で実行します。引数なしの場合はアプリケーションを配信し、コマンド名（`laravel migrate`など）を付けた場合は、その[コンソールコマンド](console.md)を実行します。

`tests/tests.go`は同じ`Options`関数から始まるため、テストは出荷するアプリケーションを実行します。その`New`関数は`laraveltest.Env`でテスト環境の上書きを適用し、各テストに独自のデータベースを割り当てる`laraveltest.RefreshDatabase`を追加します。テストは`tests.New(t)`を呼び出すため、[テストの設定](testing.md#configuring-your-tests)で説明しているように、テスト専用の上書きとオプションはそこに追加してください。

<a name="routes-handlers-and-middleware"></a>
### ルート、ハンドラ、ミドルウェア

`routes`ディレクトリはルートファイルを保持します。ほとんどのルートは`web.go`に属し、そのルートはセッション、暗号化されたクッキー、[CSRF保護](csrf.md)、Inertiaとともに実行されます。`api.go`のルートはステートレスで、LaravelはそれらのURIの先頭に`/api`を付けるため、`api.go`の`/version`ルートは`/api/version`で応答します。`channels.go`は、プライベートおよびプレゼンス[ブロードキャストチャンネル](broadcasting.md)にサブスクライブできるユーザーを決定します。詳しくは、ルーティングガイドの[デフォルトのルートファイル](routing.md#the-default-route-files)のセクションを確認してください。

ルートは[ハンドラ](handlers.md)、つまり`handlers`にあるリクエストをレスポンスに変換する関数を指します。リソースごとに独自のパッケージを用意してください。たとえば、投稿を一覧表示、表示、保存するルートには`handlers/posts`を使い、ルートファイルでは`posts.Index`や`posts.Store`と書きます。アプリケーションには`welcome`パッケージが最初から含まれ、その`Show`ハンドラがウェルカムページをレンダします。

アプリケーションには[ミドルウェア](middleware.md)用のパッケージがありません。各ミドルウェアは、それが属する機能のパッケージに置いてください（たとえば`app/billing`の`billing.Subscribed`）。`middleware`という名前の独自パッケージを作るとLaravelの`middleware`パッケージと名前が重複するため、両方を使うすべてのファイルでインポートエイリアスが必要になります。`bootstrap/app.go`の`share`関数は、アプリケーションの名前やフラッシュされたステータスメッセージなど、すべてのページと[データを共有する](inertia.md#shared-data)。

<a name="models"></a>
### モデル

`models`ディレクトリは[モデル](models.md)を保持します。モデルはデータベーステーブルの1つを読み書きする構造体です。アプリケーションには`users`テーブル用の`User`モデルが`models/user.go`に最初から含まれ、[認証](authentication.md)がユーザーのログインに使用します。

<a name="services-and-settings"></a>
### サービスと設定

ほとんどの設定は`.env`ファイルから取得されるため、新しいアプリケーションに設定ファイルはありません。ストレージディスクの追加など、環境変数では表現できないものを変更する必要がある場合は、[Laravelの設定の変更](configuration.md#changing-laravels-configuration)で説明しているように、`bootstrap/app.go`のオプションに`Configure`関数を追加します。

ハンドラとジョブは、[独自の設定](configuration.md#your-own-settings)から一度ビルドしたサービス、たとえば決済プロバイダのクライアントを共有することがよくあります。`services/services.go`がそれらを保持します。`Services`構造体、それをビルドする`New`関数、コンテキストからそれを返す`From`関数です。構造体は空で始まります。たとえば請求クライアントを追加するには、そのフィールドを追加し、`New`でフィールドを設定します。

```go
package services

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/config"

	"app/billing"
)

type Services struct {
	Billing *billing.Client
}

func New(env *config.Env, app *laravel.App) Services {
	return Services{
		Billing: billing.NewClient(
			env.String("STRIPE_KEY"),
			env.String("BILLING_CURRENCY", "usd"),
		),
	}
}

func From(ctx context.Context) *Services {
	return laravel.ServicesOf[*Services](ctx)
}
```

ここで`app/billing`は独自のパッケージを表します。Laravelはアプリケーションをビルドするときに`New`を一度呼び出し、[ハンドラ](handlers.md#handlers-with-dependencies)は`services.From(r).Billing`でクライアントにアクセスします。`services/services.go`は依存関係の配線に専念させ、すべての実装を`services/`に置くのではなく、各統合を独自のパッケージに置いてください。サービスの整理、インポートサイクルの回避、ステートレスなドメインロジックを単純な関数に保つことについて詳しくは、[サービスガイド](services.md)を確認してください。

`services`が独自のパッケージになっているのは、`bootstrap`がハンドラとジョブをインポートするからです。ジョブがサービスにアクセスするために`bootstrap`をインポートすると、Goはインポートサイクルを拒否します。

> [!WARNING]
> すべてのリクエストが`New`でビルドしたサービスを共有するため、各サービスは複数のゴルーチンから同時に安全に使用できる必要があります。ログインユーザーなどリクエストごとの値は、サービスのフィールドに保存するのではなく、メソッドの引数として渡してください。

<a name="console-commands-and-the-schedule"></a>
### コンソールコマンドとスケジュール

`commands`ディレクトリは[コンソールコマンド](console.md#writing-commands)を保持します。`commands.go`はそれらを`All`に列挙し、`schedule.go`は[スケジュール](scheduling.md)を保持します。スケジュールには`inspire`を毎時間実行する例が最初から含まれています。

アプリケーションには、`inspire.go`にサンプルの`inspire`コマンドが最初から含まれています。`laravel inspire`を実行すると励みになる引用を出力します。これはコマンドの形を示すためのものなので、独自のコマンドを書いたら削除してかまいません。`commands.go`の`All`から`&Inspire{}`を削除し、`schedule.go`のそのエントリも削除してください。

<a name="events-and-listeners"></a>
### イベントとリスナ

`events`ディレクトリは[イベント](events.md)を保持します。イベントは、`OrderPlaced`など、アプリケーションが行ったことを表す構造体です。`listeners`ディレクトリは、それらに反応する関数を保持し、`listeners.go`はそれらを`All`に列挙します。たとえば、`SendOrderConfirmation`リスナは各顧客にレシートをメール送信します。アプリケーションには`events/example.go`に`ExampleEvent`、`listeners/example.go`に`HandleExample`リスナが最初から含まれ、独自のものを書いたら削除してかまいません。

<a name="jobs"></a>
### ジョブ

`jobs`ディレクトリは[キューに入れられたジョブ](queues.md#creating-jobs)を保持し、`jobs.go`は各ジョブタイプの値を`All`に列挙します。リストは空で始まり、`laravel make:job`は作成する各ジョブを`jobs.All`に追加します。

<a name="adding-your-own-packages"></a>
### 独自のパッケージの追加

アプリケーションが大きくなるにつれて、まだアプリケーションにパッケージがないコードを書くことになります。種類ごとに独自のパッケージを用意してください。よく使われるのは次のものです。

| パッケージ | 内容 |
| --- | --- |
| `features/` | [機能フラグ](feature-flags.md#defining-features)。 |
| `lang/` | `lang.go`がバイナリに埋め込む[翻訳](localization.md)。 |
| `mails/` | [Mailable](mail.md#writing-mailables)。 |
| `notifications/` | [通知](notifications.md#writing-notifications)。 |
| `policies/` | [認可ポリシー](authorization.md#writing-policies)。 |

パッケージには、保持するコードの種類（`util`など）ではなく、提供するもの（`billing.Charge`関数を持つ`billing`など）にちなんだ名前を付けてください。他のモジュールがアプリケーションをインポートすることはないため、`internal`ディレクトリではなくルートに置いてください。

Laravelはディレクトリを走査しないため、`bootstrap.Options`が列挙したコードだけを実行します。Mailableやポリシーは独自のコードが呼び出すため、列挙は不要です。ジョブ、リスナ、コマンド、機能フラグは、独自のパッケージにある場合でも列挙が必要です。この`FulfillOrder`ジョブは`store`パッケージにあるため、`jobs.All`はそこからそれを列挙します。

```go
// jobs/jobs.go
package jobs

import "app/store"

var All = []any{
	store.FulfillOrder{},
}
```

> [!WARNING]
> ジョブの列挙を忘れると、ディスパッチ時に追加を促すエラーが返ります。一方、リスナの列挙を忘れた場合、Laravelはそのリスナを決して呼び出さず、何の警告も出ません。
