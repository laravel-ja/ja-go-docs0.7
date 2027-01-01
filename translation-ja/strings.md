# 文字列と数値

- [イントロダクション](#introduction)
- [利用可能な関数](#available-functions)
    - [大文字と小文字](#case)
    - [複数形](#plurals)
    - [部分文字列](#substrings)
    - [置換](#replacing)
    - [短縮と折り返し](#shortening-and-wrapping)
    - [パディング、マスキング、クリーニング](#padding-masking-and-cleaning)
    - [マッチング](#matching)
- [ランダムな文字列と識別子](#random-strings-and-identifiers)
- [数値](#numbers)
    - [金額](#money)

<a name="introduction"></a>
## イントロダクション

Laravelには、URLスラッグの生成、フィールドラベルの整形、プレビューの切り詰めといった一般的なタスクのための、さまざまな文字列ヘルパが`str`パッケージに含まれています。その相棒である`number`パッケージは、件数、ファイルサイズ、金額を人に読みやすい形に整形します。どちらもただの関数なので、ハンドラ、メール、コマンドなど、アプリケーションのどこからでも呼び出せます。

```go
import (
	"go.laravel.com/number"
	"go.laravel.com/str"
)

slug := str.Slug("My First Post")                                      // my-first-post
label := str.Headline("first_name")                                    // First Name
table := str.Plural(str.Snake("BlogPost"))                             // blog_posts
preview := str.Limit("Thanks for the detailed write-up on queues", 20) // Thanks for the detai...
views := number.Abbreviate(1_250_000)                                  // 1.3M
```

すべての長さ、位置、幅はバイト数ではなくUnicode文字を数えるので、`str.Take("这是一段中文", 2)`は`"这是"`を返します。

どのビューでも`title`や`round`のようないくつかの整形関数をすでに呼び出せます。このページの別の関数（たとえば`str.Limit`や`number.Cents`など）をビューで使うには、テンプレートガイドの[独自の関数](templates.md#functions-of-your-own)のセクションを参照してください。

<a name="available-functions"></a>
## 利用可能な関数

以下の表は、`str`パッケージの関数をカテゴリ別にまとめたものです。

<a name="case"></a>
### 大文字と小文字

これらの関数を使って、識別子やタイトルを命名規則の間で変換できます。

| 関数 | 結果 |
| --- | --- |
| `str.Snake("BlogPost")` | `blog_post` |
| `str.Snake("UserID")` | `user_id` |
| `str.Kebab("BlogPost")` | `blog-post` |
| `str.Studly("blog_post")` | `BlogPost` |
| `str.Camel("blog_post")` | `blogPost` |
| `str.Title("a nice title uses the correct case")` | `A Nice Title Uses The Correct Case` |
| `str.Headline("EmailNotificationSent")` | `Email Notification Sent` |
| `str.UpperFirst("taylor otwell")` | `Taylor otwell` |
| `str.LowerFirst("Taylor")` | `taylor` |
| `str.SplitUpper("laravelFramework")` | `["laravel" "Framework"]` |
| `str.Slug("Hello World!")` | `hello-world` |
| `str.SlugWith("Hello World!", "_")` | `hello_world` |
| `str.ASCII("Ünïcödé")` | `Unicode` |

連続した大文字はひとつの単語としてまとまります。そのため`UserID`のようなGoのフィールドは`user_id`になります。スラッグはアクセント付きの文字を保持するので、`str.Slug("Café")`は`café`です。アクセントも取り除くには、`str.Slug(str.ASCII("Café"))`のように先に`str.ASCII`を呼び出します。

大文字と小文字の変換には、標準ライブラリの`strings.ToUpper`と`strings.ToLower`を使用します。

<a name="plurals"></a>
### 複数形

| 関数 | 結果 |
| --- | --- |
| `str.Plural("photo")` | `photos` |
| `str.Plural("category")` | `categories` |
| `str.Plural("child")` | `children` |
| `str.Plural("BlogPost")` | `BlogPosts` |
| `str.Singular("blog_posts")` | `blog_post` |
| `str.Singular("people")` | `person` |

`str.Plural`と`str.Singular`は英語の規則を使用します。`BlogPost`のような名前では、最後の単語だけを変化させ、大文字と小文字の使い方を保持します。

投稿のコメント数など、何かの数を表示するときは、その数を`str.Plural`に渡します。数が1のときは単語をそのまま返し、それ以外の数では複数形を返すので、単数形のための`if`は必要ありません。

```go
// 1件のコメント、または3件のコメント
summary := fmt.Sprintf("%d %s", len(comments), str.Plural("comment", len(comments)))
```

<a name="substrings"></a>
### 部分文字列

これらの関数は、検索文字列や文字数で文字列を切り出します。

| 関数 | 結果 |
| --- | --- |
| `str.After("app/Http/Kernel", "/")` | `Http/Kernel` |
| `str.AfterLast("app/Http/Kernel", "/")` | `Kernel` |
| `str.Before("app/Http/Kernel", "/")` | `app` |
| `str.BeforeLast("app/Http/Kernel", "/")` | `app/Http` |
| `str.Between("[a] and [b]", "[", "]")` | `a] and [b` |
| `str.BetweenFirst("[a] and [b]", "[", "]")` | `a` |
| `str.Take("Build something amazing!", 5)` | `Build` |

文字列に検索対象が含まれていない場合、これらの関数は文字列全体を返します。支払メモから請求書番号を読み取る場面のように、検索対象があったかどうかをコードで知る必要がある場合は、検索対象が見つかったかどうかも返す標準ライブラリの`strings.Cut`を使用します。

URLの`https://`など、プレフィックスやサフィックスを1回だけ取り除くには、`strings.TrimPrefix`と`strings.TrimSuffix`を使用します。

<a name="replacing"></a>
### 置換

| 関数 | 結果 |
| --- | --- |
| `str.Start("this/string", "/")` | `/this/string` |
| `str.Finish("this/string", "/")` | `this/string/` |
| `str.ReplaceLast("the fox the dog", "the", "a")` | `the fox a dog` |
| `str.ReplaceStart("Hello World", "Hello", "Laravel")` | `Laravel World` |
| `str.ReplaceEnd("Hello World", "World", "Laravel")` | `Hello Laravel` |
| `str.Swap("Tacos are great!", map[string]string{"Tacos": "Burritos", "great": "fantastic"})` | `Burritos are fantastic!` |

`str.Start`と`str.Finish`は、文字列がプレフィックスやサフィックスのコピーをちょうど1つだけ先頭または末尾に持つようにします。そのため`str.Start("//this/string", "/")`も`/this/string`です。`str.ReplaceStart`と`str.ReplaceEnd`は、文字列が検索対象で始まるか終わる場合にだけテキストを変更します。`str.Swap`はマップのすべてのキーを1回のパスで置き換えるので、置換結果がもう一度置き換えられることはありません。

すべての一致を置換するには、標準ライブラリの`strings.ReplaceAll`を使用します。最初の1つだけを置換するには、`strings.Replace(s, search, replace, 1)`を使用します。

<a name="shortening-and-wrapping"></a>
### 短縮と折り返し

一覧に長い投稿やコメントを表示するときは、枠に収まるプレビューが欲しくなります。`str.Limit`は文字数で切り詰め、`str.Words`は単語数で切り詰めます。

| 関数 | 結果 |
| --- | --- |
| `str.Limit("The quick brown fox", 9)` | `The quick...` |
| `str.LimitWith("The quick brown fox", 9, " →")` | `The quick →` |
| `str.Words("Perfectly balanced, as all things should be.", 3)` | `Perfectly balanced, as...` |
| `str.WordsWith("Perfectly balanced, as all things should be.", 3, " >>>")` | `Perfectly balanced, as >>>` |
| `str.Excerpt("This is my name", "my", 3)` | `"...is my na..."`, `true` |
| `str.WordWrap("The quick brown fox", 10)` | `The quick\nbrown fox` |
| `str.WordCount("Hello   world")` | `2` |

`str.Limit`と`str.Words`は文字列を切り詰めるときだけ末尾を追加し、末尾は上限に数えられません。`str.Excerpt`はフレーズの最初の一致を大文字と小文字を区別せずに探し、その前後それぞれに最大で指定した文字数を含めて返します。フレーズが含まれていない場合は`false`を返すので、検索結果ページはプレビューにフォールバックできます。

```go
excerpt, ok := str.Excerpt(post.Body, query, 40)
if !ok {
	excerpt = str.Limit(post.Body, 80)
}
```

<a name="padding-masking-and-cleaning"></a>
### パディング、マスキング、クリーニング

| 関数 | 結果 |
| --- | --- |
| `str.PadStart("42", 5, '0')` | `00042` |
| `str.PadEnd("James", 10, '-')` | `James-----` |
| `str.PadBoth("James", 10, '_')` | `__James___` |
| `str.Mask("taylor@example.com", '*', 3)` | `tay***************` |
| `str.Mask("4242424242424242", '*', 0, -4)` | `************4242` |
| `str.Squish("  laravel    framework  ")` | `laravel framework` |
| `str.Deduplicate("/docs//strings///methods", '/')` | `/docs/strings/methods` |
| `str.Digits("(555) 123-4567")` | `5551234567` |

`str.Mask`は、文字位置から文字列の末尾までをマスクします。長さも渡せて、負の長さを渡すと末尾のその文字数だけはマスクせずに残します。そのためカード番号の最後の4桁だけを表示するには、`0`から長さ`-4`でマスクします。負の位置は末尾から数えます。文字列がすでに渡した幅と同じ幅である場合、パディング関数は文字列を変更せずに返します。

<a name="matching"></a>
### マッチング

`str.Resembles`は、`*`が任意の文字（0文字を含む）に一致するパターンに対して文字列を照合します。一致は大文字と小文字を区別し、文字列全体をカバーする必要があるため、パスをパターンの一覧に対してチェックするのに便利です。

```go
str.Resembles("posts/1/edit", "posts/*") // true
str.Resembles("posts/1/edit", "*/edit")  // true
str.Resembles("posts", "posts/*")        // false
```

単なる部分文字列、プレフィックス、サフィックスには、標準ライブラリの`strings.Contains`、`strings.HasPrefix`、`strings.HasSuffix`を使用します。より複雑なパターンには、標準ライブラリの[`regexp`](https://pkg.go.dev/regexp)パッケージを使用します。

<a name="random-strings-and-identifiers"></a>
## ランダムな文字列と識別子

招待リンク、APIトークン、一意の識別子を生成するときは、`str`パッケージの関数を使用します。これらの関数は、オペレーティングシステムの暗号論的に安全な乱数生成器である`crypto/rand`から値を取得します。

```go
token := str.Random(40)      // 英字と数字で40文字
password := str.Password(16) // 英字、数字、記号
id := str.UUID()             // バージョン4のUUID
ordered := str.UUID7()       // 時刻順に並ぶバージョン7のUUID
ulid := str.ULID()           // 01arz3ndektsv4rrffq69g5favのようなULID
```

`str.UUID7`と`str.ULID`は先頭に作成タイムスタンプを埋め込むため、時系列で並び、データベースのインデックスにきれいに追記できるので、ランダムな`str.UUID`の値よりも主キーに適しています。`uuid`カラムには`str.UUID7`を、より短い26文字のキーには`str.ULID`を選んでください。

これらの関数はそれぞれ`string`を返します。文字列の[主キー](models.md#primary-keys)を持つモデルはIDを自動生成しないので、モデルを作成する前にIDを設定します。

```go
post := models.Post{ID: str.UUID7(), Title: "My first post"}
if err := model.Create(r, &post); err != nil {
	return web.Fail(err)
}
```

<a name="numbers"></a>
## 数値

件数、ファイルサイズ、順位を表示するときは、`1234567`ではなく`1,234,567`のように、人が読む形で整形したいものです。`number`パッケージがこれを担当し、その関数はどれも任意の整数型や浮動小数点型を受け取るので、モデルの`int64`の件数や`float64`の平均を変換せずにそのまま渡せます。

| 関数 | 結果 |
| --- | --- |
| `number.Format(1234567)` | `1,234,567` |
| `number.Format(1234.567, 2)` | `1,234.57` |
| `number.Abbreviate(1_250_000)` | `1.3M` |
| `number.FileSize(1536)` | `1.5 KB` |
| `number.Percentage(87.25, 1)` | `87.3%` |
| `number.Ordinal(22)` | `22nd` |

半分は0から遠い方向に丸められるので、`number.Format(1234.5)`は`1,235`です。どの関数も英語の形式を使用し、千の位にカンマ、小数の前にピリオドを置きます。

<a name="money"></a>
### 金額

金額には正確な値が必要なので、合計に浮動小数点の誤差が混じることはありません。アプリケーションは金額をセント単位の整数として、または`decimal`カラムの[`numeric.Decimal`](database.md#dates-times-and-decimals)として保存します。`number.Cents`はセント単位で保存された金額を表示し、`number.Currency`は単位そのままの金額を表示します。

```go
number.Cents(199950, "USD")    // $1,999.50
number.Currency(19.5, "EUR")   // €19.50
number.Currency(1999.5, "CHF") // 1,999.50 CHF
```

`USD`、`EUR`、`GBP`、`JPY`、`CAD`、`AUD`は記号を金額の前に表示します。それ以外の通貨はコードを金額の後に表示します。円やウォンのように補助単位を持たない通貨は小数を表示せず、その金額は単位そのままで保存されるため、`number.Cents`は割り算しません。

```go
number.Currency(1999, "JPY") // ¥1,999
number.Cents(1999, "JPY")    // ¥1,999
```

`numeric.Decimal`を表示するには、まず正確な計算で通貨の小数桁に丸め、次に`float64`として渡します。

```go
number.Currency(invoice.Total.Round(2).Float64(), "USD") // $1,883.55
```

> [!WARNING]
> `numeric.Decimal`は変換する前に丸めてください。`float64`はすべての半セントを正確に表せないため、丸めていない`1.005`は`$1.01`ではなく`$1.00`と表示されます。
