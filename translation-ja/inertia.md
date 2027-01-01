# Inertia

- [イントロダクション](#introduction)
- [Inertiaミドルウェア](#the-inertia-middleware)
- [ルートビュー](#the-root-view)
    - [別のルートビューを使用する](#using-another-root-view)
- [ページのレンダ](#rendering-pages)
    - [プロパティ](#props)
    - [遅延プロパティ](#deferred-props)
    - [表示時にロード](#load-when-visible)
    - [レイジーおよびその他のプロパティ](#lazy-deferred-and-other-props)
- [共有データ](#shared-data)
- [リンクとプリフェッチ](#links-and-prefetching)
    - [プリフェッチ](#prefetching)
- [フォーム](#forms)
    - [バリデーションエラー](#validation-errors)
    - [フラッシュデータ](#flash-data)
    - [リダイレクト](#redirects)
- [ポーリング](#polling)
- [ライブプロパティ](#live-props)
    - [クライアントの設定](#set-up-the-client)
    - [1つのチャネルでリッスンする](#listen-on-one-channel)
    - [更新のスロットリング](#throttle-refreshes)
    - [新しい値をブロードキャストする](#broadcast-new-values)
- [エラーページ](#error-pages)
    - [エラーをページとしてレンダする](#rendering-an-error-as-a-page)
    - [期限切れページ](#expired-pages)
- [履歴の暗号化](#history-encryption)
- [アセットバージョニング](#asset-versioning)
- [サーバサイドレンダリング](#server-side-rendering)
- [DevToolsでリクエストを検査する](#inspecting-requests-with-devtools)
- [ページのテスト](#testing-pages)
    - [アサーションのスコープ](#scoping-assertions)
    - [部分リロードのテスト](#testing-partial-reloads)

<a name="introduction"></a>
## イントロダクション

シングルページアプリケーションを構築するには、通常、サーバ上のJSON APIと、ルーティングとデータ取得を管理するフロントエンドクライアントという2つの別々のアプリケーションを維持する必要があります。[Inertia](https://laravel.com/inertia)を使えば、そのAPIを省略できます。サーバでレンダする[ビュー](views.md)と同じようにルートとハンドラを定義し、各ハンドラが必要とするプロパティを指定してReact、Vue、またはSvelteのページコンポーネントをレンダします。

たとえば、`handlers/posts/posts.go`のハンドラは投稿を読み込み、`Posts/Show`コンポーネントに渡します。

```go
package posts

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Posts/Show", inertia.Props{"post": post})
}
```

`resources/js/pages/Posts/Show.tsx`のReactコンポーネントは`post`をプロパティとして直接受け取ります。

```tsx
type Post = {
    id: number;
    title: string;
    body: string;
};

export default function Show({ post }: { post: Post }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>
        </article>
    );
}
```

InertiaのサポートはLaravelに組み込まれており、`inertia`パッケージに含まれています。[新規アプリケーション](installation.md)はReact、TypeScript、Tailwind、[Vite](vite.md)を設定済みで提供され、Inertiaミドルウェアも追加されているので、すぐに[ページのレンダ](#rendering-pages)を始められます。

> [!NOTE]
> このガイドでは、InertiaとLaravelの統合および最も一般的な機能について説明します。永続レイアウト、手作業のビジット、スクロール管理、VueやSvelteのアダプタといったクライアントサイドの機能の詳細については、[Inertiaドキュメント](https://laravel.com/inertia/docs)を参照してください。

<a name="the-inertia-middleware"></a>
## Inertiaミドルウェア

Inertiaは`inertia.Middleware`のフィールドで設定します。新規アプリケーションは`bootstrap/app.go`でこれを[認証](authentication.md)ミドルウェアの後に`web`[ミドルウェアグループ](middleware.md)へ追加します。すべてのフィールドは省略可能なので、必要なものだけを設定します。デフォルトでは、新規アプリケーションはアプリケーション名とセッションの`status`値をすべてのページと共有し、`Error`ページコンポーネントを使ってエラーをレンダします。

```go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/auth"
	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
	"app/resources"
)

func Options() laravel.Options {
	return laravel.Options{
		// …
		Views: resources.Views,
		Middleware: func(m *laravel.Middleware, cfg *config.Config) {
			m.Web.Append(auth.Session[models.User]{})
			m.Web.Append(inertia.Middleware{
				Share:     share,
				ErrorPage: "Error",
			})
		},
	}
}

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":   config.From(r).App.Name,
		"status": r.Session().Get("status"),
	}, nil
}
```

`inertia.Middleware`のその他のフィールドは、[ルートビュー](#using-another-root-view)と[アセットバージョン](#asset-versioning)をカスタマイズし、すべてのページで[履歴の暗号化](#history-encryption)を有効にします。`AllErrors`はフィールドの[すべてのバリデーションメッセージ](#validation-errors)を最初の1件だけでなく送信します。`createInertiaApp`の呼び出しでページを`app`以外の要素にマウントする場合は、`RootID`に同じ`id`を設定してください。

Inertiaは`inertia.Middleware`を実行するルートでのみ動作します。`web`グループ外のルート（たとえば`routes/api.go`のルート）で`inertia.Render`を呼び出すと、サーバエラーが返されます。

<a name="the-root-view"></a>
## ルートビュー

アプリケーションへのユーザーの初回訪問には、ルートビューと呼ばれる完全なHTMLドキュメントが返され、これがフロントエンドをブートストラップしてページをマウントします。2回目以降の訪問では、次のページのJSONデータのみを取得します。デフォルトでは、ルートビューは`resources/views/app.html`です。

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{viteReactRefresh}}
        {{vite "resources/js/app.tsx" (print "resources/js/pages/" .Component ".tsx")}}
        {{.Head}}
    </head>
    <body>
        {{.Body}}
    </body>
</html>
```

ルートビューのデータは`inertia.Root`で、次のフィールドを保持します。

| ルートビュー内 | レンダする内容 |
| --- | --- |
| `{{.Body}}` | Inertiaがページをマウントするルート要素。 |
| `{{.Head}}` | ページの[ヘッドメタデータ](head.md#in-inertia-pages)に続く、[サーバサイドレンダリング](#server-side-rendering)が返すその他のヘッドタグ。 |
| `{{.Component}}` | ページコンポーネントの名前（たとえば`Users/Show`）。 |
| `{{.Props}}`, `{{.URL}}`, `{{.Version}}` | ページのプロパティ、URL、[アセットバージョン](#asset-versioning)。 |
| `{{.Data}}` | ハンドラが`inertia.ViewData`で渡したデータ（後述）。 |

ルートビューは標準の[ビュー](views.md)なので、[Laravelのヘルパ](templates.md#laravels-helpers)（`vite`など）を呼び出したり、レイアウトを使用したりできます。ダークテーマ用に`<html>`要素へクラスを付ける場合のように、ページコンポーネントには必要ない値をルートビューだけに渡したいことがあります。Inertiaプロパティとして送信せずに、単一のレスポンスのルートビューにだけデータを渡すには、レンダの前に`inertia.ViewData`を呼び出します。

```go
func Dashboard(r *web.Request) *web.Response {
	inertia.ViewData(r, "theme", "dark")

	return inertia.Render("Dashboard")
}
```

ルートビューは`<html lang="en" class="{{.Data.theme}}">`のようにして`.Data`から値を読み取ります。InertiaビジットはルートビューなしでページをJSONとして受け取るため、`.Data`が使われるのは完全なページロードのときだけです。

[デバッグモード](errors.md#debug-mode)外では、Laravelは起動時にViteビルドを一度読み込むので、フロントエンドアセットを再ビルドした後はアプリケーションを再起動してください。

<a name="using-another-root-view"></a>
### 別のルートビューを使用する

別のテンプレートをルートビューとしてレンダするには、`inertia.Middleware`の`RootView`フィールドにビューの名前を設定します。

```go
m.Web.Append(inertia.Middleware{
	RootView:  "layouts.inertia",
	Share:     share,
	ErrorPage: "Error",
})
```

<a name="rendering-pages"></a>
## ページのレンダ

ハンドラからInertiaページをレンダするには、ページコンポーネントの名前とそのプロパティを指定して`inertia.Render`を返します。

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Users/Show", inertia.Props{"user": user})
}
```

ページコンポーネントは`resources/js/pages`に置かれるため、`Users/Show`は`resources/js/pages/Users/Show.tsx`をレンダします。

ページが[共有データ](#shared-data)以外のプロパティを必要としない場合は、プロパティ引数を省略できます。

```go
return inertia.Render("Dashboard")
```

プロパティをコンパイル時に型チェックしたいページでは、`json`タグと`Component() string`メソッドを持つ構造体（`inertia.Page`を満たす）を定義し、`inertia.RenderPage`を返します。構造体のフィールドには、プレーンな値または[`inertia.Defer`](#deferred-props)、[`inertia.Lazy`](#lazy-deferred-and-other-props)、[`inertia.Optional`](#load-when-visible)のような`*inertia.Prop`ラッパーを入れられます。

```go
type ShowUserPage struct {
	User     models.User   `json:"user"`
	CanEdit  bool          `json:"canEdit"`
	Posts    *inertia.Prop `json:"posts"`
	Activity *inertia.Prop `json:"activity"`
}

func (ShowUserPage) Component() string { return "Users/Show" }

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		Latest()

	activity := model.Query[models.Activity]().
		WhereEq("user_id", user.ID).
		Latest()

	return inertia.RenderPage(ShowUserPage{
		User:     user,
		CanEdit:  true,
		Posts:    inertia.Defer(posts.Get),
		Activity: inertia.Lazy(activity.Get),
	})
}
```

ページがハンドラのロジックをまったく必要としない場合は、`routes/web.go`で[`route.Inertia`](routing.md#view-and-inertia-routes)にURIとコンポーネント名を渡して直接登録します。

```go
route.Inertia("/about", "About")
```

<a name="props"></a>
### プロパティ

`inertia.Props`は各プロパティの名前から値へのマップで、値にはモデルを含め、JSONにエンコードできるものなら何でも指定できます。ネストしたプロパティを設定するにはキーをドットで書き、`"auth.permissions"`は`auth`の中の`permissions`になります。

```go
return inertia.Render("Users/Show", inertia.Props{
	"user":             user,
	"canEdit":          true,
	"auth.permissions": []string{"users.edit"},
})
```

キーは書いたとおりの大文字小文字を保持し、コンポーネントが読み取る名前になるので、フロントエンドが期待する形式（通常はキャメルケース）でプロパティを命名してください。

プロパティを条件付きでのみ含めるには、レンダの前に`if`でマップへ追加します。

```go
props := inertia.Props{"user": user}
if user.EmailVerifiedAt == nil {
	props["verificationNotice"] = "Please verify your email address."
}

return inertia.Render("Users/Show", props)
```

追加しなかったプロパティは`null`として送信されず完全に省略されます。これは、ページが`null`として受け取るnilポインタとは異なります。

すべてのプロパティはブラウザに送信され、ページを検査する誰からも見えます。ページが必要とするものだけを送り、構造体の非公開フィールドは`json:"-"`でJSONから除外してください。新規アプリケーションの`User`モデルは、パスワードとリメンバートークンに対してそうしています。

JavaScriptが整数を正確に扱えるのは`9007199254740991`までなので、ブラウザはそれより大きい整数（別のシステムからの64ビットIDなど）を丸めてしまい、そこから組み立てたリンクは誤ったレコードを指すことになります。プロパティにそのような整数が含まれる場合は、`inertia.Middleware`で`PreserveBigIntegers: true`を設定するか、単一ページのハンドラで`inertia.PreserveBigIntegers(r)`を呼び出してください。`PreserveBigIntegers`がグローバルに有効な場合は、`inertia.PreserveBigIntegers(r, false)`を呼び出して特定のページだけ無効にできます。するとInertiaのクライアントは各整数を[`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)として受け取るので、コンポーネントではプロパティを`bigint`として型付けします。

<a name="deferred-props"></a>
### 遅延プロパティ

ページに、初回のページレンダを遅らせるべきでないコストの高いデータ（たとえばユーザーの投稿やダッシュボードの分析）が含まれる場合は、それを`inertia.Defer`でラップします。Inertiaは最初のレスポンスからそのプロパティを省き、ページのマウント直後にバックグラウンドリクエストで自動的に取得します。

```go
package users

import (
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Show(r *web.Request) *web.Response {
	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	posts := model.Query[models.Post]().WhereEq("user_id", user.ID).Latest()

	return inertia.Render("Users/Show", inertia.Props{
		"user":  user,
		"posts": inertia.Defer(posts.Get),
	})
}
```

プロパティ関数は`context.Context`を受け取り、値とエラーを返すので、クエリの`Get`メソッドをそのまま渡せます。その他の処理では関数リテラルを渡します：`inertia.Defer(func(ctx context.Context) (int, error) { ... })`。Laravelはハンドラが返った後、ページがレンダされるときにプロパティ関数を実行し、リクエストのコンテキストを渡します。

フロントエンドでは、遅延コンテンツをInertiaの`<Deferred>`コンポーネントでラップし、プロパティのロード中に表示する`fallback`要素を渡します。

```tsx
import { Deferred } from '@inertiajs/react';

type User = { id: number; name: string };
type Post = { id: number; title: string };

export default function Show({ user, posts }: { user: User; posts?: Post[] }) {
    return (
        <div>
            <h1>{user.name}</h1>

            <Deferred data="posts" fallback={<div>Loading posts...</div>}>
                <ul>
                    {posts?.map((post) => (
                        <li key={post.id}>{post.title}</li>
                    ))}
                </ul>
            </Deferred>
        </div>
    );
}
```

デフォルトでは、ページ上のすべての遅延プロパティは1つの後続リクエストでまとめて取得されます。より遅いプロパティを別の並列リクエストで取得するには、`inertia.Defer`の第2引数にグループ名を渡します。プロパティ関数がエラーを返すと、ハンドラがそのエラーを`web.Fail`に渡した場合と同じようにページは失敗します。`.Rescue()`をチェーンすると、失敗したプロパティは報告されたうえで除外され、同じリクエストの他のプロパティは引き続きロードされます。

```go
"posts": inertia.Defer(posts.Get, "posts").Rescue(),
```

<a name="load-when-visible"></a>
### 表示時にロード

ページの下方にあるセクション（コメントや関連項目など）が、ユーザーが実際にスクロールするまでロードされる必要がないことがあります。サーバ側の`inertia.Optional`とフロントエンドのInertiaの`<WhenVisible>`コンポーネントを組み合わせます。

```go
func Show(r *web.Request) *web.Response {
	post, err := model.FromRoute[models.Post](r)
	if err != nil {
		return web.Fail(err)
	}

	comments := model.Query[models.Comment]().WhereEq("post_id", post.ID)

	return inertia.Render("Posts/Show", inertia.Props{
		"post":     post,
		"comments": inertia.Optional(comments.Get),
	})
}
```

フロントエンドでは、`<WhenVisible>`が`IntersectionObserver`で要素を監視し、ビューポートに入ると`comments`プロパティを部分リロードで要求します。

```tsx
import { WhenVisible } from '@inertiajs/react';

export default function Show({ post, comments }: { post: Post; comments?: Comment[] }) {
    return (
        <article>
            <h1>{post.title}</h1>
            <p>{post.body}</p>

            <WhenVisible data="comments" fallback={<div>Loading comments...</div>}>
                <ul>
                    {comments?.map((comment) => (
                        <li key={comment.id}>{comment.body}</li>
                    ))}
                </ul>
            </WhenVisible>
        </article>
    );
}
```

ユーザーが要素までスクロールしきる前にデータのロードを開始するよう、ピクセル単位の`buffer`プロパティ（`buffer={500}`）を渡せます。

<a name="lazy-deferred-and-other-props"></a>
### レイジーおよびその他のプロパティ

遅延プロパティに加えて、Inertiaは各プロパティがいつ評価されるか、部分リロード時にクライアントがそれをどう更新するかを制御するプロパティ型を提供します（たとえば、ユーザーがフィルタを変更したときの`router.reload({ only: ['posts'] })`）。

| プロパティ | 挙動 |
| --- | --- |
| `inertia.Lazy(fn)` | レスポンスにそのプロパティが含まれるときだけ評価されます。`inertia.Props`内のプレーンな関数もレイジーです。 |
| `inertia.Optional(fn)` | 部分リロードが明示的に要求したときだけ送信されます。 |
| `inertia.Always(value)` | 要求されていない部分リロードも含め、すべてのレスポンスに含まれます。 |
| `inertia.Merge(value)` | クライアント上で既存のプロパティ値に追加されます（「もっと見る」リストなど）。`.Prepend()`で新しい項目を先頭に、`.MatchOn("id")`でページがすでに持つ項目を置き換え、[ペジネータ](pagination.md)内のリストだけをマージするには`.AppendAt("data")`をチェーンします。`inertia.DeepMerge(value)`はすべての深さでマージします。 |
| `inertia.Once(value)` | 一度だけ解決され、クライアントでキャッシュされます。`.For(24 * time.Hour)`で期間経過後に期限切れに、`.Until(t)`で`time.Time`の時点で期限切れに、`.Fresh(condition)`で条件が真のときに強制的に更新します。 |
| `inertia.Scroll(fn)` | Inertiaの`<InfiniteScroll>`コンポーネント用に[ペジネータ](pagination.md#infinite-scroll)をラップします。 |

これらはメソッド呼び出しで組み合わせられるので、`inertia.Defer(fn).Merge()`はマージする遅延プロパティになります。

<a name="shared-data"></a>
## 共有データ

ログインユーザーをナビゲーションバーに表示する場合のように、すべてのページに属するデータがあります。ハンドラごとに渡す代わりに、`inertia.Middleware`の`Share`関数から返せば、すべてのページが自身のプロパティと並んでそれを受け取ります。`Share`はプロパティと一緒にエラーも返すので、データベースをクエリできますし、そこから返されたエラーはハンドラからのエラーと同じようにリクエストを失敗させます。ページ自身のプロパティは同じ名前の共有プロパティを置き換えます。すべてのInertiaレスポンスが運ぶので、共有データは軽く保ってください。

ログインユーザーをすべてのページと共有するには、[`bootstrap/app.go`](#the-inertia-middleware)の`share`関数に[`models.CurrentUser`](authentication.md#retrieving-the-logged-in-user)で`"auth.user"`を追加します。ゲストの場合はページが`null`を受け取ります。

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
	}, nil
}
```

`Share`はハンドラの前にすべてのリクエストで実行されます。共有プロパティの計算コストが高い場合や、ハンドラによって変更される可能性がある場合（セッションに保存したショッピングカートの件数など）は、[`inertia.Lazy`](#lazy-deferred-and-other-props)でラップして、ハンドラが返った後にページがレンダされるときにInertiaが評価するようにします。

```go
package bootstrap

import (
	"context"

	"go.laravel.com/config"
	"go.laravel.com/inertia"
	"go.laravel.com/web"

	"app/models"
)

func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": models.CurrentUser(r),
		"cartCount": inertia.Lazy(func(context.Context) (int, error) {
			cart, _ := r.Session().Value[[]string]("cart")

			return len(cart), nil
		}),
	}, nil
}
```

`Share`はハンドラが実行される前に認証済みユーザーを読み取るので、ユーザーをログインまたはログアウトさせた後は必ずリダイレクトして、次のページが更新されたユーザーを受け取るようにしてください。

特定のルートグループにだけ属するプロパティがあります。`/teams/{team}`配下のルートでのアクティブなチームがその例です。`bootstrap/app.go`内でルートを判定する代わりに、そのグループのミドルウェアまたはハンドラから`inertia.Share`を呼び出します。

```go
func ShareTeam(r *web.Request, next web.Next) *web.Response {
	team, err := model.FromRoute[models.Team](r)
	if err != nil {
		return web.Fail(err)
	}

	inertia.Share(r, "team", team)

	return next(r)
}
```

`inertia.Share`で共有したプロパティは`Middleware.Share`と同じ規則に従います。ページ自身のプロパティは同じ名前の共有プロパティを置き換え、`"auth.can"`のようなドット付きのキーは共有オブジェクトへマージされます。

<a name="links-and-prefetching"></a>
## リンクとプリフェッチ

完全なブラウザリロードを引き起こさずにページ間を移動するには、標準の`<a>`タグの代わりにInertiaの`<Link>`コンポーネントを使います。

```tsx
import { Link } from '@inertiajs/react';

export default function Navigation() {
    return (
        <nav>
            <Link href="/dashboard">Dashboard</Link>
            <Link href="/posts">Posts</Link>
            <Link href="/logout" method="post" as="button">
                Log out
            </Link>
        </nav>
    );
}
```

リンクが`GET`以外のメソッド（`POST`や`DELETE`）を使う場合は、`as="button"`を渡して、Inertiaがアンカータグではなく`<button>`要素をレンダするようにします。

<a name="prefetching"></a>
### プリフェッチ

ナビゲーションを即時に感じさせるには、任意の`<Link>`に`prefetch`プロパティを追加します。デフォルトでは、ユーザーがリンクに75ミリ秒以上ホバーすると、Inertiaは移動先ページのデータをプリフェッチし、そのレスポンスを短時間キャッシュして、リンクをクリックするとすぐにレンダされるようにします。

```tsx
import { Link } from '@inertiajs/react';

<Link href="/dashboard" prefetch>
    Dashboard
</Link>
```

ホバーを待たず、リンクがマウントされるとすぐにページをプリフェッチするには、`prefetch="mount"`を渡します。`cacheFor`でプリフェッチしたレスポンスのキャッシュ時間もカスタマイズできます。

```tsx
<Link href="/dashboard" prefetch="mount" cacheFor="1m">
    Dashboard
</Link>
```

ユーザーはリンクをクリックせずにホバーだけすることがあるため、ハンドラで[`r.IsPrefetch()`](requests.md#content-negotiation)を確認して、ページビューカウンタの加算のような副作用をスキップできます。

```go
if !r.IsPrefetch() {
	// ビューをカウントする
}
```

<a name="forms"></a>
## フォーム

Inertiaの`<Form>`コンポーネントと`useForm`フックは、完全なブラウザリロードを引き起こさずに、標準のHTTPリクエストをLaravelのハンドラへ送信します。ハンドラが入力をバリデーションし、データを保存してリダイレクトを返すと、Inertiaがページを更新するかバリデーションエラーを表示します。

ほとんどのフォームでは、Inertiaの`<Form>`コンポーネントは標準のHTML`<form>`のように動作しつつ、`errors`、`processing`などの状態をレンダプロパティを通じて公開します。

```tsx
import { Form } from '@inertiajs/react';

export default function CreatePost() {
    return (
        <Form action="/posts" method="post">
            {({ errors, processing }) => (
                <>
                    <div>
                        <input type="text" name="title" placeholder="Title" />
                        {errors.title && <p>{errors.title}</p>}
                    </div>

                    <div>
                        <textarea name="body" placeholder="Write your post..." />
                        {errors.body && <p>{errors.body}</p>}
                    </div>

                    <button type="submit" disabled={processing}>
                        {processing ? "Publishing..." : "Publish"}
                    </button>
                </>
            )}
        </Form>
    );
}
```

フォームの状態をプログラムで制御する必要がある場合（たとえば、フィールドを動的に変更したり、送信後に値をリセットしたりする場合）は、代わりに`useForm`フックを使います。

```tsx
import { useForm } from '@inertiajs/react';

export default function CreatePost() {
    const { data, setData, post, processing, errors } = useForm({
        title: "",
        body: "",
    });

    function submit(event: React.FormEvent) {
        event.preventDefault();
        post("/posts");
    }

    return (
        <form onSubmit={submit}>
            <div>
                <input
                    type="text"
                    value={data.title}
                    onChange={(event) => setData("title", event.target.value)}
                />
                {errors.title && <p>{errors.title}</p>}
            </div>

            <div>
                <textarea
                    value={data.body}
                    onChange={(event) => setData("body", event.target.value)}
                />
                {errors.body && <p>{errors.body}</p>}
            </div>

            <button type="submit" disabled={processing}>
                Publish
            </button>
        </form>
    );
}
```

サーバ側では、ハンドラが`r.Validate`で送信内容をバリデーションし、レコードを保存して、リダイレクトを返します。

```go
package posts

import (
	"go.laravel.com/auth"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type StorePost struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (StorePost) Authorize(r *web.Request) error {
	return auth.Authenticated(r)
}

func (f *StorePost) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(255)),
		rule.Field(&f.Body, rule.Required),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StorePost]()
	if err != nil {
		return web.Fail(err)
	}

	post := models.Post{UserID: models.CurrentUser(r).ID, Title: form.Title, Body: form.Body}
	if err := model.Create(r, &post); err != nil {
		return web.Fail(err)
	}

	return web.RedirectRoute("posts.show", &post)
}
```

バリデーションが失敗すると、Laravelは元へリダイレクトし、ページの`errors`に内容を設定するので、`<Form>`と`useForm`はユーザーの入力を保持したまま各フィールドのエラーをすぐに表示します。

> [!NOTE]
> ファイルアップロード、フィールドのリセット、ダーティ状態、その他のクライアントサイドのフォームオプションの詳細については、[Inertiaフォームドキュメント](https://laravel.com/inertia/docs/forms)を参照してください。

<a name="validation-errors"></a>
### バリデーションエラー

フォームの送信内容は[`r.Validate`](validation.md)でバリデーションし、そのエラーを`web.Fail`に渡します。バリデーションが失敗すると、Laravelは元へリダイレクトし、ページの`errors`プロパティに各フィールドの最初のメッセージ（`{"title": "The title field is required."}`）を設定するので、Inertiaのフォームヘルパが各フィールドのエラーを表示します。

フォームでフィールドの問題を一度にすべて表示する場合（新しいパスワードが破る各ルールなど）は、`inertia.Middleware`で`AllErrors: true`を設定します。すると各フィールドはメッセージのリストを持つので、ページでは`errors`を文字列のリストとして型付けします。

ハンドラがバリデーションルールでは捕捉されないエラー（すでに使われている名前など）を検出した場合は、フィールドとそのメッセージを指定して[`web.Invalid`](validation.md#adding-errors-after-validation)を返します。Laravelは元へリダイレクトして`errors`プロパティに設定します。

```go
return web.Invalid("name", "This name is already in use.")
```

<a name="flash-data"></a>
### フラッシュデータ

フォームを保存した後、次のページにトーストや確認バナーを表示したいことがよくあります。`inertia.Flash`を呼び出します。これは[セッションのフラッシュデータ](session.md#flash-data)と同じように動作しますが、値をプロパティではなくページの`flash`フィールドに届けるので、ユーザーがブラウザの戻るボタンで移動してもメッセージは再表示されません。

```go
func Store(r *web.Request) *web.Response {
	// ユーザーを作成する

	inertia.Flash(r, "toast", "User created!")

	return web.Back()
}
```

フラッシュする値は、JSONにエンコードできるものであれば何でもかまいません。直接レンダしているページへデータをフラッシュするには、`inertia.Render`の前に`inertia.Flash`を呼び出します。

```go
inertia.Flash(r, "toast", "Welcome back!")

return inertia.Render("Users/Index", inertia.Props{"users": users})
```

Reactのレイアウトでは、`usePage().flash`からフラッシュ値を読み取ります。Inertiaはデフォルトでフラッシュ値を`unknown`として型付けするため、レンダする前に`toast`が文字列であることを確認してください。

```tsx
import { usePage } from '@inertiajs/react';
import type { ReactNode } from 'react';

export default function Layout({ children }: { children: ReactNode }) {
    const { toast } = usePage().flash;

    return (
        <main>
            {typeof toast === 'string' && <div role="status">{toast}</div>}
            {children}
        </main>
    );
}
```

<a name="redirects"></a>
### リダイレクト

Inertiaのハンドラからは通常どおり[`web.Redirect`](responses.md#redirects)でリダイレクトします。`PUT`、`PATCH`、または`DELETE`リクエストの後では、`inertia.Middleware`が`302`リダイレクトを`303`に変換し、ブラウザが`GET`リクエストでリダイレクトを追うようにします。

Inertiaのビジットは他のドメインへのリダイレクトを追えないため、外部URL（Stripeのチェックアウトページなど）へリダイレクトする場合や、完全なページリロードを強制したい場合は`inertia.Location`を返します。

```go
func Billing(r *web.Request) *web.Response {
	return inertia.Location("https://billing.stripe.com/p/session/test_123")
}
```

<a name="polling"></a>
## ポーリング

WebSocketを設定せずに一定間隔でページを最新の状態に保つ必要がある場合は、Inertiaの`usePoll`フックを使います。ポーリング間隔をミリ秒で渡すと、Inertiaはその間隔でページをリロードし、コンポーネントのアンマウント時にポーリングを停止します。

```tsx
import { usePoll } from '@inertiajs/react';

export default function Dashboard({ stats }: { stats: Stats }) {
    usePoll(5000);

    return <div>Active users: {stats.activeUsers}</div>;
}
```

各ポーリングで特定のプロパティだけを更新するには、部分リロードのオプションを第2引数として渡します。`start`と`stop`を分割代入して、ポーリングを手作業で制御することもできます。

```tsx
import { usePoll } from '@inertiajs/react';

export default function Notifications({ notifications }: { notifications: Notification[] }) {
    const { start, stop } = usePoll(
        5000,
        { only: ["notifications"] },
        { autoStart: false },
    );

    return (
        <div>
            <button onClick={start}>Start polling</button>
            <button onClick={stop}>Stop polling</button>
        </div>
    );
}
```

<a name="live-props"></a>
## ライブプロパティ

注文のステータスや未読通知数など、ユーザーが閲覧している間に変化する値を表示するページがあります。ライブプロパティは、ページが一致する[ブロードキャストイベント](broadcasting.md)を受け取るたびに更新されます。デフォルトでは、Inertiaのクライアントがそのプロパティの部分リロードをトリガーし、ハンドラから最新の値を受け取ります。

プロパティをライブにするには、その`Live`メソッドにイベントを渡します。プロパティは、イベントの`BroadcastOn`が返すすべてのチャンネルでリッスンします。

```go
package orders

import (
	"context"
	"fmt"

	"go.laravel.com/broadcast"
	"go.laravel.com/inertia"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

type OrderUpdated struct {
	OrderID int64 `json:"order_id"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func Show(r *web.Request) *web.Response {
	id, err := r.PathInt("order")
	if err != nil {
		return web.Fail(err)
	}

	return inertia.Render("Orders/Show", inertia.Props{
		"order": inertia.Lazy(func(ctx context.Context) (models.Order, error) {
			return model.Find[models.Order](ctx, id)
		}).Live(OrderUpdated{OrderID: id}),
	})
}
```

アプリケーションでは、`OrderUpdated`は他のイベントと一緒に`events`パッケージに置かれます。このページの後半の例はそれを前提としています。`Live`はイベントのチャンネルと名前だけを読み取り、そのイベントをブロードキャストすることはありません。複数のイベントに応じてプロパティを更新するには、各イベントを`Live`に渡します。ライブプロパティは`Defer`、`Optional`、`Once`、`Always`にもできますし、`inertia.Live(value, event)`でプレーンな値をライブにできますが、マージするプロパティはライブにできません。

<a name="set-up-the-client"></a>
### クライアントの設定

ライブプロパティには、Inertiaのフロントエンドクライアント`3.11`以降と、`createInertiaApp`の`live`オプションに渡すトランスポートが必要です。アプリケーションがそれより古いクライアントを使っている場合は、先に更新してください。

```shell
npm install @inertiajs/react@^3.11.0 @inertiajs/vite@^3.11.0
```

ReactでReverbを使う場合は、[Echoをインストールして設定](broadcasting.md#installing-echo)し、`resources/js/app.tsx`で`echo()`トランスポートを渡します。

```js
import { createInertiaApp } from '@inertiajs/react';
import { echo } from '@inertiajs/react/echo';
import { configureEcho } from '@laravel/echo-react';

configureEcho({
    broadcaster: 'reverb',
    namespace: false,
});

createInertiaApp({
    live: echo(),
    // …
});
```

Inertiaはユーザーがページ間を移動するときに購読と購読解除を行います。プライベートチャンネルとプレゼンスチャンネルにはチャンネル認証が必要です。詳しくは、ブロードキャストガイドの[購読の認可](broadcasting.md#authorizing-subscriptions)の節を参照してください。

ライブプロパティをローカルでテストするには、[ブロードキャスト](broadcasting.md#configuration)がReverbを使うよう設定し、アプリケーションとキューワーカに加えて`laravel reverb:start`を実行します。ローカルサーバの実行について詳しくは、[WebSocketガイド](websockets.md)を参照してください。

<a name="listen-on-one-channel"></a>
### 1つのチャンネルでリッスンする

デフォルトでは、ライブプロパティはそのイベントがブロードキャストするすべてのチャンネルでリッスンします。`OrderUpdated`が`orders.42`と`orders`の両方でブロードキャストする場合、プロパティはどの注文が変わっても更新されてしまいます。特定の1つのチャンネルだけでリッスンするには、チャンネルとイベントを`LiveOn`に渡します。`LiveOn`はイベントの名前だけを読むので、イベントのゼロ値で十分です。

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}),
```

<a name="throttle-refreshes"></a>
### 更新のスロットリング

デフォルトでは、Inertiaのクライアントは各ライブプロパティを最大で1秒に1回更新します。特定のプロパティでその間隔を変えるには、期間を指定して`.Throttle(...)`をチェーンします。クライアントはその間隔の間に受け取ったイベントを1回の更新にまとめます。

```go
"orders": inertia.Defer(model.Query[models.Order]().Latest("id").Get).
	LiveOn(broadcast.Private("orders"), events.OrderUpdated{}).
	Throttle(5 * time.Second),
```

<a name="broadcast-new-values"></a>
### 新しい値をブロードキャストする

デフォルトでは、イベントをリッスンしている開いているすべてのタブが部分リロードのリクエストをサーバへ送り返すため、ダッシュボードを何千ものブラウザで同時に開いているとトラフィックが急増することがあります。代わりに更新されたプロパティ値をブロードキャストのペイロード内で直接プッシュするには、イベントに、プロパティ名をキーとする新しい値を返す`BroadcastProps`メソッドを追加します。

```go
type OrderUpdated struct {
	OrderID int64  `json:"order_id"`
	Status  string `json:"status"`
}

func (e OrderUpdated) BroadcastOn() []broadcast.Channel {
	return []broadcast.Channel{broadcast.Private(fmt.Sprintf("orders.%d", e.OrderID))}
}

func (e OrderUpdated) BroadcastProps() any {
	return map[string]any{"order": map[string]any{"id": e.OrderID, "status": e.Status}}
}
```

Inertiaのクライアントは、追加のHTTPリクエストを行わずにブラウザ内でそれらのプロパティを直接更新します。イベントが値を持たないリッスン中のプロパティは、通常どおり部分リロードで更新されます。イベントのペイロードについて詳しくは、ブロードキャストガイドの[カスタムブロードキャスト](broadcasting.md#custom-broadcasts)の節を参照してください。

InertiaのクライアントはすべてのリクエストでページのソケットIDを送信するので、[`broadcast.ToOthers`](broadcasting.md#dispatch-options)のコンテキストでイベントをブロードキャストすると、変更を引き起こしたタブの更新をスキップできます。

> [!WARNING]
> チャンネルのすべての購読者がまったく同じブロードキャストペイロードを受け取ります。すべての購読者が見ることを許可されているプロパティ値だけをブロードキャストし、ユーザーごとのデータは通常の部分リロードで更新してください。

<a name="error-pages"></a>
## エラーページ

エラーが発生したり訪問者が存在しないURLを要求したりしたとき、通常はエラーページをアプリケーションのレイアウトに合わせたいはずです。`inertia.Middleware`の`ErrorPage`フィールドにページコンポーネント名を指定すると、新規アプリケーションが[`bootstrap/app.go`](#the-inertia-middleware)で`ErrorPage: "Error"`としているように、そのInertiaコンポーネントでエラーをレンダします。

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
})
```

`resources/js/pages/Error.tsx`の`Error`コンポーネントは、共有プロパティと、表示するエラーの`status`および`message`を保持する`error`プロパティ（`{"status": 404, "message": "Not Found"}`）を受け取ります。メッセージはステータスの理由フレーズですが、`403`の場合は例外で、エラーのメッセージ（ポリシーによる拒否など）になります。JSONを期待するリクエストは引き続きJSONを受け取り、[デバッグモード](errors.md#debug-mode)でのサーバエラーは引き続きデバッグページを表示します。

`inertia.Middleware`を実行するルートでは、このコンポーネントがHTMLの[エラービュー](errors.md#error-pages)を置き換えます。一致しないURLはルートミドルウェアを実行しないため、新規アプリケーションは`routes/web.go`の最後に[フォールバックルート](routing.md#fallback-routes)を置いて、`404`ページもInertiaの`Error`コンポーネントでレンダされるようにします。

```go
route.Fallback(func(*web.Request) *web.Response {
	return web.Abort(http.StatusNotFound)
})
```

<a name="rendering-an-error-as-a-page"></a>
### エラーをページとしてレンダする

特定のエラータイプを専用のInertiaページでレンダしたい場合（請求情報を更新するリンク付きのカード拒否ページなど）は、そのエラータイプに、ページをレンダする[`Respond`メソッド](errors.md#errors-that-build-their-own-response)を実装します。Laravelは`Error`コンポーネントをレンダする代わりに、`Respond`が構築したレスポンスを送信します。

```go
type CardDeclined struct {
	Code string
}

func (e *CardDeclined) Error() string {
	return "Your card was declined."
}

func (e *CardDeclined) Respond(r *web.Request) *web.Response {
	return inertia.Render("Billing/CardDeclined", inertia.Props{"code": e.Code}).
		WithStatus(http.StatusPaymentRequired)
}
```

<a name="expired-pages"></a>
### 期限切れページ

[CSRF保護](csrf.md#how-laravel-protects-your-application)に失敗したリクエストは、`403`の`middleware.ErrCSRFTokenMismatch`エラーを受け取ります。HTTPS上のモダンブラウザはオリジン検証を通過しますが、平文HTTPや古いブラウザでは、フォームを開いている間にセッションが期限切れになったユーザーがトークン不一致に遭遇します。CSRF保護は`inertia.Middleware`より前に実行されるため、Laravelは組み込みの`403`ページをレンダし、Inertiaのクライアントがそれをフォームの上にモーダルで表示します。

よりスムーズな体験にするには、通知を添えてユーザーをフォームへリダイレクトして戻します。以下の`renderError`のような関数を書き、`bootstrap/app.go`の`Errors`オプションの[`Render`関数](errors.md#rendering-errors)に設定します（`Errors: web.Errors{Render: renderError}`）。

```go
import (
	"errors"
	"net/http"

	"go.laravel.com/middleware"
	"go.laravel.com/web"
)

func renderError(r *web.Request, err error) *web.Response {
	if errors.Is(err, middleware.ErrCSRFTokenMismatch) && r.Header.Get("X-Inertia") != "" {
		return web.Back().
			WithStatus(http.StatusSeeOther).
			With("status", "The page expired. Please try again.")
	}

	return nil
}
```

この関数の3つの部分はすべて維持してください。

- `errors.Is`で`middleware.ErrCSRFTokenMismatch`を照合することでCSRFトークンの失敗だけを対象にするので、認可による拒否など他の`403`レスポンスは通常どおりレンダされます。
- `X-Inertia`を確認することでリダイレクトをInertiaのビジットに限定するので、JSONクライアントは引き続き`403`のJSONレスポンスを受け取り、クロスサイトのフォーム送信は引き続きエラーページを受け取ります。
- `303`を返すことで、ブラウザに`GET`リクエストでリダイレクトを追うよう指示します。`inertia.Middleware`はまだ実行されていないため、Laravelは`PUT`、`PATCH`、`DELETE`リクエストの`302`を`303`に変換しておらず、`302`では元のリクエストメソッドが繰り返されてしまいます。

このリダイレクトは`With`を使って通知を[セッションのフラッシュデータ](session.md#flash-data)として保存します。通知を表示するには、`share`関数でセッションから`status`を読み取ります。移動先のページは通知を`flash`フィールドではなく`props.status`として受け取ります。

```go
func share(r *web.Request) (inertia.Props, error) {
	return inertia.Props{
		// アプリケーションの名前とユーザー
		"status": r.Session().Get("status"),
	}, nil
}
```

未保存の入力を残したままリダイレクトせず、期限切れフォームをフロントエンドで処理したい場合は、`resources/js/app.tsx`でInertiaの`httpException`イベントをリッスンし、トークン不一致時にLaravelが送る`X-CSRF-Error`ヘッダを確認します。

```tsx
import { router } from "@inertiajs/react";

router.on("httpException", (event) => {
	if (event.detail.response.headers["x-csrf-error"] === "token-mismatch") {
		event.preventDefault();
		// ユーザーに更新を促す通知やダイアログを表示する
	}
});
```

<a name="history-encryption"></a>
## 履歴の暗号化

Inertiaは各ページのプロパティをブラウザの履歴状態にキャッシュするので、戻るボタンはサーバリクエストなしで以前のページを即座に復元できます。しかし、ユーザーがログアウトした後でも、誰かが戻るボタンを押せばそのセッションのプライベートなページを閲覧できてしまいます。これを防ぐには、`bootstrap/app.go`の`inertia.Middleware`で`EncryptHistory`を設定します。

```go
m.Web.Append(inertia.Middleware{
	Share:          share,
	ErrorPage:      "Error",
	EncryptHistory: true,
})
```

次に、[ユーザーをログアウトさせる](authentication.md#logging-out)ハンドラで`inertia.ClearHistory(r)`を呼び出します。Inertiaは暗号化キーを破棄するので、ブラウザの戻るボタンは以前に訪問したページを復号できなくなります。

特定のページ（請求ページなど）だけを暗号化したい場合は、`EncryptHistory`をオフのままにして、それらのページのハンドラで`inertia.EncryptHistory(r)`を呼び出します。

```go
inertia.EncryptHistory(r)

return inertia.Render("Billing/Invoices", inertia.Props{"invoices": invoices})
```

`inertia.Middleware`で`EncryptHistory`をグローバルに有効にしている場合は、`false`を渡して個別のページを対象外にできます。

```go
inertia.EncryptHistory(r, false)

return inertia.Render("Pricing")
```

履歴の暗号化はブラウザのWeb Crypto APIに依存しており、HTTPSと`localhost`でのみ利用できます。

<a name="asset-versioning"></a>
## アセットバージョニング

新しいフロントエンドアセットをデプロイしても、アプリケーションをすでに開いているユーザーは古いJavaScriptを実行したままです。Inertiaは彼らの次のビジットでバージョンの不一致を検出し、完全なページリロードを行って新しいアセットを読み込ませます。

デフォルトでは、LaravelはViteビルドのマニフェストをハッシュしてアセットバージョンを計算するので、ほとんどのアプリケーションは変更する必要がありません。独自のアセットバージョン（リリースのGitコミットなど）を指定したい場合は、`inertia.Middleware`の`Version`関数から返します。

```go
m.Web.Append(inertia.Middleware{
	Share:     share,
	ErrorPage: "Error",
	Version:   func(r *web.Request) string { return os.Getenv("RELEASE") },
})
```

<a name="server-side-rendering"></a>
## サーバサイドレンダリング

サーバサイドレンダリングがなければ、訪問者の初回ページロードは、ブラウザがJavaScriptバンドルをダウンロードして実行するまで空のルートコンテナを受け取ります。サーバサイドレンダリング（SSR）はその初期HTMLをサーバでレンダするので、ブラウザと検索エンジンは完全なマークアップを即座に受け取ります。

SSRはデフォルトで無効です。`.env`で有効にします。

```ini
INERTIA_SSR=true
```

ローカル開発中は、`npm run dev`の実行中にViteがページをオンデマンドでレンダします。本番では、`npm run build:ssr`でSSRバンドルをビルドし、`node bootstrap/ssr/app.js`でSSRサーバをアプリケーションと並べて実行します。Laravelは各ページを`http://127.0.0.1:13714`のSSRサーバへ送信します。SSRサーバが別の場所で動いている場合は、`INERTIA_SSR_URL`にそのアドレスを設定してください。

SSRサーバに到達できない場合やページのレンダに失敗した場合、Laravelは失敗をログに記録し、通常のクライアントサイドレンダリングにフォールバックします。

> [!NOTE]
> [Laravel Cloud](https://laravel.com/cloud)にデプロイする場合、Cloudは追加のサーバ管理なしでInertiaのSSRサーバをビルドして実行できます。

<a name="inspecting-requests-with-devtools"></a>
## DevToolsでリクエストを検査する

ビジットのプロパティ、ステータス、一致したルートを検査するには、[Inertia DevTools拡張機能](https://laravel.com/inertia/docs/devtools)を使います。記録を開始するには、`.env`で`INERTIA_DEVTOOLS_ENABLED=true`を設定してアプリケーションを再起動します。`localhost`または`127.0.0.1`でアプリを開き、ブラウザの開発者ツールで**Inertia**タブを選択します。

Laravelは`APP_ENV=local`で、ブラウザがループバック経由で接続しているときのみ記録します。最近のエントリをメモリに保持し、リクエストボディや認証情報のヘッダは記録しません。ビジットのグループ化のようなクライアントサイドの詳細については、Vite開発サーバを実行してください。

トンネルやリモート開発環境など、別のホスト経由でローカルアプリケーションにアクセスする場合は、そのホストを`INERTIA_DEVTOOLS_HOSTS`にカンマ区切りで列挙します。`*.example.com`のような名前は`example.com`のすべてのサブドメインに一致します。するとLaravelは`APP_ENV=local`のときに、任意のアドレスからそれらのホストへのリクエストを記録します。

```ini
INERTIA_DEVTOOLS_HOSTS=*.ngrok.app
```

<a name="testing-pages"></a>
## ページのテスト

[HTTPテスト](testing.md)では、`AssertInertia`を呼び出してレンダされたページコンポーネントを確認し、`AssertProp`でそのプロパティを確認します。たとえば、次のテストは`users.show`[名前付きルート](testing.md#named-routes)にアクセスし、ページにユーザーの名前が含まれ、パスワードが省略されていることを確認します。

```go
package feature_test

import (
	"testing"

	"app/database/factories"
	"app/models"
	"app/tests"
)

func TestTheUserPageShowsTheUser(t *testing.T) {
	client := tests.New(t)

	user := client.Create(factories.User, func(u *models.User) { u.Name = "Taylor" })

	client.GetRoute("users.show", &user).
		AssertOK().
		AssertInertia("Users/Show").
		AssertProp("user.name", "Taylor").
		AssertPropMissing("user.password")
}
```

プロパティのパスは「ドット」記法（`user.name`や`users.0.name`）に対応しています。`AssertProp`はプロパティを期待値がエンコードするJSONと比較するので、構造体、マップ、スライスのいずれも渡せます。`AssertInertia`は一致するページファイルが`resources/js/pages`に存在することも確認するため、コンポーネント名を打ち間違えるとテストが失敗します。

すべての値を比較せずにリストやオブジェクトに含まれる項目数を確認するには、`AssertPropCount`を使います。たとえば、3件の投稿を作成した後、3件すべてがインデックスページに表示されていることを確認できます。

```go
client.Get("/posts").
	AssertInertia("Posts/Index").
	AssertPropCount("posts", 3)
```

| アサーション | 検証内容 |
| --- | --- |
| `AssertInertia(component)` | ページのコンポーネント。 |
| `AssertProp(path, want)`, `AssertPropMissing(path)` | プロパティの値、またはページがそのプロパティを持たないこと。 |
| `AssertPropCount(path, n)` | リストやオブジェクト内の項目数。 |
| `AssertDeferred(props...)` | ページがレンダ後に各プロパティをロードすること。 |
| `AssertFlash(path, want)` | ページの[フラッシュデータ](#flash-data)。 |
| `AssertInertiaMatches(check)` | プロパティを[FluentなJSONアサーション](testing.md#fluent-json-assertions)で検証するもの。[アサーションのスコープ](#scoping-assertions)の項で後述します。 |
| `AssertTitle(text)`, `AssertMeta(name, content)` | ページの[ヘッドメタデータ](head.md#testing-the-head)。 |

テストが次のステップのためにプロパティの値（フォローする招待リンクなど）を必要とすることがあります。プロパティは`Prop[T]`で直接デコードし、ページの[フラッシュデータ](#flash-data)は`Flash[T]`でデコードします（ページが一度だけ表示する新しいAPIトークンなど）。

```go
link := client.Get("/events/7").AssertOK().Prop[string]("inviteLink")

client.Get(link).AssertOK()
```

<a name="scoping-assertions"></a>
### アサーションのスコープ

ネストしたプロパティをアサートするには、`AssertInertiaMatches`に関数を渡し、`Scope`でネストしたオブジェクトへスコープを移します。関数内のパスはスコープされたプロパティからの相対パスです。`First`でリストの最初の項目へスコープを移し、`Each`でリストのすべての項目をアサートします。

```go
client.Get("/posts").AssertInertia("Posts/Index").AssertInertiaMatches(func(props *webtest.JSON) {
	props.Count("posts", 2).
		First("posts", func(post *webtest.JSON) {
			post.Equals("title", "Hello").
				Where("views", func(views int) bool { return views > 10 }).
				Scope("author", func(author *webtest.JSON) { author.Equals("name", "Taylor").Etc() })
		}).
		Each("posts", func(post *webtest.JSON) { post.Has("id").Missing("author.email").Etc() })
})
```

スコープされた関数は、スコープ内のオブジェクトにあるプロパティがアサートされずに残っていると失敗するので、公開リストにユーザーのメールアドレスが紛れ込むような、予期しないプロパティを捕捉できます。残りのプロパティを個別にアサートせずに許容したい場合は、スコープの末尾で`Etc`を呼び出します。トップレベルでは、`errors`やすべてのページが共有するプロパティを含め、プロパティを未チェックのままにしておけます。

<a name="testing-partial-reloads"></a>
### 部分リロードのテスト

ページが[部分リロード](#lazy-deferred-and-other-props)の間にどう振る舞うかをテストするには、アサート済みのページを直接リロードします。`ReloadOnly`は指定したプロパティだけを要求し（`router.reload({ only: [...] })`に対応）、`ReloadExcept`は列挙したもの以外のすべてのプロパティを要求し、`Reload`はページ全体をリロードします。各リロードはテストクライアントのCookieとログインユーザーを送信します。

```go
page := client.Get("/posts/1").AssertPropMissing("reviews")

page.ReloadOnly("reviews").AssertProp("reviews.0.rating", 5)

page.ReloadExcept("reviews").AssertProp("post.id", 1).AssertPropMissing("reviews")
```

初回レンダ後にブラウザが[遅延プロパティ](#deferred-props)を取得する動作をシミュレートするには、`LoadDeferredProps`を呼び出すか、特定の遅延グループだけをロードする`LoadDeferredGroups`を呼び出します。

```go
page := client.Get("/dashboard").AssertDeferred("stats").AssertPropMissing("stats")

page.LoadDeferredProps().AssertProp("stats.visits", 120)

page.LoadDeferredGroups("sidebar").AssertProp("teams.0.name", "Laravel")
```
