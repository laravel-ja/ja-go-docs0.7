# Laravel Go 0.7 公式ドキュメント翻訳リポジトリ

このリポジトリは Laravel 向け Web アプリケーションフレームワーク、Laravel Go（laravel/go-framework）の公式英文ドキュメントを日本語へ翻訳しています。ドキュメントは readouble.com でも公開しています。

This is a Japanese translation repository for the Laravel Go 0.7 official documentation.

> 注意：Laravel の作者 Taylor Otwell 氏は英語のネイティブスピーカーです。日本語翻訳を「公式」と呼ばないでください。「日本語ドキュメント」「和訳翻訳ドキュメント」など適切にお呼びください。

- 原文: `laravel/go-framework` リポジトリの `0.x` ブランチの `docs/`
- 毎日の原文更新: `readouble2027` の `scripts/update-go-docs.sh`（cron）が `0.x` の差分を取り込み、翻訳・検証・コミット・push まで行う
- 訳文: `translation-ja/`
- 原文スナップショット: `original-en/`
- 進捗: `translation-progress.md`
- 用語: `日本語用語統一.txt`

## 翻訳ルール

- 1行＝1行・同行数・同構造（`scripts/pre-commit` で検証）
- コード本体・HTML 行・リンク URL・アンカー・インラインコードは原文のまま。見出しとリンクの表示テキストだけ訳す。コードブロック内のコメント行は訳す（出力例のコメントは英語のまま。省略記号の扱いは `translation-progress.md` のルール参照）。
- 用語は `日本語用語統一.txt` に従う。

## 検査

```bash
bash scripts/pre-commit
```

## 用語統一の適用

```bash
bash scripts/apply-synonyms.sh --dry-run
bash scripts/apply-synonyms.sh
```
