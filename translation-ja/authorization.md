# 認可

- [イントロダクション](#introduction)
- [ポリシーの作成](#writing-policies)
    - [ポリシーのレスポンス](#denying-with-a-message)
    - [レコードのないアビリティ](#abilities-without-a-record)
    - [ゲスト](#guests)
    - [管理者にすべてを許可する](#allowing-administrators-everything)
    - [データベースにクエリするアビリティ](#abilities-that-query-the-database)
- [アビリティのチェック](#checking-abilities)
    - [追加の引数を渡す](#passing-more-arguments)
    - [フォームの認可](#authorizing-a-form)
    - [ユーザー以外の型をチェックする](#checking-types-other-than-users)
- [フロントエンドとアビリティを共有する](#sharing-abilities-with-the-frontend)
    - [ビューでの共有](#sharing-abilities-in-views)
    - [Inertiaでの共有](#sharing-abilities-with-inertia)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

[認証](authentication.md)が現在のユーザーを特定するのに対し、認可はそのユーザーが実行を許可されているアクションを決定します。たとえばブログアプリケーションでは、どのユーザーも公開済みの投稿を読めますが、編集や削除ができるのはその投稿者だけです。

Laravelは認可ルールをポリシーに整理します。ポリシーはアビリティごとに1つの関数の集まりで（たとえば投稿の更新や削除など）、各関数は与えられたユーザーに対して判定する`auth.Ability`を返します。アビリティをチェックするときにポリシー関数自体を呼び出すので、綴りを間違えた名前や誤った型のレコードは、アプリケーションのコンパイル時に検出されます。

```go
if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
	return web.Fail(err)
}
```

<a name="writing-policies"></a>
## ポリシーの作成

ポリシーは`policies`パッケージに置き、各モデルに専用のファイルを用意します。各関数は判定に必要なレコードを受け取り、`auth.Ability`を返します。アビリティはコンテキストとログイン済みユーザーを受け取り、アクションを許可する場合に`nil`を、拒否する場合に拒否を返す関数です。

たとえば、各`Post`モデルが投稿者の`UserID`を保存しているとします。`policies/post.go`にあるこのポリシーは、投稿者だけに投稿の更新または削除を許可します。

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

`auth.Allow`は引数がtrueのときに`nil`を返し、それ以外は拒否を返します。登録するものは何もありません。アビリティをチェックする場所で`policies`パッケージをインポートします。

各関数には、それが許可するアクションと対象のモデルにちなんだ名前を付けます。一般的な名前は`ViewAnyPost`、`ViewPost`、`CreatePost`、`UpdatePost`、`DeletePost`、`RestorePost`、`ForceDeletePost`ですが、アプリケーションに必要なアビリティは自由に追加できます。

ポリシーは通常の関数の集まりなので、同じチェックを行うアビリティは同じファイル内の非公開のヘルパを共有できます。

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(ownsPost(user, post))
	}
}

func ownsPost(user *models.User, post *models.Post) bool {
	return user.ID == post.UserID
}
```

<a name="denying-with-a-message"></a>
### ポリシーのレスポンス

`auth.Allow`があるアクションを拒否すると、ユーザーは`403`ステータスとデフォルトメッセージ「This action is unauthorized.」を受け取ります。代わりに独自の拒否メッセージを返すには、メッセージを指定した`auth.Deny`を返します。アクションを許可する場合は`nil`を返します。

```go
func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		return nil
	}
}
```

未許可のユーザーからレコードの存在を隠したい場合（たとえば、別のチームの非公開プロジェクトなど）は、`auth.DenyAsNotFound()`を返します。これは`403`ではなく`404`ステータスで応答します。

```go
func ViewProject(project *models.Project) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		if user.TeamID != project.TeamID {
			return auth.DenyAsNotFound()
		}

		return nil
	}
}
```

まったく別のHTTPステータスコードが必要な場合は、`auth.DenyWithStatus`を呼び出します。これはそのステータスコードと標準テキスト（`401`なら「Unauthorized」など）で応答します。

```go
return auth.DenyWithStatus(401)
```

<a name="abilities-without-a-record"></a>
### レコードのないアビリティ

投稿の作成のように、まだレコードを伴わないアビリティもあります。それらの関数は引数を取りません。この例は、メールアドレスを確認済みのユーザーに投稿の作成を許可します。

```go
func CreatePost() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.EmailVerifiedAt != nil)
	}
}
```

管理ダッシュボードの表示のように、特定のモデルを伴わないアビリティは専用のファイル（たとえば`policies/admin.go`）に置きます。たとえば、ユーザーに`IsAdmin`フィールドがあるとします。

```go
package policies

import (
	"context"

	"go.laravel.com/auth"

	"app/models"
)

func ViewAdminDashboard() auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.IsAdmin)
	}
}
```

<a name="guests"></a>
### ゲスト

デフォルトでは、Laravelは`auth.Ability`を実行せずにゲストを拒否するので、アビリティは常にユーザーを受け取ります。ゲストについて自分で判定するには、代わりに`auth.GuestAbility`を返します。これはログインしていない訪問者に対して`nil`を受け取ります。たとえば、投稿に`Published`フィールドがあるとすると、誰でも公開済みの投稿を閲覧できますが、下書きを閲覧できるのはその投稿者だけです。

```go
func ViewPost(post *models.Post) auth.GuestAbility[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(post.Published || user != nil && user.ID == post.UserID)
	}
}
```

<a name="allowing-administrators-everything"></a>
### 管理者にすべてを許可する

ポリシーが対象とするすべてのアクションの実行を許可された管理者がいる場合があります。すべてのアビリティで`IsAdmin`をチェックするのではなく、同じファイルにアビリティをそのチェックでラップする関数を書き、管理者が常に実行できる各アビリティをラップします。

```go
func orAdmin(ability auth.Ability[models.User]) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.IsAdmin {
			return nil
		}

		return ability(ctx, user)
	}
}

func UpdatePost(post *models.Post) auth.Ability[models.User] {
	return orAdmin(func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	})
}
```

ラッパはラップするアビリティの前に実行され、次の3つのいずれかの方法で判定します。

- `nil`を返すと、ラップされたアビリティを実行せずに即座に許可します。
- 拒否（停止されたユーザーに対して`auth.Deny("Your account is suspended.")`を返すなど）を返すと、即座に拒否します。
- ラップされたアビリティを呼び出すと、そのアビリティ自身が判定します。

Laravelは`auth.Ability`が実行される前にゲストを拒否するので、`orAdmin`が`nil`のユーザーを受け取ることはありません。`auth.GuestAbility`には、最初に`nil`をチェックする専用のラッパが必要です。

管理者が、投稿の完全削除のようないくつかのアクションを除いてすべてを実行できる場合は、それらのアビリティに`orAdmin`を付けません。

```go
func ForceDeletePost(post *models.Post) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID)
	}
}
```

<a name="abilities-that-query-the-database"></a>
### データベースにクエリするアビリティ

すべてのアビリティがリクエストの`context.Context`を受け取るので、ポリシーはコンストラクタのシグネチャを変えずに、データベースにクエリしたり、時計を読んだり、アプリケーションのサービスを呼び出したりできます。たとえば、このポリシーは、コメントがない間だけ投稿者に投稿の削除を許可します。

```go
package policies

import (
	"context"

	"go.laravel.com/auth"
	"go.laravel.com/model"

	"app/models"
)

func DeletePost(post *models.Post) auth.Ability[models.User] {
	return func(ctx context.Context, user *models.User) error {
		if user.ID != post.UserID {
			return auth.Deny("You do not own this post.")
		}

		commented, err := model.Query[models.Comment]().WhereEq("post_id", post.ID).Exists(ctx)
		if err != nil {
			return err
		}

		if commented {
			return auth.Deny("You can't delete a post with comments.")
		}

		return nil
	}
}
```

呼び出し元は他のポリシーと同じように`auth.Authorize(r, policies.DeletePost(&post))`でチェックします。アビリティが拒否ではないエラー（データベースクエリの失敗など）を返した場合、Laravelはそれを認可の拒否として扱わず、`500`サーバエラーでリクエストを失敗させます。

<a name="checking-abilities"></a>
## アビリティのチェック

ポリシーを書いたら、ハンドラで`auth.Authorize`または`auth.Can`を使ってそのアビリティをチェックし、リクエストとポリシー関数が返すアビリティを渡します。

この例では、ハンドラが[`model.FromRoute`](models.md#finding-a-model-from-a-route)で投稿を見つけます。投稿を更新できるユーザーだけが編集ページを閲覧し、投稿のページはフロントエンドに**Delete**ボタンを表示するかどうかを伝えます。

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

func Edit(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.Authorize(r, policies.UpdatePost(&post)); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Edit", inertia.Props{"post": post})
}

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	canDelete, err := auth.Can(r, policies.DeletePost(&post))
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post, "canDelete": canDelete})
}
```

`auth.Authorize`はユーザーがアクションを実行できるときに`nil`を、それ以外は拒否を返すので、そのエラーを`web.Fail`に渡すと[拒否のステータスとメッセージ](#denying-with-a-message)で応答します。`auth.Can`は`bool`を返すので自分で分岐でき、予期しない失敗（クエリの失敗など）に対してのみエラーを返し、拒否に対してエラーを返すことはありません。

`CreatePost`のようにレコードを取らないアビリティでは、ポリシー関数を引数なしで呼び出します。

```go
func Create(r *web.Request) *web.Response {
	if err := auth.Authorize(r, policies.CreatePost()); err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Create")
}
```

どちらの関数も、[`auth.User`](authentication.md#retrieving-the-logged-in-user)と同様にコンテキストからユーザーを読み取るので、ゲストが訪問できるルートでも同じように動作します。ゲストは、アビリティが[`GuestAbility`](#guests)でない限り、`auth.Authorize`から`403`を、`auth.Can`から`false`を受け取ります。ハンドラが呼ぶ関数も、受け取った`ctx`でアビリティをチェックできます：`auth.Authorize(ctx, policies.UpdatePost(&post))`。

<a name="passing-more-arguments"></a>
### 追加の引数を渡す

ポリシー関数は判定に必要なだけレコードを受け取れます。たとえば、投稿者がカテゴリがロックされていない場合に限り、投稿をその`Category`に移動できるとします。

```go
func MovePost(post *models.Post, category *models.Category) auth.Ability[models.User] {
	return func(_ context.Context, user *models.User) error {
		return auth.Allow(user.ID == post.UserID && !category.Locked)
	}
}
```

アビリティをチェックするときは、関数の引数の順序でレコードを渡します。

```go
if err := auth.Authorize(r, policies.MovePost(&post, &category)); err != nil {
	return web.Fail(err)
}
```

<a name="authorizing-a-form"></a>
### フォームの認可

[フォーム型](validation.md#authorizing-the-request)は受信リクエスト自体を認可できるので、そのフォームを検証するすべてのハンドラが同じアビリティをチェックし、`auth.Authorize`を呼び出す必要がありません。フォーム型に`Authorize`メソッドを与えます。アビリティが`/posts/{post}`ルートの投稿のようにモデルを必要とする場合は、ルートからモデルを見つけ、`auth.Authorize`の結果を返します。

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
	"app/policies"
)

type UpdatePost struct {
	Title string `json:"title"`
}

func (UpdatePost) Authorize(r *web.Request) error {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return err
	}

	return auth.Authorize(r, policies.UpdatePost(&post))
}

func (f *UpdatePost) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Title, rule.Required, rule.Max(255)))
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdatePost]()
	if err != nil {
		return web.Fail(err)
	}

	// 投稿を更新できるユーザーだけが、有効なform.Titleを伴ってここに到達する

	return web.Redirect("/posts/" + r.PathValue("post"))
}
```

`r.Validate`は入力を検証する前に、現在のユーザーに対して`Authorize`を呼び出します。投稿を更新できないユーザーは、検証エラーではなく拒否のレスポンスを受け取ります。

<a name="checking-types-other-than-users"></a>
### ユーザー以外の型をチェックする

アビリティは、ユーザー以外の型（たとえば、プランがプロジェクト数を制限しているチームなど）に対して判定できます。アビリティではユーザーの代わりにその型を使います。

```go
func CreateProject() auth.Ability[models.Team] {
	return func(_ context.Context, team *models.Team) error {
		return auth.Allow(team.ProjectsCount < team.ProjectLimit)
	}
}
```

`auth.Authorize`と`auth.Can`はログイン済みユーザーしかチェックしないので、チームをチェックするには`auth.AuthorizeFor`に渡します。これはアビリティの拒否を返し、`403`とそのメッセージで応答し、`nil`の対象をゲストとして扱います。`/teams/{team}/projects`ルートのハンドラは次のとおりです。

```go
func Store(r *web.Request) *web.Response {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := auth.AuthorizeFor(r, &team, policies.CreateProject()); err != nil {
		return web.Fail(err)
	}

	// …
}
```

`bool`を取得したい場合は`auth.Allows(r, &team, policies.CreateProject())`を呼び出します。どちらも、チームの各メンバーのような、ログイン済み以外のユーザーもチェックできます。

ハンドラの外のコードも、引数として受け取るユーザーを`auth.AuthorizeFor`でチェックできます。そうすれば、そのチェックはハンドラだけでなくジョブやコマンドでも動作します。

```go
func Publish(ctx context.Context, author *models.User, post *models.Post) error {
	if err := auth.AuthorizeFor(ctx, author, policies.UpdatePost(post)); err != nil {
		return err
	}

	return model.Update(ctx, post, db.Values{"published_at": date.Now(ctx)})
}
```

<a name="sharing-abilities-with-the-frontend"></a>
## フロントエンドとアビリティを共有する

ページはユーザーが何をできるかを知る必要があることが多く、編集できない人から**Edit**ボタンを隠すために使います。サーバ側でアビリティをチェックし、その結果をビューやInertiaページに渡します。

<a name="sharing-abilities-in-views"></a>
### ビューでの共有

サーバレンダリングの[ビュー](views.md)では、ボタンの場所でアビリティを`can`関数に渡します。`cannot`はその逆の動作をします。ビューは渡した関数しか呼べないので、テンプレートガイドの[ユーザーとアビリティ](templates.md#users-and-abilities)のセクションに示されているように、ポリシー関数を`bootstrap/app.go`の`ViewFuncs`に追加します。その後、テンプレートでアビリティに基づいて分岐します。

```html
{{if can (updatePost .Post)}}
    <a href="{{route "posts.edit" "post" .Post.ID}}">Edit</a>
{{end}}
```

<a name="sharing-abilities-with-inertia"></a>
### Inertiaでの共有

ユーザーが使えるボタンだけを表示するには、各アビリティの`Allowed`メソッドを[レイジーなInertiaプロパティ](inertia.md#lazy-deferred-and-other-props)として渡します。Inertiaはページがそのプロパティを要求したときだけメソッドを呼ぶので、`post`の部分リロードは両方のチェックをスキップします。

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{
		"post":       post,
		"can.update": policies.UpdatePost(&post).Allowed,
		"can.delete": policies.DeletePost(&post).Allowed,
	})
}
```

すべてのページが必要とするアビリティ（ユーザーが投稿を作成できるかどうかなど）は、`bootstrap/app.go`のInertiaミドルウェアの[`share`](inertia.md#shared-data)関数から返します。ドット付きのキーは、`auth.user`の隣の共有`auth`プロパティに追加されます。

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":                         config.From(r).App.Name,
		"auth.user":                    models.CurrentUser(r),
		"auth.permissions.post.create": policies.CreatePost().Allowed,
	}, nil
}
```

隠されたボタンはエンドポイントを保護しないので、そのアクションのハンドラは依然として`auth.Authorize`を呼び出す必要があります。

<a name="testing"></a>
## テスト

ハンドラの認可をテストするには、[`ActingAs`](authentication.md#testing)で別のユーザーとしてリクエストを送信し、各レスポンスをチェックします。このテストは[ポリシーのレスポンス](#denying-with-a-message)にある`UpdatePost`アビリティを期待します。

```go
package feature_test

import (
	"strconv"
	"testing"

	"go.laravel.com/model"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestOnlyTheAuthorMayUpdateAPost(t *testing.T) {
	client := tests.New(t)
	author := client.Create(factories.User)
	other := client.Create(factories.User)

	post := models.Post{UserID: author.ID, Title: "Hello", Published: true}
	if err := model.Create(client.Context(), &post); err != nil {
		t.Fatal(err)
	}

	path := "/posts/" + strconv.FormatInt(post.ID, 10)

	client.ActingAs(&other).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertForbidden().
		AssertJSONPath("message", "You do not own this post.")

	client.ActingAs(&author).PutJSON(path, map[string]string{"title": "Goodbye"}).
		AssertRedirect(path)
}
```

アビリティは通常の関数なので、単体テストでテスト内に構築したレコードを使って直接呼び出すこともできます（`policies.UpdatePost(&post)(t.Context(), &user)`）。`orAdmin`のようなラッパも直接呼び出しで実行されます。
