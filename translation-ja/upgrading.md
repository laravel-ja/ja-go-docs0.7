# アップグレード

- [イントロダクション](#introduction)
- [アップグレードの仕組み](#how-upgrades-work)
- [アップグレードの実行](#running-an-upgrade)
- [既存のアプリケーションへのアップグレードスキルの追加](#adding-the-upgrade-skill-to-an-existing-application)

<a name="introduction"></a>
## イントロダクション

> [!WARNING]
> Laravel for Go は現在ベータ版です。1.0 より前のリリースには、API や設定に対するブレイキングチェンジが含まれる場合があります。

Laravel for Go アプリケーションのアップグレードは、AI コーディングエージェントが処理することを想定しています。各リリースには、Go モジュール内に自身のバージョンに対応したドキュメントが同梱されており、リリースごとのアップグレードログ（`docs/upgrade.md`）も含まれます。また、新しいアプリケーションにはすべて、モジュールのバージョンを上げ、コードベースを移行し、テストスイートを検証する方法を理解した `upgrading-laravel-go` [エージェントスキル](development.md#project-instructions-and-skills) が含まれています。

<a name="how-upgrades-work"></a>
## アップグレードの仕組み

アップグレードは、2つの要素が連携して機能します。

- **同梱のアップグレードガイド（`docs/upgrade.md`）。** `go.laravel.com` 内の [バージョンに対応したリファレンスガイド](development.md#version-matched-framework-documentation) と並んで、各リリースは、API に対するすべてのブレイキングチェンジ、検索すべき対象、移行前後の例、およびリリースごとに整理された注目すべきデフォルトや動作の変更を列挙した `docs/upgrade.md` ファイルを同梱しています。モジュール自体に同梱されているため、エージェントはトレーニングデータや推測に頼らず、アップグレード先のリリースに対する正確な手順を読み取ります。
- **`upgrading-laravel-go` スキル。** 新しいアプリケーションにはすべて `.agents/skills/upgrading-laravel-go/SKILL.md` が含まれており、`go.mod` のバージョンを上げることからテストの検証まで、アップグレードプロセス全体をコーディングエージェントに案内します。

`docs/upgrade.md` はリリース順に時系列で整理されているため、1回のパスで複数のリリースを一気にまたぐこともできます。エージェントは、開始バージョンより厳密に新しいすべてのバージョンセクションを、最も古いものから最も新しいものへ順に適用します。

<a name="running-an-upgrade"></a>
## アップグレードの実行

最近のスターターキットで作成したアプリケーションには、すでに `.agents/skills/upgrading-laravel-go/SKILL.md` が含まれており、`AGENTS.md` に記載されています。アップグレードするには、コーディングエージェントに次のように依頼します。

```text
Upgrade Laravel to the latest version.
```

特定のリリースを指定して、たとえば「Laravel を v0.2.0 にアップグレードする」のように依頼することもできます。スキルに従って、エージェントは次のことを行います。

1. 現在インストールされている `go.laravel.com` のバージョンを記録します。
2. `go.mod` 内の `go.laravel.com` のバージョンを上げ、`go mod tidy` を実行します。
3. 新しくインストールされたモジュールの `docs/` ディレクトリを特定し、`docs/upgrade.md` を全文読みます。
4. 前のバージョンと対象バージョンの間にあるすべてのブレイキングチェンジをアプリケーション内で検索し、コードに影響するマイグレーションを適用し、変更されたローカルの `.agents/skills/` の例を更新します。
5. アプリケーションをフォーマット、vet、テストし（`gofmt`、`go vet ./...`、`go test ./...`、`go run . route:list`）、変更点と、デプロイ前に確認する価値のある動作や `.env` のデフォルトを報告します。

<a name="adding-the-upgrade-skill-to-an-existing-application"></a>
## 既存のアプリケーションへのアップグレードスキルの追加

アプリケーションが、スターターキットに `upgrading-laravel-go` スキルが追加される前に作成された場合は、次のプロンプトをコーディングエージェントに貼り付けて、スキルをインストールし、`AGENTS.md` に登録し、1ステップでアップグレードを実行してください。

```text
Download https://raw.githubusercontent.com/laravel/go/0.x/.agents/skills/upgrading-laravel-go/SKILL.md into .agents/skills/upgrading-laravel-go/SKILL.md, list `upgrading-laravel-go` under the Skills section of AGENTS.md if it isn't already there, and then follow that skill to upgrade this application to the latest release of go.laravel.com.
```

`.agents/skills/upgrading-laravel-go/SKILL.md` がリポジトリにコミットされたら、今後のアップグレードでは、Laravel のアップグレードをエージェントに依頼する簡単なプロンプトだけで済みます。
