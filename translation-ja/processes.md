# プロセス

- [イントロダクション](#introduction)
- [プロセスの実行](#running-processes)
    - [失敗したプロセス](#failed-processes)
    - [シェルコマンド](#shell-commands)
- [プロセスのオプション](#process-options)
    - [作業ディレクトリ](#working-directory)
    - [タイムアウト](#timeouts)
    - [環境変数](#environment-variables)
    - [入力](#input)
- [プロセスの実行中に出力を読む](#process-output)
- [プロセスの開始](#starting-processes)
    - [出力が届くたびに読む](#reading-output-as-it-arrives)
    - [出力を待つ](#waiting-for-output)
    - [シグナルと停止](#signals-and-stopping)
- [並行プロセス](#concurrent-processes)
- [テスト](#testing)
    - [結果のフェイク](#faking-results)
    - [失敗のフェイク](#faking-failures)
    - [予期しないプロセスの防止](#preventing-stray-processes)
    - [利用可能なアサート](#available-assertions)

<a name="introduction"></a>
## イントロダクション

Laravelの`process`パッケージは、外部プログラム（`ffmpeg`で動画サムネイルを生成したり、デプロイ中に`git`を実行したりするなど）を実行し、その出力と終了コードを返します。タイムアウトを超えたプログラムやリクエストが終了したプログラムを停止し、テストでプロセスをフェイクできるようにするので、テストスイートはホストマシンにインストールされたバイナリに依存しません。

すべてのプロセスは、アプリケーションを運ぶコンテキストを受け取ります。ハンドラは`r`を渡し、ジョブ、リスナ、コマンドは受け取った`ctx`を渡します。各プロセスはアプリケーションを通じて実行されるので、テストの[フェイク](#testing)はそのすべてに応答できます。

<a name="running-processes"></a>
## プロセスの実行

プログラムを実行して終了まで待つには、コンテキスト、プログラム、引数を渡して`process.Run`を呼びます。間にシェルが介在しないので、プログラムは書いた通りの引数を1つずつ受け取ります。例えば、このハンドラはサーバが実行しているコミットを表示します。

```go
package deploys

import (
	"go.laravel.com/process"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	res, err := process.Run(r, "git", "log", "-1", "--format=%h %s")
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(res.Output)
}
```

`Run`はプロセスの終了方法と書き出した内容を表す`*process.Result`を返します。

| フィールドまたはメソッド | 内容 |
| --- | --- |
| `Command` | コマンドライン。例えば`git log -1 '--format=%h %s'` |
| `ExitCode` | 終了コード。プロセスが強制終了された場合は`-1` |
| `Output` | 標準出力 |
| `ErrorOutput` | 標準エラー出力 |
| `Successful()` | 終了コードが`0`かどうか |
| `Failed()` | プロセスが別のコードで終了したか、または強制終了されたか |
| `EnsureSuccessful()` | プロセスが成功しなかった場合の`*process.ExitError` |

`Output`と`ErrorOutput`は文字列で、Goの文字列はテキストだけでなくバイナリデータも保持できます。画像を書き出すプログラムでは、出力を`[]byte(res.Output)`で変換します。

<a name="failed-processes"></a>
### 失敗したプロセス

0以外の終了コードはそれ自体ではエラーではありません。`grep`が一致する行がない場合に`1`で終了するなど、一部のプログラムは通常の操作で0以外のコードを使います。0以外の終了コードを失敗とみなす必要がある場合は、`EnsureSuccessful`から始めると、`Run`は`*process.Result`の代わりに`*process.ExitError`を返します。

```go
_, err := process.EnsureSuccessful().Run(ctx, "git", "pull")
```

すでに持っている結果に対して`res.EnsureSuccessful()`を呼ぶこともできます。エラーのメッセージにはコマンドとその終了コード、続いてコマンド出力の末尾が示されるので、ログでプロセスが失敗した理由を確認できます。ハンドラから`web.Fail`でこのエラーを返すと、ユーザーには`500`レスポンスが返されます。

`Run`は次のエラーを返します。

| エラー | 発生条件 |
| --- | --- |
| `*process.StartError` | プログラムを起動できなかった場合（例えば、インストールされていないとき）。インストールされていないプログラムは`errors.Is(err, exec.ErrNotFound)`で報告されます |
| `*process.ExitError` | `EnsureSuccessful`を付けた場合にプロセスが失敗したとき。`Result`フィールドが`*process.Result`を保持します |
| `*process.TimeoutError` | プロセスが[タイムアウト](#timeouts)を超えて実行され、強制終了されたとき |
| コンテキストのエラーをラップするエラー | コンテキストが先に終了した（例えばクライアントが切断した）ためプロセスが強制終了されたとき。`errors.Is(err, context.Canceled)`で報告されます |

プログラムが見つからない、画像をプログラムが読み取れないなどの特定の失敗を処理するには、`errors.Is`と`errors.As`でエラーを照合します。

```go
res, err := process.EnsureSuccessful().Run(r, "convert", path, "thumbnail.png")

var failed *process.ExitError
switch {
case errors.Is(err, exec.ErrNotFound):
	return web.Text("ImageMagick isn't installed.").WithStatus(http.StatusServiceUnavailable)
case errors.As(err, &failed) && failed.Result.ExitCode == 1:
	return web.Text("That image can't be converted.").WithStatus(http.StatusUnprocessableEntity)
case err != nil:
	return web.Fail(err)
}
```

<a name="shell-commands"></a>
### シェルコマンド

パイプ、リダイレクト、グロブなど、シェルにしかない機能が必要なときがあります。`Shell`はシステムのシェルでコマンドラインを実行します。Unixでは`sh -c`、Windowsでは`cmd /C`です。

```go
res, err := process.Shell(r, "cat storage/logs/*.log | grep -c ERROR")
```

> [!WARNING]
> ユーザー入力を組み込んでシェルコマンドを組み立てないでください。`Shell(ctx, "convert "+name+" thumbnail.png")`は、細工されたファイル名に独自のコマンドを実行させます。ユーザー入力は代わりに引数として`Run`に渡せば、内容が何であっても1つの引数のままです。

<a name="process-options"></a>
## プロセスのオプション

プロセスの実行方法（作業ディレクトリ、時間制限、環境変数、標準入力）を変えるには、`Run`を呼ぶ前にオプションをチェーンします。各オプションは新しいランナを返し、呼び出した元のランナは変えないので、ランナをテンプレートとして保持して再実行できます。例えば、このインポータは同じスクリプトをユーザー用に実行し、次に投稿用に実行します。

```go
importer := process.Dir("scripts").
	Timeout(2*time.Minute).
	Env("IMPORT_PATH", "storage/imports")

users, err := importer.Run(ctx, "bash", "import.sh", "users")
posts, err := importer.Run(ctx, "bash", "import.sh", "posts")
```

<a name="working-directory"></a>
### 作業ディレクトリ

プロセスはアプリケーションの[ベースパス](configuration.md#the-base-path)で開始します。ビルドスクリプトを置く`frontend`ディレクトリなど、別の場所でプロセスを実行するには、そのディレクトリを`Dir`に渡します。`Dir`は相対パスをベースパスに対して解決し、絶対パスを渡すこともできます。

```go
res, err := process.Dir("frontend").Run(ctx, "npm", "run", "build")

res, err = process.Dir("/tmp/builds").Run(ctx, "git", "status")
```

<a name="timeouts"></a>
### タイムアウト

Laravelは60秒以上実行されるプロセスを終了し、`Run`は`*process.TimeoutError`を返します。制限は`Timeout`で変更でき、`Timeout(0)`で解除できます。`IdleTimeout`も設定でき、これは出力を何も書かずに長時間経過したプロセスを終了します。アイドルタイムアウトは、スクリプトの実行を長時間許可していても、ネットワーク呼び出しを待って止まったスクリプトを捕捉します。

```go
res, err := process.Timeout(10*time.Minute).
	IdleTimeout(30*time.Second).
	Run(ctx, "bash", "import.sh")
```

エラーの`Result`はLaravelが強制終了する前にプロセスが書き出した内容を保持し、プロセスがアイドルタイムアウトに達したときはエラーの`Idle`フィールドが`true`です。

<a name="environment-variables"></a>
### 環境変数

プロセスは`.env`ファイルの値など、アプリケーションの環境を継承します。スクリプトは、インポート元のディレクトリなど、独自の変数を必要とする場合があります。`Env`は変数を設定し（同じ名前の継承変数を置き換えます）、`UnsetEnv`は継承した変数を削除します。

```go
res, err := process.Env("IMPORT_PATH", "storage/imports").
	Env("BATCH_SIZE", "500").
	UnsetEnv("AWS_SECRET_ACCESS_KEY").
	Run(ctx, "bash", "import.sh")
```

完全に信頼できないプログラムを実行するときは、`APP_KEY`などのシークレットをそのプログラムに渡さないようにします。`WithoutInheritingEnv`は設定した変数だけをプロセスに与えます。ほとんどのプログラムは呼び出すプログラムを見つけるために`PATH`を必要とするので、`PATH`も設定します。

```go
res, err := process.WithoutInheritingEnv().
	Env("NODE_ENV", "production").
	Env("PATH", "/usr/local/bin:/usr/bin:/bin").
	Run(ctx, "node", "render.js")
```

<a name="input"></a>
### 入力

一部のプログラムは標準入力から入力を読み取ります（`wc`が行数を数えるなど）。`Input`はテキストをプロセスの標準入力に書き込み、その後閉じます。`Input`がなければ標準入力は空なので、標準入力を読むプログラムは入力を待たずに何も受け取りません。

```go
res, err := process.Input("Taylor\nAbigail\n").Run(r, "wc", "-l")
```

<a name="process-output"></a>
## プロセスの実行中に出力を読む

長時間のビルドやインポートは数分かかることがあり、進捗を随時表示したい場合があります（[コンソールコマンド](console.md)など）。`Stdout`と`Stderr`にライタを渡すと、ランナはプロセスが書き込むたびにその出力をライタにコピーします。例えば、このコマンドはビルドの出力をターミナルに表示します。

```go
func (*Build) Run(ctx context.Context, c *console.Console) error {
	_, err := process.Stdout(c.Stdout()).
		Stderr(c.Stderr()).
		Timeout(10*time.Minute).
		EnsureSuccessful().
		Run(ctx, "npm", "run", "build")

	return err
}
```

ライタにはファイルなどの任意の`io.Writer`を使用できます。書き込みが失敗してもプロセスは停止せず、`Run`はプロセスの終了後にその書き込みのエラーを返します。

ファイルに書き込むデータベースダンプなど、メモリに保持したい以上にプロセスが出力を書く場合、`Quietly`は出力を`*process.Result`に残しません。ライタは依然としてすべての出力を受け取ります。

```go
dump, err := os.Create(config.From(ctx).App.StoragePath("backups", "database.sql"))
if err != nil {
	return err
}
defer dump.Close()

_, err = process.Stdout(dump).
	Quietly().
	Timeout(0).
	EnsureSuccessful().
	Run(ctx, "pg_dump", "forge")
```

<a name="starting-processes"></a>
## プロセスの開始

`Run`はプロセスの終了を待ちます。その間にコードが他の作業をする場合は、`Start`がプロセスを開始して直ちに`*process.Running`を返します。プロセスの`*process.Result`が必要になったら、`Wait`を呼びます。

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

// インポートの実行中に他の作業を行う

res, err := importing.Wait()
```

プロセスは`Start`に渡したコンテキストが終了すると停止するので、ハンドラが開始したプロセスはリクエストが終了すると停止します。`PID`はオペレーティングシステムのプロセスIDを返します。`Done`はLaravelがプロセスの終了後に閉じるチャンネルを返すので、`select`でプロセスを待つことができます。代わりに[シェルコマンド](#shell-commands)を開始するには、`StartShell`を使います。

<a name="reading-output-as-it-arrives"></a>
### 出力が届くたびに読む

開始したプロセスの出力を1つずつ処理しながら、コードの制御を維持したい場合があります（各行が届くたびにインポートの進捗をデータベースに記録するなど）。`Chunks`は出力に対するイテレータを返し、それをrangeで回します。ループはプロセスが出力を閉じたとき、または`Chunks`に渡したコンテキストが終了したときに終わります。

```go
importing, err := process.Timeout(0).Start(ctx, "bash", "import.sh")
if err != nil {
	return err
}

for chunk := range importing.Chunks(ctx) {
	// chunkに進捗を記録する
}

res, err := importing.Wait()
```

`Chunks`はプロセスが開始以来標準出力と標準エラー出力に書き込んだ内容を返し、2番目のループは最初のループが止まった位置から続きを取得します。チャンクはプロセスが一度に書いた内容であり、1行の一部や複数行を含む場合があるので、完全な行が必要なときはテキストを自分で改行で分割します。

<a name="waiting-for-output"></a>
### 出力を待つ

一部のプログラム（サーバなど）は準備ができても実行を続け、使い始める前にサーバが準備完了したことを知る必要があります。`WaitUntil`は出力の各チャンクを、関数が`true`を返すまでその関数に渡します（例えばサーバがリッスンアドレスを出力したときなど）。`WaitUntil`はチャンクが一致すると`true`を返し、コンテキストが先に終了した場合や、準備完了前にプログラムが終了した場合は`false`を返します。

```go
server, err := process.Timeout(0).Start(ctx, "node", "bootstrap/ssr/app.js")
if err != nil {
	return err
}

ready, cancel := context.WithTimeout(ctx, 10*time.Second)
defer cancel()

listening := func(chunk string) bool {
	return strings.Contains(chunk, "Listening")
}

if !server.WaitUntil(ready, listening) {
	_, err := server.Stop(time.Second)

	return errors.Join(errors.New("the SSR server didn't start"), err)
}
```

`WaitUntil`は[`Chunks`](#reading-output-as-it-arrives)と同じチャンクをプロセスの開始時点から読み取るので、`WaitUntil`を呼ぶ前にサーバがリッスンしていると出力した場合も一致します。長いテキストは2つのチャンクに分割される可能性があるため、一致させるテキストは短く保ちます。

<a name="signals-and-stopping"></a>
### シグナルと停止

上記のサーバのように実行し続けるプロセスが不要になったら、`Stop`と猶予期間で停止します。Unixでは、`Stop`はプロセスに`SIGTERM`を送ってクリーンアップさせ、猶予期間が終わっても実行中ならプロセスを強制終了します。Windowsでは、`Stop`はプロセスを即座に強制終了します。`Wait`と同様に、`Stop`はプロセスの`*process.Result`を返します。

```go
res, err := server.Stop(10 * time.Second)
```

一部のプログラムは他のシグナルに反応します（`SIGUSR2`で設定を再読み込みするサーバなど）。Unixでは、`Signal`が任意のシグナルをプロセスに送ります。

```go
err := server.Signal(syscall.SIGUSR2)
```

Unixでは、シグナル、`Stop`、タイムアウト、コンテキストの終了は、シェルコマンドから起動されたものも含め、プロセスが起動した子プログラムにも届きます。

<a name="concurrent-processes"></a>
## 並行プロセス

互いに依存しない複数のプロセス（2つのインポートスクリプトなど）がある場合があります。順番に実行すると両方の合計時間がかかります。代わりに、各プロセスの関数を[`task.Run`](tasks.md#running-work-concurrently)に渡します。これは関数を同時に実行し、すべてが返ったときに返ります。各関数は受け取った`ctx`でプロセスを実行します。

```go
var users, posts *process.Result
err := task.Run(ctx,
	func(ctx context.Context) (err error) {
		users, err = process.EnsureSuccessful().Run(ctx, "bash", "import-users.sh")
		return err
	},
	func(ctx context.Context) (err error) {
		posts, err = process.EnsureSuccessful().Run(ctx, "bash", "import-posts.sh")
		return err
	},
)
if err != nil {
	return err
}
```

1つのプロセスが失敗すると、`task.Run`は他の関数のコンテキストを終了するので、Laravelは無駄に実行させ続けるのではなく他のプロセスを強制終了します。その後`task.Run`は失敗したプロセスのエラーを返します。

<a name="testing"></a>
## テスト

テストは`ffmpeg`がインストールされていることに依存したり、Gitチェックアウトを変更したりすべきではありません。`processtest.New`はテストのアプリケーションにフェイクをインストールし、実際に実行する代わりにアプリケーションのプロセスを記録します。デフォルトでは、すべてのプロセスは空の成功結果を受け取ります。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/processtest"

	"app/tests"
)

func TestImportingRunsTheScript(t *testing.T) {
	client := tests.New(t)
	processes := processtest.New(client)

	client.Post("/imports", nil).AssertOK()

	processes.AssertRan("bash import.sh")
}
```

各テストのアプリケーションは独自のフェイクを持つので、並行して実行されるテストが同じフェイクを共有することはありません。フェイクは、テストが`client.Context()`で実行するプロセスにも応答します。例えばジョブの`Handle`を直接呼ぶ場合です。

> [!NOTE]
> [スケジューラ](scheduling.md)はその`Exec`と`Shell`タスクを`process`パッケージなしで実行するので、プロセスのフェイクはそれらをカバーしません。

<a name="faking-results"></a>
### 結果のフェイク

パターンに一致するコマンドをフェイクするには、パターンを`Respond`に渡します。ここで`*`は任意の文字列に一致します。パターンはコマンドライン全体に一致し（例えば`Run(ctx, "git", "status")`に対して`git status`）、最初に一致したパターンがそのコマンドに応答します。各パターンは3つの応答のうち1つを受け取ります。

- `processtest.Result`はコマンドにその出力と終了コードを与えます。
- `processtest.NewSequence`はコマンドが実行されるたびに異なる結果を順番に与えます。
- `processtest.AnswerFunc`はコマンドで関数を呼び、関数が応答を返します。

このフェイクは3つすべてを使っています。

```go
processes := processtest.New(client).
	Respond("git rev-parse *", processtest.Result{Output: "a1b2c3\n"}).
	Respond("bash import.sh", processtest.Result{
		Output:      "Importing...\n",
		ErrorOutput: "No such file\n",
		ExitCode:    1,
	}).
	Respond("ls *", processtest.NewSequence(
		processtest.Result{Output: "first\n"},
		processtest.Result{Output: "second\n"},
	)).
	Respond("wc -l", processtest.AnswerFunc(func(cmd *process.Command) processtest.Answer {
		lines := strings.Count(cmd.Input, "\n")

		return processtest.Result{Output: fmt.Sprintf("%d\n", lines)}
	}))
```

フェイクされた失敗は実際の失敗と同じように動作するので、上記の`bash import.sh`の結果に対して`EnsureSuccessful`は`*process.ExitError`を返します。シーケンスを使い切ると、`WhenEmpty`で最後の応答を指定しない限り、次の実行は`process.ErrNotFaked`で失敗します。コードが`Stdout`と`Stderr`ライタ、`Chunks`、または`WaitUntil`で出力を読む場合、Laravelはフェイクされた出力を1行ずつ届けます。

<a name="faking-failures"></a>
### 失敗のフェイク

コードは、終わらないプロセスや起動しないプロセスにも対応すべきです。`processtest.TimedOut`は実行を`*process.TimeoutError`で失敗させ、その`Result`は`TimedOut`に渡した出力を保持します。`processtest.FailedToStart`は実行を、渡したエラー（インストールされていないプログラムの`exec.ErrNotFound`など）をラップする`*process.StartError`で失敗させます。

```go
processes := processtest.New(client).
	Respond("ffmpeg *", processtest.TimedOut(processtest.Result{Output: "frame=120\n"})).
	Respond("convert *", processtest.FailedToStart(exec.ErrNotFound)).
	Respond("rsync *", processtest.NewSequence(
		processtest.TimedOut(processtest.Result{}),
		processtest.Result{},
	))
```

`rsync`パターンのように、シーケンスで成功の前に失敗を置くと、リトライするコードをテストできます。

<a name="preventing-stray-processes"></a>
### 予期しないプロセスの防止

どのパターンにも一致しないプロセスは、空の成功結果を受け取ります。テストが想定するすべてのプロセスをフェイクすることを保証するには、`PreventStrayProcesses`を呼びます。どのパターンにも一致しないプロセスは`process.ErrNotFaked`で失敗し、そのエラーはコマンド名を示します。

```go
processes := processtest.New(client).
	Respond("git *", processtest.Result{}).
	PreventStrayProcesses()
```

<a name="available-assertions"></a>
### 利用可能なアサート

テストがコードを実行したら、実行されたプロセスを確認します。次のアサートは正確なコマンドラインに一致します。

```go
processes.AssertRan("git pull")
processes.AssertRanTimes("git pull", 1)
processes.AssertNotRan("git push")
processes.AssertRanInOrder("git pull", "bash import.sh")
processes.AssertNothingRan()
```

タイムアウトなど、コマンドライン以外も確認するには、`AssertRanWhere`を使います。その関数は各`*process.Command`を受け取り、少なくとも1つのコマンドで関数が`true`を返すとアサートが通過します。`*process.Command`はプロセスの`Program`、`Args`、シェルコマンドの`Script`、`Dir`、`Timeout`、`IdleTimeout`、設定した`Env`変数、`Input`を保持します。その`String`メソッドはコマンドラインを返します。

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.String() == "bash import.sh" && cmd.Timeout == 5*time.Minute
})
```

コマンドラインは、`convert 'my photo.png' thumbnail.png`のように空白を含む引数を引用符で囲みます。コードが渡した通りの引数を正確に確認するには、`Program`と`Args`を比較します。

```go
processes.AssertRanWhere(func(cmd *process.Command) bool {
	return cmd.Program == "convert" &&
		slices.Equal(cmd.Args, []string{"my photo.png", "thumbnail.png"})
})
```

その他の確認には、`Ran()`が実行されたすべてのコマンドを実行順に返します。
