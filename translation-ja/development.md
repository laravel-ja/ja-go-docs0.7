# 開発

- [はじめに](#introduction)
- [アプリケーションをローカルで実行する](#running-your-application-locally)
    - [WebSocket](#websockets)
    - [検証コマンド](#verification-commands)
- [AIエージェントを使った開発](#developing-with-ai-agents)
    - [プロジェクトの指示とスキル](#project-instructions-and-skills)
    - [バージョンに一致したフレームワークドキュメント](#version-matched-framework-documentation)
    - [クラウドエージェントを使った開発](#developing-with-cloud-agents)

<a name="introduction"></a>
## はじめに

Laravel for Goアプリケーションでの日々の作業は、いくつかのツールを中心に進みます。サーバ、キューワーカ、Viteをまとめて起動する`laravel dev`、バックエンドのビルドとテストを行うGoツールチェーン、そして機能の実装と検証を一緒に進めてくれるAIコーディングエージェントです。

このガイドでは、ローカル開発のワークフローと、新しいアプリケーションにすべて含まれているエージェント指示、スキル、クラウドエージェントのワークフローを最大限に活用する方法を説明します。

<a name="running-your-application-locally"></a>
## アプリケーションをローカルで実行する

アプリケーションをローカルで開発するときは、通常、Webサーバ、キューワーカ、Viteのアセットサーバを同時に動かしたくなります。3つをまとめて起動するには、`laravel dev`を実行します。

```shell
laravel dev
```

`laravel dev`の実行中に`.go`ファイル、`go.mod`、`go.sum`、`.env`のいずれかを保存すると、サーバとキューワーカが再ビルド・再起動され、サーバの準備ができ次第ブラウザがリロードされます。`resources/`のフロントエンドの編集はViteによってホットリロードされ、`resources/views/`のテンプレートの編集はページを自動的にリロードします。

Viteを動かしたままサーバを手作業で再起動するなど、単一のプロセスだけを個別に実行したい場合は、`package.json`の個別スクリプトを使います。

```shell
npm run dev:server
npm run dev:queue
npm run dev:vite
```

アプリケーションの[コンソールコマンド](console.md)は、プロジェクト内のどのディレクトリからでも`laravel` CLIを通じて実行できます（例: `laravel migrate`、`laravel route:list`）。`laravel` CLIがインストールされていない環境では、代わりにGo経由でコマンドを実行します。

```shell
go run . route:list
```

<a name="websockets"></a>
### WebSocket

アプリケーションがWebSocketでイベントをブロードキャストする場合は、`laravel dev`と並行して別のターミナルでローカルのReverbサーバを実行します。

```shell
laravel reverb:start
```

ローカルサーバの設定について詳しく知りたい場合は、[WebSocketガイド](websockets.md)を参照してください。

<a name="verification-commands"></a>
### 検証コマンド

プルリクエストを作成したり変更を引き渡したりする前に、テストスイート、Goのチェック、フロントエンドのチェックを実行して、エラーを早期に発見しましょう。

```shell
go test ./...
gofmt -w .
go vet ./...
npm run types:check
npm run check
```

イテレーション中に単一のパッケージやテストに集中するには、`go test ./tests/feature -run TestPosts`のように、Goへパッケージパスと`-run`フィルタを渡します。GoはGoファイルが変更されていない場合、成功したテスト実行をキャッシュするため、`.env`、環境変数、外部の状態を変更した後にすべてのテストを再実行したい場合は`-count=1`を渡します。

```shell
go test -count=1 ./...
```

フロントエンドのリントとフォーマットの問題を自動修正するには、`npm run check:fix`を実行します。機能テストの書き方とテストデータベースの設定について詳しく知りたい場合は、[テストガイド](testing.md)を参照してください。

<a name="developing-with-ai-agents"></a>
## AIエージェントを使った開発

Laravelの予測しやすいパッケージ構成、明示的な結び付け、高速なテストフィードバックループは、AIコーディングエージェントが慣用的なコードを書くために必要なコンテキストを与えてくれます。新しいLaravelアプリケーションにはすべて、パッケージの配置場所、アプリケーションのテスト方法、インストール済みフレームワークバージョンの正確なドキュメントの場所をエージェントに伝える、プロジェクト指示と特化したエージェントスキルが含まれています。

<a name="project-instructions-and-skills"></a>
### プロジェクトの指示とスキル

新しいアプリケーションのルートには、2つの指示ファイルと`.agents/skills/`ディレクトリがあります。

- `AGENTS.md`は、アプリケーションの構成、検証コマンド、規約（リソース指向のハンドラパッケージ、テストの実践、新しいパッケージの置き場所など）を簡潔にまとめてコーディングエージェントへ伝えます。
- `CLAUDE.md`は`@AGENTS.md`をインポートするので、どちらのファイルを探すツールであっても同じ指示を読み込みます。
- `.agents/skills/`には8つの[Agent Skills](https://agentskills.io)が格納されており、エージェントはアプリケーションの特定の領域で作業するときに必要に応じて読み込みます。
    - `writing-laravel-go-apps`は、インストール済みのフレームワークドキュメントの場所の特定、ドメインごとのパッケージ整理、簡潔なCRUDハンドラパッケージとサブリソースの作成、`actions/`への再利用可能なアクション関数の抽出、Laravel for Goの慣用句への準拠をエージェントに支援します。
    - `database-and-models`は、モデルの構造体、リレーションのタグとEagerロード、`migrations.All`に登録される前進のみのマイグレーション、フレームワークのテーブルヘルパ、`database/factories/`のファクトリを扱います。
    - `validation-and-input`は、型付きボディバリデーション（`r.Validate`と`r.Bind`）、クエリ構造体（`r.Query`と`r.QueryInto`）、`rule.Field`を伴う`validation.For`、`model.Unique`/`model.Exists`、カスタムルールを扱います。
    - `auth-and-authorization`は、`auth.Session[models.User]`、`models.CurrentUser`、名前付き認証ルート、`auth.Ability`ポリシー関数、`auth.Authorize`の確認を扱います。
    - `queues-and-workflows`は、バックグラウンドタスク、キュー投入されたジョブ、耐久性のあるワークフロー、イベント/リスナーの使い分け、`jobs.All`/`workflows.All`/`listeners.All`への明示的な登録、決定論的なワークフローステップ、薄いスケジュールコールバックを扱います。
    - `testing-laravel-go-apps`は、`tests/feature/`配下でのHTTP機能テストの作成、`laraveltest.RefreshDatabase`とファクトリの使用、サブシステムのフェイク、`client.Context()`を使ったジョブ、リスナ、スケジュールロジックの直接テストをエージェントに案内します。
    - `inertia-frontend`は、Inertia v3、React、TypeScript、Tailwind CSS v4を使ったページ、フォーム、共有プロパティ、Vite Plusアセットの構築をエージェントに案内します。
    - `upgrading-laravel-go`は、`go.laravel.com`のアップグレード、新リリースに同梱された`docs/upgrade.md`の読み込み、該当するブレイキングチェンジのマイグレーションの適用、テストによる検証をエージェントに案内します。

アプリケーションの成長に合わせて`AGENTS.md`と`.agents/skills/`を更新します。ドメインの用語、`services/services.go`のカスタムサービス、社内の規約についてメモを追加し、すべてのエージェントセッションがチームのパターンに従うようにします。

<a name="version-matched-framework-documentation"></a>
### バージョンに一致したフレームワークドキュメント

Laravel for Goは進化が速いため、学習データの記憶やWeb検索に頼るAIエージェントは、古いシグネチャを推測したり、他のフレームワークのAPIと混同したりすることがあります。これを防ぐため、`go.laravel.com`モジュールは、アプリケーションが依存する正確なバージョンのMarkdownガイド一式を同梱しています。

`writing-laravel-go-apps`スキルには、現在の`go.mod`に対応するインストール済みドキュメントディレクトリのパスを出力する小さなヘルパスクリプトが含まれています。

```shell
.agents/skills/writing-laravel-go-apps/scripts/docs-path.sh
```

エージェントはこのスクリプトを実行して`<docs>/documentation.md`を読み、コードを書く前に、作業中の機能に対応するガイドを開きます。アプリケーションのインストール済みバージョンに対応するオフラインガイドを検索・閲覧したいときは、いつでも自分でこのスクリプトを実行できます。

<a name="developing-with-cloud-agents"></a>
### クラウドエージェントを使った開発

ローカル開発に加えて、Laravel for Goは[Amp](https://ampcode.com)、[Cursor](https://cursor.com)、[Devin](https://devin.ai)などのクラウドコーディングエージェントと相性がよく、そのうち複数を並列で動かすことで、単一のブランチ上で1つずつ作業するよりはるかに速く、機能の実装、リファクタリング、バグ修正を進められます。

- **機能をまたいだ並列の進捗。** リソースエンドポイントの追加、バックグラウンドジョブの作成、Inertiaページの更新など、独立したタスクを複数のクラウドエージェントへ同時に割り当て、届いたプルリクエストをレビューできます。
- **レビュー前に素早く検証。** Goの高速なコンパイル、`go vet`、TypeScriptの型チェッカー、Laravelの分離されたデータベース機能テストが、リモートエージェントに明確で客観的なフィードバックを提供します。`AGENTS.md`、`.agents/skills/`、同梱のバージョン一致ドキュメントと組み合わせれば、クラウドエージェントが機能を実装し、`go test ./...`と`npm run check`を実行し、問題を自力で修正し、レビュー可能な状態のプルリクエストを作成できます。
- **すべてのプルリクエストでライブレビュー。** アプリケーションを[Laravel Cloud](deployment.md#deploying-to-laravel-cloud)でホストしている場合、プレビュー環境がすべてのプルリクエストを自動でビルド・デプロイします。マージ前に、ブランチをローカルにチェックアウトしなくても、実際のブラウザでライブプレビューURL上のエージェントの作業を確認できます。

並列のクラウドエージェントを最大限に活用するには、[`RefreshDatabase`](testing.md#refreshing-the-database)とサブシステムのフェイクを使ってテストを速く自己完結に保ち、アーキテクチャの変化に合わせて`AGENTS.md`を最新に保ち、エージェントがエンドツーエンドで検証できる明確で独立したタスクに機能を分割します。
