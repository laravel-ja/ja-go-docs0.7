# Laravel Go 0.7 日本語翻訳 進捗管理

- 対象リポジトリ: `~/works/ja-go-docs0.7`（github.com/laravel-ja/ja-go-docs0.7）
- 原文: `original-en/*.md`（72ファイル・44,717行） / 訳文: `translation-ja/*.md`
- 進捗の正はこのファイル。状態が進んだファイルは行を1行書き換える（行の追加・履歴の蓄積はしない）。

## ルール（確定）

- 行合わせ不変条件: 訳文は原文と「1行＝1行・同行数・同構造」。構造は `scripts/pre-commit`（structure-to-string.awk）で機械検証する。
- 見出し（`#`〜`######`）: 訳文を書く。アンカー `<a name="..."></a>` は英語のまま。
- コードブロック内のコード本体（コード行・インデント行・フェンスのコード）と `<` 始まり行（HTMLタグ）は訳さず原文のまま。**コードブロック内のコメント行（docblock・`#`・`//`・`/* */` 等）は訳す**。末尾は英語原文の `...` を写さず、プレースホルダ（ここにコードを書く）だけ `…`、説明・状態コメントは `…`/`...`/句読点なし。**出力例のコメント（戻り値・配列・数値などの例示リテラル）は英語のまま残す**（詳細: skill readouble-docs-publishing `references/code-comment-translation.md`）。
- リンク: `[表示テキスト](URL)` の URL は原文のまま、表示テキストだけ訳す。`#アンカー` は英語のまま。
- インラインコード・識別子・プレースホルダは訳さず、原文に無いインラインコードを増やさない。表のセル数（`|` の数）を変えない。
- 用語は `日本語用語統一.txt` を正とする。
- 進捗判定: 原文と訳文が1バイトも同じファイルは「未訳」。親が構造検証を通したものだけ「完了」へ進める。

## 進捗

| ファイル | 行数 | 状態 |
|---|---:|---|
| ai.md | 2795 | 完了 |
| api-authentication.md | 505 | 完了 |
| authentication.md | 1026 | 完了 |
| authorization.md | 519 | 完了 |
| broadcasting.md | 593 | 完了 |
| cache.md | 581 | 完了 |
| configuration.md | 353 | 完了 |
| console.md | 974 | 完了 |
| context.md | 324 | 完了 |
| cookies.md | 194 | 完了 |
| csrf.md | 128 | 完了 |
| database.md | 1142 | 完了 |
| deployment.md | 205 | 完了 |
| development.md | 122 | 完了 |
| documentation.md | 82 | 完了 |
| encryption.md | 377 | 完了 |
| errors.md | 627 | 完了 |
| events.md | 613 | 完了 |
| factories.md | 465 | 完了 |
| feature-flags.md | 648 | 完了 |
| filesystem.md | 813 | 完了 |
| handlers.md | 245 | 完了 |
| hashing.md | 181 | 完了 |
| head.md | 468 | 完了 |
| http-client.md | 854 | 完了 |
| inertia.md | 1170 | 完了 |
| installation.md | 204 | 完了 |
| lifecycle.md | 101 | 完了 |
| localization.md | 405 | 完了 |
| logging.md | 400 | 完了 |
| lottery.md | 91 | 完了 |
| mail.md | 904 | 完了 |
| middleware.md | 510 | 完了 |
| migrations.md | 382 | 完了 |
| model-relationships.md | 1759 | 完了 |
| models.md | 1429 | 完了 |
| notifications.md | 1075 | 完了 |
| packages.md | 869 | 完了 |
| pagination.md | 532 | 完了 |
| passwords.md | 285 | 完了 |
| processes.md | 446 | 完了 |
| queries.md | 1136 | 完了 |
| queues.md | 1836 | 完了 |
| rate-limiting.md | 426 | 完了 |
| redis.md | 371 | 完了 |
| requests.md | 626 | 完了 |
| responses.md | 890 | 完了 |
| routing.md | 883 | 完了 |
| scheduling.md | 492 | 完了 |
| schema.md | 518 | 完了 |
| search.md | 961 | 完了 |
| seeding.md | 286 | 完了 |
| services.md | 374 | 完了 |
| session.md | 367 | 完了 |
| social-login.md | 622 | 完了 |
| strings.md | 242 | 完了 |
| structure.md | 193 | 完了 |
| tasks.md | 412 | 完了 |
| templates.md | 793 | 完了 |
| testing.md | 1167 | 完了 |
| time.md | 345 | 完了 |
| tracing.md | 226 | 完了 |
| two-factor-authentication.md | 363 | 完了 |
| upgrade.md | 624 | 完了 |
| upgrading.md | 52 | 完了 |
| urls.md | 325 | 完了 |
| validation.md | 2062 | 完了 |
| verification.md | 435 | 完了 |
| views.md | 403 | 完了 |
| vite.md | 228 | 完了 |
| websockets.md | 280 | 完了 |
| workflows.md | 1383 | 完了 |
