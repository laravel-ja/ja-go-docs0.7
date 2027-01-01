# アップグレードガイド

このガイドは、Laravel for Go（`go.laravel.com`）のリリース間における破壊的なAPI変更、デフォルトの動作変更、および注目すべき移行を記録します。

複数のバージョンをまたいでアップグレードする場合は、以前のバージョンから対象バージョンまでの各バージョンのセクションを、最も古いものから新しいものへ順に適用してください。

---

<a name="v0-7-0"></a>
## v0.7.0

### 破壊的なAPI変更

#### 小数は`==`で比較できません

`numeric.Decimal`は、等しい2つの値を異なるものとして報告する可能性があったため、`==`をサポートしなくなりました。この方法で2つの小数を比較したり、マップのキーとして使ったりするコードは、コンパイルできなくなりました。`Decimal`フィールドを持つ構造体も同様です。代わりに`Equal`または`Cmp`で小数を比較してください。

| 変更前 | 変更後 |
| --- | --- |
| `order.Total == refund.Total` | `order.Total.Equal(refund.Total)` |
| `order.Total != refund.Total` | `!order.Total.Equal(refund.Total)` |

値をマップのキーとして使うには、`totals[order.Total.String()]`のようにそのテキストを使います。`1.5`や`1.50`のようにスケールが異なる値はテキストも異なるため、一致させる必要がある場合は先に`Round`を呼び出してください。

コンパイラは、小数を保持する2つの`any`値の比較を見つけられません。その比較はパニックを起こすようになったため、`any`型の値を比較するコードを確認してください。

**探す対象:** 比較したりマップのキーとして使ったりする構造体内の`numeric.Decimal`、および`map[numeric.Decimal]`。

#### チェーンのコールバックには`Catch`メソッドが必要です

`Catch`メソッドを持たないジョブをチェーンの[`Catch`](queues.md#chain-failures)に渡すと、`Dispatch`はエラーを返し、何もキューに入れなくなります。以前のバージョンではチェーンをディスパッチしていましたが、ジョブが失敗したときにコールバックを実行できませんでした。ジョブにメソッドを追加してください。

```go
func (j NotifyImportFailed) Catch(ctx context.Context, err error) error {
	// インポートの所有者に通知する
	return nil
}
```

**探す対象:** `queue.NewChain(`に続く`.Catch(`。

<a name="v0-7-0-behavioral-changes"></a>
### 動作の変更と任意のクリーンアップ

- **アセットURL。** 環境で`ASSET_URL`を設定している場合、ページはビルド済みのViteアセットをそのURLから読み込むようになりました。以前のバージョンは実行時にこの変数を無視していました。デプロイする前に、`public/build`を[CDN](vite.md#serving-assets-from-a-cdn)にアップロードするか、`ASSET_URL`を削除してください。
- **ブール値のセレクトメニュー。** `selected`に渡す現在値が`bool`の場合、同じブール値を持つ選択肢だけが選択されます。以前のバージョンでは、値が`true`のときはすべての選択肢が選択され、`false`のときは何も選択されませんでした。`"pro"`のような選択肢はブール値ではないため、`selected "plan" "pro" .IsPro`は現在値に対して常に`false`を返すようになりました。代わりにプランの名前を現在値として渡してください。`checked`付きの単一チェックボックスは以前と同じように動作します。
- **プロンプトのデフォルト。** [プロンプト](console.md#running-unattended)は`console.Required`と`console.Validate`に対してデフォルト値を確認するようになりました。スケジュールされたコマンドやデプロイされたコマンドが、合格しないデフォルト値で無人実行されると失敗するようになります。デプロイ前にそれらのコマンドを`--no-interaction`付きで一度実行してください。
- **存在しないユーザー。** 独自の`Users`プロバイダとリクエストガードはクエリのエラーをそのまま返せるようになり、Laravelは欠落した行を[ユーザーなし](authentication.md#stateless-authentication)として扱います。それらから`auth.Found`の呼び出しを削除してもかまいません。存在するユーザーを拒否するには、`auth.ErrUserNotFound`を返します。独自のコードでプロバイダを直接呼び出す場合は、その呼び出しの周りで`auth.Found`を残してください。
- **MySQLとMariaDBのデッドロック。** [デッドロック](database.md#handling-deadlocks)はトランザクション全体をロールバックします。コードがそのエラーを無視して続行すると、後続のクエリと`db.Transaction`は、その後に来た書き込みだけを保存する代わりにデッドロックを返すようになりました。トランザクションを再試行するには、`db.TransactionWithAttempts`を使用してください。
- **AI会話内のファイル。** 保存された会話は、ストレージディスクまたはローカルパスから添付した各ファイルへの参照を保持し、以降のターンでファイルを再び読み込みます。アプリケーションが最初の返信後にそれらのファイルを削除する場合は、[会話](ai.md#attachments-in-stored-conversations)が続く可能性のある間はファイルを保持してください。アップロードは引き続きメッセージとともに保存されます。
- **OpenAI互換プロバイダへ送信されるファイル。** LaravelはPDF、音声、その他のファイルをこれらのプロバイダへ送信するようになりました。以前のバージョンでは画像以外を通知なしに除外していました。画像以外のファイルはURLで添付できないため、`ai.FromURL`はそのようなファイルに対してエラーを返すようになりました。代わりにファイルの内容を添付してください。
- **AIプロバイダのオプション。** GeminiとOpenAI互換プロバイダは、OpenAIとAnthropicがすでにそうしていたように、`Option`で設定したオプションを受け取るようになりました。以前のバージョンではそれらを除外していました。エージェントが複数のプロバイダを使用する可能性がある場合は、`Option("openai", map[string]any{"store": true})`のように、1つのプロバイダだけが受け付けるオプションをそのプロバイダの名前の下に置いてください。
- **Web検索ドメイン。** OpenAIとxAIは`ai.AllowedDomains`と`ai.BlockedDomains`に従うようになりました。Geminiはドメインでフィルタできないため、ドメインフィルタを含むリクエストは、すべてのサイトを検索する代わりに失敗するようになりました。Geminiを使用するエージェントからフィルタを削除してください。
- **中断されたツールの承認。** Laravelは、2つのリクエストが承認しても、承認されたツール呼び出しを1回だけ実行するようになりました。ツールの実行中にサーバが停止したり、データベースがツールの結果を保存できなかったりすると、Laravelはツールが完了したかどうかを判断できないため、会話は新しいメッセージごとに`409`を返します。会話を再開するには、ツールが実際に処理を行ったか確認してください。次に、`agent_conversations`内の会話の`pending_state`を、その`running`キーの下にあるJSONで置き換え、ツールがすでに実行された場合は呼び出しを拒否してください。
- **Null検索フィルタ。** Typesenseは`nil`でフィルタできないため、それらの検索はエラーを返すようになりました。`has_author`のようなブールフィールドをインデックスし、代わりにそれでフィルタしてください。Meilisearchでは、`WhereEq`と`WhereNe`は`nil`を渡すと値があるドキュメントと値がないドキュメントをそれぞれ見つけるようになり、`nil`を含む範囲やリストはエラーを返します。
- **ワークフローの復旧。** `workflow:recover`は、実行が15分超過するまで待ってから再び実行をキューに入れるようになったため、混雑したキューにまだ残っているジョブを繰り返しません。キューをクリアした後にこのコマンドを手作業で実行した場合は、15分後にもう一度実行してください。
- **SQSリージョン。** 環境で`SQS_REGION`がすでに設定されている場合、`sqs`接続は`AWS_DEFAULT_REGION`の代わりにそれを使用するようになりました。
- **エージェントスキル。** 新しいアプリケーションには更新されたエージェントスキルが同梱されるようになりました。認証スキルは二要素認証、個人アクセストークン、パスワード確認を扱います。フレームワークをアップグレードしてもリポジトリ内のスキルは変わらないため、コーディングエージェントに更新を依頼してください。

    ```text
    Update the skills in .agents/skills to match https://github.com/laravel/go/tree/v0.7.0/.agents/skills. Keep any changes and skills we added ourselves, and add any new skills to the Skills section of AGENTS.md.
    ```

---

<a name="v0-6-0"></a>
## v0.6.0

### 破壊的なAPI変更

#### 一部のテーブル名とルートパラメータが変更されました

Laravelには英語の複数形と単数形を形成するための新しいルールがあります。ほとんどの名前は同じままですが、一部のモデルはデフォルトで別のテーブルから読み込むようになり、一部の[リソースルート](routing.md#resource-routes)はパラメータ名が異なります。コードは依然としてコンパイルできるため、デプロイ前にこれらの名前を確認してください。

| モデル | 変更前のテーブル | 変更後のテーブル |
| --- | --- | --- |
| `Feedback` | `feedbacks` | `feedback` |
| `Medium` | `mediums` | `media` |
| `Schema` | `schemata` | `schemas` |
| `CameraLens` | `camera_lens` | `camera_lenses` |
| `Travel` | `travels` | `travel` |
| `Energy` | `energy` | `energies` |

| リソース | 変更前のパラメータ | 変更後のパラメータ |
| --- | --- | --- |
| `caches` | `{cach}` | `{cache}` |
| `media` | `{media}` | `{medium}` |
| `data` | `{datum}` | `{data}` |
| `lenses` | `{lense}` | `{lens}` |

これらは例であるため、名前が不可算または不規則な他のモデルも確認してください。テーブル名が変更された場合は、モデルで名前を指定することで既存のテーブルを使い続けられます。

```go
func (Feedback) TableName() string {
	return "feedbacks"
}
```

マイグレーションの`Constrained`メソッドも同じルールに従います。マイグレーションが`table.ForeignID("feedback_id").Constrained()`を呼び出している場合は、代わりに`table.ForeignID("feedback_id").References("feedbacks")`でテーブル名を指定してください。ルートパラメータの名前を保持するには、リソースの`Parameter`フィールドを設定してください。`str.Plural`と`str.Singular`ヘルパも新しい綴りを返します。

**探す対象:** `TableName`メソッドのないモデル、`.Constrained()`、`route.Resource(`、`str.Plural(`、および`str.Singular(`。

#### `Middleware.Proxies`が`TrustedProxies`になりました

`bootstrap/app.go`でロードバランサのアドレスを列挙している場合は、フィールド名を変更してください。値は変わりません。

| 変更前 | 変更後 |
| --- | --- |
| `m.Proxies = []string{"10.0.0.0/8"}` | `m.TrustedProxies = []string{"10.0.0.0/8"}` |

新しい`m.TrustedHeaders`フィールドを設定して、Laravelがそれらのプロキシから受け入れる[転送ヘッダ](middleware.md#trusting-proxies)を選択することもできます。

**探す対象:** `bootstrap/`内の`m.Proxies`。

#### Laravelは呼び出せない任意メソッドを拒否します

コマンド、ジョブ、ワークフロー、およびブロードキャストイベントは、`Aliases`、`JobOptions`、`BroadcastAs`などの任意メソッドを定義できます。以前のバージョンは、これらのメソッドのシグネチャが間違っている場合や、ポインタレシーバを持っているのに型を値として登録した場合に、一部のメソッドを無視していました。Laravelはメソッド名を示し、修正方法を伝えるエラーを返すようになりました。コマンド、ジョブ、またはワークフローはアプリケーションの起動を停止させ、ブロードキャストイベントはディスパッチ時に失敗します。

`WithTicks`を定義するコマンドは、`LongRunning`も定義する必要があります。

これらのメソッドを見つけるには、アプリケーションのテストを実行し、テスト内で各ブロードキャストイベントをディスパッチしてください。

#### `laravel.BuildServices`はポインタをそのまま保存します

新しいアプリケーションは`services.New`から`Services`値を返し、それらに変更はありません。コンストラクタがポインタまたはインターフェイスを返す場合、Laravelはそれへのポインタではなく、返されたものをそのまま保存するようになりました。コンストラクタが返す型で読み取ってください。たとえば、`laravel.ServicesOf[**Services](ctx)`を`laravel.ServicesOf[*Services](ctx)`に変更します。

**探す対象:** `laravel.BuildServices(`と`laravel.ServicesOf[`。

#### 2つの構造体は`==`で比較できません

`ai.StreamChunk`と`mail.QueuedEmail`はスライスを保持するようになったため、2つを`==`で比較したり、一方をマップのキーとして使ったりするコードはコンパイルできなくなりました。代わりに必要なフィールドを比較してください。

<a name="v0-6-0-behavioral-changes"></a>
### 動作の変更と任意のクリーンアップ

- **ログイン試行のスロットリング。** `auth.Attempt`と`auth.Validate`は、各ログインとクライアントネットワークごとに[1分あたり5回の試行](authentication.md#throttling-login-attempts)を許可するようになりました。`rate.Attempt`で自分で試行を数えている場合は、そのコードを削除してください。別の回数を許可するには、`auth.AttemptThrottled`を呼び出してください。ログインがスロットリングされると、JSONクライアントは`422`ではなく`429`レスポンスを受け取るようになりました。
- **スキップされたユニークジョブ。** すでに待機中または実行中の[ユニークジョブ](queues.md#unique-jobs)をディスパッチすると、空の`queue.JobID`が返るようになりました。IDを保存している場合は、最初に`""`を確認してください。
- **MySQLとMariaDBのアップサート。** [`Upsert`](queries.md#upserts)に渡した行が、指定したカラム以外のユニークインデックスで既存の行と競合する場合、アップサートはユニーク制約違反で失敗するようになりました。以前のバージョンではもう一方の行を更新していました。
- **リレーションフィルタ内の制限。** `HasWhere`、`DoesntHaveWhere`、`HasCountWhere`、`WithRequiredWhere`、または`WithCountWhere`に渡す関数内の`Limit`または`Offset`は、各親の関連行に適用されるようになりました。以前のバージョンではすべての親に対して1回適用していたため、これらのクエリは異なる結果を返す場合があります。
- **ルート制約。** 値がルートの`Where`制約に適合しない場合、Laravelは`404`で応答する前に、他のルート、公開ファイル、およびフォールバックを試すようになりました。
- **エンコードされたスラッシュ。** `r.Is`は、ルーティングと同様に、`%2F`をパスセグメントの一部として扱うようになりました。CSRF保護から除外するパスとCORSで許可するパスも同じルールに従います。
- **ワークフローURL。** 0または負の期間を指定した`workflow.Expires`は、すでに期限切れのURLを作成するようになりました。以前のバージョンでは期限切れにならないURLを作成していました。有効期限のないURLを作成するには、オプションを省略してください。
- **マルチパートボディ。** `Limits.Uploads`は、Laravelがリクエストをフォームとして読み取るときにのみ適用されるようになりました。ハンドラがマルチパートボディ自体を読み取る場合は、`Limits.Body`が適用されます。
- **大きな数値。** `big.Int`、`big.Rat`、および`big.Float`型のリクエストフィールドは、最大1,000桁の有効数字を受け付けます。
- **繁体字中国語。** 言語が`zh_TW`または`zh_HK`の訪問者は、`zh`が簡体字中国語であるため、`lang/zh.json`の翻訳を見なくなりました。これらの訪問者向けにアプリケーションを翻訳するには、`lang/zh_Hant.json`を追加してください。

---

<a name="v0-5-0"></a>
## v0.5.0

<a name="mailables-and-notifications-receive-the-context"></a>
### Mailableと通知はコンテキストを受け取ります

Mailableの`Build`メソッドと通知の`Messages`メソッドは、最初に`context.Context`を受け取るようになり、[テキストを翻訳](localization.md#queued-jobs-and-emails)してURLを組み立てられるようになりました。それぞれに引数を追加してください。

| 変更前 | 変更後 |
| --- | --- |
| `func (m OrderShipped) Build() mail.Message` | `func (m OrderShipped) Build(ctx context.Context) mail.Message` |
| `func (n InvoicePaid) Messages(user *models.User) (notification.Messages, error)` | `func (n InvoicePaid) Messages(ctx context.Context, user *models.User) (notification.Messages, error)` |

テストが`Build`または`Messages`自体を呼び出す場合は、`client.Context()`を渡してください。

### `Input.Mismatches`がコンテキストを受け取ります

`validation.Input`の`Mismatches`を自分で呼び出す場合は、メッセージが使うべき言語のコンテキストを渡してください: `input.Mismatches(ctx)`。

<a name="v0-5-0-behavioral-changes"></a>
### 動作の変更と任意のクリーンアップ

- **失われたデータベース接続。** クエリの実行中に接続が切れた場合、Laravelは再接続してクエリをもう一度実行します。これには書き込みが含まれますが、トランザクション内のクエリは含まれません。接続が切れる前にデータベースが書き込みをコミットしていた場合、再試行でそれを2回適用する可能性があります。注文の作成など、繰り返してはいけない書き込みは、ユニークインデックスで保護してください。
- **IPv6のレート制限。** ゲスト制限とログインのスロットリングは、IPv6の`/64`ネットワーク内のすべてのアドレスをまとめて数えるようになりました。IPv4の制限は引き続きアドレスごとに適用されます。クライアントのIPアドレスから独自のレート制限キーを組み立てている場合は、`r.IPNetwork()`を使って同じ動作を得てください。

---

<a name="v0-4-0"></a>
## v0.4.0

### 名前が変更されたリレーションメソッドと関数

クエリコールバックを受け取る[リレーションメソッド](model-relationships.md#filtering-by-related-models)は、`Where`で終わるようになりました。引数を変えずにこれらの呼び出しの名前を変更してください。コールバックは引き続き同じビルダを受け取るため、Eagerロード上の並び順や制限をそのまま保持できます。

| 以前の名前 | 新しい名前 |
| --- | --- |
| `WithQuery` | `WithWhere` |
| `WithCountQuery` | `WithCountWhere` |
| `model.LoadQuery` | `model.LoadWhere` |
| `model.LoadManyQuery` | `model.LoadManyWhere` |
| `WhereHas` | `HasWhere` |
| `OrWhereHas` | `OrHasWhere` |
| `WhereDoesntHave` | `DoesntHaveWhere` |
| `OrWhereDoesntHave` | `OrDoesntHaveWhere` |
| `WhereHasCount` | `HasCountWhere` |

リダイレクトレスポンスの`WithQuery`と、モデルクエリの`WhereDoesntHaveRelation`は変更しないでください。

すでに`Has("posts").With("posts")`をチェーンしている場合は、両方の呼び出しを`WithRequired("posts")`に置き換えてもかまいません。両方のクエリが同じフィルタを使う場合、`HasWhere("posts", published).WithWhere("posts", published)`は[`WithRequiredWhere("posts", published)`](model-relationships.md#constraining-eager-loads)になります。

### リレーション名を末尾に移動する

これらの[モデル](model-relationships.md#creating-related-models)と[ファクトリ](factories.md#factory-relationships)呼び出しでは、リレーション名を最後の引数に移動してください。モデル型に一致する互換性のあるリレーションがちょうど1つある場合は、名前を省略できます。複数一致する場合は、Laravelはパニックし、選択肢を一覧表示します。

| 以前の呼び出し | 明示的な名前 | 推論された名前 |
| --- | --- | --- |
| `model.CreateRelated(r, &post, "comments", &comment)` | `model.CreateRelated(r, &post, &comment, "comments")` | `model.CreateRelated(r, &post, &comment)` |
| `model.CreateManyRelated(r, &post, "comments", comments)` | `model.CreateManyRelated(r, &post, comments, "comments")` | `model.CreateManyRelated(r, &post, comments)` |
| `model.Relate(&post, "comments", &comment)` | `model.Relate(&post, &comment, "comments")` | `model.Relate(&post, &comment)` |
| `model.Associate(&post, "user", &user)` | `model.Associate(&post, &user, "user")` | `model.Associate(&post, &user)` |
| `WhereBelongsTo("user", &user)` | `WhereBelongsTo(&user, "user")` | `WhereBelongsTo(&user)` |
| `OrWhereBelongsTo("user", &user)` | `OrWhereBelongsTo(&user, "user")` | `OrWhereBelongsTo(&user)` |
| `For("user", user)` | `For(user, "user")` | `For(user)` |
| `Has("posts", 3, posts)` | `Has(3, posts, "posts")` | `Has(3, posts)` |
| `HasOne("profile", profiles)` | `HasOne(profiles, "profile")` | `HasOne(profiles)` |
| `HasWith("tags", 2, tags, pinned)` | `HasWith(2, tags, pinned, "tags")` | `HasWith(2, tags, pinned)` |

インターフェイスと明示的な関数型では、名前を末尾に移動し、その型を`string`から`...string`に変更してください。クエリビルダの`Has("posts")`は変わっていません。

<a name="attaching-and-detaching-models"></a>
### モデルのアタッチとデタッチ

モデルまたはポインタを[アタッチまたはデタッチ](model-relationships.md#attaching-and-syncing-join-rows)するために渡す場合、一致する結合テーブルのリレーションが1つだけなら名前を省略してください。ID、UUID、または複数一致するリレーションの場合は、名前付き形式を使用してください。

| 変更前 | 名前付き | モデルのみ |
| --- | --- | --- |
| `model.Attach(r, &post, "tags", tag)` | `model.AttachTo(r, &post, "tags", tag)` | `model.Attach(r, &post, tag)` |
| `model.Detach(r, &post, "tags", tag)` | `model.DetachFrom(r, &post, "tags", tag)` | `model.Detach(r, &post, tag)` |
| `posts.Attach("tags", tags...)` | `posts.AttachTo("tags", tags...)` | `posts.Attach(tags...)` |

コードがコンパイルできても、文字列IDを使う呼び出しを確認してください。`model.Attach(r, &post, "tags", "abc")`は両方の文字列を関連値として扱い、書き込む前にパニックを起こすようになりました。代わりに`model.AttachTo(r, &post, "tags", "abc")`を使用してください。

開発ブランチですでに`AttachMissing`を使用している場合は、`model.AttachMissing(r, &post, tags...)`または`model.AttachMissingTo(r, &post, "tags", ids...)`を使用してください。`model.AttachMissingWith(r, &post, links, "tags")`では名前を末尾に移動してください。

`model.AttachWith(r, &post, links, "tags")`、`posts.AttachWith(links, "tags")`、および`model.UpdateJoinRow(r, &post, tag.ID, values, "tags")`では名前を末尾に移動してください。マップのキーまたは`UpdateJoinRow`への引数が、1つのリレーションを識別するモデルである場合は、名前を省略できます。`Sync`、`SyncWith`、`Toggle`は引き続き最初に名前を受け取ります。

### 任意のカラム名、リレーション名、およびルートパラメータ名

`Latest`、`Oldest`、`FromRoute`への既存の呼び出しは引き続き機能します。これらのメソッドをインターフェイスで宣言したり、明示的な関数型の変数に保存したりする場合は、最後の`string`パラメータを`...string`に変更してください。`model.FromRoute`と`model.Related`も同様です。

`User`が`Post`に対して1つのリレーションしか持たない場合は、`model.Related[Post](&user, "posts")`を[`model.Related[Post](&user)`](model-relationships.md#querying-related-models)に短縮できます。複数のリレーションが一致する場合は、名前を残してください。

### 任意の環境デフォルト

`env.String`、`env.Int`、および`env.Bool`への既存の呼び出しは引き続き機能します。`""`、`0`、または`false`が必要な場合は、[フォールバックを省略](configuration.md#reading-environment-variables)できます。これらのメソッドをインターフェイスで宣言したり、明示的な関数型を使用したりする場合は、フォールバックを可変長にしてください。たとえば、`String(string, string) string`を`String(string, ...string) string`に変更します。

### 名前が変更されたバリデーションメソッド

`r.ValidateInInto(bag, &form, rules...)`を`r.ValidateIntoBag(bag, &form, rules...)`に置き換えてください。引数と動作は変わっていません。

### 名前が変更されたリクエストクリーンアップメソッド

HTTPレスポンスがフラッシュされた後に実行される簡単なクリーンアップには、`r.OnFinish(fn)`を[`r.AfterResponse(fn)`](context.md#running-work-after-the-response)に置き換えてください。レスポンスが送信される前に実行されるコンテキスト対応の終了コールバックや、コマンド、ジョブ、スケジュールされたタスクをまたいで実行される終了コールバックが必要な場合は、[`laravel.OnFinish`](context.md#finish-callbacks)または`laravel.OnFinishFor`を使用してください。

<a name="v0-4-0-behavioral-changes"></a>
### 動作の変更と任意のクリーンアップ

<a name="tracking-loaded-relationships"></a>
#### `model.Model`を埋め込んで読み込み済みリレーションを追跡する

`models.User`を含む`models/`内の各モデルに、値として`model.Model`を埋め込みます。モデルは1つずつアップグレードできます。プレーンな構造体は以前の動作を保ち、データベースマイグレーションは不要です。

たとえば、`models/post.go`に`go.laravel.com/model`のインポートと埋め込みフィールドを追加します。既存のカラム、リレーション、タグはそのままにしてください。

```go
package models

import "go.laravel.com/model"

type Post struct {
	model.Model

	ID       int64  `json:"id"`
	EditorID *int64 `json:"editor_id"`
	Editor   *User  `json:"editor,omitzero" model:"belongs_to"`
}
```

位置指定でモデルを構築している場合は、埋め込みを追加する前に名前付きフィールドに切り替えてください。たとえば、`Post{1, nil, nil}`を`Post{ID: 1}`に置き換えます。

**探す対象:** `LoadMissing`、`LoadManyMissing`、`Refresh`、`model.Is`、およびJSONまたはInertiaレスポンスに表示されるリレーションをアサートするテスト。

- `post.Editor == nil`を確認してエディタを読み込むかどうかを決めている場合は、代わりに[`!post.RelationLoaded("editor")`](model-relationships.md#checking-whether-a-relationship-is-loaded)を使用してください。`post.Editor`がnilであることは、クエリがエディタを見つけられなかったことも意味します。
- `LoadMissing`と`LoadManyMissing`は、外部キーを変更した後でも、一致する結果を返さなかったリレーションをスキップします。2回目のクエリに依存していた場合は、代わりに`Load`または`LoadMany`を使用してください。`Refresh`はモデルを再読み込みするときにそれらのリレーションを再びクエリするようになりました。
- `json:"editor,omitzero"`の場合、`web.JSON`とInertiaは読み込まれていないエディタを引き続き省略しますが、一致するエディタがなかったときは`"editor": null`を送信するようになりました。クライアントが`null`を受け入れるように更新してください。Goの`json.Marshal`は引き続き両方のnil値を省略します。
- [`model.Is`](models.md#comparing-models)は主キーだけでなく接続も比較するようになりました。テストがデータベースレコードを`Post{ID: 1}`と比較する場合は、IDを直接比較するか、両方のモデルを同じ接続から取得してください。

---

<a name="v0-3-0"></a>
## v0.3.0

### 破壊的なAPI変更

#### CSRFトークンの不一致は`middleware.ErrCSRFTokenMismatch`とともに`403`を返します

`middleware.ValidateCSRFToken`は、欠落または一致しないCSRFトークンを、非標準の`419 Page Expired`ステータスコードではなく、`403 Forbidden`、`middleware.ErrCSRFTokenMismatch`、および`X-CSRF-Error: token-mismatch`レスポンスヘッダで拒否するようになりました。組み込みの`419`「Page Expired」理由フレーズのオーバーライドも削除されました。IETFの`draft-ietf-httpbis-pre-denied`が`419`を`Purpose Declined`に割り当てているためです。

**探す対象:** `bootstrap/`、`handlers/`、および`tests/`全体の`419`と`Page Expired`。

`bootstrap/app.go`で期限切れのInertiaフォームを処理する場合は、`res.Status == 419`を確認する代わりに、`Errors.Render`（または`Errors.Respond`）で`errors.Is`を使って`middleware.ErrCSRFTokenMismatch`を一致させ、認可拒否などの他の`403`レスポンスがリダイレクトされないようにしてください。

```go
func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, middleware.ErrCSRFTokenMismatch) && r.Header.Get("X-Inertia") != "" {
		return web.Back().
			WithStatus(http.StatusSeeOther).
			With("status", "The page expired. Please try again.")
	}

	return nil
}
```

`status === 419`を確認していたフロントエンドコード（Inertiaの`httpException`リスナや`fetch`ハンドラなど）は、代わりに`X-CSRF-Error`レスポンスヘッダ（`headers["x-csrf-error"] === "token-mismatch"`）を確認してください。

---

#### メンテナンスモードが削除されました

Laravelにはメンテナンスモードがなくなりました。`down`と`up`コマンド、`laravel.IsDownForMaintenance`、および`middleware.PreventRequestsDuringMaintenance`が削除され、デフォルトのグローバルミドルウェアはリクエストごとにダウンファイルを読まなくなりました。

**探す対象:** デプロイスクリプトとCI内の`IsDownForMaintenance`、`PreventRequestsDuringMaintenance`、および`down`または`up`コマンド。

独自のミドルウェアスタックに`middleware.PreventRequestsDuringMaintenance{}`を列挙していた場合は削除し、デプロイスクリプトから`down`と`up`を削除してください。デプロイ中にアプリケーションをオフラインにするには、代わりにロードバランサまたはホスティングプラットフォームを使用してください。

---

#### ユーザー型が`auth.Authenticatable`を実装します

認証はユーザー型の`ID`、`Password`、`RememberToken`、`Email`、および`EmailVerifiedAt`フィールドを名前で読まなくなりました。代わりにユーザー型が`auth.Authenticatable`を実装し、[メール確認](verification.md)を使用する場合は`auth.MustVerifyEmail`も実装します。コンパイラは認証がユーザーをログインさせるあらゆる場所でこれらのメソッドを確認するようになったため、どれかが欠けているユーザー型は最初のログインでパニックするのではなく、ビルドを停止します。`auth.RequireVerifiedEmail`は例外です。ログイン済みユーザーがそこに到達したときに`auth.MustVerifyEmail`を確認し、型にそれがなければパニックします。

**探す対象:** `auth.Session`、`auth.ModelUsers`、および`laravel.Users`に渡されるユーザー型（通常は`models.User`）。

これらのメソッドを`models/user.go`に追加し、`strconv`をインポートしてください。

```go
func (u User) AuthIdentifier() string {
	return strconv.FormatInt(u.ID, 10)
}

func (u User) AuthPassword() string {
	return u.Password
}

func (u User) AuthRememberToken() string {
	if u.RememberToken == nil {
		return ""
	}

	return *u.RememberToken
}
```

アプリケーションがメール確認を使用している場合は、`User`に`auth.MustVerifyEmail`も実装してください。

```go
func (u User) HasVerifiedEmail() bool {
	return u.EmailVerifiedAt != nil
}

func (u User) EmailForVerification() string {
	return u.Email
}
```

値レシーバを保持してください。ポインタレシーバはインターフェイスを満たしません。`Password`が[ソーシャルログイン](social-login.md)でよくあるように`*string`である場合は、nilのとき`""`を返してください。

`AuthIdentifier`は、以前と同じくIDに対して`ID`フィールドの`fmt.Sprint`のテキストを返す必要があります。そうしないと、既存のセッションとリメンバーCookieがユーザーに一致しなくなります。`strconv.FormatInt`は`int64`IDに対してそのテキストを返します。

Laravelはまた、`EmailVerified`ブールフィールドや、`time.Time`または`sql.NullTime`型の`EmailVerifiedAt`を認識しなくなりました。フィールドがどのようなものであっても、決めるのは`HasVerifiedEmail`になりました。

### 動作の変更と任意のクリーンアップ

- **フォールバックは`GET`と`HEAD`のみを処理します。** 存在しないページへのフォーム投稿など、未知のパスへのその他のリクエストは、フォールバックやそのミドルウェアを実行せずに`404`を取得するようになったため、`ValidateCSRFToken`から`403`を取得しなくなりました。APIプレフィックスの下では、その`404`はJSONです。リクエストを別のアプリケーションへ転送するフォールバックなど、他のメソッドを受け入れる必要があるフォールバックは、代わりに`route.Any("/{path...}", ..)`で登録してください。
- **マウントされたストレージディスクは通常のルートです。** `route:list`は、マウントされた各ローカルディスクを`ANY`フォールバックではなく`GET|HEAD|PUT /storage/{path...}`として表示するようになりました。`storage.public`などのルート名は変わりません。
- **生成されるULIDが小文字になりました。** `str.ULID`、`factory.Faker.ULID`、および自動生成される`db:",ulid"`モデルキーは、大文字ではなく`01arz3ndektsv4rrffq69g5fav`のような小文字のULIDを生成するようになりました。既存の大文字キーは引き続き`routing.ULID`と`rule.ULID`に合格し、保存されている大文字文字列でクエリすると`model.Find`、`model.FromRoute`、`WhereEq`にも一致します。大文字のULIDを期待するテストや正規表現を更新してください。既存の行は大文字のままですが、新しい行は小文字になります。PostgreSQLとSQLiteではテキストの比較と並べ替えが大文字小文字を区別するため、小文字化した検索は大文字の行に一致しません。すべてのキーを小文字にするには、`UPDATE posts SET id = lower(id)`や`UPDATE comments SET post_id = lower(post_id)`など、キーとそれらを参照するカラムの両方を小文字化するマイグレーションを実行してください。外部キー制約がそれらのカラムを確認する場合は、更新前に制約を削除し、更新後に追加し直してください。
- **WebフォールバックのCSRF回避策を削除する（任意）。** `routes/web.go`のフォールバックに`.Without(middleware.ValidateCSRFToken{})`を追加していた場合は、それを削除してください。

```go
// 変更前
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
}).Without(middleware.ValidateCSRFToken{})

// 変更後
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
})
```

---

<a name="v0-2-0"></a>
## v0.2.0

### 破壊的なAPI変更

#### `auth.Ability`と`auth.GuestAbility`が`context.Context`を受け取ります

`go.laravel.com/auth`の`auth.Ability[U]`と`auth.GuestAbility[U]`は、最初のパラメータとして`ctx context.Context`を受け取るようになりました。`auth.Allows`と`auth.AuthorizeFor`も最初の引数として`ctx`を受け取ります。

**探す対象:** `auth.Ability`、`auth.GuestAbility`、`auth.Allows(`、`auth.AuthorizeFor(`。

```go
// 変更前
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(ctx context.Context, post *models.Post) auth.Ability[models.User] {
	return func(user *models.User) error {
		commented, err := model.Query[models.Comment]().WhereEq("post_id", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		return auth.Allow(user.ID == post.UserID && !commented)
	}
}

// ハンドラと呼び出し元
auth.Authorize(r, policies.DeletePost(r, &post))
auth.AuthorizeFor(&team, policies.CreateProject())
auth.Allows(&team, policies.CreateProject())
```

```go
// 変更後
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		commented, err := model.Query[models.Comment]().WhereEq("post_id", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		return auth.Allow(user.ID == post.UserID && !commented)
	}
}

// ハンドラと呼び出し元
auth.Authorize(r, policies.DeletePost(&post))
auth.AuthorizeFor(r, &team, policies.CreateProject())
auth.Allows(r, &team, policies.CreateProject())
```

ポリシーラッパ（`orAdmin`など）、テスト内の直接のアビリティ呼び出し（`policies.UpdatePost(&post)(t.Context(), &user)`）、および`.agents/skills/auth-and-authorization/SKILL.md`内のポリシースニペットを更新してください。

---

#### `channel.Private`と`channel.Presence`はユーザー型付きになり、ゲストを自動的に拒否します

`go.laravel.com/routing`では、`channel.Private`と`channel.Presence`は、認証済みユーザーポインタ（`*U`）を受け取るコールバックを受け入れるようになりました。未認証のゲストはコールバックが実行される前に`403 Forbidden`で拒否されるため、`user`が`nil`になることはありません。

**探す対象:** `routes/channels.go`と`app.Channels`を呼び出す任意のパッケージ内の`.Private(`と`.Presence(`。

```go
// 変更前
func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", func(r *web.Request) (bool, error) {
		user := r.User[models.User]()
		if user == nil {
			return false, nil
		}
		order, err := model.FromRoute[models.Order](r, "order")
		if err != nil {
			return false, err
		}

		return order.UserID == user.ID, nil
	})

	channel.Presence("teams.{team}", func(r *web.Request) (*broadcast.Member, error) {
		user := r.User[models.User]()
		if user == nil || strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
			return nil, nil
		}

		return &broadcast.Member{ID: strconv.FormatInt(user.ID, 10)}, nil
	})
}
```

```go
// 変更後
func Channels(channel *routing.Channels) {
	channel.Private("orders.{order}", func(r *web.Request, user *models.User) (bool, error) {
		order, err := model.FromRoute[models.Order](r, "order")
		if err != nil {
			return false, err
		}

		return order.UserID == user.ID, nil
	})

	channel.Presence("teams.{team}", func(r *web.Request, user *models.User) (*broadcast.Member, error) {
		if strconv.FormatInt(user.TeamID, 10) != r.PathValue("team") {
			return nil, nil
		}

		return &broadcast.Member{ID: strconv.FormatInt(user.ID, 10)}, nil
	})
}
```

チャンネルが型付きユーザーモデルなしで認証する場合（アプリケーションのユーザー型を知らない再利用可能なパッケージや署名付きトークンなど）は、`func(r *web.Request)`シグネチャを保ち、ゲスト確認をコールバックに任せる`channel.PrivateRequest`または`channel.PresenceRequest`に切り替えてください。

---

#### レイジーな`cache.Use`、`cache.Memo`、`cache.Lock`、`cache.RestoreLock`

`go.laravel.com/cache`では、ストアとロックのセレクタは最初に`ctx`を受け取らなくなり、冗長なコンテキスト引数がなくなりました。

- `cache.Named(ctx, name)` → `cache.Use(name)`
- `cache.Memo(ctx)` → `cache.Memo()`
- `cache.Lock(ctx, name, ttl)` → `cache.Lock(name, ttl)`
- `cache.RestoreLock(ctx, name, owner)` → `cache.RestoreLock(name, owner)`
- `cache.RestoreLock(ctx, name, "").ForceRelease(ctx)` → `cache.ForceReleaseLock(ctx, name)`

**探す対象:** `cache.Named(`、`cache.Memo(`、`cache.Lock(`、`cache.RestoreLock(`、`s.UseCache(`。

```go
// 変更前
reports := cache.Named(r, "database")
total, err := reports.Remember[int](r, "reports:total", time.Hour, countOrders)

theme, ok, err := cache.Memo(r).Get[string](r, "settings:theme")
acquired, err := cache.Lock(r, "reports", 10*time.Second).Run(r, generateReport)
_, err = cache.RestoreLock(ctx, "processing", j.Owner).Release(ctx)
err = cache.RestoreLock(r, "processing", "").ForceRelease(r)
s.UseCache(cache.Named(ctx, "database"))
```

```go
// 変更後
reports := cache.Use("database")
total, err := reports.Remember(r, "reports:total", time.Hour, countOrders)

theme, ok, err := cache.Memo().Get[string](r, "settings:theme")
acquired, err := cache.Lock("reports", 10*time.Second).Run(r, generateReport)
_, err = cache.RestoreLock("processing", j.Owner).Release(ctx)
err = cache.ForceReleaseLock(r, "processing")
s.UseCache(cache.Use("database"))
```

---

#### `storage.Stat`が`Disk.Metadata`を置き換え、さらにトップレベルの`storage.Build`も追加

`go.laravel.com/storage`では、`Disk.Metadata`が`Disk.Stat`に名前変更され、トップレベルの`storage.Stat`と`storage.Build`ヘルパが追加されました。

**探す対象:** `.Metadata(`、`storage.From(`、`storage.Build`。

```go
// 変更前
meta, err := storage.From(r).Metadata(r, "reports/monthly.csv")
diskMeta, err := storage.Use("s3").Metadata(r, "reports/monthly.csv")
imports, err := storage.From(ctx).Build(config.LocalDisk{Root: "/var/imports"})
```

```go
// 変更後
meta, err := storage.Stat(r, "reports/monthly.csv")
diskMeta, err := storage.Use("s3").Stat(r, "reports/monthly.csv")
imports, err := storage.Build(ctx, config.LocalDisk{Root: "/var/imports"})
```

---

#### `db.Writer`が`context.Context`を返します

`go.laravel.com/db`では、`db.Writer(ctx)`は、`*db.DB`の代わりに、接続のプライマリライタにバインドされた`context.Context`を返すようになりました（`db.Connection`と`db.Outside`と一致）。

**探す対象:** `db.Writer(`。

```go
// 変更前
post, err := db.Table("posts").On(db.Writer(r)).Find[models.Post](r, id)
```

```go
// 変更後
post, err := db.Table("posts").Find[models.Post](db.Writer(r), id)
// モデルと生のクエリでも動作します
post, err := model.Find[models.Post](db.Writer(r), id)
```

`*db.DB`ライタハンドルを直接必要とする場合は、`db.From(r).Writer()`を呼び出してください。

---

#### `redis.From`がデフォルトクライアントを返し、`redis.Manager`がレジストリ取得関数を置き換えます

`go.laravel.com/redis`では、`redis.Default(ctx)`が削除され、`redis.From(ctx)`がデフォルトの`redis.Client`を返すようになりました。動的な接続登録（`Add`と`Remove`）は`redis.Manager(ctx)`に移動しました。

**探す対象:** `redis.Default(`、`redis.From(`。

```go
// 変更前
views, err := redis.Default(r).Incr(r, "post:42:views").Result()
redis.From(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})
err = redis.From(ctx).Remove("team:" + team.Slug)
```

```go
// 変更後
views, err := redis.From(r).Incr(r, "post:42:views").Result()
redis.Manager(ctx).Add("team:"+team.Slug, config.RedisConnection{URL: team.RedisURL})
err = redis.Manager(ctx).Remove("team:" + team.Slug)
```

---

### 動作の変更と任意のクリーンアップ

- **スティッキーなデータベース接続のデフォルトが`true`になりました。** 読み取りレプリカを持つデータベース接続に書き込むリクエスト、コンソールコマンド、およびジョブは、その作業単位の残りの間、自動的にプライマリから読み取るようになりました。アプリケーションが意図的に非スティッキーな読み取りに依存している場合は、`DB_STICKY=false`（または名前付き`config.Connection`で`Sticky: config.NeverSticky`）を設定してください。
- **信頼済みプロキシ`"*"`は直接の呼び出し元プロキシのみを信頼します。** `TRUSTED_PROXIES="*"`は、`X-Forwarded-For`のすべてのホップではなく、直接のピア（`RemoteAddr`）のみを信頼するようになりました。アプリケーションが複数のプロキシの背後にある場合は、それらのIPまたはCIDRを明示的に設定してください。
- **`r.ValidateInto`、`r.ValidateInInto`、および`r.QueryInto`のインラインルール（任意）。** `rule.Field(...)`引数を`r.ValidateInto(&form, rules...)`、`r.ValidateInInto(bag, &form, rules...)`、および`r.QueryInto(&q, rules...)`に直接渡せるようになり、ハンドラで読み込んだ状態をバリデーションルールに渡すために、非公開フィールドを持つ使い捨てのフォーム構造体が必要なくなりました。
