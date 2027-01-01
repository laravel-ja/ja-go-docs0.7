# データベース：モデルリレーション

- [イントロダクション](#introduction)
- [リレーションの宣言](#declaring-relationships)
    - [Has OneとHas Many](#has-one-and-has-many)
    - [Belongs To](#belongs-to)
    - [Belongs To Many](#belongs-to-many)
    - [Has One Of Many](#has-one-of-many)
    - [Has One ThroughとHas Many Through](#has-many-through)
    - [フィルタ付きリレーション](#filtered-relationships)
- [関連モデルのクエリ](#querying-related-models)
- [関連モデルによるフィルタリング](#filtering-by-related-models)
    - [親モデルによるフィルタリング](#filtering-by-a-parent-model)
    - [関連モデルの数によるフィルタリング](#filtering-by-the-number-of-related-models)
- [Eagerロード](#eager-loading)
    - [ネストしたEagerロード](#nested-eager-loading)
    - [Eagerロードの制約](#constraining-eager-loads)
    - [関連モデルのカウント](#counting-related-models)
    - [合計、極値、平均、存在](#sums-extremes-averages-and-existence)
    - [取得済みモデルへのロード](#loading-into-models-you-already-have)
    - [ロード済みリレーションの読み取り](#reading-loaded-relationships)
- [関連モデルの作成と更新](#creating-related-models)
- [結合行のアタッチと同期](#attaching-and-syncing-join-rows)
    - [結合行カラムの書き込み](#writing-join-row-columns)
- [結合行モデルの定義](#defining-join-row-models)
    - [結合行属性へのアクセス](#accessing-join-row-attributes)
    - [結合行の直接クエリ](#querying-join-rows-directly)
    - [結合行カラムによるフィルタと並び替え](#filtering-and-ordering-by-join-row-columns)
- [ポリモーフィックリレーション](#polymorphic-relationships)
    - [ポリモーフィックリレーションの宣言](#declaring-polymorphic-relationships)
    - [ポリモーフィックリレーションのロード](#loading-polymorphic-relationships)
    - [リレーションが参照するモデルによるフィルタリング](#filtering-polymorphic-relationships)
    - [ポリモーフィックリレーションの書き込み](#writing-polymorphic-relationships)
    - [多対多ポリモーフィックリレーション](#many-to-many-polymorphic-relationships)
- [リレーションのシリアライズ](#serializing-relationships)

<a name="introduction"></a>
## イントロダクション

データベースのテーブルはしばしば互いに関連しています。たとえば、ブログ記事はそれを書いたユーザーに属し、多数のコメントを持つことがあります。リレーションを使えば、こうしたつながりを[モデル](models.md)上で一度宣言できます。その後、関連モデルをロードし、それらでフィルタし、結合クエリを自分で書かずに作成できます。

リレーションは、リレーションの種類を指定する`model`タグを付けたモデルのフィールドです。たとえば、この`Post`はユーザーに属し、多数のコメントを持っています。

```go
// models/post.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Post struct {
	model.Model

	ID          int64      `json:"id"`
	UserID      int64      `json:"user_id"`
	Title       string     `json:"title"`
	Votes       int64      `json:"votes" db:",default"`
	PublishedAt *time.Time `json:"published_at"`
	CreatedAt   time.Time  `json:"created_at"`
	UpdatedAt   time.Time  `json:"updated_at"`

	User     *User     `json:"user,omitzero" model:"belongs_to"`
	Comments []Comment `json:"comments,omitzero" model:"has_many"`
}
```

```go
// models/comment.go
package models

import "go.laravel.com/model"

type Comment struct {
	model.Model

	ID       int64  `json:"id"`
	PostID   int64  `json:"post_id"`
	UserID   int64  `json:"user_id"`
	Body     string `json:"body"`
	Approved bool   `json:"approved" db:",default"`

	User *User `json:"user,omitzero" model:"belongs_to"`
}
```

リレーションを宣言すると、モデルをクエリするときに[eager-load](#eager-loading)できます。次のハンドラは投稿をその著者とコメントとともにロードし、著者とコメントを投稿自身のフィールドとして読み取ります。

```go
package posts

import (
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.Query[models.Post]().
		With("user", "comments").
		FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]any{
		"title":    post.Title,
		"author":   post.User.Name,
		"comments": len(post.Comments),
	})
}
```

リレーションのフィールドを読んでも、裏でクエリが実行されることはありません。必要なリレーションは事前に`With`でロードするか、`model.Related`で直接クエリします。すべてのクエリは`r`のようなコンテキストを受け取ります。そのため、コードのどこでデータベースとやり取りしているかが常に分かり、投稿をループしても各投稿ごとにこっそりクエリが実行されることはありません。

<a name="declaring-relationships"></a>
## リレーションの宣言

各リレーションの種類は、関連モデルを1つまたは複数保持します。たとえば、投稿には著者が1人いますがコメントは多数あるので、`User`フィールドはポインタ、`Comments`フィールドはスライスです。リレーションを宣言するには、フィールドにリレーションの種類のタグを付け、この表に示す型をフィールドに指定します。

| タグ | フィールド型 | 保持するもの |
| --- | --- | --- |
| `model:"has_one"` | `*Profile` | 外部キーがこのモデルを参照するモデル |
| `model:"has_many"` | `[]Comment` | 外部キーがこのモデルを参照するモデル群 |
| `model:"belongs_to"` | `*User` | このモデルの外部キーが参照するモデル |
| `model:"belongs_to_many"` | `[]Tag` | 結合テーブルがこのモデルにリンクするモデル |
| `model:"has_one_through,through=car.owner"` | `*Owner` | 別のリレーションを経由してたどるモデル（たとえば整備士の車のオーナー） |
| `model:"has_many_through,through=environments.deployments"` | `[]Deployment` | 別のリレーションを経由してたどるモデル（たとえばプロジェクトの環境のデプロイ） |
| `model:"morph_to"` | `Commentable`、インターフェイス | このモデルのタイプカラムとキーカラムが参照するモデル。複数の型のいずれか |
| `model:"morph_one,name=imageable"` | `*Image` | タイプカラムとキーカラムがこのモデルを参照するモデル |
| `model:"morph_many,name=commentable"` | `[]Comment` | タイプカラムとキーカラムがこのモデルを参照するモデル群 |
| `model:"morph_to_many,name=taggable"` | `[]Tag` | ポリモーフィック結合テーブルがこのモデルにリンクするモデル |
| `model:"morphed_by_many,name=taggable"` | `[]Post` | ポリモーフィック結合テーブルがこのモデルにリンクする1つの型のモデル |

`morph`系の種類は[ポリモーフィックリレーション](#polymorphic-relationships)で、投稿やビデオのコメントのように、複数の種類のモデルを参照します。

リレーションのフィールドはデータベースのカラムではないため、[Eagerロード](#eager-loading)でリレーションを要求するまで、クエリはそのフィールドを空のままにします。リレーションの名前はカラム名と同様にフィールド名のスネークケースなので、`Comments`は`comments`、`BlogPosts`は`blog_posts`です。この名前を`With`、`Has`、およびこのページのその他のメソッドに渡します。リレーション名を綴り間違えると、Laravelはパニックし、モデルが実際に持つリレーションを一覧表示します。

```text
model: Post has no relationship "coments": its relationships are user, comments
```

リレーションはキーとテーブルについてLaravelの命名規則に従います。カラムに別の名前がある場合は、`model:"belongs_to,foreign_key=author_id"`のように、種類の後にカンマを置いてタグ内で名前を指定できます。

<a name="has-one-and-has-many"></a>
### Has OneとHas Many

`has_many`リレーションは、モデルを任意の数の関連する行に接続します。たとえば、ユーザーは多数の投稿を持ち、各投稿の`user_id`カラムにそのユーザーのIDが入ります。デフォルトでは、Laravelは関連テーブルの外部キーを、このモデルの型名のスネークケースに`_id`を付けたものだと想定します（`User`なら`user_id`、`BlogPost`なら`blog_post_id`）。アプリケーションの`User`モデルに投稿を持たせるには、フィールドを追加します。

```go
// models/user.go
type User struct {
	model.Model

	ID    int64  `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email"`
	// その他のフィールド

	Posts []Post `json:"posts,omitzero" model:"has_many"`
}
```

`has_one`リレーションは、各ユーザーが高々1つの関連する行しか持たない場合も同じ規則に従います。たとえば、`user_id`カラムを持つ`Profile`などです。そのフィールドはポインタで、ユーザーにプロフィールがないときはnilのままです。

```go
Profile *Profile `json:"profile,omitzero" model:"has_one"`
```

関連モデルのカラムに別の名前がある場合や、このモデルのID以外を保持する場合は、`foreign_key`と`local_key`でカラムを指定します。たとえば、次のリレーションは`author_email`カラムがユーザーの`email`と一致する投稿を保持します。

```go
AuthoredPosts []Post `json:"authored_posts,omitzero" model:"has_many,foreign_key=author_email,local_key=email"`
```

<a name="belongs-to"></a>
### Belongs To

`belongs_to`リレーションは`has_one`または`has_many`リレーションの反対側です。このモデル上にある、関連モデルのIDを保持する外部キーカラムを読みます。デフォルトでは、外部キーはリレーション名に`_id`を付けたものなので、`User`は`user_id`を読みます。カラムがNULL許容（投稿の`editor_id`など）の場合は、キーのフィールドをポインタにします。そうすれば、編集者がいない投稿はnilの`Editor`をロードします。

```go
// models/post.go
type Post struct {
	model.Model

	ID       int64  `json:"id"`
	UserID   int64  `json:"user_id"`
	EditorID *int64 `json:"editor_id"`

	User   *User `json:"user,omitzero" model:"belongs_to"`
	Editor *User `json:"editor,omitzero" model:"belongs_to"`
}
```

カラムが規則に従わない場合は、タグ内で名前を指定します。`foreign_key`はこのモデルのカラム、`owner_key`はそれが一致する関連モデルのカラムです。たとえば、次の`Author`リレーションは投稿の`author_email`カラムを読み、そこにはIDではなくユーザーの`email`が入っています。

```go
Author *User `json:"author,omitzero" model:"belongs_to,foreign_key=author_email,owner_key=email"`
```

ユーザーが書いた投稿や編集した投稿を検索する方法は、[親モデルによるフィルタリング](#filtering-by-a-parent-model)のセクションを参照してください。

<a name="belongs-to-many"></a>
### Belongs To Many

双方向に機能するリレーションもあります。たとえば、投稿は多数のタグを持ち、各タグは多数の投稿に付くことがあります。`belongs_to_many`リレーションは、このような2つのモデルを結合テーブルを通じてリンクします。結合テーブルの各行は1つの投稿のキーと1つのタグのキーを保持します。両方のモデルでリレーションを宣言します。

```go
// models/post.go
type Post struct {
	model.Model

	ID int64 `json:"id"`
	// …

	Tags []Tag `json:"tags,omitzero" model:"belongs_to_many"`
}
```

```go
// models/tag.go
type Tag struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts []Post `json:"posts,omitzero" model:"belongs_to_many"`
}
```

デフォルトでは、Laravelは結合テーブルとそのカラムに次の名前を想定します。

| オプション | デフォルト | `Post`と`Tag`の場合 |
| --- | --- | --- |
| `table` | 両モデルの型名のスネークケースをアルファベット順に並べ、`_`で連結したもの | `post_tag` |
| `parent_column` | このモデルの型名のスネークケースに`_id`を付けたもの | `post_id` |
| `related_column` | 関連モデルの型名のスネークケースに`_id`を付けたもの | `tag_id` |

結合テーブルは[マイグレーション](migrations.md)で作成します。2つのキーカラムに一意のインデックスを付け、同じタグが1つの投稿に二重に付かないようにします。

```go
// database/migrations/2026_11_10_130000_create_post_tag_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createPostTagTable(ctx context.Context) error {
	return schema.Create(ctx, "post_tag", func(table *schema.Blueprint) {
		table.ForeignID("post_id").Constrained().CascadeOnDelete()
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()

		table.Unique("post_id", "tag_id")
	})
}
```

結合テーブルやそのカラムに別の名前がある場合は、タグでオプションを渡します。たとえば、次のリレーションは、ユーザーカラムが`member_id`である`role_user`テーブルからユーザーのロールを読みます。

```go
Roles []Role `json:"roles,omitzero" model:"belongs_to_many,table=role_user,parent_column=member_id,related_column=role_id"`
```

<a name="has-one-of-many"></a>
### Has One Of Many

ときには、モデルが多数の関連モデルを持っていても、必要なのはそのうち1つだけということがよくあります。たとえば、ユーザーは多数の注文をしているかもしれませんが、アカウントページには最新の注文しか表示しません。`has_many`フィールドの隣に、`of_many`オプション付きの`has_one`フィールドを宣言します。

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// …

	Orders      []Order `json:"orders,omitzero" model:"has_many"`
	LatestOrder *Order  `json:"latest_order,omitzero" model:"has_one,of_many=latest"`
}
```

`LatestOrder`はIDが最も大きい注文を保持し、`of_many=oldest`はIDが最も小さい注文を選びます。注文をしていないユーザーでは、このフィールドはnilのままです。

別のカラムで選ぶ場合（たとえば注文日時や金額）は、`max:`または`min:`の後にカラム名を指定します。次のリレーションは、最も最近に注文された注文と最も高額な注文を選びます。

```go
LatestOrder  *Order `json:"latest_order,omitzero" model:"has_one,of_many=max:placed_at"`
LargestOrder *Order `json:"largest_order,omitzero" model:"has_one,of_many=max:price"`
```

2つの注文が同じ最大価格を持つ場合、LaravelはIDが大きい方の注文を選び、`min:`はIDが小さい方の注文を選びます。カラムがNULLの注文が選ばれることはありません。`morph_one`と[`has_one_through`](#has-many-through)リレーションも`of_many`を受け付けます。

`of_many`付きの`has_one`リレーションは、他の`has_one`リレーションと同様に`With`、`WithCount`、`HasWhere`で機能します。条件はリレーションが選んだ注文に適用されます。たとえば、次のクエリは、最新の注文がまだ保留中のユーザーを検索し、保留中の注文を1つでも持つユーザーを検索するわけではありません。

```go
waiting, err := model.Query[models.User]().
	HasWhere("latest_order", func(q *model.Builder[models.Order]) *model.Builder[models.Order] {
		return q.WhereEq("status", "pending")
	}).
	With("latest_order").
	Get(r)
```

[制約付きEagerロード](#constraining-eager-loads)も、Laravelが注文を選んだ後に適用されます。つまり、`WithWhere("latest_order", ...)`は、ユーザーの最新注文がその条件を満たすときにだけその注文をロードします。条件を満たす注文の中で最新のものを取得したい場合（たとえば最新の支払い済み注文）は、リレーションに[`scope`](#filtered-relationships)を付けてください。Laravelは注文を選ぶ前にスコープを適用します。

<a name="has-many-through"></a>
### Has One ThroughとHas Many Through

スルーリレーションは、中間モデルを通じて遠くの行に到達します。たとえば、プロジェクトは多数の環境を持ち、各環境は多数のデプロイを持つことがあります。`deployments`テーブルにはプロジェクトを参照するカラムはありませんが、プロジェクトのデプロイはその環境のデプロイです。プロジェクトの環境を経由する`has_many_through`リレーションを宣言します。

```go
// models/project.go
type Project struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Environments []Environment `json:"environments,omitzero" model:"has_many"`
	Deployments  []Deployment  `json:"deployments,omitzero" model:"has_many_through,through=environments.deployments"`
}
```

```go
// models/environment.go
type Environment struct {
	model.Model

	ID        int64  `json:"id"`
	ProjectID int64  `json:"project_id"`
	Name      string `json:"name"`

	Deployments []Deployment `json:"deployments,omitzero" model:"has_many"`
}
```

`through`オプションは、ドットで連結した2つのリレーション名を指定します。1つ目はこのモデルの中間モデルに対するリレーション、2つ目は中間モデルの関連モデルに対するリレーションです。どちらも`of_many`なしの`has_one`、`has_many`、`morph_one`、`morph_many`リレーションです。Laravelはこれら2つのリレーションからキーとカラムを取得するため、スルーリレーションにはキーやカラムのオプションがありません。

`has_one_through`リレーションは、関連する行が高々1つの場合も同じパターンに従います。たとえば、整備士は1台の車を持ち、車には1人のオーナーがいるので、整備士の`CarOwner`は整備士の`car`リレーションを経由します。

```go
// models/mechanic.go
Car      *Car   `json:"car,omitzero" model:"has_one"`
CarOwner *Owner `json:"car_owner,omitzero" model:"has_one_through,through=car.owner"`
```

中間モデルを通じて多数の行から1つを選ぶ場合（たとえばいずれかの環境にあるプロジェクトの最新デプロイ）は、中間モデルのリレーションではなくスルーリレーション自体に[`of_many`](#has-one-of-many)を付けます。

```go
LatestDeployment *Deployment `json:"latest_deployment,omitzero" model:"has_one_through,through=environments.deployments,of_many=latest"`
```

スルーリレーションは、`has_many`や`has_one`リレーションと同様に、`With`、`WithCount`、`Has`、`HasWhere`、`model.Related`で使用できます。そのクエリは中間テーブルを結合するので、そのテーブルのカラムでフィルタすることもできます。たとえば、次のクエリはプロジェクトの本番デプロイだけを読みます。

```go
deployments, err := model.Related[models.Deployment](&project, "deployments").
	WhereEq("environments.name", "production").
	Get(r)
```

スルーリレーションは読み取り専用です。Laravelは新しいデプロイがどの環境に属すべきか判断できないためです。代わりにその環境を通じてデプロイを作成します: `model.CreateRelated(r, &environment, &deployment, "deployments")`。プロジェクトの`deployments`リレーションを通じて`model.CreateRelated`を呼ぶと、Laravelはパニックし、`Environment`の`deployments`リレーションを教えます。

<a name="filtered-relationships"></a>
### フィルタ付きリレーション

関連する行の一部だけを保持するリレーションが欲しいことがあります。たとえば、ユーザーのプロフィールページには公開済みの投稿だけを表示し、管理ページではユーザーが管理するロールだけが必要ということがあります。条件を追加するメソッドを関連モデルに書き、[スコープ](models.md#scopes)のような形にして、フィルタしないリレーションの隣に、そのメソッド名をリレーションの`scope`オプションで指定します。

```go
// models/post.go
func (Post) Published(q *model.Builder[Post]) *model.Builder[Post] {
	return q.WhereNotNull("published_at")
}
```

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// …

	Posts          []Post `json:"posts,omitzero" model:"has_many"`
	PublishedPosts []Post `json:"published_posts,omitzero" model:"has_many,scope=Published"`
}
```

`PublishedPosts`は他の`has_many`リレーションと同様に機能しますが、公開済みの投稿だけを読みます。`model.Related`、`With`、`WithCount`、`Has`、`HasWhere`、`DoesntHave`、および[集計](#sums-extremes-averages-and-existence)でも同様です。たとえば、次のクエリは公開済みの投稿を持つすべてのユーザーと、その公開済み投稿を取得します。

```go
authors, err := model.Query[models.User]().WithRequired("published_posts").Get(r)
```

`morph_to`を除くすべての種類のリレーションが`scope`を受け付けます。タグに、存在しないメソッド、または関連モデルのビルダを受け取って返さないメソッドを指定した場合、Laravelはそのリレーションを初めて使用したときにパニックし、期待するメソッド名を示します。

<a name="filtering-join-row-columns"></a>
#### 結合行カラムのフィルタリング

`belongs_to_many`のスコープは、結合テーブルのカラムでフィルタすることもできます。たとえば、次のスコープは、`role_user`行のレベルが`admin`であるロールを保持します。

```go
// models/role.go
func (Role) Administered(q *model.Builder[Role]) *model.Builder[Role] {
	return q.WhereEq("role_user.level", "admin")
}
```

```go
// models/user.go
AdminRoles []Role `json:"admin_roles,omitzero" model:"belongs_to_many,table=role_user,scope=Administered"`
```

<a name="creating-and-updating-through-filtered-relationships"></a>
#### フィルタ付きリレーションを通じた作成と更新

フィルタ付きリレーションを通じた書き込みは、そのスコープがチェックするカラムを設定しないため、それらのカラムは自分で設定する必要があります。たとえば、`model.CreateRelated(r, &user, &post, "published_posts")`は、投稿の`PublishedAt`を設定しない限り下書きを作成します。同様に、`model.AttachTo(r, &user, "admin_roles", role.ID)`は、`level`がカラムのデフォルト値である結合行を挿入します。管理者としてロールを付与するには、[`model.AttachWith`](#writing-join-row-columns)でレベルを渡します。

```go
err := model.AttachWith(r, &user, map[int64]db.Values{
	role.ID: {"level": "admin"},
}, "admin_roles")
```

フィルタ付きの`belongs_to_many`リレーションを通じて[結合行を同期](#attaching-and-syncing-join-rows)する場合、`model.Detach`、`Sync`、`Toggle`、`UpdateJoinRow`は、スコープが保持するロールの結合行だけを変更します。したがって、次の呼び出しはユーザーの管理者ロールを置き換え、その他のロールには手を付けません。

```go
_, err := model.Sync(r, &user, "admin_roles", form.RoleIDs)
```

ユーザーは各ロールについて`role_user`行を1つしか持たないため、既に別のレベルで保持しているロールをアタッチすると、結合テーブルの一意インデックスで失敗します。代わりに既存のメンバーシップを昇格させるには、フィルタなしのリレーションを通じてその結合行を更新します。

```go
err := model.UpdateJoinRow(r, &user, role.ID, db.Values{"level": "admin"}, "roles")
```

<a name="combining-filters-with-other-relationships"></a>
#### フィルタと他のリレーションの組み合わせ

スコープはリレーションを使用するどこでも適用されるので、[`of_many`](#has-one-of-many)や[スルーリレーション](#has-many-through)と組み合わせられます。

```go
// 最新の公開済み投稿を選ぶ
LatestPublishedPost *Post `json:"latest_published_post,omitzero" model:"has_one,of_many=latest,scope=Published"`

// ユーザーの公開済み投稿のコメントだけを読む
PublishedComments []Comment `json:"published_comments,omitzero" model:"has_many_through,through=published_posts.comments"`
```

フィルタ付きリレーションを通じてモデルを検索する[ネストしたルート](models.md#nested-models)（`model.Related[models.Post](&user, "published_posts").FromRoute(r)`）も、スコープが保持する行だけを検索します。

<a name="querying-related-models"></a>
## 関連モデルのクエリ

ユーザーの投稿のうち数件だけが必要なことがあります。たとえば、サインイン中のユーザーの下書きを新しい順に表示したい場合です。`model.Related`は、結果をそのユーザーの投稿にすでに限定した[モデルクエリ](models.md#retrieving-models)を開始します。

`model.Related[models.Post](user, "posts")`のように、クエリする投稿を選ぶためにリレーション名を渡します。`User`上の`Post`モデルを返すリレーションが1つだけなら、名前を省略できます。

```go
func Drafts(r *web.Request) *web.Response {
	user := r.User[models.User]()

	drafts, err := model.Related[models.Post](user).
		WhereNull("published_at").
		Latest().
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(drafts)
}
```

`User`が`Posts`と`PublishedPosts`の両方を定義している場合、Laravelはどの投稿を含めるか推測せず、リレーション名を指定するよう求めます。たとえば、公開済みの投稿だけをカウントしつつ、人気のない投稿をユーザーの全投稿から削除できます。

```go
count, err := model.Related[models.Post](user, "published_posts").Count(r)

deleted, err := model.Related[models.Post](user, "posts").WhereLt("votes", -10).Delete(r)
```

Laravelは、追加した条件を、このユーザーの投稿に限定する条件に`and`で結合します。`OrWhere`で追加した条件は代わりに`or`で結合され、他のユーザーの投稿にも一致してしまいます。条件を`or`で組み合わせるには、`WhereGroup`に入れます。たとえば、次のクエリはユーザーの人気の投稿とタイトルが「Hello」の投稿を読み、他のユーザーの投稿は決して読みません。

```go
posts, err := model.Related[models.Post](user, "posts").
	WhereGroup(func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 100).OrWhereEq("title", "Hello")
	}).
	Get(r)
```

`model.Related`は`morph_to`を除くすべての種類のリレーションで機能します。`belongs_to_many`リレーションを通じる場合、クエリは結合テーブルを通じて関連モデルを読みます。たとえば、次のクエリは投稿のタグをアルファベット順に読みます。

```go
tags, err := model.Related[models.Tag](&post).OrderBy("name").Get(r)
```

<a name="filtering-by-related-models"></a>
## 関連モデルによるフィルタリング

関連モデルを持つモデルだけが欲しいことがあります。たとえば、著者ページには投稿を書いたユーザーだけを表示したい場合です。リレーションを`Has`に渡します。投稿を書いていないユーザーを検索するには、`DoesntHave`を使います。

```go
authors, err := model.Query[models.User]().Has("posts").Get(r)

lurkers, err := model.Query[models.User]().DoesntHave("posts").Get(r)
```

コールバックを書かずに、関連モデルが1つの条件に一致するモデルを保持するには、`WhereRelation`または`WhereRelationEq`を使います。次のクエリは、10票を超える投稿を書いたユーザー、または公開済みの投稿を書いたユーザーを検索します。

```go
popular, err := model.Query[models.User]().
	WhereRelation("posts", "votes", ">", 10).
	Get(r)

publishers, err := model.Query[models.User]().
	WhereRelationEq("posts", "published", true).
	Get(r)
```

フィルタに複数の条件、スコープ、または`morph_to`リレーションが必要な場合は、`HasWhere`を使います。関連モデルのビルダを受け取り、そのクエリに句を追加する関数を渡します。

```go
popular, err := model.Query[models.User]().
	HasWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10).WhereNotNull("published_at")
	}).
	Get(r)
```

`DoesntHaveWhere`と`WhereDoesntHaveRelation`（および`WhereDoesntHaveRelationEq`）はその反対です。次の表は、ユーザーを投稿でフィルタするときに各メソッドが何を保持するかを示します。

| メソッド | 保持するモデル |
| --- | --- |
| `Has("posts")` | 少なくとも1つの投稿 |
| `WhereRelation("posts", "votes", ">", 10)` | 条件に一致する投稿を少なくとも1つ |
| `HasWhere("posts", query)` | `query`に一致する投稿を少なくとも1つ |
| `DoesntHave("posts")` | 投稿なし |
| `WhereDoesntHaveRelation("posts", "status", "=", "flagged")` | 条件に一致する投稿がなく、投稿がない場合も含む |
| `DoesntHaveWhere("posts", query)` | `query`に一致する投稿がなく、投稿がない場合も含む |

ドット付きの名前は各リレーションを順にたどります。たとえば、`Has("posts.comments")`は少なくとも1つのコメントがある投稿を持つユーザーを保持し、`WhereRelationEq("posts.tags", "name", "go")`は`go`タグが付いた投稿を持つユーザーを保持します。

これらの各メソッドは、条件をそれまでの条件に`and`で結合します。代わりに`or`で結合するには、`OrHas`、`OrDoesntHave`、`OrWhereRelation`、`OrWhereRelationEq`、`OrWhereDoesntHaveRelation`、`OrWhereDoesntHaveRelationEq`、`OrHasWhere`、`OrDoesntHaveWhere`を使います。たとえば、次のクエリは、10票を超える投稿を書いたか、`laravel.com`のアドレスを持つユーザーを検索します。

```go
users, err := model.Query[models.User]().
	WhereLike("email", "%@laravel.com", false).
	OrWhereRelation("posts", "votes", ">", 10).
	Get(r)
```

<a name="filtering-by-a-parent-model"></a>
### 親モデルによるフィルタリング

ユーザーの投稿を検索するには、ユーザーへのポインタを`WhereBelongsTo`に渡します。Laravelは[`belongs_to`リレーション](#belongs-to)のキーを使うので、クエリで外部キーを指定する必要はありません。`Post`に`User`を受け取る親リレーションが1つだけなら、リレーション名を省略できます。

```go
posts, err := model.Query[models.Post]().WhereBelongsTo(&user).Get(r)
```

`Post`に`User`モデルへの`User`と`Editor`の両方のリレーションがある場合は、ユーザーの後にリレーション名を渡します。たとえば、ユーザーが書いた投稿を検索するには`"user"`を使います。

```go
posts, err := model.Query[models.Post]().WhereBelongsTo(&user, "user").Get(r)
```

ユーザーが書いたか編集した投稿を検索するには、`"editor"`リレーションを指定して`OrWhereBelongsTo`をチェーンします。

```go
posts, err := model.Query[models.Post]().
	WhereBelongsTo(&user, "user").
	OrWhereBelongsTo(&user, "editor").
	Get(r)
```

<a name="filtering-by-the-number-of-related-models"></a>
### 関連モデルの数によるフィルタリング

関連モデルが1つあるかを確認するだけでは足りない場合（たとえば、3件以上の投稿を書いたユーザーだけを表示するリーダーボード）、`HasCount`にリレーション、演算子、数値を渡します。Laravelは各ユーザーの投稿数とその数値を比較します。

```go
prolific, err := model.Query[models.User]().HasCount("posts", ">=", 3).Get(r)
```

関連モデルの一部だけをカウントするには、`HasCountWhere`を使います。これは、関連モデルのクエリに句を追加する関数も受け取ります。次のクエリは、10票を超える投稿を少なくとも3件持つユーザーを検索します。

```go
popular, err := model.Query[models.User]().
	HasCountWhere("posts", ">=", 3, func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereGt("votes", 10)
	}).
	Get(r)
```

`HasWhere`に渡す関数の中でカウントすることもできます。たとえば、次のクエリは、少なくとも5つのコメントがある投稿を持つユーザーを検索します。

```go
discussed, err := model.Query[models.User]().
	HasWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.HasCount("comments", ">=", 5)
	}).
	Get(r)
```

演算子は`=`、`<>`、`<`、`<=`、`>`、`>=`のいずれかです。`HasCount("posts", "<", 3)`のように0が比較を満たす場合、クエリは投稿をまったく持たないユーザーも保持します。

リーダーボードでは、最も投稿の多い著者を先に表示します。`OrderByCountDesc`は各モデルが持つ関連モデルの数でモデルを並べ替え、`OrderByCount`は少ない順に並べ替えます。投稿のないユーザーは0として数えられます。次のクエリは投稿が最も多い10人のユーザーを取得し、同じ数のユーザーは名前で並べ替えます。

```go
busiest, err := model.Query[models.User]().
	OrderByCountDesc("posts").
	OrderBy("name").
	Limit(10).
	Get(r)
```

[フィルタ付きリレーション](#filtered-relationships)はスコープが保持する行だけをカウントするので、`OrderByCountDesc("published_posts")`は公開済みの投稿でユーザーを順位付けします。リレーションの[合計、平均、最小、最大](#sums-extremes-averages-and-existence)で並べ替えることもできます。

<a name="eager-loading"></a>
## Eagerロード

25件の投稿を各著者名とともに表示するページがあるとします。ループで各投稿の著者を取得すると、投稿用に1回、著者ごとに1回の計26回のクエリが実行されます。Eagerロードなら2回のクエリで済みます。リレーション名を`With`に渡すと、Laravelはクエリが返すすべてのモデルにそのリレーションをロードします。

```go
posts, err := model.Query[models.Post]().With("user").Latest().Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "by", post.User.Name)
}
```

まず投稿のクエリが実行されます。続いて、それらすべての投稿の著者をロードするクエリがもう1回実行され、Laravelは各著者をその投稿の`User`フィールドに入れます。複数のリレーションをロードするには、`With("user", "comments")`のようにそれぞれ指定します。投稿がいくつあっても、リレーションごとに1回のクエリが実行されます。

`With`は`Get`、`First`、`Find`、`Sole`、`ChunkByID`、`LazyByID`、[ペジネータ](pagination.md)など、モデルを読み取るすべてのメソッドで機能します。

<a name="nested-eager-loading"></a>
### ネストしたEagerロード

関連モデルのリレーションも必要なことがあります。たとえば、投稿の各コメントの著者などです。それらをロードするには、リレーション名をドットで連結します。次のクエリは、各投稿の著者、各投稿のコメント、各コメントの著者をロードします。

```go
posts, err := model.Query[models.Post]().With("user", "comments.user").Get(r)
```

各階層で1回のクエリが実行されるので、この例では投稿、その著者、そのコメント、コメントの著者の4回のクエリが実行されます。

<a name="constraining-eager-loads"></a>
### Eagerロードの制約

関連モデルすべてが必要とは限りません。たとえば、著者一覧に各著者の最近の公開済み投稿3件だけを表示する場合です。Eagerロードが取得する関連モデルをフィルタ、並べ替え、または制限するには、`WithWhere`を使います。リレーション名と、関連モデルのビルダを受け取ってロード用のクエリに句を追加する関数を渡します。

```go
users, err := model.Query[models.User]().
	WithWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(3)
	}).
	Get(r)
```

`Limit`や`Offset`はすべての投稿をまとめてではなく、各ユーザーの投稿に適用されるので、各ユーザーは自分自身の投稿を最大3件取得します。ロードを制限するときは、各ユーザーがどの投稿を受け取るかを決めるため、並び順も指定してください。

関数内のビルダはそれ自体がモデルクエリなので、それに対して`With`を呼び、関連モデルのリレーションをロードできます。たとえば、次のクエリは各ユーザーの最近の公開済み投稿3件と、それらの投稿に付いた承認済みコメントだけをロードします。

```go
users, err := model.Query[models.User]().
	WithWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.
			WhereNotNull("published_at").
			Latest("published_at").
			Limit(3).
			WithWhere("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
				return q.WhereEq("approved", true)
			})
	}).
	Get(r)
```

`WithWhere`にドット付きの名前を渡すと、句は最後のリレーションにだけ適用され、Laravelはそれより前のリレーションを完全にロードします。たとえば、`WithWhere("posts.comments", ...)`は各ユーザーのすべての投稿をロードしますが、コメントは句に一致するものだけをロードします。

`WithWhere`は、一致する投稿がないユーザーも含めてすべてのユーザーを保持します。投稿をロードし、投稿を持たないユーザーを除外するには、`WithRequired("posts")`を使います。公開済みの投稿を少なくとも1つ必須とし、公開済みの投稿だけをロードするには、`WithRequiredWhere`を使います。

```go
authors, err := model.Query[models.User]().
	WithRequiredWhere("posts", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at")
	}).
	Get(r)
```

<a name="counting-related-models"></a>
### 関連モデルのカウント

関連モデルをロードせずに、その数を知りたいことがあります。たとえば、投稿一覧に各投稿のコメント数を表示したい場合です。モデルに、リレーション名の後に`Count`を付けた名前のポインタフィールドを追加し、そのフィールドに`model:"count"`タグを付けます。

```go
// models/post.go
type Post struct {
	// …

	Comments      []Comment `json:"comments,omitzero" model:"has_many"`
	CommentsCount *int      `json:"comments_count,omitzero" model:"count"`
}
```

`*int`を`omitzero`とともに使うと、クエリがコメントをカウントしない場合に`comments_count`がJSONレスポンスから除外されますが、ロードされた0のカウントは`"comments_count": 0`としてエンコードされます。モデルをシリアライズしない場合や、ロードされていないカウントと0を区別する必要がない場合は、代わりに素の`int`を使えます。

次にリレーションを`WithCount`に渡すと、Laravelは各投稿の`CommentsCount`フィールドを設定します。

```go
posts, err := model.Query[models.Post]().WithCount("comments").Get(r)
if err != nil {
	return web.Fail(err)
}

for _, post := range posts {
	fmt.Println(post.Title, "has", *post.CommentsCount, "comments")
}
```

関連モデルの一部だけをカウントするには、`WithCountWhere`を使います。`WithWhere`と同様に、関連モデルのクエリに句を追加する関数を受け取ります。たとえば、次のクエリは各投稿の承認済みコメントをカウントします。

```go
posts, err := model.Query[models.Post]().
	WithCountWhere("comments", func(q *model.Builder[models.Comment]) *model.Builder[models.Comment] {
		return q.WhereEq("approved", true)
	}).
	Get(r)
```

<a name="sums-extremes-averages-and-existence"></a>
### 合計、極値、平均、存在

関連モデルのカウントに加えて、Laravelは関連モデルをロードせずに関連モデルのカラムの合計、平均、最大値、最小値を求められます。たとえば、著者一覧に各著者の投稿全体の合計票数と最後に公開した日時を表示したい場合です。値ごとにモデルへフィールドを追加し、そのフィールドに機能、リレーション、関連モデルのカラムをタグで指定します。

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// …

	Posts         []Post     `json:"posts,omitzero" model:"has_many"`
	PostsVotes    *int64     `json:"posts_votes,omitzero" model:"sum=posts.votes"`
	LastPublished *time.Time `json:"last_published,omitzero" model:"max=posts.published_at"`
	HasPosts      *bool      `json:"has_posts,omitzero" model:"exists=posts"`
}
```

次にリレーションとカラムを`WithSum`、`WithAvg`、`WithMin`、`WithMax`に渡します。関連モデルが存在するか確認するには、リレーションを`WithExists`に渡します。

```go
users, err := model.Query[models.User]().
	WithSum("posts", "votes").
	WithMax("posts", "published_at").
	WithExists("posts").
	Get(r)
if err != nil {
	return web.Fail(err)
}

for _, user := range users {
	if user.PostsVotes != nil {
		fmt.Println(user.Name, "has", *user.PostsVotes, "votes")
	}
}
```

各関数には、その結果を保持できる型のフィールドが必要です。`omitzero`を付けたポインタフィールドは、クエリがロードしない場合にnilのままとなりJSONレスポンスから除外されます。素の値型も使用できます。次の表はタグごとのフィールド型と、ユーザーが投稿を持たない場合にフィールドが保持する値を示します。

| タグ | フィールド | 関連モデルがない場合 |
| --- | --- | --- |
| `sum=posts.votes` | 整数または浮動小数点のポインタ（または値型） | `nil`、値型の場合は`0` |
| `avg=posts.votes` | 浮動小数点、通常は`*float64` | `nil` |
| `min=posts.votes`, `max=posts.votes` | カラムの型、通常はそのポインタ | `nil`、またはゼロ値 |
| `exists=posts` | `*bool`（または`bool`） | `false`（`*bool`では非nil） |

各集計はユーザーが何人いても1回のクエリで実行されます。モデルに集計用のフィールドがない場合、Laravelはパニックし、追加すべきタグを示します。関連する行の一部だけを集計する場合（たとえば公開済み投稿の票数）は、[フィルタ付きリレーション](#filtered-relationships)を`sum=published_posts.votes`で集計します。

これらの値のいずれかで並べ替えるには、リレーションとカラムを`OrderBySum`、`OrderByAvg`、`OrderByMin`、`OrderByMax`に渡すか、最大値を先に置くために名前へ`Desc`を追加します。関連する行がないモデルでは、合計は`0`ですが、平均、最小、最大は`NULL`なので、それらを除外したい場合は`Has`を追加してください。

```go
topAuthors, err := model.Query[models.User]().
	WithSum("posts", "votes").
	OrderBySumDesc("posts", "votes").
	Limit(10).
	Get(r)
```

<a name="loading-into-models-you-already-have"></a>
### 取得済みモデルへのロード

既にモデルを取得していて（ルートから取得したユーザーなど）、その後にそのリレーションが必要になることがあります。モデルをリレーション名とともに`model.Load`に渡します。リレーション名は`With`に渡す名前のようにドット付きにできます。

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Load(r, &user, "posts.comments", "profile"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

スライス内のモデルにリレーションをロードするには、`model.LoadMany`を使います。`With`と同様に、スライスに含まれるモデルがいくつあっても、リレーションごとに1回のクエリを実行します。

```go
err := model.LoadMany(r, users, "posts", "profile")
```

[ロードを制約する](#constraining-eager-loads)には、`WithWhere`に渡すのと同じように、関連モデルのクエリに句を追加する関数を`model.LoadWhere`または`model.LoadManyWhere`に渡します。たとえば、プロフィールページにユーザーの最近の公開済み投稿5件だけを表示したい場合です。

```go
err := model.LoadWhere(
	r,
	&user,
	"posts",
	func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereNotNull("published_at").Latest("published_at").Limit(5)
	},
)
```

`WithWhere`と同様に、`LoadManyWhere`の`Limit`は各モデルの関連モデルに適用されるので、スライス内の各ユーザーは最大5件の投稿を取得します。

`Load`と`LoadMany`はリレーションのフィールドの値を置き換えます。既にロードしたリレーションを保持するには、代わりに`model.LoadMissing`または`model.LoadManyMissing`を使います。たとえば、次のヘルパは投稿のフィードの著者をロードします。以前のクエリで著者が見つからなかった場合も含めて、著者を既にロードした投稿はスキップします。

```go
func withAuthors(ctx context.Context, posts []models.Post) error {
	return model.LoadManyMissing(ctx, posts, "user")
}
```

ドット付きの名前は、各階層で既にロードされているリレーションをスキップします。たとえば、`model.LoadManyMissing(r, users, "posts.comments")`はまだ投稿を保持していないユーザーに投稿をロードし、次に、既にロードされていた投稿も含めて、コメントを保持していないすべての投稿にコメントをロードします。

<a name="loading-counts-and-aggregates"></a>
#### カウントと集計のロード

既に取得したモデルに対して、関連モデルをカウントしたり[そのカラムを集計](#sums-extremes-averages-and-existence)したりすることもできます。`model.LoadCount`はクエリの`WithCount`と同様にモデルのカウントフィールドを設定し、`model.LoadSum`、`LoadAvg`、`LoadMin`、`LoadMax`、`LoadExists`は集計フィールドを設定します。たとえば、次のハンドラはルートから取得したユーザーを、その`PostsCount`と投稿の合計票数とともに表示します。

```go
func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.LoadCount(r, &user, "posts"); err != nil {
		return web.Fail(err)
	}

	if err := model.LoadSum(r, &user, "posts", "votes"); err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

これらの関数は一度に1つのモデルにロードします。多数のモデルを読み取る場合は、代わりにクエリへ`WithCount`やその他の集計を追加し、1回のクエリですべてのモデルの関連モデルをカウントしてください。

<a name="reading-loaded-relationships"></a>
### ロード済みリレーションの読み取り

リレーションがロードされると、そのフィールドは関連モデルを保持するので、他のフィールドを読むのと同じように読めます。`post.User`は`*User`、`post.Comments`は`[]Comment`で、rangeで反復できます。

```go
post, err := model.Query[models.Post]().With("user", "comments").FromRoute(r)
if err != nil {
	return web.Fail(err)
}

fmt.Println(post.Title, "by", post.User.Name)

for _, comment := range post.Comments {
	fmt.Println(comment.Body)
}
```

<a name="checking-whether-a-relationship-is-loaded"></a>
#### リレーションがロードされているかの確認

編集者がいない投稿の横に「No editor」と表示したいとします。`post.Editor`がnilであるだけでは、投稿に編集者がいないのか、クエリがリレーションをロードしなかったのか区別できません。両者を区別するには、`With`に渡す名前で`RelationLoaded`を呼びます。

```go
if !post.RelationLoaded("editor") {
	return
}

if post.Editor == nil {
	fmt.Println("No editor")
} else {
	fmt.Println("Edited by", post.Editor.Name)
}
```

`RelationLoaded`は`model.Model`が各レコードに保持する状態を読みます。クエリを実行することはありません。`comments.user`のようなネストしたリレーションの場合は、コメント上で`comment.RelationLoaded("user")`を呼びます。投稿にコメントがない場合、`comments`をロードすると空のスライスになり、`post.RelationLoaded("comments")`は`true`を返します。

カウントや集計をロードしてもリレーションはロードされません。たとえば、`WithCount("comments")`は`CommentsCount`を設定し、`Comments`はnilのままなので、`LoadMissing`は依然としてコメントをロードします。

`model.Update`や`model.Save`で`editor_id`を変更すると、クエリが編集者を見つけられなかった場合も含め、`LoadMissing`は以前にロードした編集者を保持します。新しい編集者を読むには、`model.Load(r, &post, "editor")`を呼ぶか、[投稿を再読み込み](models.md#reloading-from-the-database)してください。新しい編集者を既に取得している場合は、[モデルを関連付ける](#creating-related-models)と両方のフィールドが同時に更新されます。

> [!WARNING]
> ロードされていないリレーションを通じて読み取ると、たとえば`With("user")`なしのクエリの後に`post.User.Name`を読むと、nilポインタ参照でパニックします。ロードされていない`has_many`リレーションをrangeで反復してもパニックはしませんが、モデルが見つからないため、`With("comments")`を忘れたページは失敗せずにコメントを何も表示しません。

<a name="creating-related-models"></a>
## 関連モデルの作成と更新

読者が投稿にコメントすると、新しいコメントの`post_id`カラムにその投稿のIDが入っている必要があります。`model.CreateRelated`はコメントを作成する前に`post_id`を設定します。`model.CreateRelated(r, &post, &comment, "comments")`のようにリレーションを明示的に指定できます。`Post`上の書き込み可能なコメントを保持するリレーションが1つだけなら、リクエストの後に投稿とコメントだけを渡します。

```go
type StoreComment struct {
	Body string `json:"body"`
}

func (f *StoreComment) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Body, rule.Required, rule.Max(2000)),
	)
}

func Store(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[StoreComment]()
	if err != nil {
		return web.Fail(err)
	}

	comment := models.Comment{UserID: r.User[models.User]().ID, Body: form.Body}
	if err := model.CreateRelated(r, &post, &comment); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

その後、`comment`は新しいIDとその`post_id`を保持します。リレーションが独自のキーを指定している場合（`foreign_key=author_email,local_key=email`）、Laravelは代わりにそれらのカラムを設定します。`model.CreateRelated`は`has_one`、`has_many`、`morph_one`、`morph_many`、および結合テーブルを持つリレーションを通じて機能します。

外部キーを今設定し、コメントは後で保存したい場合は、`model.Relate(&post, &comment)`を使います。`model.Relate(&post, &comment, "comments")`のように名前を明示的に渡すこともできます。`Relate`はデータベースに書き込まないので、結合テーブルを通じてモデルをリンクすることはできません。

`belongs_to_many`リレーションを通じる場合、`model.CreateRelated`は関連モデルとそれをリンクする結合行を1つのトランザクションで挿入します。たとえば、次のコードはタグを作成して投稿にリンクします。結合行の挿入に失敗した場合、Laravelは新しいタグも削除します。

```go
tag := models.Tag{Name: "Go"}
if err := model.CreateRelated(r, &post, &tag); err != nil {
	return web.Fail(err)
}
```

複数の関連モデルを一度に作成するには、スライスを`model.CreateManyRelated`に渡します。`model.CreateManyRelated(r, &post, tags, "tags")`のように、スライスの後に名前を渡すこともできます。[`model.CreateMany`](models.md#creating-many-models)と同様に、どのモデルも1つのトランザクションで作成されるので、1つの挿入が失敗するとLaravelは1つも作成しません。

```go
tags := []models.Tag{{Name: "Go"}, {Name: "Laravel"}}
if err := model.CreateManyRelated(r, &post, tags); err != nil {
	return web.Fail(err)
}
```

`model.Create`と同様に、リレーションを通じて作成する各モデルは、その`Creating`[フック](models.md#hooks)を実行し、`model.Created`[イベント](models.md#events)をディスパッチします。

`belongs_to`リレーションは逆方向に機能します。外部キーが書き込み中のモデルにあるからです。投稿の著者を設定するには、ユーザーを`model.Associate`に渡します。投稿の`user_id`をユーザーのIDに設定し、ユーザーのコピーを投稿の`User`フィールドに入れるので、別のクエリなしで`post.User`を読めます。その後、通常どおり投稿を作成します。

```go
post := models.Post{Title: "Release notes"}
model.Associate(&post, r.User[models.User](), "user")

if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

`Post`に`User`を受け取る親リレーションが1つだけなら、`model.Associate`の呼び出しから`"user"`を省略できます。

```go
model.Associate(&post, r.User[models.User]())
```

既存の投稿の著者を変更するには、新しい著者を関連付けて、[`model.Save`](models.md#saving-every-column)で投稿を保存します。

```go
model.Associate(&post, &author)

if err := model.Save(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="attaching-and-syncing-join-rows"></a>
## 結合行のアタッチと同期

外部キーが関連テーブルにある`has_many`リレーションとは異なり、`belongs_to_many`リレーションはリンクを結合テーブルに保存します。たとえば、`posts`と`tags`の間の`post_tag`です。それらの行を自分で挿入・削除する代わりに、`model`パッケージの関数でアタッチ、デタッチ、同期、トグルできます。

タグを投稿にリンクするには、タグを`model.Attach`に渡します。Laravelは投稿上のタグを保持する結合テーブルのリレーションを1つ探します。たとえば、クリックごとに保存するタグピッカーは、`/posts/{post}/tags/{tag}`のようなルートから投稿にタグを1つ追加できます。

```go
func AddTag(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	tag, err := model.FromRoute[models.Tag](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Attach(r, &post, tag); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Attach`は`model.Attach(r, &post, tag1, tag2)`や`model.Attach(r, &post, tags...)`のように、永続化済みのモデルまたはポインタを受け取ります。タグが既にリンクされていても結合行を挿入するので、その挿入は結合テーブルの一意インデックスで失敗します。

投稿がタグの一部を既に持っている可能性がある場合は、`model.AttachMissing`を使って不足しているタグだけを追加します。たとえば、投稿が既に`tutorial`タグを持っている場合、次の呼び出しは`release`だけを追加し、既存のタグはすべて保持します。

```go
changes, err := model.AttachMissing(r, &post, tutorial, release)
```

`changes.Attached`には追加したモデルが入ります。

関連モデル自体を削除せずにリンクを外すには、モデルを`model.Detach`に渡します。削除した結合行の数を返します。

```go
removed, err := model.Detach(r, &post, tag)
```

複数のリレーションがタグを保持している場合は、`model.AttachTo(r, &post, "tags", tag)`のように、目的のリレーション名を指定します。モデルではなくIDやUUIDを使う場合も、同じ名前付きの形式を使います。IDを使う場合、`changes.Attached`にはIDが入ります。

```go
err := model.AttachTo(r, &post, "tags", tag.ID)
changes, err := model.AttachMissingTo(r, &post, "tags", ids...)
removed, err := model.DetachFrom(r, &post, "tags", tag.ID)
```

フォームが、モデルが持つべき関連モデルの完全なセットを送信する場合（著者が投稿を編集するときに選んだタグなど）は、`model.Sync`を使います。まだリンクされていないIDをアタッチし、リストにないリンク済みのIDをデタッチすることを1つのトランザクションで行います。すべてのタグをデタッチするには、空のリストを同期します。

```go
type PostTags struct {
	TagIDs []int64 `json:"tag_ids"`
}

func (f *PostTags) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.TagIDs, rule.Max(20), rule.Each(model.Exists[models.Tag]())),
	)
}

func UpdateTags(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[PostTags]()
	if err != nil {
		return web.Fail(err)
	}

	if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

関連モデルのリンクを反転させ、リンク済みのものをデタッチして未リンクのものをアタッチしたい場合は、`model.Toggle`を使います。

```go
_, err := model.Toggle(r, &post, "tags", []int64{tutorial.ID, release.ID})
```

`Sync`と`Toggle`は`model.Changes`を返し、その`Attached`フィールドと`Detached`フィールドは、呼び出しがリンクおよびアンリンクしたIDを一覧表示します。`Updated`フィールドは、呼び出しが更新した既存の[結合行](#writing-join-row-columns)のIDを一覧表示します。たとえば、新しく追加された各タグのフォロワーに通知できます。

```go
changes, err := model.Sync(r, &post, "tags", form.TagIDs)
if err != nil {
	return web.Fail(err)
}

if len(changes.Attached) > 0 {
	// 新しいタグのフォロワーに通知する
}
```

<a name="writing-join-row-columns"></a>
### 結合行カラムの書き込み

結合テーブルはしばしば2つのキー以外の値も保持します。たとえば、ユーザーはロールごとにレベルを保持することがあるので、`role_user`は`user_id`と`role_id`の隣に`level`カラムを持ちます。管理者がユーザーにロールを付与するとき、管理ページはレベルも設定します。`model.AttachWith`と`model.SyncWith`は、各関連モデルのIDからその結合行のカラム値へのマップを受け取ります。

```go
type GrantRole struct {
	RoleID int64  `json:"role_id"`
	Level  string `json:"level"`
}

func (f *GrantRole) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.RoleID, rule.Required, model.Exists[models.Role]()),
		rule.Field(&f.Level, rule.Required, rule.In("owner", "member")),
	)
}

func Grant(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[GrantRole]()
	if err != nil {
		return web.Fail(err)
	}

	err = model.AttachWith(r, &user, map[int64]db.Values{
		form.RoleID: {"level": form.Level},
	}, "roles")
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`SyncWith`は、挿入する結合行と保持する結合行の両方に、各IDのカラム値を書き込みます。そのため、すべてのロールをそのレベルとともに送るフォームは、ロールをリンクし、同時にそのレベルを更新します。`Sync`と同様に、`SyncWith`は`model.Changes`を返し、その`Updated`フィールドは、ユーザーが既に保持していたロールのうち、レベルを書き込んだものを一覧表示します。次の例では、`owner`と`editor`は`models.Role`の値です。

```go
changes, err := model.SyncWith(r, &user, "roles", map[int64]db.Values{
	owner.ID:  {"level": "owner"},
	editor.ID: {"level": "member"},
})
if err != nil {
	return web.Fail(err)
}

for _, roleID := range changes.Updated {
	// 設定されたレベルを監査ログに記録する
}
```

ロールを付与したりレベルを変更したりする場合は、`model.AttachMissingWith`を使ってユーザーの他のロールを保持します。`AttachWith`と`AttachMissingWith`はどちらも、マップのキーとしてモデルまたはポインタを受け付けます。モデルがスライスやマップを含む場合はポインタを使います。IDを渡す場合や、複数のリレーションが一致する場合は、リレーション名を最後に渡します。この呼び出しは、新しく付与したロールを`Attached`に、結合行を変更した既存のロールを`Updated`に報告します。

```go
changes, err := model.AttachMissingWith(r, &user, map[*models.Role]db.Values{
	&editor: {"level": "member"},
})
```

アタッチもデタッチもせずに1つの結合行のカラムを変更するには、関連モデル（またはそのID）と新しいカラム値を`model.UpdateJoinRow`に渡します。ユーザーがそのロールを保持していない場合、`UpdateJoinRow`は何も変更しません。

```go
err := model.UpdateJoinRow(r, &user, owner, db.Values{"level": "member"})
```

新しいロールを作成し、それを1つの手順で付与して、付与に失敗してもロールを残さないようにするには、両方の書き込みを[トランザクション](database.md#transactions)で囲みます。各書き込みにトランザクションの`ctx`を渡します。

```go
err := db.Transaction(r, func(ctx context.Context) error {
	role := models.Role{Name: "Billing"}
	if err := model.Create(ctx, &role); err != nil {
		return err
	}

	return model.AttachWith(ctx, &user, map[*models.Role]db.Values{
		&role: {"level": "owner"},
	})
})
```

`db.Values`マップには結合テーブルの任意のカラムを指定できます。これらのカラムを関連モデルとともに読み戻し、Laravelに結合行の`created_at`と`updated_at`カラムを設定させるには、[結合行](#defining-join-row-models)を宣言します。

<a name="defining-join-row-models"></a>
## 結合行モデルの定義

結合行がユーザーのレベルを保持するようになると、管理ページはそのユーザーの各ロールをそのレベルとともに表示したくなります。結合行のカラムを関連モデルとともに読むには、2つの構造体を宣言します。1つ目の構造体には、使用する結合行のカラムごとにフィールドを持たせます。2つ目の構造体はリレーションの要素型で、関連モデルを埋め込み、`model:"join"`タグを付けたフィールドに結合行を保持します。

```go
// models/role.go
package models

import (
	"time"

	"go.laravel.com/model"
)

type Role struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`
}

// Membershipはrole_userの1行で、あるロールにおけるユーザーのレベルを表す
type Membership struct {
	Level     string    `json:"level"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

// UserRoleはユーザーのロールの1つで、そのrole_userの行を伴う
type UserRole struct {
	Role
	Join Membership `json:"join" model:"join"`
}
```

結合行のフィールドはモデルのフィールドと同様にカラムへ対応するので、`CreatedAt`は`created_at`を読みます。必要なカラムだけを列挙してください。キーカラムである`user_id`と`role_id`をフィールドとして含めることもできます。

モデルと同様に、`CreatedAt`と`UpdatedAt`フィールドはタイムスタンプを有効にします。リレーションの書き込み関数が結合行を挿入すると、それらは両方のカラムを設定し、結合行を変更すると、そのカラムに独自の値を渡さない限り`updated_at`を設定します。フィールドが素の`[]Role`を保持するリレーションは結合行を宣言しないため、その書き込みはこれらのカラムに触れません。

次に、リレーションのフィールドにその要素型を指定します。リレーションは引き続き`roles`テーブルを読み、`role_user`を結合テーブルとして使います。

```go
// models/user.go
type User struct {
	model.Model

	ID int64 `json:"id"`
	// …

	Roles []UserRole `json:"roles,omitzero" model:"belongs_to_many"`
}
```

<a name="accessing-join-row-attributes"></a>
### 結合行属性へのアクセス

リレーションをロードすると、Laravelは各ロールの結合行をそのロールとともに読みます。`UserRole`は`Role`を埋め込んでいるので、ロールのフィールドを直接読み、結合行はその`Join`フィールドから読めます。

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("roles").FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	for _, role := range user.Roles {
		fmt.Println(role.Name, "as", role.Join.Level)
	}

	return web.JSON(user)
}
```

`models.Role`を受け取る関数や、`model.Update`のような書き込みにロールを渡すには、`role.Role`を渡します。

<a name="querying-join-rows-directly"></a>
### 結合行の直接クエリ

長いリストの1ページを表示するために、ユーザーにロールをロードせず、結合行付きのユーザーのロールを取得したいことがあります。要素型を`model.Related`に渡します。たとえば、次のクエリはユーザーのロールを15件ずつページ分割し、各メンバーシップが作成された日時順に並べ、各ロールをその`Membership`とともに返します。

```go
roles, err := model.Related[models.UserRole](&user, "roles").
	Latest("role_user.created_at").
	Paginate(r, r.Page(15))
```

クエリは`roles`テーブルを読みますが、その読み取りメソッド（`Get`、`First`、`Find`、`ChunkByID`、およびペジネータ）は`UserRole`値を返します。`Find`はロールのIDでリンクされた1つのロールをその結合行とともに読み、ユーザーがそのロールを保持していない場合は`*db.NotFoundError`を返します。

```go
role, err := model.Related[models.UserRole](&user, "roles").Find(r, 2)
```

これは、フィールドが素の`[]Role`を保持するリレーションも含め、すべての`belongs_to_many`リレーションで機能します。したがって、結合行を必要とするページが少数だけなら、リレーションのフィールドは`[]Role`のままにでき、`model.Related[models.Role]`は素のロールを読みます。

<a name="filtering-and-ordering-by-join-row-columns"></a>
### 結合行カラムによるフィルタと並び替え

結合行が条件に一致する関連モデルだけが必要なことがあります。たとえば、ユーザーがオーナーであるロールなどです。`belongs_to_many`リレーションのクエリは結合テーブルを結合するので、テーブル名を前に付けた結合テーブルのカラム（`role_user.level`）を条件で使えます。これは`model.Related`クエリや、`WithWhere`、`WithCountWhere`、`HasWhere`、`DoesntHaveWhere`に渡す関数で機能します。たとえば、次のクエリは各ユーザーのオーナーロールを新しい順にロードします。

```go
users, err := model.Query[models.User]().
	WithWhere("roles", func(q *model.Builder[models.UserRole]) *model.Builder[models.UserRole] {
		return q.WhereEq("role_user.level", "owner").Latest("role_user.created_at")
	}).
	Get(r)
```

いずれかのロールをオーナーとして持つユーザーを検索するには、`HasWhere`を結合テーブルのカラムでフィルタします。

```go
owners, err := model.Query[models.User]().
	HasWhere("roles", func(q *model.Builder[models.Role]) *model.Builder[models.Role] {
		return q.WhereEq("role_user.level", "owner")
	}).
	Get(r)
```

ユーザーのロールをロードせずにそのレベルを確認するには（たとえば、[データベースにクエリするアビリティ](authorization.md#abilities-that-query-the-database)で）、リレーションのクエリをフィルタして`Exists`を呼びます。次のクエリは、ユーザーが`billing`ロールをオーナーとして持つか確認します。

```go
isOwner, err := model.Related[models.Role](&user, "roles").
	WhereEq("name", "billing").
	WhereEq("role_user.level", "owner").
	Exists(r)
```

Laravelはテーブル接頭辞のないカラム名を関連モデルのカラムとして読み、その名前をモデルのフィールドと照合します。Laravelは結合テーブルのカラム名をチェックしないので、結合テーブルのカラム名を綴り間違えると、データベースがクエリを実行するときに失敗します。

<a name="polymorphic-relationships"></a>
## ポリモーフィックリレーション

1つの種類のモデルが複数の種類の親に属することがあります。たとえば、アプリケーションでユーザーがブログ投稿とビデオの両方にコメントできるようにする場合です。親の種類ごとに別々のコメントテーブルを保持する代わりに、ポリモーフィックリレーションはすべてのコメントを1つの`comments`テーブルに保持します。各行は、コメントがどの種類のモデルに属するかと、そのモデルのキーを記録します。

`comments`テーブルは、親のためのタイプカラムとキーカラムを保持します。テーブルのマイグレーションでは、スキーマビルダの`Morphs`メソッドが両方のカラムとそのペアのインデックスを追加します。

```go
// database/migrations/2026_11_13_090000_create_comments_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createCommentsTable(ctx context.Context) error {
	return schema.Create(ctx, "comments", func(table *schema.Blueprint) {
		table.ID()
		table.Text("body")
		table.Morphs("commentable")
		table.Timestamps()
	})
}
```

`Morphs("commentable")`は、文字列の`commentable_type`と大きな整数の`commentable_id`を追加します。親がUUIDキーやULIDキーを持つ場合は`UUIDMorphs`または`ULIDMorphs`を、行が何にも属さない可能性がある場合は`Nullable`系の形式を使ってください。

<a name="declaring-polymorphic-relationships"></a>
### ポリモーフィックリレーションの宣言

コメントの親は投稿またはビデオなので、コメントのリレーションフィールドは`*Post`と`*Video`の両方が実装するインターフェイスを保持します。`Comment`モデルの隣にインターフェイスを宣言し、そのインターフェイスにエクスポートされないメソッドを付け、フィールドに`model:"morph_to"`タグを付けます。

```go
// models/comment.go
package models

import (
	"time"

	"go.laravel.com/model"
)

// Commentableはユーザーがコメントするモデルで、*Postまたは*Video
type Commentable interface{ commentable() }

type Comment struct {
	model.Model

	ID              int64     `json:"id"`
	Body            string    `json:"body"`
	CommentableType string    `json:"commentable_type"`
	CommentableID   int64     `json:"commentable_id"`
	CreatedAt       time.Time `json:"created_at"`
	UpdatedAt       time.Time `json:"updated_at"`

	Commentable Commentable `json:"commentable,omitzero" model:"morph_to"`
}
```

次に、各親モデルにインターフェイスのメソッドを付けます。そのメソッドがあれば、コメントの親として設定しようとする他のモデルはコンパイラに拒否されます。

```go
// models/post.go
func (*Post) commentable() {}
```

```go
// models/video.go
func (*Video) commentable() {}
```

`morph_to`フィールドは、フィールド名にちなんで名付けられた2つのカラムを読みます。`Commentable`は`commentable_type`と`commentable_id`を読みます。それらのカラムがNULL許容の場合は、両方のカラムフィールドをポインタ（`*string`と`*int64`）にします。

タイプカラムは各モデルのmorph名を保存します。デフォルトでは、モデルのmorph名はその型名のスネークケースなので、`Post`へのコメントは`post`、`BlogPost`へのコメントは`blog_post`を保存します。したがって、Goの型の名前を変更すると、その行が必要とする名前も変わります。行が既に保持している名前を維持するには（たとえば、`Clip`を`Video`に改名した後）、モデルに`MorphName`メソッドを付けます。

```go
// models/video.go
func (Video) MorphName() string { return "clip" }
```

Goはインターフェイスを実装する型を列挙できないため、タイプカラムが名前にし得るすべてのモデルを、`bootstrap/app.go`のアプリケーションオプションの`Morphs`フィールドに列挙します。各`morph_to`リレーションは、`Morphs`内のモデルのうちそのインターフェイスを実装するものを読みます。

```go
// bootstrap/app.go
return laravel.Options{
	// …
	Morphs: []any{models.Post{}, models.Video{}},
}
```

行のタイプカラムが、`Morphs`内のどのモデルも使わない名前を保持している場合、その行を読むとエラーで失敗します。

次に、各親にリレーションの反対側を宣言します。`morph_many`フィールドの`name`オプションは、関連モデル上の`morph_to`リレーションの名前を指定するので、`name=commentable`は`Comment`の`Commentable`フィールドを指します。

```go
// models/post.go
type Post struct {
	model.Model

	ID    int64  `json:"id"`
	Title string `json:"title"`

	Comments []Comment `json:"comments,omitzero" model:"morph_many,name=commentable"`
	Image    *Image    `json:"image,omitzero" model:"morph_one,name=imageable"`
}
```

`morph_one`リレーションは、親が関連する行を高々1つしか持たない場合（投稿のカバー画像など）、`morph_many`と同じパターンに従います。この例では、`Image`は`ImageableType`と`ImageableID`フィールドと、`Imageable`という名前の`morph_to`フィールドを持ちます。`Comment`が`Commentable`を持つようにです。

`morph_many`と`morph_one`リレーションは、`has_many`と`has_one`リレーションと同様に、`With`、`Has`、`HasWhere`、`WithCount`、`model.Related`、`model.CreateRelated`で使用できます。それらはタイプカラムが親のmorph名を保持する行だけを読むので、ビデオのコメントが同じIDの投稿の下に表示されることはありません。

```go
post, err := model.Query[models.Post]().With("comments", "image").FromRoute(r)
if err != nil {
	return web.Fail(err)
}

recent, err := model.Related[models.Comment](&post).Latest().Limit(10).Get(r)
```

`morph_one`リレーションでは、[`of_many`](#has-one-of-many)を使い、目立つ単一のレコード（たとえば投稿の最新画像）を選ぶこともできます。

```go
LatestImage *Image `json:"latest_image,omitzero" model:"morph_one,name=imageable,of_many=latest"`
```

<a name="loading-polymorphic-relationships"></a>
### ポリモーフィックリレーションのロード

`morph_to`リレーションは、`belongs_to`リレーションをロードするときと同じく`With`でロードします。たとえば、最近のコメントのページでは、各コメントの下に投稿のタイトルやビデオの名前を表示できます。`Commentable`フィールドはどちらかの種類の親へのポインタを保持するので、型スイッチを使ってモデルにアクセスします。

```go
func Index(r *web.Request) *web.Response {
	comments, err := model.Query[models.Comment]().
		With("commentable").
		Latest().
		Limit(50).
		Get(r)
	if err != nil {
		return web.Fail(err)
	}

	for _, comment := range comments {
		switch parent := comment.Commentable.(type) {
		case *models.Post:
			fmt.Println(comment.Body, "on", parent.Title)
		case *models.Video:
			fmt.Println(comment.Body, "on", parent.Name)
		}
	}

	return web.JSON(comments)
}
```

Laravelはコメントが参照する型ごとに1回のクエリを実行するので、投稿とビデオに付いた50件のコメントをロードすると3回のクエリになります。コメントの親が削除されている場合、そのコメントはnilの`Commentable`をロードします。

親の各種類は独自のリレーションを持ちます。たとえば、投稿の著者やビデオのチャンネルです。それらのリレーションをロードするには、リレーションが必要な親モデルごとに`WithWhere`を1回呼びます。Laravelは各関数を、その関数のモデルのクエリに対してのみ実行します。次のクエリは、すべてのコメントをその親とともにロードし、各投稿の著者と各ビデオのチャンネルおよびタグもロードします。

```go
comments, err := model.Query[models.Comment]().
	WithWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.With("user")
	}).
	WithWhere("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.With("channel", "tags")
	}).
	Get(r)
```

ドット付きの名前は`morph_to`リレーションを越えられません。親の種類ごとに異なるリレーションを持つからです。そのため、`With("commentable.user")`はパニックし、`WithWhere`を教えます。

既に取得したコメントに`morph_to`リレーションをロードするには、`model.Load`、`model.LoadMany`、`model.LoadManyMissing`を使うこともできます。コメントに親をロードせずに1つのコメントの親を検索するには、コメントのタイプカラムとキーカラムを[`model.FindMorph`](#writing-polymorphic-relationships)に渡します。

```go
parent, err := model.FindMorph[models.Commentable](r, comment.CommentableType, comment.CommentableID)
```

`morph_to`リレーションは1つのモデルを参照するので、`WithCount("commentable")`はパニックします。コメントの親が存在するか確認するには、代わりに`Has`でフィルタします。

<a name="filtering-polymorphic-relationships"></a>
### リレーションが参照するモデルによるフィルタリング

`morph_to`リレーションは、他のリレーションをフィルタするのと同じようにフィルタできます。`Has("commentable")`は親がまだ存在するコメントを保持し、`DoesntHave("commentable")`は親が存在しないコメントを保持します。親のカラムでフィルタするには、1つの親モデルのビルダを受け取る関数を`HasWhere`に渡します。`HasWhere`はその種類のモデルに付いたコメントだけを保持します。たとえば、次のクエリはタイトルがGoに言及している投稿のコメントを検索し、ビデオのコメントはすべてスキップします。

```go
aboutGo, err := model.Query[models.Comment]().
	HasWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	Get(r)
```

1つのクエリで複数の種類の親に一致させるには、2つ目の`HasWhere`を`OrHasWhere`で結合します。たとえば、次のクエリはタイトルがGoに言及している投稿のコメントと、名前がGoに言及しているビデオのコメントを検索します。

```go
aboutGo, err := model.Query[models.Comment]().
	HasWhere("commentable", func(q *model.Builder[models.Post]) *model.Builder[models.Post] {
		return q.WhereLike("title", "%Go%", false)
	}).
	OrHasWhere("commentable", func(q *model.Builder[models.Video]) *model.Builder[models.Video] {
		return q.WhereLike("name", "%Go%", false)
	}).
	Get(r)
```

既に取得している1つのモデルに付いたコメントを検索するには、親を`WhereBelongsTo`に渡します。タイプカラムとキーカラムの両方を比較するので、投稿と同じIDを持つビデオは一致しません。

```go
comments, err := model.Query[models.Comment]().WhereBelongsTo(&post).Get(r)
```

`model.Related[models.Comment](&post)`は、親の側から同じ行を読みます。

モデルを持たずに親の種類でフィルタするには、タイプカラムを`model.MorphName`が返すmorph名と比較します。次のクエリは、ビデオに付いたすべてのコメントを検索します。

```go
onVideos, err := model.Query[models.Comment]().
	WhereEq("commentable_type", model.MorphName[models.Video]()).
	Get(r)
```

<a name="writing-polymorphic-relationships"></a>
### ポリモーフィックリレーションの書き込み

[親のリレーションを通じてコメントを作成する](#creating-related-models)と、Laravelはタイプカラムとキーカラムの両方を設定します。たとえば、次のコードは投稿にコメントを作成します。

```go
comment := models.Comment{Body: form.Body}
if err := model.CreateRelated(r, &post, &comment); err != nil {
	return web.Fail(err)
}
```

親を直接設定するには、インターフェイスを実装する任意のモデルを`model.Associate`に渡します。タイプカラムとキーカラムを設定し、親のコピーを`Commentable`フィールドに入れるので、その後`comment.Commentable`を読んでもクエリは実行されません。

```go
comment := models.Comment{Body: "Great video!"}
model.Associate(&comment, &video)

if err := model.Create(r, &comment); err != nil {
	return web.Fail(err)
}
```

コメントを別の親に移動するには、新しい親を関連付けてから、`model.Save(r, &comment)`でコメントを保存します。

フォームが親を指定することがあります。たとえば、画像の編集フォームで、ユーザーがリストからその画像を所有する投稿またはユーザーを選べるようにする場合です。親のタイプとキーをフォームのフィールドとして受け取り、`model.FindMorph`で親を検索します。その型引数は`morph_to`リレーションのインターフェイスで、`Morphs`内でそのインターフェイスを実装するモデルだけを検索します。

```go
type ImageOwner struct {
	ImageableType string `json:"imageable_type"`
	ImageableID   int64  `json:"imageable_id"`
}

func (f *ImageOwner) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.ImageableType, rule.Required, rule.In("post", "user")),
		rule.Field(&f.ImageableID, rule.Required),
	)
}

func UpdateOwner(r *web.Request) *web.Response {
	image, err := model.FromRoute[models.Image](r)
	if err != nil {
		return web.Fail(err)
	}

	form, err := r.Validate[ImageOwner]()
	if err != nil {
		return web.Fail(err)
	}

	owner, err := model.FindMorph[models.Imageable](r, form.ImageableType, form.ImageableID)
	if err != nil {
		return web.Fail(err)
	}

	model.Associate(&image, owner)

	if err := model.Save(r, &image); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

タイプがそのインターフェイスのどのモデルも指していない場合や、そのモデルのどの行もそのキーを持たない場合、`FindMorph`は`*db.NotFoundError`を返します。そのエラーを`web.Fail`に渡すと404で応答します。

<a name="many-to-many-polymorphic-relationships"></a>
### 多対多ポリモーフィックリレーション

タグはポリモーフィックな多対多リレーションの一般的な用途です。たとえば、投稿は多数のタグを持ち、ビデオも多数のタグを持ち、各タグは多数の投稿と多数のビデオに付くことがあります。1つの`taggables`結合テーブルがすべてのリンクを保持します。各行はタグのキーと、そのタグが付いているモデルのタイプおよびキーを保持します。

```go
func createTaggablesTable(ctx context.Context) error {
	return schema.Create(ctx, "taggables", func(table *schema.Blueprint) {
		table.ForeignID("tag_id").Constrained().CascadeOnDelete()
		table.Morphs("taggable")

		table.Unique("tag_id", "taggable_type", "taggable_id")
	})
}
```

タグ付けできる各モデルは`morph_to_many`リレーションを宣言し、`Tag`モデルはタグ付けする型ごとに1つの`morphed_by_many`リレーションを宣言します。`name`オプションは結合テーブルのタイプカラムとキーカラムの接頭辞なので、`name=taggable`は`taggable_type`と`taggable_id`を読みます。

```go
// models/post.go
Tags []Tag `json:"tags,omitzero" model:"morph_to_many,name=taggable"`
```

```go
// models/tag.go
type Tag struct {
	model.Model

	ID   int64  `json:"id"`
	Name string `json:"name"`

	Posts  []Post  `json:"posts,omitzero" model:"morphed_by_many,name=taggable"`
	Videos []Video `json:"videos,omitzero" model:"morphed_by_many,name=taggable"`
}
```

デフォルトでは、結合テーブル名は`name`を複数形にしたものなので、`taggable`は`taggables`になります。タグのカラムはタグモデル名のスネークケースに`_id`を付けたものなので、`Tag`は`tag_id`を読みます。テーブルやカラムに別の名前がある場合は、`table`を設定し、`morph_to_many`では`related_column`、`morphed_by_many`では`parent_column`を設定します。これらのリレーションのどちらの側も、そのフィールドでモデルの型を指定するので、インターフェイスも`Morphs`のエントリも必要ありません。

これらのリレーションは[`belongs_to_many`](#belongs-to-many)リレーションと同じように機能し、[結合行を保持する](#defining-join-row-models)要素型も含みます。それらは、モデルのmorph名を保持する結合行だけを読みます。`model.Attach`、`Detach`、`Sync`、`Toggle`、`UpdateJoinRow`、`CreateRelated`は`taggable_type`カラムを代わりに書き込むので、投稿のタグを同期してもビデオのタグには触れません。

```go
if _, err := model.Sync(r, &post, "tags", form.TagIDs); err != nil {
	return web.Fail(err)
}

if err := model.Attach(r, &video, tag); err != nil {
	return web.Fail(err)
}
```

<a name="serializing-relationships"></a>
## リレーションのシリアライズ

モデルをJSONとして返すとき（`web.JSON`または[Inertia](inertia.md)のpropsで）、ロード済みの各リレーションはそのフィールドの`json`名でエンコードされます。そのため、ページは独自のレスポンス構造体なしで関連モデルを取得します。ロードされていないリレーションはnilなので、`json`タグの`omitzero`がそれを除外し、レスポンスにはロードしたリレーションだけが含まれます。

```go
func Show(r *web.Request) *web.Response {
	user, err := model.Query[models.User]().With("posts").FromRoute(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(user)
}
```

そのハンドラは、ユーザーをロード済みの`posts`配列とともに返します。モデルのないロード済みリレーションは`[]`としてエンコードされます。

```json
{
	"id": 1,
	"name": "Taylor",
	"posts": [
		{
			"id": 1,
			"user_id": 1,
			"title": "Hello"
		}
	]
}
```

単一の関連モデルの場合、Laravelはレコードが存在しないことと、ロードしなかったリレーションを区別します。たとえば、`json:"editor,omitzero"`では、`web.JSON`とInertiaはロードするまで`editor`を省略します。投稿に編集者がいない場合、リレーションをロードすると`"editor": null`がレスポンスに追加されます。Goの`json.Marshal`を直接呼んだ場合は、どちらのnil値も省略されたままです。

関連モデルは、返すモデルと同じ[シリアライズのルール](models.md#serializing-models)に従うので、`json:"-"`タグを付けた関連モデルのフィールドはサーバに残ります。

<a name="serializing-aggregates"></a>
#### 集計のシリアライズ

カウントや集計は、モデルのカラムと並んで、そのフィールドの`json`名（`comments_count`や`posts_votes`）でエンコードされます。

```json
{
	"id": 1,
	"title": "Hello",
	"comments_count": 3
}
```

`*int`や`*bool`のようなポインタフィールドはクエリがロードするまでnilのままなので、`omitzero`はロードされていないカウントや集計をJSONレスポンスから除外します。ロードされた0のカウントは`"comments_count": 0`としてエンコードされ、関連モデルのないロード済みの存在チェックは`"has_posts": false`としてエンコードされます。代わりに集計を素の`int`や`bool`として宣言すると、それをロードしないクエリも`0`や`false`をクライアントに送信し、`omitzero`を追加するとロードされた0や`false`の値も除外されてしまいます。

<a name="serializing-join-rows"></a>
#### 結合行のシリアライズ

リレーションの要素型が[結合行を保持する](#defining-join-row-models)場合、各関連モデルは、結合行フィールドの`json`名（たとえば`join`）の下に結合行をネストしてエンコードされます。

```json
{
	"id": 1,
	"name": "Taylor",
	"roles": [
		{
			"id": 2,
			"name": "admin",
			"join": {
				"level": "owner",
				"created_at": "2026-11-10T09:00:00Z",
				"updated_at": "2026-11-10T09:00:00Z"
			}
		}
	]
}
```

<a name="serializing-polymorphic-relationships"></a>
#### ポリモーフィックリレーションのシリアライズ

ロード済みの`morph_to`リレーションは、保持するモデルとしてエンコードされ、モデルの型を表すフィールドはありません。親がどの種類のモデルか判断するには、コメントのタイプカラムを読みます（ビデオの場合は`"commentable_type": "clip"`）。

```json
{
	"id": 4,
	"body": "Great video!",
	"commentable_type": "clip",
	"commentable_id": 1,
	"commentable": {
		"id": 1,
		"name": "Intro"
	}
}
```
