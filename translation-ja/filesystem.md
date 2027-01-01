# ファイルストレージ

- [イントロダクション](#introduction)
- [設定](#configuration)
    - [公開ディスク](#the-public-disk)
    - [Laravel Cloud Object Storage](#laravel-cloud-object-storage)
    - [S3互換ディスク](#s3-compatible-disks)
        - [タイムアウト](#s3-timeouts)
        - [暗号化とストレージクラス](#s3-encryption-and-storage-class)
        - [AWS認証情報](#aws-credentials)
    - [リードスルーディスク](#read-through-disks)
- [ディスクインスタンスの取得](#obtaining-disk-instances)
    - [オンデマンドディスク](#on-demand-disks)
- [ファイルの取得](#retrieving-files)
    - [ファイルのダウンロード](#downloading-files)
    - [ファイルのURL](#file-urls)
    - [一時的なURL](#temporary-urls)
    - [ファイルパス](#file-paths)
    - [ファイルメタデータ](#file-metadata)
- [ファイルの保存](#storing-files)
    - [大容量ファイルのストリーミング](#streaming-large-files)
    - [ファイルのコピーと移動](#copying-and-moving-files)
    - [ファイルのアップロード](#file-uploads)
- [ファイルの削除](#deleting-files)
- [ディレクトリ](#directories)
- [カスタムドライバ](#custom-drivers)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

アプリケーションは、ユーザーがアップロードするアバター、生成する請求書、夜間レポートのエクスポートなど、さまざまな種類のファイルを保存します。`storage` パッケージは、サーバのディスク上のファイル、[Laravel Cloud Object Storage](#laravel-cloud-object-storage)内のファイル、S3互換のオブジェクトストレージ内のファイルに対して単一のAPIを提供するため、ファイルがサーバ上にあってもクラウドにあっても、ファイルを読み書きするコードは同じままです。

<a name="configuration"></a>
## 設定

ファイルは名前付きのディスク上に存在し、各ディスクはサーバ上のディレクトリまたはS3互換ストレージのバケットのいずれかです。`FILESYSTEM_DISK` 環境変数がデフォルトのディスクを指定し、`storage` パッケージの関数はそれを使用します。Laravelはあらかじめ3つのディスクを定義します。

| ディスク | 場所 | アクセス |
| --- | --- | --- |
| `local` | `storage/app/private`（デフォルトディスク）。 | ハンドラと[一時的なURL](#temporary-urls)。 |
| `public` | `storage/app/public`。 | `/storage` から誰でも。 |
| `s3` | `AWS_*` 変数が設定するバケット（`AWS_BUCKET` を設定した場合）。 | バケットポリシーが許可する者。 |

ほとんどのアプリケーションはこれらのディスクだけで十分です。別のディスク（たとえばドキュメント用のディレクトリ）を追加するには、アプリケーションのオプションの[`configure` 関数](configuration.md#changing-laravels-configuration)内で `cfg.Filesystems.Disks` に追加します。この関数は、アプリケーションとそのテストのためにLaravelが実行します。ローカルディスクのルートは、アプリケーションの[ベースパス](configuration.md#the-base-path)からの相対パスです。

```go
// bootstrap/app.go
package bootstrap

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
)

func Options() laravel.Options {
	return laravel.Options{
		Configure: configure,
		// …
	}
}

func configure(cfg *config.Config, env *config.Env) {
	cfg.Filesystems.Disks["documents"] = config.LocalDisk{Root: "storage/app/documents"}
}
```

<a name="the-public-disk"></a>
### 公開ディスク

`public` ディスクは、ユーザーのアバターのように誰でもダウンロードできるファイルを保存します。Laravelはそのファイルを `/storage` で配信するため、`avatars/1.png` に保存されたファイルは `https://example.com/storage/avatars/1.png` で配信されます。

追加したローカルディスクに `Mount`（ディスクのファイルを配信するURLパス）を指定するまで、そのディスクはHTTPで配信されません。マウントだけを指定すると、ディスクのファイルは[一時的なURL](#temporary-urls)を通じてのみダウンロードできます。誰でも直接ダウンロードできるようにするには `Public` を設定します。

```go
cfg.Filesystems.Disks["images"] = config.LocalDisk{
	Root:   "storage/app/images",
	Mount:  "/images",
	Public: true,
}

cfg.Filesystems.Disks["documents"] = config.LocalDisk{
	Root:  "storage/app/documents",
	Mount: "/documents",
}
```

この設定では、`images` ディスクの `banners/hero.png` に保存されたファイルは誰でも `https://example.com/images/banners/hero.png` からダウンロードできます。一方、`documents` ディスクのファイルは `/documents` から一時的なURLを通じてのみダウンロードできます。

アプリケーションのルートのいずれかがファイルのリクエストに一致する場合、そのルートが優先されます。たとえば、`/{locale}/about` は `/storage/about` を処理します。`/{path...}` のようなより広いワイルドカードルートでも、`/storage` 配下のファイルはディスクに委ねられます。

<a name="laravel-cloud-object-storage"></a>
### Laravel Cloud Object Storage

デプロイ先が [Laravel Cloud](https://laravel.com/cloud) の場合は、アップロードされたファイルや生成されたファイルをサーバのディスクではなく [Laravel Cloud Object Storage](https://laravel.com/cloud/docs/resources/object-storage) のバケットに保存してください。デプロイのたびに真新しいディスクから始まり、インスタンス間でディスクが共有されないためです。Laravel Cloud Object Storage は、インストールすべきAWS SDKなしでそのまま動作します。

Laravel Cloud ダッシュボードでバケットを環境にアタッチすると、Laravelは選択したディスク名でそのバケットのディスクを追加します。そのディスクは同じ名前の組み込みディスク（たとえば `local` や `public`）を置き換えるため、アプリケーションはコードを変更せずに、開発ではローカルディスクを使い、本番ではCloudバケットを使えます。ダッシュボードでバケットをその環境のデフォルトディスクとして指定すると、`storage` パッケージの関数はそのバケットを使用します。

バケットの可視性はそのすべてのファイルに適用されます。公開バケットのファイルはバケットの公開ドメイン上の[公開URL](#file-urls)を持ち、一方プライベートバケットのファイルは最長7日間有効な[一時的なURL](#temporary-urls)を通じてのみダウンロードできます。アプリケーションが公開ファイルとプライベートファイルの両方を保存する場合は、プライベートバケットをデフォルトディスクとして、`public` という名前の公開バケットをアタッチしてください。

Laravel Cloud の外部（たとえばローカル開発中）から Laravel Cloud のバケットにアクセスするには、`configure` 関数でバケットの名前、エンドポイント、ダッシュボードのアクセスキーを使用して `config.CloudDisk` を追加します。プライベートバケットの場合は `URL` を省略します。

```go
cfg.Filesystems.Disks["avatars"] = config.CloudDisk{
	Bucket:   "avatars",
	Endpoint: env.String("CLOUD_BUCKET_ENDPOINT"),
	URL:      "https://avatars.laravel.cloud",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("CLOUD_BUCKET_KEY"),
		SecretAccessKey: env.String("CLOUD_BUCKET_SECRET"),
	},
}
```

<a name="s3-compatible-disks"></a>
### S3互換ディスク

Amazon S3 や他のS3互換オブジェクトストアにファイルを保存するには、`.env` ファイルで `AWS_*` 変数を設定します。`AWS_BUCKET` を設定すると `s3` ディスクが追加され、LaravelはS3へのリクエストに自ら署名するため、インストールするAWS SDKはありません。アクセスキーとシークレットを省略した場合、LaravelはAWSコマンドラインツールと同じ方法で[認証情報](#aws-credentials)を探します。EC2やECSのIAMロールからの認証情報も含みます。

```ini
FILESYSTEM_DISK=s3

AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket
```

`s3` ディスクは、Cloudflare R2、DigitalOcean Spaces、MinIO など、あらゆるS3互換サービスで動作します。`AWS_ENDPOINT` をプロバイダのエンドポイントに設定し、MinIO のようにパス形式のURLが必要なプロバイダでは `AWS_USE_PATH_STYLE_ENDPOINT` を有効にします。Cloudflare R2 では、`AWS_DEFAULT_REGION` も `auto` に設定します。

```ini
AWS_ENDPOINT=https://objects.example.com
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_URL=https://cdn.example.com
```

`AWS_URL` は、CDNのドメインのように、ディスクの[公開ファイルURL](#file-urls)の先頭部分を設定します。バケットのファイルが公開読み取り可能かどうかはバケットのポリシーが制御します。Laravelはファイルのパーミッションを決して変更しないため、プライベートバケット内のファイルへの公開URLがファイルを露出させることはありません。

別のS3バケットを設定するには、`configure` 関数で `config.S3Disk` を追加します。ディスクをカスタマイズするために `Credentials`、`Endpoint`、`PathStyle`、`URL` も設定できます。

```go
cfg.Filesystems.Disks["documents"] = config.S3Disk{
	Bucket:    "acme-documents",
	Region:    "eu-west-1",
	Endpoint:  "https://objects.example.com",
	PathStyle: true,
	URL:       "https://documents.example.com",
	Credentials: config.AWSCredentials{
		AccessKeyID:     env.String("DOCS_AWS_ACCESS_KEY_ID"),
		SecretAccessKey: env.String("DOCS_AWS_SECRET_ACCESS_KEY"),
	},
}
```

<a name="s3-timeouts"></a>
#### タイムアウト

デフォルトでは、S3ディスクはTCP接続を開くまで最大30秒待機し、リクエストタイムアウトはありません。これらの制限を変更するには、`config.S3Disk` で `ConnectTimeout` と `Timeout` を設定します。

```go
cfg.Filesystems.Disks["documents"] = config.S3Disk{
	Bucket:         "acme-documents",
	Region:         "eu-west-1",
	ConnectTimeout: 5 * time.Second,
	Timeout:        30 * time.Second,
}
```

`Timeout` は各リクエストに適用され、ファイルの送信にかかる時間も含みます。マルチパートアップロードでは、各部分が独自のタイムアウトを持ちます。ダウンロードでは、S3がレスポンスヘッダを返した時点でタイムアウトが終了するため、ファイルの読み込みにはそれより長い時間をかけられます。

<a name="s3-encryption-and-storage-class"></a>
#### 暗号化とストレージクラス

バケットポリシーがサーバサイド暗号化を要求しないアップロードを拒否する場合、デフォルトのS3ディスクからの書き込みはすべて `AccessDenied` で失敗します。ディスクが保存するすべてのファイルに暗号化を要求するには、`config.S3Disk` で `ServerSideEncryption` を設定します。ファイルを暗号化するKMSキーや、めったに読まないファイル向けのより安価なストレージクラスも選択できます。

```go
cfg.Filesystems.Disks["uploads"] = config.S3Disk{
	Bucket:               "acme-uploads",
	Region:               "eu-west-1",
	ServerSideEncryption: "aws:kms",
	KMSKeyID:             "alias/uploads",
	BucketKeyEnabled:     true,
	StorageClass:         "STANDARD_IA",
}
```

S3が管理するキーを使いたい場合は、`ServerSideEncryption` を `AES256` に設定し、`KMSKeyID` と `BucketKeyEnabled` を省略してください。`BucketKeyEnabled` はS3 Bucket Keyを有効にし、KMSへのリクエスト回数を減らすことでKMSのコストを下げます。

<a name="aws-credentials"></a>
#### AWS認証情報

AWS上では、通常、長期間有効なキーを `.env` にコピーするのではなく、サーバにIAMロールを付与します。ディスクにキーがない場合、Laravelはまず `AWS_*` 環境変数で認証情報を探し、次に `AWS_PROFILE` が指定するプロファイル、次にEC2、ECS、またはEKSがサーバに付与するロールを探し、ロールの一時的な認証情報を有効期限が切れる前に更新します。`AWS_DEFAULT_REGION` がない場合、Laravelは同じ場所でリージョンを探し、どこにも設定されていなければ `us-east-1` を使用します。

自分のマシンでは、AWSコマンドラインツールで既に使っているプロファイル（`aws sso login` でログインするプロファイルを含む）として動作するように `AWS_PROFILE` を設定できます。

```ini
AWS_PROFILE=acme-staging
AWS_BUCKET=acme-staging-uploads
```

<a name="read-through-disks"></a>
### リードスルーディスク

ローカルストレージからS3へなど、ファイルをあるディスクから別のディスクへ移行するとき、リードスルーディスクを使うと移行中もアプリケーションをオンラインのままにできます。読み取りはまずプライマリディスクを確認し、プライマリにファイルがない場合はセカンダリディスクにフォールバックします。一方、書き込みは常にプライマリディスクに行われます。

```go
cfg.Filesystems.Disks["uploads"] = config.ReadThroughDisk{Primary: "s3", Fallback: "local"}
```

デフォルトでは、読み取りでフォールバックディスクにファイルが見つかった場合、Laravelは将来の読み取りでそこに見つかるよう、ファイルをプライマリディスクにコピーします。そのコピーが失敗すると、Laravelは失敗をログに記録し、`Promotion` を `config.PromoteRequired` に設定していない限り読み取りは成功したままになります。ファイルをフォールバックディスクに残すには、`Promotion` を `config.PromoteNever` に設定します。

ファイルを削除すると両方のディスクから削除されるため、古いコピーがフォールバックから復活することはありません。

<a name="obtaining-disk-instances"></a>
## ディスクインスタンスの取得

`storage` パッケージの関数はデフォルトディスクを操作します。各関数は最初にコンテキストを受け取り、ハンドラ内ではリクエストを渡します。たとえば、このハンドラはデフォルトディスクにCSVレポートを書き込みます。

```go
package reports

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Store(r *web.Request) *web.Response {
	err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

特定のディスクを対象にするには、その名前を `storage.Use` に渡します。これは、パッケージの各関数に対応するメソッドを持つディスクを返します。設定にその名前のディスクがない場合、呼び出しはパニックします。

```go
err := storage.Use("s3").Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))
```

ストレージ関数は、ハンドラ、[コンソールコマンド](console.md)、[キュー投入されたジョブ](queues.md)など、アプリケーションが動作するあらゆる場所で使用できます。ハンドラの外では、受け取った `ctx` を渡します。パスはディスクのルートからの相対パスなので、`local` ディスク上の `reports/monthly.csv` は `storage/app/private/reports/monthly.csv` に対応します。`/` で始まるパスや `..` セグメントを含むパスは、`fs.ErrInvalid` に一致するエラーで失敗します。

`web.DiskDownload` のように、ディスク名ではなくディスクを受け取る関数もいくつかあります。デフォルトディスクには `storage.From(r)` を、名前付きディスクには `storage.Use("public")` を渡します。

<a name="on-demand-disks"></a>
### オンデマンドディスク

設定に定義されていないディスク（たとえば、コンソールコマンドに渡されたディレクトリ）が必要な場合は、`storage.Build` で構築します。

```go
import (
	"go.laravel.com/config"
	"go.laravel.com/storage"
)

imports, err := storage.Build(ctx, config.LocalDisk{Root: "/var/imports"})
if err != nil {
	return err
}

orders, err := imports.Get(ctx, "orders.csv")
```

Laravelは構築されたローカルディスクを配信しないため、マウントを持たずURLを生成できませんが、[ダウンロード](#downloading-files)は送信できます。構築されたS3、Laravel Cloud、またはカスタムディスクは、ドライバが対応していれば公開URLと一時的なURLを生成します。

<a name="retrieving-files"></a>
## ファイルの取得

ファイルのバイト列を読み込むには `storage.Get` を、JSONファイルを角括弧で指定した型（たとえば設定用の構造体）にデコードするには `storage.JSON` を使います。

```go
import "go.laravel.com/storage"

type Settings struct {
	Theme         string `json:"theme"`
	Notifications bool   `json:"notifications"`
}

contents, err := storage.Get(r, "reports/monthly.csv")

settings, err := storage.JSON[Settings](r, "settings.json")
```

`Get` と `JSON` はファイル全体をメモリに読み込むため、8 MiB より大きいファイルは `storage.ErrTooLarge` に一致するエラーで拒否されます。より大きなファイルには、`GetWithLimit` で制限を引き上げるか、`ReadStream` でファイルを開いて少しずつ読み込みます。`ReadStream` が返す `*storage.File` は `io.ReadSeekCloser` なので、`csv.NewReader` のように `io.Reader` を読み込むものに渡せます。読み終えたらファイルを閉じてください。

```go
contents, err := storage.GetWithLimit(ctx, "exports/orders.csv", 32<<20)

file, err := storage.ReadStream(ctx, "exports/orders.csv")
if err != nil {
	return err
}
defer file.Close()

orders := csv.NewReader(file)

	// 各注文を読み込む
```

ファイルの存在は `storage.Exists` または `storage.Missing` で確認します。

```go
exists, err := storage.Exists(r, "reports/monthly.csv")
```

存在しないファイルを読み込むと、`fs.ErrNotExist` に一致するエラーで失敗します。そのエラーをハンドラから `web.Fail` で返すと `500` レスポンスになります。内部ファイルの欠落は通常バグを示すためです。リクエストがファイルを指定する場合は、代わりに `404` で応答します。

```go
package reports

import (
	"errors"
	"io/fs"
	"net/http"

	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Show(r *web.Request) *web.Response {
	contents, err := storage.Get(r, "reports/"+r.PathValue("name"))
	if errors.Is(err, fs.ErrNotExist) {
		return web.Abort(http.StatusNotFound)
	}
	if err != nil {
		return web.Fail(err)
	}

	return web.Text(string(contents))
}
```

<a name="downloading-files"></a>
### ファイルのダウンロード

ハンドラから `web.DiskDownload` を返すと、ブラウザにファイルを保存するよう促します。ブラウザは、渡した名前でファイルを保存します。`""` を渡した場合はパスのファイル名で保存します。ブラウザ内でファイルを表示する（PDFや画像など）には、代わりに `web.DiskFile` を返します。どちらもファイルが存在しない場合は `404` で応答します。

```go
package invoices

import (
	"go.laravel.com/storage"
	"go.laravel.com/web"
)

func Download(r *web.Request) *web.Response {
	// この請求書を閲覧する権限がユーザーにあることを確認する

	path := "invoices/" + r.PathValue("invoice") + ".pdf"

	return web.DiskDownload(storage.From(r), path, "Invoice.pdf")
}
```

ダウンロードはハンドラを経由するため、すべてのリクエストを認可できます。請求書のようなプライベートファイルには、公開URLを露出するのではなく `web.DiskDownload` を使ってください。

<a name="file-urls"></a>
### ファイルのURL

`URL` を呼び出すと、`public` ディスク、`Public` を設定したローカルディスク、公開Laravel Cloudバケット、またはS3ディスク上のファイルの公開URLを取得できます。

```go
link, err := storage.Use("public").URL(r, "avatars/1.png")
```

`public` ディスクでは `https://example.com/storage/avatars/1.png` を返します。公開Laravel Cloudバケットでは、バケットの公開ドメイン上のURLを返します。S3ディスクでは、`AWS_URL` を設定していればそれを使い、そうでなければバケット自身のURLを使います。

<a name="temporary-urls"></a>
### 一時的なURL

プライベートファイルへの期限付きアクセスを付与するには、署名付きの一時URLを生成します。

```go
link, err := storage.TemporaryURL(r, "invoices/1.pdf", 5*time.Minute)
```

ローカルディスクでは、LaravelはアプリケーションキーでURLに署名し、ディスクの[マウント](#the-public-disk)からファイルを配信します。S3とLaravel Cloudでは、署名付きURLがブラウザを直接バケットへ送ります。

ファイルを表示せずにダウンロードするようブラウザに促すには、`TemporaryURL` に `storage.DownloadAs` を渡します。`storage.ContentType` でファイルのMIMEタイプも設定できます。

```go
link, err := storage.TemporaryURL(r, "invoices/1.pdf", 5*time.Minute,
	storage.DownloadAs("Invoice.pdf"),
	storage.ContentType("application/pdf"),
)
```

インラインプレビューには、`storage.DownloadAs("Invoice.pdf")` の代わりに `storage.InlineAs("Invoice.pdf")` を使ってください。

ブラウザからディスクへ直接ファイルをアップロードさせることもでき、これによりS3やLaravel Cloudで動画のような大容量ファイルがアプリケーションを経由しなくなります。`TemporaryUploadURL` は署名付きURLと、ブラウザが送信しなければならないHTTPメソッドおよびヘッダを返します。

```go
upload, err := storage.TemporaryUploadURL(r, "incoming/video.mp4", 5*time.Minute)
if err != nil {
	return web.Fail(err)
}

return web.JSON(map[string]any{
	"url":     upload.URL,
	"method":  upload.Method,
	"headers": upload.Header,
})
```

ブラウザに特定の `Content-Type` ヘッダの送信を要求するには、`TemporaryUploadURLWithType` を使います。

```go
upload, err := storage.TemporaryUploadURLWithType(r, "incoming/video.mp4", 5*time.Minute, "video/mp4")
```

このURLは `Content-Type: video/mp4` ヘッダを要求しますが、クライアントはテキストファイルをアップロードするときにもそのヘッダを送信できます。アプリケーションがMP4動画のみを受け付ける場合は、処理する前にアップロードされたファイルをバリデーションしてください。

<a name="file-paths"></a>
### ファイルパス

画像ライブラリやコマンドラインプログラムなど、ディスク上の実ファイルでしか動作しないツールもあります。ローカルディスクでは、`Path` はファイルがファイルシステム上のどこにあるかを返し、空のパスはディスクのルートを返します。S3、Laravel Cloud、カスタムドライバなどの非ローカルディスクでは、`Path` は `errors.ErrUnsupported` に一致するエラーを返すため、代わりにファイルのバイト列を読み取ってください。

```go
path, err := storage.Use("local").Path(r, "imports/orders.csv")
if errors.Is(err, errors.ErrUnsupported) {
	// 代わりにバケットからファイルのバイト列を読み込む
} else if err != nil {
	return web.Fail(err)
}
```

[リードスルーディスク](#read-through-disks)は、まだフォールバックにしか存在しないファイルでもプライマリディスクのパスを返し、[fake](#testing)したディスクは一時ディレクトリ内のパスを返します。ファイルも親ディレクトリもまだ存在している必要はないため、書き込むプログラムにパスを渡す前に（たとえば `MakeDirectory` で）そのディレクトリが存在することを確認してください。Laravel自身の読み書きはディスクのルートの外を指すシンボリックリンクを拒否しますが、パスを渡したプログラムはそれをたどります。

<a name="file-metadata"></a>
### ファイルメタデータ

ファイルの詳細の1つを読むには `Size`、`LastModified`、`MimeType` を、3つすべてを1回の呼び出しで読むには `Stat` を使います。`Stat` は `Size`、`ContentType`、`LastModified` フィールドを持つ `storage.Metadata` を返します。

```go
size, err := storage.Size(r, "reports/monthly.csv")
modified, err := storage.LastModified(r, "reports/monthly.csv")
mimeType, err := storage.MimeType(r, "reports/monthly.csv")

metadata, err := storage.Stat(r, "reports/monthly.csv")
```

MIMEタイプはファイルのバイト列ではなくファイル名またはストレージサービスから取得されるため、セキュリティチェックに `MimeType` を頼らないでください。

<a name="storing-files"></a>
## ファイルの保存

ファイルを書き込むには `storage.Put` を使います。そのパスにある既存のファイルは置き換えられます。たとえば、これはCSVレポートと、[HTTPクライアント](http-client.md)で取得したアバターを保存します。アバターのレスポンスの `Body` にはバイト列が入っています。

```go
import (
	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

err := storage.Put(r, "reports/monthly.csv", []byte("name,total\nTaylor,42\n"))

avatar, err := httpclient.EnsureSuccessful().Get(r, "https://example.com/avatars/taylor.png")
if err != nil {
	return web.Fail(err)
}

err = storage.Put(r, "avatars/1.png", avatar.Body)
```

<a name="streaming-large-files"></a>
### 大容量ファイルのストリーミング

`Put` はファイル全体をメモリに保持します。動画やデータベースのエクスポートのような大容量ファイルには、`WriteStream` を使います。到着したとおりに `io.Reader` の内容をストレージへ書き込みます。たとえば、インポートコマンドのこの関数は、パートナーのエクスポートをS3へ[ストリーム](http-client.md#streaming-responses)します。

```go
package commands

import (
	"context"
	"net/http"

	"go.laravel.com/httpclient"
	"go.laravel.com/storage"
)

func importOrders(ctx context.Context) error {
	export, err := httpclient.EnsureSuccessful().
		Stream(ctx, http.MethodGet, "https://partner.example.com/exports/orders.csv")
	if err != nil {
		return err
	}
	defer export.Body.Close()

	return storage.Use("s3").WriteStream(ctx, "exports/orders.csv", export.Body)
}
```

ストレージからファイルをストリームするには、[`ReadStream`](#retrieving-files) で開きます。返されたファイルは `io.Reader` なので、別のディスクの `WriteStream` に直接渡せます。

<a name="copying-and-moving-files"></a>
### ファイルのコピーと移動

単一ディスク内でファイルをコピーまたは移動するには `Copy` と `Move` を、ファイルを別のディスクへ転送するには `CopyToDisk` と `MoveToDisk` を使います。`CopyToDisk` と `MoveToDisk` の最後の引数は転送先ディスクのパスで、同じパスを保つ場合は `""` です。

```go
err := storage.Copy(r, "reports/annual.pdf", "archive/annual.pdf")

local := storage.Use("local")
s3 := storage.Use("s3")

err = local.CopyToDisk(r, "reports/annual.pdf", s3, "")

err = local.MoveToDisk(r, "reports/annual.pdf", s3, "archive/annual.pdf")
```

ファイルを別のディスクへ移動すると、まずコピーし、コピーが成功した場合にのみ元のファイルを削除します。

<a name="file-uploads"></a>
### ファイルのアップロード

アバターやドキュメントなどのユーザーアップロードは、[バリデーション済み構造体](validation.md#files)の `*web.Upload` フィールドとして届きます。ディスクとディレクトリを渡して `Store` を呼び出すと、内容に一致する拡張子を付けたランダム生成の名前でファイルが保存されます。`Store` は保存したパスを返すので、データベースに保存できます。

```go
package avatars

import (
	"go.laravel.com/storage"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type UpdateAvatar struct {
	Avatar *web.Upload `json:"avatar"`
}

func (f *UpdateAvatar) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Avatar, rule.Required, rule.Image, rule.Max(2048)),
	)
}

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	path, err := form.Avatar.Store(r, storage.Use("public"), "avatars")
	if err != nil {
		return web.Fail(err)
	}

	// ユーザーにパスを保存する

	return web.Back()
}
```

ファイルをデフォルトディスクに保存するには `storage.From(r)` を渡します。ファイル名を自分で選ぶには `StoreAs` を使います。たとえば、ログインユーザーを要求するルート上のこのハンドラは、各アバターをユーザーのIDにちなんで命名します。

```go
import (
	"fmt"

	"go.laravel.com/storage"
	"go.laravel.com/web"

	"app/models"
)

func Update(r *web.Request) *web.Response {
	form, err := r.Validate[UpdateAvatar]()
	if err != nil {
		return web.Fail(err)
	}

	user := r.User[models.User]()
	name := fmt.Sprintf("%d.%s", user.ID, form.Avatar.Extension())

	if _, err := form.Avatar.StoreAs(r, storage.Use("public"), "avatars", name); err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

`Extension` はクライアントが送信した名前ではなくファイルのバイト列を検査するため、`Image` ルールに通過すれば、常に `png` や `jpg` のような画像拡張子になります。

アップロードの `Name` は決して `StoreAs` に渡さないでください。ユーザーがその値を制御でき、他のユーザーのファイルを上書きする可能性があるためです。アップロードされたファイルの検査について詳しくは、リクエストガイドの[ファイル](requests.md#files)のセクションをご覧ください。

<a name="deleting-files"></a>
## ファイルの削除

ファイルを削除するには `storage.Delete` を使います。存在しないパスを削除してもエラーにならず成功します。

```go
err := storage.Delete(r, "avatars/1.png")
```

複数のファイルを一度に削除するには、そのパスを `storage.DeleteMany` に渡します。S3とLaravel Cloudのディスクでは、各リクエストで最大1,000ファイルを削除します。

```go
err := storage.DeleteMany(r, []string{"reports/january.csv", "reports/february.csv"})
```

一部のファイルを削除できない場合でも、Laravelは残りを削除し、残った各パスと理由を列挙した `*storage.DeleteError` を返します。

```go
err := storage.DeleteMany(r, paths)
if failed, ok := errors.AsType[*storage.DeleteError](err); ok {
	for _, failure := range failed.Failures {
		slog.WarnContext(r, "file not deleted", "path", failure.Path, "error", failure.Err)
	}
}
```

<a name="directories"></a>
## ディレクトリ

ディレクトリ内のファイルを一覧するには `Files` を、ネストされたサブディレクトリ内のファイルも含めるには `AllFiles` を使います。同様に、`Directories` と `AllDirectories` はサブディレクトリとネストされたサブディレクトリを一覧します。いずれも、rangeで反復するパスとエラーのイテレータを返します。

```go
for path, err := range storage.Files(r, "reports") {
	if err != nil {
		return web.Fail(err)
	}

	// パスを使う
}
```

存在しない親ディレクトリも含めてディレクトリを作成するには `MakeDirectory` を、ディレクトリが存在するかを確認するには `DirectoryExists` を使います。ディレクトリを内容すべてとともに削除するには `DeleteDirectory` を使います。

```go
err := storage.MakeDirectory(r, "reports/2026")

exists, err := storage.DirectoryExists(r, "reports/2026")

err = storage.DeleteDirectory(r, "reports/2025")
```

<a name="custom-drivers"></a>
## カスタムドライバ

Google Cloud Storage、Azure Blob Storage、SFTPなど、組み込みドライバのないバックエンドにファイルを保存するには、`storage.Driver` インターフェイスを実装します。Laravelがパスの検証、読み取り制限の適用、ダウンロードの配信、[リードスルーディスク](#read-through-disks)の調整を行うため、ドライバは6つのコアメソッドを実装するだけで済みます。

```go
package gcs

import (
	"context"
	"io"
	"io/fs"
	"iter"

	"go.laravel.com/storage"
)

type Driver struct {
	Bucket string
}

func (d *Driver) Open(ctx context.Context, path string) (io.ReadCloser, storage.Metadata, error) {
	// オブジェクトをストリーミング用に開く、または fs.ErrNotExist に一致するエラーを返す
	return nil, storage.Metadata{}, &fs.PathError{Op: "open", Path: path, Err: fs.ErrNotExist}
}

func (d *Driver) Write(ctx context.Context, path string, r io.Reader) error {
	// r を path へストリームし、既存のオブジェクトを置き換える
	return nil
}

func (d *Driver) Stat(ctx context.Context, path string) (storage.Metadata, error) {
	// storage.Metadata{Size, ContentType, LastModified} を返す、または fs.ErrNotExist を返す
	return storage.Metadata{}, &fs.PathError{Op: "stat", Path: path, Err: fs.ErrNotExist}
}

func (d *Driver) Delete(ctx context.Context, path string) error {
	// path を削除する。ファイルがすでに存在しない場合は nil を返す
	return nil
}

func (d *Driver) List(
	ctx context.Context,
	directory string,
	kind storage.EntryKind,
	recursive bool,
) iter.Seq2[string, error] {
	// ディスクのルートからの相対パスを返す。存在しない場合は何も返さない
	return func(yield func(string, error) bool) {}
}

func (d *Driver) DeleteDirectory(ctx context.Context, path string) error {
	// path とその中のすべてのファイルを削除する。存在しない場合は nil を返す
	return nil
}
```

ファイルが存在しない場合、`Open` と `Stat` から `fs.ErrNotExist` に一致するエラーを返し、一部のファイルを削除できなかった場合は `DeleteDirectory` から `*storage.DeleteError` を返します。`Open` が返す `io.ReadCloser` が `io.Seeker` も実装している場合、Laravelは `Seek` 呼び出しをそれに直接委譲します。それ以外の場合、Laravelは `Metadata.Size` を使ってシークをサポートします。

オプションの機能は `storage` パッケージ内の小さなインターフェイスとして定義されているため、バックエンドがネイティブにサポートするものだけを実装します。サービスがLaravelのストリーミングや逐次フォールバックではなくネイティブな操作を提供する場合は、`storage.Copier`、`storage.Renamer`、`storage.BatchDeleter`、`storage.RangeReader`、`storage.DirectoryMaker`、`storage.DirectoryChecker` を実装します。公開URLと署名付きURLを生成するには `storage.URLGenerator`、`storage.TemporaryURLGenerator`、`storage.TemporaryUploadURLGenerator` を実装し、同じバケットを指す2つのディスク設定間の移動でファイルが削除されるのを防ぐ正規の識別子（`gs://bucket/path` など）を各オブジェクトに与えるには `storage.Locator` を実装します。

```go
func (d *Driver) URL(ctx context.Context, path string) (string, error) {
	return "https://storage.googleapis.com/" + d.Bucket + "/" + path, nil
}

func (d *Driver) TemporaryURL(
	ctx context.Context,
	path string,
	lifetime time.Duration,
	options storage.TemporaryURLOptions,
) (string, error) {
	// lifetime の後に期限切れになるダウンロードURLに署名する
	return "", nil
}

func (d *Driver) TemporaryUploadURL(
	ctx context.Context,
	path string,
	lifetime time.Duration,
	contentType string,
) (storage.SignedRequest, error) {
	// 直接アップロード用の storage.SignedRequest{URL, Method, Header} を返す
	return storage.SignedRequest{}, nil
}

func (d *Driver) Location(path string) string {
	return "gs://" + d.Bucket + "/" + path
}
```

`bootstrap/app.go` の `Register` オプションでドライバを名前で登録します。

```go
// bootstrap/app.go
return laravel.Options{
	Configure: configure,
	// …

	Register: func(app *laravel.Registrar) error {
		app.StorageDriver("gcs", func(settings any) (storage.Driver, error) {
			cfg, ok := settings.(gcs.Settings)
			if !ok {
				return nil, fmt.Errorf("expected gcs.Settings, got %T", settings)
			}

			return &gcs.Driver{Bucket: cfg.Bucket}, nil
		})

		return nil
	},
}
```

[パッケージ](packages.md#what-a-package-can-add)は、`Register` メソッド内で `app.StorageDriver` を使ってドライバを登録します。次に、`configure` 関数で `config.CustomDisk` を使ってドライバ名を参照するディスクを定義し、複数のディスクが1つのドライバを共有する場合はディスクごとの `Settings` を指定します。

```go
func configure(cfg *config.Config, env *config.Env) {
	cfg.Filesystems.Disks["gcs"] = config.CustomDisk{
		Driver:   "gcs",
		Settings: gcs.Settings{Bucket: env.String("GCS_BUCKET")},
	}
}
```

`.env` でディスクを選択してデフォルトにするか、`storage.Use("gcs")` で名前を指定してアクセスします。

```ini
FILESYSTEM_DISK=gcs
```

ドライバが登録されていれば、`storage.Build(ctx, config.CustomDisk{Driver: "gcs", Settings: ...})` で名前のないディスクをオンデマンドに作成することもできます。

<a name="testing"></a>
## テスト

テストのクライアントを構築するときに `laraveltest.FakeDisk` にfakeにしたいディスクを渡すと、Laravelはテストの間、各ディスク（`s3`を含む）を隔離された空の一時ディレクトリに置き換えます。名前を渡さない `laraveltest.FakeDisk()` はデフォルトディスクをfakeにします。その後、`client.Disk` はファイルに関するアサーションを持つディスクを返します。

```go
package feature_test

import (
	"fmt"
	"os"
	"testing"

	"go.laravel.com/laraveltest"
	"go.laravel.com/webtest"

	"app/database/factories"
	"app/tests"
)

func TestUsersCanUploadAnAvatar(t *testing.T) {
	client := tests.New(t, laraveltest.FakeDisk("public"))
	user := client.Create(factories.User)

	avatar, err := os.ReadFile("testdata/avatar.png")
	if err != nil {
		t.Fatal(err)
	}

	client.ActingAs(&user).Upload("/avatar", nil, webtest.File{
		Field:   "avatar",
		Name:    "avatar.png",
		Content: avatar,
	})

	client.Disk("public").AssertExists(fmt.Sprintf("avatars/%d.png", user.ID))
}
```

fakeにしたディスクは、ファイルが存在しないことや正確な内容を持つことを確認するための `AssertMissing` と `AssertContents` も提供します。fakeにしたディスクはマウントを保つため、そのURLは引き続き機能し、fakeにしたS3またはカスタムディスクは `/<name>` でファイルを配信します。各テストのfakeは独自のディレクトリなので、同時に実行されるテストがファイルを共有することはありません。テストでファイルを送信する方法について詳しくは、テストガイドの[ファイルのアップロード](testing.md#uploading-files)のセクションをご覧ください。
