# 暗号化

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [暗号化キーのローテーション](#rotating-your-encryption-key)
- [エンクリプタの使用](#using-the-encrypter)
    - [値の暗号化](#encrypting-a-value)
    - [値の復号](#decrypting-a-value)
    - [他の型の暗号化](#encrypting-other-types)
- [モデルのカラムの暗号化](#encrypting-model-columns)
    - [リストと構造体](#encrypted-lists-and-structs)
    - [暗号化されたカラムのクエリ](#querying-encrypted-columns)
    - [新しいキーでカラムを再暗号化](#re-encrypting-columns)

<a name="introduction"></a>
## イントロダクション

後で読み返す必要がある秘密の値、たとえば別のサービス用のユーザーのAPIトークンを保存しなければならない場合があります。[ハッシュ](hashing.md)では元の値を取り戻せないので役に立ちません。`crypt`パッケージはAES-256で値を暗号化し、それぞれをメッセージ認証コード（MAC）で署名するので、誰かが変更した値は復号に失敗します。

Laravelはセッションクッキーを含む[クッキー](cookies.md#cookies-and-encryption)にもこのエンクリプタを使用するため、自分でパッケージを呼び出さない場合でもアプリケーションはこのパッケージに依存しています。

<a name="configuration"></a>
## 設定

エンクリプタは`.env`ファイルの`APP_KEY`変数にあるキーを使用します。Laravel CLIは、[アプリケーションを作成する](installation.md#creating-your-application)ときにこのキーを設定します。アプリケーションを別のマシンにクローンした後など、まだ`.env`ファイルがない場合は、`key:generate`コマンドを実行してください。このコマンドは`.env.example`から`.env`を作成し、安全なランダムキーを書き込みます。

```shell
laravel key:generate
```

キーは秘密にしておいてください。キーを持つ人は、暗号化された値を読んだり、クッキーを偽造したり、アプリケーションが信頼する[署名付きURL](urls.md#signed-urls)を作成したりできます。

デフォルトでは、Laravelは`AES-256-CBC`で暗号化します。`APP_CIPHER`を使用して`AES-128-CBC`、`AES-128-GCM`、または`AES-256-GCM`を選択できます。AES-128の暗号はより短いキーを使うので、`APP_KEY`を生成する前に暗号を設定してください。後から暗号を変更すると、`APP_PREVIOUS_KEYS`に古いキーが列挙されていても、暗号化したものはすべて読めなくなります。

<a name="rotating-your-encryption-key"></a>
### 暗号化キーのローテーション

アプリケーションのキーを変更すると、セッションクッキーを含む暗号化されたクッキーがすべて読めなくなり、すべてのユーザーがログアウトされます。古いキーで暗号化したその他の値も復号できなくなります。

これを避けるには、古いキーを`APP_PREVIOUS_KEYS`に、`APP_KEY`に設定したときとまったく同じ形式で、カンマ区切りにして列挙します。

```ini
APP_KEY=base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY=
APP_PREVIOUS_KEYS=base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w=
```

Laravelは常に現在のキーで暗号化します。復号するときはまず現在のキーを試し、次に各以前のキーを試すので、ユーザーはログインしたままになり、すでに送信した署名付きURLやパスワードリセットリンクも引き続き機能します。

キーをローテーションするには、現在の`APP_KEY`を`APP_PREVIOUS_KEYS`にコピーしてから、新しいキーを生成します。`key:generate`はすでに設定されているキーの置き換えを拒否するので、`--force`を渡してください。

```shell
laravel key:generate --force
```

データベース内の値は、何かが再び書き込むまで古いキーで暗号化されたままなので、それらの行を新しいキーに移すまで古いキーを`APP_PREVIOUS_KEYS`に残しておいてください。方法については、[新しいキーでカラムを再暗号化](#re-encrypting-columns)を参照してください。

<a name="using-the-encrypter"></a>
## エンクリプタの使用

`crypt`パッケージは、文字列やその他の値を自分で暗号化・復号するための関数を提供します。各関数は渡したコンテキストからキーを見つけるので、ハンドラは`r`を渡し、ジョブやコマンドは受け取った`ctx`を渡します。モデルのフィールドをLaravelに暗号化・復号させたい場合は、[モデルのカラムの暗号化](#encrypting-model-columns)を参照してください。

<a name="encrypting-a-value"></a>
### 値の暗号化

文字列は`crypt.EncryptString`で暗号化できます。`users`テーブルにNULL許容の`github_token`カラムがあり、それが`User`モデルの`*string`フィールドに保持されていて、設定ページでユーザーがGitHubトークンを貼り付けられるとします。次に示す、ログインユーザー用のルート上のハンドラは、GitHubトークンを保存する前に暗号化します。

```go
package settings

import (
	"go.laravel.com/crypt"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type GitHubToken struct {
	Token string `json:"token"`
}

func (f *GitHubToken) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Token, rule.Required))
}

func StoreGitHubToken(r *web.Request) *web.Response {
	form, err := r.Validate[GitHubToken]()
	if err != nil {
		return web.Fail(err)
	}

	githubToken, err := crypt.EncryptString(r, form.Token)
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": githubToken}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings")
}
```

<a name="decrypting-a-value"></a>
### 値の復号

値は`crypt.DecryptString`で復号できます。誰かが値を変更した場合や、もう持っていないキーで暗号化された場合など、値を復号できないときはエラーを返します。次のハンドラは、上のハンドラが保存したトークンを復号し、それを[HTTPクライアント](http-client.md)経由でGitHubのAPIに渡してユーザーのリポジトリを同期します。

```go
import "go.laravel.com/httpclient"

func SyncRepositories(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.GitHubToken == nil {
		return web.Redirect("/settings")
	}

	token, err := crypt.DecryptString(r, *user.GitHubToken)
	if err != nil {
		return web.Redirect("/settings").With("status", "Please connect your GitHub account again.")
	}

	if _, err := httpclient.Token(token).Get(r, "https://api.github.com/user/repos"); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/repositories")
}
```

失敗を処理する必要がない場合は、エラーを`web.Fail`に渡してください。代わりにリクエストはサーバエラーになります。

<a name="encrypting-other-types"></a>
### 他の型の暗号化

構造体など、文字列ではない値を暗号化するには、`crypt.Encrypt`を使用します。JSONにエンコードできる任意の値を暗号化し、`crypt.Decrypt`がそれを元の型に戻します。次に示す、ログインユーザー用のルート上の[ソーシャルログイン](social-login.md)コールバックは、GitHubが発行したトークンを同じNULL許容の`github_token`カラムに保存します。

```go
package github

import (
	"go.laravel.com/auth/social"
	"go.laravel.com/crypt"
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/web"

	"app/models"
)

func Callback(r *web.Request) *web.Response {
	profile, err := social.User(r, social.GitHub)
	if err != nil {
		return web.Fail(err)
	}

	githubToken, err := crypt.Encrypt(r, profile.Token)
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": githubToken}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/repositories")
}
```

カラムを読み戻すときは、`crypt.Decrypt`に暗号化したときの型を角かっこで指定します。

```go
token, err := crypt.Decrypt[social.Token](r, *user.GitHubToken)
if err != nil {
	return web.Fail(err)
}

// token.AccessでGitHubを呼び出す
```

<a name="encrypting-model-columns"></a>
## モデルのカラムの暗号化

設定ページで入力されたサードパーティのAPIトークンなど、機密性の高い値を[モデル](models.md)に保存する場合は、フィールドを`crypt.Encrypted[string]`として宣言します。Laravelは作成や更新が値を書き込むたびに暗号化し、クエリがモデルを読み込むたびに復号するので、コードは平文の値を扱い、データベースには暗号文だけが保持されます。

暗号文は暗号化する値より長く、その長さも変わるので、マイグレーションでは`table.Text("github_token").Nullable()`のようにカラムに`text`型を指定してください。次に、モデルでフィールドを宣言します。ポインタはNULL許容カラムを表すので、トークンを持たないユーザーのフィールドは`nil`になります。

```go
// models/user.go
package models

import "go.laravel.com/crypt"

type User struct {
	ID          int64                    `json:"id"`
	Name        string                   `json:"name"`
	GitHubToken *crypt.Encrypted[string] `json:"-" db:"github_token"`
}
```

`db`タグはカラム名を指定します。フィールド名をスネークケースにすると`git_hub_token`になるからです。

[パスワードハッシュ](hashing.md#storing-hashes)と同様に、暗号化された値はレスポンスに含まれません。`Encrypted`の値は`Encrypted([redacted])`と出力され、JSONへのエンコードを拒否するので、モデルを含むページやJSONレスポンスは、フィールドに`json:"-"`をタグ付けするまでエラーで失敗します。レスポンスに平文の値が必要な場合は、自分で渡してください。

作成や更新は平文の値を受け付けます。たとえば、次のハンドラは設定フォームから送信されたAPIトークンを保存します。

```go
package settings

import (
	"go.laravel.com/db"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type GitHubToken struct {
	Token string `json:"token"`
}

func (f *GitHubToken) Rules() validation.Rules {
	return validation.For(f, rule.Field(&f.Token, rule.Required))
}

func StoreGitHubToken(r *web.Request) *web.Response {
	form, err := r.Validate[GitHubToken]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	if err := model.Update(r, user, db.Values{"github_token": form.Token}); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/settings")
}
```

フィールドを自分で設定する場合、たとえば`model.Create`を呼び出す前は、`user.GitHubToken = new(crypt.NewEncrypted(token))`のように、`crypt.NewEncrypted`で平文の値をラップします。

読み込まれたモデルは復号された値をフィールドの`Value`に保持するので、`string`を受け取る任意の関数に渡せます。

```go
import "go.laravel.com/httpclient"

func SyncRepositories(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if user.GitHubToken == nil {
		return web.Redirect("/settings")
	}

	_, err := httpclient.Token(user.GitHubToken.Value).
		Get(r, "https://api.github.com/user/repos")
	if err != nil {
		return web.Fail(err)
	}

	// …

	return web.Redirect("/repositories")
}
```

読み込み時は現在のキーで復号し、次に`APP_PREVIOUS_KEYS`の各キーで復号します。もう持っていないキーで暗号化した値など、どのキーでも値を復号できない場合、クエリはカラム名を示すエラーで失敗します。

<a name="encrypted-lists-and-structs"></a>
### リストと構造体

リストやマップを暗号化するには、フィールドを`crypt.Encrypted[[]string]`や`crypt.Encrypted[map[string]string]`のようにスライスやマップの`Encrypted`として宣言すると、LaravelがそのJSONを暗号化します。たとえば、`User`モデルに緊急連絡先の電話番号のリストを保存できます。

```go
EmergencyNumbers *crypt.Encrypted[[]string] `json:"-"`
```

作成や更新は`db.Values{"emergency_numbers": numbers}`のように平文のスライスを受け付け、読み込まれたフィールドはそれを`Value`に保持するので、`len(user.EmergencyNumbers.Value)`で番号の数を数えられます。

独自の構造体を暗号化するには、JSONカラムの場合と同じように、そのフィールドに`json`タグを付けます。次の例では、プロジェクトがデプロイのたびに呼び出すWebhookのURLと署名シークレットを保存します。

```go
package models

import "go.laravel.com/crypt"

type DeployHook struct {
	URL    string `json:"url"`
	Secret string `json:"secret"`
}

type Project struct {
	ID         int64                        `json:"id"`
	DeployHook *crypt.Encrypted[DeployHook] `json:"-"`
}
```

更新は平文の構造体を受け付けます。

```go
hook := models.DeployHook{URL: url, Secret: secret}

if err := model.Update(r, &project, db.Values{"deploy_hook": hook}); err != nil {
	return web.Fail(err)
}
```

[ソーシャルログイン](social-login.md)の`social.Token`型も、OAuthトークンを保存するために`crypt.Encrypted[social.Token]`の中で使用できます。`crypt.Encrypted[string]`は生の文字列を暗号化し、その他の型は先にJSONとしてエンコードされます。

<a name="querying-encrypted-columns"></a>
### 暗号化されたカラムのクエリ

同じ値を2回暗号化すると2つの異なる暗号文になるので、データベースは暗号化された値で行を検索できません。`Where("github_token", "=", token)`のような条件はどの行にも一致しませんが、`WhereNull`と`WhereNotNull`は引き続き機能します。クライアントが送信するAPIキーのような秘密の値で行を検索する必要がある場合は、その[ハッシュ](authentication.md#stateless-authentication)を別のインデックス付きカラムに保存し、代わりにそのカラムをクエリしてください。

<a name="re-encrypting-columns"></a>
### 新しいキーでカラムを再暗号化

[暗号化キーをローテーション](#rotating-your-encryption-key)した後も、データベース内の値は何かが再び書き込むまで古いキーで暗号化されたままです。`UsesPreviousKey`は、以前のキーがフィールドの値を復号したかどうかを報告します。更新は値が変わっていないカラムをスキップしますが、以前のキーで復号したフィールドは常に書き込むので、同じ値を代入すると現在のキーで再暗号化されます。`APP_PREVIOUS_KEYS`から古いキーを削除する前に、まだそれが必要な行を再暗号化してください。たとえば、次の[コマンド](console.md#writing-commands)はすべてのユーザーのGitHubトークンを現在のキーに移します。

```go
package commands

import (
	"context"

	"go.laravel.com/console"
	"go.laravel.com/db"
	"go.laravel.com/model"

	"app/models"
)

// ReencryptTokensはすべてのユーザーのGitHubトークンを現在のキーで暗号化する。
type ReencryptTokens struct{}

func (*ReencryptTokens) Name() string { return "users:reencrypt-tokens" }

func (*ReencryptTokens) Description() string {
	return "Encrypt every user's GitHub token with the current key"
}

func (*ReencryptTokens) Run(ctx context.Context, c *console.Console) error {
	users := model.Query[models.User]().WhereNotNull("github_token")

	for user, err := range users.LazyByID(ctx, 100) {
		if err != nil {
			return err
		}
		if !user.GitHubToken.UsesPreviousKey() {
			continue
		}

		if err := model.Update(ctx, &user, db.Values{
			"github_token": user.GitHubToken.Value,
		}); err != nil {
			return err
		}
	}

	c.Success("Tokens re-encrypted.")

	return nil
}
```

コンソールガイドの[コマンドの登録](console.md#registering-commands)の節で説明されているように、コマンドを`commands/commands.go`の`All`リストに追加し、新しいキーをデプロイした後に実行します。

```shell
laravel users:reencrypt-tokens
```
