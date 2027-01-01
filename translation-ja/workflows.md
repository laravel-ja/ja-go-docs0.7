# ワークフロー

- [はじめに](#introduction)
    - [実行が進む仕組み](#how-a-run-advances)
- [セットアップ](#setup)
    - [ワークフローテーブル](#the-workflow-tables)
    - [ストアの選択](#choosing-a-store)
- [ワークフローの定義](#defining-workflows)
- [実行の開始](#starting-runs)
    - [実行を一度だけ開始する](#starting-a-run-once)
    - [属性](#attributes)
    - [実行のデータを削除する](#deleting-a-runs-data)
- [ステップ](#steps)
    - [再試行とタイムアウト](#retries-and-timeouts)
    - [ステップの恒久的な失敗](#permanent-step-failures)
    - [並列ステップ](#parallel-steps)
- [`Handle`のルール](#rules-for-handle)
    - [実行が進行中の状態でワークフローを変更する](#changing-a-workflow-with-runs-in-flight)
- [スリープ](#sleeping)
- [待機と再開](#waiting-and-resuming)
    - [早期再開](#early-resumes)
    - [型付きトークン](#typed-tokens)
    - [再開URL](#resume-urls)
    - [受信箱](#inboxes)
- [実行の検査とキャンセル](#inspecting-and-cancelling-runs)
    - [コマンド](#commands)
- [イベント](#events)
- [ストアの実装](#writing-a-store)
- [テスト](#testing)
    - [開始のFake](#faking-starts)
    - [テストでワークフローを実行する](#running-a-workflow-in-a-test)
    - [待機と再開のテスト](#testing-waits-and-resumes)

<a name="introduction"></a>
## はじめに

アプリケーションの中には、数秒ではなく数日単位で続くプロセスがあります。新規ユーザーのオンボーディングでは、ウェルカムメールを送信し、3日待って、まだプロジェクトを作成していなければ使い始めのヒントを送る、といった流れになるかもしれません。[キューに入れられたジョブ](queues.md)だけからそのフローを組み立てるには、遅延ジョブを連鎖させ、ステータスカラムで進捗を追跡し、途中で行き詰まったユーザーを掃き出す処理が必要になります。

ワークフローを使えば、そのフロー全体を1つのGoメソッドとして書けます。Laravelは各ステップを一度だけ実行して返した値を保存し、実行をスリープ、Webhook、デプロイ、ワーカの再起動をまたいで引き継ぎます。

```go
// workflows/onboard_user.go
package workflows

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type OnboardUser struct {
	UserID int64 `json:"user_id"`
}

func (o OnboardUser) Handle(run *workflow.Run) error {
	if err := run.Do("send welcome email", o.sendWelcomeEmail); err != nil {
		return err
	}
	if err := run.Sleep(3 * 24 * time.Hour); err != nil {
		return err
	}
	projects, err := run.Step("count projects", o.countProjects)
	if err != nil || projects > 0 {
		return err
	}

	return run.Do("send tips", o.sendTips)
}

func (o OnboardUser) sendWelcomeEmail(ctx context.Context) error {
	// ウェルカムメールを送る
	return nil
}

func (o OnboardUser) countProjects(ctx context.Context) (int, error) {
	// ユーザーのプロジェクトを数える
	return 0, nil
}

func (o OnboardUser) sendTips(ctx context.Context) error {
	// ヒントを送る
	return nil
}
```

<a name="how-a-run-advances"></a>
### 実行が進む仕組み

ワークフローは既存のキューワーカと接続上で動作するため、新たにデプロイするものはありません。実行の各進行はキューに入れられたジョブです。ワーカは`Handle`を先頭から呼び出し、すでに実行された各ステップの記録済みの結果を返し、まだ実行されていない最初のステップを実行します。

実行がスリープ、待機、またはステップの再試行バックオフに到達すると、実行は中断します。その操作は呼び出し元に返らず、ワーカはジョブを終了し、Laravelは実行に処理する内容ができた時点で次の進行をキューに入れます。ワークフローがスリープしている間にアイドル状態のワーカは存在しないため、2週間待つ実行もその間は何も消費しません。

<a name="setup"></a>
## セットアップ

ワークフローには、ジョブを遅延できる接続（`database`、`redis`、または`sqs`）の[キューワーカ](queues.md#running-the-worker)が必要です。

Laravelはワーカが実行を進めるときに名前でその実行のワークフローを探すため、各ワークフロー型の値を1つずつアプリケーションに登録してください。`workflows/workflows.go`をワークフローの一覧とともに作成します。

```go
// workflows/workflows.go
package workflows

var All = []any{
	OnboardUser{},
	ApproveExpense{},
}
```

次に、その一覧を`bootstrap/app.go`でアプリケーションに渡します。

```go
return laravel.Options{
	// …
	Jobs:      jobs.All,
	Workflows: workflows.All,
}
```

<a name="the-workflow-tables"></a>
### ワークフローテーブル

`database`ワークフローストアは、実行をデフォルトのデータベース接続上の5つのテーブルに保持します。新しいアプリケーションにはこれらのテーブルがないため、ワークフローを開始する前に[マイグレーション](migrations.md)で`workflow.CreateTables`を使って作成してください。

```go
// database/migrations/2026_01_01_000000_create_workflow_tables.go
package migrations

import (
	"context"

	"go.laravel.com/workflow"
)

func createWorkflowTables(ctx context.Context) error {
	return workflow.CreateTables(ctx)
}
```

`workflow.CreateTables`は`workflow_runs`、`workflow_steps`、`workflow_waits`、`workflow_resumes`、`workflow_attributes`をそれぞれのインデックスとともに作成します。マイグレーションを`migrations.All`に追加してから`laravel migrate`を実行します。これらのテーブルを別のデータベース接続に置くには、`DB_WORKFLOW_CONNECTION`にその接続名を設定します。

<a name="choosing-a-store"></a>
### ストアの選択

デフォルトでは、Laravelはワークフローの実行を`database`ストアに保存し、テストでは`memory`ストアに切り替えるため、ワークフローのテストにテーブルは不要です。別のストアを選ぶには`WORKFLOW_STORE`を設定します。`memory`ストアはプロセスが終了するとすべての実行を失うため、本番環境では決して使用しないでください。

自分で書いた[ストア](#writing-a-store)は`bootstrap/app.go`の`Register`オプションで名前を付けて登録し、`WORKFLOW_STORE=dynamodb`で選択します。

```go
return laravel.Options{
	// …
	Workflows: workflows.All,
	Register: func(app *laravel.Registrar) error {
		app.WorkflowStore("dynamodb", dynamo.NewStore(
			app.Env().String("DYNAMO_WORKFLOWS_TABLE", "workflows"),
		))

		return nil
	},
}
```

`WORKFLOW_STORE`がストアを選ぶため、テストはテスト用に選択された`memory`ストアのまま動きます。[パッケージ](packages.md)も、その`Register`メソッドの中で`app.WorkflowStore`を使って同じようにストアを登録します。

<a name="defining-workflows"></a>
## ワークフローの定義

[ジョブ](queues.md#creating-jobs)と同じく、ワークフローはフィールドが入力となる構造体です。その`Handle`メソッドが処理を行います。各ワークフローを`workflows`ディレクトリ内の専用ファイルに置き、その値を`workflows.All`に登録してください。

`Handle`は`*workflow.Run`を受け取り、そのメソッドがワークフローの永続的な操作（ステップ、スリープ、待機）です。このメソッドはエラー、または値とエラーを返します。返した値は実行の出力であり、[`workflow.Find`](#inspecting-and-cancelling-runs)と`workflow:show`が表示します。返したエラーは実行を失敗させます。

Laravelは実行の開始時にワークフローのフィールドをJSONとしてエンコードし、進行のたびにデコードするため、フィールドには`json`タグを付け、IDのような単純なデータに保ってください。ステップの内部では、ステップの`ctx`を介してサービスやデータベースを読み取ります。例えば`services.From(ctx)`です。例えば、注文を請求し、領収書をメールで送り、その領収書を実行の出力として返す完全なワークフローファイルは次のとおりです。

```go
// workflows/checkout.go
package workflows

import (
	"context"

	"go.laravel.com/mail"
	"go.laravel.com/model"
	"go.laravel.com/workflow"

	"app/mails"
	"app/models"
	"app/services"
)

type Receipt struct {
	ChargeID string `json:"charge_id"`
}

type Checkout struct {
	OrderID int64 `json:"order_id"`
}

func (c Checkout) Handle(run *workflow.Run) (Receipt, error) {
	receipt, err := run.Step("charge card", c.chargeCard)
	if err != nil {
		return Receipt{}, err
	}

	if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
		return Receipt{}, err
	}

	return receipt, nil
}

func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return Receipt{}, err
	}

	chargeID, err := services.From(ctx).Billing.Charge(ctx, order)
	if err != nil {
		return Receipt{}, err
	}

	return Receipt{ChargeID: chargeID}, nil
}

func (c Checkout) sendReceipt(receipt Receipt) func(context.Context) error {
	return func(ctx context.Context) error {
		order, err := model.Find[models.Order](ctx, c.OrderID)
		if err != nil {
			return err
		}

		return mail.To(mail.Addr(order.Email)).Send(ctx, mails.OrderReceipt{
			Order:    order,
			ChargeID: receipt.ChargeID,
		})
	}
}
```

Laravelはパッケージパスと型（例えば`app/workflows.Checkout`）に基づいてワークフローに名前を付け、その名前を各実行とともに保存します。型の名前を変更したり移動したりすると、実行は何も応答しない名前のままになります。そのため、移動する可能性のあるワークフローには`WorkflowName`メソッドを与えてください。ワークフローのジョブを専用のキューに送るには、`WorkflowOptions`メソッドも追加します。

```go
func (Checkout) WorkflowName() string {
	return "orders.checkout"
}

func (Checkout) WorkflowOptions() workflow.Options {
	return workflow.Options{Queue: "workflows"}
}
```

ワークフローは`Failed`メソッドを持つこともでき、Laravelは実行が恒久的に失敗した後に一度だけ呼び出します。例えば注文を失敗としてマークし、サポートチームが気づけるようにするためです。

```go
func (c Checkout) Failed(ctx context.Context, err error) error {
	_, updateErr := db.Table("orders").
		WhereEq("id", c.OrderID).
		Update(ctx, db.Values{"status": "failed"})

	return updateErr
}
```

`Failed`が返したエラーは、Laravelが[エラー報告](errors.md)へ報告します。1つのワークフローではなく、失敗したすべての実行に対して処理を行いたい場合は、[`workflow.RunFailed`](#events)をリッスンしてください。

<a name="starting-runs"></a>
## 実行の開始

実行を開始するには、ジョブをディスパッチするのと同じように、ワークフローを`workflow.Start`に渡します。`Start`は実行を保存し、最初の進行をキューに入れ、実行のIDを返します。

```go
package registration

import (
	"go.laravel.com/web"
	"go.laravel.com/workflow"

	"app/models"
	"app/workflows"
)

func Store(r *web.Request) *web.Response {
	user := models.CurrentUser(r)
	if _, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/dashboard")
}
```

実行のジョブを特定のキュー接続やキューに送ったり、実行の開始を遅延させたりできます。開始時に選択した接続とキューは、実行の存続期間全体に適用されます。

```go
id, err := workflow.OnConnection("redis").
	OnQueue("workflows").
	Delay(time.Hour).
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

チームのトライアル終了時のように、決められた時刻に実行を開始するには`DelayUntil`を使用します。

```go
id, err := workflow.DelayUntil(team.TrialEndsAt).
	Start(r, workflows.ConvertTrial{TeamID: team.ID})
```

`db.Transaction`の内側で開始した実行はトランザクションのコミットを待ち、ロールバックされた場合はまったく開始しません。[ジョブのディスパッチ](queues.md#jobs-and-database-transactions)と同じです。Laravelはまた、アクティブなテナントなどリクエストの[コンテキスト値](context.md#adding-to-the-context)を保持し、実行の進行のたびに復元します。

<a name="starting-a-run-once"></a>
### 実行を一度だけ開始する

フォームが2回送信されたり、Webhookが2回配信されたりすると、同じワークフローが2回開始される可能性があります。2つ目の実行を防ぐには、キーを添えて`workflow.StartOnce`で開始します。未完了の実行がすでにそのキーを保持している場合、`StartOnce`は何も保存せず、その実行を返します。

```go
func Submit(r *web.Request) *web.Response {
	expenseID, err := r.PathInt("expense")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	key := fmt.Sprintf("expenses.%d", expenseID)

	started, err := workflow.StartOnce(r, key, workflows.ApproveExpense{ExpenseID: expenseID})
	if err != nil {
		return web.Fail(err)
	}
	if started.Outcome == workflow.StartedExisting {
		slog.InfoContext(r, "The expense is already waiting for approval.", "run", started.ID)
	}

	return web.Redirect("/expenses")
}
```

`started.Outcome`は`workflow.StartedNew`か`workflow.StartedExisting`で、`started.ID`は新しい実行のID、またはキーを保持している実行のIDです。実行は完了、失敗、またはキャンセルされるとキーを手放すため、却下された後に経費をもう一度送信すると新しい実行が開始されます。`db.Transaction`の内側では、`StartOnce`は`workflow.StartedOnCommit`を返し、トランザクションのコミット時にキーを確認します。

<a name="attributes"></a>
### 属性

属性は実行に付ける短いラベルで、テナントや現在の段階などです。`workflow:list --attribute`で属性による実行の選択ができ、`workflow:show`と`RunInfo.Attributes`で確認できます。実行の開始時に属性を与えるには`workflow.Attribute`を使用します。

```go
id, err := workflow.Attribute("tenant", "acme").
	Attribute("plan", "pro").
	Start(r, workflows.OnboardUser{UserID: user.ID})
```

実行が進むにつれて属性を変更することもでき、そうすればアプリケーションを運用する人はステップを読まなくても実行がどの段階にあるか分かります。同じ属性をもう一度設定すると値が置き換わります。

```go
if _, err := run.Step("charge card", c.chargeCard); err != nil {
	return err
}
run.SetAttribute("phase", "shipping")
```

Laravelはスリープ、待機、完了、失敗のいずれかで進行が終わるたびに属性を保存します。属性値は実行を保持する限り実行とともに残るため、短く、機密データを含めないものにしてください。

<a name="deleting-a-runs-data"></a>
### 実行のデータを削除する

実行は`workflow:prune`が削除するまで、入力、各ステップの出力、および自身の出力を保持します。銀行口座の情報のような機密データを扱うワークフローでは、実行を`PurgeWhenFinished`で開始してください。実行が完了、失敗、またはキャンセルされるとすぐにそのデータを削除します。

```go
id, err := workflow.PurgeWhenFinished().
	Start(r, workflows.VerifyBankAccount{AccountID: account.ID})
```

実行はID、ステータス、属性、およびステップの名前と時刻を保持するため、`workflow:list`と`workflow:show`には引き続き表示され、入力の代わりに`<data deleted>`が表示されます。その`RunInfo.Purged`は`true`で`Output`は空なので、必要な出力はステップの内側で保存してください。データが消去された失敗済みの実行は再試行できません。

<a name="steps"></a>
## ステップ

`run.Step`は関数を一度実行し、返り値をステップ名の下に保存します。以降の進行では、`Step`は関数を再度呼び出さずに保存済みの値を返します。関数は独自の`ctx`を受け取り、値とエラーを返すため、ワークフローのメソッドでもインライン関数でも構いません。

```go
receipt, err := run.Step("charge card", c.chargeCard)
if err != nil {
	return err
}

total, err := run.Step("total the order", func(ctx context.Context) (int64, error) {
	order, err := model.Find[models.Order](ctx, c.OrderID)
	if err != nil {
		return 0, err
	}

	return order.Total, nil
})
```

値は最初の進行も含め、毎回JSONを経由するため、`json`タグを持つ構造体のように、JSONへのエンコードとデコードを経ても失われない型を返してください。エラーだけを返すステップには`run.Do`を使用します。

```go
if err := run.Do("send receipt", c.sendReceipt(receipt)); err != nil {
	return err
}
```

ステップ名は進行をまたいで保存済みの結果を識別し、`workflow:show`に表示され、テストでステップの出力を差し替えることを可能にします。各名前は1つの実行内で一意でなければならないため、ループ内でステップを呼び出すときはインデックスやキーを含めてください。

```go
for _, day := range []int{1, 3, 7} {
	if err := run.Sleep(time.Duration(day) * 24 * time.Hour); err != nil {
		return err
	}
	if err := run.Do(fmt.Sprintf("send reminder %d", day), o.sendReminder(day)); err != nil {
		return err
	}
}
```

<a name="retries-and-timeouts"></a>
### 再試行とタイムアウト

デフォルトでは、Laravelは失敗したステップを最大3回試行します。2回目の試行の前に10秒、3回目の前に1分待ち、panicも失敗した試行として数えられます。ステップの試行回数、バックオフ、1回の試行が実行できる時間を変更できます。

```go
receipt, err := run.Step("charge card", c.chargeCard,
	workflow.Tries(5),
	workflow.Backoff(10*time.Second, time.Minute, 10*time.Minute),
	workflow.Timeout(30*time.Second),
)
```

実行は各バックオフの間中断されるため、待っている間ワーカが占有されることはありません。バックオフの待ち時間が尽きた場合は、最後のものが繰り返されます。タイムアウトを過ぎた試行は失敗し、その`ctx`は終了します。

再試行すべき時期を伝えてくれるサービスもあります。例えば`429`応答に`Retry-After`ヘッダを持つAPIです。ステップのバックオフの代わりにその時間待つには、エラーを`workflow.RetryAfter`で、または時刻を添えて`workflow.RetryAt`で返します。その試行はステップの試行回数として数えられます。

```go
func (s SyncContacts) syncContacts(ctx context.Context) error {
	res, err := httpclient.Post(ctx, "https://crm.example.com/contacts/sync")
	if err != nil {
		return err
	}
	if wait, ok := res.RetryAfter(ctx); ok {
		return workflow.RetryAfter(wait, errors.New("the CRM is busy"))
	}

	return res.EnsureSuccessful()
}
```

`res.RetryAfter`は、`Retry-After`ヘッダを持つ`429`または`503`応答の場合にのみ待ち時間を報告します。それ以外の失敗した応答は`EnsureSuccessful`を通じて試行を失敗させ、ステップはバックオフの後に再試行します。

ステップの処理が終わってからLaravelがその結果を保存する前にワーカがクラッシュすると、ステップは再び実行されるため、ステップは繰り返しても安全にしてください。ステップの内部では、`workflow.CurrentStep(ctx)`が進行中の試行を返します。その`Key`は実行のIDとステップ名を組み合わせたもので、試行をまたいで同じため、再試行で二重請求が起きないよう決済プロバイダに冪等キーとして渡せます。

```go
func (c Checkout) chargeCard(ctx context.Context) (Receipt, error) {
	res, err := httpclient.Header("Idempotency-Key", workflow.CurrentStep(ctx).Key).
		JSON(map[string]int64{"order_id": c.OrderID}).
		EnsureSuccessful().
		Post(ctx, "https://payments.example.com/charges")
	if err != nil {
		return Receipt{}, err
	}

	return res.JSON[Receipt]()
}
```

`CurrentStep(ctx).Number`は試行の番号で、1から始まります。これを確認して、ステップが最後の試行で異なる動作をするようにできます。

<a name="permanent-step-failures"></a>
### ステップの恒久的な失敗

再試行しても消えないエラーもあります。例えば銀行が拒否したカードです。ステップを即座に失敗させるには、エラーを`workflow.Fatal`で返します。

```go
receipt, err := gateway.Charge(ctx, c.OrderID)
if errors.Is(err, gateway.ErrDeclined) {
	return Receipt{}, workflow.Fatal(err)
}
```

ステップが試行回数を使い切るか、`Fatal`エラーを返すと、`Step`は`*workflow.StepFailedError`を返します。これはステップ名と最後のエラーを保持します。`Handle`からそれを返すと実行が失敗します。以降の進行では常に、ステップは同じエラーを返すため、それを確認するコードは毎回同じ分岐をたどります。

これにより、補償用のステップを普通のGoで書けます。例えば旅行予約のワークフローでは、ホテルの予約が失敗したときにフライトをキャンセルするかもしれません。

```go
flight, err := run.Step("book flight", t.bookFlight)
if err != nil {
	return err
}
if _, err := run.Step("book hotel", t.bookHotel); err != nil {
	if cancelErr := run.Do("cancel flight", t.cancelFlight(flight)); cancelErr != nil {
		return cancelErr
	}

	return err
}
```

`"cancel flight"`は通常のステップなので、Laravelは`"book flight"`や`"book hotel"`と同じように再試行し、結果を保存します。

<a name="parallel-steps"></a>
### 並列ステップ

`run.Go`はステップを独自のゴルーチンで実行するため、複数のステップが現在のワーカ上で同時に実行されます。タスクを返し、そのタスクの`Wait`がステップの返り値を返します。

```go
projects := run.Go("count projects", o.countProjects)
teammates := run.Go("count teammates", o.countTeammates)

p, err := projects.Wait()
if err != nil {
	return err
}
t, err := teammates.Wait()
if err != nil {
	return err
}
```

次の操作の前に、すべてのタスクを待ってください。あるタスクのステップが再試行のために待つ必要がある場合、他のタスクが終わった時点で実行は中断され、それらの結果は次の進行のために保持されます。

処理を多くのキューワーカに広げてすべてを待つには、ステップの中で[ジョブバッチ](queues.md#job-batches)をディスパッチし、バッチの`Then`コールバックが[再開](#waiting-and-resuming)するトークンを待ちます。Laravelはそのコールバックをキューに入れられたジョブとして実行するため、その型を`jobs.All`に列挙してください。

```go
// jobs/import_finished.go
type ImportFinished struct {
	Token workflow.Token[bool] `json:"token"`
}

func (c ImportFinished) Then(ctx context.Context, batch *queue.Batch) error {
	_, err := workflow.Resume(ctx, c.Token, true)

	return err
}
```

```go
func (i ImportContacts) Handle(run *workflow.Run) error {
	token := workflow.Token[bool](fmt.Sprintf("imports.%d.done", i.ImportID))

	if err := run.Do("dispatch batch", func(ctx context.Context) error {
		chunks := make([]jobs.ImportCSV, len(i.Chunks))
		for n, rows := range i.Chunks {
			chunks[n] = jobs.ImportCSV{Rows: rows}
		}
		_, err := queue.NewBatch(chunks).
			Then(jobs.ImportFinished{Token: token}).
			Dispatch(ctx)

		return err
	}); err != nil {
		return err
	}
	if _, err := run.WaitFor(token); err != nil {
		return err
	}

	return run.Do("mark import complete", i.markComplete)
}
```

<a name="rules-for-handle"></a>
## `Handle`のルール

`Handle`は進行のたびに先頭から実行されるため、同じ地点に到達するたびに同じ経路をたどらなければなりません。Laravelは確認できることを確認し、ルールの名前を示すエラーで実行を失敗させます。

- **すべてのI/Oはステップの内側で行う。** ステップの外でのクエリやHTTP呼び出しは、次の進行で異なるものを返す可能性があります。
- **分岐はワークフローのフィールドと、ステップ、スリープ、待機が返した値だけで行う。** 時刻や乱数はステップの内側で読む。`run.ID()`と`run.StartedAt()`は進行のたびに同じ値を返すので、どこで使ってもかまいません。
- **各ステップとスリープには独自の名前を与え、各トークンは一度だけ待つ。** ステップ名や待機のトークンを使い回すと実行が失敗し、1つのトークンの受信箱を2つの受信箱で読む場合も同様です。
- **ゴルーチンでステップを実行するのは`run.Go`を通じてのみとし、スリープしたりトークンを生成したりする前に各タスクを待つ。** タスクが未完了のまま無名のスリープを行ったり`run.NewToken`を呼び出したりすると実行が失敗します。その番号が次の進行で変わる可能性があるためです。

操作が実行を中断したとき、それは返らず、その進行ではそれ以降のコードは実行されません。`Handle`内のdeferされた関数は実行されるため、メール送信のように一度だけ行うべき処理をdeferしないでください。

<a name="changing-a-workflow-with-runs-in-flight"></a>
### 実行が進行中の状態でワークフローを変更する

ワークフローは何日もスリープしたり待機したりするため、一部の実行が進行中のままワークフローの変更をデプロイすることがよくあります。スリープしていた実行が目覚めると、ワーカは新しい`Handle`を実行し、各ステップを名前で実行が保存したステップと照合します。ステップの追加と削除は安全ですが、ステップの名前変更や返り値の変更には注意が必要です。

| 変更 | 進行中の実行への影響 |
| --- | --- |
| ステップを追加する | 実行はそのステップに到達した時点で新しいステップを実行します。 |
| ステップを削除する | 実行はそのステップの保存済みの結果を無視します。 |
| ステップの名前を変更する | 実行は新しい名前でそのステップを再び実行します。そのため副作用があるステップの名前は変更しないでください。 |
| ステップの型を変更する | 保存されたJSONが新しい型としてデコードできる場合を除き、実行はステップ名を示して失敗します。 |
| フローを書き直す | 新しいワークフロー型を書き、古い型はその実行が終わるまで残します。 |

<a name="sleeping"></a>
## スリープ

`run.Sleep`を呼び出して実行をしばらく中断するか、`run.SleepUntil`で指定時刻まで中断します。Laravelは実行のスリープに到達順で番号を付けるため、`workflow:show`はそれらを`sleep 1`、`sleep 2`のように表示します。代わりに`workflow.Named`でスリープに名前を付けることもできます。

```go
if err := run.Sleep(3 * 24 * time.Hour); err != nil {
	return err
}
if err := run.Sleep(time.Hour, workflow.Named("trial grace period")); err != nil {
	return err
}
if err := run.SleepUntil(t.TrialEndsAt); err != nil {
	return err
}
```

スリープは遅延されたキュージョブなので、ジョブを遅延できるキュー接続が必要です。SQS FIFOキューは遅延できず、`sync`接続はディスパッチされた時点で各ジョブを実行するため、その接続上の実行は最初のスリープで止まり、テストか`workflow:recover`が進めるまで止まったままになります。

<a name="waiting-and-resuming"></a>
## 待機と再開

ワークフローの中には、人や別のサービスの応答を待つものがあります。例えば経費を承認するマネージャです。`run.WaitFor`は、アプリケーションの別の部分が`workflow.Resume`で実行のトークンに値を与えるまで実行を中断します。例えば、次のワークフローはマネージャの判断を待ちます。

```go
// workflows/approve_expense.go
package workflows

import (
	"fmt"

	"go.laravel.com/workflow"
)

type Decision string

const (
	Approved Decision = "approved"
	Rejected Decision = "rejected"
)

type ApproveExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func (a ApproveExpense) Handle(run *workflow.Run) error {
	if err := run.Do("ask the manager", a.askManager); err != nil {
		return err
	}
	token := workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", a.ExpenseID))
	decision, err := run.WaitFor(token)
	if err != nil {
		return err
	}
	if decision == Approved {
		return run.Do("pay out", a.payOut)
	}

	return run.Do("notify the employee", a.notifyRejected)
}
```

実行が`WaitFor`に到達すると、`expenses.42.decision`を取得して、実行が完了、失敗、またはキャンセルされるまでトークンを所有します。この例では、マネージャへのメールは、ハンドラが実行を再開するルートにリンクしています。

```go
func Approve(r *web.Request) *web.Response {
	token := workflow.Token[workflows.Decision](
		"expenses." + r.PathValue("expense") + ".decision",
	)
	resumed, err := workflow.Resume(r, token, workflows.Approved)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Redirect("/expenses").With(
			"status",
			"This expense was already decided.",
		)
	}

	return web.Redirect("/expenses")
}
```

`workflow.Resume`は、未完了の実行がトークンを所有していて値を受け取ると`workflow.ResumeDelivered`を返します。未完了の実行がトークンを所有していない場合、Laravelは何も保存せずに`workflow.ResumeNotFound`を返すため、すでに判断された経費への2回目のクリックが後の実行に影響することはありません。`db.Transaction`の内側では、`Resume`はトランザクションのコミットを待ち、`workflow.ResumeOnCommit`を返します。

トークンは識別子であり、秘密ではありません。そのルートに到達できる人は誰でも実行を再開できるため、ルートを[ポリシー](authorization.md)（例えば署名済みのユーザーがその経費を管理していることを確認する）または[署名付きURL](urls.md#signed-urls)で保護してください。

`expenses.42.decision`のようなトークンは、現在それを所有している未完了の実行を対象にするため、古いタブで開きっぱなしになった承認ページがより新しい実行を決定してしまう可能性があります。ページが自分を描画した実行だけを再開すべき場合は、トークンに実行のIDを含め、そのトークンをページのフォームやリンクで渡します（[再開URL](#resume-urls)はトークンを自動的に運びます）。

```go
token := workflow.Token[Decision](
	fmt.Sprintf("expenses.%d.decision.%s", a.ExpenseID, run.ID()),
)
decision, err := run.WaitFor(token)
```

あるトークンを同時に所有できる未完了の実行は1つだけです。2つ目の実行が、別の未完了の実行がすでに所有しているトークンを待つと、その2つ目の実行は所有者を示すエラーで失敗します。トークンにはレコードのIDを含め、レコードが同時に未完了の実行を最大1つだけ持つべき場合は[`StartOnce`](#starting-a-run-once)を使用してください。

しばらくしたら待機をやめたい場合は、タイムアウトを添えて`run.WaitWithin`を使用します。再開が届く前に時間が経過すると`false`を報告します。

```go
decision, decided, err := run.WaitWithin(token, 3*24*time.Hour)
if err != nil {
	return err
}
if !decided {
	return run.Do("escalate", a.escalate)
}
```

再開する前にトークンを待っている実行を調べるには（例えば属性を読むため）、`workflow.WaitingFor`を呼び出します。トークンを現在待っている実行がない場合に`false`を報告します。これはトークンを[取得](#early-resumes)したがまだ待機に到達していない実行も含みます。

```go
run, found, err := workflow.WaitingFor(r, token)
if err != nil {
	return web.Fail(err)
}
if !found {
	return web.Abort(http.StatusNotFound)
}
// 再開する前にrun.Attributesを確認する
```

<a name="early-resumes"></a>
### 早期再開

再開が実行の待機に到達する前に届くことがあります。例えば、ステップが決済プロバイダにカードの請求を依頼し、そのプロバイダのWebhookが、ステップが終わり実行が`WaitFor`に到達する前にアプリケーションへ到達する場合です。まだどの実行もトークンを所有していないため、`workflow.Resume`は`workflow.ResumeNotFound`を返します。

早期の再開を取り込むには、実行を開始するときに`workflow.ClaimToken`でトークンを取得します。実行はただちにトークンを所有し、`WaitFor`に到達する前に送られた値は到着順にキューに入れられます。

```go
id, err := workflow.ClaimToken(workflows.ChargedFor(order.ID)).
	Start(r, workflows.ChargeOrder{OrderID: order.ID})
```

別の未完了の実行がすでにトークンを所有している場合、実行の開始は`*workflow.TokenOwnedError`で失敗します。実行が待つ各トークンに対して`ClaimToken`をチェインできます。

実行の開始時にトークンが分からない場合は、`workflow.Resume`が`workflow.ResumeNotFound`を返したときにWebhookへ非`2xx`のステータスで応答し、実行が待機中になったらプロバイダが再試行するようにします。[Webhook URL](#webhook-urls)は`404 Not Found`を自動的に返します。自分のルートでは結果を確認します。

```go
func Charged(r *web.Request) *web.Response {
	charge, err := r.JSON[workflows.Charge]()
	if err != nil {
		return web.Fail(err)
	}
	orderID, err := r.PathInt("order")
	if err != nil {
		return web.Abort(http.StatusNotFound)
	}
	resumed, err := workflow.Resume(r, workflows.ChargedFor(orderID), charge)
	if err != nil {
		return web.Fail(err)
	}
	if resumed == workflow.ResumeNotFound {
		return web.Abort(http.StatusNotFound)
	}

	return web.NoContent().WithStatus(http.StatusAccepted)
}
```

<a name="typed-tokens"></a>
### 型付きトークン

`workflow.Token[T]`は文字列であり、同時にその値の型も示します。ワークフローとそれを再開するハンドラが1つのトークンを共有するため、コンパイラはハンドラが`Decision`を送ることを確認し、実行が値をデコードするときに何かが失敗することはありません。トークンを返す関数を定義し、両方からそれを呼び出します。

```go
func DecisionFor(expenseID int64) workflow.Token[Decision] {
	return workflow.Token[Decision](fmt.Sprintf("expenses.%d.decision", expenseID))
}
```

```go
// ワークフロー内で
decision, err := run.WaitFor(DecisionFor(a.ExpenseID))

// ルートのハンドラ内で
_, err := workflow.Resume(r, workflows.DecisionFor(expenseID), workflows.Approved)
```

トークンは文字列なので、モデルやワークフローの構造体が保持できます。

自分のコードのどこもトークンを知る必要がない場合（例えば、[再開URL](#resume-urls)だけが到達する待機の場合）、`run.NewToken`が実行のIDからトークンを生成します。

```go
decision := run.NewToken[Decision]()
```

<a name="resume-urls"></a>
### 再開URL

上記の`Approve`ハンドラのように、ワークフローを再開するためだけに存在するルートがある場合、Laravelは実行を再開する署名付きURLを作成できます。

`workflow.ResumeURL`は、メール内の「Approve」ボタンのように、固定の値で実行を再開する署名付きリンクを返します。URLはメールを送るステップの内側で組み立ててください。

```go
token := DecisionFor(a.ExpenseID)

if err := run.Do("email the manager", func(ctx context.Context) error {
	approve, err := workflow.ResumeURL(
		ctx,
		token,
		Approved,
		workflow.Expires(3*24*time.Hour),
	)
	if err != nil {
		return err
	}

	return mail.To(mail.Addr(a.ManagerEmail)).Send(ctx, mails.ApproveExpense{ApproveURL: approve})
}); err != nil {
	return err
}
decision, err := run.WaitFor(token)
```

URLは`GET`と`POST`のリクエストに`202 Accepted`で応答し、未完了の実行がトークンを所有していない場合は`404 Not Found`を返します。`HEAD`リクエストは何も再開しないため、リンクチェッカが経費を承認することはできず、無効または期限切れの署名を伴うリクエストは`403`を受け取ります。

<a name="webhook-urls"></a>
#### Webhook URL

`workflow.WebhookURL`は、別のサービスがJSONをPOSTしてよい署名付きURLを返し、実行はリクエストの本文をその値として受け取ります。例えば、このステップは領収書をスキャンサービスにコールバックURLとともに送信し、ワークフローはスキャナが領収書の合計をPOSTし返すのを待ちます。

```go
type Scan struct {
	TotalCents int64 `json:"total_cents"`
}
```

```go
token := workflow.Token[Scan](fmt.Sprintf("expenses.%d.scan", a.ExpenseID))

if err := run.Do("request receipt scan", func(ctx context.Context) error {
	callback, err := workflow.WebhookURL(ctx, token)
	if err != nil {
		return err
	}
	_, err = httpclient.JSON(map[string]string{
		"receipt_url":  a.ReceiptURL,
		"callback_url": callback,
	}).
		EnsureSuccessful().
		Post(ctx, "https://scanner.example.com/scans")

	return err
}); err != nil {
	return err
}
scan, err := run.WaitFor(token)
```

本文がJSONでないリクエストは`400`を受け取り、実行は待機を続けます。実行は次の進行時に本文をトークンの型としてデコードし、本文がデコードできなければ失敗します。

<a name="customizing-the-resume-response"></a>
#### レスポンスのカスタマイズ

`202 Accepted`の代わりに自分のページで応答するには（例えば「ありがとうございます。経費は承認されました」というビュー）、`workflow.Through`でURLを自分のルートの1つに向け、ルートのパラメータを名前と値として与えます。そのルートのハンドラは、署名を確認して値を返す`workflow.Accept`で実行を再開します。

```go
approve, err := workflow.ResumeURL(ctx, token, Approved,
	workflow.Expires(3*24*time.Hour),
	workflow.Through("expenses.decided", "expense", a.ExpenseID),
)
```

```go
// routes/web.go
route.Get("/expenses/{expense}/decided", expenses.Decided).Name("expenses.decided")
```

```go
func Decided(r *web.Request) *web.Response {
	resume, err := workflow.Accept[workflows.Decision](r)
	if err != nil {
		return web.Fail(err)
	}

	return web.View("expenses.decided", map[string]any{
		"expense":        r.PathValue("expense"),
		"approved":       resume.Value == workflows.Approved,
		"alreadyDecided": resume.Outcome == workflow.ResumeNotFound,
	})
}
```

`Accept`は、署名が無効または期限切れのときに`403`で応答するエラーを返すため、`web.Fail`が正しい応答を送ります。`resume.Outcome`は、未完了の実行がトークンを所有していないときに`workflow.ResumeNotFound`です（例えば、実行が終わった後にマネージャがリンクをもう一度クリックした場合）。ルートのミドルウェアはハンドラより前に実行されるため、ルートに`Authenticate`を置けば署名済みのユーザーだけが実行を再開できます。

署名が証明するのは、そのURLをアプリケーションが作ったことだけで、誰が開いたかではありません。そのためリンクを持つ人は誰でも実行を再開できます。メールプロバイダのリンクスキャナも含みます。機密性の高い承認では、ルートを`Authenticate`の背後に置くか、フォームが`workflow.Resume`を呼ぶページへリンクしてください。

<a name="inboxes"></a>
### 受信箱

`run.WaitFor`は1つの値を待ちます。投票や返信のように、時間をかけて多くの値を受け取るには、`run.Inbox`でそのトークンの受信箱を開きます。受信箱の`Next`を呼ぶたびに、次の値が届くまで実行が中断され、値は到着した順に返されます。

例えば、高額な経費は2人のマネージャの承認を必要とするかもしれません。このワークフローは承認者に依頼し、その投票を読み取ります。誰かが反対票を投じた時点で経費を却下し、異なる2人のマネージャが賛成票を投じたら承認し、投票がないまま5日経過したら期限切れにします。

```go
type Vote struct {
	ApproverID int64 `json:"approver_id"`
	Approve    bool  `json:"approve"`
}

type Outcome string

type ApproveLargeExpense struct {
	ExpenseID int64 `json:"expense_id"`
}

func VotesFor(expenseID int64) workflow.Token[Vote] {
	return workflow.Token[Vote](fmt.Sprintf("expenses.%d.votes", expenseID))
}

func (a ApproveLargeExpense) Handle(run *workflow.Run) (Outcome, error) {
	if err := run.Do("ask the approvers", a.askApprovers); err != nil {
		return "", err
	}

	votes := run.Inbox(VotesFor(a.ExpenseID))
	approvers := map[int64]bool{}
	for len(approvers) < 2 {
		vote, ok, err := votes.NextWithin(5 * 24 * time.Hour)
		switch {
		case err != nil:
			return "", err
		case !ok:
			return "expired", nil
		case !vote.Approve:
			return "rejected", nil
		}
		approvers[vote.ApproverID] = true
	}

	return "approved", nil
}
```

各投票は、単一の待機の値と同じように、受信箱のトークンで`workflow.Resume`を通じて受信箱に届きます。ループは、あなたのコードが返したとき、または5日が経過して`NextWithin`が`false`を報告したときに終わります。

Laravelはタイムアウトした読み取りを記録するため、以降の進行はどれも同じ読み取りでループを離れます。後から投票が届いた場合でも同じです。遅れて届いた投票が失われることはありません。タイムアウトはその読み取りにのみ適用されるため、同じ受信箱で後から`NextWithin`を呼ぶと、その投票は即座に返されます。

受信箱のトークン用に[再開URLとWebhook URL](#resume-urls)を組み立てることもでき、各承認者へのメールに「Approve」と「Reject」のリンクを載せられます。

```go
approve, err := workflow.ResumeURL(
	ctx,
	VotesFor(a.ExpenseID),
	Vote{ApproverID: approver.ID, Approve: true},
)
```

URLへのリクエストはどれも受信箱に別の値を追加するため、リンクを2回クリックした承認者は2回投票します。上記の`approvers`マップのように、値ではなく異なる承認者を数えてください。

最初の`Next`か`NextWithin`は、`WaitFor`と同じように実行のためにトークンを取得し、その後受信箱はトークンに送られたすべての値（実行がステップを実行している間に届く値も含む）を受け取ります。最初の読み取りより前に送られた値を取り込むには、[実行の開始時にトークンを取得](#early-resumes)してください。1つの実行が受信箱を読み取れるのは最大1,000回なので、より長い会話は新しい実行に引き渡してください。

<a name="inspecting-and-cancelling-runs"></a>
## 実行の検査とキャンセル

`workflow.Find`は実行のステータス、各ステップ、および出力またはエラーを返します。`workflow.RunInfo`はJSONとしてエンコードされるため、ハンドラは進捗ページ用にそれを返せます。

```go
func Show(r *web.Request) *web.Response {
	run, found, err := workflow.Find(r, workflow.RunID(r.PathValue("run")))
	if err != nil {
		return web.Fail(err)
	}
	if !found {
		return web.Abort(http.StatusNotFound)
	}

	return web.JSON(run)
}
```

`RunInfo`は実行の`Status`、試行回数と時刻を含む`Steps`、JSONとしての`Output`、`Error`、および`Attributes`を持ちます。その`WaitingFor`メソッドは実行が待つトークンを返し、待機の`StepInfo.TimedOut`はタイムアウトした待機と再開に応答された待機を区別します。

`workflow.Runs`を使って最近の実行をすべて新しい順に読めます。デフォルトではLaravelは最大50件の一致を返します。件数を増減するには`Limit`を設定します。例えばこのハンドラは、あるテナントの直近10件の失敗したチェックアウトを返します。

```go
func FailedCheckouts(r *web.Request) *web.Response {
	runs, err := workflow.Runs(r, workflow.Filter{
		Workflow:   "orders.checkout",
		Status:     workflow.Failed,
		Attributes: map[string]string{"tenant": "acme"},
		Limit:      10,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(runs)
}
```

各`workflow.RunSummary`には、実行のID、ワークフロー名、ステータス、属性、タイムスタンプが含まれます。詳細が必要なときは、そのIDを`workflow.Find`に渡します。

実行を止めるには`workflow.Cancel`を呼び出します。`workflow:cancel`も同じものを呼び出します。実行中のステップは完了し、その後にステップは開始されません。Laravelは与えた理由とともに`workflow.RunCancelled`をディスパッチし、その理由は`workflow:show`と`RunInfo.Error`にも表示されます。

```go
cancelled, err := workflow.Cancel(ctx, id, "the customer closed their account")
```

`Cancel`は実行が存在しないか、すでに終了している場合に`false`を報告します。

サービス障害の間に失敗した実行は、サービスが復旧してから再試行できます。`workflow.Retry`は実行を再びキューに入れ、完了したステップの結果を再利用し、失敗したステップの試行回数をリセットします。

```go
func Retry(r *web.Request) *web.Response {
	retried, err := workflow.Retry(r, workflow.RunID(r.PathValue("run")))
	if err != nil {
		return web.Fail(err)
	}
	if !retried {
		return web.Abort(http.StatusConflict)
	}

	return web.NoContent()
}
```

`Retry`は、実行が存在しないか、まだ失敗していないか、Laravelがデータを消去済みの場合に`false`を返します。

各ユーザーのオンボーディング実行のように、後で実行を見つけたりキャンセルしたりするために、モデルに実行のIDを保持できます。マイグレーションでnullableな`onboarding_run_id`カラムを、`uuid`カラムまたは36文字の文字列として追加し、モデルに`*workflow.RunID`フィールドを追加します。

```go
type User struct {
	ID              int64           `db:"id"`
	OnboardingRunID *workflow.RunID `db:"onboarding_run_id"`
}
```

実行を開始するときにIDを保存し、実行が必要なときにそれを読み戻します。

```go
// ワークフローを開始するとき
id, err := workflow.Start(r, workflows.OnboardUser{UserID: user.ID})
if err != nil {
	return web.Fail(err)
}
if err := model.Update(r, user, db.Values{"onboarding_run_id": id}); err != nil {
	return web.Fail(err)
}

// 後で、実行を検査またはキャンセルするとき
if user.OnboardingRunID != nil {
	run, found, err := workflow.Find(r, *user.OnboardingRunID)
}
```

<a name="commands"></a>
### コマンド

| コマンド | 説明 |
| --- | --- |
| `workflow:list` | 実行を新しい順に一覧表示します。`--status failed`、`--name orders.checkout`、`--attribute tenant=acme`で絞り込めます。 |
| `workflow:show ID` | 実行の入力、ステータス、属性、および出力またはエラーと、各ステップの試行回数、所要時間、エラーを表示します。 |
| `workflow:retry ID` | 失敗した実行を、失敗したステップから続行します。それより前のステップは結果を保持し、失敗したステップは試行回数を取り戻します。 |
| `workflow:cancel ID` | 未完了の実行をキャンセルします。理由を伝えるには`--reason`を渡します。 |
| `workflow:recover` | 開始、スリープ、タイムアウト、または再試行の予定が少なくとも15分前に過ぎた実行と、再開されたがまだ続行していない実行をキューに入れます。 |
| `workflow:prune` | 終了してから24時間以上経過した実行を、そのステップと再開値とともに削除します。経過時間は`--hours 72`で変更します。 |

`workflow:list`か`workflow:show`に`--json`を渡すと、スクリプトやダッシュボード用に1行のJSONを出力します。

IDを指定しない場合、`workflow:cancel`は`--status`、`--name`、`--attribute`が選択する未完了の実行を、`--limit`（デフォルトは50）までキャンセルします。キャンセルする前に確認を求めますが、`--force`を渡すと確認しません。

```shell
laravel workflow:cancel --attribute tenant=acme --reason "the tenant closed their account"
```

ウェイクアップは遅延されたキュージョブなので、実行の保存とウェイクアップのキュー投入の間にワーカがクラッシュしたり、キューが誰かによって消去されたりすると、実行が取り残されることがあります。取り残された実行を復旧し、ワークフローテーブルを小さく保つために、`commands/schedule.go`で`workflow:recover`と`workflow:prune`を[スケジュール](scheduling.md)してください。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Command("workflow:recover").EveryFiveMinutes()
	s.Command("workflow:prune").Daily()
}
```

<a name="events"></a>
## イベント

Laravelは実行が終わるときに[イベント](events.md)をディスパッチします。ワークフローが返したときは`workflow.RunCompleted`、実行が恒久的に失敗しその`Failed`メソッドが実行された後は`workflow.RunFailed`、実行がキャンセルされたときはその`Reason`とともに`workflow.RunCancelled`です。Laravelは失敗した実行のエラーを[エラー報告](errors.md)にも報告します。リスナは実行が開始時に持っていた[コンテキスト値](context.md#adding-to-the-context)（アクティブなテナントを含む）を受け取るため、そのログエントリにもそれらが含まれます。

```go
// listeners/log_failed_workflow.go
package listeners

import (
	"context"
	"log/slog"

	"go.laravel.com/workflow"
)

func LogFailedWorkflow(ctx context.Context, e workflow.RunFailed) error {
	slog.ErrorContext(ctx, "A workflow run failed.", "run", e.RunID, "error", e.Err)

	return nil
}
```

実行の進行のたびに、ワークフローにちなんで名付けられた[トレーシング](tracing.md)のスパン（例えば`workflow orders.checkout`）が付き、ステップの試行のたびに子スパン（例えば`step charge card`）が付きます。スパンは実行のID、ステップ名、試行番号を記録します。スパンはその進行または試行が失敗したときに失敗としてマークされます。リクエストが実行を開始または再開すると、それがキューに入れる進行はリクエストのトレースを引き継ぐため、リクエストとそれが引き起こした処理が同じトレースに現れます。

<a name="writing-a-store"></a>
## ストアの実装

DynamoDBのような別のバックエンドに実行を保存するには、`workflow.Store`を実装します。Laravelが実行の再生、ステップの再試行、値のエンコード、ジョブのディスパッチを行うため、ストアは実行の永続化と4つの原子的な操作の調整だけを担当します。4つの操作とは、新しい`workflow.Lease`トークンで実行のリースを取得すること、各トークンを1つの未完了の実行に割り当てること、トークンの所有者が保持する値に番号を付けること、待機と再開を照合することです。進行中の各書き込み（`Record`、`Wait`、`StopWaiting`、`SetAttributes`、`Renew`、`Release`）はその`workflow.Lease`を受け取り、リースがすでにアクティブでない場合は状態を変更せずに`workflow.ErrLeaseLost`を返さなければなりません。未完了の実行がトークンを所有していない場合、`Resume`は何も保存しません。`workflow.Store`のドキュメントが各メソッドの完全な契約を説明しています。

```go
package dynamo

import (
	"context"
	"time"

	"go.laravel.com/workflow"
)

type Store struct {
	table string
	// DynamoDBクライアント
}

func NewStore(table string) *Store {
	return &Store{table: table}
}

func (s *Store) Create(
	ctx context.Context,
	run workflow.NewRun,
) (workflow.RunID, error) {
	// 一意キーやトークンが取られていなければ、実行を保存してそのトークンを取得する
	return "", nil
}

func (s *Store) Claim(
	ctx context.Context,
	id workflow.RunID,
	lease time.Duration,
) (workflow.Claim, error) {
	// 新しいworkflow.Leaseでリースを取得し、実行を返す
	return workflow.Claim{State: workflow.Ended}, nil
}

func (s *Store) Record(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	entry workflow.Entry,
) error {
	// リースがアクティブな間に、ステップ、スリープ、または待機のエントリを保存する
	return nil
}

func (s *Store) Wait(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
	number int,
) (string, bool, error) {
	// リースがアクティブな間に、トークンを取得し、待機を記録し、または値を返す
	return "", false, nil
}

func (s *Store) StopWaiting(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	token string,
) error {
	// リースがアクティブな間に、タイムアウト後にトークンに対する実行の待機をクリアする
	return nil
}

func (s *Store) Resume(
	ctx context.Context,
	token, value string,
) (workflow.RunID, bool, error) {
	// トークンの所有者に値をキューに入れ、所有者がなければ無視する
	return "", false, nil
}

func (s *Store) Waiting(
	ctx context.Context,
	token string,
) (workflow.RunID, bool, error) {
	// 現在トークンを待っている実行を返す
	return "", false, nil
}

func (s *Store) SetAttributes(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	attributes map[string]string,
) error {
	// リースがアクティブな間に、実行の属性を置き換える
	return nil
}

func (s *Store) Renew(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	duration time.Duration,
) error {
	// リースがアクティブな間に、実行のリースを延長する
	return nil
}

func (s *Store) Release(
	ctx context.Context,
	id workflow.RunID,
	lease workflow.Lease,
	outcome workflow.Outcome,
	now time.Time,
) error {
	// リースがアクティブな間に、結果を保存し、リースをクリアし、トークンを解放する
	return nil
}

func (s *Store) Find(
	ctx context.Context,
	id workflow.RunID,
) (workflow.RunRecord, bool, error) {
	// IDで実行を読み込む
	return workflow.RunRecord{}, false, nil
}

func (s *Store) Entries(
	ctx context.Context,
	id workflow.RunID,
) ([]workflow.Entry, error) {
	// 実行のエントリを順番に読み込む
	return nil, nil
}

func (s *Store) List(
	ctx context.Context,
	filter workflow.Filter,
) ([]workflow.RunRecord, error) {
	// 一致する実行を新しい順に返す
	return nil, nil
}

func (s *Store) Cancel(
	ctx context.Context,
	id workflow.RunID,
	reason string,
	now time.Time,
) (bool, error) {
	// 未完了の実行をキャンセルし、その一意キーとトークンを解放する
	return false, nil
}

func (s *Store) Retry(
	ctx context.Context,
	id workflow.RunID,
	now time.Time,
) (bool, error) {
	// 失敗した実行を、失敗したエントリを除いて再び保留状態にする
	return false, nil
}

func (s *Store) Overdue(
	ctx context.Context,
	now time.Time,
) ([]workflow.RunRecord, error) {
	// 期限を過ぎたウェイクアップ、リース、または再開を持つ実行を返す
	return nil, nil
}

func (s *Store) Prune(
	ctx context.Context,
	before time.Time,
) (int64, error) {
	// 締め切り前に終了した実行を、エントリと値とともに削除する
	return 0, nil
}
```

`workflowtest.StoreContract`はストアがその契約を満たすか確認します。空のストアに対してテストで実行します。

```go
func TestDynamoStore(t *testing.T) {
	workflowtest.StoreContract(t, t.Context(), dynamo.NewStore(testTable(t)))
}
```

次にストアを使います。`WORKFLOW_STORE`が名前でそれを指定できるよう、[ストアの選択](#choosing-a-store)で示したように、オプションの`Register`関数（またはパッケージの`Register`メソッド）で`app.WorkflowStore`を使って名前で登録します。

<a name="testing"></a>
## テスト

テストでは、Laravelはデフォルトで`memory`ワークフローストアと`sync`キュー接続を使うため、ワークフローのテストにデータベーステーブルもワーカも必要ありません。

<a name="faking-starts"></a>
### 開始のFake

ハンドラをテストし、それがワークフローを開始したことだけを知りたい場合は`workflowtest.New`を呼び出します。Fakeはアプリケーションが開始した実行を記録し、保存も実行もしません。

```go
func TestRegisteringStartsOnboarding(t *testing.T) {
	client := tests.New(t)
	started := workflowtest.New(client)

	client.Post("/register", url.Values{"email": {"taylor@laravel.com"}}).
		AssertRedirect("/dashboard")

	started.AssertStarted[workflows.OnboardUser]()
	started.AssertStarted(func(w workflows.OnboardUser) bool { return w.UserID == 1 })
}
```

Fakeには`AssertStartedTimes`、`AssertNotStarted`、`AssertNothingStarted`もあります。一部のワークフローだけをFakeにし、残りは開始させるには、`workflowtest.Only`か`workflowtest.Except`を渡します。

<a name="running-a-workflow-in-a-test"></a>
### テストでワークフローを実行する

`workflowtest.Start`は実行を開始し、完了または中断するまで進めます。その後`client.Travel`で時計を進め、実行を目覚めさせるワーカのように実行の`Advance`を呼べます。

```go
func TestOnboardingSendsTipsWhenTheUserHasNoProjects(t *testing.T) {
	client := tests.New(t)
	sent := mailtest.New(client)
	user := client.Create(factories.User)

	run := workflowtest.Start(client, workflows.OnboardUser{UserID: user.ID})

	sent.AssertSent[mails.Welcome]()
	run.AssertSleeping()

	client.Travel(3 * 24 * time.Hour)
	run.Advance()

	sent.AssertSent[mails.GettingStartedTips]()
	run.AssertCompleted()
}
```

実行には`AssertCompletedWith`、`AssertFailed`、`AssertFailedWith`、`AssertCancelled`、`AssertRetrying`、`AssertStepRan`、`AssertStepNotRan`、`AssertStepTries`もあります。どれも実行を返すので、チェインできます。

ステップには名前があるため、テストはステップが呼ぶサービスをFakeにする代わりに、`workflowtest.WithStep`でステップの出力を差し替えられます。

```go
run := workflowtest.Start(client, workflows.Checkout{OrderID: 1},
	workflowtest.WithStep("charge card", workflows.Receipt{ChargeID: "ch_1"}),
)
```

差し替えたステップは0回の試行で完了として記録されるため、`run.AssertStepTries("charge card", 0)`でテストの出力が使われたことを確認できます。

<a name="testing-waits-and-resumes"></a>
### 待機と再開のテスト

ワークフローが`WaitFor`で待つか受信箱を読むときは、`run.AssertWaitingFor`でトークンを確認し、次に値で`run.Resume`を呼び出します。`Resume`はトークンに値を与え、実行を即座に進めます。

```go
func TestApprovedExpensesArePaidOut(t *testing.T) {
	client := tests.New(t)
	token := workflows.DecisionFor(42)

	run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})
	run.AssertWaitingFor(token)

	run.Resume(token, workflows.Approved).AssertStepRan("pay out").AssertCompleted()
}
```

[受信箱](#inboxes)の場合は、値ごとに順番に`run.Resume`を呼び出します。

```go
token := workflows.VotesFor(42)
run := workflowtest.Start(client, workflows.ApproveLargeExpense{ExpenseID: 42})
run.AssertWaitingFor(token)

run.Resume(token, workflows.Vote{ApproverID: 1, Approve: true}).
	AssertWaitingFor(token)
run.Resume(token, workflows.Vote{ApproverID: 2, Approve: true}).
	AssertCompletedWith(workflows.Outcome("approved"))
```

実行が待機に到達する前に届く[早期再開](#early-resumes)をテストするには、`workflowtest.ClaimToken`でテスト実行を開始するときにトークンを取得します。

```go
run := workflowtest.Start(
	client,
	workflows.ChargeOrder{OrderID: 42},
	workflowtest.ClaimToken(workflows.ChargedFor(42)),
)
```

`WaitWithin`がタイムアウトするときの動作をテストするには、タイムアウトを過ぎるまで時計を進め、再開せずに実行を進めます。

```go
run := workflowtest.Start(client, workflows.ApproveExpense{ExpenseID: 42})

client.Travel(4 * 24 * time.Hour)
run.Advance().AssertCompleted()
```
