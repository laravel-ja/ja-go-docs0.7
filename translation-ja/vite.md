# アセットバンドル (Vite)

- [イントロダクション](#introduction)
- [Viteの実行](#running-vite)
- [スクリプトとスタイルの読み込み](#loading-your-scripts-and-styles)
- [静的アセットの処理](#processing-static-assets)
    - [JavaScriptとCSS内](#in-javascript-and-css)
    - [ビュー内](#in-views)
- [CDNからのアセット配信](#serving-assets-from-a-cdn)
- [環境変数](#environment-variables)
- [コンテンツセキュリティポリシー](#content-security-policy)
    - [サブリソース整合性](#subresource-integrity)
- [テストでのVite](#vite-in-tests)

<a name="introduction"></a>
## イントロダクション

[Vite](https://vite.dev)はフロントエンド向けのビルドツールです。ブラウザはTypeScript、JSX、Tailwind CSSを書いたままの形では実行できないため、ソースファイルを素のJavaScriptとCSSに変換する何かが必要です。開発中はViteがそれをその場で行い、保存するたびに開いているページを更新します。本番用には、Viteはアセットをファイルにバンドルし、そのファイル名は内容が変わるたびに変わるため、訪問者のブラウザが古いコピーを保持し続けることはありません。

[新しいアプリケーション](installation.md)はReact、TypeScript、Tailwind CSS、[Inertia](inertia.md)用に設定済みのViteを備えています。スクリプトは`resources/js`、スタイルは`resources/css`に置かれ、`vite.config.ts`がLaravelのViteプラグインを設定します。LaravelはViteがビルドしたものを読み取るため、ビューは開発時も本番時も何の変更もなしに正しいファイルを読み込みます。

<a name="running-vite"></a>
## Viteの実行

アプリケーションで作業している間は、`laravel dev`を実行します。これはアプリケーションと一緒にViteの開発サーバを起動し、Viteは`resources`ディレクトリを監視するので、スクリプトやスタイルへの編集はすぐにブラウザに反映されます。Laravelはまた、ビューを保存したときや新しいコードでアプリケーションを再起動したときにもページをリロードします。詳しくは、インストールガイドの[アプリケーションの実行](installation.md#running-the-application)のセクションを参照してください。Viteを単独で実行したい場合は、`npm run dev:vite`を実行します。

デプロイする前に、本番用にアセットをビルドします。

```shell
npm run build
```

Viteはビルドを`public/build`に書き出します。ビルドには、`resources/js/app.tsx`のような各ソースファイルをそのバージョン付きコピーに対応づけるマニフェストが含まれ、Laravelはビューがアセットを読み込むときにそのマニフェストを読み取ります。[デバッグモード](errors.md#debug-mode)以外では、Laravelはマニフェストを一度しか読み取らないため、再ビルドした後はアプリケーションを再起動してください。

<a name="loading-your-scripts-and-styles"></a>
## スクリプトとスタイルの読み込み

Viteはエントリポイントからアセットをビルドします。エントリポイントとは、ページが直接読み込むファイルのことです。各エントリポイントは残りのスクリプトやスタイルをインポートします。新しいアプリケーションには2つのエントリポイントがあり、`vite.config.ts`にあるプラグインの`input`オプションに列挙されています。

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
}),
```

ページでエントリポイントを読み込むには、レイアウトの`<head>`内で`vite`を呼びます。開発サーバが実行されている間は、`vite`は開発サーバを指す`<script>`タグと`<link>`タグを書き出します。そうでない場合は、タグはビルドを指し、各スクリプトがインポートするCSSを含みます。

```html
<!-- resources/views/layout.html -->

<!DOCTYPE html>
<html lang="en">
    <head>
        {{head}}
        {{viteReactRefresh}}
        {{vite "resources/css/app.css" "resources/js/app.tsx"}}
    </head>
    <body>
        {{block "content" .}}{{end}}
    </body>
</html>
```

`viteReactRefresh`はReact Fast Refreshを有効にします。これは状態を失わずにコンポーネントをその場で更新します。開発サーバが実行されている間だけスクリプトを書き出し、`vite`より前に置く必要があります。Reactを使用しない場合は省略してください。アプリケーションがInertiaを使用している場合は、その[ルートビュー](inertia.md#the-root-view)がこれらと同じ2つのヘルパでスクリプトを読み込みます。

> [!NOTE]
> `npm run build`を実行するか開発サーバを起動するまで、`vite`はタグの代わりにHTMLコメントを書き出し、警告をログに出力します。ページがスタイルなしで表示される場合は、アセットをまだビルドしていないかを確認してください。

<a name="processing-static-assets"></a>
## 静的アセットの処理

画像やフォントも時々変わりますが、バージョン付きの名前があればブラウザは各バージョンを恒久的にキャッシュできます。Viteは、スクリプト、スタイル、ビューがViteを通じて参照するすべてのファイルにバージョンを付けます。`/favicon.ico`のように絶対パスでリンクする`public`内のファイルはViteを通らず、Laravelはそのファイルをそのまま配信します。

<a name="in-javascript-and-css"></a>
### JavaScriptとCSS内

スクリプトで画像をインポートするとき、またはCSSで相対パスにより画像を参照するときは、Viteがバージョン付きのコピーをビルドに入れます。たとえば、ページコンポーネントが`resources/images`からLaravelロゴをインポートすることがあります。

```tsx
import laravel from '../../images/laravel.svg';

export default function Welcome() {
    return <img src={laravel} alt="Laravel" />;
}
```

相対パスはそれを含むファイルを起点とするため、`resources/js/pages`にあるファイルの`../../images`は`resources/images`を指します。

<a name="in-views"></a>
### ビュー内

ビューでも、レイアウト内のロゴのようにバージョン付きファイルが必要になることがあります。ビューはスクリプトのようにファイルをインポートできないため、プラグインの`assets`オプションでビューが使用するファイルをViteに伝えます。

```ts
laravel({
    input: ['resources/css/app.css', 'resources/js/app.tsx'],
    assets: ['resources/images/**', 'resources/fonts/**'],
}),
```

次回の`npm run build`がそれらのファイルにバージョンを付けます。ビューでは、`viteAsset`がアプリケーション内のファイルのパスを指定して、そのファイルのURLを返します。

```html
<img src="{{viteAsset "resources/images/logo.png"}}" alt="Acme">
```

開発サーバが実行されている間は、`viteAsset`はそのファイルの開発サーバのURLを返します。ビルドにそのファイルがない場合（`assets`の外にあるファイルや、前回のビルド以降に追加したファイルなど）、レンダはそのファイル名を示すエラーで失敗します。`viteAsset`はリクエストを必要としないため、[メールビュー](mail.md#mail-views)やジョブがレンダするビューでも動作します。

<a name="serving-assets-from-a-cdn"></a>
## CDNからのアセット配信

ViteのビルドをCDNから配信するには、`npm run build`を実行する場所とアプリケーションが実行される場所の両方で`ASSET_URL`を設定します。

```ini
ASSET_URL=https://cdn.example.com
```

次に`public/build`をCDNに`/build`としてアップロードし、マニフェストもサーバに残しておきます。ページは各ファイルをCDNから読み込みます。

```text
https://cdn.example.com/build/assets/app-4f2a.js
```

CDNはアプリケーションからのクロスオリジンリクエストを許可する必要があります。許可しないと、ブラウザはスクリプトを実行しません。

<a name="environment-variables"></a>
## 環境変数

スクリプトがエラートラッカーの公開鍵のような環境の設定値を必要とすることがあります。Viteも`.env`ファイルを読み取り、名前が`VITE_`で始まる変数をスクリプトに渡します。

```ini
VITE_SENTRY_DSN=https://4f2a9c1b@o1.ingest.sentry.io/7
```

スクリプトは各変数を`import.meta.env`から読み取ります。

```ts
const dsn = import.meta.env.VITE_SENTRY_DSN;
```

> [!WARNING]
> すべての`VITE_`変数はブラウザがダウンロードするJavaScriptに入ってしまうため、秘密情報を入れてはいけません。

<a name="content-security-policy"></a>
## コンテンツセキュリティポリシー

[コンテンツセキュリティポリシー](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)は、ページが実行してよいスクリプトをブラウザに伝えます。たとえば、攻撃者がコメントやプロフィールに`<script>`タグを紛れ込ませた場合、ブラウザはその実行を拒否します。厳格なポリシーは、レスポンスのノンス（リクエストごとに変わるランダムな値）を持つタグだけを許可します。

リクエストごとにノンスを付与するには、`crypto/rand`の`rand.Text`でノンスを作り、`vite.WithCSPNonce`に渡し、レスポンスの`Content-Security-Policy`ヘッダで同じノンスを許可するミドルウェアを書きます。

```go
package security

import (
	"crypto/rand"

	"go.laravel.com/vite"
	"go.laravel.com/web"
)

// ContentSecurityPolicyは、各ページがリクエストのノンスを持つ
// スクリプトだけを実行できるようにします。
type ContentSecurityPolicy struct{}

func (ContentSecurityPolicy) Handle(r *web.Request, next web.Next) *web.Response {
	nonce := rand.Text()

	res := next(r.WithContext(vite.WithCSPNonce(r.Context(), nonce)))

	return res.WithHeader(
		"Content-Security-Policy",
		"script-src 'nonce-"+nonce+"' 'strict-dynamic'; object-src 'none'; base-uri 'none'",
	)
}
```

次に、`bootstrap/app.go`の`Middleware`オプションで[グローバルミドルウェア](middleware.md#global-middleware)に`security.ContentSecurityPolicy`を追加します。

```go
Middleware: func(m *laravel.Middleware, cfg *config.Config) {
	m.Global.Append(security.ContentSecurityPolicy{})
},
```

これで`vite`と`viteReactRefresh`が書き出すタグは、`<script type="module" src="/build/assets/app-4f2a.js" nonce="...">`のようにノンスを持つため、ページとInertiaのルートビューは引き続きスクリプトを読み込みます。Laravel組み込みのエラーページも、インラインスタイルとインラインスクリプトにノンスを付けます。`'strict-dynamic'`により、ブラウザはエントリポイントがインポートするスクリプトも実行します。

ビューに書くスクリプトにもノンスが必要です。たとえば、ページが描画される前に訪問者のダークテーマを適用するレイアウト内のスクリプトです。`cspNonce`はどのビューでもリクエストのノンスを返します。

```html
<script nonce="{{cspNonce}}">
    document.documentElement.classList.toggle('dark', localStorage.theme === 'dark');
</script>
```

ハンドラやミドルウェアでは、`vite.CSPNonce(r)`が同じノンスを返します。

<a name="subresource-integrity"></a>
### サブリソース整合性

[サブリソース整合性](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity)は、ブラウザが読み込む各スクリプトとスタイルシートがビルドで作られたファイルであることを確認させます。誰かがサーバ上やブラウザへの転送途中でファイルのコピーを変更した場合、ブラウザはその実行を拒否します。Viteのマニフェストにはブラウザが確認するハッシュは含まれていませんが、`vite-plugin-manifest-sri`プラグインがそれらを追加します。プラグインをインストールします。

```shell
npm install --save-dev vite-plugin-manifest-sri
```

次にプラグインを`vite.config.ts`に追加します。

```ts
import manifestSRI from 'vite-plugin-manifest-sri';

export default defineConfig({
    plugins: [
        laravel({
            // …
        }),
        manifestSRI(),
    ],
});
```

次回の`npm run build`の後、`vite`が書き出す各タグは、`<script type="module" src="/build/assets/app-4f2a.js" integrity="sha384-...">`のようにそのファイルの`integrity`属性を持ちます。開発サーバが実行されている間は、保存するたびにサーバのファイルが変わるため、タグに`integrity`属性は付きません。

<a name="vite-in-tests"></a>
## テストでのVite

テストにアセットのビルドは必要ありません。ビルドがない場合、`vite`はHTMLコメントを書き出し、`viteAsset`は空のURLを返すので、ページは引き続きレンダされ、アサーションもその内容を確認できます。両方のヘルパはその場合に警告をログに出力します。

アセットをビルド済みであれば、ヘルパは本番と同じように動作します。したがって、ページの`viteAsset`のパスがビルドにない場合、テストでもページのレンダが失敗し、訪問者が壊れた画像を見る前にパスのタイプミスを検出できます。
