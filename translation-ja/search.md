# 検索

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [検索エンジン](#search-engines)
    - [インデックスの作成](#creating-indexes)
- [モデルを検索可能にする](#making-models-searchable)
    - [検索タグ](#search-tags)
    - [エンジン固有の動作](#engine-specific-behavior)
    - [インデックスの名前](#naming-the-index)
    - [検索対象の行を選択する](#choosing-which-rows-are-searchable)
- [検索](#searching)
    - [フィルタと並び替え](#filtering-and-ordering)
    - [リレーションの読み込み](#loading-relationships)
    - [ペジネーション](#pagination)
    - [エンジンオプション](#engine-options)
- [セマンティック検索](#semantic-search)
    - [モデルの埋め込み](#embedding-your-models)
    - [意味による検索](#searching-by-meaning)
    - [ハイブリッド検索](#hybrid-search)
    - [エンジンに埋め込ませる](#letting-the-engine-embed)
- [インデックスを同期し続ける](#keeping-the-index-in-sync)
    - [同期のキューイング](#queueing-syncs)
    - [モデルイベントをスキップする書き込み](#writes-that-skip-model-events)
    - [同期の一時停止](#pausing-syncing)
    - [インポートとフラッシュ](#importing-and-flushing)
- [カスタムエンジン](#custom-engines)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

`search`パッケージは、[モデル](models.md)に全文検索とセマンティック検索を追加できます。たとえばブログでは、公開済みの記事だけを表示しながら、読者がタイトルと本文で投稿を検索できるようにできます。モデル上で検索が読むフィールドにタグを付け、`search.Query`を呼び出すと、一致するモデルが返され、通常のモデルクエリと同じようにフィルタ、並び替え、ペジネーションできます。

```go
// models/post.go
package models

import "time"

type Post struct {
	ID        int64     `json:"id"`
	UserID    int64     `json:"user_id" search:"filterable"`
	Title     string    `json:"title" search:"text,weight=3"`
	Body      string    `json:"body" search:"fulltext"`
	Category  string    `json:"category" search:"filterable"`
	Published bool      `json:"published" search:"filterable"`
	CreatedAt time.Time `json:"created_at" search:"filterable,sortable"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

次にハンドラは、読者の検索語を`search.Query`に渡して一致する投稿を取得します。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Limit(15).
	Get(r)
```

既定では、Laravelは`database`エンジンを使用し、これはモデルのテーブルに対して直接、`like`条件とPostgreSQL、MySQL、MariaDBのデータベースの全文インデックスを使って各検索を実行します。追加のサービスもデータの別コピーも必要としないため、最初に始める場所として最適です。

アプリケーションがデータベース検索の域を超えた場合、たとえば読者がタイプミス耐性を期待したり、テーブルが数百万行を保持したりするようになったら、環境変数を変更するだけで[Meilisearch](#meilisearch)、[Typesense](#typesense)、または[Turbopuffer](#turbopuffer)に切り替えられます。これらのサービスは検索可能な行の専用インデックスを保持し、Laravelはモデルが変化したときにそのインデックスを[同期](#keeping-the-index-in-sync)し続けます。モデル定義と検索クエリはエンジンをまたいで同じままです。

<a name="configuration"></a>
## 設定

`bootstrap/app.go`内の`Searchable`に、検索可能な各モデルのゼロ値をリストアップします。

```go
// bootstrap/app.go
Searchable: []any{models.Post{}},
```

Laravelはアプリケーションの起動時に、リストアップされた各モデルの検索タグを検証し、モデルに検索タグがないか未知のタグを使用している場合にエラーを返します。

Laravelは検索設定を環境変数から読み取ります。既定値はほとんどのアプリケーションで機能します。

| 変数 | 既定値 | 説明 |
| --- | --- | --- |
| `SEARCH_ENGINE` | `database` | 検索エンジンを選択します: `database`、`meilisearch`、`typesense`、`turbopuffer`、または`discard`。 |
| `SEARCH_QUEUE` | `false` | インデックスの同期をリクエスト中ではなく[キューに入ったジョブ](#queueing-syncs)から実行します。 |
| `SEARCH_PREFIX` | プレフィックスなし | すべてのインデックス名と同期ロックキーの先頭にテキスト（たとえば`staging_`）を付けて、検索サービスやキャッシュを共有するアプリケーションが衝突しないようにします。 |

<a name="search-engines"></a>
### 検索エンジン

`database`エンジンはPostgreSQL、MySQL、MariaDB、SQLiteを直接検索し、追加の環境変数を必要としません。インデックス作成と検索を無効にしたい場合（たとえば、本番のデータベースを共有するステージングサーバ上では）、`SEARCH_ENGINE=discard`を設定します。`discard`エンジンは何も保存せず、何も見つけず、何も埋め込まないため、[埋め込み生成器](#embedding-your-models)を呼び出すことはありません。

専用の検索サービスを使用するには、`.env`ファイルで`SEARCH_ENGINE`とそのサービスの認証情報を設定します。

<a name="meilisearch"></a>
#### Meilisearch

[Meilisearch](https://www.meilisearch.com)はオープンソースの検索エンジンで、セルフホストしたりMeilisearch Cloudで実行したりできます。`SEARCH_ENGINE`、サーバURL、およびマスタキーまたはAPIキーを設定します。

```ini
SEARCH_ENGINE=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

`MEILISEARCH_HOST`の既定値は`http://localhost:7700`です。マスタキーなしで起動したローカルサーバでは、`MEILISEARCH_KEY`を未設定のままにできます。

<a name="typesense"></a>
#### Typesense

[Typesense](https://typesense.org)はオープンソースの検索エンジンで、セルフホストしたりTypesense Cloudで実行したりできます。`SEARCH_ENGINE`と、サーバのホスト、ポート、プロトコル、APIキーを設定します。

```ini
SEARCH_ENGINE=typesense
TYPESENSE_HOST=127.0.0.1
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

`TYPESENSE_HOST`の既定値は`localhost`、`TYPESENSE_PORT`の既定値は`8108`、`TYPESENSE_PROTOCOL`の既定値は`http`です。

<a name="turbopuffer"></a>
#### Turbopuffer

[Turbopuffer](https://turbopuffer.com)はオブジェクトストレージ上に構築されたホスト型検索エンジンです。`SEARCH_ENGINE`、APIキー、および既定の`gcp-us-central1`と異なる場合はリージョンを設定します。

```ini
SEARCH_ENGINE=turbopuffer
TURBOPUFFER_API_KEY=tpuf_your_key
TURBOPUFFER_REGION=gcp-us-central1
```

<a name="creating-indexes"></a>
### インデックスの作成

専用の検索エンジンは、[検索タグ](#search-tags)から導かれるインデックス設定（どのフィールドが検索可能、フィルタ可能、並び替え可能かなど）を追跡します。`search:index`を実行して不足しているインデックスを作成し、それらの設定をプッシュします。

```shell
laravel search:index
```

事前に`search:index`を実行する必要があるかどうかはエンジンによります。

- **Meilisearch**はフィルタ、並び替え、埋め込み生成器を使用する前に`search:index`が必要です。Meilisearchはそれらの設定がプッシュされるまでフィルタと並び替えを拒否するためです。Laravelは設定の更新が完了するまで待つので、デプロイ直後の検索でもその設定が使われます。
- **Typesense**は最初の書き込み時に不足しているコレクションを自動作成するので、既存のコレクションに新しいタグ付きフィールドを追加する場合にのみ`search:index`が必要です。
- **Turbopuffer**は書き込みのたびに名前空間を作成してスキーマを自動適用するので、`search:index`を先に実行せずにすぐドキュメントの書き込みを始められます（実行するとスキーマ変更を次の書き込みより前にプッシュします）。
- **`database`と`discard`**は別のインデックスを保持しないので、`search:index`と`search:delete-index`は何もすることがないと報告します。

TypesenseもTurbopufferも既存フィールドの型は変更できないので、タグ付きフィールドのGo型を変更した後は、`search:delete-index`、`search:index`、`search:import`を実行してインデックスを再構築します。何も変わっていなければ`search:index`を再実行しても安全なので、デプロイスクリプトで`search:import`の前に含めてもよいです。

特定のモデルのインデックスを作成または更新するには、その名前を渡します。

```shell
laravel search:index Post
```

まだ存在しないインデックスを検索しても、失敗せず空の結果が返るので、初回インポート前でもページは動作し続けます。新しいサーバでの検索がまったく何も見つけない場合は、`SEARCH_PREFIX`がインデックス作成時に使ったプレフィックスと一致しているか確認します。

ドキュメントと設定をすべて含めてインデックスを削除するには（たとえば`SearchIndex`でインデックス名を変更した後）、モデル名またはインデックス名を指定して`search:delete-index`を実行します。名前がすでにそのプレフィックスで始まっていない限り、`SEARCH_PREFIX`は自動的に付加されます。

```shell
laravel search:delete-index Post
laravel search:delete-index old_posts
```

インデックスが存在しない場合、コマンドは削除するものがないと表示し、それでも成功するので、古いインデックスを掃除するデプロイスクリプトは何度実行しても安全です。

<a name="making-models-searchable"></a>
## モデルを検索可能にする

モデルを検索可能にするには、検索が読むフィールドに`search`構造体タグを追加し、`bootstrap/app.go`の`Searchable`にモデルのゼロ値をリストアップします。

```go
// models/post.go
package models

type Post struct {
	ID        int64  `json:"id"`
	Title     string `json:"title" search:"text"`
	Published bool   `json:"published" search:"filterable"`
}
```

<a name="search-tags"></a>
### 検索タグ

検索はタグを付けたフィールドだけを読むので、`stripe_customer_id`のようなタグのないカラムはインデックスに含まれません。フィールドに`text`タグを付けると、検索可能なテキストとしてマークされます。1つのテキストフィールドの一致を別のフィールドより上位にランク付けしたい場合（フィールドの重みに対応するエンジンでは）、`weight=N`を追加します。

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

フィルタと並び替えにもタグが必要です。検索はインデックスが追跡しているフィールドでしかフィルタや並び替えができないためです。フィールドに`filterable`タグを付けると検索クエリでフィルタ可能になり、`sortable`を付けると並び替え可能になります。タグはカンマで組み合わせます（`search:"filterable,sortable"`または`search:"text,filterable"`）。

各検索タグは、インデックスがそのフィールドをどう扱うかを制御します。

| タグ | 目的 |
| --- | --- |
| `text` | フィールドを検索可能なテキストとしてマークします。 |
| `weight=N` | 重みに対応するエンジンで、このテキストフィールドの一致をより軽いフィールドより上位にランク付けします。 |
| `filterable` | フィールドを検索フィルタで利用可能にします。 |
| `sortable` | フィールドを検索結果の並び替えで利用可能にします。 |

テキストタグは文字列フィールドに適用され、検索可能なモデルには少なくとも1つ必要です。`filterable`と`sortable`は文字列、数値、真偽値、`time.Time`フィールド、およびテキストにマーシャルされる型（`uuid.UUID`など）に適用されます。モデルの主キーは常にインデックスされ、タグなしでフィルタや並び替えができます。主キーにはテキスト検索用のタグを付けられません。クエリがIDかもしれない場合は、代わりにハンドラで主キーによって行を探してください。

<a name="engine-specific-behavior"></a>
### エンジン固有の動作

モデル定義と検索クエリはエンジンをまたいで同じままですが、各エンジンにはテキストのマッチング、フィールドのインデックス、結果の並び替えにおいて独自の強みと細かな違いがあります。エンジンを選択したり切り替えたりする際は、次の詳細を念頭に置いてください。

<a name="database-engine"></a>
#### データベース

`database`エンジンでは、`text`は大文字小文字を区別しない部分文字列の`like`マッチ（`%terms%`）を実行し、`weight=N`は無視されます。データベースクエリでより良いパフォーマンスやより厳密なマッチングが必要な場合は、2つの追加のテキストタグを使えます。

- `prefix`は標準のインデックスを使用できる前方一致の`like`マッチ（`terms%`）を実行し、メールアドレスやスラッグのようなフィールドに適しています。
- `fulltext`は関連度でランク付けされる単語ベースの全文検索を実行し、自己紹介や記事本文のような長いテキストに適しています。

```go
// models/user.go
package models

type User struct {
	ID    int64  `json:"id"`
	Name  string `json:"name" search:"text"`
	Email string `json:"email" search:"prefix"`
	Bio   string `json:"bio" search:"fulltext"`
}
```

専用エンジンは`prefix`と`fulltext`を`text`と同じように扱います。すでにトークン化、前方一致、全文インデックスを自動的に処理するためです。

`fulltext`フィールドはPostgreSQL、MySQL、MariaDBでは全文インデックスが必要です。マイグレーションで[`table.FullText`](schema.md#creating-indexes)を使って作成します。

```go
table.Text("body")
table.FullText("body")
```

<a name="meilisearch-and-typesense"></a>
#### MeilisearchとTypesense

MeilisearchとTypesenseは任意の部分文字列ではなく、タイプミス耐性を備えた単語全体と単語のプレフィックスにマッチするので、`onara`は「Editorial Carbonara」にマッチせず、`otw`は「Taylor Otwell」にマッチします。

Typesenseでは主キーがテキストとして保存されるため、検索で主キーによる並び替えや、`WhereLt`、`WhereLe`、`WhereGt`、`WhereGe`によるフィルタはできません（`WhereEq`、`WhereNe`、`WhereIn`、`WhereNotIn`のみ）。

<a name="turbopuffer-engine"></a>
#### Turbopuffer

Turbopufferは単語全体にマッチし、検索語の最後の単語をプレフィックスとして扱います。Turbopufferは検索語を持つクエリの並び替えをサポートしないので、検索語が空でない限り、`OrderBy`、`Latest`、`Oldest`はそこでエラーを返します。

<a name="naming-the-index"></a>
### インデックスの名前

既定では、検索可能な各モデルのインデックスはそのテーブルにちなんで命名され、先頭に`SEARCH_PREFIX`が付きます。`database`エンジンでは、インデックスはテーブルそのものです。別のインデックス名にしたい場合（たとえば2つのモデルが1つのテーブルを共有する場合）は、モデルに`SearchIndex`メソッドを定義します。

```go
func (Post) SearchIndex() string {
	return "articles"
}
```

<a name="choosing-which-rows-are-searchable"></a>
### 検索対象の行を選択する

既定では、モデルのテーブルのすべての行が検索可能です。一部の行だけが検索結果に表示されるべき場合（公開済みの投稿のみで、下書きは絶対に表示しないなど）は、モデルに`SearchIndexed`メソッドを定義します。このメソッドはモデルのクエリを受け取り、絞り込みます。すべての検索、同期、インポートはそのメソッドが返すクエリから始まるので、`WhereEq("published", true)`がなくても下書きが表示されることはありません。

```go
func (Post) SearchIndexed(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereEq("published", true)
}
```

`SearchIndexed`は通常のモデルクエリを使うので、あらゆる条件と`With`によるイーガーローディングをサポートします。

<a name="searching"></a>
## 検索

モデル型と探す語を指定して`search.Query`を呼び出し、`Get`、`First`、`Keys`、`Paginate`、`SimplePaginate`などの終端メソッドで実行します。既定では、結果は関連度でランク付けされます。たとえばこのハンドラは、[`r.Query`](requests.md#query-string-input)を使って`q`クエリパラメータを読み取り、一致する投稿をJSONとして返します。

```go
// handlers/posts/index.go
package posts

import (
	"go.laravel.com/search"
	"go.laravel.com/web"

	"app/models"
)

type PostSearch struct {
	Q string `json:"q"`
}

func Index(r *web.Request) *web.Response {
	params, err := r.Query[PostSearch]()
	if err != nil {
		return web.Fail(err)
	}

	posts, err := search.Query[models.Post](params.Q).Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(posts)
}
```

`Get`のほか、最良の一致だけを取得したり、結果数を制限したり、モデルを読み込まずに一致する主キーだけを取得したりできます。

```go
post, err := search.Query[models.Post]("carbonara").First(r)

posts, err := search.Query[models.Post]("carbonara").Limit(5).Get(r)

ids, err := search.Query[models.Post]("carbonara").Keys(r)
```

`First`は何も一致しない場合、`*db.NotFoundError`（`404`で応答します）を返します。結果をペジネーションするには、[ペジネーション](#pagination)で説明するように`Paginate`または`SimplePaginate`を呼び出します。

<a name="filtering-and-ordering"></a>
### フィルタと並び替え

検索はモデルクエリと同じフィルタ条件を受け付けます。カラムと値を比較するには`WhereEq`、`WhereNe`、`WhereLt`、`WhereLe`、`WhereGt`、`WhereGe`を使い、値のスライスと比較するには`WhereIn`または`WhereNotIn`を使います。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereNe("user_id", user.ID).
	WhereGe("created_at", time.Now().AddDate(0, 0, -30)).
	Limit(20).
	Get(r)
```

既定では、結果は関連度でランク付けされます。別のフィールドで並び替えるには、`OrderBy`または`OrderByDesc`を呼び出します。`Latest()`と`Oldest()`は、`Latest("published_at")`のように別のカラムを渡さない限り`created_at`で並び替えます。使用するカラムには`search:"sortable"`タグを付けます。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Latest().
	Get(r)
```

外部キーは最もよく使うフィルタの1つです（たとえばマルチテナントアプリケーションでドキュメントを現在のチームに限定する場合）。外部キーに`search:"filterable"`タグを付けて、すべての検索でそれによってフィルタします。

```go
type Document struct {
	ID     int64  `json:"id"`
	TeamID int64  `json:"team_id" search:"filterable"`
	Title  string `json:"title" search:"text"`
}

documents, err := search.Query[models.Document](terms).
	WhereEq("team_id", team.ID).
	Paginate(r, r.Page(15))
```

読者が検索ボックスの横でカテゴリを選べる場合、カテゴリを選んだときだけカテゴリでフィルタするには`WhereEqIf`を使います。最初の引数がLaravelがフィルタを追加するかどうかを決めるので、`0`や`false`のような値でもフィルタできます。

```go
type PostSearch struct {
	Q        string `json:"q"`
	Category string `json:"category"`
}

params, err := r.Query[PostSearch]()
if err != nil {
	return web.Fail(err)
}

posts, err := search.Query[models.Post](params.Q).
	WhereEq("published", true).
	WhereEqIf(params.Category != "", "category", params.Category).
	Paginate(r, r.Page(15))
```

複数の条件節が同じ条件に依存する場合は、コールバックを`When`に渡します。たとえば、サインインした著者が「自分の投稿のみ」をチェックした場合、検索をその著者の投稿に限定し、新しいものから表示できます。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	When(onlyMine, func(q *search.Builder[models.Post]) *search.Builder[models.Post] {
		return q.WhereEq("user_id", user.ID).Latest()
	}).
	Get(r)
```

各フィルタにはそのフィールドの型の値を渡します。たとえば`team_id`には整数、`published`には`bool`、`created_at`には`time.Time`です。Laravelは渡された値をそのままエンジンに送り、`time.Time`はインデックスが保持しているUnix秒に変換するので、クエリ文字列から読み取った日付や数値はフィルタする前にパースしてください。

各`Where`メソッドは、すべての一致が満たす必要のある条件を追加します。1つのフィールドの複数の値のいずれかに一致させる（2つのカテゴリのどちらかの投稿など）には、`WhereIn`を使います。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	WhereIn("category", []string{"go", "rust"}).
	Get(r)
```

検索は主キーまたは`filterable`タグの付いたフィールドでのみフィルタでき、主キーまたは`sortable`タグの付いたフィールドでのみ並び替えできます。

<a name="loading-relationships"></a>
### リレーションの読み込み

検索は通常のモデルを返すので、モデルクエリと同じように`With`でその[リレーション](model-relationships.md)をイーガーロードできます。

```go
posts, err := search.Query[models.Post](terms).
	With("user").
	Paginate(r, r.Page(15))
```

モデルのすべての検索でリレーションをイーガーロードするには、[`SearchIndexed`](#choosing-which-rows-are-searchable)の中で`With`を呼び出します。

<a name="pagination"></a>
### ペジネーション

検索結果をペジネーションするには、`Paginate`または`SimplePaginate`を呼び出します。どちらも[ペジネーションガイド](pagination.md)で説明する同じ`*pagination.Paginator`と`*pagination.SimplePaginator`型を返します。ページリンクはリクエストのクエリ文字列全体を保持するので、`/posts?q=carbonara&sort=new`の2ページ目は`/posts?q=carbonara&sort=new&page=2`にリンクします。

```go
posts, err := search.Query[models.Post](terms).
	WhereEq("published", true).
	Paginate(r, r.Page(15))
```

`Paginate`は総ページ数を表示できるように一致するすべての行を数えます。前と次のリンクだけが必要な場合は、`SimplePaginate`を呼び出してカウントを省きます。

<a name="engine-options"></a>
### エンジンオプション

各検索サービスは、Meilisearchのフィールド値ごとの一致を数えるファセットのように、Laravelがラップしていない機能を提供します。サービス独自のパラメータは`Options`で渡し、送信リクエストにマージされます。サービスの完全なJSONレスポンスを`map[string]any`として必要な場合は`Raw`を呼び出します。`database`エンジンはリクエストを送信しないので、そこで`Options`や`Raw`を使った検索はエラーを返します。この例では、ハンドラが著者ごとに一致する投稿を数えます。

```go
results, err := search.Query[models.Post](terms).
	Options(map[string]any{"facets": []string{"user_id"}}).
	Raw(r)
if err != nil {
	return web.Fail(err)
}

return web.JSON(results["facetDistribution"])
```

Laravelが送るパラメータと同じ名前のオプションは、Laravelの値を置き換えます。たとえばMeilisearchの`filter`やTypesenseの`filter_by`を渡すとLaravelが生成したフィルタが置き換わり、`per_page`のようなページングオプションを渡すと`Limit`と`Paginate`が上書きされます。

ネイティブのフィルタオプションを渡すことは、異なるフィールドにまたがる`OR`条件を表現する方法でもあります。Laravelが構築するすべてのフィルタ（`team_id`のようなテナントフィルタを含む）を置き換えるので、必要な条件をすべて式に含めてください。たとえばMeilisearchで、`team_id`、`shared`、`owner_id`に`filterable`タグが付いている場合。

```go
filter := fmt.Sprintf(
	"team_id = %d AND (shared = true OR owner_id = %d)",
	team.ID,
	user.ID,
)

documents, err := search.Query[models.Document](terms).
	Options(map[string]any{"filter": filter}).
	Get(r)
```

<a name="semantic-search"></a>
## セマンティック検索

テキスト検索は読者の言葉を含む投稿を見つけますが、読者は望むものを別の言葉で表現することがよくあります。「pasta recipes」と入力する人は、「pasta」という単語を一度も使っていなくても「How I make carbonara」というタイトルの投稿を求めています。

セマンティック検索は意味によって投稿をマッチします。埋め込みモデルは各投稿のテキストを埋め込み（類似した意味のテキストを近くに配置する数値のリスト）に変換し、各検索は読者の検索語を保存された埋め込みと比較します。

<a name="embedding-your-models"></a>
### モデルの埋め込み

モデルを意味で検索可能にするには、モデルに`SearchEmbeddingDimensions`を定義し、埋め込みモデルが生成する次元数を返します（たとえばOpenAIの`text-embedding-3-small`では1,536）。

```go
// models/post.go
func (Post) SearchEmbeddingDimensions() int {
	return 1536
}
```

Laravelがそれらのベクトルをどう保存するかは検索エンジンによります。

- **Meilisearch、Typesense、Turbopuffer**は各モデルの埋め込みを他のフィールドと一緒に検索インデックスに直接保存するので、データベーステーブルに`embedding`カラムは不要です。`SearchEmbeddingDimensions`を追加した後、インデックスにベクトルフィールドが含まれるように`search:index`を実行し（MeilisearchとTypesenseでは）、次に[`search:import`](#importing-and-flushing)を実行して既存の行を埋め込みます。
- **`database`**は各モデルの埋め込みをモデルのテーブル上の`embedding`という名前のベクトルカラムに保存します（pgvectorを使用するPostgreSQLとMariaDB 11.7+でサポート）。

<a name="storing-embeddings-in-your-database"></a>
#### データベースに埋め込みを保存する

`database`エンジンを使用している場合は、マイグレーションで同じ次元数のNULL許容な`embedding`ベクトルカラムを追加します。モデルの構造体にそのフィールドは必要ありません。PostgreSQLでは、必要であればpgvectorをインストールするために最初に`schema.EnsureVectorExtension`を呼び出します。

```go
// database/migrations/2026_11_21_090000_add_embedding_to_posts_table.go
func addEmbeddingToPostsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Alter(ctx, "posts", func(table *schema.Blueprint) {
		table.Vector("embedding", 1536).Nullable()
	})
}
```

PostgreSQLでは、`.Index()`をチェーンする（または`table.VectorIndex("embedding")`を呼び出す）ことで、大きなテーブルでのセマンティック検索を高速化するHNSWベクトルインデックスを追加できます。詳しくは[スキーマビルダガイドのベクトルカラムのセクション](schema.md#vector-columns)を参照してください。

```go
table.Vector("embedding", 1536).Nullable().Index()
```

<a name="registering-an-embedder"></a>
#### 埋め込み生成器の登録

Laravelは、設定された`AI_EMBEDDINGS_PROVIDER`と`SearchEmbeddingDimensions`が返す次元数を使用して、[AI SDK](ai.md#embeddings)で自動的に埋め込みを生成し、ドキュメントとクエリのヒントおよびキャッシュを代わりに処理します。`bootstrap/app.go`で追加の設定は必要ありません。

検索が使う埋め込み生成器をオーバーライドしたい場合（たとえば別のプロバイダやモデルを対象にする場合）は、`search.Embedder`を実装し（入力テキストごとに同じ順序で1つの`db.Vector`を返します）、`bootstrap/app.go`で`SearchEmbedder`として登録します。

```go
// services/embedder.go
package services

import (
	"context"

	"go.laravel.com/ai"
	"go.laravel.com/db"
)

type Embedder struct{}

func (Embedder) Embed(ctx context.Context, texts []string) ([]db.Vector, error) {
	res, err := ai.Embeddings(texts...).
		Provider("openai").
		Dimensions(1536).
		Run(ctx)
	if err != nil {
		return nil, err
	}

	return res.Embeddings, nil
}
```

```go
// bootstrap/app.go
return laravel.Options{
	SearchEmbedder: services.Embedder{},
	// ...
}
```

Laravelはモデルを[同期](#keeping-the-index-in-sync)するたびに埋め込みます（1回の呼び出しにつき最大100行）。`database`エンジンでも、Laravelは`model.Create`の後とタグ付きフィールドの更新後にモデルを埋め込み、別の同期をトリガーせずにベクトルを`embedding`カラムに保存します。すでに存在する行を埋め込むには、[`search:import`](#importing-and-flushing)を実行します。

<a name="customizing-the-embedded-text"></a>
#### 埋め込むテキストのカスタマイズ

既定では、Laravelは`text`、`prefix`、`fulltext`タグが付いた空でないすべてのテキストフィールドを空行で結合して埋め込みます。タグのないカラムは埋め込まれたりインデックスに送られたりすることはありません。

埋め込まれるテキストをカスタマイズするには（たとえば本文がモデルのトークン上限を超える場合にタイトルだけを埋め込む）、`SearchEmbeddingInput`を定義します。Laravelは`SearchEmbeddingInput`がどのフィールドを読むかを知ることができないので、[`SearchNeedsReindex`](#keeping-the-index-in-sync)も定義しない限り、これを定義するとすべての更新で同期されます。

```go
func (p Post) SearchEmbeddingInput() string {
	return p.Title
}
```

埋め込むテキストが空白の場合、Laravelは埋め込み生成器の呼び出しをスキップし、モデルに保存された埋め込みを消去します。

<a name="searching-by-meaning"></a>
### 意味による検索

`Semantic`を呼び出すと、保存された埋め込みが読者の検索語の埋め込みにどれだけ近いかで投稿をランク付けし、最も類似したものを最初にします。Laravelは検索実行時に検索語を埋め込み、投稿のテキストと直接マッチしないので、「pasta recipes」でカルボナーラの投稿が見つかります。

```go
posts, err := search.Query[models.Post]("pasta recipes").
	Semantic().
	Limit(10).
	Get(r)
```

近さはコサイン類似度で測定され、1は同じ意味を表し、無関係なテキストでは値が0に近づきます。`database`エンジンでは、セマンティック検索は既定で類似度が`0.4`以上の投稿を保持します。Meilisearch、Typesense、Turbopufferは独自のカットオフなしで、すべての投稿を類似度でランク付けします。カットオフを自分で設定するには`MinSimilarity`を渡します。Turbopufferには類似度カットオフがないので、そこで`MinSimilarity`はエラーを返します。

```go
posts, err := search.Query[models.Post](q).
	Semantic().
	MinSimilarity(0.5).
	Paginate(r, r.Page(15))
```

Meilisearchでは、`MinSimilarity`はコサイン類似度ではなくMeilisearchのランキングスコアのしきい値で、無関係な意味の投稿はそこで約0.5のスコアになります。

各埋め込みモデルはコサイン類似度スコアを異なるように分布させるので、いくつかのサンプルクエリを試し、無関係な結果が始まるしきい値に引き上げて、自分のデータに合わせて`MinSimilarity`を調整する必要があるかもしれません。

フィルタ、`With`、`Limit`、およびすべての終端メソッドはテキスト検索と同じように動作します。順序を類似度が決めるので、セマンティック検索で`OrderBy`、`OrderByDesc`、`Latest`、`Oldest`を呼び出すと、競合を名指しするエラーが返ります。検索語が空のセマンティック検索やハイブリッド検索もエラーを返すので、検索ボックスが空のときはテキスト検索にフォールバックしてください。

<a name="hybrid-search"></a>
### ハイブリッド検索

セマンティック検索は正確なキーワードや製品コードを含む投稿を見逃すことがあり、テキスト検索は同じ考えを別の言葉で表現した投稿を見逃すことがあります。`Hybrid`を呼び出すと両方を組み合わせ、テキストのランキングとセマンティックのランキングをマージして、両方で良いスコアの投稿が先に表示されます。

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Paginate(r, r.Page(15))
```

テキストとセマンティックのランキングは既定で等しい重み（`1`と`1`）を持ちます。一方を他方より重視するには、テキストの重みに続けてセマンティックの重みを指定して`Weights`を呼び出します。数値は相対的で、`1`と`2`を渡すとセマンティックな意味がテキストマッチングの2倍の影響力を持ちます。これは読者があなたの正確な用語をめったに当てないヘルプセンターでうまく機能します。

```go
posts, err := search.Query[models.Post](q).
	Hybrid().
	Weights(1, 2).
	Paginate(r, r.Page(15))
```

`MinSimilarity`はハイブリッド検索のセマンティック部分の最小類似度を設定するので、読者の言葉にも意味にもマッチしない投稿は決して表示されません。

各エンジンは独自の方法で2つのランキングをマージするので、同じ検索でもエンジンごとに投稿の順序が異なることがあります。

<a name="letting-the-engine-embed"></a>
### エンジンに埋め込ませる

アプリケーションから埋め込みプロバイダを呼び出したくない場合は、Meilisearch、Typesense、Turbopufferがドキュメントと検索語の埋め込みを自ら生成できます。モデルには標準の`search`タグだけが必要で、`SearchEmbeddingDimensions`メソッドも`SearchEmbedder`の登録も不要です。

```go
// models/post.go
package models

type Post struct {
	ID    int64  `json:"id"`
	Title string `json:"title" search:"text,weight=3"`
	Body  string `json:"body" search:"text"`
}
```

以下に示す例のいずれかを使って、選択したエンジンの埋め込み環境変数を設定すれば、`Semantic()`と`Hybrid()`は自動的に機能します。

<a name="typesense-embeddings"></a>
#### Typesense

Typesenseがサポートするモデル（組み込みの`ts/all-MiniLM-L12-v2`など）を`TYPESENSE_EMBEDDING_MODEL`に設定し、`laravel search:index`を実行します。このコマンドはTypesenseがモデルのテキストフィールドから計算する`embedding`フィールドを追加します。

```ini
TYPESENSE_EMBEDDING_MODEL=ts/all-MiniLM-L12-v2
```

<a name="turbopuffer-embeddings"></a>
#### Turbopuffer

あなたのリージョンで利用可能な[Turbopufferの埋め込みモデル](https://turbopuffer.com/docs/embedding)の1つを`TURBOPUFFER_EMBEDDING_MODEL`に設定します。Laravelは各投稿のテキストフィールドを空行で結合し、Turbopufferが埋め込む`embedding_input`属性に書き込みます。

```ini
TURBOPUFFER_EMBEDDING_MODEL=openai/text-embedding-3-small
```

Turbopufferは埋め込みトークンごとに課金するので、毎回のデプロイではなく、一度`laravel search:import`を実行して既存の行を埋め込みます。`TURBOPUFFER_EMBEDDING_MODEL`を設定する前からのドキュメントが名前空間にすでに存在する場合は、`search:delete-index`、`search:index`、`search:import`で名前空間を再構築します。

<a name="meilisearch-embeddings"></a>
#### Meilisearch

Meilisearchが自ら実行するHugging Faceモデルでは`MEILISEARCH_EMBEDDING_SOURCE`を`huggingFace`に、または`openAi`に設定し、`MEILISEARCH_EMBEDDING_MODEL`でモデルを指定します。OpenAIモデルには`MEILISEARCH_EMBEDDING_API_KEY`も必要です。

```ini
MEILISEARCH_EMBEDDING_SOURCE=huggingFace
MEILISEARCH_EMBEDDING_MODEL=BAAI/bge-small-en-v1.5
```

```ini
MEILISEARCH_EMBEDDING_SOURCE=openAi
MEILISEARCH_EMBEDDING_MODEL=text-embedding-3-small
MEILISEARCH_EMBEDDING_API_KEY=sk-your-key
```

Meilisearchは埋め込み生成器の設定を各インデックスの設定に保存するので、検索可能なインデックスに埋め込み生成器を登録するには`laravel search:index`を実行します（データがまだない新しいアプリケーションでも）。Meilisearchは各モデルのタグ付きテキストフィールドを空行で結合したものの最初の400バイトを埋め込みます。

後でソース、モデル、またはタグ付きテキストフィールドを変更した場合（または`MEILISEARCH_EMBEDDING_SOURCE`を解除した場合）は、埋め込み生成器を更新または削除するために`laravel search:index`を再度実行します。

代わりに自分で埋め込み生成器を設定したい場合（たとえば[MeilisearchのAI搭載検索ガイド](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started)で説明されているようなカスタム`documentTemplate`を持つもの）は、代わりに`MEILISEARCH_EMBEDDER`をその名前に設定すると、`search:index`はその設定に手を付けません。

```ini
MEILISEARCH_EMBEDDER=posts
```

<a name="keeping-the-index-in-sync"></a>
## インデックスを同期し続ける

アプリケーションが検索可能なモデルで`model.Create`、`model.Update`、`model.Save`、`model.Delete`を呼び出すと、Laravelは書き込みの[データベーストランザクション](database.md#transactions)がコミットした後に行を同期します。トランザクションがロールバックされた場合は、何も同期されません。

TypesenseとTurbopufferは、同期された書き込みが返るとすぐに反映します。Meilisearchは書き込みをバックグラウンドで非同期に適用するので、新しい投稿や更新された投稿は、`model.Create`や`model.Update`が返った後、検索結果に表示されるまで少し時間がかかることがあります。

各同期は[`SearchIndexed`](#choosing-which-rows-are-searchable)を通じて行を再読み込みします。`SearchIndexed`がまだその行を返す場合は、Laravelはタグ付きフィールドをインデックスに送ります。返さない場合（たとえば投稿が非公開にされたり削除されたりした場合）は、Laravelはその行をインデックスから削除します。

検索タグだけを持つモデルは、タグ付きフィールドが変更されたときだけ更新時に同期するので、ページビューのたびに`model.Increment(r, &post, "views", 1)`を呼んでも同期はスキップされます。`SearchIndexed`や`SearchEmbeddingInput`を定義するモデルはすべての更新で同期します。任意のカラムへの更新が、その行がインデックスに属するかやその内容を変える可能性があるためです。代わりに同期をトリガーするカラムを指定するには、`SearchNeedsReindex`を定義します。

```go
func (Post) SearchNeedsReindex(e model.Updated[Post]) bool {
	for _, column := range []string{"title", "body", "published"} {
		if _, ok := e.Changed(column); ok {
			return true
		}
	}

	return false
}
```

同期中に検索エンジンが失敗した場合（たとえば検索サービスに到達できない場合）、行はすでに保存されており、リクエストを再試行すると二重に保存される可能性があるため、データベースの書き込みはそれでも成功します。`model.Create`などのモデル書き込みは`db.Transaction`の内側でも外側でも`nil`を返し、Laravelは同期エラーをアプリケーションのエラーリポータに報告します。短い障害中の自動リトライには、[キューによる同期](#queueing-syncs)を有効にします。サービスが復旧したら、`search.Sync`を呼び出すか[`search:import`](#importing-and-flushing)を実行して、逃した行を送ります。`search.Sync`を直接呼び出すので、同期エラーは呼び出し元に返されます。

`database`エンジンはテーブルを直接クエリし、[`SearchEmbeddingDimensions`](#embedding-your-models)を定義するモデルの埋め込みを除いて、同期する別のインデックスを持ちません。

<a name="queueing-syncs"></a>
### 同期のキューイング

既定では、Laravelはモデルを書き込むリクエストの間にインデックスを同期します。本番環境では、`SEARCH_QUEUE=true`を設定して同期を[キュー](queues.md)上で実行し、遅い検索サービスがWebリクエストを遅延させないようにします。

```ini
SEARCH_QUEUE=true
```

キューに入った同期はモデルのキーを運び、ワーカがそれを実行するときに行を再読み込みするので、インデックスは最新の保存バージョンを受け取ります。編集者が数秒の間に投稿を何度も自動保存すると、Laravelは単一行の同期を実行前に5秒間（最大1分）[デバウンス](queues.md#debounced-jobs)します。検索サービスが一時的に利用できない場合、キューに入った同期は1秒、5秒、30秒のバックオフで最大10回リトライした後、モデルとキーを名指しするエラー（`search: syncing models.Post 42: ...`）とともに失敗したジョブテーブルに移動します。

各単一行の同期はまた、古い遅い同期が新しい同期を上書きできないよう、既定の[キャッシュ](cache.md)ストアでその行のロックを取得します。キューに入った同期が行のロックを見つけると、キューにリリースし戻し、1秒後に再試行します。これは10回の試行のうちの1回に数えられます。デバウンスと行ロックの両方がキャッシュに存在するので、本番環境では`database`や`redis`のような共有キャッシュストアを使用してください。

デバウンスのウィンドウを調整するには、`bootstrap/app.go`の`laravel.Options`で[`Configure`コールバック](configuration.md#changing-laravels-configuration)に`cfg.Search.DebounceFor`と`cfg.Search.MaxWait`を設定します。

```go
// bootstrap/app.go
return laravel.Options{
	Configure: func(cfg *config.Config, env *config.Env) {
		cfg.Search.DebounceFor = 10 * time.Second
		cfg.Search.MaxWait = 2 * time.Minute
	},
	// ...
}
```

<a name="writes-that-skip-model-events"></a>
### モデルイベントをスキップする書き込み

`db.Table("posts").Update`や`Insert`のような一括クエリ操作は[モデルイベント](models.md#events)をディスパッチしないので、Laravelはそれらを自動的に同期しません。一括書き込みを実行した後は、モデル、モデルのスライス、またはモデルクエリを`search.Sync`に渡します。

```go
_, err := db.Table("posts").
	WhereEq("user_id", user.ID).
	Update(r, db.Values{"published": false})
if err != nil {
	return web.Fail(err)
}

err = search.Sync(r, model.Query[models.Post]().WhereEq("user_id", user.ID))
```

`search.Sync`は渡されたモデル、スライス、またはクエリから主キーを抽出し、[`SearchIndexed`](#choosing-which-rows-are-searchable)を通じて500件ずつのチャンクでデータベースを再クエリし、まだ一致する行をアップサートし、存在しなくなったか`SearchIndexed`にもう一致しないキーを削除します。`SEARCH_QUEUE=true`の場合、デバウンスなしで500行ごとに1つのジョブをキューにディスパッチします。

クエリはまだ存在する行だけを見つけるので、一括削除の後に`search.Sync`に渡されたクエリは、削除された投稿を見つけて削除できません。削除する前にそれらのキーを読み、次にそれらのキーだけを持つ投稿を`search.Sync`に渡します。各同期は実行時にその行を再び読み込み、行がなくなったキーを削除します。

```go
posts := model.Query[models.Post]().WhereEq("user_id", user.ID)

ids, err := posts.Pluck[int64](r, "id")
if err != nil {
	return web.Fail(err)
}

if _, err := posts.Delete(r); err != nil {
	return web.Fail(err)
}

deleted := make([]models.Post, len(ids))
for i, id := range ids {
	deleted[i] = models.Post{ID: id}
}

err = search.Sync(r, deleted)
```

<a name="pausing-syncing"></a>
### 同期の一時停止

各行を個別に同期せずに多くの行を書き込む必要がある場合（たとえば、後でテーブル全体をインポートするシーダの内部）、`search.Muted`でラップしたコンテキストを渡します。

```go
muted := search.Muted(ctx)

for _, post := range posts {
	if err := model.Create(muted, &post); err != nil {
		return err
	}
}
```

`search.Muted`は`ctx`を変更せずに派生コンテキストを返すので、`ctx`を使うその後の書き込みは通常どおり同期し続けます。他のモデルイベントリスナは書き込みのイベントを引き続き受け取り、`search.Sync`を明示的に呼び出すとミュートされたコンテキストの行も同期します。同期を含むすべてのイベントリスナをスキップするには、`event.Muted`を使用します。

<a name="importing-and-flushing"></a>
### インポートとフラッシュ

既存のモデルを検索可能にしたり、そのタグを変更したりする場合、モデル名（`Post`または`models.Post`）を指定して`search:import`を実行し、`SearchIndexed`が返すすべての行を500件ずつのチャンクでアップサートして、既存のドキュメントをその場で更新します。`SEARCH_QUEUE=true`の場合は、代わりに500行ごとに1つのジョブをキューに入れます。最初にインデックスをクリアするには（たとえば、`SearchIndexed`にもう一致しない古いドキュメントを削除するため）、`--fresh`を渡します。

```shell
laravel search:import Post
laravel search:import Post --fresh
```

再インポートせずにモデルのインデックスからすべてのドキュメントを削除するには、`search:flush`を実行します。

```shell
laravel search:flush Post
```

[`SearchEmbeddingDimensions`](#embedding-your-models)を定義するモデルの場合、`search:import`はすべての行の埋め込みも再生成します（`database`エンジンでも同様で、そこでは`embedding`カラムを設定します）。埋め込みモデルを切り替えたり、モデルが埋め込むテキストを変更した後に実行します。Laravelは埋め込みプロバイダを100行ずつのバッチで呼び出すので、大きなテーブルのインポートには時間がかかることがあります。

<a name="custom-engines"></a>
## カスタムエンジン

Laravelに同梱されていない検索サービス（Algoliaなど）を使いたい場合は、`search.Engine`を実装します。エンジンはドキュメントを保存し、一致するキーで検索に応答します。Laravelは各クエリを`search.Request`に変換し、フィルタと並び替えをタグに対して検証し、エンジンが返すキーのモデルを読み込むので、エンジンがモデルやデータベースクエリを見ることはありません。

```go
type Engine interface {
	Upsert(
		ctx context.Context,
		index *search.Index,
		documents []search.Document,
	) error
	Delete(ctx context.Context, index *search.Index, keys []any) error
	Search(
		ctx context.Context,
		index *search.Index,
		request search.Request,
	) (search.Hits, error)
	Flush(ctx context.Context, index *search.Index) error
	SyncIndex(ctx context.Context, index *search.Index) error
	DeleteIndex(ctx context.Context, name string) (bool, error)
}
```

`search.Index`はモデルのタグ付きフィールドを記述するので、エンジンはそれらから設定を導けます。`SyncIndex`はインデックスが存在しないときに作成し、それらの設定を送り、`search:index`は検索可能な各モデルに対してこれを呼び出します。エンジンを`bootstrap/app.go`の`Register`オプションで名前登録し、次に`SEARCH_ENGINE=algolia`で選択します。

```go
// bootstrap/app.go
return laravel.Options{
	// ...

	Register: func(app *laravel.Registrar) error {
		app.SearchEngine("algolia", algolia.New())

		return nil
	},
}
```

[パッケージ](packages.md#what-a-package-can-add)も、その`Register`メソッドの中で`app.SearchEngine`を使って同じように検索エンジンを登録します。`bootstrap/app.go`で登録されたエンジンは、同じ名前のパッケージのエンジンをオーバーライドします。

<a name="testing"></a>
## テスト

テストは`database`エンジンで実行することをお勧めします。テストデータベースを検索するので、テストは検索サービスなしで投稿を作成して検索できます。新しいアプリケーションは`tests/tests.go`で`SEARCH_ENGINE`を`database`に設定します。

```go
// tests/tests.go
laraveltest.Env(map[string]string{
	// ...
	"SEARCH_ENGINE": "database",
	// ...
}),
```

この例では、テストが2つの投稿を作成し、公開されたものを検索します。

```go
// tests/feature/search_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestSearchesFindOnlyPublishedPosts(t *testing.T) {
	client := tests.New(t)
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Carbonara at home", true
	})
	client.Create(factories.Post, func(p *models.Post) {
		p.Title, p.Published = "Draft about carbonara", false
	})

	posts, err := search.Query[models.Post]("carbonara").
		WhereEq("published", true).
		Get(client.Context())
	if err != nil || len(posts) != 1 || posts[0].Title != "Carbonara at home" {
		t.Errorf("found %v, %v, want only the published post", posts, err)
	}
}
```

ほとんどのテストが検索を気にしない場合は、代わりに`tests/tests.go`で`SEARCH_ENGINE`を`discard`に設定できます。`discard`エンジンは何も保持せず、何も見つけず、Laravelもそこでは何も埋め込まないので、[`SearchEmbeddingDimensions`](#embedding-your-models)を定義するモデルを作成しても埋め込み生成器は呼び出されません。検索するテストは、次に`laraveltest.Env(map[string]string{"SEARCH_ENGINE": "database"})`で再び`database`エンジンを設定します。

<a name="testing-against-a-dedicated-engine"></a>
#### 専用エンジンに対するテスト

エンジン固有の動作（Typesenseのタイプミス耐性など）は、実際のサービスに対してのみ現れます（[エンジン固有の動作](#engine-specific-behavior)を参照）。それらのテストは`integration`のようなビルドタグを付けたファイルに置き、`laraveltest.Env`で`SEARCH_ENGINE`をオーバーライドし、専用の`SEARCH_PREFIX`（`test_blog_`）を設定して、テストインデックスのフラッシュや削除が開発用インデックスに決して触れないようにします。

```go
//go:build integration

// tests/feature/search_integration_test.go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/search"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTypesenseToleratesTypos(t *testing.T) {
	client := tests.New(t, laraveltest.Env(map[string]string{
		"SEARCH_ENGINE": "typesense",
		"SEARCH_PREFIX": "test_blog_",
	}))

	client.Command("search:flush Post").AssertSuccessful()
	client.Command("search:index Post").AssertSuccessful()

	// 削除はテストコンテキストが終了する前に実行されるよう遅延する
	defer client.Command("search:delete-index Post")

	client.Create(factories.Post, func(p *models.Post) {
		p.Title = "Carbonara at home"
	})

	posts, err := search.Query[models.Post]("carbonra").Get(client.Context())
	if err != nil || len(posts) != 1 {
		t.Errorf("found %v, %v, want the carbonara post", posts, err)
	}
}
```

`integration`タグの付いたテストは`-tags`を付けて実行します。素の`go test ./...`はビルドタグのあるファイルを除外するので、日常のテスト実行に検索サービスは必要ありません。

```shell
go test -tags integration ./...
```

セマンティック検索は読者の検索語を埋め込むために`SearchEmbedder`を呼び出すので、セマンティック検索も統合テストのグループに入れてください。

> [!NOTE]
> MySQLとMariaDBでは、全文検索は未コミットのトランザクション内で書き込まれた行を見ることができず、リフレッシュされたテストは決してコミットされません。MySQLやMariaDBで`fulltext`検索をテストするには、[`laraveltest.SeedOnce`](testing.md#seeding-the-database)を使ってシーダで行を挿入します。この行はコミットされます。
