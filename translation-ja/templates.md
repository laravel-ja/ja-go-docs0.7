# テンプレート

- [イントロダクション](#introduction)
- [データの表示](#displaying-data)
    - [エスケープ](#escaping)
    - [データが存在しない場合](#missing-data)
    - [スクリプトへのデータ渡し](#passing-data-to-scripts)
    - [リテラル波括弧](#literal-braces)
    - [コメント](#comments)
- [式](#expressions)
    - [値、フィールド、項目](#values-fields-and-items)
    - [演算子](#operators)
- [制御構造](#control-structures)
    - [If文](#if-statements)
    - [値のチェック](#checking-values)
    - [ループ](#loops)
    - [ループインデックス](#the-loop-index)
    - [変数の設定](#setting-variables)
- [レイアウト](#layouts)
    - [ビューのインクルード](#including-views)
- [コンポーネント](#components)
    - [コンポーネントの属性](#component-attributes)
- [Laravelのヘルパ](#laravels-helpers)
    - [Viteによるアセット](#assets-with-vite)
    - [URL](#urls)
    - [headメタデータ](#head-metadata)
    - [フォームとCSRF](#forms-and-csrf)
    - [バリデーションエラーと以前の入力](#validation-errors-and-old-input)
    - [ユーザーとアビリティ](#users-and-abilities)
    - [フィーチャフラグ](#feature-flags)
    - [セッションデータ](#session-data)
- [値のフォーマット](#formatting-values)
    - [リストの操作](#working-with-lists)
    - [独自の関数](#functions-of-your-own)
- [空白制御](#whitespace-control)
- [テンプレートのデバッグ](#debugging-templates)

<a name="introduction"></a>
## イントロダクション

ほとんどのページは固定のHTMLだけでは済みません。たとえば、注文ページはログイン中のユーザーの注文を一覧し、新規登録フォームは前回の送信時のエラーを表示し、すべてのページは同じヘッダとフッタを共有します。Laravelの[ビュー](views.md)はGoの[`html/template`](https://pkg.go.dev/html/template)パッケージで書かれています。このパッケージが条件分岐、ループ、レイアウト、コンポーネントを提供し、値が現れる場所に応じてすべての値をエスケープします。Laravelは、ルートへのリンク、フォームの保護、アセットの読み込みなど、ほとんどのページが共有する作業のための関数を追加します。

> [!NOTE]
> ビューファイルの配置場所と、ハンドラがビューにデータを渡す方法については、[ビューガイド](views.md)を参照してください。テンプレート言語の完全なリファレンスについては、[`text/template`](https://pkg.go.dev/text/template)パッケージのドキュメントを参照してください。`html/template`はその構文を共有しています。

<a name="displaying-data"></a>
## データの表示

ビューに渡されたデータを表示するには、二重の波括弧で囲みます。ビューはハンドラから1つの値を受け取り、それをビューでは`.`と呼びます。`.Title`はその値の`Title`フィールドを読みます。たとえば、ハンドラが`web.View("posts.show", post)`を返す場合、テンプレートはその投稿を次のように表示できます。

```html
<!-- resources/views/posts/show.html -->

<article>
    <h1>{{.Title}}</h1>
    <p>{{.Votes}} votes</p>
</article>
```

波括弧の中では、[フォーマット関数](#formatting-values)に渡す値を含め、あらゆる[式](#expressions)が動作します。

```html
Hello, {{.User.Name | upper}}. You have {{len .Orders}} orders.
```

値は画像のURLや代替テキストなど、HTML属性の中にも表示できます。プレーンなHTMLと同じように、属性の値を引用符で囲んでください。

```html
<img src="{{.User.AvatarURL}}" alt="{{.User.Name}}">
```

すべてのビューは`config`でアプリケーションの名前、URL、その他の設定も読めます（たとえば`{{config.App.Name}}`）。

<a name="escaping"></a>
### エスケープ

すべての値は現れる場所に応じてエスケープされるので、`<script>`タグを含むユーザー入力はテキストとして表示され、決して実行されません。ユーザーが入力した`javascript:`リンクは`#ZgotmplZ`としてレンダされ、どこにも移動しません。`style`属性の値もユーザーが選んだ背景画像を追加できません。真偽値は`true`または`false`として表示されます: `aria-expanded="{{.Open}}"`。

スライスはGo独自の形式（`[go web]`など）で表示されます。リストを読みやすいテキストとして表示するには、`join`で項目を結合します: `{{.Tags | join ", "}}`。

信頼できるHTMLをそのまま表示するには（たとえば独自のMarkdownレンダの出力）、ハンドラから`template.HTML`として渡します。詳しくは、ビューガイドの[マークアップの受け渡し](views.md#passing-markup)の節を参照してください。

<a name="missing-data"></a>
### データが存在しない場合

ビューは、データに存在しないフィールドを読むと（`{{.Titel}}`のようなスペルミス）、レンダに失敗します。nilポインタを通じてフィールドを読む場合（たとえば、`User`がnilのゲスト向けページでの`{{.User.Name}}`）も失敗します。値が存在するときだけ何かを表示するには、`with`を使います。値が空またはnilのときは本体をスキップし、本体の中では`.`がその値になります。

```html
{{with .User}}
    Hello, {{.Name}}
{{else}}
    Hello, guest
{{end}}
```

マップはより寛容で、持っていないキーは何もレンダしません。単独で表示したnilポインタは`<nil>`としてレンダされるので、NULL許容のカラムには`default`でフォールバックを与えてください。

```html
<p>{{.Bio | default "No bio yet."}}</p>
```

<a name="passing-data-to-scripts"></a>
### スクリプトへのデータ渡し

ページ上のスクリプトが、グラフの点のようにハンドラのデータを必要とすることがあります。`<script>`要素の中では、値はJavaScriptの値として書かれるので、スライスは配列になり、文字列は引用符で囲まれます。

```html
<script>
    const points = {{.Points}};
</script>
```

JavaScriptを保持する属性（Alpineの`x-data`など）では、`json`で値をJSONにエンコードします。属性は必ず引用符で囲んでください。

```html
<div x-data="{{json .Chart}}"></div>
```

> [!WARNING]
> `<script>`要素の中で`json`を使わないでください。ビューはそこに値をすでにJavaScriptとして書くので、`json`の出力はオブジェクトではなく引用符付きの文字列として届きます。

<a name="literal-braces"></a>
### リテラル波括弧

Vueなど一部のフロントエンドライブラリも、マークアップで`{{ ... }}`を使います。ビューに読ませるのではなく、その波括弧をそのままページに書き込むには、文字列として出力します。バッククォートで囲んだ文字列は中のすべてをそのまま保つので、波括弧を1つずつエスケープせずに長いマークアップを書けます。

```html
<div id="app">{{`{{ message }} from {{ sender }}`}}</div>
```

<a name="comments"></a>
### コメント

`html/template`はビューからすべてのHTMLコメントを削除するので、`<!-- ... -->`がブラウザに届くことはありません。次にビューを編集する人へのメモを残したい場合は、代わりにテンプレートコメントを書きます。

```html
{{/* 公開済み投稿の公開ページ */}}
<h1>{{.Title}}</h1>
```

メールビューでOutlookの条件付きコメントが必要な場合は、[`mso`](mail.md#outlook)関数で書きます。

<a name="expressions"></a>
## 式

<a name="values-fields-and-items"></a>
### 値、フィールド、項目

文字列は二重引用符で書きます。バックスラッシュをそのまま保つraw文字列にはバッククォートを使います。数値と真偽値`true`・`false`はGoと同じように書きます。テンプレートにはリストとマップの構文がないので、`list`と`dict`で作ります。

```html
{{"Hello"}} {{`C:\Reports`}} {{42}} {{3.14}} {{true}}

{{$zones := list "UTC" "America/Chicago"}}
{{$sizes := dict "small" 12 "large" 18}}
```

フィールドまたはマップのキーはドットで読みます。キーが有効な名前でない場合（`first-name`など）、またはリストの項目を位置で取得したい場合は、`index`を使います。位置は0から始まり、`last`はリストの最後の項目を返します。`slice`はリストの一部を取り、`len`は項目数を数えます。

```html
{{.User.Name}}
{{.Settings.theme}}
{{index .Settings "first-name"}}
{{(index .Orders 0).Number}}
{{(last .Orders).Number}}
{{slice .Items 1 3 | join ", "}}
{{len .Orders}}
```

フィールドはメソッドの場合もあります。引数のないメソッドはフィールドのように読み、引数のあるメソッドは名前の後ろに空白区切りで引数を取ります（`{{.CreatedAt.Format "January 2, 2006"}}`など）。メソッドが値とエラーを返す場合、エラーがnilでないときにレンダは失敗します。

<a name="operators"></a>
### 演算子

テンプレートには`==`や`+`のような演算子はありません。比較と論理は関数で、ほかの関数と同じように名前の後ろに引数を取ります。

| 関数 | 意味 |
| --- | --- |
| `eq` `ne` `lt` `le` `gt` `ge` | 比較: `eq .Status "paid"`。`eq`は複数の値も取れ、最初の値がほかのいずれかと一致すると真になります: `eq .Status "paid" "refunded"`。 |
| `and` `or` `not` | 論理演算。`and`は最初の空の値で止まるので、`and .User .User.Verified`はゲストにも安全です。 |
| `print`, `printf` | 値をテキストに連結します: `print "Order #" .ID`、または`fmt.Sprintf`のようにフォーマットします: `printf "%.2f" .Average`。 |
| `x \| function` | パイプライン。`x`を関数の最後の引数として渡します: `.Name \| upper`。 |
| `(...)` | 呼び出しを別の呼び出しの中でグループ化します: `len (index .Orders 0).Items`。 |

異なる型の値（たとえば数値の`1`とテキストの`"1"`）を比較すると、「incompatible types for comparison」でレンダが失敗します。テンプレートには算術がないので、[リスト関数](#working-with-lists)の`sum`で値を合計するか、ハンドラで計算してください。2つの値の間をインラインで選ぶには、短い`if`を書きます: `{{if .Active}}Active{{else}}Inactive{{end}}`。

<a name="control-structures"></a>
## 制御構造

<a name="if-statements"></a>
### If文

ほとんどのページはデータに応じて異なるものを表示します。たとえば、まだ何も注文していない顧客へのメッセージなどです。レンダする内容を選ぶには、`if`、`else if`、`else`を使います。

```html
{{if eq (len .Orders) 1}}
    <p>You have one order.</p>
{{else if .Orders}}
    <p>You have {{len .Orders}} orders.</p>
{{else}}
    <p>You haven't ordered anything yet.</p>
{{end}}
```

条件を否定するには`not`を使います: `{{if not .User.Verified}}`。

1つの環境でのみ何かをレンダするには（たとえば本番環境での分析スクリプト）、`config`のアプリケーションの[環境](configuration.md#determining-the-current-environment)を比較します。

```html
{{if eq config.App.Env "production"}}
    <script defer src="/js/analytics.js"></script>
{{end}}
```

<a name="checking-values"></a>
### 値のチェック

条件は値が空でないときに真になるので、`{{if .Orders}}`は注文があるかどうかをチェックし、`{{if .Coupon}}`は`*Coupon`が設定されたかどうかをチェックします。次の値は空とみなされます。

| 値 | 空になる条件 |
| --- | --- |
| 真偽値 | `false`。 |
| 数値 | `0`。 |
| 文字列 | `""`。 |
| スライスまたはマップ | 項目がないか、nil。 |
| ポインタまたはインターフェイス | nil。 |

構造体はゼロ値の`time.Time`であっても決して空になりません。時刻が設定されているかをチェックするには、その`IsZero`メソッドを呼びます（`{{if not .ShippedAt.IsZero}}`）。または、NULL許容のカラムを`*time.Time`として保存します。これはカラムが`NULL`のときnilになります。

<a name="loops"></a>
### ループ

リストをレンダするには、`range`でスライス、マップ、または数値をループします。ループの中では`.`が現在の項目で、`$`はビューのデータのままです。`$user`のように項目に名前を付け、ループする対象がないときにレンダする`else`を追加できます。

```html
<ul>
    {{range $user := .Users}}
        <li>{{$user.Name}} of {{$.Team.Name}}</li>
    {{else}}
        <li>No users yet.</li>
    {{end}}
</ul>
```

マップのキーと値を一緒にループするには、両方に名前を付けます。マップはキーの順にループするので、リストは毎回同じ結果になります。

```html
{{range $name, $score := .Scores}}
    {{$name}}: {{$score}}
{{end}}
```

`{{continue}}`で項目をスキップしたり、`{{break}}`でループを途中で止めたりできます。

```html
{{range .Users}}
    {{if not .Active}}{{continue}}{{end}}
    {{if gt .Rank 10}}{{break}}{{end}}

    <li>{{.Name}}</li>
{{end}}
```

<a name="the-loop-index"></a>
### ループインデックス

スライスで2つの変数に名前を付けると、1つ目は項目のインデックスで、0から始まります。インデックスが空になるのは最初の項目だけなので、`{{if $i}}`は最初の項目以外のすべての前に区切りを書きます。

```html
{{range $i, $tag := .Tags}}{{if $i}}, {{end}}{{$tag}}{{end}}
```

最初の項目に印を付けるには、インデックスを`0`と比較します: `<li class="{{if eq $i 0}}first{{end}}">`。

<a name="setting-variables"></a>
### 変数の設定

注文合計のように値を複数回使う場合は、`:=`で変数に代入します。

```html
{{$total := sum "Total" .Orders}}
<p>Total: {{$total}}</p>
```

後から変数を変更するには、`=`で代入します。ループの中で変更した変数は、次の項目でもループの後でも新しい値を保つので、ループは前の項目を覚えておけます。たとえば、ステータス順に並んだこの注文リストは、ステータスが変わるたびに見出しを表示します。

```html
{{$status := ""}}
{{range .Orders}}
    {{if ne .Status $status}}
        <h2>{{title .Status}}</h2>
        {{$status = .Status}}
    {{end}}

    <p>#{{.Number}}</p>
{{end}}
```

`with`は代わりに本体の中で`.`を1つの値に設定し、その値が空のときは本体をスキップします。

```html
{{with .Coupon}}<p>Coupon {{.Code}} applied.</p>{{end}}
```

少し以上のロジックが必要な場合は、[独自の関数](#functions-of-your-own)を書くか、ハンドラで値を計算して渡してください。

<a name="layouts"></a>
## レイアウト

アプリケーションのほとんどのページは、ヘッダ、ナビゲーションバー、フッタなど同じ外側の構造を共有します。その共有構造をレイアウトに一度定義し、ページが埋める各場所を`block`で示します。ブロックの中のマークアップがそのデフォルトの内容です。

```html
<!-- resources/views/layout.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        {{head}}
        {{vite "resources/css/app.css"}}
    </head>
    <body>
        {{block "sidebar" .}}
            <nav><a href="/users">Users</a></nav>
        {{end}}

        <main>
            {{block "content" .}}{{end}}
        </main>
    </body>
</html>
```

各ページは`template`でレイアウトをレンダし、必要なブロックを`define`で埋めます。

```html
<!-- resources/views/users/index.html -->

{{template "layout" .}}

{{define "content"}}
<ul>
    {{range .Users}}
        <li>{{.Name}}</li>
    {{end}}
</ul>
{{end}}
```

ページが定義しないブロックは、レイアウトのデフォルトの内容（上のサイドバーのような）を保ちます。Laravelは各ビューをインクルードするファイルと一緒にパースするので、`users.index`が定義する`content`が別のページに現れることはありません。1つのページでサイドバーを置き換えるには、そのブロックも定義します。

```html
{{define "sidebar"}}<p>Filter users by role.</p>{{end}}
```

ページのブロックはレイアウトのデフォルトの内容を完全に置き換えます。デフォルトのナビゲーションを保ったまま追加するには、ナビゲーションを独自のビューに移し、レイアウトとページの両方から[インクルード](#including-views)します。

`head`は、ページの[headメタデータ](head.md)が設定する説明とソーシャルタグと一緒に、アプリケーションのタイトルテンプレート（たとえば`Users · Laravel`）でページの`<title>`をレンダします。ページは`head`にタイトルを渡して独自のタイトルを設定することもできます: `{{head "Users"}}`。`head`は呼び出した場所にタグを書くので、ページの`content`ブロック内での呼び出しはタグを`<body>`に置くことになります。ページからタイトルを設定できるようにするには、レイアウトの`head`呼び出しを独自のブロックで包みます。

```html
{{block "head" .}}{{head}}{{end}}
```

そしてページが`head`ブロックを定義し、データからタイトルを組み立てられます。

```html
{{define "head"}}{{head (print "Orders for " .Customer.Name)}}{{end}}
```

レイアウトは別のレイアウトを拡張できます。たとえば、`resources/views/admin/layout.html`が`layout`をレンダし、`content`を管理メニューとそれに続く`{{block "admin" .}}{{end}}`として定義できます。すると各管理ページは`admin.layout`をレンダし、`admin`ブロックを埋めます。どのブロックも、htmxがその場で差し替えるフォームのように、[フラグメント](views.md#rendering-fragments)として単独でレンダできます。

<a name="including-views"></a>
### ビューのインクルード

ページ内で繰り返されるマークアップもあります。リストの各投稿のカードなどです。あるビューを別のビューにインクルードするには、`template`でビューを指定し、必要なデータを渡します。

```html
{{range .Posts}}
    {{template "posts.card" .}}
{{end}}
```

`template`は1つの値だけを渡します。複数の値を渡すには、名前と値をペアで取る`dict`でマップを作ります。

```html
{{template "posts.card" (dict "Post" . "Compact" true)}}
```

`template`は、ビューに書かれたビュー名を取ります。データからの値は取りません。実行時にビューを選ぶ場合（たとえば特定のプラン専用のページ）、ハンドラで名前を選びます。その方法については、ビューガイドの[ビューが存在するかの判定](views.md#determining-if-a-view-exists)の節を参照してください。

<a name="components"></a>
## コンポーネント

ほとんどのアプリケーションは、ボタンやカードのような小さなマークアップを多くのページで繰り返します。各部分を`resources/views/components`のビューとして一度書き、必要な場所でインクルードします。別のマークアップを包むコンポーネント（たとえば、内容を包むカード）は、そのマークアップを値の1つとして取ります。

```html
<!-- resources/views/components/card.html -->

<section class="card">
    <h2>{{.Title}}</h2>
    {{.Content}}
</section>
```

ビューは`template`呼び出しの中にカードの内容を書けません。代わりに、ページが各カードの内容を独自のブロックとして書き、`render`がそのブロックをカードが表示するHTMLに変換します。ブロックは`render`に渡したデータを読みます。この例ではページ自身のデータです。

```html
{{template "components.card" (dict "Title" "Orders" "Content" (render "orders" .))}}
{{template "components.card" (dict "Title" "Invoices" "Content" (render "invoices" .))}}

{{define "orders"}}<p>{{len .Orders}} this week</p>{{end}}
{{define "invoices"}}<p>{{len .Invoices}} unpaid</p>{{end}}
```

`render`はブロックをレンダするときにブロックの値をエスケープするので、カードは`render`が返すHTMLを再度エスケープせずに表示します。

<a name="component-attributes"></a>
### コンポーネントの属性

再利用可能なコンポーネントは、クラスや`data-`属性のような追加のHTML属性を受け取る必要がよくあります。属性をマップとして受け取り、コンポーネントの既定値を追加する`merge`でコンポーネントの要素に書きます。ページが渡す`class`や`style`は既定値に追加され、ページが渡すその他の属性は既定値を置き換えます。

```html
<!-- resources/views/components/button.html -->

<button {{merge .Attrs (dict "type" "button" "class" "btn")}}>{{.Label}}</button>
```

```html
{{template "components.button" (dict
    "Label" "Ship order"
    "Attrs" (dict "type" "submit" "class" "mr-2" "data-order" .ID "disabled" (not .CanShip))
)}}
```

```html
<button class="btn mr-2" data-order="42" disabled type="submit">Ship order</button>
```

`disabled`のような真偽値属性は、`true`のとき値なしでレンダされ、`false`のときは省略されます。

`merge`は、その属性に対するGoの`html/template`のルールを使ってすべての属性値をエスケープします。信頼できるURL、スクリプト、スタイルを`merge`を通じて渡す必要がある場合は、ハンドラで`template.URL`、`template.JS`、`template.CSS`で包みます。

```go
return web.View("orders.show", map[string]any{
	"PhoneURL": template.URL("tel:+15550100"),
})
```

```html
{{template "components.link" (dict "Label" "Call support" "Attrs" (dict "href" .PhoneURL))}}
```

<a name="laravels-helpers"></a>
## Laravelのヘルパ

Laravelは、アセットの読み込み、URLの生成、headメタデータのレンダ、フォームの保護、セッションデータの読み取りなど、ほとんどのページが共有する作業のための関数をすべてのビューに与えます。各ヘルパは必要なもの（現在のリクエストなど）をレンダから読むので、リクエストを自分で渡す必要はありません。

すべてのヘルパは`web.View`がレンダするビューでも、[`view.Render`](views.md#rendering-a-view-to-a-string)がリクエスト付きでレンダするビューでも動作します。[メールビュー](mail.md#mail-views)や、ジョブまたはコマンドがレンダするビューにはリクエストがありません。そこでは、リクエストを読むヘルパがレンダに失敗します: `csrfField`、`csrfToken`、`old`、`selected`、`checked`、`error`、`errors`、`session`、`auth`、`guest`、`can`、`cannot`、`head`。その他のヘルパは引き続き動作します: `user`は何も返さず、`feature`はアプリケーション全体のフラグまたはスコープを渡した場合に動作し、`route`と`url`は`APP_URL`で始まるURLを組み立て、`vite`、`viteAsset`、`vendorAsset`はアプリケーションだけを必要とします。

<a name="assets-with-vite"></a>
### Viteによるアセット

レイアウトはスクリプトとスタイルを[Vite](vite.md)を通じて読み込みます。`vite`はエントリポイント用の`<script>`と`<link>`タグを書き、Viteの開発サーバが動作中はそこを指し、それ以外は本番ビルドを指します。Reactのエントリポイントでは、`vite`の前に`viteReactRefresh`を呼びます。`viteAsset`はViteがバージョン付けした画像やフォントのURLを返します。

```html
<head>
    {{viteReactRefresh}}
    {{vite "resources/css/app.css" "resources/js/app.tsx"}}
</head>
<img src="{{viteAsset "resources/images/logo.png"}}" alt="Acme">
```

Viteの実行方法、エントリポイントの列挙、独自のスクリプトへのリクエストの`cspNonce`の付与については、[アセットバンドリングガイド](vite.md)を参照してください。

<a name="urls"></a>
### URL

URLを手書きすると、ルートのパスが変わったときにすべてのビューを編集することになります。代わりに、`route`で[名前付きルート](routing.md#named-routes)へのURLを組み立てます。リクエストが届いたホストを使います。ルートのパラメータは名前と値をペアで渡します。ルートのパスにないパラメータはクエリ文字列に入ります。

```html
<a href="{{route "posts.show" "post" .ID}}">{{.Title}}</a>
<a href="{{route "posts.index" "page" 2}}">Next page</a>
```

ルートが存在しないか、パラメータが欠けている場合、レンダは失敗するので、壊れたリンクはサイト上のデッドリンクではなくテストのエラーとして現れます。そのテストの書き方については、ビューガイドの[ビューのテスト](views.md#testing-views)の節を参照してください。

ルート名のないパス（`route.View`が登録するページなど）については、`url`が完全なURLを組み立てます: `{{url "/about"}}`。[パッケージ](packages.md#assets)が提供するアセットにリンクするには、`vendorAsset`を呼びます（`{{vendorAsset "inspire" "inspire.css"}}`）。ペジネータのページリンクをレンダするには、Laravelの`pagination::links`ビューをインクルードします（`{{template "pagination::links" .Posts}}`）。詳しくは、ペジネーションガイドの[ビューでのリンクのレンダ](pagination.md#rendering-links-in-views)の節を参照してください。

<a name="head-metadata"></a>
### headメタデータ

`head`関数は、ページの[headメタデータ](head.md)からページのタイトル、説明、ソーシャルタグをレンダします。レイアウトの`<head>`要素内で呼びます。

```html
<head>
    <meta charset="utf-8">
    {{head}}
</head>
```

ハンドラはビューを返す前に`head.Merge`でページのメタデータをカスタマイズします: `head.Merge(r, head.Head{Title: "Users"})`。レイアウト内からページにタイトルを設定させる方法については、[レイアウト](#layouts)の節を参照してください。

<a name="forms-and-csrf"></a>
### フォームとCSRF

アプリケーションにポストする各フォームは[CSRF](csrf.md)トークンを含める必要があり、`csrfField`がそれを保持する隠し`_token`フィールドを書きます。HTMLフォームは`GET`と`POST`しか送れないので、レコードを更新または削除するフォームはルートが期待するメソッドとともに`methodField`も追加します。

```html
<form method="POST" action="{{route "posts.update" "post" .ID}}">
    {{csrfField}}
    {{methodField "PUT"}}

    <!-- … -->
</form>
```

`csrfToken`はCSRFトークン自体を返します。`X-CSRF-TOKEN`ヘッダで送るJavaScript向けです。JavaScriptからCSRFトークンを送ることについて詳しくは、CSRF保護ガイドの[JavaScriptとInertia](csrf.md#javascript-and-inertia)の節を参照してください。

<a name="validation-errors-and-old-input"></a>
### バリデーションエラーと以前の入力

フォームが[バリデーション](validation.md)に失敗した後、Laravelはユーザーをフォームにリダイレクトします。`error`はフィールドの最初のメッセージを返し、フィールドにメッセージがない場合は`""`を返します。`old`はユーザーが入力した値を返すので、ページは両方を表示できます。

```html
<label for="title">Title</label>
<input id="title" name="title" value="{{old "title"}}">

{{with error "title"}}<p class="error">{{.}}</p>{{end}}
```

ネストされたフィールドは`{{old "address.city"}}`のようにドットで指定します。`old`はパスワードフィールドを決して返しません。

編集フォームはレコードの現在の値から始まります。現在の値を型に関係なく`old`のデフォルトとして渡すと、ユーザーがフォームを送信するまでフィールドはその値を表示します。数値はテキストとして表示され、`nil`ポインタは何も表示しません。送信に失敗した後は、フィールドはユーザーが入力した値を表示し、ユーザーが空にしたフィールドは空のままになります。

```html
<input name="title" value="{{old "title" .Book.Title}}">
<input name="pages" value="{{old "pages" .Book.Pages}}">
<textarea name="notes">{{old "notes" .Book.Notes}}</textarea>
```

選択メニューとチェックボックスはもう少し手当てが必要です。各選択肢が自分で選ばれているかを判断するからです。選択メニューでは、`selected`は選択肢がそのフィールドの選択かどうかを、ユーザーが送信した値、なければ現在の値から報告します。チェックボックスとラジオボタンでは、`checked`が同じ2つの出どころから、ボックスがチェックされているかを報告します。値は同じテキストとして表示されるときに一致するので、数値の`3`は送信されたテキスト`"3"`と一致し、リスト（投稿のタグなど）はその項目のいずれかと一致します。

```html
<select name="rating">
    {{range $rating := seq 5}}
        <option
            value="{{$rating}}"{{if selected "rating" $rating $.Book.Rating}} selected{{end}}
        >{{$rating}}</option>
    {{end}}
</select>

{{range .AllTags}}
    <input type="checkbox" name="tags[]" value="{{.}}"{{if checked "tags" . $.Post.Tags}} checked{{end}}>
{{end}}
```

単一のチェックボックスは現在の値として`bool`を取るか、新規フォームでボックスが未チェックで始まる場合は`false`を取ります。ブラウザはチェックされていないボックスについて何も送らないので、同じ名前の隠しフィールドをボックスの前に置きます。すると送信に失敗した後、ユーザーがチェックを外していればボックスは未チェックのままになります。

```html
<input type="hidden" name="published" value="0">
<input
    type="checkbox"
    name="published"
    value="1"{{if checked "published" 1 .Post.Published}} checked{{end}}
>
```

フォームの上にすべてのメッセージを列挙するには、`errors`をループします。フォームの構造体が宣言する順にフィールドを列挙するので、リストはフォームと同じように上から下へ読めます。

```html
{{with errors}}
    <ul class="errors">
        {{range .}}{{range .Messages}}<li>{{.}}</li>{{end}}{{end}}
    </ul>
{{end}}
```

ページに[複数のフォーム](validation.md#pages-with-several-forms)があり、そのエラーが名前付きバッグに入る場合は、バッグの名前を最後に渡します: `{{error "email" "login"}}`と`{{errors "login"}}`。リダイレクトなしでフォームのエラーを表示する方法（たとえば、htmxがその場で差し替えるフォーム）については、ビューガイドの[フラグメントのレンダ](views.md#rendering-fragments)の節を参照してください。

<a name="users-and-abilities"></a>
### ユーザーとアビリティ

ほとんどのレイアウトは、ログイン中のユーザーに別のものを表示します。**Log in**リンクの代わりにユーザー名を出すなどです。`auth`はユーザーがログインしているかを報告し、`guest`は訪問者がゲストかを報告します。`user`はログイン中のユーザーを返し、ゲストには何も返さないので、`with`はユーザーがいるときだけユーザー名を表示します。

```html
<nav>
    {{with user}}
        <span>{{.Name}}</span>
    {{else}}
        <a href="{{route "login"}}">Log in</a>
    {{end}}
</nav>
```

リンクの中には、たどる権限のあるユーザーにだけ意味を持つものがあります。投稿の著者が読んでいるときの**Edit**などです。そのようなユーザーにだけリンクを表示するには、[アビリティ](authorization.md)を`can`に渡します。`cannot`は逆のことをします。ビューは渡した関数しか呼べないので、[独自の関数](#functions-of-your-own)の節が示すように、`bootstrap/app.go`の`ViewFuncs`にポリシーを追加してください。ビューの値はポインタではないので、投稿を値として受け取り、そのアドレスをポリシーに渡します。

```go
"updatePost": func(post models.Post) auth.Ability[models.User] { return policies.UpdatePost(&post) },
```

```html
{{range .Posts}}
    <article>
        <h2>{{.Title}}</h2>
        {{if can (updatePost .)}}<a href="{{route "posts.edit" "post" .ID}}">Edit</a>{{end}}
    </article>
{{end}}
```

`can`はハンドラの`auth.Can`と同じようにアビリティをチェックするので、ハンドラがユーザーの編集可能な投稿を計算する必要はありません。

> [!WARNING]
> リンクを隠しても、その背後のアクションを保護するわけではありません。アクションのハンドラは引き続き[`auth.Authorize`](authorization.md#checking-abilities)を呼ぶ必要があります。

<a name="feature-flags"></a>
### フィーチャフラグ

[フィーチャフラグ](feature-flags.md)の後ろでページの一部を表示または非表示にするには、フラグの保存名で`feature`を呼びます。ログイン中のユーザーに対してフラグをチェックし（アプリケーション全体のフラグならグローバルに）、非アクティブのときはその型のゼロ値（`false`または`""`）を返し、アクティブのときはフラグの値を返します。チームのように別のモデルにスコープされたフラグでは、スコープを2番目の引数として渡します。

```html
{{if feature "new_api"}}
	<a href="/api/docs">Try the new API</a>
{{end}}

{{if feature "billing_v2" .Team}}
	<a href="/billing">Manage billing</a>
{{end}}
```

<a name="session-data"></a>
### セッションデータ

フォームが保存された後、リダイレクトがセッションに[フラッシュ](responses.md#redirecting-with-flashed-session-data)したステータスメッセージを表示することがよくあります。`session`はセッションから値を読み、セッションにその値がない場合は何も返さないので、`with`が本体をスキップします。

```html
{{with session "status"}}<div class="alert">{{.}}</div>{{end}}
```

`shared`はミドルウェアがすべてのビューと共有した値（たとえば、ユーザーが所属するチーム）を読みます: `{{with shared "team"}}{{.Name}}{{end}}`。共有する方法については、ビューガイドの[すべてのビューとデータを共有する](views.md#sharing-data-with-all-views)の節を参照してください。

`csrfField`、`csrfToken`、`old`、`selected`、`checked`、`error`、`session`はセッションを必要とします。`web`ミドルウェアグループ外のルートでは、何もレンダまたは返しません。

<a name="formatting-values"></a>
## 値のフォーマット

値はページに届く前にフォーマットが必要なことがよくあります。顧客の形式の日付やタイトルケースの名前などです。Laravelはほとんどのページが必要とするフォーマット関数をすべてのビューに与えます。オプションを取る関数は値を最後に取るので、`|`のパイプラインで値を渡すこともでき、パイプラインを左から右へ連結できます。

```html
<tr>
    <td>{{title .CustomerName}}</td>
    <td>{{.Status | upper}}</td>
    <td>{{date "Jan 2, 15:04" .PlacedAt}}</td>
    <td>{{forHumans .CreatedAt}}</td>
    <td>{{.Notes | default "No notes"}}</td>
    <td>{{pluck "Email" .Users | join ", "}}</td>
</tr>
```

| 関数 | 結果 |
| --- | --- |
| `upper`, `lower` | 値のテキストを大文字または小文字にしたもの。 |
| `title` | 各単語を大文字にします: `{{title "a nice title"}}`は`A Nice Title`。 |
| `date` | `time.Time`を[レイアウト](https://pkg.go.dev/time#pkg-constants)でフォーマットします。別のレイアウトを指定しない限り`January 2, 2006`です: `{{date "Jan 2, 15:04" .PlacedAt}}`。その場所で表示するにはレイアウトの後にロケーションを渡します: `{{date "Jan 2, 15:04" "America/Chicago" .PlacedAt}}`。瞬間ではなく日を保持する`date`カラムではロケーションを省略します。 |
| `forHumans` | 時刻がどれだけ前または先か: `3 minutes ago`、`in 2 hours`。 |
| `compactForHumans` | 時刻がどれだけ前または先かを省略単位で。`{{compactForHumans .CreatedAt}}`は`3 minutes ago`の代わりに`3m ago`をレンダします。 |
| `now` | アプリケーションの時計での現在時刻。テストでは[時間旅行](testing.md#time-travel)がこれを進めます: `{{date "2006" now}}`。 |
| `default` | 空の値のフォールバック。`""`、`0`、`nil`、ゼロ値の`time.Time`など: `{{.Bio \| default "No bio yet."}}`。 |
| `round` | 数値を整数に、または指定した桁数に丸めます: `{{round 2 .Average}}`。[`numeric.Decimal`](database.md#dates-times-and-decimals)は正確に丸め、その桁数を保つので、`19.5`の`{{round 2 .Price}}`は`19.50`です。 |

`date`、`forHumans`、`compactForHumans`は[`date.Date`](time.md#calendar-dates)も取ります。両方の相対フォーマットは今日の日付に`today`を表示します。3つともnilまたはゼロ値の`time.Time`や`date.Date`では何もレンダしないので、NULL許容のカラムや空の作成フォームのモデルは`if`で囲む必要がありません。

<a name="working-with-lists"></a>
### リストの操作

ページはハンドラが読み込んだのとは違う形のリストを必要とすることがよくあります（たとえば、ステータスでグループ化した注文）。Laravelはこれらのリスト関数をすべてのビューに追加します。

| 関数 | 結果 |
| --- | --- |
| `list` | 渡した値のリスト。固定の選択肢など: `{{range list "UTC" "America/Chicago"}}`。 |
| `join` | 項目を区切り文字で結合したテキスト: `{{.Tags \| join ", "}}`。 |
| `first`, `last` | 最初または最後の項目。空のリストでは何も返しません。 |
| `sort` | 項目を順番に、またはフィールドで並べ替えます: `{{range sort "Name" .Users}}`。 |
| `reverse`, `unique` | 項目を逆順に、または重複なしで並べます。 |
| `pluck` | 各項目のフィールド: `{{pluck "Email" .Users \| join ", "}}`。 |
| `groupBy` | フィールドを共有する項目のグループ。各グループに`Key`と`Items`があります。 |
| `batch` | 項目を指定サイズの行に並べます。グリッド向け: `{{range batch 3 .Products}}`。 |
| `sum`, `min`, `max` | 数値またはフィールドの合計、最小、最大: `{{sum "Total" .Orders}}`。 |
| `seq` | 1から最後の数までの、または最初から最後までの数: `{{range seq 1 5}}`。 |

フィールドはネストされたフィールド（`Author.Name`など）やマップのキーを指定できます。[`numeric.Decimal`](database.md#dates-times-and-decimals)で保持した金額は各関数で動作するので、`sum`は金額を正確に加算し、`sort`、`min`、`max`は数値として比較します。空のリストの`min`と`max`は何も返さないので、`default`または`with`と組み合わせてください。

たとえば、この注文ページは注文をステータスでグループ化し、各グループの合計を表示します。

```html
{{range groupBy "Status" .Orders}}
    <h2>{{title .Key}} ({{len .Items}})</h2>
    <p>Total: {{sum "Total" .Items | round 2}}</p>
    <ul>
        {{range .Items}}<li>#{{.Number}}</li>{{end}}
    </ul>
{{end}}
```

<a name="functions-of-your-own"></a>
### 独自の関数

組み込み関数が必要なことを満たさない場合（たとえば、注文のステータスを顧客向けの名前で表示する場合）、`bootstrap/app.go`の`ViewFuncs`オプションに独自の関数を追加します。各関数は通常のGo関数です。`ViewFuncs`は各レンダのコンテキストである`ctx`を受け取るので、リクエストやアプリケーションが必要な関数はLaravelのヘルパのように`ctx`から読みます。

```go
// bootstrap/app.go
ViewFuncs: func(ctx context.Context) template.FuncMap {
	return template.FuncMap{
		"statusLabel": orders.StatusLabel,
		"daysLeft": func(end time.Time) int {
			return int(end.Sub(date.Now(ctx)).Hours() / 24)
		},
	}
},
```

```html
<p>{{statusLabel .Status}}</p>
<p>{{daysLeft .Trial.EndsAt}} days left in your trial.</p>
```

`daysLeft`は`date.Now(ctx)`でアプリケーションの時計から時刻を読むので、テストでの[時間旅行](testing.md#time-travel)もこれを動かします。

`str`、`number`、`date`パッケージには、すべてのビューが受け取るより多くの関数があります。説明を短くする`str.Limit`や金額を表示する`number.Cents`などです。これらも`ViewFuncs`に追加できます。ジェネリック関数は型を角括弧で指定する必要があります（`number.Cents[int64]`）。

```go
ViewFuncs: func(ctx context.Context) template.FuncMap {
	return template.FuncMap{
		"limit":  str.Limit,
		"plural": str.Plural,
		"cents":  number.Cents[int64],
	}
},
```

```html
<td>{{limit .Description 60}}</td>
<td>{{len .Items}} {{plural "item" (len .Items)}}</td>
<td>{{cents .TotalCents "USD"}}</td>
```

追加できるその他の関数（`str.Excerpt`、`number.FileSize`、`date.ForHumans`など）については、[文字列と数値ガイド](strings.md)と[日付と時刻ガイド](time.md)を参照してください。

ビューは各値を変換せずにそのまま関数に渡します。そのため`string`を取る関数は、`type Status string`のような名前付き文字列型で失敗し、レンダは「wrong type for value; expected string」というエラーで停止します。そのような値を受け入れるには、`any`を取って`fmt.Sprint`で値をフォーマットするか、独自の型を取ります。

```go
"headline": func(value any) string { return str.Headline(fmt.Sprint(value)) },
```

関数がLaravelのヘルパの1つと同じ名前の場合、ビューは代わりにその関数を使います。パッケージは`app.ViewFuncs`ですべてのビューに関数を追加できます。詳しくは、パッケージガイドの[パッケージが追加できるもの](packages.md#what-a-package-can-add)の節を参照してください。

<a name="whitespace-control"></a>
## 空白制御

タグの波括弧の内側に`-`を追加すると、タグのその側の空白（改行を含む）が削除されます。`{{-3}}`は数値の-3なので、`-`とタグの残りの間に空白を入れてください。

```html
<ul>
    {{- range .Items}}
    <li>{{.}}</li>
    {{- end}}
</ul>
```

<a name="debugging-templates"></a>
## テンプレートのデバッグ

Laravelはアプリケーションの起動時にすべてのビューをパースします。パースできないビューや、誰も定義していない関数を呼ぶビューは、ファイル名を示すエラーでアプリケーションを停止します。

フィールド名やビュー名のスペルミス（`{{.Titel}}`）はパースには通り、その行がレンダされるときにだけ失敗します。するとリクエストには`500`レスポンスが返り、エラーはビューと行を示します。めったに実行されない分岐（たとえば`{{if .Refunded}}`の中）の間違いは、なかなか現れません。早く捕まえるには、各ビューにそのすべての分岐をレンダする[テスト](views.md#testing-views)を用意してください。

ビューが期待どおりに表示されないときは、ビューが持つデータを確認してください。`dump`は値をGo構文で`<pre>`要素の中にレンダし、各フィールドをそれぞれの行に置きます。ポインタの場合は、`dump`が指す先の値を表示するので、NULL許容のカラムは`&"Pays by ACH"`と読めます。`{{dump user}}`はログイン中のユーザーのフィールドを表示します。

```html
{{dump .Invoice.LineItems}}
```

```text
[]models.LineItem{
  models.LineItem{
    ID: 8,
    Description: "Design sprint",
    Notes: &"Workshop with the founders",
    Quantity: numeric.MustParse("1.50"),
  },
}
```

`dump`は[デバッグモード](errors.md#debug-mode)でのみレンダするので、ビューに残し忘れた`dump`呼び出しが本番環境に表示されることはありません。
