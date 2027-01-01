# コンソール

- [イントロダクション](#introduction)
- [コマンドの記述](#writing-commands)
    - [引数とオプション](#arguments-and-options)
    - [終了ステータス](#exit-status)
    - [分離可能なコマンド](#isolatable-commands)
- [コマンドの登録](#registering-commands)
- [出力の書き込み](#writing-output)
    - [スタイル付きテキスト](#styled-text)
    - [クワイエット出力と冗長出力](#quiet-and-verbose-output)
- [入力のプロンプト](#prompting-for-input)
    - [回答の検証](#validating-answers)
    - [メニュー](#menus)
    - [検索](#searching)
    - [候補提示と複数行回答](#suggestions-and-multiline-answers)
    - [非対話実行](#running-unattended)
- [進捗の表示](#showing-progress)
    - [コレクションの処理](#processing-collections)
    - [スピナーで処理を実行](#running-work-with-a-spinner)
- [シグナルの処理](#handling-signals)
    - [長時間実行コマンド](#long-running-commands)
- [バックグラウンド処理](#background-work)
- [コマンドのテスト](#testing-commands)

<a name="introduction"></a>
## イントロダクション

アプリケーションのすべてのタスクがHTTPリクエストから始まるわけではありません。毎晩CSVファイルをインポートしたり、古い下書きを削除したり、本番環境の数行を修正したりする必要があるかもしれません。コンソールコマンドは、アプリケーション自身のバイナリからこれらのタスクを処理し、設定、サービス、モデルへ完全にアクセスできます。

アプリケーションのバイナリをコマンドなしで実行すると、アプリケーションをサーブします。コマンド名を渡すと、代わりにそのコマンドを実行します。開発中は、[Laravel CLI](installation.md#installing-the-laravel-cli)を通じてコマンドを実行します。これはアプリケーションをビルドしてから、指定したコマンドを実行します。

```shell
laravel serve                 # アプリケーションをサーブする
laravel route:list            # コマンドを実行する
laravel list                  # すべてのコマンドを一覧表示する
laravel help route:list       # コマンドのヘルプを表示する
```

本番環境では、ビルドしたバイナリを同じ引数で実行します。たとえば`./app migrate --force`です。

すべてのコマンドはアプリケーションを運ぶコンテキストを受け取るため、`config.From(ctx)`、データベースクエリ、[ログチャンネル](logging.md)はハンドラと同じように動作します。受信HTTPリクエストが存在しないため、コマンドにはセッションやクッキーがありません。

<a name="writing-commands"></a>
## コマンドの記述

組み込みのコマンドに加えて、独自のコマンドを作成できます。新しいアプリケーションでは、各コマンドを`commands`パッケージ内の専用ファイルに保持します。新しいコマンドを始めるには、実行時にタイプする名前を指定して`make:command`を実行します。

```shell
laravel make:command posts:prune
```

`make:command`は`commands/prune_posts.go`を書き込み、コマンドを`commands/commands.go`の`All`リストに追加します。アプリケーションはこのリストを[登録](#registering-commands)します。コマンドは、実行するためにタイプする`Name`、`list`と`--help`が表示する`Description`、実際の処理を行う`Run`メソッドを持つ型です。たとえば、このコマンドはしばらく誰も編集していない下書きを削除します。

```go
package commands

import (
	"context"
	"flag"

	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PrunePosts は古い下書きを削除する
type PrunePosts struct {
	days int
}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete drafts that nobody has edited in a while" }

func (p *PrunePosts) Flags(flags *flag.FlagSet) {
	flags.IntVar(&p.days, "days", 30, "Delete drafts last edited more than this many `days` ago")
}

func (p *PrunePosts) Run(ctx context.Context, c *console.Console) error {
	cutoff := date.Now(ctx).AddDate(0, 0, -p.days)

	deleted, err := db.Table("posts").
		WhereNull("published_at").
		Where("updated_at", "<", cutoff).
		Delete(ctx)
	if err != nil {
		return err
	}

	c.Successf("Deleted %d drafts.", deleted)

	return nil
}
```

コマンドが`All`リストに入ったら、実行してヘルプを読むことができます。

```shell
laravel posts:prune --days=90
laravel posts:prune --help
```

`Run`が受け取る`ctx`はアプリケーションを運ぶので、ハンドラの`r`と同じように、`ctx`で実行するクエリはアプリケーションのデータベースを使用します。`services.From(ctx)`は、決済プロバイダのクライアントのようなアプリケーション自身の[サービス](services.md)を返します。`*console.Console`、`c`はコマンドの[出力](#writing-output)を書き込み、その[質問](#prompting-for-input)を行います。

<a name="arguments-and-options"></a>
### 引数とオプション

`Flags`メソッドは標準の`flag.FlagSet`にコマンドのオプションを宣言します。通常は、上記で`--days`が`p.days`に束縛されているように、コマンドのフィールドに束縛されます。Laravelは`Run`を呼び出す前にオプションを解析し、`--help`にそれらを一覧表示します。各実行は宣言したデフォルト値から始まるため、ある実行で設定したオプションが次へ引き継がれることはありません。コマンドにオプションがない場合は、`Flags`を省略します。

コマンドがオプションではない値を必要とすることがあります。たとえば公開する投稿のIDなどです。Laravelはオプションの後ろに続く引数を`c.Args`に入れます。それらを`Arguments`メソッドで記述すると、`--help`に一覧表示され、必須引数が欠けている場合はLaravelがステータス2で終了します。このコマンドは受け取ったIDの投稿を公開し、すでに公開済みの投稿を再公開するための`--force`スイッチを受け付けます。

```go
package commands

import (
	"context"
	"flag"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/date"
	"go.laravel.com/db"
)

// PublishPosts は下書き投稿を公開する
type PublishPosts struct {
	force bool
}

func (*PublishPosts) Name() string        { return "posts:publish" }
func (*PublishPosts) Description() string { return "Publish draft posts" }

func (p *PublishPosts) Flags(flags *flag.FlagSet) {
	flags.BoolVar(&p.force, "force", false, "Publish posts that are already published again")
}

func (*PublishPosts) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{Name: "ID", Description: "The IDs of the posts to publish", Required: true, Many: true},
	}
}

func (p *PublishPosts) Run(ctx context.Context, c *console.Console) error {
	posts := db.Table("posts").WhereIn("id", c.Args)
	if !p.force {
		posts = posts.WhereNull("published_at")
	}

	published, err := posts.Update(ctx, db.Values{"published_at": date.Now(ctx)})
	if err != nil {
		return err
	}

	c.Successf("Published %d posts.", published)

	return nil
}
```

```shell
laravel posts:publish 3 7 12 --force
```

`Arguments`メソッドがなければ、コマンドは引数を取らず、Laravelは受け取った引数すべてを拒否します。すべてのコマンドはまた、[出力](#quiet-and-verbose-output)用に`-q`、`-v`、`-vv`、`-vvv`、[プロンプト](#running-unattended)用に`-n`、ヘルプ用に`-h`も受け付けるので、あなたのコマンドはそれらの名前でオプションを宣言できません。

<a name="exit-status"></a>
### 終了ステータス

`Run`が`nil`を返すコマンドはステータス0で終了します。`Run`がエラーを返すかパニックすると、Laravelはエラーを出力し、レポートフックを通じて[報告](errors.md#reporting-errors)し、ステータス1で終了します。したがって、夜間のインポートが読み込み元のサーバに到達できない場合、エラーはcronログと同様にエラートラッカーにも届き、返す前に自分で報告する必要はありません。コマンドライン上の間違い（たとえば、コマンドが持っていないオプション）はステータス2で終了し、コマンドの使い方を表示します。

コマンドを実行するスクリプトが独自のステータスを必要とすることがあります。たとえば、問題が見つかったときに3で終了するチェックです。ステータスを指定して`console.Exit`を返すと、Laravelはそれ以上何も出力・報告せずにそのステータスで終了します。

```go
if len(problems) > 0 {
	c.Errorf("%d posts have broken links.", len(problems))

	return console.Exit(3)
}
```

<a name="isolatable-commands"></a>
### 分離可能なコマンド

同時に1つのコマンドインスタンスだけが実行されるように保証したい場合があります。たとえば、夜間のクリーンアップがまだ実行中なら、2回目のクリーンアップをスキップしたいかもしれません。呼び出し元が`posts:prune`を分離して実行できるように、`PrunePosts`に`Isolation`メソッドを追加します。

```go
func (*PrunePosts) Isolation([]string) console.Isolation {
	return console.Isolation{}
}
```

Laravelは自動的に`--isolated`オプションをコマンドに追加します。`Flags`で宣言する必要はありません。`--isolated`を付けてコマンドを実行すると、Laravelはアプリケーションのデフォルトキャッシュストアを使用して[アトミックロック](cache.md#atomic-locks)の取得を試みます。

```shell
laravel posts:prune --isolated
```

別のインスタンスがロックを保持している場合、Laravelは`The [posts:prune] command is already running.`と出力し、`Run`をスキップします。`--isolated`を付けない場合、コマンドはロックの確認や取得を行わずに通常どおり実行されます。

> [!WARNING]
> プロセスやサーバをまたいでロックを調整するには、各インスタンスが同じ[キャッシュストア](cache.md#configuration)とプレフィックスを使用するよう設定してください。新しいアプリケーションは`database`ストアを使用します。`redis`も使用できます。`memory`ストアは単一プロセス内の実行のみを調整します。

呼び出し元が`--isolated`を渡さなくても、毎回の実行でロックを取得したい場合は、`Always`を`true`に設定します。

```go
func (*PrunePosts) Isolation([]string) console.Isolation {
	return console.Isolation{Always: true}
}
```

<a name="customizing-the-exit-code"></a>
#### 終了コードのカスタマイズ

デフォルトでは、別のインスタンスがロックを保持しているためにLaravelがスキップしたコマンドは、ステータス`0`（成功）で終了します。スクリプトや監視ジョブがLaravelによるスキップを検知する必要がある場合は、`0`から`255`の間のカスタム終了コードを渡します。

```shell
laravel posts:prune --isolated=12
```

<a name="lock-id"></a>
#### ロックID

デフォルトでは、Laravelは引数に関係なく、コマンド名をロックに使用します。異なる入力に対して同時実行を許可したい場合があります。たとえば、2つのチームが同時にユーザーをインポートできるようにしつつ、同じチームの重複インポートを防ぐことができます。

Laravelはフラグを解析し、必須引数を確認した後に`Isolation`を呼び出します。ロックIDを選ぶために、コマンドのフィールドまたは`Isolation`に渡された位置引数を使用できます。たとえば`users:import`コマンドでは、必須のチームIDをロックIDに使用します。

```go
func (*ImportUsers) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{Name: "TEAM", Description: "The team to import", Required: true},
	}
}

func (*ImportUsers) Isolation(args []string) console.Isolation {
	return console.Isolation{Always: true, ID: args[0]}
}
```

<a name="lock-expiration"></a>
#### ロックの有効期限

Laravelは、コマンドがエラーを返した場合でも、コマンドが終了するとすぐにロックを解放します。プロセスがロックを解放する前に停止した場合、ロックは1時間後に自動的に期限切れになります。

有効期限を変更するには、`ExpiresAfter`に`time.Duration`を設定します。ロックが期限切れになると別のインスタンスが開始できるため、コマンドの想定実行時間より長い期間を選択してください。

```go
func (*ImportUsers) Isolation(args []string) console.Isolation {
	return console.Isolation{
		Always:       true,
		ID:           args[0],
		ExpiresAfter: 15 * time.Minute,
	}
}
```

<a name="registering-commands"></a>
## コマンドの登録

アプリケーションは`commands/commands.go`にコマンドを一覧表示し、`make:command`は各新規コマンドをリストの末尾に追加します。コマンドを手書きする場合は、自分で`All`に追加します。

```go
var All = []laravel.Command{
	&PrunePosts{},
	&PublishPosts{},
}
```

`bootstrap/app.go`は`Commands`オプションを通じてリストを登録します。

```go
func Options() laravel.Options {
	return laravel.Options{
		// …
		Commands: commands.All,
	}
}
```

`list`コマンドはLaravelのコマンドと並べてあなたのコマンドを、コロンの前のプレフィックス（`posts`など）でグループ化して表示します。コマンドを頻繁に実行する場合は、タイプしやすい短い名前も付けられます。他の名前を列挙する`Aliases`メソッドを追加すると、コマンドのヘルプにそれらが表示されます。

```go
func (*PublishPosts) Aliases() []string { return []string{"publish"} }
```

[パッケージ](packages.md#commands)もコマンドを追加できます。あなたのコマンドがパッケージのコマンドと同じ名前の場合、あなたのコマンドがパッケージのコマンドを置き換えます。Laravelのコマンド、またはあなたの他のコマンドと同じ名前やエイリアスを持つ場合、アプリケーションは起動を拒否し、エラーに重複したコマンド名が示されます。

コンソールコマンドを定期的なスケジュールで実行するには、[タスクスケジューラ](scheduling.md)で設定します。

<a name="writing-output"></a>
## 出力の書き込み

コマンドは動作中に、何をしているか、何をしたかを実行する人に伝えます。各メッセージは色付きのマーカーで始まります。メッセージは標準エラーに送られ、`Line`や`Table`の出力のようなコマンドの結果は標準出力に送られるため、コマンドの出力をパイプするスクリプトは結果のみを受け取ります。

```go
c.Info("Importing users...")
c.Step("Reading users.csv...")
c.Success("Imported.")

c.Warn("Skipping a duplicate.")
c.Error("Could not read users.csv.")
```

通常のテキスト行を書き込むには`Line`を、空行を書き込むには`NewLine`を使用します。

```go
c.Line("Import complete.")
c.NewLine()
c.Line("Next steps...")
```

`Table`はヘッダ付きの行を標準出力に書き込み、ターミナルの幅に収まるようにセルを折り返します。ステータスのようなセルの値をその値に応じて色付けするには、トーンを指定して`Paint`を通します: `console.Success`、`console.Warning`、`console.Error`、`console.Info`、`console.Accent`、または`console.Muted`。列は揃ったままです。

```go
c.Table([]string{"Invoice", "Status"}, [][]string{
	{"1024", c.Paint(console.Success, "Paid")},
	{"1025", c.Paint(console.Warning, "Overdue")},
})
```

各メソッドには、`fmt.Sprintf`のようにメッセージをフォーマットする`f`で終わるバージョンがあります。

```go
c.Successf("Imported %d users.", imported)
c.Linef("%d rows skipped", skipped)
```

タイトル付きのメッセージブロック（たとえばインストール後の次の手順）を表示するには、`Note`を使用します。

```go
c.Note("Next steps", "Review your configuration, then run the import.")
```

`io.Writer`に書き込むライブラリ（`encoding/csv`ライタなど）を使用する場合は、それに`c.Stdout()`を渡します。

<a name="styled-text"></a>
### スタイル付きテキスト

行の一部にスタイルを適用するには、`Markup`を使用します。タグはセミコロンで区切られた`fg`、`bg`、`options`を受け付け、`</>`がタグを閉じます。

```go
c.Markup("<fg=black;bg=cyan> Notice </> <fg=emerald-400;options=bold>Ready</>")

name, err := c.Ask(ctx, "What is your name?")
if err != nil {
	return err
}

c.Markup("<fg=sky-400>Hello, " + console.Escape(name) + ".</>")
```

色はANSI名（`red`）、[Tailwind CSSの色](https://tailwindcss.com/docs/colors)（`emerald-400`）、または16進コード（`#ff8800`）を受け付けます。上のユーザーの回答のように、自分で書いていないテキストは常に`console.Escape`で囲み、テキスト内の`<`がタグとして読み取られないようにしてください。出力がターミナルでない場合、`Markup`はスタイルなしでテキストを書き込みます。

<a name="quiet-and-verbose-output"></a>
### クワイエット出力と冗長出力

すべてのコマンドは`--quiet`（`-q`）と`--verbose`（`-v`）オプションを受け付けます。より詳細な情報を得るには、`-v`を3回まで繰り返します。

```shell
laravel users:import -v
laravel users:import -vvv
laravel users:import --quiet
```

より詳細な場合にのみ表示される行は、`Verbose`、`VeryVerbose`、`Debug`、またはそれらの`f`で終わるバージョンを使って書き込みます。各行は、そのレベル以上を指定した場合にのみ表示されます。

```go
c.Info("Importing users...")
c.Verbose("Reading users.csv")
c.VeryVerbose("Checking each user record")
c.Debug("Using the CSV importer")
```

| オプション | 表示される出力 |
| --- | --- |
| `-q`、`--quiet` | `c.Error`とコマンドの失敗のみ。 |
| なし | 標準メッセージ、結果、進捗。 |
| `-v` | `Verbose`行を追加。 |
| `-vv` | `VeryVerbose`行を追加。 |
| `-vvv` | `Debug`行を追加。 |

詳細を計算するのが高コストな場合（クエリを実行するカウントなど）、その行が表示されるときにのみクエリが実行されるよう、まず`c.Verbosity`をレベルと比較します。

```go
if c.Verbosity >= console.Verbose {
	count, err := db.Table("users").Count(ctx)
	if err != nil {
		return err
	}

	c.Verbosef("%d users before the import", count)
}
```

<a name="prompting-for-input"></a>
## 入力のプロンプト

コマンドが実行する人からの回答を必要とする場合（たとえば新規ユーザーの名前とメールアドレス）、それを尋ねることができます。テキストには`Ask`、入力中は隠されたままの入力（パスワードなど）には`Secret`、はい・いいえの質問には`Confirm`を使用します。

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/db"
	"go.laravel.com/hash"
)

// CreateUser はユーザーを作成する
type CreateUser struct{}

func (*CreateUser) Name() string        { return "user:create" }
func (*CreateUser) Description() string { return "Create a user" }

func (*CreateUser) Run(ctx context.Context, c *console.Console) error {
	name, err := c.Ask(ctx, "What is the user's name?", console.Required())
	if err != nil {
		return err
	}

	email, err := c.Ask(ctx, "What is their email address?", console.Required())
	if err != nil {
		return err
	}

	password, err := c.Secret(ctx, "Choose a password", console.Required())
	if err != nil {
		return err
	}

	create, err := c.Confirm(ctx, "Create the user?", true)
	if err != nil || !create {
		return err
	}

	hashed, err := hash.Make(ctx, password)
	if err != nil {
		return err
	}

	err = db.Table("users").Insert(ctx, db.Values{"name": name, "email": email, "password": hashed})
	if err != nil {
		return err
	}

	c.Success("User created.")

	return nil
}
```

`Ask`と`Secret`は`string`を返し、`Confirm`は`bool`を返します。`Confirm`の最後の引数は、Enterキーを押したときに得られる回答です。`Ask`にEnterキーを押して受け入れられるデフォルトを与えるには、`console.Default`を渡します。

```go
queue, err := c.Ask(ctx, "Which queue?", console.Default("default"))
```

各プロンプトはコマンドのコンテキストを受け取るため、プロンプト中にCtrl+Cを押すと、プロンプトはコンテキストのエラーを返します。そのエラーを返すと、エラーを報告せずにコマンドがステータス130で終了します。

本番環境で実行する前に一時停止すべき破壊的なコマンドでは、コマンドの`--force`フラグを渡して`ConfirmToProceed`を呼び出します。`APP_ENV`が`production`で`force`が`false`の場合、Laravelはアプリケーションが本番環境にあることを警告し、デフォルトをいいえとして確認を求めます。ユーザーが拒否した場合は`"Command cancelled."`と出力した後に`false`を返します。

```go
ok, err := c.ConfirmToProceed(ctx, p.force)
if err != nil {
	return err
}
if !ok {
	return console.Exit(1)
}
```

<a name="validating-answers"></a>
### 回答の検証

`console.Required()`を渡すと空の回答を拒否します。独自のルールには、回答が無効な場合にエラーを返す関数を`console.Validate`に渡します。プロンプトはエラーのメッセージを表示し、有効な回答が得られるまで再び尋ねます。

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Placeholder("you@example.com"),
	console.Required(),
	console.Validate(func(email string) error {
		if !strings.Contains(email, "@") {
			return errors.New("Enter an email address.")
		}

		return nil
	}),
)
```

`console.Placeholder`は、例を回答にせずに、空の回答に薄く表示された例のテキストを表示します。`console.Hint`は質問の下に回答の用途を説明する行を表示します。

```go
email, err := c.Ask(ctx, "What is their email address?",
	console.Hint("We'll send the welcome email here."),
)
```

<a name="menus"></a>
### メニュー

回答が環境のようないくつかの値のいずれかでなければならない場合、メニューを表示します。`Choice`は1つの選択肢を求め、矢印キーで選んだものを返します。`MultiChoice`はスペースバーで複数選べ、リストした順序で返します。

```go
env, err := c.Choice(ctx, "Which environment?", []string{"production", "staging"},
	console.Default("staging"),
)
if err != nil {
	return err
}

roles, err := c.MultiChoice(ctx, "Which roles?", []string{"admin", "editor", "viewer"},
	console.Defaults("editor"),
)
```

デフォルトは選択肢のいずれかでなければならず、`console.Defaults`は`MultiChoice`が最初から選択されている状態で始まる選択肢を列挙します。どちらのメニューにも`console.Searchable()`を追加すると入力で選択肢をフィルタでき、`console.Required()`を`MultiChoice`に追加すると少なくとも1つの選択を必須にできます。

選択肢のラベルを返される値と異ならせたい場合（たとえば独自の環境定数や、レコードのIDをその名前と並べたい場合）、`console.Item`値を`c.Select`に渡します。各アイテムは`Select`が返す`Value`、メニューに表示される`Label`、ラベルの横に薄く表示される任意の`Hint`を持ちます。

```go
type Environment int

const (
	Production Environment = iota + 1
	Staging
)

env, err := c.Select(ctx, "Which environment?", []console.Item[Environment]{
	{Value: Production, Label: "Production", Hint: "Live customer traffic"},
	{Value: Staging, Label: "Staging", Hint: "Testing environment"},
}, console.Default(Staging))
```

`c.MultiSelect`は複数の選択肢に対して同じことを行い、それらの値を返します。デフォルトと検証関数は、ラベルではなくアイテムの値（`Staging`など）を受け取ります。

<a name="searching"></a>
### 検索

検索可能なメニューはすでにメモリ内にある選択肢をフィルタするため、数千人のユーザーから1人を選ぶにはまずすべてのユーザーを読み込む必要があります。代わりに、ユーザーが入力するたびにオプションをクエリする`c.Search`を使用します。Laravelはプロンプトを開いたときに空文字列から始まる現在のクエリであなたの関数を呼び出し、返された`console.Item`の結果を一覧表示します。`c.Select`と同様に、`c.Search`は選ばれたアイテムの`Value`を返します。

```go
userID, err := c.Search(ctx, "Which user?", func(ctx context.Context, query string) ([]console.Item[int64], error) {
	users, err := model.Query[models.User]().
		WhereContains("name", query).
		Limit(10).
		Get(ctx)
	if err != nil {
		return nil, err
	}

	items := make([]console.Item[int64], len(users))
	for i, user := range users {
		items[i] = console.Item[int64]{Value: user.ID, Label: user.Name, Hint: user.Email}
	}

	return items, nil
}, console.Placeholder("Search by name..."))
```

Laravelはプロンプトを再描画する前に各検索の完了を待つため、結果件数を制限し、クエリを高速に保ってください。検索関数がエラーを返す場合、`c.Search`はプロンプトを閉じてそのエラーを返します。ユーザーを導いたり、受け入れる前に選択された値をチェックしたりするために、`console.Hint`と`console.Validate`を渡すこともできます。

```go
userID, err := c.Search(ctx, "Which user?", findUsers,
	console.Hint("Search by name or email."),
	console.Validate(func(id int64) error {
		if id == 1 {
			return errors.New("That user is protected.")
		}

		return nil
	}),
)
```

検索プロンプトは`console.Default`を受け付けないため、コマンドが[非対話実行](#running-unattended)される場合は失敗します。値をフラグまたは位置引数としても受け付け、省略された場合にのみプロンプトを表示してください。

<a name="suggestions-and-multiline-answers"></a>
### 候補提示と複数行回答

`Ask`は、固定リストの`console.Suggest`またはこれまでに入力された内容の関数の`console.SuggestFunc`のいずれかから、ユーザーが入力するたびに回答を候補提示できます。Tabはハイライトされた候補を採用します。

```go
language, err := c.Ask(ctx, "Which language?", console.Suggest("Go", "Python", "TypeScript"))
if err != nil {
	return err
}

emails, err := db.Table("users").Pluck[string](ctx, "email")
if err != nil {
	return err
}

email, err := c.Ask(ctx, "Which user?", console.SuggestFunc(func(input string) []string {
	var matches []string
	for _, email := range emails {
		if strings.HasPrefix(email, input) {
			matches = append(matches, email)
		}
	}

	return matches
}))
```

候補はユーザーが入力できる内容を制限しないため、回答が既知のオプションと一致しなければならない場合は`console.Validate`を追加します。関数はユーザーが押すたびに実行されるので、このコマンドが`emails`を読み込むように、必要なものを先に読み込み、関数内でデータベースをクエリしないでください。

より長い回答には`console.Multiline()`を追加します。Enterを押すと新しい行が始まり、Escapeを押すと回答全体が表示され、その後Enterで送信されます。

```go
description, err := c.Ask(ctx, "Describe your project", console.Multiline())
```

<a name="running-unattended"></a>
### 非対話実行

デプロイスクリプトやcronジョブがコマンドを実行するとき、プロンプトに答える人はいません。`--no-interaction`（`-n`）を渡すと、各プロンプトはデフォルトを使用します。Laravelは標準入力がターミナルでない場合も同じことをします。デフォルトがないか検証に失敗した場合、プロンプトは質問名を含むエラーを返します。各プロンプトに有効なデフォルトを与えるか、`migrate --force`が確認をスキップするように、プロンプトをスキップするオプションを提供してください。

`--quiet`だけではプロンプトをオフしないため、完全に非対話で実行するには両方のオプションを渡します。

```shell
laravel user:create --quiet --no-interaction
```

<a name="showing-progress"></a>
## 進捗の表示

コマンドが数千件のレコードを処理するとき、プログレスバーは作業の進み具合を実行する人に示します。項目の総数がわかっている場合はプログレスバーを、わからない場合はスピナーを使用します。たとえば、このコマンドはプログレスバーを進めながら未公開の下書きを削除します。

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/model"

	"app/models"
)

// PrunePosts は未公開の下書きを削除する
type PrunePosts struct{}

func (*PrunePosts) Name() string        { return "posts:prune" }
func (*PrunePosts) Description() string { return "Delete every unpublished draft" }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
	if err != nil {
		return err
	}

	bar := c.Progress(len(drafts), "Deleting drafts...")

	for _, draft := range drafts {
		if err := model.Delete(ctx, &draft); err != nil {
			bar.Fail("Couldn't delete the drafts.")

			return err
		}

		bar.Advance(1)
	}

	bar.Finish("Drafts deleted.")

	return nil
}
```

スピナーは総数なしで同じライフサイクルに従います。

```go
spinner := c.Spinner("Loading users...")

users, err := model.Query[models.User]().Get(ctx)
if err != nil {
	spinner.Fail("Couldn't load the users.")

	return err
}

spinner.Finish("Users loaded.")
```

表示のラベルを変更するには`Message`を、その下に薄く表示するテキストを出すには`Hint`を呼び出します。すべてのプログレスバーやスピナーは`Finish`、`Cancel`、または`Fail`で終了します。これらのメソッドはターミナルの表示を変更するだけなので、コマンドも失敗させるには`Run`からエラーを返してください。`Advance`は複数のゴルーチンから同時に呼び出せます。

プログレスバーやスピナーが表示されている間、コマンドが書き込むメッセージ（`c.Warn`など）はその上に表示されます。開始する前にすべての質問を済ませ、一度に1つだけ表示してください。出力がターミナルでない場合（ログファイルなど）、プログレスバーはそれが終わるメッセージのみを表示します。

<a name="processing-collections"></a>
### コレクションの処理

`c.ProgressEach`はスライスの各項目に対して関数を実行し、それぞれの後にプログレスバーを進めます。以下は`ProgressEach`で書き直した`posts:prune`です。

```go
drafts, err := model.Query[models.Post]().WhereNull("published_at").Get(ctx)
if err != nil {
	return err
}

return c.ProgressEach(
	"Deleting drafts...",
	drafts,
	func(draft models.Post, bar *console.Progress) error {
		bar.Message("Deleting " + draft.Title + "...")

		return model.Delete(ctx, &draft)
	},
)
```

関数がエラーを返す場合、`ProgressEach`は即座に停止し、プログレスバーを失敗にし、そのエラーを返します。

<a name="running-work-with-a-spinner"></a>
### スピナーで処理を実行

`c.Spin`を使用すると、関数の実行中にスピナーを表示し、関数が返すものを返します。

```go
users, err := c.Spin("Loading users...", func() ([]models.User, error) {
	return model.Query[models.User]().Get(ctx)
})
```

関数がエラーを返す場合、スピナーは失敗を表示し、`Spin`はそのエラーを返します。

複数のプログレスバーやスピナーを1つの見出しの下にまとめて表示するには（たとえば独自のゴルーチンで動く処理の場合）、`c.ProgressGroup`が返す`*console.ProgressGroup`からそれらを開始し、その後`Finish`でそのグループを終了します。

<a name="handling-signals"></a>
## シグナルの処理

誰かがCtrl+Cを押したとき、またはプロセスマネージャが`SIGTERM`を送信したとき、オペレーティングシステムはコマンドにシグナルを送ります。デフォルトでは、Laravelはその後`Run`が受け取るコンテキストを終了するため、実行中のクエリは失敗します。あなたのコマンドがコンテキストのエラーをラップするエラーを返す場合、ステータス130で終了し、それ以上何も出力せず、2回目のCtrl+Cはプロセスを即座に終了します。

コマンドがステップの途中で停止すべきでないことがあります。終了する前に現在の作業単位を完了するには、シグナルをトラップします。シグナルを`Signals`メソッドに列挙すると、Laravelはコマンドのコンテキストを終了する代わりにそれらを`c.Signals`に送るため、安全なチェックポイントで停止できます。`console.ShutdownSignals()`は現在のプラットフォームの標準シャットダウンシグナル（Unixでは`os.Interrupt`と`SIGTERM`、Windowsでは`os.Interrupt`）を返します。たとえば、このコマンドは下書きを100件ずつ削除し、現在のページを終えた後に停止します。

```go
package commands

import (
	"context"
	"os"

	"go.laravel.com/console"
	"go.laravel.com/db"
)

// PrunePosts は未公開の下書きを削除する
type PrunePosts struct{}

func (*PrunePosts) Name() string         { return "posts:prune" }
func (*PrunePosts) Description() string  { return "Delete every unpublished draft" }
func (*PrunePosts) Signals() []os.Signal { return console.ShutdownSignals() }

func (*PrunePosts) Run(ctx context.Context, c *console.Console) error {
	for {
		ids, err := db.Table("posts").
			WhereNull("published_at").
			OrderBy("id").
			Limit(100).
			Pluck[int64](ctx, "id")
		if err != nil || len(ids) == 0 {
			return err
		}

		if _, err := db.Table("posts").WhereIn("id", ids).Delete(ctx); err != nil {
			return err
		}

		select {
		case <-c.Signals:
			c.Info("Stopped. Run the command again to delete the rest.")

			return console.Exit(130)
		default:
		}
	}
}
```

シグナルをトラップしてもコマンドは停止せず、終了ステータスも変わりません。また、2回目のCtrl+Cもプロセスを終了しません。中断時に`console.Exit(130)`を返すことはCtrl+Cに対する標準的なシェルの規約に従っており、呼び出すスクリプトは作業が完了していないことを知ることができます。回答を待っている間にシグナルが届くとプロンプトは停止し、コマンドはステータス130で終了します。

`os.Interrupt`はすべてのプラットフォームでCtrl+Cを処理します。Unixでは、`syscall.SIGTERM`、`syscall.SIGHUP`、`syscall.SIGQUIT`、`syscall.SIGUSR1`、`syscall.SIGUSR2`もトラップできます。

<a name="long-running-commands"></a>
### 長時間実行コマンド

`serve`、`queue:work`、または独自のフィードポーラのようなコマンドは停止されるまで実行されます。`select`でコンテキストを待ち、コンテキストが終了したら返ります。デフォルトでは、Laravelは各コマンドをその生存期間全体にわたって[トレース](tracing.md)スパン内で実行します。終了しないコマンドでは、そのスパンは永遠に開いたままになり、コマンドのすべての作業を1つの未完了のトレースにまとめます。`true`を返す`LongRunning`メソッドを追加すると、コマンドはスパンなしで実行されます。

```go
package commands

import (
	"context"
	"time"

	"go.laravel.com/console"

	"app/feeds"
)

// WatchFeeds は停止されるまで新しい投稿を取得する
type WatchFeeds struct{}

func (*WatchFeeds) Name() string        { return "feeds:watch" }
func (*WatchFeeds) Description() string { return "Fetch new posts from every feed until stopped" }
func (*WatchFeeds) LongRunning() bool   { return true }

func (*WatchFeeds) Run(ctx context.Context, c *console.Console) error {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	for {
		if err := feeds.Refresh(ctx); err != nil {
			return err
		}

		select {
		case <-ctx.Done():
			return nil
		case <-ticker.C:
		}
	}
}
```

作業がタイムテーブルでのみ発生すればよい場合は、代わりに[スケジュール](scheduling.md)し、コマンドを動かし続けるプロセスマネージャを不要にします。

長時間実行コマンドが、定期的なメンテナンスを必要とする状態をメモリに保持する場合（データベースにフラッシュするカウンタなど）、`true`を返す`WithTicks`メソッドを追加して、そのコマンドに対してアプリケーションの[ティック](tasks.md#ticks)を有効にします。

```go
func (*WatchFeeds) LongRunning() bool { return true }
func (*WatchFeeds) WithTicks() bool   { return true }
```

それらのティック内で、`laravel.CurrentHost(ctx)`は`HostCommand`を報告し、`Command`は`"feeds:watch"`に設定されます。また、`RunOnShutdown`を持つティックはコマンド終了時に最後にもう一度実行されます。

<a name="background-work"></a>
## バックグラウンド処理

コンソールコマンドと[スケジュールされたタスク](scheduling.md)は、ハンドラが`r.Background`を呼ぶのと同じように、`ctx`を`laravel.Background`に渡して[バックグラウンド処理](context.md#background-work)を開始できます。コマンドが返ると、Laravelはプロセスが終了する前にバックグラウンド処理が完了するのを待ちます。たとえば、このコマンドは投稿をバックグラウンドでWebhookに通知します。

```go
package commands

import (
	"context"

	laravel "go.laravel.com"
	"go.laravel.com/console"
	"go.laravel.com/httpclient"
	"go.laravel.com/model"

	"app/models"
)

// AnnouncePost は公開済みの投稿を通知する
type AnnouncePost struct{}

func (*AnnouncePost) Name() string        { return "posts:announce" }
func (*AnnouncePost) Description() string { return "Announce a post to the newsletter service" }

func (*AnnouncePost) Arguments() []laravel.Argument {
	return []laravel.Argument{
		{
			Name:        "ID",
			Description: "The ID of the post to announce",
			Required:    true,
		},
	}
}

func (*AnnouncePost) Run(ctx context.Context, c *console.Console) error {
	post, err := model.Find[models.Post](ctx, c.Args[0])
	if err != nil {
		return err
	}

	laravel.Background(ctx, func(ctx context.Context) error {
		_, err := httpclient.JSON(map[string]any{"post_id": post.ID, "title": post.Title}).
			EnsureSuccessful().
			Post(ctx, "https://example.com/webhooks/announcements")

		return err
	})

	c.Successf("Announcing %q.", post.Title)

	return nil
}
```

Laravelは最大で`SERVER_SHUTDOWN_TIMEOUT`（デフォルトでは20秒）待機し、その後、まだ実行中の作業のコンテキストをキャンセルします。バックグラウンド処理のエラーとパニックは、コマンドの終了ステータスを変更せずにログに記録されます。

<a name="testing-commands"></a>
## コマンドのテスト

コマンドをテストするには、[`laraveltest.New`](testing.md#configuring-your-tests)でテストクライアントを構築し、コマンドライン（`laravel`の後の部分）をその`Command`メソッドに渡します。

```go
package feature_test

import (
	"testing"

	"go.laravel.com/date"
	"go.laravel.com/db"

	"app/tests"
)

func TestPruningDeletesOnlyStaleDrafts(t *testing.T) {
	client := tests.New(t)
	now := date.Now(client.Context())

	err := db.Table("posts").Insert(client.Context(),
		db.Values{"title": "Old draft", "updated_at": now.AddDate(0, -2, 0)},
		db.Values{"title": "Older draft", "updated_at": now.AddDate(0, -3, 0)},
		db.Values{"title": "New draft", "updated_at": now},
	)
	if err != nil {
		t.Fatal(err)
	}

	client.Command("posts:prune --days=30").
		AssertSuccessful().
		AssertErrorOutputContains("Deleted 2 drafts.")

	client.AssertDatabaseMissing("posts", db.Values{"title": "Old draft"})
	client.AssertDatabaseHas("posts", db.Values{"title": "New draft"})
}
```

コマンドはテストクライアントのデータベースを使ってテストのプロセス内で実行されるため、テストが作成した行を参照します。Laravelは標準出力と標準エラーを別々にキャプチャします。`Line`と`Table`の結果は標準出力（`AssertOutputContains`）へ、メッセージ（`Info`、`Success`、`Warn`、`Error`から）と`Run`が返すエラーは標準エラー（`AssertErrorOutputContains`）へ送られます。出力が存在しないことを確認するには`AssertOutputMissing`、`AssertErrorOutputMissing`、`AssertNoOutput`を、終了ステータスを確認するには`AssertExitCode`または`AssertFailed`を使用します。

`Command`はコマンドラインをスペースで分割し、引用符は単語を1つの引数にまとめます。正確な引数文字列を渡すには、`CommandArgs`を使用します。

```go
client.CommandArgs([]string{"posts:publish", "42", "--force"}).AssertSuccessful()
```

プロンプトをテストするには、コマンドが尋ねる順序で、各質問に`laraveltest.Answer`を渡します。

```go
client.Command("user:create",
	laraveltest.Answer("What is the user's name?", "Taylor"),
	laraveltest.Answer("What is their email address?", "taylor@laravel.com"),
	laraveltest.Answer("Choose a password", "secret-password"),
	laraveltest.Answer("Create the user?", "yes"),
).AssertSuccessful()
```

`MultiChoice`にはカンマで区切られた選択肢（`"admin, editor"`など）で回答し、`Select`または`MultiSelect`にはアイテムのラベル（`"Staging"`など）で、複数行プロンプトには`\n`で結合した行で回答します。`c.Search`プロンプトには、実行するクエリと、選ぶ結果のラベルまたは1始まりの位置を指定して`laraveltest.AnswerSearch`を渡します。

```go
client.Command("users:ban",
	laraveltest.AnswerSearch("Which user?", "tay", "Taylor Otwell"),
	laraveltest.Answer("Ban this user?", "yes"),
).AssertSuccessful()
```

コマンドが尋ねる質問が次の回答と一致しない場合、または回答した質問を一度も尋ねない場合、テストは失敗します。回答がなければ、`-n`と同様に、各プロンプトはデフォルトを使用します。

シグナルトラップをテストするには、`laraveltest.Signal`で模擬シグナルを送信します。

```go
client.Command("posts:prune", laraveltest.Signal(os.Interrupt)).
	AssertExitCode(130).
	AssertErrorOutputContains("Stopped.")
```

> [!WARNING]
> コマンドはテスト内で実際の処理を行います。たとえば、`key:generate`を`--show`なしで実行すると`.env`ファイルに書き込みます。`serve`はコンテキストが終了するまで返らないため、代わりに[HTTPテスト](testing.md#making-requests)でルートをテストしてください。
