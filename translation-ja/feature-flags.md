# 機能フラグ

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [featuresテーブル](#the-features-table)
- [機能の定義](#defining-features)
    - [機能の一覧](#listing-your-features)
    - [保存される名前](#stored-names)
    - [クエリ、サービス、設定](#services-and-config)
- [リッチな値](#rich-values)
- [機能のチェック](#checking-features)
    - [ユーザー](#users)
    - [チームとその他のスコープ](#teams-and-other-scopes)
    - [ゲスト](#guests)
    - [アプリケーション全体の機能](#application-wide-features)
    - [ミドルウェア](#middleware)
    - [ページとの機能の共有](#sharing-features-with-pages)
    - [Eagerロード](#eager-loading)
- [Beforeフック](#before-hooks)
- [値の更新](#updating-values)
    - [全スコープの一括更新](#every-scope-at-once)
    - [機能のパージ](#purging-features)
- [名前による機能](#features-by-name)
- [独自の機能ストア](#feature-stores-of-your-own)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

機能フラグを使うと、各段階でデプロイすることなく、新機能を段階的にロールアウトできます。まずスタッフ向けに新しいAPIを有効にし、次に100人中1人の顧客へ拡大し、最終的には全員に有効にできます。「Buy now」ボタンの3色のうち1つを各ユーザーに表示し、最も売れる色を残すといったA/B実験も実行できます。

Laravelでは、機能とは、ユーザー、チーム、またはアプリケーション全体に対する機能の最初の値を決めるGo関数です。Laravelはその値を保存するため、ユーザーは値を変更または削除するまで、以降のすべてのリクエストで同じ答えを得られます。`feature`パッケージは機能を定義し、ハンドラ内のリクエストのような、渡されたコンテキストで機能をチェックします。

<a name="configuration"></a>
## 設定

デフォルトでは、Laravelは機能値をデータベースに保存するため、すべてのサーバが各ユーザーの値で一致し、保存された値はデプロイをまたいで残ります。機能値をどこに保存するかは、次の環境変数で設定します。

| 変数 | デフォルト | 目的 |
| --- | --- | --- |
| `FEATURE_STORE` | `database` | `database`、`memory`、または[パッケージ](packages.md#what-a-package-can-add)が追加するストアの名前。 |
| `DB_FEATURE_CONNECTION` | デフォルトのデータベース | `database`ストアの接続。[`cfg.Database.Connections`](database.md#using-more-than-one-database)のいずれか。 |
| `DB_FEATURE_TABLE` | `features` | `database`ストアのテーブル。 |

`memory`ストアは値を各プロセスのメモリに保持し、プロセスが停止すると失います。ローカル開発とテストには問題なく、アプリケーションにデータベースがない場合、つまり`DATABASE_URL`が設定されていない場合は自動的に使われます。

<a name="the-features-table"></a>
### featuresテーブル

`database`ストアは値を`features`テーブルに保持します。最初の機能をチェックする前に、`feature.CreateTable(ctx)`を呼び出す[マイグレーション](migrations.md)を作成し、[`migrations.All`](migrations.md#registering-migrations)に登録します。

```go
// database/migrations/2026_01_01_000000_create_features_table.go
package migrations

import (
	"context"

	"go.laravel.com/feature"
)

func createFeaturesTable(ctx context.Context) error {
	return feature.CreateTable(ctx)
}
```

次にマイグレーションを実行します。

```shell
laravel migrate
```

`feature.CreateTable`は`name`と`scope`に一意インデックスを持つ`features`テーブル（または`DB_FEATURE_TABLE`で設定したテーブル）を作成するので、同時に実行される初回チェックは1つの保存値で一致します。

<a name="defining-features"></a>
## 機能の定義

機能を定義するには、機能の名前とその関数を渡して`feature.Define`を呼び、結果を`features`パッケージのパッケージレベルの変数に保持します。関数はコンテキストと、対象となるスコープ（通常は`*models.User`）を受け取り、機能がアクティブかどうかを返します。例えば、`User`モデルに`IsStaff`フィールドがある場合、この機能はスタッフと、その他のユーザーの100人中1人に新しいAPIを有効にします。

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/lottery"

	"app/models"
)

var NewAPI = feature.Define("new_api", func(ctx context.Context, user *models.User) (bool, error) {
	return user.IsStaff || lottery.Odds(1, 100).Draw(ctx), nil
})
```

関数は各ユーザーについて、そのユーザーの初回の機能チェック時に1回実行され、Laravelは返したものを保存します。以降のチェックは関数を再実行せずに保存値を読み取るので、各ユーザーは1回の[抽選](lottery.md)を行ってその結果を保持します。

<a name="listing-your-features"></a>
### 機能の一覧

Laravelはアプリケーションが定義するすべての機能を把握する必要があるため、それぞれを`Options.Features`に列挙します。Laravelはこのリストを使って、2つの機能が名前を共有していないかを確認し、すべての機能をページと[共有](#sharing-features-with-pages)し、削除した機能を[パージ](#purging-features)するときに列挙された機能の値を保持します。リストは機能と並べて`features.All`に置き、`bootstrap/app.go`の`Options.Features`に渡します。

```go
// features/features.go
var All = []feature.Definition{NewAPI, PurchaseButton, BillingV2}
```

```go
// bootstrap/app.go
return laravel.Options{
	// ...
	Features: features.All,
}
```

リストにない機能をチェックすると、追加を指示するメッセージとともにpanicします。[パッケージ](packages.md#feature-flags)は登録時に`app.Features`で独自の機能を追加するので、パッケージの機能を自分で列挙する必要はありません。

<a name="stored-names"></a>
### 保存される名前

Laravelは各値を、Go変数の名前ではなく`feature.Define`に渡した名前で保存します。機能の名前を変更すると、旧名で既に保存されているすべての値が孤立するため、変数の名前を変更するときは保存名を維持してください。

```go
var NewServersAPI = feature.Define(
	"new_api",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user.IsStaff, nil
	},
)
```

名前には任意のテキストを使用できるので、`purchase-button`のようにページや管理画面で読みやすい名前を機能に付けることもできます。

<a name="services-and-config"></a>
### クエリ、サービス、設定

機能の関数はチェックのコンテキストを受け取るので、判断する前にデータベースへクエリしたり、別のサービスを呼び出したりできます。例えば、この機能は公開済み投稿が10件以上ある著者に新しいエディタを有効にします。

```go
// features/features.go
package features

import (
	"context"

	"go.laravel.com/feature"
	"go.laravel.com/model"

	"app/models"
)

var NewEditor = feature.Define("new_editor", func(ctx context.Context, user *models.User) (bool, error) {
	published, err := model.Query[models.Post]().
		WhereEq("user_id", user.ID).
		WhereNotNull("published_at").
		Count(ctx)
	if err != nil {
		return false, err
	}

	return published >= 10, nil
})
```

関数がエラーを返した場合、チェックはそのエラーで失敗し、何も保存されず、次のチェックで関数が再び実行されます。

コンテキストはアプリケーションも保持しているので、関数は`services.From(ctx)`でアプリケーションの[サービス](services.md)に、`config.From(ctx)`で設定にアクセスできます。関数はスコープの初回チェック時にのみ実行されるため、後から設定を変更しても既に保存された値は変わりません。

<a name="rich-values"></a>
## リッチな値

すべての機能がオンかオフかというわけではありません。複数のバリアントを持つ実験（例えば「Buy now」ボタンの3色をテストする場合）では、関数からバリアントを返します。型は`encoding/json`でエンコードできる任意の型です。その型のゼロ値（`""`またはnilポインタ）は、機能が非アクティブであることを意味します。

```go
// features/features.go
type ButtonColor string

const (
	BlueSapphire ButtonColor = "blue-sapphire"
	SeafoamGreen ButtonColor = "seafoam-green"
	TartOrange   ButtonColor = "tart-orange"
)

var PurchaseButton = feature.Define(
	"purchase-button",
	func(ctx context.Context, user *models.User) (ButtonColor, error) {
		colors := []ButtonColor{BlueSapphire, SeafoamGreen, TartOrange}

		return colors[user.ID%3], nil
	},
)
```

Laravelはリッチな値をJSON（`"seafoam-green"`のような）として保存します。保存された値が機能の型にデコードできなくなった場合、例えば型を文字列から構造体に変更した後などは、Laravelは関数を再実行し、新しい結果を保存します。

<a name="checking-features"></a>
## 機能のチェック

すべてのチェックは機能とスコープ（機能が対象とするユーザー、チーム、またはその他の値）を指定します。機能をチェックするには、`feature.For`にスコープを渡し、リクエストまたは別のコンテキストを指定して`Active`または`Value`を呼び出します。

<a name="users"></a>
### ユーザー

機能はスコープの`FeatureScope`メソッドを呼び出してスコープをチェックします。このメソッドは、Laravelがスコープの値を保存するキーを返します。`models/user.go`の`User`モデルに、`feature.KeyOf`で作成した`FeatureScope`メソッドを定義してください。

```go
// models/user.go
func (u *User) FeatureScope() string {
	return feature.KeyOf("User", u.ID)
}
```

ハンドラでは、`r.User`が返すログイン済みユーザーを`feature.For`に渡し、`Active`を呼び出します。

```go
package servers

import (
	"go.laravel.com/feature"
	"go.laravel.com/web"

	"app/features"
	"app/handlers/servers/v1"
	"app/handlers/servers/v2"
	"app/models"
)

func Index(r *web.Request) *web.Response {
	user := r.User[models.User]()
	active, err := feature.For(user).Active(r, features.NewAPI)
	if err != nil {
		return web.Fail(err)
	}
	if active {
		return v2.Index(r)
	}

	return v1.Index(r)
}
```

関数が返した型付きの値（`bool`か[リッチな値](#rich-values)か）を取得するには`Value`を使います。

```go
color, err := feature.For(user).Value(r, features.PurchaseButton)
if err != nil {
	return web.Fail(err)
}

if color == "" {
	// ボタンを表示しない
} else {
	// ボタンをこの色で表示する
}
```

Laravelは各値をリクエストの残りの間メモリに保持するので、同じユーザーについて同じ機能を複数回チェックしても、ストアを読み取るのは1回だけです。次のリクエストでは再びストアから読み取ります。[コマンド](console.md)や[キューに入ったジョブ](queues.md)は受け取った`ctx`で機能をチェックし、コマンドの実行ごと、ジョブの試行ごとにストアを読み直します。

<a name="teams-and-other-scopes"></a>
### チームとその他のスコープ

機能をチーム全体にスコープするには、例えばチームの全メンバーが一緒に見るべき新しい請求ページなどは、`Team`モデルにも`FeatureScope`メソッドを定義します。

```go
// models/team.go
func (t *Team) FeatureScope() string {
	return feature.KeyOf("Team", t.ID)
}
```

`feature.KeyOf`には`"Team"`のような、決して変わらない短い種別を渡します。種別を変更すると、チーム向けに既に保存されたすべての値が孤立します。

チーム機能の関数は`*models.Team`を受け取ります。例えば、この機能は50シート以上のチームと、より小さいチームの100人中1人に新しい請求ページを有効にします。

```go
var BillingV2 = feature.Define("billing_v2", func(ctx context.Context, team *models.Team) (bool, error) {
	return team.Seats >= 50 || lottery.Odds(1, 100).Draw(ctx), nil
})
```

次に、読み込んだチームについて機能をチェックします。

```go
active, err := feature.For(team).Active(r, features.BillingV2)
if err != nil {
	return web.Fail(err)
}
if active {
	return web.Redirect("/billing/v2")
}
```

各機能はスコープに型付けされているため、チーム機能をユーザーでチェックするとコンパイルできません。

<a name="guests"></a>
### ゲスト

ログインしている人がいないとき、`r.User`はnilユーザーを返すので、上のハンドラはゲストも見られるページでも動作します。nilユーザーでは機能は非アクティブで、Laravelは機能の関数を実行しません。ゲストについても機能を決めるには、機能を定義する場所で`ForGuests`を呼び出します。Laravelはゲストに対してnilユーザーで関数を実行し、すべてのゲストが1つの保存値を共有します。

```go
var HolidayBanner = feature.Define(
	"holiday_banner",
	func(ctx context.Context, user *models.User) (bool, error) {
		return user == nil || !user.IsStaff, nil
	},
).ForGuests()
```

<a name="application-wide-features"></a>
### アプリケーション全体の機能

機能が全員に対して1つの値を持つ場合、例えば予定されたメンテナンスを告知するバナーなどは、スコープの代わりに`feature.Global`を受け取る関数で定義します。

```go
var MaintenanceBanner = feature.Define(
	"maintenance_banner",
	func(ctx context.Context, _ feature.Global) (bool, error) {
		return false, nil
	},
)
```

アプリケーション全体の機能のチェックと更新は、スコープを取らない`feature`パッケージのトップレベル関数で行います。

```go
active, err := feature.Active(r, features.MaintenanceBanner)
if err != nil {
	return web.Fail(err)
}

if active {
	// バナーを表示する
}
```

<a name="middleware"></a>
### ミドルウェア

機能を持つユーザーだけにルートを制限するには、ルートファイルで`middleware.RequireFeature`を割り当てます。ユーザースコープの機能ではリクエストからログイン済みユーザーを自動的に読み取り、`feature.Global`機能ではグローバルスコープをチェックします。機能が非アクティブのとき、Laravelは`400 Bad Request`で応答します。

```go
package routes

import (
	"go.laravel.com/config"
	"go.laravel.com/middleware"
	"go.laravel.com/routing"

	"app/features"
	"app/handlers/servers"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Middleware(middleware.RequireFeature(features.NewAPI)).
		Get("/servers", servers.Index)
}
```

複数の機能を要求するには、機能ごとに`RequireFeature`を1つずつ割り当てます。機能が非アクティブのときに別のレスポンス（アップグレードページへのリダイレクトなど）を返すには、ルートのハンドラの代わりに実行されるハンドラを`Otherwise`に渡します。

```go
route.Middleware(
	middleware.RequireFeature(features.NewAPI).Otherwise(func(r *web.Request) *web.Response {
		return web.Redirect("/upgrade")
	}),
).Get("/servers", servers.Index)
```

チームのようなカスタムスコープの場合は、リクエストからスコープを解決する関数を`For`にチェーンします。

```go
route.Middleware(
	middleware.RequireFeature(features.BillingV2).For(func(r *web.Request) (*models.Team, error) {
		team, err := model.FromRoute[models.Team](r)

		return &team, err
	}),
).Get("/teams/{team}/billing", billing.Show)
```

<a name="sharing-features-with-pages"></a>
### ページとの機能の共有

ページは、リンクやボタンの色などUIの一部を表示または非表示にするために機能値を必要とすることがよくあります。`All`はスコープの型のすべての機能の値を、保存名をキーとして返します。非アクティブな機能は`false`で、リッチな値はバリアントそのもの（例えば`"seafoam-green"`）なので、マップはページが読めるJSONとしてエンコードされます。

```json
{ "new_api": true, "purchase-button": "seafoam-green", "holiday_banner": false }
```

アプリケーションが[Inertia](inertia.md)を使う場合、マップを`bootstrap/app.go`の`share`関数が返すpropsに追加すると、すべてのページがそれを受け取ります。

```go
// bootstrap/app.go
func share(r *web.Request) (inertia.Props, error) {
	user := models.CurrentUser(r)

	flags, err := feature.For(user).All(r)
	if err != nil {
		return nil, err
	}

	return inertia.Props{
		"name":      config.From(r).App.Name,
		"auth.user": user,
		"features":  flags,
	}, nil
}
```

`feature.For(user).All`が返すマップにはアプリケーション全体の機能は含まれません。ページでそれらも必要な場合は、`feature.All(r)`が返すマップを追加してください。

ページが[ビュー](views.md)の場合、各ビューには組み込みの`feature`関数があり、保存名でログイン済みユーザーの機能をチェックし、アプリケーション全体の機能ではグローバルにチェックします。非アクティブな機能はその型のゼロ値（`false`または`""`）を返し、リッチな値は値そのものを返し、どの機能にも存在しない名前はレンダを失敗させます。

```html
{{if feature "new_api"}}
	<a href="/api/docs">Try the new API</a>
{{end}}

{{if eq (feature "purchase-button") "tart-orange"}}
	<button class="bg-orange-500">Buy now</button>
{{end}}
```

チームのように別のモデルにスコープされた機能や、ログイン済みユーザーのいないメールビューでは、第2引数にスコープを渡します。

```html
{{if feature "billing_v2" .Team}}
	<a href="/billing">Manage billing</a>
{{end}}
```

> [!WARNING]
> リンクやボタンを非表示にしても、その背後のルートは保護されません。常にルートのハンドラでも機能をチェックするか、[`RequireFeature`](#middleware)でルートを保護してください。

<a name="eager-loading"></a>
### Eagerロード

チームのテーブルのようなスコープのリストをレンダし、それぞれの機能をチェックする場合、Laravelはチームごとに1回ストアへクエリを行います。1回のクエリですべてのチームの値を読み取るには、ループの前にチームを渡して`feature.Load`を呼び出します。

```go
if err := feature.Load(r, features.BillingV2, teams...); err != nil {
	return web.Fail(err)
}

for _, team := range teams {
	billing, err := feature.For(team).Active(r, features.BillingV2)
	if err != nil {
		return web.Fail(err)
	}

	// …
}
```

<a name="before-hooks"></a>
## Beforeフック

しばらくの間、保存値を失わずに機能を上書きしたいことがあります。例えば、新しいチェックアウトのロールアウト途中でバグを見つけ、修正する間スタッフ以外にはチェックアウトを隠したい場合です。BeforeフックはLaravelが保存値を読み取る前のすべてのチェックで実行されるので、保存内容を変えずにチェックを決定できます。`Before`で機能に追加します。この例では、`.env`ファイルで`CHECKOUT_PAUSED`が`true`の間、スタッフだけが新しいチェックアウトを見られます。

```go
// features/features.go
var NewCheckout = feature.Define(
	"new_checkout",
	func(ctx context.Context, user *models.User) (bool, error) {
		return lottery.Odds(1, 10).Draw(ctx), nil
	},
).Before(func(ctx context.Context, user *models.User) (bool, bool) {
	if os.Getenv("CHECKOUT_PAUSED") != "true" {
		return false, false
	}

	return user.IsStaff, true
})
```

フックは値と、その値がチェックを決定するかどうかを返します。`true`を報告した場合、チェックはフックの値を返し、ストアは持っていた値を保持します。`false`を報告した場合、保存値が決定するので、`CHECKOUT_PAUSED`を解除すれば各ユーザーは自分の保存値に戻ります。Laravelはアプリケーションの起動時に`.env`をプロセスの環境に読み込むので、`os.Getenv`はその変数を見ることができます。

<a name="updating-values"></a>
## 値の更新

スコープの保存値は、ハンドラ、コマンド、ジョブから自分で更新できます（例えば、新しいAPIへの早期アクセスを顧客に与えるなど）。

```go
flags := feature.For(user)

err := flags.Activate(r, features.NewAPI)
err = flags.ActivateWith(r, features.PurchaseButton, features.TartOrange)
err = flags.Deactivate(r, features.NewAPI)
err = flags.Forget(r, features.PurchaseButton)
```

`bool`を返す機能には`Activate`を、リッチな値を持つ機能には`ActivateWith`を使います。`Forget`は保存値を削除するので、次のチェックで関数が再び実行されます。アプリケーション全体の機能では、`feature.Deactivate(r, features.MaintenanceBanner)`のような同じ名前の`feature`パッケージ関数を呼び出します。

<a name="every-scope-at-once"></a>
### 全スコープの一括更新

機能が全員に配る準備ができたか、実験に勝者が出たら、`feature.ForEveryone`を呼び出してその機能のすべての保存値を一度に更新します。

```go
err := feature.ForEveryone().Activate(r, features.NewAPI)

err = feature.ForEveryone().ActivateWith(r, features.PurchaseButton, features.SeafoamGreen)
```

`Activate`、`ActivateWith`、`Deactivate`は既に保存されている値だけを変更します。まだチェックされていないユーザーは初回チェックで関数の結果を受け取るので、ロールアウトを完了するときは関数も更新してください。`Forget`は機能のすべての保存値を削除するので、すべてのスコープが次のチェックで関数を再実行します。

<a name="purging-features"></a>
### 機能のパージ

`feature:purge`コマンドは指定した機能の保存値を削除します。コードがまだ定義している機能をパージすると、すべてのスコープが次のチェックで関数を再実行し、削除した機能をパージすると、それが残した値がクリーンアップされます。

```shell
laravel feature:purge new_api purchase-button
```

名前なしで`feature:purge`を実行すると、保存済みのすべての機能がパージされ、すべての機能が再度決定されます。残したい機能がある場合は、残す機能ごとに`--except`を1回渡します。デプロイ時などに`--except-defined`を渡すと、`Options.Features`にもう存在しない機能だけをパージします。

```shell
laravel feature:purge --except-defined
```

<a name="features-by-name"></a>
## 名前による機能

管理ダッシュボードやAPIは、Go変数ではなくテキストとして機能名を受け取ります。保存名で機能を検索するには`feature.Find`を呼び出します。機能を`feature.Definition`として返し、その名前の機能をアプリケーションが定義していない場合は`false`を報告します。`ValueOf`と`Set`は`Definition`を取り、リクエストからのJSONのような型なしの値で動作します。

例えば、このハンドラは`PUT /admin/users/{user}/features`でユーザーの機能を設定します。ルートは[認可](authorization.md)ガイドの説明に従って、管理者だけが到達できるように保護してください。

```go
package admin

import (
	"net/http"

	"go.laravel.com/feature"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func UpdateFeature(r *web.Request) *web.Response {
	type featureInput struct {
		Name  string `json:"name"`
		Value any    `json:"value"`
	}
	input, err := r.Bind[featureInput]()
	if err != nil {
		return web.Fail(err)
	}

	flag, ok := feature.Find(r, input.Name)
	if !ok {
		return web.Abort(http.StatusNotFound)
	}

	user, err := model.FromRoute[models.User](r)
	if err != nil {
		return web.Fail(err)
	}

	if err := feature.For(&user).Set(r, flag, input.Value); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

値は機能の型がエンコードする値（`features.SeafoamGreen`なら`"seafoam-green"`など）でなければならず、`false`または`null`は機能を非アクティブにします。値が機能の型に合わない場合、Laravelは機能名を含む`422`で応答し、何も保存しません。アプリケーションが定義するすべての機能を列挙するには、`feature.Defined(r)`を呼び出します。

<a name="feature-stores-of-your-own"></a>
## 独自の機能ストア

機能値を別のバックエンド（Redisや外部の機能フラグサービスなど）に置くには、`feature.Store`インターフェイスを実装します。各値は1つのスコープに対する機能のJSONで、機能名とスコープのキーをキーとして扱われるので、ストアはバイト列を保持し、そのまま返します。

```go
type Store interface {
	Get(ctx context.Context, features, scopes []string) (map[feature.Pair][]byte, error)
	Add(ctx context.Context, feature, scope string, value []byte) ([]byte, error)
	Set(ctx context.Context, feature, scope string, value []byte) error
	UpdateAll(ctx context.Context, feature string, value []byte) error
	Forget(ctx context.Context, feature, scope string) error
	Purge(ctx context.Context, features ...string) error
	Names(ctx context.Context) ([]string, error)
}
```

各メソッドのdocコメントはそのメソッドが何をすべきかを説明しています。`Add`はアトミックな1ステップ（一意キーの競合を無視する挿入など）でチェックと保存を行い、同時に実行される初回チェックが1つの値で一致するようにしなければなりません。

ストアは`bootstrap/app.go`の`Register`オプションで名前を付けて登録します。この例では、`stores`はRedisストアを保持する独自のパッケージです。

```go
return laravel.Options{
	// ...

	Features: features.All,
	Register: func(app *laravel.Registrar) error {
		app.FeatureStore("redis", stores.NewRedisFeatureStore(
			app.Env().String("REDIS_ADDR", "127.0.0.1:6379"),
		))

		return nil
	},
}
```

次に`.env`で`FEATURE_STORE=redis`としてストアを選択します。`FEATURE_STORE`がストアを選ぶため、テストではテスト用に選択される`memory`ストアのままとどまります。パッケージも`Register`メソッド内で`app.FeatureStore`を使い、同じようにストアを登録します。詳しくはパッケージガイドの[パッケージが追加できるもの](packages.md#what-a-package-can-add)のセクションを参照してください。

<a name="testing"></a>
## テスト

テストは`memory`ストアを使用し、各テストは独自のアプリケーションを構築するので、すべてのテストは空のストアから始まり、featuresテーブルは不要です。

テストの残りの間、すべてのスコープで機能の値を固定するには、クライアントのコンテキストを渡して`feature.Fake`を呼び出します。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/feature"

	"app/features"
	"app/tests"
)

func TestTheNewAPIListsServers(t *testing.T) {
	client := tests.New(t)
	feature.Fake(client.Context(), features.NewAPI, true)
	feature.Fake(client.Context(), features.PurchaseButton, features.TartOrange)

	client.Get("/api/servers").AssertOK()
}
```

テストの途中で値を変えるには、再び`feature.Fake`を呼び出します。スコープごとに異なる値を返すには、機能のスコープ（`*models.User`など）を受け取ってスコープの値を返す関数を渡して`feature.FakeUsing`を呼び出します。

```go
feature.FakeUsing(client.Context(), features.NewAPI, func(user *models.User) bool {
	return user.ID == 1
})
```

[抽選](lottery.md#testing)を行う機能では、`laraveltest.Lottery(lottery.AlwaysWin)`または`laraveltest.Lottery(lottery.AlwaysLose)`でクライアントを構築することもできます。特定の機能が重要なHTTPテストでは、セッションミドルウェアがハンドラの実行前に固定された抽選を使い切る可能性があるため、`lottery.Fix`より`feature.Fake`を優先してください。
