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
| ai.md | 2795 | 未訳 |
| api-authentication.md | 505 | 未訳 |
| authentication.md | 1026 | 未訳 |
| authorization.md | 519 | 未訳 |
| broadcasting.md | 593 | 未訳 |
| cache.md | 581 | 未訳 |
| configuration.md | 353 | 未訳 |
| console.md | 974 | 未訳 |
| context.md | 324 | 未訳 |
| cookies.md | 194 | 未訳 |
| csrf.md | 128 | 未訳 |
| database.md | 1142 | 未訳 |
| deployment.md | 205 | 未訳 |
| development.md | 122 | 未訳 |
| documentation.md | 82 | 未訳 |
| encryption.md | 377 | 未訳 |
| errors.md | 627 | 未訳 |
| events.md | 613 | 未訳 |
| factories.md | 465 | 未訳 |
| feature-flags.md | 648 | 未訳 |
| filesystem.md | 813 | 未訳 |
| handlers.md | 245 | 未訳 |
| hashing.md | 181 | 未訳 |
| head.md | 468 | 未訳 |
| http-client.md | 854 | 未訳 |
| inertia.md | 1170 | 未訳 |
| installation.md | 204 | 未訳 |
| lifecycle.md | 101 | 未訳 |
| localization.md | 405 | 未訳 |
| logging.md | 400 | 未訳 |
| lottery.md | 91 | 未訳 |
| mail.md | 904 | 未訳 |
| middleware.md | 510 | 未訳 |
| migrations.md | 382 | 未訳 |
| model-relationships.md | 1759 | 未訳 |
| models.md | 1429 | 未訳 |
| notifications.md | 1075 | 未訳 |
| packages.md | 869 | 未訳 |
| pagination.md | 532 | 未訳 |
| passwords.md | 285 | 未訳 |
| processes.md | 446 | 未訳 |
| queries.md | 1136 | 未訳 |
| queues.md | 1836 | 未訳 |
| rate-limiting.md | 426 | 未訳 |
| redis.md | 371 | 未訳 |
| requests.md | 626 | 未訳 |
| responses.md | 890 | 未訳 |
| routing.md | 883 | 未訳 |
| scheduling.md | 492 | 未訳 |
| schema.md | 518 | 未訳 |
| search.md | 961 | 未訳 |
| seeding.md | 286 | 未訳 |
| services.md | 374 | 未訳 |
| session.md | 367 | 未訳 |
| social-login.md | 622 | 未訳 |
| strings.md | 242 | 未訳 |
| structure.md | 193 | 未訳 |
| tasks.md | 412 | 未訳 |
| templates.md | 793 | 未訳 |
| testing.md | 1167 | 未訳 |
| time.md | 345 | 未訳 |
| tracing.md | 226 | 未訳 |
| two-factor-authentication.md | 363 | 未訳 |
| upgrade.md | 624 | 未訳 |
| upgrading.md | 52 | 未訳 |
| urls.md | 325 | 未訳 |
| validation.md | 2062 | 未訳 |
| verification.md | 435 | 未訳 |
| views.md | 403 | 未訳 |
| vite.md | 228 | 未訳 |
| websockets.md | 280 | 未訳 |
| workflows.md | 1383 | 未訳 |
