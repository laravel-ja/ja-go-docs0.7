# 日付と時刻

- [イントロダクション](#introduction)
- [現在の時刻](#the-current-time)
    - [タイムゾーン](#timezones)
- [日付のフォーマット](#formatting-dates)
    - [ビューでの日付](#dates-in-views)
- [日付の計算](#date-arithmetic)
    - [日付の比較](#comparing-dates)
    - [日付間の時間](#the-time-between-dates)
- [カレンダーの日付](#calendar-dates)
- [時間の長さ](#lengths-of-time)
- [日付のパース](#parsing-dates)
- [日付の保存](#storing-dates)
- [テスト](#testing)

<a name="introduction"></a>
## イントロダクション

Webアプリケーションは、投稿が公開された日時の表示から招待やトライアルの期限切れまで、常に日付とタイムスタンプを扱います。Laravelの日付は標準ライブラリの`time`値なので、すでに使っているあらゆるGoライブラリと連携でき、別途依存を追加する必要はありません。

ほとんどのアプリケーションコードは3つの型を扱います。

| 型 | 用途 |
| --- | --- |
| `time.Time` | ロケーションと対になった時点。フォーマット、比較、保存に使います（`date.Now`はこれを返します）。 |
| `time.Duration` | 期間。キャッシュエントリの有効期間やジョブの遅延などに使います。 |
| `date.Date` | 時刻を持たない[カレンダーの日付](#calendar-dates)。請求書の支払期限などに使います。 |

`date`パッケージは、標準ライブラリにない機能を追加します。テストで進められるクロックから取得する現在時刻、`date.IsPast`や`date.IsToday`のような判定、短い月の終わりで止まる月の計算、そして"3 minutes ago"のような相対時刻です。

<a name="the-current-time"></a>
## 現在の時刻

`date.Now`は現在時刻を`time.Time`として返します。渡したコンテキストからアプリケーションのクロックを読み取ります。ハンドラでは`r`、コマンドやジョブではその`ctx`です。

```go
import "go.laravel.com/date"

now := date.Now(r)

now.Year()    // 2026
now.Month()   // October
now.Weekday() // Monday
```

時刻は常に`date.Now`で読み取ってください。標準ライブラリの`time.Now`ではなく、[テスト](#testing)でクロックを進められるようにするためです。時刻を持たない今日の日付が必要な場合は、`date.Today`を呼びます。これはサーバのロケーション（通常はUTC）の[`date.Date`](#calendar-dates)を返します。ユーザーのロケーションでの今日の日付が必要な場合は、代わりに`date.TodayIn(r, chicago)`を呼びます。

<a name="timezones"></a>
### タイムゾーン

Laravelにはアプリケーション全体のタイムゾーン設定がありません。`date.Now`はサーバのロケーション（通常はUTC）の時刻を返します。日付は計算や保存の間はUTCのままにし、ユーザーのローカル時刻を表示するときは、時刻の`In`メソッドで変換してください。

```go
chicago, err := time.LoadLocation("America/Chicago")
if err != nil {
	return web.Fail(err)
}

local := post.CreatedAt.In(chicago)
```

LaravelはIANAタイムゾーンデータベースをアプリケーションのバイナリに含めているため、`America/Chicago`のような名前は、それがインストールされていないサーバやコンテナでも読み込まれます。

<a name="formatting-dates"></a>
## 日付のフォーマット

日付を表示するには、レイアウトを指定して`Format`メソッドを呼びます。レイアウトとは、表示したい形式で書かれた、2006年1月2日午後3時04分05秒の日付のことです。

```go
now := date.Now(r)

now.Format("January 2, 2006") // October 5, 2026
now.Format("Jan 2, 15:04")    // Oct 5, 14:30
now.Format("Monday, 3:04 PM") // Monday, 2:30 PM
now.Format(time.DateOnly)     // 2026-10-05
```

`time`パッケージのドキュメントには、[すべてのレイアウト要素](https://pkg.go.dev/time#pkg-constants)と、`time.DateOnly`や`time.RFC3339`を含む定義済みレイアウトが記載されています。時刻は自身のロケーションでフォーマットされるため、ユーザーのローカル時刻を表示するには、まず`In`で変換してください。

<a name="dates-in-views"></a>
### ビューでの日付

[テンプレート](templates.md)では、`date`関数が同じレイアウトで時刻をフォーマットし、`forHumans`関数が現在との相対時刻を記述します。これはGoコードの[`date.ForHumans`](#the-time-between-dates)と同じです。レイアウトを指定しない場合、`date`は`October 5, 2026`のように時刻をレンダします。レイアウトの後にロケーション名を指定しない限り、時刻は自身のロケーションで表示されます。

```html
{{/* October 5, 2026 */}}
<time datetime="{{date "2006-01-02T15:04:05Z07:00" .CreatedAt}}">{{date .CreatedAt}}</time>

{{date "Jan 2, 15:04" .CreatedAt}}                     {{/* Oct 5, 14:30 */}}
{{date "Jan 2, 15:04" "America/Chicago" .CreatedAt}}   {{/* Oct 5, 09:30 */}}
{{forHumans .CreatedAt}}                               {{/* 3 minutes ago */}}
```

<a name="date-arithmetic"></a>
## 日付の計算

2時間後の時刻を求めるには、`time.Duration`を指定して時刻の`Add`メソッドを呼びます。日数の場合は、夏時間の切り替わりをまたいで1日を加えても同じ時刻が保たれるよう、代わりに`AddDate`を呼びます。どちらも新しい時刻を返し、元の時刻はそのままにします。

```go
now := date.Now(r)

now.Add(2*time.Hour + 30*time.Minute)
now.Add(-15 * time.Minute)
now.AddDate(0, 0, 7)  // 1週間後
now.AddDate(0, 0, -3) // 3日前
```

月と年には、`date.AddMonths`と`date.AddYears`を使います。新しい月がその日に足りない場合、それらは月の最終日で止まるため、1月31日に始まった月額サブスクリプションは2月28日に更新されます。`AddDate`は代わりに3月へあふれてしまいます。

```go
renewsAt := date.AddMonths(subscription.StartedAt, 1)
anniversary := date.AddYears(user.CreatedAt, 1)
```

時刻を期間の開始または終了へ移動するには（たとえば、今日の注文を数える場合）、これらの関数を使います。どれも時刻のロケーションを保ち、時刻の`Truncate`メソッドは時刻を指定した単位へ切り捨てます。

```go
date.StartOfDay(now)      // October 5, 00:00:00
date.EndOfDay(now)        // October 5, 23:59:59.999999999
date.StartOfWeek(now)     // Monday, October 5, 00:00:00
date.FirstOfMonth(now)    // October 1, 00:00:00
date.LastOfMonth(now)     // October 31, 23:59:59.999999999
now.Truncate(time.Minute) // October 5, 14:30:00
```

<a name="comparing-dates"></a>
### 日付の比較

日付が過ぎたかどうかを確認するには`date.IsPast`を、まだ来ていない日付には`date.IsFuture`を使います。どちらも`date.Now`と比較するため、コンテキストを受け取ります。このハンドラは、30日間のトライアルが終了するとユーザーを請求ページへ送ります。

```go
func Show(r *web.Request) *web.Response {
	user := r.User[models.User]()
	if date.IsPast(r, user.CreatedAt.AddDate(0, 0, 30)) {
		return web.Redirect("/billing")
	}

	return web.View("dashboard", user)
}
```

その他の判定には、`date.IsToday`、`date.IsTomorrow`、`date.IsYesterday`、`date.IsWeekend`、`date.IsWeekday`があります。これらは時刻自身のロケーションを使います。UTCの深夜直後はシカゴではまだ昨日なので、ユーザーの日付について判定する前に時刻を変換してください。

```go
date.IsToday(r, user.CreatedAt.In(chicago))
```

2つの時刻を比較するには、それらの`Before`、`After`、`Equal`メソッド、または`date.IsSameDay`と`date.IsBetween`（`date.IsBetween`は両端を含む）を使います。時刻の比較には`Equal`を使ってください。`==`はロケーションも比較するためです。

```go
startsAt := date.Now(r)
endsAt := startsAt.AddDate(0, 0, 7)

if invoice.PaidAt.Before(invoice.DueAt) {
	// 期限前に支払われた
}

if date.IsSameDay(event.StartsAt, event.EndsAt) {
	// 1日だけのイベント
}

if date.IsBetween(date.Now(r), startsAt, endsAt) {
	// プロモーションは現在有効
}
```

<a name="the-time-between-dates"></a>
### 日付間の時間

トライアルの残り日数を表示するには、終了までの日数を`date.DiffInDays`で、月数を`date.DiffInMonths`で数えます。2番目の時刻が前の場合は、結果は負になります。どちらも時間数を数えるのではなくカレンダーに従うため、夏時間の切り替わりをまたぐ23時間の日も1日と数えます。

```go
trialEndsAt := user.CreatedAt.AddDate(0, 0, 30)

daysLeft := date.DiffInDays(date.Now(r), trialEndsAt)
```

時間、分、秒には、`Sub`で時刻を減算します。これは`time.Duration`を返します。

```go
elapsed := finishedAt.Sub(startedAt)

elapsed.Hours()   // 2.5
elapsed.Minutes() // 150
```

`date.ForHumans`は、時刻を人間が読める相対文字列に、最も大きい整数単位でフォーマットします。

```go
date.ForHumans(r, user.CreatedAt)                   // 3 minutes ago
date.ForHumans(r, user.CreatedAt.AddDate(0, 0, 30)) // in 4 weeks
```

表やアクティビティフィードでは、`date.CompactForHumans`を使って、`ago`や`in`を残したまま単位を短縮します。

```go
date.CompactForHumans(r, user.CreatedAt) // 3m ago
```

代わりに期間を記述するには（たとえば障害がどれだけ続いたか）、`time.Duration`を`date.DurationForHumans`に渡します。

```go
date.DurationForHumans(incident.ResolvedAt.Sub(incident.StartedAt)) // 4 minutes
```

<a name="calendar-dates"></a>
## カレンダーの日付

請求書の支払期限やユーザーの誕生日のように、時刻を持たないカレンダー上の日付が必要になることがあります。`time.Time`は日付に時刻とロケーションを持たせるため、ユーザーのロケーションへ変換すると11月20日が11月19日の夜になる可能性があります。代わりに`date.Date`を使ってください。これは年、月、日だけを保持します。

```go
type Invoice struct {
	ID     int64      `json:"id"`
	DueOn  date.Date  `json:"due_on"`
	PaidOn *date.Date `json:"paid_on"`
}
```

ユーザーに対して請求書が期限切れかどうかを調べるには、その日付をユーザーのロケーションでの今日の日付と比較します。日付の比較には`==`、`Before`、`After`を使い、日付間の日数は`DaysUntil`で数えます。もう一方の日付が前の場合は負になります。

```go
today := date.TodayIn(r, chicago)

overdue := invoice.DueOn.Before(today)
dueToday := invoice.DueOn == today
daysLeft := today.DaysUntil(invoice.DueOn)
```

日付を移動するには、その`AddDays`、`AddMonths`、`AddYears`メソッドを呼びます。`AddMonths`は、`date.AddMonths`が時刻に対して行うのと同様に、短い月の終わりで止まります。日付を表示するには、レイアウトを指定して`Format`を、`2026-11-20`の形式なら`String`を、`in 3 days`のような文字列なら`ForHumans`を呼びます。

```go
invoice.DueOn.AddDays(-3)               // 2026-11-17
invoice.DueOn.Format("January 2, 2006") // November 20, 2026
invoice.DueOn.ForHumans(r)              // in 3 days
```

時刻の日付を取得するには、`date.Of(t.In(chicago))`を呼びます。これは時刻自身のロケーションでの日付を取得します。逆方向、たとえばある日に注文された注文をクエリする場合は、`invoice.DueOn.In(chicago)`がシカゴでのその日付の開始時点である深夜0時を返します。

<a name="lengths-of-time"></a>
## 時間の長さ

Laravelの関数がキャッシュエントリの有効期間やジョブの遅延などの期間を受け付けるときは、`10 * time.Minute`のような`time.Duration`を渡します。たとえば、このハンドラはユーザー数を10分間キャッシュします。

```go
import (
	"time"

	"go.laravel.com/cache"
	"go.laravel.com/db"
)

count, err := db.Table("users").Count(r)
if err != nil {
	return web.Fail(err)
}

err = cache.Put(r, "users:count", count, 10*time.Minute)
```

ジョブの遅延や一時署名付きURLは、`queue.DelayUntil`や`urls.TemporarySignedRouteUntil`など、`Until`形式の関数を通じて明示的な対象時刻も受け付けます。

設定も期間を`time.Duration`値として保持しており、たとえばセッションの有効期間は、ほとんどのアプリケーションが`SESSION_LIFETIME`で分単位に設定します。コードで設定するには、`bootstrap/app.go`のオプションの`Configure`関数でそのフィールドを変更します。

```go
func Options() laravel.Options {
	return laravel.Options{
		Configure: func(cfg *config.Config, env *config.Env) {
			cfg.Session.Lifetime = 2 * time.Hour
		},
		// …
	}
}
```

詳しくは、設定ガイドの[Laravelの設定を変更する](configuration.md#changing-laravels-configuration)セクションを参照してください。

<a name="parsing-dates"></a>
## 日付のパース

フォーム、API、またはファイルから日付がテキストとして届く場合は、レイアウトを指定して`time.Parse`でパースします。UTCオフセットなしで書かれた時刻には、そのテキストが書かれたロケーションを指定して`time.ParseInLocation`を使います。カレンダーの日付には`date.Parse`を使います。

```go
publishedAt, err := time.Parse(time.RFC3339, "2026-10-05T19:30:00Z")
meetingAt, err := time.ParseInLocation("01/02/2006 3:04 PM", "10/05/2026 2:30 PM", chicago)
dueOn, err := date.Parse("2026-10-05")
```

カレンダーの要素から時刻を組み立てるには（たとえば、シカゴの午後2時30分に予定された会議）、`time.Date`を使います。

```go
meeting := time.Date(2026, time.October, 5, 14, 30, 0, 0, chicago)
```

リクエストの入力はこれらの型へ直接[バインド](requests.md#retrieving-input)されます。`time.Time`フィールドはUTCオフセット付きのタイムスタンプ（`2026-10-05T19:30:00Z`）を読み取り、`date.Date`フィールドはカレンダーの日付（`2026-10-05`）を読み取ります。バリデーションされたフォームでは、[日付ルール](validation.md#dates-and-times)がフィールドのテキストを検証します。カレンダーの日付には`Date`、タイムスタンプには`DateTime`、独自のレイアウトのテキストには`DateFormat`を使い、そのテキストは後で`time.ParseInLocation`でパースします。

<a name="storing-dates"></a>
## 日付の保存

投稿の`created_at`のような時点は`time.Time`として保存し、表示するときにユーザーのロケーションへ変換します。`time.Time`フィールドは、[`Timestamps()`](schema.md#column-types)と`SoftDeletes()`が作成するUTCのカラムに対応し、`date.Date`フィールドは`date`カラムに対応します。NULLになりうるカラム（`published_at`など）はポインタで、NULLを`nil`として読み取ります。

```go
type Post struct {
	ID          int64      `json:"id"`
	Title       string     `json:"title"`
	PublishedOn *date.Date `json:"published_on"`
	CreatedAt   time.Time  `json:"created_at"`
}

recent, err := model.Query[models.Post]().
	Where("created_at", ">", date.Now(r).AddDate(0, 0, -7)).
	Get(r)
```

デフォルトでは、Laravelは時刻をマイクロ秒精度で保存し、送信する時刻をデータベースへ書き込む前にその精度へ切り捨てます。これは`DB_TIME_PRECISION`で変更できます。詳しくは、データベースガイドの[時間精度](database.md#time-precision)セクションを参照してください。

`time.Time`はRFC 3339テキスト（たとえば`"2026-10-05T19:30:00Z"`）としてJSONにエンコードされるため、JSONや[Inertia](inertia.md)のpropsを往復できます。各データベースが日付と時刻をどのように保存するかについては、データベースガイドの[日付、時刻、小数](database.md#dates-times-and-decimals)セクションを確認してください。

<a name="testing"></a>
## テスト

時刻に依存するコード、たとえば[日付の比較](#comparing-dates)のトライアルをテストするには、待つ代わりにテストクライアントの`Travel`メソッドでアプリケーションのクロックを進めます。

```go
package feature_test

import (
	"testing"
	"time"

	"app/database/factories"
	"app/tests"
)

func TestTheDashboardRedirectsToBillingAfterTheTrial(t *testing.T) {
	client := tests.New(t)
	user := client.Create(factories.User)

	client.Travel(31 * 24 * time.Hour)

	client.ActingAs(&user).Get("/dashboard").AssertRedirect("/billing")
}
```

`TravelTo`や`Freeze`などのほかのクロックメソッドや、タイムトラベル後に時刻が止まる仕組みの詳細については、テストガイドの[タイムトラベル](testing.md#time-travel)セクションを確認してください。
