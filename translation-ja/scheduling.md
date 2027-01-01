# タスクスケジュール

- [イントロダクション](#introduction)
- [スケジュールの定義](#defining-schedules)
    - [コマンドとプログラムのスケジュール](#scheduling-commands-and-programs)
    - [キューに入れたジョブのスケジュール](#scheduling-queued-jobs)
- [スケジューラの実行](#running-the-scheduler)
    - [スケジューラをローカルで実行](#running-the-scheduler-locally)
    - [タスクの一覧表示](#listing-tasks)
- [頻度と制約](#frequencies-and-constraints)
    - [追加の制約](#additional-constraints)
    - [タイムゾーン](#timezones)
- [重複の防止](#preventing-overlap)
- [1つのランナーで実行](#running-on-one-runner)
    - [タスクの命名](#naming-tasks)
- [タスクを順番に実行](#running-tasks-in-order)
- [秒単位のタスク](#sub-minute-tasks)
    - [秒単位のタスクの中断](#interrupting-sub-minute-tasks)
- [タスクの出力](#task-output)
- [タスクフック](#task-hooks)
- [イベント](#events)
- [パッケージからのスケジュール](#scheduling-from-packages)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

アプリケーションの処理には、リクエストに応答する代わりに時刻に従って実行されるものがあります。たとえば、週次ダイジェストの送信や、毎晩古くなったレコードを削除する処理です。以前は、こうしたタスクごとにサーバ上でcronエントリを書いていたかもしれません。それではスケジュールがソース管理の外、サーバ上に置かれ、確認や変更のたびにサーバへログインしなければなりません。

Laravelのスケジューラを使うと、スケジュールをアプリケーションのコード内に、実行するコマンドの隣に定義できます。スケジュールはコードレビューを通り、アプリケーションの残りと一緒にデプロイされます。サーバに必要なcronエントリは、スケジューラを毎分実行する1つだけです。

<a name="defining-schedules"></a>
## スケジュールの定義

新しいアプリケーションは、`commands/schedule.go`の`Schedule`関数でスケジュールを定義します。この関数は`bootstrap/app.go`が`Options.Schedule`としてアプリケーションに渡します。たとえば、次のスケジュールは毎日深夜0時に関数を呼び出してテーブルを整理します。

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", func(ctx context.Context) error {
		_, err := db.Table("recent_users").Delete(ctx)

		return err
	}).Daily()
}
```

`Call`はタスクの名前と実行する関数を受け取ります。名前は`schedule:list`、ログ、およびスケジューラのロックの中でタスクを識別します。関数がエラーを返すかパニックすると、タスクは失敗します。

タスクが実行されるたびに、その関数はアプリケーションを運ぶ独自の`ctx`を受け取ります。その`ctx`を渡すと、データベース、キュー、アプリケーションの[サービス](services.md)に`services.From(ctx)`で到達できます。たとえば、このタスクは請求プロバイダと精算すべき請求書を1時間ごとに同期します。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("sync-invoices", func(ctx context.Context) error {
		return services.From(ctx).Billing.SyncDueInvoices(ctx)
	}).Hourly()
}
```

ここで`Billing`は独自の請求クライアントを表し、`services.New`が`services/services.go`で組み立てます。

`Schedule`関数もコンテキストを受け取るので、スケジュール自体が設定に依存してもかまいません。たとえば、請求が有効なときだけ、請求設定が指定する時刻に請求書を同期するとします。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	billing := services.From(ctx).Billing

	if billing.SyncEnabled {
		s.Call("sync-invoices", billing.SyncDueInvoices).DailyAt(billing.SyncAt)
	}
}
```

Laravel自身の設定も`config.From(ctx)`で取得できます。

<a name="scheduling-commands-and-programs"></a>
### コマンドとプログラムのスケジュール

関数に加えて、独自の[コンソールコマンド](console.md#writing-commands)や他のプログラムをスケジュールできます。`Command`はあなたのコマンドの1つをアプリケーションの新しいプロセスで実行します。コマンドラインは`laravel`の後に打ち込む形で書きます。スケジューラはシェルと同じように行を単語に分割しますが、シェルを起動しないので、`$HOME`や`*`は書かれたとおりにコマンドへ届きます。

```go
s.Command("emails:send Taylor --force").DailyAt("08:00")
```

引数をコードで計算する場合（設定の値など）は、代わりにコマンドラインの後に値を渡します。スケジューラはそれらの引数をそれぞれ与えられたとおりに追加するので、スペース、引用符、`$`のエスケープは不要です。別のプログラムを実行するには、プログラム名とその引数を受け取る`Exec`を使います。

```go
s.Command("backup:run --disk", config.From(ctx).Filesystems.Default).Daily()
s.Exec("node", "scripts/report.js").Hourly()
```

コマンドラインにシェルのパイプやリダイレクトが必要な場合は`Shell`を使います。

```go
s.Shell("node scripts/report.js | gzip > storage/report.gz").Daily()
```

`Shell`には自分で書いたコマンドラインだけを渡し、ユーザー入力を決して渡さないでください。すべてのプロセスはアプリケーションのベースディレクトリで実行されるので、相対パスはそこから始まります。

<a name="scheduling-queued-jobs"></a>
### キューに入れたジョブのスケジュール

スケジュールされた関数は`schedule:run`プロセスの中で実行されるので、デプロイやクラッシュが関数を途中で止められます。数秒より長くかかる作業には、`Job`で[キューに入れたジョブ](queues.md)をスケジュールします。タスクが期限になると、スケジューラはジョブをキューにプッシュし、ワーカが実行します。

```go
s.Job(jobs.SendWeeklyDigest{}).WeeklyOn(time.Monday, "08:00")
```

`OnQueue`と`OnConnection`を使って、ジョブのデフォルトのキューやキュー接続を上書きします。

```go
s.Job(jobs.SendWeeklyDigest{}).
	OnConnection("redis").
	OnQueue("emails").
	WeeklyOn(time.Monday, "08:00")
```

ディスパッチする他のジョブと同様に、ジョブの型を`jobs.All`に列挙します。

<a name="running-the-scheduler"></a>
## スケジューラの実行

`schedule:run`コマンドは、現在の分に期限が来ているすべてのタスクを開始します。サーバでは、ビルドしたバイナリを使って毎分実行するcronエントリを1つ追加します。

```cron
* * * * * cd /path/to/your-app && ./app schedule:run >> /dev/null 2>&1
```

期限のあるタスクは同時に実行され、`schedule:run`はすべてが終わるまで待ってから終了します。タスクが失敗した場合、スケジューラはエラーをログに記録し、他のタスクは実行したままにしてから、ステータス1で終了します。スケジューラは実行しなかった分を取り戻しません（サーバが停止していたときなど）。

> [!NOTE]
> [Laravel Cloud](https://laravel.com/cloud)では、Cloudがアプリケーションのスケジューラを実行するので、cronエントリは不要です。

<a name="running-the-scheduler-locally"></a>
### スケジューラをローカルで実行

通常、ローカルマシンにcronエントリは追加しません。代わりに`schedule:work`を実行します。これは毎分の開始時に期限のあるタスクを実行し、停止するまでその出力を表示します。

```shell
laravel schedule:work
```

<a name="listing-tasks"></a>
### タスクの一覧表示

すべてのタスクをUTCでのスケジュールと次回実行時刻とともに見るには、`schedule:list`を実行します。各タスクの完全なコマンドラインを含めるには`-v`を、他のツールが読める出力には`--json`を使います。

```shell
laravel schedule:list
```

<a name="frequencies-and-constraints"></a>
## 頻度と制約

スケジューラはcron式、曜日、時間帯をUTCで評価します。別の頻度を指定しない限り、タスクは毎分実行されます。次の頻度メソッドのいずれかを選べます。

| メソッド | スケジュール |
| --- | --- |
| `Cron("*/5 8-17 * * MON-FRI")` | カスタムの5フィールドcron式 |
| `EverySecond()`, `EveryFiveSeconds()`, `EveryThirtySeconds()`, and others | 1分間の中で複数回、[秒単位のタスク](#sub-minute-tasks)で説明する |
| `EveryMinute()` | 毎分 |
| `EveryTwoMinutes()`, `EveryFiveMinutes()`, `EveryFifteenMinutes()`, and others | 数分ごと |
| `Hourly()`, `HourlyAt(17)` | 毎時、0分または指定した分 |
| `EveryTwoHours()`, `EverySixHours()`, and others | 数時間ごと、深夜0時から数える |
| `Daily()`, `DailyAt("13:00")` | 毎日、深夜0時または指定した時刻 |
| `TwiceDaily(1, 13)`, `TwiceDailyAt(1, 13, 15)` | 毎日、指定した2つの時間に、0分または指定した分 |
| `Weekly()`, `WeeklyOn(time.Monday, "08:00")` | 日曜の深夜0時、または指定した曜日と時刻 |
| `Monthly()`, `MonthlyOn(4, "15:00")` | 最初の日を深夜0時に、または指定した日と時刻 |
| `DaysOfMonth(1, 10, 20)` | 月の指定した日、深夜0時 |
| `TwiceMonthly(1, 16, "13:00")` | 月のうち2日、指定した時刻 |
| `LastDayOfMonth("15:00")` | 月の最終日、指定した時刻 |
| `Quarterly()`, `QuarterlyOn(4, "14:00")` | 1月、4月、7月、10月の最初の日を深夜0時に、またはそれらの月の指定した日と時刻 |
| `Yearly()`, `YearlyOn(time.June, 1, "17:00")` | 1月1日を深夜0時に、または指定した月、日、時刻 |

`Weekdays`、`Weekends`、または`Mondays`〜`Sundays`で、頻度を特定の曜日に絞れます。`Days(time.Sunday, time.Wednesday)`は指定した曜日を選び、`At("13:00")`は時刻を設定します。このタスクは毎週月曜の13:00に実行されます。

```go
s.Command("reports:generate").Weekly().Mondays().At("13:00")
```

<a name="additional-constraints"></a>
### 追加の制約

タスクを特定の時間にだけ実行したい場合があります。業務時間中にメールを送るなどです。`Between`は時間の範囲内でだけタスクを実行し、`UnlessBetween`はその範囲内でタスクをスキップします。両方のメソッドは終了時刻を含み、範囲は深夜0時をまたげます（たとえば`23:00`から`04:00`）。

```go
s.Command("emails:send").Hourly().Between("08:00", "17:00")
```

`Environments`は`APP_ENV`が設定する[環境](configuration.md#determining-the-current-environment)でだけタスクを実行します。

```go
s.Command("emails:send").Daily().Environments("staging", "production")
```

`When`はあなたの関数が`true`を返すときだけタスクを実行し、`Skip`は関数が`true`を返すときタスクをスキップします。複数の`When`関数を追加した場合、そのすべてが`true`を返すときだけタスクが実行されます。エラーを返す関数はタスクを失敗させます。たとえば、このタスクはクリスマスの日をスキップします。

```go
s.Command("emails:send").Daily().Skip(func(ctx context.Context) (bool, error) {
	_, month, day := date.Now(ctx).UTC().Date()

	return month == time.December && day == 25, nil
})
```

<a name="timezones"></a>
### タイムゾーン

スケジューラはすべての時刻をUTCで評価します。タスクが夏時間の移行をまたいでローカルのタイムゾーンに従う必要がある場合（たとえば1年中シカゴ時間の午前8時にレポートを送る場合）、候補のUTCの時刻を両方スケジュールし、`When`述語でローカルの時を確認します。

```go
chicago, _ := time.LoadLocation("America/Chicago")

s.Command("reports:send").TwiceDaily(13, 14).When(func(ctx context.Context) (bool, error) {
	return date.Now(ctx).In(chicago).Hour() == 8, nil
})
```

<a name="preventing-overlap"></a>
## 重複の防止

デフォルトでは、前回の実行がまだ進行中でもタスクは開始します。前の実行が進行中のあいだその回をスキップするには、`WithoutOverlapping`を使います。

```go
s.Command("emails:send").EveryMinute().WithoutOverlapping()
```

`WithoutOverlapping`はタスクの実行中、[キャッシュ](cache.md)にロックを保持します。`schedule:run`はそれぞれ別のプロセスなので、ロックにはすべてのプロセスが共有するストアが必要です。たとえばロックテーブルを持つ[`database`ストア](cache.md#the-database-store)です。`memory`ストアはロックを1つのプロセス内に保ち、次の分の`schedule:run`からは見えません。`memory`ストアでロックを使うと、`schedule:list`が警告します。

デフォルトのキャッシュストアがすべてのプロセスで共有されるものでない場合、`UseCache`でスケジューラのロックを別のストアに置けます。[`cache.Use`](cache.md#using-several-stores)のストアを渡すと、すべてのタスクのロックがそこへ置かれます。

```go
func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.UseCache(cache.Use("database"))

	s.Command("emails:send").EveryMinute().WithoutOverlapping()
}
```

ロックはクラッシュで残ってもいいよう24時間後に期限切れになります。より短い時間を選ぶには、タスクの最長の実行時間より長い長さで`WithoutOverlappingFor`を使います。

```go
s.Call("prune-recent-users", pruneRecentUsers).EveryMinute().WithoutOverlappingFor(10 * time.Minute)
```

クラッシュがタスクのロックを残した場合、`schedule:clear-cache`コマンドがすべてのタスクの重複ロックを解放します。まだ実行中のタスクのロックも解放するので、クラッシュからの復旧にだけ実行してください。

```shell
laravel schedule:clear-cache
```

<a name="running-on-one-runner"></a>
## 1つのランナーで実行

`schedule:run`が複数のサーバで実行されると、各サーバがすべてのタスクを実行します。たとえば3台のサーバがスケジューラを実行すると、金曜の夕方のレポートは3回生成されます。`OnOneRunner`は毎分、1台のサーバだけがタスクを実行するようにします。

```go
s.Command("reports:generate").Fridays().At("17:00").OnOneRunner()
```

タスクに最初に到達したサーバがその分のロックをキャッシュに取り、他のサーバはタスクをスキップします。すべてのサーバが同じキャッシュストアを共有している必要があるので、[重複の防止](#preventing-overlap)で説明するようにストアを設定します。

`OnOneRunner`は長いタスクが次の分の実行と重なるのを防がないので、実行が1分より長くなる可能性がある場合は`WithoutOverlapping`と組み合わせます。

<a name="naming-tasks"></a>
### タスクの命名

サーバはタスクをその名前、スケジュール、実行するコマンドで認識します。ジョブのタスクはジョブの型にちなんで命名されるので、同じジョブ型を異なる値で複数回スケジュールする場合は、`Name`で各タスクに独自の名前を与えます。そうしないと、サーバはタスクを区別できず、1つだけが実行されます。

```go
s.Job(jobs.SendDigest{Plan: "pro"}).Name("pro-digest").Daily().OnOneRunner()
s.Job(jobs.SendDigest{Plan: "free"}).Name("free-digest").Daily().OnOneRunner()
```

<a name="running-tasks-in-order"></a>
## タスクを順番に実行

期限のあるタスクは定義した順に開始しますが、同時に実行されるので終了の順番は任意です。後ろのタスクが前のタスクの結果を必要とする場合があります。勘定が調整された後にだけ明細を送るなどです。前のタスクに`Blocking`を付けます。すると、その後に定義したタスクがその完了を待ちます。

```go
s.Command("reports:generate").Hourly()
s.Command("accounts:reconcile").Hourly().Blocking()
s.Command("statements:send").Hourly()
```

ここでは`statements:send`が`accounts:reconcile`の完了を待ちますが、`accounts:reconcile`は自分より先に開始した`reports:generate`を待ちません。複数の手順が常に一緒に実行される必要がある場合は、それらを1つの関数かコマンドに入れます。

<a name="sub-minute-tasks"></a>
## 秒単位のタスク

cronは`schedule:run`を最大で1分に1回起動しますが、スケジュールされたタスクは毎秒実行されることもあります。

```go
s.Command("orders:sync").EveryTenSeconds()
```

秒単位のタスクが期限になると、`schedule:run`はその分の残りの間実行を続け、その中でタスクを繰り返します。他の頻度メソッドは引き続き分を選ぶので、`EveryTenSeconds().Weekdays()`は平日にだけ繰り返します。前の実行が進行中のときに繰り返しの期限が来たら、スケジューラはその繰り返しをスキップします。長い作業には[キューに入れたジョブをスケジュールする](#scheduling-queued-jobs)ことで秒単位のタスクを短く保ち、複数のサーバがスケジューラを実行するときは[`OnOneRunner`](#running-on-one-runner)を使います。

各サーバプロセス内で繰り返す作業（メモリにバッファしたカウントのフラッシュなど）には、代わりに[tick](tasks.md#ticks)を使います。tickは`serve`内で実行され、cronエントリは不要です。

<a name="interrupting-sub-minute-tasks"></a>
### 秒単位のタスクの中断

秒単位のタスクが期限になると`schedule:run`はその分の残りの間実行を続けるので、デプロイ前に起動した実行は、その分が終わるまで前のビルドでタスクを繰り返し続けます。より早く止めるには、新しいバイナリを配置した後にデプロイスクリプトへ`schedule:interrupt`コマンドを追加します。

```shell
./app schedule:interrupt
```

進行中の各`schedule:run`は、すべてのサーバで、1秒以内にシグナルに気づきます。それ以上繰り返しを始めず、すでに実行中のタスクの終了を待って終了します。次の分の`schedule:run`は新しいバイナリを使います。シグナルはスケジューラの[重複ロック](#preventing-overlap)と同じキャッシュストアを通るので、そのストアはすべてのプロセスが共有するものでなければなりません。`memory`ではなく`database`や`redis`などです。

<a name="task-output"></a>
## タスクの出力

スケジューラはコマンド、プログラム、シェルコマンドが出力するものを破棄します。出力を残すには、ファイルの中身を出力で置き換える`SendOutputTo`、またはファイルの末尾に出力を追加する`AppendOutputTo`を使います。相対パスはアプリケーションのベースディレクトリから始まり、ファイルのディレクトリはあらかじめ存在している必要があります。

```go
s.Command("emails:send").Daily().SendOutputTo("storage/logs/emails.log")

s.Command("emails:send").Daily().AppendOutputTo("storage/logs/emails.log")
```

関数やジョブには取り込む出力がないので、代わりにそこから[ログ](logging.md)のエントリを書き込みます。

<a name="task-hooks"></a>
## タスクフック

タスクがどう実行されたかを知りたい場合があります。毎夜のインポートが失敗したときに誰かに知らせるなどです。`Before`でタスクの前に、`After`、`OnSuccess`、`OnFailure`でタスクの後にコードを実行できます。タスクは、エラーを返す、パニックする、または0以外のステータスで終了すると失敗します。`Before`フックが失敗すると、タスクは実行されません。他のフックは`schedule.Result`を受け取り、これにはタスクの`Err`、`ExitCode`、`Duration`、および`Output`ファイルのパスが入っています。

```go
s.Command("emails:send").Daily().
	Before(func(ctx context.Context) error {
		slog.InfoContext(ctx, "Sending the emails.")

		return nil
	}).
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		slog.InfoContext(ctx, "Sent the emails.", "duration", result.Duration)

		return nil
	}).
	OnFailure(func(ctx context.Context, result schedule.Result) error {
		slog.ErrorContext(ctx, "Couldn't send the emails.", "error", result.Err)

		return nil
	})
```

タスクが`SendOutputTo`や`AppendOutputTo`で出力をファイルに送る場合、`result.Output`はアプリケーションのベースディレクトリに連結したファイルのパスを保持するので、フックはファイルを読めます。たとえば、このフックはレポートの出力を[ファイルストレージ](filesystem.md)へコピーし、ファイルをメモリに読み込む代わりにストリーミングします。

```go
s.Command("reports:generate").Daily().
	SendOutputTo("storage/logs/report.log").
	OnSuccess(func(ctx context.Context, result schedule.Result) error {
		output, err := os.Open(result.Output)
		if err != nil {
			return err
		}
		defer output.Close()

		return storage.Use("s3").WriteStream(ctx, "logs/report.log", output)
	})
```

代わりに出力をメールに添付するには、パスを[`mail.AttachFile`](mail.md#attachments)に渡します。

`After`フック内では、タスクが成功したかどうかに関わらず実行されるので、`result.Succeeded()`を呼んでタスクがきれいに終わったか確認します。スケジュールされた関数と同様に、各フックはアプリケーションを運ぶ`ctx`を受け取るので、`services.From(ctx)`でサービスに到達できます。

<a name="events"></a>
## イベント

フックは1度に1つのタスクを扱います。すべてのタスクの失敗を1か所で（たとえばチームのチャットにすべて報告するなど）扱うには、タスクが実行されるときにスケジューラが`schedule`パッケージからディスパッチする[イベント](events.md)をリッスンします。

| イベント | ディスパッチされるタイミング |
| --- | --- |
| `TaskStarting` | タスクが開始する。 |
| `TaskFinished` | タスクとそのフックが終了する。タスクが成功したかどうかに関わらず。 |
| `TaskSkipped` | 期限のあるタスクが、`When`や`Skip`関数、別のランナー、または重複ロックのせいで実行されない。 |
| `TaskFailed` | タスク、確認、ロック、またはフックが失敗する。 |

どのタスクが失敗したときに通知するよう、`listeners`パッケージで[リスナ](events.md#defining-listeners)を定義します。

```go
func ReportFailedTask(ctx context.Context, e schedule.TaskFailed) error {
	slog.ErrorContext(ctx, "A scheduled task failed.", "task", e.Result.Task.Name, "error", e.Result.Err)

	return nil
}
```

リスナを登録するには、`listeners.All`に`laravel.Listen(ReportFailedTask)`を追加します。リスナについて詳しくは、[イベントガイド](events.md#registering-listeners)を参照してください。

タスクの実行中、Laravelはタスクの`ctx`でログに記録するすべての行に`task`フィールドとしてタスクの名前を追加するので、自分で名前をログに記録しなくてもタスクの行をログで見つけられます。

```text
level=INFO msg="Sent the emails." duration=1.204s task=emails:send
```

Laravelがログの行に追加するフィールドについて詳しくは、ログガイドの[コマンド、ジョブ、スケジュールされたタスク](logging.md#command-context)の節を参照してください。

<a name="scheduling-from-packages"></a>
## パッケージからのスケジュール

パッケージが独自のタスクを持参する場合があります。毎朝生成するレポートなどです。パッケージは`Register`メソッドから`app.Schedule`でそれらをスケジュールし、Laravelはアプリケーション自身のスケジュールより先にそれらを定義します。

```go
func (Package) Register(app *laravel.Registrar) error {
	app.Commands(&GenerateReport{})
	app.Schedule(func(ctx context.Context, s *schedule.Schedule) {
		s.Command("reports:generate").DailyAt("06:00")
	})

	return nil
}
```

ここで`GenerateReport`はパッケージのコマンドです。パッケージの書き方について詳しくは、[パッケージガイド](packages.md)を参照してください。

<a name="testing"></a>
## テスト

スケジューラはタスクをいつ実行するかを決めるだけなので、テストでスケジューラを実行する必要はありません。各タスクはコマンド、ジョブ、または関数で、それぞれをテストクライアントで直接テストできます。それぞれについて、スケジュールされていなければ書くはずのテストを書きます。

`Schedule`にインラインで書いた関数はテストから呼べないので、`Call`に渡す関数には独自の名前を付け、その名前でスケジュールします。たとえば、[スケジュールの定義](#defining-schedules)の毎夜の掃除は、`commands/schedule.go`の`PruneRecentUsers`関数へ移せます。

```go
package commands

import (
	"context"

	"go.laravel.com/db"
	"go.laravel.com/schedule"
)

func Schedule(ctx context.Context, s *schedule.Schedule) {
	s.Call("prune-recent-users", PruneRecentUsers).Daily()
}

func PruneRecentUsers(ctx context.Context) error {
	_, err := db.Table("recent_users").Delete(ctx)

	return err
}
```

そしてテストはテストクライアントのコンテキストで関数を呼びます。そのコンテキストはテストのアプリケーションとデータベースを運びます。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/db"

	"app/commands"
	"app/tests"
)

func TestPruningRecentUsersEmptiesTheTable(t *testing.T) {
	client := tests.New(t)

	err := db.Table("recent_users").Insert(client.Context(), db.Values{"name": "Taylor"})
	if err != nil {
		t.Fatal(err)
	}

	if err := commands.PruneRecentUsers(client.Context()); err != nil {
		t.Fatal(err)
	}

	client.AssertDatabaseCount("recent_users", 0)
}
```

スケジュールされたコマンドをテストするには、コンソールガイドの[コマンドのテスト](console.md#testing-commands)の節が示すように、`client.Command`でそのコマンドラインを実行します。スケジュールされたジョブをテストするには、キューガイドの[ジョブのテスト](queues.md#testing-a-job)の節が示すように、`client.Attempt`でその1回の試行を実行します。

```go
client.Command("emails:send Taylor --force").AssertSuccessful()
client.Attempt(jobs.SendWeeklyDigest{}).AssertSucceeded()
```

タスクの作業が日付に依存する場合（前月を範囲とするレポートなど）は、関数、コマンド、またはジョブを呼ぶ前にその日付へ[タイムトラベル](testing.md#time-travel)します。各タスクがいつ実行されるかを確認するには、[`schedule:list`](#listing-tasks)を実行します。これはすべてのタスクの次回実行時刻を表示します。
