# インストール

- [Laravel について](#meet-laravel)
- [アプリケーションの作成](#creating-an-application)
    - [Laravel CLI のインストール](#installing-the-laravel-cli)
    - [アプリケーションの作成](#creating-your-application)
    - [データベースとマイグレーション](#databases-and-migrations)
    - [アプリケーションの実行](#running-the-application)
- [本番環境での実行](#running-in-production)
    - [ヘルスチェック](#health-checks)
- [Laravel Cloud へのデプロイ](#deploying-to-laravel-cloud)
- [次のステップ](#next-steps)

<a name="meet-laravel"></a>
## Laravel について

> [!WARNING]
> Laravel for Go は現在ベータ版です。1.0 より前のリリースには、API や設定に対するブレイキングチェンジが含まれる場合があります。

Laravel for Go はフルスタック Web アプリケーションフレームワークです。すべての Web アプリケーションが必要とするルーティング、ミドルウェア、セッション、データベースツール、キュー、テストヘルパを備えているので、アプリケーションの機能に時間を使えます。

Laravel は Go の標準 `net/http` パッケージの上に直接構築されています。アプリケーションは `http.Handler` であり、各リクエストは標準の `*http.Request` を埋め込んでおり、Go エコシステムの他の部分にある標準の[ハンドラ](handlers.md#standard-handlers)や[ミドルウェア](middleware.md#standard-middleware)を使えます。`net/http` の上に、Laravel は認証やバリデーションからキュー、メール、通知、ブロードキャストまで、野心的なアプリケーションを構築するために必要なフルスタック機能を提供します。

<a name="creating-an-application"></a>
## アプリケーションの作成

最初の Laravel アプリケーションを作成する前に、マシンに Go、Node.js、Git をインストールしてください。

Laravel には Go 1.27 以降が必要です。Go をまだ持っていない場合は、[Go の Web サイト](https://go.dev/dl/) からお使いのオペレーティングシステム用のインストーラをダウンロードしてください。Go がすでにある場合は、`go version` を実行してどのリリースを持っているか確認してください。

アプリケーションのフロントエンドは Node.js でビルドされます。[Node.js の Web サイト](https://nodejs.org/en/download) から LTS リリースをダウンロードしてください。macOS と Windows 向けのグラフィカルインストーラが用意されています。ほとんどのマシンには Git がすでにインストールされています。ない場合は、[Git の Web サイト](https://git-scm.com/downloads) からダウンロードしてください。

<a name="installing-the-laravel-cli"></a>
### Laravel CLI のインストール

Laravel CLI は新しいアプリケーションを作成し、アプリケーションのコマンドを実行します。macOS と Linux では、次のコマンドでインストールします。

```shell
curl -fsSL https://laravel.com/install.sh | sh
```

Windows では、代わりに PowerShell でこのコマンドを実行します。

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

インストーラは `laravel` コマンドを `~/.laravel/bin` に置き、そのディレクトリを `PATH` に追加するので、使用する前に新しいターミナルを開いてください。CLI の新しいバージョンがリリースされると、`laravel new` がそれを伝え、更新を提案します。

#### PATH の競合の解決

[Laravel Herd](https://herd.laravel.com) や、Composer ベースの旧 Laravel インストーラも `laravel` コマンドを提供しています。いずれかをインストールしている場合は、新しいターミナルを開き、シェルが最初に見つけるバイナリを確認してください。

```shell
laravel --version
```

出力は `Laravel CLI` で始まるはずです。別のインストーラのバージョンが表示される場合、`PATH` 上で `~/.laravel/bin` より前に別のディレクトリがあります。macOS と Linux では `which -a laravel` を、Windows の PowerShell では `Get-Command laravel -All` を実行すると、`PATH` 上のすべての `laravel` バイナリを確認できます。

macOS と Linux で新しい Laravel CLI を先頭に置くには、インストーラがシェルプロファイル（`~/.zshrc` や `~/.bashrc` など）に追加した `PATH` 行を、Herd や Composer の `PATH` エントリより下に移動します。旧インストーラを Composer でインストールしていてもう必要ない場合は、`composer global remove laravel/installer` で削除することもできます。Windows では、ユーザーの `Path` 環境変数で `%USERPROFILE%\.laravel\bin` を Herd や Composer のディレクトリより上に移動します。その後、新しいターミナルを開いて `laravel --version` をもう一度実行し、確認してください。

<a name="creating-your-application"></a>
### アプリケーションの作成

次に、`laravel new` でアプリケーションを作成します。使用する言語を尋ねられたら、Go を選択してください。スクリプト内などで質問をスキップしたい場合は、`--go` を渡します。

```shell
laravel new example-app
cd example-app
```

CLI は新しいアプリケーションを `example-app` ディレクトリにダウンロードし、`.env` ファイルを作成し、フロントエンドの依存関係をインストールしてコンパイルするので、最初のコマンドはすぐに起動します。新しいアプリケーションには [Inertia](inertia.md)、React、TypeScript、Tailwind、[Vite Plus](https://viteplus.dev/) が設定済みで含まれます。

CLI はアプリケーションの暗号化キーも生成し、`.env` の `APP_KEY` として設定します。このキーは Cookie とセッションを暗号化するので、秘密に保ってください。後で変更する場合は、[キーローテーションガイド](encryption.md#rotating-your-encryption-key) に従ってください。

`.env` ファイルには、マシンとサーバの間で変わる設定（データベースの URL や API キーなど）が保存されます。秘密情報が含まれるので、ソース管理にコミットしないでください。`.env` と Laravel がそこから読み取る設定について詳しく知りたい場合は、[設定ガイド](configuration.md) を参照してください。

> [!NOTE]
> アプリケーションの Go モジュールは、プロジェクトを何と名付けても常に `app` という名前なので、独自パッケージのインポートは `app/` で始まります（例：`app/models`）。

<a name="databases-and-migrations"></a>
### データベースとマイグレーション

アプリケーションはユーザー、キューに入ったジョブ、その他のデータをデータベースに保存するので、アプリケーションを起動する前にデータベースを用意してください。新しいアプリケーションはデフォルトで PostgreSQL を使用し、クエリ、マイグレーション、テストが本番と同じように動作するよう、本番で使用する予定のデータベースと同じデータベースで開発することをおすすめします。デフォルトでは、`.env` ファイルは `laravel` という名前のローカル PostgreSQL データベースに接続します。

```ini
DATABASE_URL=postgres://postgres@127.0.0.1/laravel
```

> [!NOTE]
> PostgreSQL をローカルにまだインストールしていない場合は、[DBngin](https://dbngin.com/)（macOS と Windows）や [Postgres.app](https://postgresapp.com/)（macOS）を使うと、数クリックでローカル PostgreSQL サーバを起動できます。

PostgreSQL サーバが別のユーザー、パスワード、ポートを使っている場合は、この URL を一致するよう変更してください。この設定について詳しく知りたい場合は、データベースガイドの[設定](database.md#configuration)のセクションを参照してください。次に、アプリケーションのディレクトリで[マイグレーション](migrations.md)を実行し、`users`、`sessions`、キャッシュ、キューのテーブルを作成します。

```shell
laravel migrate
```

データベースがまだ存在しない場合、`migrate` が作成を提案します。

代わりに SQLite、MySQL、MariaDB を使っても構いません。`bootstrap/app.go` で、`Drivers` リストの `postgres.Driver` を `sqlite.Driver` または `mysql.Driver` に置き換え、`db/postgres` の代わりにそのドライバのパッケージ `go.laravel.com/db/sqlite` または `go.laravel.com/db/mysql` をインポートします。新しいアプリケーションの `go.sum` には PostgreSQL ドライバの依存関係しか含まれていないので、`go mod tidy` を実行して新しいドライバの依存関係を追加します。

```shell
go mod tidy
```

次に、`.env` をデータベースに向けます。

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

Laravel はアプリケーションが最初に接続したときに SQLite ファイルを作成します。アプリケーションのマイグレーションは、サポートされているすべてのデータベースで動作します。

<a name="running-the-application"></a>
### アプリケーションの実行

次に、`laravel dev` でアプリケーションを起動します。これはアプリケーション、[キューワーカ](queues.md#running-the-worker)、Vite Plus をまとめて起動します。

```shell
laravel dev
```

アプリケーションが起動したら、ブラウザで `http://127.0.0.1:8000` にアクセスしてウェルカムページを確認してください。`.go` ファイルや `.env` ファイルを変更すると、アプリケーションは再ビルド・再起動し、サーバが復帰するとブラウザのページが更新されます。

Vite の実行中は、フロントエンドの編集がホットリロードでブラウザに反映され、`resources/views/` の[ビュー](views.md#reloading-and-deploying-views)を編集するとページが更新されます。

アプリケーションには、[ルートを一覧表示する](routing.md#listing-your-routes) `route:list` など、独自のコンソールコマンドがあります。アプリケーションのディレクトリまたはその内側の任意のディレクトリから、`laravel` を通じて実行します。CLI は最初にアプリケーションをコンパイルし、ビルドが失敗したときにのみコンパイラの出力を表示します。

```shell
laravel route:list
```

アプリケーションが持つすべてのコマンドを確認するには、`laravel list` を実行します。

フロントエンドのフォーマット、リントルール、型をチェックするには、`npm run check` を実行します。修正可能なものを適用するには、`npm run check:fix` を実行します。

<a name="running-in-production"></a>
## 本番環境での実行

アプリケーションが本番環境でどのように動作するか確認する準備ができたら、`laravel dev` を停止し、フロントエンドのアセットをビルドし、アプリケーションを単一のバイナリにビルドします。その後、そのバイナリを実行します。

```shell
npm run build
go build -o app .
./app
```

Inertia の[サーバサイドレンダリング](inertia.md#server-side-rendering)を使用する場合は、`INERTIA_SSR=true` を設定し、代わりに `npm run build:ssr` でビルドします。その後、アプリケーションと並行して `node bootstrap/ssr/app.js` を実行します。

アプリケーションをサーバに配置する準備ができたら、[デプロイガイド](deployment.md) が本番環境でのビルド、設定、実行を案内します。

> [!WARNING]
> デプロイ前に、`APP_ENV` が `production` であり、`APP_DEBUG` が `false` であることを確認してください。デバッグモードがオンの場合、サーバエラーのページはエラーのメッセージとパニックのスタックトレースを誰にでも見える形で表示します。

<a name="health-checks"></a>
### ヘルスチェック

ロードバランサや稼働監視は、アプリケーションが実行中かどうかを知る方法を必要とすることがよくあります。アプリケーションは `/up` でこれらのヘルスチェックに応答し、アプリケーションの起動後に `200` で応答します。このルートのパスは `bootstrap/app.go` で設定されており、変更できます。

```go
Routes: laravel.Routes{
	Web:      routes.Web,
	API:      routes.API,
	Channels: routes.Channels,
	Health:   "/up",
},
```

ロードバランサや監視サービスをこの URL に向けてください。ルーティングガイドの[ヘルスルート](routing.md#the-health-route)のセクションを参照してください。

<a name="deploying-to-laravel-cloud"></a>
## Laravel Cloud へのデプロイ

Laravel Go アプリケーションを実際のユーザーに公開する準備ができたら、[Laravel Cloud](https://laravel.com/cloud) が実行に最適な場所です。Laravel Cloud は Laravel チームによるフルマネージドのデプロイプラットフォームです。Git にプッシュするたびにアプリケーションをデプロイし、次を備えています。

- トラフィックに追従する[オートスケーリング](https://laravel.com/cloud/docs/compute#autoscaling)と、アプリケーションがアイドル状態のときの[ゼロへのスケール](https://laravel.com/cloud/docs/compute#scale-to-zero)により、使用した分だけ支払います
- すべてのプルリクエスト用の[プレビュー環境](https://laravel.com/cloud/docs/preview-environments)
- マネージド [MySQL](https://laravel.com/cloud/docs/resources/databases/laravel-mysql) と [Postgres](https://laravel.com/cloud/docs/resources/databases/postgres) データベース、および [Valkey](https://laravel.com/cloud/docs/resources/caches/valkey) キャッシュ
- 待機中のジョブに合わせてワーカがスケールする[マネージドキュー](https://laravel.com/cloud/docs/queues)
- アプリケーションのファイル用の[オブジェクトストレージ](https://laravel.com/cloud/docs/resources/object-storage)
- マネージド [WebSocket サーバ](https://laravel.com/cloud/docs/resources/websockets)

アプリケーションをデプロイするには、[Laravel Cloud を始める](https://laravel.com/cloud) をご覧ください。

<a name="next-steps"></a>
## 次のステップ

アプリケーションが動くようになったので、次に何を学ぶか気になるかもしれません。Laravel アプリケーションがどのように組み立てられているかを知るには、次のガイドから始めてください。

- [開発](development.md)
- [設定](configuration.md)
- [ディレクトリ構造](structure.md)
- [リクエストライフサイクル](lifecycle.md)
- [コンテキスト](context.md)

基本を理解したら、構築を始める準備ができています。次のガイドでは、ルートの定義や入力のバリデーションから、データの保存やテストまで、ほとんどのアプリケーションが最初に使う要素を順に説明します。

- [ルーティング](routing.md)
- [バリデーション](validation.md)
- [データベース](database.md)
- [モデル](models.md)
- [Inertia](inertia.md)
- [テスト](testing.md)
