# 抽選

- [イントロダクション](#introduction)
- [抽選の実行](#drawing)
    - [セッションクリーンアップの確率](#session-cleanup-odds)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

リクエストのごく一部でだけコードを実行したいことがあります。たとえば、100リクエストに1回だけ追加の診断情報をログに記録したり、20人の訪問者に1人だけフィードバック調査を表示したりする場合です。抽選は、指定した確率に基づいてアクションを実行するかどうかを決定します。Laravelは内部的に抽選を使用し、100リクエストにつき2回、期限切れの[セッション](session.md#the-database-session-table)を削除します。

<a name="drawing"></a>
## 抽選の実行

抽選は`lottery.Odds(wins, outOf)`で定義し、`Draw`を呼び出します。当選したときは`true`を返します。`Draw`はリクエスト`r`のようなコンテキストを受け取るため、テストで抽選の結果を決められます。抽選はアプリケーション内のどこでも、たとえばハンドラやミドルウェアの中で行えます。たとえば、このダッシュボードハンドラは20回の訪問に1回、調査を表示します。

```go
package dashboard

import (
	"go.laravel.com/inertia"
	"go.laravel.com/lottery"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	return inertia.Render("Dashboard", inertia.Props{
		"survey": lottery.Odds(1, 20).Draw(r),
	})
}
```

`Draw`を呼び出すたびに新しい抽選になるため、同じユーザーでも訪問によって調査が表示される場合とそうでない場合があります。10人に1人のユーザーへ新機能を展開するときのように、各ユーザーが1回だけ抽選を受けてその結果を保持すべき場合は、代わりに[機能フラグ](feature-flags.md#defining-features)の中で抽選してください。Laravelはユーザーごとにフラグの結果を保存します。

<a name="session-cleanup-odds"></a>
### セッションクリーンアップの確率

デフォルトの確率である100回中2回は、ほとんどのアプリケーションに適しています。Laravelに期限切れセッションのクリーンアップをもっと頻繁に、またはもっとまれに行わせたい場合は、`bootstrap/app.go`内のアプリケーションの[`configure`関数](configuration.md#changing-laravels-configuration)で`cfg.Session.Lottery`を設定してください。

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Session.Lottery = lottery.Odds(1, 50)
}
```

<a name="testing"></a>
## テスト

ランダムな結果はテストを不安定にするため、テストではすべての抽選の結果を決めておけます。テストのクライアントを構築するときに`laraveltest.Lottery`を渡します。このテストはすべての抽選に当選させ、ダッシュボードが常にフィードバックを求めるようにします。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/lottery"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardAsksForFeedback(t *testing.T) {
	client := tests.New(t, laraveltest.Lottery(lottery.AlwaysWin))
	user := client.Create(factories.User)

	client.ActingAs(&user).
		Get("/dashboard").
		AssertInertia("Dashboard").
		AssertProp("survey", true)
}
```

`laraveltest.Lottery`は次のいずれかの結果を受け取ります。これは、セッションクリーンアップの抽選や機能フラグ内の抽選も含め、テストのアプリケーション内のすべての抽選を決定します。

```go
// どの抽選も、確率に関係なく当選する
laraveltest.Lottery(lottery.AlwaysWin)

// どの抽選も、確率に関係なく落選する
laraveltest.Lottery(lottery.AlwaysLose)

// 次の抽選は当選し、その次は落選し、その後はまたランダムに抽選される
laraveltest.Lottery(lottery.Fix(true, false))
```

各テストは独自のアプリケーションを構築するため、あるテストに`AlwaysWin`を渡しても、並行して実行されるテストの抽選には影響しません。

`lottery.Fix`は、アプリケーション全体で発生する順に、事前に決めた結果を抽選へ提供します。HTTPテストでは、セッションミドルウェアがハンドラの実行前にクリーンアップのための抽選を行い、[機能をページと共有する](feature-flags.md#sharing-features-with-pages)`share`関数も抽選する場合があります。ハンドラの抽選を確実に制御するには、`AlwaysWin`または`AlwaysLose`を使うか、[`feature.Fake`](feature-flags.md#testing)で特定の機能フラグを固定してください。
