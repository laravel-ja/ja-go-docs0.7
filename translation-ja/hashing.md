# ハッシュ

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [Bcryptオプション](#bcrypt-options)
    - [Argon2オプション](#argon2-options)
- [基本的な使い方](#basic-usage)
    - [パスワードのハッシュ](#hashing-passwords)
    - [ハッシュの保存](#storing-hashes)
    - [パスワードがハッシュと一致するか検証する](#verifying-that-a-password-matches-a-hash)
    - [パスワードの再ハッシュが必要か判断する](#determining-if-a-password-needs-to-be-rehashed)

<a name="introduction"></a>
## イントロダクション

`hash`パッケージは、bcrypt、Argon2i、Argon2idでユーザーのパスワードをハッシュします。これらのアルゴリズムはパスワードに最適です。各ハッシュにかかる計算量を調整でき、ハードウェアが速くなるにつれてそれを引き上げられるからです。パスワードのハッシュでは遅さが重要です。推測1回にかかる時間が長いほど、攻撃者が盗んだハッシュを解読するのに必要な時間も長くなります。

ほとんどのアプリケーションでは、`hash`パッケージを頻繁に呼び出す必要はありません。[認証](authentication.md)が、ユーザーのログイン時にパスワードハッシュを検証し、自動的にアップグレードし、ユーザーがパスワードを変更したときに新しいパスワードをハッシュします。ユーザーを作成するとき、たとえばサインアップハンドラやシーダでは、`hash.Make`を自分で呼び出してください。

<a name="configuration"></a>
## 設定

デフォルトでは、Laravelは`bcrypt`ドライバでパスワードをハッシュします。これはほとんどのアプリケーションに適しています。`HASH_DRIVER`環境変数を`bcrypt`、`argon2id`、`argon`のいずれかに設定することで、Argon2idやArgon2iに切り替えられます。

```ini
HASH_DRIVER=argon2id
```

[`laraveltest.New`](testing.md#configuring-your-tests)を使用するテストは、新しいアプリケーションのテストがそうであるように、パスワードハッシュが高速なままになるよう、bcryptとArgon2の両方のコスト設定を自動的に引き下げます。

<a name="bcrypt-options"></a>
### Bcryptオプション

`bcrypt`ドライバを使用する場合、Laravelはデフォルトで12ラウンドでパスワードをハッシュします。`BCRYPT_ROUNDS`（`4`から`31`の間）でワークファクタを変更できます。ラウンドが1増えるごとにハッシュにかかる時間は2倍になります。

```ini
BCRYPT_ROUNDS=12
```

<a name="argon2-options"></a>
### Argon2オプション

`argon2id`または`argon`ドライバを使用する場合、環境変数でメモリコスト（キビバイト単位）、反復回数、スレッド数を調整できます。

```ini
HASH_DRIVER=argon2id
ARGON_MEMORY=65536
ARGON_TIME=4
ARGON_THREADS=1
```

> [!NOTE]
> 同時に実行される各Argon2ハッシュは、実行中に`ARGON_MEMORY`キビバイトを割り当てます。デフォルトの`65536`（64 MiB）では、16件の同時ログインが約1 GiBのメモリを使用します。サーバのメモリ上限が厳しい場合は`ARGON_MEMORY`を下げてください。

<a name="basic-usage"></a>
## 基本的な使い方

<a name="hashing-passwords"></a>
### パスワードのハッシュ

コンテキストとパスワードを渡して`hash.Make`を呼び出すことで、パスワードをハッシュできます。設定されたドライバとコスト設定でハッシュし、ユーザーテーブルに保存するハッシュを返します。このサインアップハンドラはフォームのパスワードをハッシュし、ユーザーを作成します。

```go
package registrations

import (
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

type SignUp struct {
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"password"`
}

func (f *SignUp) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Name, rule.Required, rule.Max(255)),
		rule.Field(&f.Email, rule.Required, rule.Email),
		rule.Field(&f.Password, rule.Required, rule.Min(8), hash.Password, rule.Confirmed),
	)
}

func Store(r *web.Request) *web.Response {
	form, err := r.Validate[SignUp]()
	if err != nil {
		return web.Fail(err)
	}

	hashed, err := hash.Make(r, form.Password)
	if err != nil {
		return web.Fail(err)
	}

	user := models.User{Name: form.Name, Email: form.Email, Password: hashed}
	if err := model.Create(r, &user); err != nil {
		return web.Fail(err)
	}

	return web.Redirect("/login")
}
```

ハンドラは`r`を渡します。[シーダ](seeding.md)、[コマンド](console.md)、[キューに入ったジョブ](queues.md)は、受け取った`ctx`を渡します：`hash.Make(ctx, "password")`。

<a name="password-length"></a>
#### パスワードの長さ

Bcryptはパスワードの最初の72バイトのみを使用するため、`bcrypt`ドライバを使用するときは、`Make`はそれより長いパスワードを`hash.ErrTooLong`で拒否し、ユーザーをフォームに戻すのではなく`422`エラーページで応答します。上のサインアップフォームのように、パスワードフィールドに`hash.Password`ルールを指定してください。すると`bcrypt`では長いパスワードは代わりにバリデーションで失敗し、ユーザーのパスワードフィールドに "The password field must not be greater than 72 bytes." と表示されます。`argon`と`argon2id`では、`hash.Password`は任意の長さのパスワードを受け付けます。

`rule.Max(72)`はbcryptには不十分です。文字数を数えるからであり、ASCII以外の文字は1バイトより多くを占有します。たとえば25文字の日本語のパスフレーズは`rule.Max(72)`を通過しますが、75バイトになります。

<a name="storing-hashes"></a>
### ハッシュの保存

ハッシュはユーザーモデルの`string`フィールドに保存し、そのフィールドに`json:"-"`タグを付けます。新しいアプリケーションの`User`モデル（`models/user.go`）は、すでにそうなっています。他のフィールドを省略した状態は次のとおりです。

```go
package models

type User struct {
	ID       int64  `json:"id"`
	Name     string `json:"name"`
	Email    string `json:"email"`
	Password string `json:"-"`
}
```

`json:"-"`タグは、ユーザーを含むすべてのInertiaページとJSONレスポンスからハッシュを締め出します。このタグがなければ、それらのレスポンスはユーザーのパスワードハッシュをブラウザに送信してしまうので、ハッシュを保持するフィールドには必ずこのタグを付けてください。

<a name="verifying-that-a-password-matches-a-hash"></a>
### パスワードがハッシュと一致するか検証する

`hash.Check`は、フォームから受け取ったような平文のパスワードが、ユーザーの保存済みハッシュと一致するかを検証します。現在の`HASH_DRIVER`に関係なくbcrypt、Argon2i、Argon2idのハッシュを検証し、パスワードが一致しない場合や読み取れないハッシュの場合は`false`を返します。

```go
import "go.laravel.com/hash"

if hash.Check(form.Password, user.Password) {
	// パスワードが一致した場合
}
```

ユーザーをログインさせるには、代わりに[`auth.Attempt`](authentication.md#attempting-a-login)を使用してください。パスワードの検証を代行し、アカウントが存在するかどうかにかかわらず、失敗するまで同じだけ時間がかかります。

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### パスワードの再ハッシュが必要か判断する

`HASH_DRIVER`を切り替えたり、`BCRYPT_ROUNDS`や`ARGON_MEMORY`などのコスト設定を変更したりしても、データベースにすでにあるハッシュは古いアルゴリズムとパラメータを保持したままです。`hash.NeedsRehash`は、現在の設定と一致しないハッシュに対して`true`を返します。`Check`がパスワードを受け入れた直後、平文をまだ保持しているうちに、パスワードを再度ハッシュしてください。

```go
import (
	"go.laravel.com/db"
	"go.laravel.com/hash"
	"go.laravel.com/model"
	"go.laravel.com/web"
)

if hash.Check(form.Password, user.Password) {
	if hash.NeedsRehash(r, user.Password) {
		hashed, err := hash.Make(r, form.Password)
		if err != nil {
			return web.Fail(err)
		}

		if err := model.Update(r, &user, db.Values{"password": hashed}); err != nil {
			return web.Fail(err)
		}
	}

	// ユーザーをログインさせる
}
```

`auth.Attempt`がこれを代行するため、`HASH_DRIVER`を変更したりコスト設定を引き上げたりすると、各ユーザーのハッシュは次回ログイン時にアップグレードされます。新しいハッシュはユーザーを[他のデバイス](authentication.md#changing-a-password)からもログアウトさせるため、ハッシュ設定を変更すると、各ユーザーは他のデバイスから一度ログアウトされます。
