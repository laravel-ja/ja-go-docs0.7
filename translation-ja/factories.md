# データベース：モデルファクトリ

- [イントロダクション](#introduction)
- [ファクトリの定義](#defining-factories)
    - [ファクトリの配置場所](#where-factories-live)
    - [ファクトリ内の親](#parents-in-a-factory)
    - [ファクトリのステート](#factory-states)
- [ファクトリを使ったモデルの作成](#creating-models-with-factories)
    - [シーダでのファクトリの使用](#using-factories-in-seeders)
    - [カラムのオーバーライド](#overriding-columns)
    - [モデルを保存せずに作成する](#making-models-without-saving-them)
    - [シーケンス](#sequences)
- [ファクトリのリレーション](#factory-relationships)
    - [Has OneとHas Many](#has-one-and-has-many)
    - [Belongs To](#belongs-to)
    - [Belongs To Many](#belongs-to-many)
    - [モデルの再利用](#recycling-models)
- [作成後のコールバック](#after-creating-callbacks)
- [大量の行の挿入](#inserting-many-rows)
- [フェイクデータ](#fake-data)
    - [ユニークな値](#unique-values)
    - [パスワード](#passwords)
    - [再現可能な値](#repeatable-values)
- [ファクトリを使ったテスト](#testing-with-factories)

<a name="introduction"></a>
## イントロダクション

アプリケーションをテストしたりデータベースにシードしたりするとき、認可テスト用のユーザーと投稿や、ローカルデモ用の50人のユーザーなど、現実に即したレコードが必要になることがよくあります。テストごとにすべてのカラムを書き出すと定型コードが増え、必須カラムを追加するとそれらのテストがすべて壊れます。

モデルファクトリは各モデルの各カラムに妥当なデフォルト値を用意するので、テストやシーダは関心のあるカラムだけを設定すれば済みます。テストでは、テストクライアントを通じてモデルを作成します。

```go
user := client.Create(factories.User)
posts := client.CreateMany(3, factories.Post.For(user))
```

`For(user)` は3つの投稿をすべて同じユーザーに割り当てます。投稿が作成者と編集者の両方としてユーザーに属する場合は、`factories.Post.For(user, "author")` のようにリレーション名を指定して選択します。

新しいアプリケーションには、`User`モデルのファクトリが `database/factories/user.go` に含まれています。

```go
// database/factories/user.go
package factories

import (
	"go.laravel.com/factory"

	"app/models"
)

// Userはパスワードが "password" の認証済みユーザーを作成する
var User = factory.New(func(fake *factory.Faker) models.User {
	return models.User{
		Name:            fake.Name(),
		Email:           fake.Unique().Email(),
		EmailVerifiedAt: new(fake.Now()),
		Password:        fake.Password(),
	}
})

// Unverifiedはユーザーのメールアドレスを未認証にする
func Unverified(_ *factory.Faker, user *models.User) {
	user.EmailVerifiedAt = nil
}
```

`factory.New` はファクトリの定義を受け取ります。定義は、[フェイクデータ](#fake-data)を生成するための`*factory.Faker`を受け取り、デフォルト値を持つモデルを返す関数です。これは`*factory.Factory[models.User]`を返すので、パッケージ変数に保持します。`Unverified`は再利用可能な[ステート](#factory-states)、つまりファクトリが構築したモデルを変更する単純な関数です。ファクトリやステートをどこかに登録する必要はありません。

ファクトリは[`model.Create`](models.md#creating-models)でモデルを挿入するため、[フック](models.md#hooks)、[イベント](models.md#events)、タイムスタンプ、データベースのデフォルト値はハンドラ内と同じように動作します。各`Create`または`CreateMany`呼び出しは1つのトランザクションで実行されるので、モデル、その親、その子はまとめてコミットまたはロールバックされます。

<a name="defining-factories"></a>
## ファクトリの定義

<a name="where-factories-live"></a>
### ファクトリの配置場所

各モデルのファクトリとステートは、モデルにちなんで名付けたファイル（たとえば`database/factories/post.go`）に入れて`database/factories`に置きます。ディレクトリ内のすべてのファイルは`factories`パッケージに属するため、テストとシーダは`app/database/factories`を1度インポートすれば、`factories.Post`のように名前で各ファクトリにアクセスできます。

定義はデータベースにデフォルトを持たない各カラムを設定します。IDとタイムスタンプ（データベースと`model.Create`が埋める）と、`db:",default"`をタグ付けしたカラムは省略します。モデルに必須カラムを追加したら、ファクトリを使うテストが通り続けるようモデルのファクトリにも追加します。

<a name="parents-in-a-factory"></a>
### ファクトリ内の親

投稿はユーザーに属するため、投稿のファクトリは作成する各投稿のユーザーを必要とします。たとえば、次は[モデルリレーションガイド](model-relationships.md#belongs-to)にあるものと同じ`Post`モデルに対するファクトリで、`UserID`カラム、NULL許容の`PublishedAt`カラム、`model:"belongs_to"`タグの付いた`User`フィールドを持ちます。ファクトリの末尾に`For(User)`を付けると、各投稿に専用のユーザーが与えられます。

```go
// database/factories/post.go
package factories

import (
	"go.laravel.com/factory"

	"app/models"
)

// Postは下書き投稿を専用のユーザー付きで作成する
var Post = factory.New(func(fake *factory.Faker) models.Post {
	return models.Post{Title: fake.Sentence()}
}).For(User)
```

ファクトリが各投稿を挿入する前に、同じトランザクション内で`User`ファクトリを使ってユーザーを作成し、投稿の`user_id`を設定し、そのユーザーを投稿の`User`フィールドに入れます。呼び出し側がユーザーを自身で渡す場合は、後から指定する[`For`](#belongs-to)、[`Has`](#has-one-and-has-many)、または`UserID`を設定するステートを通じて渡しますが、その場合Laravelは`User`ファクトリを完全にスキップします。

[`morph_to`](model-relationships.md#polymorphic-relationships)リレーションもファクトリを受け付けるので、コメントのファクトリは`For(Post)`で終えてもよく、テストで`For(video)`とするとコメントは代わりにビデオに紐付きます。

<a name="factory-states"></a>
### ファクトリのステート

ファクトリのステートを使うと、公開済み投稿やメールアドレスをまだ認証していないユーザーなど、モデルのデフォルト値への再利用可能な変更を定義できます。各ステートは、フェイク生成器とモデルへのポインタを受け取り、変更するカラムを設定する関数として書きます。

```go
// database/factories/post.go
func Published(fake *factory.Faker, post *models.Post) {
	post.PublishedAt = new(fake.Now().AddDate(0, 0, -1))
}

func Scheduled(fake *factory.Faker, post *models.Post) {
	post.PublishedAt = new(fake.Future(7 * 24 * time.Hour))
}
```

ステートを適用するには、ファクトリの`State`メソッドに渡します。ステートは定義の後に渡した順で実行されるので、2つのステートが同じカラムを設定する場合、後のステートの値が優先されます。

```go
post := client.Create(factories.Post.State(factories.Published))
```

ステートが呼び出し側からの値（投稿のタイトルなど）を必要とする場合は、値を受け取ってステートを返す関数を書きます。

```go
// database/factories/post.go
func Titled(title string) func(*factory.Faker, *models.Post) {
	return func(_ *factory.Faker, post *models.Post) {
		post.Title = title
	}
}
```

あとは、返されたステートを他のステートと同じように`State`に渡します: `factories.Post.State(factories.Titled("Hello"))`。

ファクトリのメソッドは新しいファクトリを返し、呼び出した元のファクトリは変更しません。複数のテストが同じバリエーションを使う場合は、`State`を一度呼んで新しいファクトリを変数に保持できます。

```go
// database/factories/post.go
var PublishedPost = Post.State(Published)
```

> [!NOTE]
> 時間を設定するステートは、`time.Now()`ではなく`fake.Now()`、`fake.Past`、または`fake.Future`から時刻を読むようにします。フェイク生成器はアプリケーションのクロックを基準に数えるので、[時間を移動する](testing.md#time-travel)テストでも、`Published`はテストの時刻の1日前に投稿の日付を設定します。

<a name="creating-models-with-factories"></a>
## ファクトリを使ったモデルの作成

テストでは、テストクライアントの`Create`と`CreateMany`メソッドでモデルを作成します。`Create`は1つのモデルを挿入し、データベースが保存したとおりの、ID、タイムスタンプ、デフォルト値を含むモデルを返します。`CreateMany`は指定した数のモデルを挿入し、スライスを返します。

```go
user := client.Create(factories.User)

users := client.CreateMany(3, factories.User.State(factories.Unverified))
```

どちらのメソッドもクライアントのデータベースを通じて挿入するので、[`laraveltest.RefreshDatabase`](testing.md#refreshing-the-database)を使えばテスト終了時に行が消えます。どちらも挿入が失敗するとテストを失敗させるため、エラーを確認する必要はありません。`CreateMany`はすべてのモデルを1つのトランザクションで作成するので、1つの挿入が失敗するとどのモデルも残りません。

<a name="using-factories-in-seeders"></a>
### シーダでのファクトリの使用

[シーダ](seeding.md)にはテストクライアントがないので、`context.Context`を受け取りエラーを返すファクトリ自身の`Create`、`CreateMany`、`InsertMany`メソッドを呼び出します。これらのメソッドはそのコンテキストを通じて書き込むので、行はシーダのトランザクションに加わります。たとえば、次のシーダは3つの投稿を持つ10人のユーザーを作成します。

```go
// database/seeders/users.go
package seeders

import (
	"context"

	"app/database/factories"
)

func users(ctx context.Context) error {
	_, err := factories.User.Has(3, factories.Post).CreateMany(ctx, 10)

	return err
}
```

1回の`db:seed`実行内のすべてのファクトリはその実行のフェイク生成器を共有するので、フェイク生成器の[ユニークな値](#unique-values)はシーダをまたいで重複せず、[パスワード](#passwords)のハッシュ化は1回だけです。

> [!NOTE]
> ファクトリは作成する各モデルに対して[モデルイベント](models.md#events)をディスパッチするので、リスナがシードされた各ユーザーにウェルカムメールを送る可能性があります。イベントなしでシードするには、`ctx`の代わりに`event.Muted(ctx)`を渡します。

<a name="overriding-columns"></a>
### カラムのオーバーライド

1回の呼び出しで特定のカラムを設定するには（たとえば、テストがプロフィールページで確認するユーザー名）、ファクトリの後に関数リテラルを渡します。その関数はファクトリのステートが実行された後のモデルを受け取り、コンパイラが各フィールドの名前と型を検査します。

```go
taylor := client.Create(factories.User, func(u *models.User) {
	u.Name = "Taylor"
	u.Email = "taylor@laravel.com"
})
```

オーバーライドを[`Has`](#has-one-and-has-many)と組み合わせて、関連モデルを同時に作成できます。

```go
user := client.Create(factories.User.Has(3, factories.Post), func(u *models.User) {
	u.Name = "Taylor"
})
```

`CreateMany`に渡したオーバーライドは作成するすべてのモデルに適用されます。各モデルに異なる値を持たせるには、代わりに[シーケンス](#sequences)を使います。

<a name="making-models-without-saving-them"></a>
### モデルを保存せずに作成する

[ポリシー](authorization.md)やユーザー名を整形する関数など、モデルを受け取るがデータベースを読まないコードがあります。そのようなコード向けに、`Make`は定義とステートでモデルを構築しますが挿入しないので、そのIDはゼロです。

```go
post := client.Make(factories.Post.State(factories.Published))
```

`Make`は親を作成しないので、既存のユーザーを`For`に渡さない限り、上の投稿にはユーザーがいません。

<a name="sequences"></a>
### シーケンス

カラムを作成したモデルごとに異なる値にしたい場合は、`Sequence`を使います。関数はフェイク生成器、各モデル、呼び出し内のモデルのゼロ始まりのインデックスを受け取ります。たとえば、次は10人のユーザーを作成し、1人おきのユーザーを未認証にします。

```go
users := client.CreateMany(10, factories.User.Sequence(func(_ *factory.Faker, user *models.User, i int) {
	if i%2 == 1 {
		user.EmailVerifiedAt = nil
	}
}))
```

<a name="factory-relationships"></a>
## ファクトリのリレーション

ほとんどのテストは、数件の投稿を持つユーザーやタグを持つ投稿など、関連する行を必要とします。`For`、`Has`、`HasOne`、`HasWith`は渡したモデルまたはファクトリからリレーションを推測します。複数のリレーションが一致する場合、Laravelはパニックしてその名前を列挙します。選択するには、リレーション名をスネークケースで最後の引数に渡します。

<a name="has-one-and-has-many"></a>
### Has OneとHas Many

`Has`を使って各モデルに関連する子モデルを作成します。子の数とそのファクトリを渡します。たとえば、`factories.User.Has(3, factories.Post, "posts")`はユーザーごとに3つの投稿を作成します。投稿を保持する書き込み可能なリレーションが1つだけなら、名前を省略できます。

```go
user := client.Create(factories.User.Has(3, factories.Post.State(factories.Published)))

fmt.Println(len(user.Posts)) // 3
```

Laravelは各子の外部キーを新しい親のIDに設定するので、投稿ファクトリ自身の`For(User)`は別のユーザーを作成しません。返されたモデルはファクトリが書き込んだリレーションを保持するため、`user.Posts`は3つの投稿を保持し、各投稿の`User`は追加のクエリなしで新しいユーザーを保持します。`morph_one`または`morph_many`リレーションを通じて作成された子には、その型カラムと`morph_to`フィールドも設定されます。`Has`呼び出しをネストして多階層のツリーを構築できます。

```go
users := client.CreateMany(5, factories.User.Has(
	3, factories.Post.Has(2, factories.Comment),
))
```

これは5人のユーザー、15件の投稿、30件のコメントを1つのトランザクションで作成します。

`has_one`リレーションを通じて単一のプロフィールを作成するには、`HasOne`を使います。`factories.User.HasOne(factories.Profile, "profile")`のようにリレーション名を明示するか、Laravelに推測させます。

```go
user := client.Create(factories.User.HasOne(factories.Profile))
```

<a name="belongs-to"></a>
### Belongs To

`For`を使って、`belongs_to`リレーションを通じて作成済みモデルに親を与えます。`For`は存在するモデルまたは別のファクトリのいずれかを受け付けます。

```go
user := client.Create(factories.User)

posts := client.CreateMany(3, factories.Post.For(user))

posts = client.CreateMany(3, factories.Post.For(factories.User.State(factories.Unverified)))
```

最初の呼び出しは3つの投稿すべてを`user`に割り当てます。2回目の呼び出しは各投稿に対して未認証のユーザーを作成します。どちらの呼び出しでも、`Post`ファクトリの`For(User)`は実行されません。同じリレーションに対する後からの`For`がそれを置き換えるためです。複数のモデルに1人の新しい親を与えるには、最初の呼び出しのように親を先に作成してモデルを渡します。

`For`は[`morph_to`](model-relationships.md#polymorphic-relationships)リレーションも受け付け、そのリレーションのインターフェイスを実装する任意のモデルのモデルまたはファクトリを受け付けます。`For`はキーとともに型カラムを設定します。

```go
video := client.Create(factories.Video)

comments := client.CreateMany(3, factories.Comment.For(video))

comments = client.CreateMany(3, factories.Comment.For(factories.Post))
```

最初の呼び出しは3つのコメントすべてを`video`に載せ、2回目の呼び出しは各コメントに対して投稿を作成します。`For`にIDがゼロのモデルを渡すとパニックします。まだ存在しないモデルは親になれないためです。先にモデルを作成するか、そのファクトリを渡してください。

<a name="belongs-to-many"></a>
### Belongs To Many

`belongs_to_many`リレーションを通じて、`Has`は新しい関連モデルを作成し、それぞれを結合行でリンクします。すでに存在するモデルをリンクするには、それらを`Attach`に渡します。

```go
post := client.Create(factories.Post.Has(3, factories.Tag))

tags := client.CreateMany(3, factories.Tag)

posts := client.CreateMany(5, factories.Post.Attach(tags...))
```

2回目の呼び出しは同じ3つのタグを5つの投稿すべてにリンクし、返された各投稿はそのタグを保持します。IDがある場合や、複数のリレーションがタグを保持する場合は、`factories.Post.AttachTo("tags", ids...)`または`factories.Post.AttachTo("tags", tags...)`でリレーション名を指定します。

タグが投稿にピン留めされているかどうかなど、結合テーブルに追加のカラムを設定するには、`HasWith`を使います。これは関連モデルのゼロ始まりのインデックスで各結合行の値を返す関数を受け取ります。この例では、最初のタグはピン留めされ、2番目はされていません。

```go
pinned := func(i int) db.Values {
	return db.Values{"pinned": i == 0}
}

post := client.Create(factories.Post.HasWith(2, factories.Tag, pinned))
```

投稿にタグ用の結合テーブルが複数ある場合は、コールバックの後にリレーション名を渡します。たとえば`factories.Post.HasWith(2, factories.Tag, pinned, "tags")`です。

既存のタグの結合行カラムを設定するには、各タグからその値へのマップを`AttachWith`に渡します。[`model.AttachWith`](model-relationships.md#writing-join-row-columns)と同様、IDをキーとして使う場合は名前を最後に渡します。

```go
posts := client.CreateMany(5, factories.Post.AttachWith(map[*models.Tag]db.Values{
	&tags[0]: {"pinned": true},
	&tags[1]: {"pinned": false},
}))
```

`Has`と`Attach`は[`morph_to_many`と`morphed_by_many`](model-relationships.md#many-to-many-polymorphic-relationships)リレーションでも動作し、各結合行に型カラムを設定します。

<a name="recycling-models"></a>
### モデルの再利用

コメントがユーザーと投稿の両方に属し、その投稿もユーザーに属する場合、そのコメントをファクトリで作成すると通常は2人の別々のユーザーが作成されます。`Recycle`は、同じ型のモデルを作成することになる`For`、つまり作成内のすべての`For`（親自身のファクトリ内のものも含む）に既存のモデルを渡します。

```go
user := client.Create(factories.User)

comments := client.CreateMany(3, factories.Comment.Recycle(user))
```

これで、すべてのコメントとすべての投稿は`user`に属します。`Recycle`は`For`に渡したファクトリにも及びます。つまり、`factories.Comment.For(factories.PublishedPost).Recycle(user)`は各コメントに対して`user`による公開済み投稿を作成します。`Recycle`にスライス（`users`など）を渡して、親ごとにその中のモデルをランダムに1つ選ぶこともできます。

<a name="after-creating-callbacks"></a>
## 作成後のコールバック

モデルの作成にカラムや直接のリレーションを超える作業が必要な場合は、`AfterCreating`を使って作成のトランザクション内で各作成モデルに対して関数を実行します。たとえば、次の`Admin`ファクトリは共有の`admin`ロールを見つけるか作成し、作成するすべてのユーザーにリンクします。

```go
// database/factories/user.go
var Admin = User.AfterCreating(func(ctx context.Context, user *models.User) error {
	role, _, err := model.FirstOrCreate[models.Role](ctx, db.Values{"name": "admin"}, nil)
	if err != nil {
		return err
	}

	return model.Attach(ctx, user, role)
})
```

関数は、ファクトリが`Has`で書き込んだリレーションがすでにロードされた状態の各モデルを受け取ります。関数の`ctx`で書き込むので、作業は作成のトランザクションに加わります。関数がエラーを返すと、作成全体がロールバックされ、呼び出し側はエラーを受け取ります。

<a name="inserting-many-rows"></a>
## 大量の行の挿入

モデルとして返す必要がない数千行をシードする場合は、`CreateMany`ではなく`InsertMany`を呼び出します。バッチ化した複数行の挿入で行を書き込み、エラーだけを返します。たとえば、次の[シーダ](#using-factories-in-seeders)は1万件のコメントを10人のユーザーと50件の投稿に分散させます。

```go
func comments(ctx context.Context) error {
	users, err := factories.User.CreateMany(ctx, 10)
	if err != nil {
		return err
	}

	posts, err := factories.Post.Recycle(users).CreateMany(ctx, 50)
	if err != nil {
		return err
	}

	return factories.Comment.Recycle(users, posts).InsertMany(ctx, 10_000)
}
```

`InsertMany`はタイムスタンプを設定しますが、フック、イベント、`AfterCreating`コールバックをスキップします。関連モデルを作成できないため、ファクトリに存在する親を渡します。`Recycle`を使うか、`For`にモデルを渡すか、外部キーを設定するステートを使います。そうしない場合、`InsertMany`は行を1つも書き込む前にエラーを返します。テストでは、`client.InsertMany`も同じように書き込み、エラー時にテストを失敗させます。

<a name="fake-data"></a>
## フェイクデータ

ファクトリの定義、ステート、シーケンスは`*factory.Faker`を受け取ります。これは実行のたびに現実的なランダム値を生成します。

| メソッド | 戻り値 |
| --- | --- |
| `Name()`, `FirstName()`, `LastName()`, `UserName()` | 人の氏名、またはその一部 |
| `Email()` | `example.com`、`example.org`、または`example.net`のアドレス（メールを受信できない） |
| `Word()`, `Words(5)`, `Slug()`, `Sentence()`, `Paragraph()`, `Paragraphs(3)` | Lorem ipsumのテキスト、およびハイフンで結ばれた3語のスラッグ |
| `Number(1, 100)`, `Decimal(1, 999, 2)`, `Float(0, 5)` | `int`、小数点以下2桁の`numeric.Decimal`、または範囲内の`float64` |
| `Boolean(25)` | 25%の確率で`true` |
| `Pick("draft", "review", "live")` | 値のいずれか1つ |
| `Past(30 * 24 * time.Hour)`, `Future(7 * 24 * time.Hour)`, `Between(start, end)` | アプリケーションの時刻より前か後の`time.Time`、または2つの時刻の間 |
| `PastDate(30 * 24 * time.Hour)`, `FutureDate(365 * 24 * time.Hour)`, `DateBetween(start, end)` | 今日より前か後の`date.Date`、または2つのカレンダー日の間 |
| `Company()`, `StreetAddress()`, `City()`, `State()`, `PostalCode()`, `Country()`, `CountryCode()`, `PhoneNumber()` | 住所データ |
| `URL()`, `IPv4()`, `IPv6()` | 例示とドキュメント用に予約されたWebおよびネットワークのアドレス |
| `UUID()`, `ULID()`, `Alphanumeric(10)` | 識別子 |
| `Password()` | `"password"`のハッシュ |

<a name="unique-values"></a>
### ユニークな値

`email`などユニークインデックスを持つカラムには、メソッドの前に`Unique()`を呼び出して、フェイク生成器が同じ値を2回返さないようにします。

```go
Email: fake.Unique().Email(),
```

生成された値が何度も続けて重複する場合、`Unique()`は数値（`ayla.hirthe.2@example.net`など）を追加するので、値が尽きることはありません。`Unique().Number(..)`と`Unique().Alphanumeric(..)`は値の形を変えずに数値を追加できないため、範囲がほぼ尽きるとパニックします。`Unique()`はフェイク生成器が生成した値だけを追跡し、データベーステーブルにすでにある行は追跡しないことに注意してください。

<a name="passwords"></a>
### パスワード

`Password()`は`"password"`のbcryptハッシュを返すので、テストはそのパスワードでファクトリのユーザーとしてログインできます。フェイク生成器はアプリケーションの[ハッシャー](hashing.md)でパスワードを一度ハッシュ化してそのハッシュを再利用するので、1,000人のテストユーザーを作成しても計算は1,000回ではなく1回です。

<a name="repeatable-values"></a>
### 再現可能な値

テストがフェイク値で失敗したとき、次の実行でも同じ値で失敗してほしいはずです。テストクライアントはテスト名からフェイク生成器をシードするので、テストは実行のたびに同じフェイク値を受け取ります。

テスト外（たとえばデモデータベースを構築するシーダ）で同じ値を使いたい場合は、`factory.WithFaker`を通じてファクトリに独自の`Seed`を持つフェイク生成器を与えます。

```go
ctx = factory.WithFaker(ctx, &factory.Faker{Hasher: hash.From(ctx), Seed: 42})
```

<a name="testing-with-factories"></a>
## ファクトリを使ったテスト

テストでは、ファクトリを使ってデータベースを設定し、リクエストを送り、結果を`AssertModelExists`、`AssertModelMissing`、その他の[データベースアサーション](testing.md#database-assertions)で検証します。

```go
// tests/feature/posts_test.go
package feature_test

import (
	"fmt"
	"testing"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanDeleteTheirPosts(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)
	post := client.Create(factories.Post.For(user))

	client.ActingAs(&user).Delete(fmt.Sprintf("/posts/%d", post.ID)).AssertRedirect("/posts")

	client.AssertModelMissing(&post)
}
```

フェイク値はテストごとに変わるので、テストが設定した値に対してアサートするか、`user.Email`のようにファクトリが返したモデルから値を読み取ってアサートします。
