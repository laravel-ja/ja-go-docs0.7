# AI SDK

- [はじめに](#introduction)
- [設定](#configuration)
    - [Laravel Cloud](#laravel-cloud)
    - [Anthropic](#anthropic)
    - [OpenAI](#openai)
    - [Gemini](#gemini)
    - [ElevenLabs](#elevenlabs)
    - [xAI](#xai)
    - [TypeSafe](#typesafe)
    - [Ollama](#ollama)
    - [デフォルトモデル](#default-models)
    - [プロバイダとフェイルオーバ](#providers-and-failover)
    - [実行時のプロバイダとユーザーキー](#runtime-providers-and-user-keys)
    - [カスタムプロバイダ](#custom-providers)
- [プロンプト](#prompts)
    - [プロンプトオプション](#prompt-options)
    - [添付ファイル](#attachments)
- [エージェント](#agents)
    - [エージェントの定義](#defining-agents)
    - [エージェントの呼び出し](#invoking-agents)
        - [レスポンスの検査](#inspecting-the-response)
        - [トークン使用量とステップ](#token-usage-and-steps)
        - [ハンドラからのレスポンス返却](#returning-responses-from-handlers)
    - [プロンプトキャッシュ](#prompt-caching)
- [ストリーミング](#streaming)
    - [HTTPストリーム](#http-streams)
    - [Goでのストリーム消費](#consuming-streams-in-go)
    - [ストリームのブロードキャスト](#broadcasting-streams)
- [会話の保存](#storing-conversations)
    - [会話の管理](#managing-conversations)
    - [保存された会話の添付ファイル](#attachments-in-stored-conversations)
    - [読み込むメッセージの制限](#limiting-loaded-messages)
    - [古い会話の剪定](#pruning-old-conversations)
    - [メタデータの付与](#attaching-metadata)
    - [データベーステーブル](#database-tables)
- [構造化出力](#structured-output)
    - [アドホックな構造化出力](#ad-hoc-structured-output)
    - [Enumとフィールドの説明](#enums-and-field-descriptions)
    - [モデル出力の検証](#validating-model-output)
- [ツール](#tools)
    - [ツールの定義](#defining-tools)
        - [サービスとデータベースへのアクセス](#accessing-services-and-the-database)
        - [ツールコンテキスト](#tool-context)
    - [並行性とエラー](#concurrency-and-errors)
    - [サブエージェント](#sub-agents)
    - [動的ツールとプロバイダツール](#dynamic-and-provider-tools)
        - [動的ツール](#dynamic-tools)
        - [プロバイダツール](#provider-tools)
    - [ツールの選択と修復](#tool-choice-and-repair)
- [ステップループの制御](#controlling-the-step-loop)
    - [ステップの準備と停止条件](#preparing-steps-and-stop-conditions)
    - [メッセージの削減](#pruning-messages)
    - [ステップミドルウェア](#step-middleware)
- [ツールの承認](#tool-approvals)
    - [承認の要求](#requiring-approval)
    - [承認の検査と再開](#inspecting-and-resuming-approvals)
    - [完全な承認フロー](#complete-approval-flow)
    - [承認とワークフローの組み合わせ](#combining-approvals-with-workflows)
- [画像](#images)
    - [画像の生成と編集](#generating-and-editing-images)
    - [画像の保存](#storing-images)
- [音声](#audio)
    - [音声の生成](#generating-speech)
    - [音声の保存](#storing-audio)
- [文字起こし](#transcriptions)
    - [音声の文字起こし](#transcribing-audio)
    - [話者分離](#speaker-diarization)
- [埋め込み](#embeddings)
    - [埋め込みの生成](#generating-embeddings)
    - [マルチモーダル埋め込み](#multimodal-embeddings)
    - [埋め込みのクエリ](#querying-embeddings)
    - [類似検索ツール](#similarity-search-tool)
    - [埋め込みのキャッシュ](#caching-embeddings)
    - [バッチ処理とストリーミング](#batching-and-streaming)
- [分類](#classification)
    - [はい / いいえの判定](#yes-no-decisions)
    - [選択肢の選択](#choosing-an-option)
    - [スケールでの評価](#rating-on-a-scale)
    - [複数の質問](#asking-multiple-questions)
    - [型付き分類構造体](#typed-classification-structs)
    - [マルチモーダル入力と構造化入力](#multimodal-and-structured-inputs)
    - [分類プロバイダとフェイルオーバ](#classification-providers-and-failover)
- [イベントとトレース](#events-and-tracing)
- [テスト](#testing)
    - [エージェントのテスト](#testing-agents)
        - [複数ステップのツール実行のスクリプト化](#scripting-multi-step-tool-runs)
        - [特定のエージェントとプロバイダのフェイク](#faking-specific-agents-and-providers)
    - [画像のテスト](#testing-images)
    - [音声のテスト](#testing-audio)
    - [文字起こしのテスト](#testing-transcriptions)
    - [埋め込みのテスト](#testing-embeddings)
    - [分類のテスト](#testing-classification)

<a name="introduction"></a>
## はじめに

`go.laravel.com/ai`パッケージは、OpenAI、Anthropic、Google Gemini、ElevenLabs、xAI、TypeSafe、Ollama、Laravel CloudなどのAIプロバイダとやり取りするための、統一された表現力豊かなAPIを提供します。AI SDKを使えば、ツールと構造化出力を備えた複数ステップのエージェントを構築し、レスポンスをブラウザへストリーミングし、画像を生成・編集し、音声を合成・文字起こしし、ベクトル埋め込みを作成し、一貫したインターフェイスでコンテンツを分類できます。

ちょっとした単発のリクエストには、プロンプト文字列を指定して`ai.Prompt`を呼び出し、`context.Context`（`*web.Request`、ジョブのコンテキスト、コマンドのコンテキストなど）に対して実行します。

```go
res, err := ai
    Prompt("Summarize this changelog in two bullets.").
    Run(ctx)

if err != nil {
	return err
}

// res.Text                -> モデルの返答
// res.Usage.TotalTokens() -> 使用したトークンの合計
```

AI機能が単一のプロンプトを超えて成長したら、`ai.Agent`で再利用可能なエージェント値を定義し、ツールをアタッチし、`.Output[T]()`で構造化出力を要求し、トークンをブラウザへ直接ストリーミングし、複数ターンの会話をデータベースに永続化できます。再利用可能なエージェントとツールは通常、`handlers/`や`models/`パッケージと並ぶ`agents/`パッケージに置きます。

<a name="configuration"></a>
## 設定

Laravelはアプリケーションの起動時に、環境変数から組み込みのAIプロバイダを設定します。`AI_PROVIDER`を設定して、デフォルトのテキストプロバイダ（`laravel-cloud`、`anthropic`、`openai`、`gemini`、`xai`、`ollama`、または設定に登録したカスタム名）を選択します。埋め込み（`AI_EMBEDDINGS_PROVIDER`）、分類（`AI_CLASSIFICATION_PROVIDER`）、画像生成（`AI_IMAGES_PROVIDER`）、音声生成（`AI_AUDIO_PROVIDER`）、文字起こし（`AI_TRANSCRIPTION_PROVIDER`）には、それぞれ別のデフォルトプロバイダを選択することもできます。

```env
AI_PROVIDER=laravel-cloud
AI_EMBEDDINGS_PROVIDER=laravel-cloud
AI_CLASSIFICATION_PROVIDER=laravel-cloud
AI_IMAGES_PROVIDER=gemini
AI_AUDIO_PROVIDER=openai
AI_TRANSCRIPTION_PROVIDER=openai
```

`AI_PROVIDER`が未設定の場合、Laravelはテキスト、埋め込み、分類で`laravel-cloud`、画像（`AI_IMAGES_PROVIDER`）で`gemini`、音声と文字起こしで`openai`をデフォルトとします。各プロバイダの設定は、Goでは`config.Config`内の`config.AI`でも利用できます。

<a name="laravel-cloud"></a>
### Laravel Cloud

[Laravel Cloud Model Gateway](https://laravel.com/cloud/docs/model-gateway)を使うと、[Laravel Cloud](https://laravel.com/cloud)上の単一のマネージドゲートウェイを通じて、アプリケーションからプロバイダをまたいでモデルを呼び出せます。

- **プロバイダをまたぐ1つのAPIキー。** Anthropic、OpenAI、Google、Amazon、Cloudflareのモデルに、個別のアカウント、キー、請求サイクルを管理せずにアクセスできます。
- **統合された残高と支出上限。** 単一のクレジット残高から利用し、キーごとに月間の支出上限を設定して、AIやエージェントのコストが暴走するのを防ぎます。
- **環境の自動接続。** Laravel CloudでModel Gatewayリソースを環境にアタッチすると、`LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY`が自動的に注入され、Cloudダッシュボードで使用状況を追跡できます。

`laravel-cloud`はテキスト、埋め込み、分類のデフォルトプロバイダであるため、ローカル開発ではゲートウェイキーだけが必要です。CloudダッシュボードまたはCloud CLIでキーを発行し、`.env`に追加します。

```env
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=your-gateway-key
```

モデルIDは`provider/model`形式を使用し、`anthropic/claude-sonnet-5-5`や`openai/gpt-6.2-sol`などがあります。LaravelはClaudeモデルをゲートウェイのAnthropic Messagesエンドポイントへ、その他のテキストモデルをステートレスなOpen Responsesへ自動的にルーティングします。

リクエストはデフォルトで`https://gateway.laravel.cloud`（`LARAVEL_CLOUD_MODEL_GATEWAY_URL`）へ送信されます。デフォルトモデルとティアモデルは、`LARAVEL_CLOUD_MODEL`、`LARAVEL_CLOUD_CHEAPEST_MODEL`、`LARAVEL_CLOUD_SMARTEST_MODEL`、`LARAVEL_CLOUD_EMBEDDING_MODEL`（デフォルトは`amazon/nova-2-multimodal-embeddings`）、`LARAVEL_CLOUD_EMBEDDING_DIMENSIONS`、`LARAVEL_CLOUD_CLASSIFICATION_MODEL`（デフォルトは`cloudflare/clef-2`）で上書きできます。

> [!NOTE]
> Laravel Cloud Model GatewayはリモートのファイルURLを取得しません。`ai.FromURL`の代わりに、インラインのバイト列、ローカルファイル、ストレージパス、またはアップロードを添付してください。

<a name="anthropic"></a>
### Anthropic

AnthropicのMessages APIを使用するには、`ANTHROPIC_API_KEY`を設定し、`.env`ファイルで`AI_PROVIDER`を`anthropic`に切り替えます。

```env
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-5-5
```

オプションの上書きには`ANTHROPIC_URL`（デフォルトは`https://api.anthropic.com`）、`ANTHROPIC_VERSION`（デフォルトは`2023-06-01`）、`ANTHROPIC_CHEAPEST_MODEL`、`ANTHROPIC_SMARTEST_MODEL`があります。

<a name="openai"></a>
### OpenAI

OpenAIのResponses、Embeddings、Images、Audio、Transcriptions APIを呼び出すには、`OPENAI_API_KEY`を設定します。

```env
AI_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-6.2-sol
```

オプションの上書きには`OPENAI_URL`（デフォルトは`https://api.openai.com/v1`）、`OPENAI_ORGANIZATION`、`OPENAI_PROJECT`、`OPENAI_CHEAPEST_MODEL`、`OPENAI_SMARTEST_MODEL`、`OPENAI_EMBEDDING_MODEL`（デフォルトは`text-embedding-3-small`）、`OPENAI_EMBEDDING_DIMENSIONS`、`OPENAI_IMAGE_MODEL`、`OPENAI_AUDIO_MODEL`、`OPENAI_TRANSCRIPTION_MODEL`があります。

<a name="gemini"></a>
### Gemini

テキスト、埋め込み、分類、画像、音声、文字起こしのためにGoogleのGemini APIを呼び出すには、`GEMINI_API_KEY`を設定します。

```env
AI_PROVIDER=gemini
GEMINI_API_KEY=...
GEMINI_MODEL=gemini-4-hydrogen
```

オプションの上書きには`GEMINI_URL`（デフォルトは`https://generativelanguage.googleapis.com`）、`GEMINI_CHEAPEST_MODEL`、`GEMINI_SMARTEST_MODEL`、`GEMINI_EMBEDDING_MODEL`（デフォルトは`gemini-embedding-2`）、`GEMINI_EMBEDDING_DIMENSIONS`、`GEMINI_CLASSIFICATION_MODEL`（デフォルトは`gemini-decision-2`）、`GEMINI_IMAGE_MODEL`、`GEMINI_AUDIO_MODEL`、`GEMINI_TRANSCRIPTION_MODEL`があります。

<a name="elevenlabs"></a>
### ElevenLabs

発話生成や文字起こしのためにElevenLabsを設定するには、`ELEVENLABS_API_KEY`を設定し、`AI_AUDIO_PROVIDER`または`AI_TRANSCRIPTION_PROVIDER`を`eleven`に向けます。

```env
AI_AUDIO_PROVIDER=eleven
AI_TRANSCRIPTION_PROVIDER=eleven
ELEVENLABS_API_KEY=your-api-key
```

LaravelのデフォルトのElevenLabs音声は有料プランが必要です。無料プランを使用している場合は、アカウントで使用できる音声のIDを`.Voice(...)`に渡してください。

デフォルトモデルは`ELEVENLABS_AUDIO_MODEL`（デフォルトは`eleven_multilingual_v2`）と`ELEVENLABS_TRANSCRIPTION_MODEL`（デフォルトは`scribe_v2`）で上書きでき、`ELEVENLABS_URL`でカスタムのベースURLを指定できます。ElevenLabsは音声生成と文字起こしのみをサポートします。

<a name="xai"></a>
### xAI

xAIのGrokモデルでテキストや画像を生成するには、`XAI_API_KEY`を設定し、`AI_PROVIDER`または`AI_IMAGES_PROVIDER`を`xai`に向けます。

```env
AI_PROVIDER=xai
AI_IMAGES_PROVIDER=xai
XAI_API_KEY=xai-...
```

オプションの上書きには`XAI_URL`（デフォルトは`https://api.x.ai/v1`）、`XAI_MODEL`、`XAI_CHEAPEST_MODEL`、`XAI_SMARTEST_MODEL`、`XAI_IMAGE_MODEL`（デフォルトは`grok-imagine-image-2.0`）があります。

<a name="typesafe"></a>
### TypeSafe

TypeSafeのJev分類モデルを直接呼び出すには、`TYPESAFE_API_KEY`を設定し、`AI_CLASSIFICATION_PROVIDER`を`typesafe`に切り替えます。

```env
AI_CLASSIFICATION_PROVIDER=typesafe
TYPESAFE_API_KEY=your-api-key
TYPESAFE_CLASSIFICATION_MODEL=jev-1.14.0
```

`TYPESAFE_URL`でカスタムのベースURLを指定できます。TypeSafeは分類プロバイダであり、テキスト生成や埋め込みはサポートしません。

<a name="ollama"></a>
### Ollama

`AI_PROVIDER=ollama`をローカルのOllamaサーバに向けると、APIキーなしで自分のマシン上でモデルを実行できます。

```env
AI_PROVIDER=ollama
OLLAMA_URL=http://localhost:11434/v1
OLLAMA_MODEL=llama3.2
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

`OLLAMA_API_KEY`、`OLLAMA_CHEAPEST_MODEL`、`OLLAMA_SMARTEST_MODEL`も設定できます。

<a name="default-models"></a>
### デフォルトモデル

モデル識別子をコードベース全体にハードコードするのではなく、3つの移植可能なモデルティアのいずれかを`.Model(...)`に渡します。`ai.Cheapest`、`ai.Balanced`、`ai.Smartest`です。`.Model(...)`を省略すると、Laravelはプロバイダのバランスのデフォルトを使用します。

<div style="overflow-x: auto; white-space: nowrap;">

| プロバイダ | 最安 | バランス | 最賢 |
| --- | --- | --- | --- |
| Laravel Cloud | `anthropic/claude-haiku-5-5` | `anthropic/claude-sonnet-5-5` | `anthropic/claude-fable-5-2` |
| Anthropic | `claude-haiku-5-5` | `claude-sonnet-5-5` | `claude-fable-5-2` |
| OpenAI | `gpt-6-luna` | `gpt-6.2-sol` | `gpt-6.3-astra` |
| Gemini | `gemini-3.5-flash-lite` | `gemini-4-hydrogen` | `gemini-4-carbon` |
| xAI | `grok-4.20-non-reasoning` | `grok-4.7` | `grok-4.7` |
| Ollama | `llama3.2` | `llama3.2` | `llama3.2` |

</div>

[画像](#images)、[音声](#audio)、[文字起こし](#transcriptions)をサポートするプロバイダは、デフォルトのメディアモデルを定義します。

<div style="overflow-x: auto; white-space: nowrap;">

| プロバイダ | 画像 | 音声 | 文字起こし |
| --- | --- | --- | --- |
| OpenAI | `gpt-image-2.6-flare` | `gpt-4o-mini-tts` | `gpt-transcribe` |
| Gemini | `gemini-nano-banana-3` | `gemini-3.8-flash-lite-tts` | `gemini-3.5-transcribe` |
| ElevenLabs | - | `eleven_multilingual_v2` | `scribe_v2` |
| xAI | `grok-imagine-image-2.0` | - | - |

</div>

[埋め込み](#embeddings)をサポートするプロバイダは、デフォルトの埋め込みモデルを定義します。

<div style="overflow-x: auto; white-space: nowrap;">

| プロバイダ | モデル |
| --- | --- |
| Laravel Cloud | `amazon/nova-2-multimodal-embeddings` |
| OpenAI | `text-embedding-3-small` |
| Gemini | `gemini-embedding-2` |
| Ollama | `nomic-embed-text` |

</div>

[分類](#classification)をサポートするプロバイダは、デフォルトの判定モデルを定義します。

<div style="overflow-x: auto; white-space: nowrap;">

| プロバイダ | モデル |
| --- | --- |
| Laravel Cloud | `cloudflare/clef-2` |
| TypeSafe | `jev-1.14.0` |
| Gemini | `gemini-decision-2` |

</div>

ティアの代わりに具体的なモデル識別子が必要な場合は、`ai.ModelID`を渡します。

```go
res, err := ai.Prompt("Draft a changelog entry.").
	Provider(ai.Provider("laravel-cloud")).
	Model(ai.ModelID("openai/gpt-6.2-sol")).
	Run(r)
```

<a name="providers-and-failover"></a>
### プロバイダとフェイルオーバ

単一のプロンプトまたはエージェントでデフォルトプロバイダを上書きするには、`ai.Provider(name)`を渡します。稼働率が重要な場合は、プロバイダの順序付きリストを`.Failover(...)`に渡します。

```go
res, err := ai.Prompt("Summarize the incident timeline.").
	Failover(
		ai.Provider("anthropic").WithModel(ai.Balanced),
		ai.Provider("openai").WithModel(ai.Balanced),
		ai.Provider("gemini").WithModel(ai.Balanced),
	).
	Run(r)
```

Laravelは、試行がレート制限（`*ai.RateLimitedError`）、過負荷（`*ai.OverloadedError`）、クレジット枯渇（`*ai.InsufficientCreditsError`）、タイムアウト、または`5xx`サーバエラーで失敗した場合、プロバイダを順番に試行します。クライアントエラー（`4xx`の検証エラーや不正な認証情報）は、フォールバックプロバイダを試さず即座に失敗します。

> [!NOTE]
> 複数ステップのターン中にローカルツールが1つでも実行された後、またはストリームがクライアントへチャンクを出力した後は、副作用と部分的な出力の一貫性を保つため、Laravelは別のプロバイダへのフェイルオーバを停止します。

<a name="runtime-providers-and-user-keys"></a>
### 実行時のプロバイダとユーザーキー

アプリケーションがテナントに独自のAPIキーを持ち込ませる（BYOK）場合や、リクエストをユーザーごとのエンドポイントへルーティングする場合は、環境変数から読み込む代わりに実行時にプロバイダターゲットを構築します。

```go
res, err := ai.Prompt("Analyze these quarterly numbers.").
	Provider(ai.OpenAI(tenant.OpenAIKey).WithModel(ai.Smartest)).
	Run(r)
```

Laravelはすべての組み込みプロバイダに対して実行時コンストラクタを提供します。

```go
ai.Anthropic(apiKey)
ai.OpenAI(apiKey)
ai.Gemini(apiKey)
ai.LaravelCloud(apiKey)
ai.XAI(apiKey)
ai.ElevenLabs(apiKey)
ai.TypeSafe(apiKey)
ai.Ollama("http://gpu.internal:11434/v1")
ai.OpenAICompatible("https://api.groq.com/openai/v1", groqKey)
```

各実行時ターゲットは`.WithModel(model)`、`.BaseURL(url)`、`.Header(key, value)`、`.Option(key, value)`をサポートし、`ai.Failover(...)`内で実行時ターゲットを混在させられます。

<a name="custom-providers"></a>
### カスタムプロバイダ

独自のゲートウェイや組み込まれていないモデルベンダーを統合するには、`ai.TextProvider`を実装して`laravel.Options.AIProviders`に登録します（またはパッケージから`Registrar.AIProvider`で登録します）。

```go
// bootstrap/app.go
laravel.Options{
	AIProviders: map[string]ai.TextProvider{
		"bedrock": bedrock.New(cfg),
	},
}
```

登録後は、`AI_PROVIDER=bedrock`または`ai.Provider("bedrock")`で選択します。プロバイダがリクエストごとの実行時設定を必要とする場合は、`Options.AIDrivers`（または`Registrar.AIDriver`）にファクトリを登録し、`ai.Driver("bedrock", map[string]any{"region": tenant.Region})`で選択します。

単発のインラインプロバイダには、任意の`ai.TextProvider`を`ai.Custom(provider)`でラップするか、任意の`ai.EmbeddingProvider`、`ai.ClassificationProvider`、`ai.ImageProvider`、`ai.AudioProvider`、`ai.TranscriptionProvider`を`ai.CustomService(name, provider)`でラップします。

<a name="prompts"></a>
## プロンプト

再利用可能なエージェント定義を必要としない単独のタスクでは、`ai.Prompt`でリクエストを組み立て、`.Run(ctx)`または`.Stream(ctx)`で完了させます。

```go
res, err := ai.Prompt("Rewrite this paragraph in plain English: " + draft).
	Instructions("Preserve technical accuracy while cutting jargon.").
	Run(r)
```

`ai.Pending[T]`のすべてのビルダメソッドは新しい変更不可のコピーを返すため、設定済みのベースプロンプトを変更せずに複数の呼び出し間で共有できます。

<a name="prompt-options"></a>
### プロンプトオプション

サンプリング、予算、推論の労力、HTTPヘッダ、タイムアウト、プロバイダ固有のパラメータを、プロンプトまたはエージェント上で直接調整します。

```go
res, err := ai.Prompt("Design a partitioning strategy for this schema.").
	Instructions("Explain tradeoffs concisely.").
	Model(ai.Smartest).
	Reasoning(ai.ReasoningHigh).
	MaxOutputTokens(2048).
	StopSequences("---").
	Seed(42).
	Timeout(45 * time.Second).
	Header("X-Request-Source", "architecture-review").
	Run(r)
```

サンプリング制御をサポートするプロバイダとモデルでは、`.Temperature(0.2)`と`.TopP(0.9)`も設定できます。カスタムのサンプリングパラメータを禁止するモデル（Claude 5.x、GPT-6.x、推論モードなど）はそれらのフィールドを自動的に無視するため、共有エージェントやフェイルオーバチェーンは移植可能なままです。Geminiでは思考トークンが`MaxOutputTokens`に計上されるため、推論プロンプトには思考と最終回答の両方に十分な予算を与えてください。

データベースの会話ストアを使わずに、明示的な複数ターンのメッセージ履歴を指定するには、`ai.SystemMessage`、`ai.UserMessage`、`ai.AssistantMessage`を付けて`.Messages(...)`を呼び出します。

```go
res, err := ai.Prompt("What else should I pack?").
	Messages(
		ai.UserMessage("I am flying to Tokyo in November."),
		ai.AssistantMessage("Pack layers and a compact umbrella."),
	).
	Run(r)
```

<a name="attachments"></a>
### 添付ファイル

画像、PDF、音声クリップ、その他のドキュメントをプロンプトと一緒に送信するには、`.Attach(...)`に添付ファイルを渡します。

ファイルの内容がすでにメモリ内にある場合は`ai.FromBytes`を使用し、URLでリモートの画像やドキュメントを参照する場合は`ai.FromURL`を使用します。

```go
res, err := ai.Prompt("Extract the invoice total from this PDF.").
	Attach(ai.FromBytes(pdfBytes, "application/pdf")).
	Run(ctx)

description, err := ai.Prompt("Describe what is shown in this screenshot.").
	Attach(ai.FromURL("https://example.com/screen.png", "image/png")).
	Run(ctx)
```

デフォルトの[ストレージディスク](filesystem.md)、名前付きストレージディスク、またはアプリケーションのベースパスからの相対ローカルパスにあるファイルを添付するには、`ai.FromStorage`、`ai.FromDisk`、`ai.FromPath`を使用します。いずれもパスからMIMEタイプとファイル名を推論し、プロンプトの実行時にファイルを遅延して読み込みます。

```go
res, err := ai.Prompt("Summarize the line items on this invoice.").
	Attach(ai.FromStorage("invoices/2026-04.pdf")).
	Run(ctx)

report := ai.FromDisk("s3", "reports/q1.pdf")
terms := ai.FromPath("resources/terms.pdf")
```

マルチパートフォームリクエストから`*web.Upload`を添付するには、`ai.FromUpload`でラップします。

```go
res, err := ai.Prompt("List every line item and the total.").
	Attach(ai.FromUpload(in.Receipt)).
	Run(r)
```

添付ファイルの表示ファイル名をカスタマイズしたり、推論されたMIMEタイプを上書きしたりする場合は、`.Name(...)`と`.ContentType(...)`をチェーンします。

```go
invoice := ai.FromStorage("exports/42.bin").
	Name("invoice-42.pdf").
	ContentType("application/pdf")
```

<a name="agents"></a>
## エージェント

単発のプロンプトは素早い生成に最適ですが、ほとんどのAI機能は単一のプロンプト呼び出しの枠を超えて成長します。再利用可能な指示、ツール、モデル設定、ミドルウェア、構造化出力をパッケージ化し、ハンドラ、ジョブ、コマンド、ワークフロー間で共有したい場合は、`ai.Agent`で再利用可能なエージェント値を定義します。エージェントは、サポートコーチ、請求スペシャリスト、ドキュメントヘルパなど、アプリケーションが必要とする場所で呼び出せるように一度だけ設定する専任のアシスタントと考えてください。

<a name="defining-agents"></a>
### エージェントの定義

慣例として、エージェントは`handlers/`や`models/`パッケージと並ぶ`agents/`パッケージに置き、ツールはそれを使用するエージェントの隣か、共有の`tools/`パッケージに置きます。

`ai.Agent(name)`で名前付きエージェントを作成します。`ai.Definition[T]`は変更不可であるため、エージェントをパッケージレベルの値として定義したり、ドメイン入力を受け取る通常のGo関数から返したりできます。

```go
// agents/support.go
package agents

import "go.laravel.com/ai"

var SupportCoach = ai.Agent("support-coach").
	Instructions("Help support engineers draft accurate, empathetic customer replies.").
	Model(ai.Balanced).
	MaxSteps(6)

func SupportCoachFor(plan string) ai.Definition[string] {
	return SupportCoach.Instructions(
		"Help support engineers reply to a customer on the " + plan + " plan.",
	)
}
```

<a name="invoking-agents"></a>
### エージェントの呼び出し

エージェント定義で`.Prompt(text)`を呼び出してターンごとの`ai.Pending[T]`を作成し、必要に応じてリクエストごとのオプションを上書きしたり[添付ファイル](#attachments)を含めたりして、`.Run(ctx)`を呼び出します。

```go
res, err := agents.SupportCoach.
	Prompt("Draft a reply explaining our refund window.").
	Run(r)

res, err = agents.SupportCoach.
	Prompt("Review the line items on this invoice.").
	Attach(ai.FromStorage("invoices/2026-04.pdf")).
	Run(r)
```

<a name="inspecting-the-response"></a>
#### レスポンスの検査

`Run(ctx)`は型付きの`*ai.Response[T]`を返します。テキストエージェントでは、`res.Output`と`res.Text`のどちらもが最終的なテキストレスポンスを保持します。構造化エージェントでは、`res.Output`が検証済みのGo構造体を保持し、`res.Text`が生のJSONテキストを保持します。

```go
res.Output           // T（文字列または構造化出力の構造体）
res.Text             // 最終的なアシスタントのテキスト
res.Reasoning        // モデルの推論の要約（あれば）
res.Citations        // ホスト型検索ツールが返したWeb引用
res.ToolCalls        // 実行全体で要求されたすべてのツール呼び出し
res.ToolResults      // 実行全体で返されたすべてのツール結果
res.Messages         // そのターンの完全なメッセージ記録
res.FinishReason     // ai.FinishStop, ai.FinishToolCalls, ai.FinishLength, ...
res.StoppedBy        // ai.StoppedNatural, ai.StoppedCondition, ai.StoppedAwaitingApproval, ...
res.Provider         // 最終ステップを処理したプロバイダ
res.Model            // 応答した具体的なモデルID
res.ConversationID   // Remember / ForUser を使った場合の永続化された会話ID
```

<a name="token-usage-and-steps"></a>
#### トークン使用量とステップ

すべてのレスポンスは、`res.Usage`内のすべてのステップにわたるトークン数を集計します。`InputTokens`はモデルへ送信したプロンプトトークンの合計（キャッシュ読み取りとキャッシュ書き込みを含む）を保持し、`OutputTokens`は生成した補完トークンの合計（推論トークンを含む）を保持し、`TotalTokens()`はその合計を返します。

```go
slog.InfoContext(r, "Agent run completed",
	"provider", res.Provider,
	"model", res.Model,
	"input_tokens", res.Usage.InputTokens,
	"output_tokens", res.Usage.OutputTokens,
	"total_tokens", res.Usage.TotalTokens(),
	"steps", len(res.Steps),
	"stopped_by", res.StoppedBy,
)
```

プロバイダが[プロンプトキャッシュ](#prompt-caching)や推論の使用量を報告する場合、`CacheReadTokens`、`CacheWriteTokens`、`ReasoningTokens`がそれらの数を保持します。キャッシュから読み取られも書き込まれもしなかった入力トークンの数が必要な場合は、`UncachedInputTokens()`を呼び出します。

```go
cached := res.Usage.CacheReadTokens
uncached := res.Usage.UncachedInputTokens()
```

一部のプロバイダは、リクエストのコストに影響するがトークン数ではない詳細（Anthropicの`speed`やWeb検索回数など）も報告します。各ステップの`RawUsage`はプロバイダ独自の`usage`オブジェクトを生のJSONとして保持するため、プロバイダが送信する任意のフィールドをデコードできます。

```go
for _, step := range res.Steps {
	if step.RawUsage == nil {
		continue
	}

	var usage struct {
		Speed         string `json:"speed"`
		ServerToolUse struct {
			WebSearchRequests int `json:"web_search_requests"`
		} `json:"server_tool_use"`
	}
	if err := json.Unmarshal(step.RawUsage, &usage); err != nil {
		return web.Fail(err)
	}

	slog.InfoContext(r, "Step finished",
		"step", step.Number,
		"speed", usage.Speed,
		"searches", usage.ServerToolUse.WebSearchRequests,
	)
}
```

`RawUsage`は、プロバイダが使用量を報告しない場合は`nil`で、その中のキーはプロバイダ間で異なります。

`res.Steps`は完了したすべてのモデルのターンを順番に記録し、`res.StoppedBy`はループが終了した理由（`ai.StoppedNatural`、`ai.StoppedMaxSteps`、`ai.StoppedAwaitingApproval`など）を教えてくれます。

<a name="returning-responses-from-handlers"></a>
#### ハンドラからのレスポンス返却

`res.Output`や`res.Text`は、ハンドラが必要とする任意のレスポンス（`web.JSON`、`web.Text`、Inertiaページなど）で整形して返せます。すぐに使えるJSONレスポンスが必要な場合は、`res.Response()`を呼び出して任意の`*ai.Response[T]`を直接`*web.Response`に変換します。

ターンが人間によるツール承認待ちで一時停止した場合、`res.Response()`は自動的に`pending_approvals`と`approval_token`を含む`awaiting_approval`ペイロードを返します。

```go
type AskInput struct {
	Question string `json:"question"`
}

func (f *AskInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Question, rule.Required),
	)
}

func Ask(r *web.Request) *web.Response {
	in, err := r.Validate[AskInput]()
	if err != nil {
		return web.Fail(err)
	}

	res, err := agents.SupportCoach.Prompt(in.Question).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

`Run(r)`を呼び出すと、単一のHTTPレスポンスを送信する前に生成全体が完了するのを待ちます。トークンを到着次第ブラウザへストリーミングするには、[HTTPストリーム](#http-streams)で示すように代わりに`.Stream(r)`を呼び出します。

<a name="prompt-caching"></a>
### プロンプトキャッシュ

エージェントが毎ターン長い指示や多数のツール定義を送信する場合は、エージェント定義または単一の呼び出しでプロンプトキャッシュを有効にし、それらのブロックをプロバイダ側のキャッシュ対象としてマークします。

```go
var DocsAgent = ai.Agent("docs").
	Model(ai.ModelID("anthropic/claude-sonnet-5-5")).
	Instructions(referenceMarkdown).
	Tools(SearchDocs).
	CacheInstructions(true).
	CacheToolDefinitions(true)
```

Anthropic（直接、およびLaravel CloudのClaudeモデル経由）はこれらのフラグを一時的な`cache_control`ブレークポイントに変換し、プロバイダが返す場合は`res.Usage`が`CacheWriteTokens`と`CacheReadTokens`を報告します。

<a name="streaming"></a>
## ストリーミング

ユーザーがモデルの生成するトークンをリアルタイムに見ると、長い回答はずっと速く感じられます。`.Run(ctx)`の代わりに`.Stream(ctx)`を呼び出すと、遅延評価の`*ai.Stream[T]`が得られます。イベントの読み込みを開始するか、ハンドラからストリームを返すまで、ネットワークリクエストは開始されません。

<a name="http-streams"></a>
### HTTPストリーム

ハンドラから`stream.Response()`を返すと、サーバ送信イベントをブラウザへストリーミングします。

```go
type ChatInput struct {
	Message string `json:"message"`
}

func (f *ChatInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func Chat(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		Response()
}
```

デフォルトでは、LaravelはJSONペイロードを伴う名前付きSSEイベント（`stream_start`、`text_delta`、`tool_call`、`tool_progress`、`tool_result`、`step_finish`、`stream_end`）を出力します。

```text
event: stream_start
data: {"type":"stream_start","invocation_id":"...","agent":"support-coach"}

event: text_delta
data: {"type":"text_delta","delta":"Hello"}

event: text_delta
data: {"type":"text_delta","delta":", world!"}

event: stream_end
data: {"type":"stream_end","provider":"anthropic","model":"claude-sonnet-5-5"}
```

カスタムのSSEパーサを書かずに既存のフロントエンドチャットライブラリと統合するには、`.Vercel()`でワイヤ形式を[Vercel AI SDKストリームプロトコル](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol)（`useChat`や`useCompletion`と互換）に切り替えるか、`.AGUI()`で[Agent User Interaction（AG-UI）プロトコル](https://docs.ag-ui.com)（CopilotKitのようなAG-UIクライアントと互換）に切り替えます。

```go
// Vercel AI SDKストリームプロトコル（x-vercel-ai-ui-message-stream: v1 を設定）
func ChatVercel(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		Vercel()
}

// Agent User Interaction（AG-UI）プロトコル
func ChatAGUI(r *web.Request) *web.Response {
	in, err := r.Validate[ChatInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		AGUI()
}
```

[TanStack AI](https://tanstack.com/ai)のようないくつかのAG-UIクライアントは、独自の`threadId`と`runId`を選択し、各リクエストで送信し、レスポンスで再び返ることを期待します。デフォルトでは、Laravelは[会話](#storing-conversations)のIDを`threadId`として報告し、プロンプトごとに新しい`runId`を生成します。クライアントのIDを報告するには、`AGUI`を呼び出す前にそれらを`ThreadID`と`RunID`に渡します。

```go
type AGUIInput struct {
	Message  string `json:"message"`
	ThreadID string `json:"threadId"`
	RunID    string `json:"runId"`
}

func (f *AGUIInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func ChatAGUI(r *web.Request) *web.Response {
	in, err := r.Validate[AGUIInput]()
	if err != nil {
		return web.Fail(err)
	}

	return agents.SupportCoach.Prompt(in.Message).
		Stream(r).
		ThreadID(in.ThreadID).
		RunID(in.RunID).
		AGUI()
}
```

ブラウザがストリームの途中で切断すると、Laravelは上流のプロバイダリクエストを即座にキャンセルし、未使用のトークンへの支払いを停止します。`.OnFinish(...)`をアタッチするとストリーム完了後に請求などの副作用を実行でき、`.OnError(...)`はストリームが失敗したとき（プロバイダが途中で過負荷になった場合など）のエラーを記録し、`.OnAbort(...)`は早期切断を検出します。`OnAbort`はキャンセルされていないアプリケーションコンテキストのコピーを受け取るため、ログ出力やデータベース書き込みは引き続き成功します。

```go
return agents.SupportCoach.Prompt(in.Message).
	Stream(r).
	OnFinish(func(ctx context.Context, res *ai.Response[string]) error {
		return recordUsage(ctx, res.Usage)
	}).
	OnError(func(ctx context.Context, err error) {
		recordFailure(ctx, err)
	}).
	OnAbort(func(ctx context.Context) {
		slog.InfoContext(ctx, "client disconnected mid-stream")
	}).
	Response()
```

<a name="consuming-streams-in-go"></a>
### Goでのストリーム消費

コマンド、ジョブ、サービスの内部では、すべてのイベントには`stream.Events()`を、テキスト差分のみには`stream.Text()`をレンジで反復します。ループから抜けるとプロバイダリクエストがキャンセルされ、それ以降のツール実行が停止します。

```go
stream := agents.SupportCoach.Prompt("Explain Go context cancellation.").Stream(ctx)

for delta, err := range stream.Text() {
	if err != nil {
		return err
	}
	fmt.Print(delta)
}
```

ツール呼び出し、進捗更新、最終的な型付き`*ai.Response[T]`をまとめて検査するには、`stream.Events()`を反復します。

```go
for ev, err := range stream.Events() {
	if err != nil {
		return err
	}
	switch ev.Kind {
	case ai.StreamEventTextDelta:
		fmt.Print(ev.Delta)
	case ai.StreamEventToolProgress:
		fmt.Printf("\n[progress %s] %s\n", ev.ToolName, ev.Data)
	case ai.StreamEventFinish:
		fmt.Printf("\nTokens used: %d\n", ev.Response.Usage.TotalTokens())
	}
}
```

ストリームは以下の`ai.StreamEventKind`値を生成します。

- **ライフサイクル**: `StreamEventStart`, `StreamEventStepStart`, `StreamEventStepFinish`, `StreamEventFinish`
- **テキスト**: `StreamEventTextStart`, `StreamEventTextDelta`, `StreamEventTextEnd`
- **推論**: `StreamEventReasoningStart`, `StreamEventReasoningDelta`, `StreamEventReasoningEnd`
- **ツール**: `StreamEventToolInputDelta`, `StreamEventToolInputError`, `StreamEventToolCall`, `StreamEventToolProgress`, `StreamEventToolResult`, `StreamEventApprovalRequest`
- **プロバイダメタデータ**: `StreamEventCitation`

ストリームを最後まで消費した後の最終レスポンスだけが必要な場合は、`res, err := stream.Finish()`を呼び出します。

<a name="broadcasting-streams"></a>
### ストリームのブロードキャスト

エージェントがバックグラウンドジョブ内で実行され、WebSocket経由で接続中のブラウザへライブ更新をプッシュする場合は、`stream.Broadcast(ctx, channels...)`を呼び出します。Laravelは各イベントを`ai.<event_name>`（`ai.text_delta`、`ai.tool_call`、`ai.stream_end`など）としてブロードキャストし、最終的な`*ai.Response[T]`を返します。

```go
ch := broadcast.Private("chats." + chatID)

res, err := agents.SupportCoach.Prompt(message).
	Stream(ctx).
	Broadcast(ctx, ch)
```

チャンネルとWebSocketの詳細については、[ブロードキャスト](broadcasting.md)ガイドを参照してください。

<a name="storing-conversations"></a>
## 会話の保存

デフォルトでは、エージェントの呼び出しはステートレスであり、データベースに何も書き込みません。複数ターンのチャット履歴をHTTPリクエスト間で永続化するには、Laravelの`ai.CreateTables`マイグレーションを登録して`agent_conversations`と`agent_conversation_messages`テーブルを作成します。

```go
// database/migrations/migrations.go
var All = []db.Migration{
	{Name: "2026_01_01_000000_create_ai_tables", Run: ai.CreateTables},
}
```

次に、最初のターンを`.ForUser(...)`で所有者に紐付け、後続の各ターンで返された`ConversationID`を`.Continue(conversationID, owner)`に渡します。

```go
// サインイン中のユーザーが所有する新しい会話を開始する
first, err := agents.SupportCoach.Prompt("My invoice #1042 looks wrong.").
	ForUser(ai.OwnerFromContext(r)).
	ConversationTitle("Invoice #1042").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// 後続のリクエストで同じ会話を続ける
second, err := agents.SupportCoach.Prompt("Can you refund the duplicate charge?").
	Continue(first.ConversationID, ai.OwnerFromContext(r)).
	Run(r)
```

最初のメッセージでクライアントが`conversation_id`を省略し、後続のターンで送信する可能性がある単一のチャットエンドポイントでは、`ForUser`と`Continue`を分岐させる代わりに`.Conversation(id, owner)`を使用します。

```go
res, err := agents.SupportCoach.Prompt(in.Message).
	Conversation(in.ConversationID, ai.OwnerFromContext(r)).
	Run(r)
```

`ai.Owner`（`ai.OwnerFromContext(r)`、`ai.OwnerFor(user.ID)`、`ai.OwnerForUser(user)`）を渡すと、Laravelはすべての読み取り、継続、削除で所有権を強制します。別のユーザーが他人の`ConversationID`を渡した場合、Laravelは`*ai.ConversationNotFoundError`を返し、`web.Fail`は会話の存在を漏らすことなく`404 Not Found`レスポンスとしてレンダリングします。

Laravelはターン全体が完了するのを待たず、各メッセージをステップの完了と同時に保存します。複数ステップの実行が途中で失敗したりクライアントが切断したりしても、ユーザーのプロンプトと完了したツール呼び出しはデータベースに残ります。

<a name="managing-conversations"></a>
### 会話の管理

`ai.Conversations()`を使用して、ハンドラやジョブから保存済みの会話を一覧、検査、削除します。たとえば、ユーザーの会話サイドバーをレンダリングしたり、開いているチャットの履歴を読み込んだりする場合です。

```go
owner := ai.OwnerFromContext(r)

// ユーザーの最近更新された20件の会話を一覧表示する
convs, err := ai.Conversations().ListFor(r, owner, 20)

// 1つの会話とそのメッセージを読み込む
conv, err := ai.Conversations().Find(r, convID, owner)
msgs, err := ai.Conversations().Messages(r, convID, owner)

// または直近50件のメッセージのみを読み込む
recent, err := ai.Conversations().RecentMessages(r, convID, 50, owner)

// 会話とそのすべてのメッセージを削除する
err = ai.Conversations().Delete(r, convID, owner)
```

`Find`、`Messages`、`RecentMessages`、`Delete`の`owner`引数は省略可能です。`ai.Owner`を渡すと所有権が強制され、別のユーザーがその会話を所有している場合は`*ai.ConversationNotFoundError`（`404 Not Found`）が返ります。省略すると、管理ツールやバックグラウンドジョブがIDだけで会話を検索・削除できます。

<a name="attachments-in-stored-conversations"></a>
### 保存された会話の添付ファイル

メッセージにストレージディスクやローカルパスからの[添付ファイル](#attachments)がある場合、Laravelは各ファイルへの参照を保存し、以降のターンで再び読み込みます。そのため、会話が続く可能性がある間はファイルを保持してください。ファイルが削除されている場合、Laravelは添付ファイルが利用できなくなったことをモデルに伝えて会話を続けます。アップロードされたファイルはメッセージと共にデータベースに保存されるため、大きなアップロードでは先に[ファイルを保存](filesystem.md)し、`ai.FromStorage`で添付してください。

<a name="limiting-loaded-messages"></a>
### 読み込むメッセージの制限

会話を再開するとき、Laravelはデフォルトで直近100件のメッセージを読み込み（`ai.DefaultMaxConversationMessages`）、カットオフがツール呼び出しのペアを分割する場合は先頭の孤立したツール結果メッセージを取り除きます。このウィンドウを変更するには、エージェント定義または単一のターンで`.MaxConversationMessages(...)`を呼び出します。

```go
var SupportCoach = ai.Agent("support-coach").
	MaxConversationMessages(50)

// または単一のターンで上書きする
res, err := SupportCoach.Prompt("What did we decide?").
	Continue(conversationID, ai.OwnerFromContext(r)).
	MaxConversationMessages(25).
	Run(r)
```

<a name="pruning-old-conversations"></a>
### 古い会話の剪定

スケジュールタスクから`ai.PruneConversations(ctx, olderThan)`を呼び出して、非アクティブな会話とそのメッセージを削除します。

```go
// 30日以上更新されていない会話を削除する
deleted, err := ai.PruneConversations(ctx, 30*24*time.Hour)
```

<a name="attaching-metadata"></a>
### メタデータの付与

`.Meta(key, value)`を呼び出して、そのターンの永続化されたメッセージ行と共にカスタムのJSONメタデータ（テナントIDやリクエスト元など）を保存します。

```go
res, err := agents.SupportCoach.Prompt(question).
	ForUser(ai.OwnerFromContext(r)).
	Meta("tenant_id", tenant.ID).
	Run(r)
```

<a name="database-tables"></a>
### データベーステーブル

`ai.CreateTables`マイグレーションは2つのテーブルを作成し、これらを直接クエリすることもできます（たとえば、ユーザーの会話サイドバーをレンダリングしたり、トークン使用量を検査したり、承認待ちのターンを検索したりするため）。

**`agent_conversations`**（`(user_id, updated_at)`と`(updated_at)`にインデックス）。

| カラム | 説明 |
| --- | --- |
| `id` | UUIDv7文字列の主キー |
| `user_id` | NULL許容の所有者ID文字列 |
| `agent` | 会話を所有するエージェントの名前 |
| `title` | 最初のプロンプトまたは`.ConversationTitle(...)`から導出されたタイトル |
| `pending_state` | ツール承認待ちで一時停止したターンのNULL許容JSON状態 |
| `created_at`, `updated_at` | タイムスタンプ |

**`agent_conversation_messages`**（`(conversation_id, created_at)`と`(user_id)`にインデックス）。

| カラム | 説明 |
| --- | --- |
| `id` | UUIDv7文字列の主キー |
| `conversation_id` | `agent_conversations.id`へのリンク |
| `user_id` | NULL許容の所有者ID文字列 |
| `agent` | そのターンを処理したエージェントの名前 |
| `role` | `"system"`、`"user"`、`"assistant"`、または`"tool"` |
| `status` | `"completed"`、`"awaiting_approval"`、または`"failed"` |
| `content` | 表示や検索用のプレーンテキスト内容 |
| `parts` | 再生用にシリアライズされたメッセージパーツJSON |
| `attachments` | メッセージで送信されたNULL許容JSON添付ファイル |
| `tool_calls` | ターンで要求されたNULL許容JSONツール呼び出し |
| `tool_results` | ターンで返されたNULL許容JSONツール結果 |
| `usage` | アシスタントのターンのNULL許容JSONトークン数 |
| `meta` | プロバイダメタデータとカスタムの`.Meta(...)`フィールドを含むNULL許容JSON |
| `created_at` | タイムスタンプ |

<a name="structured-output"></a>
## 構造化出力

アプリケーションが散文ではなく型付きデータを必要とする場合は、エージェント定義またはプロンプトで`.Output[T]()`を呼び出します。Laravelは`T`の構造体タグからJSONスキーマを導出してプロバイダへ送信します。LaravelはJSONレスポンスを`res.Output`へデコードする前にスキーマに対して検証します。

```go
type TicketTriage struct {
	Category string   `json:"category" ai:"enum=billing|bug|feature|other"`
	Priority int      `json:"priority" description:"Urgency from 1 (low) to 5 (critical)" ai:"min=1,max=5"`
	Summary  string   `json:"summary" ai:"min_len=10,max_len=200"`
	Tags     []string `json:"tags" ai:"max_len=5"`
}

var Triager = ai.Agent("ticket-triager").
	Instructions("Classify incoming customer support tickets.").
	Output[TicketTriage]()

res, err := Triager.Prompt(ticket.Body).Run(r)
if err != nil {
	return web.Fail(err)
}

// res.Outputの型はTicketTriage
priority := res.Output.Priority
```

`.Output[T]()`を呼び出すと、エージェントやプロンプトにすでにアタッチされているツール、指示、ミドルウェア、プロバイダ設定が保持されます。`ai.AgentOf[TicketTriage]("ticket-triager")`で型付きエージェントを直接作成することもできます。

<a name="ad-hoc-structured-output"></a>
### アドホックな構造化出力

単発の抽出では、`ai.Prompt`で`.Output[T]()`をチェーンするか、`ai.Structured[T]`から直接始めます。

```go
res, err := ai.Structured[TicketTriage]("Classify: " + ticket.Body).
	Model(ai.Cheapest).
	Run(r)
```

<a name="enums-and-field-descriptions"></a>
### Enumとフィールドの説明

標準の`json`、`description`、`ai`構造体タグでモデルを誘導し、検証を厳格にします。

- `description:"..."`はフィールドのJSONスキーマ説明を追加します。
- `ai:"enum=a|b|c"`は文字列フィールドを明示的な値のリストに制限します。
- `ai:"min=N,max=N"`は数値の境界（または文字列とスライスの最小・最大長）を強制します。
- `ai:"min_len=N,max_len=N"`は文字列のルーン数またはスライスの要素数を強制します。
- `ai:"pattern=REGEX"`は文字列をGoの正規表現に対して検証します。
- `ai:"required"`または`ai:"optional"`は、フィールドが必須かどうかを上書きします（ポインタフィールドと`omitempty`/`omitzero`フィールドはデフォルトでオプションです）。

構造体タグで表現できないスキーマについては、型に`ai.SchemaProvider`（`Schema() ai.Schema`）を実装します。

<a name="validating-model-output"></a>
### モデル出力の検証

LaravelはGoへデコードする前に、モデルの生のJSONをスキーマの制約に対して検証します。最初のレスポンスが制約に違反しているか不正なJSONを含む場合、Laravelは検証エラーをモデルへフィードバックする修復リトライを自動的に1回実行します。修復後のレスポンスも検証に失敗した場合、`Run`は`*ai.InvalidOutputError`を返します。

<a name="tools"></a>
## ツール

ツールを使うと、エージェントはライブのデータベース行を検索したり、内部サービスを呼び出したり、ユーザーの代わりにアクションを実行したりできます。モデルがツール呼び出しを要求すると、Laravelは引数を検証し、Goハンドラを実行し、JSON結果をモデルへ返し、モデルが最終回答を生成するか停止条件に達するまでループを続けます。

<a name="defining-tools"></a>
### ツールの定義

`ai.Function[In, Out]`で型付きツールを構築します。Laravelは`In`からツールの入力JSONスキーマを導出し、受信した引数をそれに対して検証し、`Out`をモデル用のJSONへマーシャリングします。

```go
type OrderLookup struct {
	OrderID string `json:"order_id" description:"The order identifier, such as ord_1042"`
}

type OrderSummary struct {
	ID     string `json:"id"`
	Status string `json:"status"`
	Total  int64  `json:"total_cents"`
}

var LookupOrder = ai.Function("lookup_order", "Look up an order's current status and total.",
	func(ctx context.Context, in OrderLookup) (OrderSummary, error) {
		order, err := db.Table("orders").
			WhereEq("id", in.OrderID).
			First[OrderSummary](ctx)
		if err != nil {
			return OrderSummary{}, err
		}
		return order, nil
	},
)

var OrderAgent = ai.Agent("order-assistant").
	Instructions("Answer customer questions about their orders.").
	Tools(LookupOrder)
```

<a name="accessing-services-and-the-database"></a>
#### サービスとデータベースへのアクセス

すべてのツールハンドラは、`Run(ctx)`または`Stream(ctx)`からアクティブな`context.Context`を受け取ります。つまり、`services.From(ctx)`、`db`クエリ（開いている`db.Transaction`を含む）、`cache`、`storage`、`auth.ID(ctx)`は、HTTPハンドラ内と同じようにツールハンドラ内でも動作します。

エージェントがHTTPリクエストの外（キューに入ったジョブやワークフローのステップ内など）で実行される場合、ツールが`auth.ID(ctx)`を読み取るなら、エージェントを実行する前に`auth.WithUser`でユーザーをコンテキストにアタッチしてください。

```go
ctx = auth.WithUser(ctx, &user)

res, err := OrderAgent.Prompt("Summarize my recent orders.").Run(ctx)
```

<a name="tool-context"></a>
#### ツールコンテキスト

ツールハンドラ内で`ai.ToolContextFrom(ctx)`を呼び出し、ログ出力や相関のために現在の`CallID`、`ToolName`、`InvocationID`、`StepNumber`を読み取ります。ストリーミング実行での長時間実行ツールでは、`ai.Progress(ctx, data)`を呼び出して予備的なライブ更新をクライアントへ出力します。

```go
var RunReport = ai.Function("run_report", "Generate a quarterly sales report.",
	func(ctx context.Context, in ReportInput) (ReportResult, error) {
		tc := ai.ToolContextFrom(ctx)
		slog.InfoContext(ctx, "Building sales report",
			"invocation_id", tc.InvocationID,
			"call_id", tc.CallID,
			"step", tc.StepNumber,
		)

		_ = ai.Progress(ctx, map[string]any{"stage": "querying", "percent": 25})
		rows, err := loadSalesRows(ctx, in.Quarter)
		if err != nil {
			return ReportResult{}, err
		}

		_ = ai.Progress(ctx, map[string]any{"stage": "summarizing", "percent": 80})
		return summarizeSales(rows), nil
	},
)
```

進捗更新はツールの実行中にクライアントへライブでストリーミングされ、AIプロバイダへは送信されないため、すべてのプロバイダで同じように動作します。LaravelのデフォルトのSSEストリームでは各更新が`tool_progress`イベントとして届きます。`.Vercel()`ストリームでは`preliminary: true`付きの`tool-output-available`チャンクを出力し、`.AGUI()`ストリームでは`CUSTOM`イベント（`name: "tool_progress"`）を出力します。エージェントがストリーミングなしで実行される場合（キューに入ったジョブや`.Run(ctx)`など）、`ai.Progress`は何もしないサイレントなno-opです。

<a name="concurrency-and-errors"></a>
### 並行性とエラー

デフォルトでは、Laravelはツール呼び出しを順次実行します（`ToolConcurrency(1)`）。これによりデータベーストランザクションと順序付きの副作用が予測可能になります。エージェントが独立した読み取り専用ツールを公開しており、1ステップ内で並列実行したい場合は、`.ToolConcurrency(n)`を設定します。

```go
var ResearchAgent = ai.Agent("researcher").
	Tools(SearchDocs, FetchMetrics).
	ToolConcurrency(4)
```

任意の`ai.Tool`で`.Timeout(10 * time.Second)`を設定して、ツールごとの期限を指定できます。ツールハンドラがエラーを返したりパニックを起こしたりした場合、Laravelはそれを捕捉し、`ai.ToolFailed`をディスパッチし、エラーの`ai.ToolResult`をモデルへ返すため、モデルはリクエストをクラッシュさせる代わりに失敗から回復したり説明したりできます。

<a name="sub-agents"></a>
### サブエージェント

複雑なワークフローは、すべての指示とツールを単一のプロンプトに詰め込むより、焦点を絞った専門家に分割した方がうまくいくことがよくあります。`ai.AgentTool`を使えば、任意の`ai.Definition[T]`を、コーディネータエージェントが作業を委任できるツールとして公開できます。

親モデルが委任を決定すると、プロンプト文字列でサブエージェントツールを呼び出します。サブエージェントは独自のモデル、指示、ツールで実行され、最終出力を親エージェントへ返します（サブエージェントが[構造化出力](#structured-output)を使用する場合は自動的にJSONへシリアライズされます）。

```go
var BillingSpecialist = ai.Agent("billing-specialist").
	Instructions("Investigate billing discrepancies, refunds, and invoice history.").
	Tools(LookupInvoice, LookupRefunds)

var FrontDesk = ai.Agent("front-desk").
	Instructions("Help customers with general questions and delegate billing issues.").
	Tools(
		LookupOrder,
		ai.AgentTool(
			"ask_billing",
			"Investigate billing discrepancies, refunds, and invoice history.",
			BillingSpecialist,
		),
	)
```

> [!NOTE]
> サブエージェントは[人間の承認](#tool-approvals)を必要とするツールを使用できません。サブエージェントがそのようなツールを呼び出しても、ツールは実行されず、親エージェントにはサブエージェントの呼び出しが失敗したことが通知されます。承認が必要なツールは、代わりに親エージェントに登録してください。

<a name="dynamic-and-provider-tools"></a>
### 動的ツールとプロバイダツール

<a name="dynamic-tools"></a>
#### 動的ツール

ツールのスキーマが実行時にしか分からない場合（MCPサーバから読み込まれたツールやデータベース定義のWebフックなど）、`ai.Dynamic`で作成して任意のエージェントやプロンプトにアタッチします。

```go
mcpTool := ai.Dynamic("query_crm", "Search CRM contacts.", runtimeSchema,
	func(ctx context.Context, args jsontext.Value) (any, error) {
		return callRemoteMCP(ctx, "query_crm", args)
	},
)

res, err := ai.Prompt("Find open deals for Acme Corp.").
	Tools(mcpTool).
	Run(r)
```

<a name="provider-tools"></a>
#### プロバイダツール

ローカルツールと並べてプロバイダがホストする機能を有効にします。

```go
res, err := ai.Prompt("What changed in Go 1.27?").
	Tools(
		ai.WebSearch(ai.AllowedDomains("go.dev"), ai.MaxUses(3)),
		ai.WebFetch(),
		ai.CodeExecution(),
		ai.FileSearch("vs_docs_123"),
	).
	Run(r)
```

Laravel Cloud Model Gatewayはプロバイダツールを実行しないため、`laravel-cloud`はリクエストを送信する前にそれらを拒否します。

<a name="tool-choice-and-repair"></a>
### ツールの選択と修復

モデルにツールを呼び出させるには、`ai.ToolChoiceRequired`または`ai.ToolChoiceNamed("...")`を`.ToolChoice(...)`に渡します（プロンプトでツールを無効にするには`ai.ToolChoiceNone`を渡します）。

```go
// モデルに少なくとも1つのツールを呼び出すよう要求する
res, err := OrderAgent.Prompt("Check order #42").
	ToolChoice(ai.ToolChoiceRequired).
	Run(r)

// または名前で特定のツールを要求する
res, err = OrderAgent.Prompt("Check order #42").
	ToolChoice(ai.ToolChoiceNamed("lookup_order")).
	Run(r)
```

モデルがスペルミスのあるツール名や不正な引数をハルシネートした場合は、`.RepairToolCall(...)`を登録して失敗を検査し、修正した`*ai.ToolCall`を返します。デフォルトでは、修正されない不明なツール名は`*ai.NoSuchToolError`で実行を失敗させます。`.RepairUnknownTools(true)`を有効にすると、利用可能なツールのリストをツールエラー結果としてモデルへ送り返し、次のステップで再試行できます（これによりデフォルトのステップ予算も1増えます）。

```go
agent := ai.Agent("assistant").
	Tools(LookupOrder).
	RepairUnknownTools(true).
	RepairToolCall(func(ctx context.Context, rc ai.ToolRepairContext) (*ai.ToolCall, error) {
		if rc.Call.Name == "get_order" {
			fixed := rc.Call
			fixed.Name = "lookup_order"
			return &fixed, nil
		}
		return nil, nil
	})
```

<a name="controlling-the-step-loop"></a>
## ステップループの制御

ツールを使用するすべてのエージェントはステップループを実行します。ステップを準備し、モデルを呼び出し、出力を検証するかツールを実行し、モデルが完了するか制限に達するまで繰り返します。Laravelは、軽量なエージェントごとのフック（`PrepareStep`、`OnStart`、`OnStepStart`、`OnStepFinish`、`OnToolStart`、`OnToolFinish`、`StopWhen`）と、合成可能な`ai.Middleware`の両方を提供するため、ループを書き直さずにカスタマイズできます。

<a name="preparing-steps-and-stop-conditions"></a>
### ステップの準備と停止条件

`.PrepareStep(...)`を使用して、各モデル呼び出しの直前でモデルティア、指示、ツール、ツール選択、またはメッセージを調整します。たとえば、ステップ1では安価なモデルでリサーチツールを強制し、最終的な統合では`ai.Smartest`に切り替えることができます。

```go
var Analyst = ai.Agent("analyst").
	Tools(LookupMetrics).
	MaxSteps(8).
	PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
		if step.StepNumber == 1 {
			step.Model = ai.Cheapest
			step.ToolChoice = ai.ToolChoiceRequired
		} else {
			step.Model = ai.Smartest
			step.ToolChoice = ai.ToolChoiceAuto
		}
		return nil
	}).
	StopWhen(ai.TokenBudgetExceeds(50_000))
```

組み込みの停止条件には`ai.StepCountIs(n)`、`ai.HasToolCall(name)`、`ai.TokenBudgetExceeds(tokens)`、`ai.FinishReasonIs(reason)`、`ai.AnyStop(...)`、`ai.AllStop(...)`があります。

`.PrepareStep(...)`と`.StopWhen(...)`を単一のプロンプト呼び出しにアタッチし、後から`res.StoppedBy`を検査してループが終了した理由を確認することもできます。

```go
res, err := Analyst.Prompt("Summarize Q3 churn drivers.").
	PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
		step.MaxOutputTokens = 1024
		return nil
	}).
	StopWhen(ai.AnyStop(
		ai.StepCountIs(6),
		ai.HasToolCall("finish"),
		ai.TokenBudgetExceeds(25_000),
	)).
	Run(r)
if err != nil {
	return err
}

switch res.StoppedBy {
case ai.StoppedNatural:
	// モデルが正常に完了した
case ai.StoppedMaxSteps, ai.StoppedCondition:
	// ステップ制限または停止条件に達した
case ai.StoppedMiddleware:
	// ステップミドルウェアによって停止された
case ai.StoppedAwaitingApproval:
	// ツール承認待ちで一時停止した
}
```

ループが正常に完了したり停止条件に一致したりせずに`.MaxSteps(n)`に達した場合、`Run`は`*ai.TooManyStepsError`を返します。

<a name="pruning-messages"></a>
### メッセージの削減

長いツールループは、トークンコストを膨らませたりコンテキストウィンドウを圧迫したりする大きなツール出力や推論ブロックを蓄積することがあります。`PrepareStep`内で`ai.PruneMessages`を呼び出して、プロバイダへ送信するメモリ内メッセージをコンパクトに保ちつつ、システムメッセージを常に保持し、孤立したツール結果ターンを避けます。これは永続化された[会話](#storing-conversations)からメッセージを削除することはありません。

```go
PrepareStep(func(ctx context.Context, step *ai.PendingStep) error {
	step.Messages = ai.PruneMessages(step.Messages, ai.PruneOptions{
		KeepLastMessages:      20,
		DropToolResultsBefore: 6,
		DropReasoning:         true,
	})
	return nil
})
```

<a name="step-middleware"></a>
### ステップミドルウェア

ログ出力、ガードレール、レート制限、権限チェックを複数のエージェント間で再利用する場合は、`Step`および`Tool`インターセプタ付きの`ai.Middleware`としてパッケージ化し、`.Use(...)`でアタッチします。

```go
var AuditMiddleware = ai.Middleware{
	Step: func(ctx context.Context, step *ai.PendingStep, next ai.NextStep) (ai.StepOutcome, error) {
		outcome, err := next(ctx, step)
		if err != nil {
			return outcome, err
		}
		if outcome.Step.Usage.TotalTokens() > 25_000 {
			outcome.Action = ai.StopStep()
		}
		return outcome, nil
	},
	Tool: func(ctx context.Context, call ai.ToolCall, next ai.NextTool) (ai.ToolResult, error) {
		return next(ctx, call)
	},
}

var SupportAgent = ai.Agent("support").Use(AuditMiddleware)
```

`outcome.Action`で`ai.StopStep()`を返すと、現在のステップの後に`ai.StoppedMiddleware`でループをクリーンに終了します。単一のエージェントに固有のルールには`PrepareStep`と`StopWhen`を使用し、プロバイダやツールの呼び出しをラップしたり、レスポンスをキャッシュしたり、1つのポリシーを複数のエージェントで再利用したりする必要がある場合は`ai.Middleware`を利用してください。

<a name="tool-approvals"></a>
## ツールの承認

一部のツールは、返金の発行、レコードの削除、リリースのデプロイなど、現実世界への影響を伴います。それらのツールを人間の承認対象としてマークすると、Laravelは実行前にエージェントループを一時停止し、人が各呼び出しを承認または拒否した後にのみ再開します。

<a name="requiring-approval"></a>
### 承認の要求

`.NeedsApproval()`を呼び出すと、ツールの実行前に常に人間の確認を要求します。

```go
type DeleteFileInput struct {
	Path string `json:"path"`
}

var DeleteFile = ai.Function("delete_file", "Delete a file from storage.",
	func(ctx context.Context, in DeleteFileInput) (string, error) {
		if err := storage.Delete(ctx, in.Path); err != nil {
			return "", err
		}
		return "Deleted " + in.Path, nil
	},
).NeedsApproval()
```

一律の承認が厳しすぎる場合は、`.NeedsApprovalWhen(fn)`を呼び出してツールの引数から動的に判定します。

```go
type RefundInput struct {
	OrderID string  `json:"order_id"`
	Amount  float64 `json:"amount"`
}

var IssueRefund = ai.Function("issue_refund", "Issue a refund for an order.",
	func(ctx context.Context, in RefundInput) (map[string]any, error) {
		order, err := model.Find[models.Order](ctx, in.OrderID)
		if err != nil {
			return nil, err
		}
		if err := auth.Authorize(ctx, policies.RefundOrder(&order)); err != nil {
			return nil, err
		}

		return processRefund(ctx, in.OrderID, in.Amount)
	},
).NeedsApprovalWhen(func(ctx context.Context, in RefundInput) (bool, error) {
	return in.Amount >= 100, nil
})
```

Laravelは`RepairToolCall`の実行後に承認述語を再評価するため、修復された引数が条件付き承認チェックを回避することはできません。

ツール呼び出しの承認は、ユーザーがそのアクションを実行する権限を持っているかをチェックしないため、ルートハンドラと同様にツール内でアクションを認可してください。この例では、`RefundOrder`ポリシーがユーザーが注文を返金できるかを判断します。ポリシーの記述の詳細については、[認可ガイド](authorization.md#writing-policies)を参照してください。

<a name="inspecting-and-resuming-approvals"></a>
### 承認の検査と再開

1つ以上のツールが承認を要求する場合、`Run`は`res.AwaitingApproval() == true`、`res.StoppedBy == ai.StoppedAwaitingApproval`、`res.PendingApprovals`のリスト、および`APP_KEY`で暗号化・認証された封印済みの`res.ApprovalToken`を持つレスポンスを返すため、クライアントは保留中のツール引数や履歴を改ざんできません。ターンがデータベースの会話（`ForUser`、`Continue`、`Conversation`、`Remember`）に支えられている場合、Laravelは会話行に保留状態を保存し、`Resume(conversationID, decisions, owner)`で再開することを期待します。

```go
res, err := BillingAgent.Prompt("Refund $120 on order #99.").
	ForUser(ai.OwnerFromContext(r)).
	Run(r)
if err != nil {
	return web.Fail(err)
}

if res.AwaitingApproval() {
	for _, approval := range res.PendingApprovals {
		// approval.CallID, approval.ToolName, approval.Arguments
	}
}
```

`ai.Approve(callID)`、`ai.ApproveWith(callID, editedArgs)`、`ai.Deny(callID, reason)`、`ai.AlwaysApprove(callID)`で決定を構築します。

```go
decisions := ai.Approve(callID)
// または実行前に引数を編集する
decisions = ai.ApproveWith(callID, RefundInput{OrderID: "ord_1042", Amount: 50})
// またはモデルが目にするフィードバックを添えて拒否する
decisions = ai.Deny(callID, "Order is past the 30-day refund window.")
// または承認し、再開されたターンでこのツールの今後のプロンプトをスキップする
decisions = ai.AlwaysApprove(callID)
```

Laravelは承認されたツールを実行する前に、`Decisions`セット全体をすべての保留中の呼び出しに対して検証します。呼び出しIDが欠けている、不明である、またはトークンが改ざんされている場合、Laravelはツールを1つも実行せずに`*ai.ApprovalMismatchError`（HTTP `409 Conflict`）を返します。

[ストリーミング](#streaming)中、一時停止はLaravelのデフォルトのSSEストリームでは`tool_approval_request`イベントを、`.Vercel()`ストリームではネイティブのツール承認パーツを、`.AGUI()`ストリームでは割り込みを発行します。

<a name="complete-approval-flow"></a>
### 完全な承認フロー

データベースに支えられた会話では、承認フローは2つのHTTPハンドラにまたがります。まず、`.ForUser(...)`または`.Conversation(...)`で会話を開始します。ツールが承認を要求すると、`res.Response()`は会話IDと保留中のツール呼び出しのリストを返すため、フロントエンドがユーザーにプロンプトできます。

```go
type StartRefundInput struct {
	Message string `json:"message"`
}

func (f *StartRefundInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Message, rule.Required),
	)
}

func StartRefundChat(r *web.Request) *web.Response {
	in, err := r.Validate[StartRefundInput]()
	if err != nil {
		return web.Fail(err)
	}

	res, err := BillingAgent.Prompt(in.Message).
		ForUser(ai.OwnerFromContext(r)).
		Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

次に、一時停止した会話に対してユーザーの決定を受け付ける2番目のルートを追加します。ユーザーが各呼び出しを承認したかを読み取り、`ai.Decisions`を構築して`agent.Resume(conversationID, decisions, owner)`へ渡し、承認されたツールを実行してエージェントループを続行します。

```go
type DecideRefundInput struct {
	Decisions map[string]bool `json:"decisions"`
}

func (f *DecideRefundInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Decisions, rule.Required),
	)
}

func DecideRefund(r *web.Request) *web.Response {
	in, err := r.Validate[DecideRefundInput]()
	if err != nil {
		return web.Fail(err)
	}

	decisions := ai.NewDecisions()
	for callID, approved := range in.Decisions {
		if approved {
			decisions = decisions.Approve(callID)
		} else {
			decisions = decisions.Deny(callID, "The user declined.")
		}
	}

	convID := ai.ConversationID(r.PathValue("conversation"))

	res, err := BillingAgent.Resume(
		convID,
		decisions,
		ai.OwnerFromContext(r),
	).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return res.Response()
}
```

`res.Response()`が`awaiting_approval`を返すとき、フロントエンドは保留中の呼び出しをレンダリングし、各ツール呼び出しIDに対して`true`または`false`を含めてユーザーの選択を決定エンドポイントへPOSTします。

```json
{
	"decisions": {
		"call_abc": true,
		"call_def": false
	}
}
```

会話テーブルを持たないステートレスなフローでは、`approval_token`を`ai.ApprovalToken`フィールドにバインドする（または`ai.ParseApprovalToken(raw)`を呼び出す）か、`agent.ContinueWith(token, decisions).Run(r)`で再開します。

```go
res, err := BillingAgent.ContinueWith(in.ApprovalToken, decisions).Run(r)
```

<a name="combining-approvals-with-workflows"></a>
### 承認とワークフローの組み合わせ

承認の一時停止は、耐久性のある[ワークフロー](workflows.md)内で自然に動作します。最初のエージェント呼び出しをワークフローステップ内で実行し、マネージャの決定を数時間または数日待つ間は`run.WaitFor(...)`でワークフローを中断し、次のステップで`ApprovalToken`からエージェントを再開します。`ai.Decisions`はJSONとしてクリーンにシリアライズされるため、`workflow.Token[ai.Decisions]`を直接通せます。

```go
type ProposeResult struct {
	Text  string           `json:"text"`
	Token ai.ApprovalToken `json:"token"`
}

func RefundSignal(orderID string) workflow.Token[ai.Decisions] {
	return workflow.Token[ai.Decisions]("refund-approval:" + orderID)
}

type RefundWorkflow struct {
	OrderID string `json:"order_id"`
}

func (w RefundWorkflow) Handle(run *workflow.Run) (string, error) {
	proposed, err := run.Step("propose", func(ctx context.Context) (ProposeResult, error) {
		res, err := BillingAgent.Prompt("Review and refund order " + w.OrderID).Run(ctx)
		if err != nil {
			return ProposeResult{}, err
		}
		if res.AwaitingApproval() {
			if err := notifyManager(ctx, w.OrderID, res.PendingApprovals); err != nil {
				return ProposeResult{}, err
			}
		}
		return ProposeResult{Text: res.Text, Token: res.ApprovalToken}, nil
	})
	if err != nil || proposed.Token.IsZero() {
		return proposed.Text, err
	}

	decisions, err := run.WaitFor(RefundSignal(w.OrderID))
	if err != nil {
		return "", err
	}

	return run.Step("complete", func(ctx context.Context) (string, error) {
		res, err := BillingAgent.ContinueWith(proposed.Token, decisions).Run(ctx)
		if err != nil {
			return "", err
		}
		return res.Text, nil
	})
}
```

アプリケーション内でマネージャが返金を承認または拒否したら、`workflow.Resume`でその決定を待機中のワークフローへ届けます。

```go
func ApproveRefund(r *web.Request) *web.Response {
	user := auth.User[models.User](r)
	if user == nil || !user.IsManager {
		return web.Abort(http.StatusForbidden)
	}

	signal := RefundSignal(r.PathValue("order"))
	_, err := workflow.Resume(r, signal, ai.Approve(r.FormValue("call_id")))
	if err != nil {
		return web.Fail(err)
	}

	return web.Back()
}
```

待機トークンは秘密ではなく識別子であるため、承認ルートは[認可](authorization.md)または[署名付きURL](urls.md#signed-urls)で保護してください。`workflow.Resume`が決定を届けると、Laravelはワークフローを起こし、モデルを再び呼び出さずに保存済みの`"propose"`結果を再生し、`"complete"`を実行してエージェントターンを完了します。`issue_refund`はログイン中のユーザーを認可するため、ユーザーのIDをワークフローの構造体に保存し、各ステップ内で`auth.WithUser`でアタッチしてください。

<a name="images"></a>
## 画像

`ai.Image`ヘルパは、`gemini`、`openai`、`xai`、または任意の`OpenAICompatible`プロバイダを通じて画像を生成・編集します。返された`*ai.ImageResponse`の`Bytes()`を呼び出すと、生のエンコード済み画像バイト（`[]byte`、PNGやJPEGなど）とその`MimeType()`が得られ、`Response()`でHTTPハンドラから返したり、`DataURL()`でエンコードしたり、[ディスクへ保存](#storing-images)したりする準備が整います。

```go
// handlers/images.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/web"
)

func Cover(r *web.Request) *web.Response {
	img, err := ai.Image("A watercolor coffee shop at sunrise").Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return img.Response()
}
```

報告されたトークン数（`TotalTokens()`、`ImageInputTokens`、`ImageOutputTokens`）については、`img.Provider`と`img.Model`と併せて`img.Usage`を検査します。

<a name="generating-and-editing-images"></a>
### 画像の生成と編集

画像のアスペクト比は`.Square()`、`.Portrait()`、`.Landscape()`、または`.Size(ai.ImageSize("16:9"))`で制御し、出力品質は`ai.ImageQualityLow`、`ai.ImageQualityMedium`、`ai.ImageQualityHigh`で選択します。画像生成はテキスト呼び出しより時間がかかる場合があるため、`.Timeout(...)`のデフォルトは120秒です。

```go
img, err := ai.Image("A donut sitting on a sunlit kitchen counter").
	Landscape().
	Quality(ai.ImageQualityHigh).
	Timeout(90 * time.Second).
	Run(r)
```

生成した画像をディスクへ書き込まずに`<img>`タグやJSONレスポンスへ直接埋め込むには、`DataURL()`を呼び出してbase64の`data:` URIとしてエンコードします。

```go
img, err := ai.Image("A minimal logo for a weather app").Run(r)
if err != nil {
	return web.Fail(err)
}

dataURL := img.DataURL()
// "data:image/png;base64,..."
```

<a name="editing-images"></a>
#### 画像の編集

既存の画像を編集したり、新しい画像のスタイルを誘導したりするには、`.Attach(...)`または`.Upload(file)`で参照画像を添付します。ストレージ、ローカルパス、URL、生のバイト列、またはリクエストからアップロードされた`*web.Upload`ファイルから、任意の`ai.Attachment`を渡せます。

```go
styled, err := ai.Image("Make this photo look like an oil painting.").
	Upload(in.Photo).
	Landscape().
	Run(r)
```

OpenAIで編集する場合は、`.Mask(...)`で透過マスクを渡し、特定の領域に変更を限定することもできます。

```go
edited, err := ai.Image("Replace the background with a mountain lake.").
	Attach(ai.FromStorage("products/mug.png")).
	Mask(ai.FromStorage("products/mug-mask.png")).
	Provider(ai.Provider("openai")).
	Run(r)
```

<a name="returning-multiple-images"></a>
#### 複数画像の返却

OpenAIとxAIは、`.ProviderOption(...)`を通じて`n`を渡すと、1回のリクエストで複数の画像を返せます。生成されたすべての画像は`res.Images`、`res.Len()`、または`res.First()`で検査します。

```go
res, err := ai.Image("A minimal logo for a weather app").
	Provider(ai.Provider("openai")).
	ProviderOption("openai", "n", 4).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, generated := range res.Images {
	if _, err := generated.Store(r, "logos"); err != nil {
		return web.Fail(err)
	}
}
```

<a name="image-providers-and-failover"></a>
#### プロバイダとフェイルオーバ

任意の呼び出しで`.Provider(...)`と`.Model(...)`でプロバイダやモデルを上書きし、`.Failover(...)`を呼び出してプロバイダが利用できない場合に自動的にフォールバックし、`ai.OpenAI(key)`や`ai.XAI(key)`のような実行時プロバイダターゲットを渡します。

```go
img, err := ai.Image("A minimalist mountain cabin at dusk").
	Failover(ai.Provider("gemini"), ai.Provider("openai")).
	Run(r)

custom, err := ai.Image("A minimalist mountain cabin at dusk").
	Provider(ai.OpenAI(user.OpenAIKey)).
	Model("gpt-image-2.6-flare").
	Run(r)
```

<a name="storing-images"></a>
### 画像の保存

すべての`*ai.ImageResponse`と`ai.GeneratedImage`は、生成した画像を設定済みの[ストレージディスク](filesystem.md)へ書き込む`.Store(ctx, directory, opts...)`と`.StoreAs(ctx, directory, name, opts...)`を提供します。どちらのメソッドもデフォルトディスクへ書き込み、`ai.Disk(name)`を渡すと名前付きディスクへ書き込みます。`name`がファイル拡張子を省略する場合、Laravelは画像のMIMEタイプに対応する拡張子を追加します（`.Extension()`からも取得できます）。

```go
img, err := ai.Image("A vintage travel poster of Lisbon").
	Portrait().
	Run(r)
if err != nil {
	return web.Fail(err)
}

path, err := img.Store(r, "posters")
if err != nil {
	return web.Fail(err)
}

publicPath, err := img.StoreAs(
	r,
	"posters",
	"lisbon.png",
	ai.Disk("public"),
)
```

画像生成には数秒かかる場合があるため、HTTPリクエストをブロックするのではなく、[キューに入ったジョブ](queues.md)からディスパッチすることを検討してください。

<a name="audio"></a>
## 音声

`ai.Audio`ヘルパは、`openai`、`gemini`、`eleven`、または任意の`OpenAICompatible`プロバイダを使用してテキストを発話音声へ変換します。返された`*ai.AudioResponse`は、生のエンコード済み音声ファイルバイト（`res.Bytes`、MP3やWAVなど）と`res.MimeType`を保持し、`Response()`でHTTPハンドラから返したり、`DataURL()`で`<audio>`タグへ埋め込んだり、[ディスクへ保存](#storing-audio)したりする準備が整います。

```go
// handlers/audio.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/web"
)

func DigestAudio(r *web.Request) *web.Response {
	audio, err := ai.Audio("Welcome to your weekly digest.").Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return audio.Response()
}
```

報告されたトークン数については、`audio.Provider`と`audio.Model`と併せて`audio.Usage`を検査します。

<a name="generating-speech"></a>
### 音声の生成

`.Female()`または`.Male()`でデフォルトの音声を選択するか、プロバイダ固有の音声名やElevenLabsの音声IDを`.Voice(...)`に渡します。`.Instructions(...)`でペース、トーン、アクセントを誘導することもできます。

```go
audio, err := ai.Audio("All hands on deck, the release is live!").
	Female().
	Instructions("Speak with warm enthusiasm.").
	Run(r)

custom, err := ai.Audio("Your shipment arrives tomorrow morning.").
	Voice("nova").
	Provider(ai.Provider("openai")).
	Run(r)
```

`.Provider(...)`でプロバイダを切り替え、`.Failover(...)`を呼び出して自動フェイルオーバを行い、ElevenLabsの`output_format`や`voice_settings`のようなプロバイダ固有のオプションを`.ProviderOption(...)`を通じて渡します。

```go
audio, err := ai.Audio("Breaking news from the studio.").
	Female().
	Provider(ai.Provider("eleven")).
	ProviderOption("eleven", "output_format", "mp3_44100_128").
	ProviderOption("eleven", "voice_settings", map[string]any{"stability": 0.6}).
	Run(r)
```

OpenAIとElevenLabsはデフォルトでMP3音声（`audio/mpeg`）を返します。Geminiは生のPCM音声を返し、Laravelはそれを自動的に標準のWAVファイル（`audio/wav`）へラップするため、ブラウザやプレーヤーで直接再生できます。

<a name="storing-audio"></a>
### 音声の保存

生成した音声は、`.Store(ctx, directory, opts...)`または`.StoreAs(ctx, directory, name, opts...)`でアプリケーションの[ストレージディスク](filesystem.md)に保存します。`ai.Disk(...)`を渡すと、`public`や`s3`のような名前付きディスクへ書き込みます。`name`がファイル拡張子を省略する場合、Laravelは音声のMIMEタイプを使って拡張子を選びます。拡張子は`audio.Extension()`で確認できます。

```go
audio, err := ai.Audio("Thanks for subscribing.").Female().Run(r)
if err != nil {
	return web.Fail(err)
}

path, err := audio.Store(r, "announcements")
if err != nil {
	return web.Fail(err)
}

publicPath, err := audio.StoreAs(
	r,
	"announcements",
	"welcome.mp3",
	ai.Disk("public"),
)
```

<a name="transcriptions"></a>
## 文字起こし

`ai.Transcribe`ヘルパは、`openai`、`gemini`、`eleven`、または任意の`OpenAICompatible`プロバイダを使用して、発話音声をテキストへ変換します。たとえば、ポッドキャストや会議のハンドラは、アップロードされた録音を受け取り、`ai.TranscribeUpload`で直接文字起こしできます。

```go
// handlers/voice_notes.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"
)

type VoiceNoteInput struct {
	Recording *web.Upload `json:"recording"`
}

func (f *VoiceNoteInput) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Recording, rule.Required),
	)
}

func TranscribeVoiceNote(r *web.Request) *web.Response {
	in, err := r.Validate[VoiceNoteInput]()
	if err != nil {
		return web.Fail(err)
	}

	transcript, err := ai.TranscribeUpload(in.Recording).Run(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(map[string]string{
		"text": transcript.Text,
	})
}
```

報告されたトークン数とオプションの音声長（`transcript.Usage.AudioSeconds`）については、`transcript.Provider`と`transcript.Model`と併せて`transcript.Usage`を検査します。

<a name="transcribing-audio"></a>
### 音声の文字起こし

ストレージのファイル、ローカルパス、生のバイト列、リモートURLなど、任意の`ai.Attachment`を`ai.Transcribe`に渡します。話されている言語が事前に分かっている場合は、精度を高めるために`.Language(...)`でISO-639-1言語コードをチェーンします。

```go
transcript, err := ai.Transcribe(ai.FromStorage("recordings/call.mp3")).
	Language("en").
	Timeout(60 * time.Second).
	Run(r)
```

`.Provider(...)`と`.Model(...)`でプロバイダやモデルを上書きするか、`.Failover(...)`を呼び出してプロバイダが利用できないときに自動的にフォールバックします。

<a name="speaker-diarization"></a>
### 話者分離

音声録音に複数の声が含まれる場合は、`.Diarize()`をチェーンすると、各フレーズを誰が話したかを示すタイムスタンプ付きセグメントが得られます。`transcript.Segments`を反復して各`ai.TranscriptionSegment`を読み取ります。

```go
transcript, err := ai.Transcribe(ai.FromStorage("meetings/standup.mp3")).
	Diarize().
	Provider(ai.Provider("gemini")).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, segment := range transcript.Segments {
	fmt.Printf(
		"[%.1fs - %.1fs] %s: %s\n",
		segment.StartSeconds,
		segment.EndSeconds,
		segment.Speaker,
		segment.Text,
	)
}
```

Gemini（`gemini-3.5-transcribe`）とElevenLabs（`scribe_v2`）は、デフォルトモデルで話者分離をサポートします。OpenAIでは、明示的な`.Model(...)`なしで`.Diarize()`を呼び出すと、OpenAIのデフォルトの`gpt-transcribe`モデルが話者分離をサポートしないため、自動的に`gpt-4o-transcribe-diarize`が選択されます。話者識別子（`segment.Speaker`）は各プロバイダの形式に従います（`"A"`、`"spk:0"`、`"speaker_0"`など）。

```go
transcript, err := ai.TranscribeUpload(recording).
	Diarize().
	Provider(ai.Provider("openai")).
	Model("gpt-4o-transcribe-diarize").
	Run(r)
```

<a name="embeddings"></a>
## 埋め込み

ベクトル埋め込みは、テキスト、画像、音声、ドキュメントを、意味を捉える密な数値配列へ変換し、セマンティック検索、レコメンデーション、検索拡張生成（RAG）を支えます。単一の入力でも数千のチャンクでも埋め込みを生成でき、自動的にキャッシュし、PostgreSQLやMariaDBのベクトルカラムへ保存し、クエリやエージェントから直接検索できます。

<a name="generating-embeddings"></a>
### 埋め込みの生成

単一のベクトルが必要な場合は、`ai.Embed`を呼び出してリクエストコンテキストに対して実行します。返された`*ai.EmbeddingResponse`は`Embedding`（`db.Vector`の別名）、`Usage`、`Provider`、`Model`、`Cached`を保持するため、`res.Embedding`を[ベクトルカラム](#querying-embeddings)へ直接保存できます。

```go
// handlers/documents.go
package handlers

import (
	"go.laravel.com/ai"
	"go.laravel.com/db"
	"go.laravel.com/web"
)

func StoreDocument(r *web.Request) *web.Response {
	res, err := ai.Embed("Napa Valley has great wine.").
		Dimensions(1536).
		ForDocument().
		Cache().
		Run(r)
	if err != nil {
		return web.Fail(err)
	}

	err = db.Table("documents").Insert(r, db.Values{
		"title":     "Napa Valley Guide",
		"content":   "Napa Valley has great wine.",
		"published": true,
		"embedding": res.Embedding,
	})
	if err != nil {
		return web.Fail(err)
	}

	return web.Created(nil)
}
```

<a name="embedding-multiple-inputs"></a>
#### 複数入力の埋め込み

複数の段落やドキュメントを一度にインデックス化する場合は、文字列を`ai.Embeddings`へ渡します。Laravelはそれらをまとめて送信し、`Embeddings`スライスが入力順に一致する`*ai.EmbeddingsResponse`を返します（`CacheHits`はキャッシュから提供された入力の数を報告します）。

```go
res, err := ai.Embeddings(
	"Napa Valley has great wine.",
	"Laravel is a Go web framework.",
).
	Dimensions(1536).
	Provider(ai.Provider("openai")).
	Model("text-embedding-3-small").
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, embedding := range res.Embeddings {
	// 各ベクトルをそのドキュメントと共に保存する
	_ = embedding
}
```

<a name="document-and-query-hints"></a>
#### ドキュメントとクエリのヒント

検索用に記事をインデックス化するときは、記事に`ForDocument()`を、検索語に`ForQuery()`を呼び出します。GeminiやAmazon Novaのようなモデルは、このヒントを使ってインデックス対象のコンテンツと検索クエリを区別します。

```go
docEmbedding, err := ai.Embed("Napa Valley has great wine.").
	ForDocument().
	Run(r)

queryEmbedding, err := ai.Embed("best wineries in Napa").
	ForQuery().
	Run(r)
```

記事を検索するのではなくトピックでグループ化する場合は、`Purpose`で埋め込みの使用方法をGeminiに伝えます。

```go
articles, err := ai.Embeddings("Growing wine grapes", "Choosing a vineyard").
	Provider(ai.Provider("gemini")).
	Purpose(ai.PurposeClustering).
	Run(r)
```

<a name="per-request-embedding-options"></a>
#### リクエストごとのプロバイダとオプション

顧客が独自のAPIキーを提供する場合は、単一のリクエストに対してプロバイダを設定します。タイムアウト、HTTPヘッダ、プロバイダオプションも設定できます。

```go
res, err := ai.Embed("Summarize quarterly revenue trends.").
	Provider(ai.OpenAI(tenant.OpenAIKey)).
	Timeout(30 * time.Second).
	Header("X-Tenant-Id", "acme").
	ProviderOption("openai", "user", "user-42").
	Run(r)
```

<a name="openai-compatible-embedding-endpoints"></a>
#### OpenAI互換エンドポイント

LM Studio、vLLM、Mistral、OpenRouterのようなOpenAI互換エンドポイントでは、`.Model(...)`と共に`ai.OpenAICompatible(...)`を渡します（または`config.AIOpenAICompatible`で`config.AI.Ollama`を設定します）。`EmbeddingDimensions`を未設定のままにし、`.Dimensions(...)`も省略すると、Laravelは`dimensions`パラメータを省略するため、エンドポイントはモデル固有の次元を使用します。

```go
res, err := ai.Embed("Index this product description.").
	Provider(ai.OpenAICompatible("http://localhost:1234/v1", "")).
	Model("text-embedding-qwen3-embedding-0.6b").
	Dimensions(1024).
	Run(r)
```

> [!NOTE]
> Anthropicは埋め込みエンドポイントを提供していないため、`AI_PROVIDER`が`anthropic`であっても`AI_EMBEDDINGS_PROVIDER`は`laravel-cloud`がデフォルトです。`.env`で`AI_EMBEDDINGS_PROVIDER`を`laravel-cloud`、`openai`、`gemini`、`ollama`、または埋め込み対応の別のプロバイダに設定してください。埋め込みは`ai.Failover(...)`も拒否します。異なる埋め込みモデルのベクトルは互換性のないベクトル空間に存在するためです。

<a name="multimodal-embeddings"></a>
### マルチモーダル埋め込み

マルチモーダル埋め込みを使うと、キャプションや文字起こしのないファイルでも、プレーンテキストを使って写真、音声、動画を検索できます。Laravel Cloud（デフォルトでは`amazon/nova-2-multimodal-embeddings`を使用）とGemini（`gemini-embedding-2`）の両方がマルチモーダル埋め込みをサポートします。

たとえば、ストレージから写真を`ai.EmbedAttachment`（またはHTTPアップロードを`ai.EmbedUpload`）で埋め込み、そのベクトルをデータベースへ保存し、後でプレーンテキストで写真を検索します。

```go
// 写真を埋め込んで保存する
res, err := ai.EmbedAttachment(ai.FromStorage("vineyard.jpg")).
	ForDocument().
	Run(r)
if err != nil {
	return web.Fail(err)
}

err = db.Table("photos").Insert(r, db.Values{
	"path":      "vineyard.jpg",
	"embedding": res.Embedding,
})
if err != nil {
	return web.Fail(err)
}

// 後で、プレーンテキストを使って一致する写真を検索する
photos, err := db.Table("photos").
	WhereVectorSimilarTo("embedding", "Grapevines at sunset", 0.5).
	Limit(10).
	Get[Photo](r)
```

`.Input(...)`を添付ファイルごとにチェーンすることで、テキストとメディアファイルを1つのバッチに混在させられます。Laravelは指定した順序で各項目のベクトルを別々に返します。

```go
batch, err := ai.Embeddings("A vineyard at sunset.").
	Input(ai.FromStorage("vineyard.jpg")).
	Input(ai.FromPath("resources/interview.wav")).
	Input(ai.FromPath("resources/tour.mp4")).
	Provider(ai.Provider("laravel-cloud")).
	Run(r)
if err != nil {
	return web.Fail(err)
}

for _, embedding := range batch.Embeddings {
	// 各ベクトルをその項目と共に保存する
	_ = embedding
}
```

Geminiの`gemini-embedding-2`モデルはPDFもサポートし、`ai.MultimodalEmbedding`で写真とそのキャプションを1つのベクトルに結合できます。

```go
joint, err := ai.EmbedInput(ai.MultimodalEmbedding(
	"A vineyard at sunset.",
	ai.FromStorage("vineyard.jpg"),
)).
	Provider(ai.Provider("gemini")).
	Run(r)
```

ローカルファイルと保存済みファイルはリクエストの実行時に読み込まれ、[埋め込みキャッシュ](#caching-embeddings)が有効な場合はその内容がキャッシュキーへハッシュされます。

> [!NOTE]
> Laravel Cloudでは、リモートURLではなくバイト列、ローカルパス、またはストレージディスクから添付ファイルを渡し、音声・動画クリップは30秒以下に保ち、バッチのエンコード済みファイルが10 MiBを超える場合は[より小さなバッチ](#batching-and-streaming)を使用してください。

<a name="querying-embeddings"></a>
### 埋め込みのクエリ

埋め込みは、PostgreSQLまたはMariaDB 11.7以降の[ベクトルカラム](schema.md#vector-columns)に保存できます。PostgreSQLを使用している場合は、サーバに`pgvector`をインストールし、テーブルを作成する前に[マイグレーション](migrations.md)で拡張機能を有効にしてください。MariaDBは拡張機能なしでベクトルをサポートします。

カラムの次元はモデルが返すベクトルと一致する必要があります。たとえば、OpenAIの`text-embedding-3-small`はデフォルトで1,536次元を返します。

```go
// database/migrations/20260401_create_documents.go
package migrations

import (
	"context"

	"go.laravel.com/db/schema"
)

func createDocumentsTable(ctx context.Context) error {
	if err := schema.EnsureVectorExtension(ctx); err != nil {
		return err
	}

	return schema.Create(ctx, "documents", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Text("content")
		table.Boolean("published").Default(false)
		table.Vector("embedding", 1536).Index()
		table.Timestamps()
	})
}
```

> [!NOTE]
> PostgreSQLの`pgvector` HNSWインデックス（`.Index()`で作成）は最大2,000次元をサポートします。Gemini（`gemini-embedding-2`）とLaravel Cloud（`amazon/nova-2-multimodal-embeddings`）はデフォルトで3,072次元であり、Laravel Cloudは`256`、`384`、`1024`、`3072`次元を受け付けます。PostgreSQLで`.Index()`によるインデックス化を行う場合は、`LARAVEL_CLOUD_EMBEDDING_DIMENSIONS=1024`（`table.Vector("embedding", 1024).Index()`と併用）または`GEMINI_EMBEDDING_DIMENSIONS=1536`（`table.Vector("embedding", 1536).Index()`と併用）を設定して、書き込みとベクトル類似クエリの両方が一致する次元を使用するようにしてください。

構造体でカラムを`ai.Embedding`（または`db.Vector`）として宣言します。

```go
type Document struct {
	ID        int64        `db:"id" json:"id"`
	Title     string       `db:"title" json:"title"`
	Content   string       `db:"content" json:"content"`
	Published bool         `db:"published" json:"published"`
	Embedding ai.Embedding `db:"embedding" json:"embedding"`
}
```

行を挿入または更新するときは、プレーンテキストを`db.Embed`でラップすると、Laravelが自動的に埋め込みます（スライスを挿入する場合は行をまたいでバッチ処理されます）。

```go
err := db.Table("documents").Insert(r, db.Values{
	"title":     "Napa Valley Guide",
	"content":   "Napa Valley has great wine.",
	"published": true,
	"embedding": db.Embed("Napa Valley has great wine."),
})
```

プレーンの検索フレーズを[クエリビルダ](queries.md#vector-similarity)または`model.Query`の`WhereVectorSimilarTo`へ直接渡すと、クエリヒント付きでフレーズを埋め込み・キャッシュし、コサイン類似度で行をフィルタします。

```go
documents, err := db.Table("documents").
	WhereEq("published", true).
	WhereVectorSimilarTo("embedding", "best wineries in Napa Valley", 0.4).
	Limit(10).
	Get[Document](r)
```

最小しきい値なしで近さによってすべての行を並べるには、フレーズを`OrderByVectorDistance`へ直接渡します。

```go
documents, err := db.Table("documents").
	OrderByVectorDistance("embedding", "best wineries in Napa Valley").
	Limit(10).
	Get[Document](r)
```

すでにベクトル（`ai.Embedding`、`db.Vector`、または`[]float32`）を保持している場合は、それを`Insert`、`WhereVectorSimilarTo`、または`OrderByVectorDistance`へ直接渡します。

<a name="similarity-search-tool"></a>
### 類似検索ツール

エージェントにデータベーステーブルを類似度で検索させることはよくある要件であるため、Laravelには組み込みの`ai.SimilaritySearch[T]`ツール（デフォルト名は`"similarity_search"`）が含まれており、カスタムのクエリツールを自分で書く必要はありません。テーブル名とベクトルカラムを`ai.SimilaritySearch[Document]("documents", "embedding")`へ渡すと、ツールはJSONからベクトルカラムを取り除いた一致レコードをエージェントへ返します。

`.Query(...)`を使用してエージェントが読み取れるレコードを制限し（公開済みの記事に結果を限定するなど）、必要に応じて`.Name(...)`、`.Provider(...)`、`.Model(...)`、`.Dimensions(...)`を上書きします。

```go
// agents/docs.go
package agents

import (
	"go.laravel.com/ai"
	"go.laravel.com/db"
)

var DocsAgent = ai.Agent("docs").
	Model(ai.Balanced).
	Instructions("Answer questions using the documentation search tool.").
	Tools(
		ai.SimilaritySearch[Document]("documents", "embedding").
			MinSimilarity(0.5).
			Limit(10).
			Query(func(q *db.Query) *db.Query {
				return q.WhereEq("published", true)
			}).
			Description("Search published documentation articles."),
	)
```

エージェントが受け取るフィールドを選択したり、クエリフローをカスタマイズしたりする場合は、`ai.SimilaritySearchUsing`へコールバックを渡します。

```go
search := ai.SimilaritySearchUsing(
	"search_docs",
	"Find published articles to recommend.",
	func(ctx context.Context, query string) ([]string, error) {
		return db.Table("documents").
			WhereEq("published", true).
			WhereVectorSimilarTo("embedding", query, 0.5).
			Limit(5).
			Pluck[string](ctx, "title")
	},
)

reply, err := ai.Prompt("Which articles cover Redis configuration?").
	Instructions("Answer questions about our docs.").
	Tools(search).
	Run(r)
```

<a name="caching-embeddings"></a>
### 埋め込みのキャッシュ

同一のクエリや変更のない段落を繰り返し埋め込むと、レイテンシとAPI費用が無駄になります。`.env`の環境変数でグローバルな埋め込みキャッシュを有効にします。

```env
AI_EMBEDDINGS_CACHE=true
AI_EMBEDDINGS_CACHE_STORE=redis
AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true
```

キャッシュが有効な場合、埋め込みはデフォルトで30日間保存され、キーはプロバイダ、モデル、次元、目的、プロバイダオプション、入力内容から導出されます（リクエストごとのHTTPヘッダは除外されます）。`AI_EMBEDDINGS_CACHE_INDIVIDUALLY=true`（デフォルト）の場合、バッチ内の各入力は独自のキーでキャッシュされます。バッチにすでに埋め込んだ入力が含まれていれば、Laravelはそれらのヒットをキャッシュから1回のラウンドトリップで読み込み、キャッシュミスのみをプロバイダへ要求し、最終的なベクトルを元の順序へ縫い合わせます。

単一の呼び出しでキャッシュを有効にしたり、カスタムのTTLやキャッシュストアを選んだり、グローバルキャッシュが有効なときにオプトアウトしたりすることもできます。

```go
// デフォルトの30日TTLでキャッシュする
cached, err := ai.Embeddings("Napa Valley has great wine.").
	Cache().
	Run(r)

// 特定のキャッシュストアでカスタム期間キャッシュする
query, err := ai.Embed("best wineries in Napa Valley").
	CacheFor(time.Hour).
	CacheStore("redis").
	Run(r)

// グローバルキャッシュが有効なときにキャッシュをバイパスする
fresh, err := ai.Embed("live breaking update").
	WithoutCache().
	Run(r)
```

<a name="batching-and-streaming"></a>
### バッチ処理とストリーミング

[キューに入ったジョブ](queues.md)やコンソールコマンドでテーブルを埋め戻すなど、一度に数百または数千の埋め込みを生成する場合、Laravelは各プロバイダのリクエストあたりの上限（Laravel Cloudで96入力、Geminiで100、OpenAIで2,048）に収まるように大きなバッチを自動的に分割します。`Batch`と`Concurrency`をチェーンすると、返されるベクトルを元の順序に保ちながら、より小さなチャンクを並列に送信できます。

```go
res, err := ai.Embeddings(documentChunks...).
	Batch(256).
	Concurrency(4).
	Run(ctx)
```

Laravelはデフォルトで、単一のバッチ内の同一入力を重複排除し、各ユニークな入力を1回だけ埋め込んで、そのベクトルを一致するすべての位置へ展開します。すべての要素をそのまま送信したい場合は、`.Deduplicate(false)`を渡します。

大きなデータセットをインデックス化する場合は、`Stream(ctx)`を呼び出して、すべてのチャンクの完了を待たずに各バッチが完了次第永続化します。並行バッチは順不同で完了する可能性があるため、各`ai.EmbeddingBatch`には最初の入力の`Offset`が含まれており、各ベクトルを元のレコードへ対応付けられます。

```go
docs, err := db.Table("documents").Get[Document](ctx)
if err != nil {
	return err
}

contents := make([]string, len(docs))
for i, doc := range docs {
	contents[i] = doc.Content
}

for chunk, err := range ai.Embeddings(contents...).Batch(256).Concurrency(4).Stream(ctx) {
	if err != nil {
		return err
	}

	for i, embedding := range chunk.Embeddings {
		doc := docs[chunk.Offset+i]

		_, err := db.Table("documents").
			WhereEq("id", doc.ID).
			Update(ctx, db.Values{"embedding": embedding})
		if err != nil {
			return err
		}
	}
}
```

`ai.Embedding`、`ai.EmbeddingResponse`、`ai.EmbeddingsResponse`はJSONへクリーンにシリアライズされるため、耐久性のある[ワークフロー](workflows.md)のステップから埋め込みを直接返し、リトライ時に完了済みの埋め込み作業が再課金されないようにすることもできます。

<a name="classification"></a>
## 分類

アプリケーションが高速なルーティング、スパムフィルタリング、モデレーション、トリアージの判断を必要とする場合、チャットモデルへプロンプトして散文を解析するのはレイテンシと脆弱性を増やします。分類モデルはテキスト、構造化JSON、画像を型付きの質問に対して評価し、キャリブレーションされた確率を直接返します。

Laravelは分類呼び出しをデフォルトで`laravel-cloud`（`cloudflare/clef-2`）経由へルーティングし、TypeSafe（`jev-1.14.0`）とGoogle Gemini（`gemini-decision-2`）もサポートします。

<a name="yes-no-decisions"></a>
### はい / いいえの判定

テキスト、ファイルアップロード、添付ファイルについてはい/いいえの質問をするには、`.Decide(...)`を付けて`ai.Classify`を呼び出します。`.Run(ctx)`を呼び出すと`*ai.ClassificationResponse[ai.BooleanAnswer]`が返り、その`Result`から`Probability`、`Confidence`、`IsTrue()`、`IsFalse()`、`IsTrueAbove(threshold)`、`IsFalseAbove(threshold)`、`IsConfident(threshold)`が得られます。

```go
spam, err := ai.Classify(comment.Body).
	Decide("Is this comment spam?").
	Run(r)
if err != nil {
	return web.Fail(err)
}

if spam.Result.IsTrueAbove(0.85) {
	// コメントをモデレーションのため保留する
}
```

`bool`だけを戻り値として必要な場合は、`.Bool(ctx)`（オプションの`.Threshold(...)`と`.IfTrue(...)` / `.IfFalse(...)`条件付き）を呼び出すか、デフォルトの`0.5`しきい値には`ai.Decide`ショートハンドを使用します。

```go
isSpam, err := ai.Classify(comment.Body).
	Decide("Is this comment spam?").
	Threshold(0.85).
	Bool(r)

isUrgent, err := ai.Decide(r, "Is this message urgent?", ticket.Body)
```

<a name="choosing-an-option"></a>
### 選択肢の選択

入力を複数のカテゴリのいずれかへ分類するには、`ai.Classify`で`.Choose(...)`を呼び出します。実行すると`*ai.ClassificationResponse[ai.ChoiceAnswer]`が返り、その`Result`は勝った`Choice`、その`Probability`、`Confidence`、`IsConfident(threshold)`、`ProbabilityOf(key)`を公開します。

```go
team, err := ai.Classify(ticket.Body).
	Choose("Which team should handle this?", "billing", "shipping", "technical").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// team.Result.Choice                  -> "shipping"
// team.Result.Probability             -> 0.94
// prob, ok := team.Result.ProbabilityOf("billing")
```

ドメイン構造体のスライスへ分類し、勝った項目を直接受け取るには、`ai.ChooseFrom`を呼び出します。

```go
department, matched, err := ai.ChooseFrom(
	departments,
	"Which department should handle this?",
	ticket.Body,
	func(d Department) string { return d.Name },
).
	Describe(func(d Department) string { return d.Description }).
	Threshold(0.8).
	Run(r)
if err != nil {
	return web.Fail(err)
}

if matched {
	// チケットを部門に割り当てる
}
```

`.Threshold(...)`が設定され、勝った選択肢の確率がしきい値を下回る場合、`matched`は`false`になります。

<a name="rating-on-a-scale"></a>
### スケールでの評価

入力を順序付きのスケールで採点するには、ラベル付きのレベルを`.Rate(...)`へ渡すか、`5`のような数を`.RateScale(...)`へ渡します（`"1"`から`"5"`までの番号付きレベルを作成します）。返された`ai.ScoreAnswer`は、`Score`（順序付きレベルに沿った確率加重位置）、`Normalized()`（`0.0..1.0`にスケーリング）、`TopLevel()`、`TopLabel()`、`MeetsNormalized(threshold)`を公開します。

```go
clarity, err := ai.Classify(draft.Body).
	Rate("How clear are the instructions?", "Unclear", "Adequate", "Crystal clear").
	Run(r)
if err != nil {
	return web.Fail(err)
}

// clarity.Result.Score        -> 1.24 (probability-weighted position across levels 0..2)
// clarity.Result.TopLevel()   -> 1, true
// clarity.Result.TopLabel()   -> "Adequate", true
// clarity.Result.Normalized() -> 0.62

if !clarity.Result.MeetsNormalized(0.7) {
	// 下書きに編集フラグを付ける
}
```

<a name="asking-multiple-questions"></a>
### 複数の質問

同じ入力に対して複数の基準を1回のリクエストで評価したい場合は、`ai.Classify`に`.Boolean`、`.Choice`、`.Score`の質問をチェーンします。すべての質問はまとめて評価され、`*ai.ClassificationResponse[ai.ClassificationAnswers]`として返されます。ここで`.Boolean(key)`、`.Choice(key)`、`.Score(key)`は同じ`BooleanAnswer`、`ChoiceAnswer`、`ScoreAnswer`型を返します。

```go
res, err := ai.Classify(ticket.Body).
	Boolean("is_urgent", "Does this message convey urgency?").
	Choice(
		"department",
		"Which team should handle this?",
		ai.Option("billing", "Payments, invoicing, and refunds"),
		ai.Option("shipping", "Damaged, missing, or delayed deliveries"),
		ai.Option("technical", "Bugs, outages, and API errors"),
	).
	Score(
		"frustration",
		"How frustrated is the customer?",
		"Calm, stating facts",
		"Frustrated but civil",
		"Very angry",
	).
	Run(r)
if err != nil {
	return web.Fail(err)
}

urgent, err := res.Boolean("is_urgent")
if err == nil && urgent.IsTrueAbove(0.8) {
	// 即座にエスカレーションする
}

department, err := res.Choice("department")
frustration, err := res.Score("frustration")
```

選択肢に説明が不要な場合は`.ChoiceKeys(...)`を使用し、`.ScoreScale(key, question, 5)`で番号付きレベル（`"1"`から`"5"`）を作成します。

```go
res, err := ai.Classify(draft.Body).
	ChoiceKeys("format", "What kind of article is this?", "tutorial", "announcement", "opinion").
	ScoreScale("actionability", "How actionable are the steps?", 5).
	Run(r)
```

質問をデータベースや設定から動的に構築する場合は、`ai.BooleanQuestion`、`ai.ChoiceQuestion`、`ai.ScoreQuestion`で構築した`ai.Question`値を`.Questions(...)`へ渡します。

<a name="typed-classification-structs"></a>
### 型付き分類構造体

同じドメインオブジェクトをハンドラやジョブをまたいで分類する場合、文字列キーを手で参照するとタイプミスの余地が生まれます。`ask:"..."`と`ai:"..."`タグを持つ構造体を定義し、`ai.ClassifyAs[T]`を呼び出します。

```go
type TicketTriage struct {
	IsUrgent    bool            `json:"is_urgent" ask:"Does this message convey urgency?" ai:"threshold=0.8"`
	Department  ai.ChoiceAnswer `json:"department" ask:"Which team should handle this ticket?" ai:"options=billing|shipping|technical_support"`
	Frustration ai.ScoreAnswer  `json:"frustration" ask:"How frustrated is the customer?" ai:"levels=Calm|Frustrated|Very angry"`
}

triage, err := ai.ClassifyAs[TicketTriage](ticket.Body).Run(r)
if err != nil {
	return web.Fail(err)
}

switch triage.Result.Department.Choice {
case "shipping":
	if triage.Result.IsUrgent {
		// フルフィルメントチームを呼び出す
	}
case "billing":
	// 請求部門へルーティングする
default:
	// 標準キューへ追加する
}
```

構造体のフィールドは、`bool`または`ai.BooleanAnswer`（オプションの`threshold=0.8`付き）、`string`または`ai.ChoiceAnswer`（`options=a|b|c`付き）、`float64`または`ai.ScoreAnswer`（`levels=Low|Medium|High`または`scale=5`付き）をサポートします。

<a name="multimodal-and-structured-inputs"></a>
### マルチモーダル入力と構造化入力

分類モデルは、プレーンテキストと並べて、構造化JSONレコードやメディア添付ファイルを評価できます。構造化レコードには`ai.ClassifyJSON(value)`を呼び出すか、`ai.Classify`に`.Context(value)`と`.Attach(...)`をチェーンします（またはファイルアップロードから`ai.ClassifyUpload`で直接始めます）。

```go
review, err := ai.Classify(listing.Description).
	Context(map[string]any{
		"price":           listing.Price,
		"seller_verified": seller.Verified,
	}).
	Attach(ai.FromStorage(listing.PhotoPath)).
	Boolean("matches_photo", "Does the photo match the item description?").
	Boolean("policy_violation", "Does the listing violate marketplace rules?").
	Run(r)
```

Cloudflare Clef 2とTypeSafe Jevは、1リクエストあたり最大32個の画像添付ファイルを受け付けます。Clef 2はPNG、JPEG、WebP画像を受け付け、それらと並べてテキストまたは構造化データが必要です。Google Geminiの判定モデルは画像、音声、動画、PDFの添付ファイルを受け付けます。

<a name="classification-providers-and-failover"></a>
### 分類プロバイダとフェイルオーバ

任意の分類呼び出しで`.Provider(...)`と`.Model(...)`でプロバイダやモデルを上書きするか、`.Failover(...)`を呼び出してプロバイダがレート制限中または利用できないときに自動的にフォールバックします。

```go
res, err := ai.Classify(ticket.Body).
	Decide("Is this an active outage?").
	Failover(ai.Provider("laravel-cloud"), ai.Provider("gemini")).
	Timeout(5 * time.Second).
	Run(r)

direct, err := ai.Classify(ticket.Body).
	Decide("Is this an active outage?").
	Provider(ai.TypeSafe(user.TypeSafeKey)).
	Run(r)
```

<a name="events-and-tracing"></a>
## イベントとトレース

LaravelはすべてのAI呼び出しにわたって型付きの[イベント](events.md)をディスパッチするため、エージェント定義を煩雑にせずに、使用量のログ出力、顧客への請求、プロバイダのフェイルオーバ時のアラートを行えます。

- `ai.Prompting`、`ai.Prompted`、`ai.PromptFailed`は各エージェントまたはプロンプトの実行の前後に発火し、`Agent`、`Provider`、`Model`、`Usage`、`Steps`、停止理由または`Err`、`Duration`を伴います。
- `ai.StepStarting`と`ai.StepFinished`はすべてのモデルステップの前後に発火します。
- `ai.ToolCalling`、`ai.ToolCalled`、`ai.ToolFailed`はすべてのローカルツール実行の前後に発火し、`Tool`、`CallID`、`Duration`（失敗時はさらに`Err`）を伴います。
- `ai.ProviderFailed`は、プロバイダの試行がエラーになったときは常に発火し、バックアッププロバイダへフェイルオーバする前も含みます。
- `ai.ApprovalRequested`は、ターンが人間によるツール承認待ちで一時停止したときに発火します。
- `ai.GeneratingImage`、`ai.ImageGenerated`、`ai.ImageFailed`は画像生成の前後に発火し、`Provider`、`Model`、`ImageCount`、`Usage`（`ImageUsage`）を伴います。
- `ai.GeneratingAudio`、`ai.AudioGenerated`、`ai.AudioFailed`は音声生成の前後に発火し、`Provider`、`Model`、`MimeType`、`ByteLen`、`Usage`を伴います。
- `ai.GeneratingTranscription`、`ai.TranscriptionGenerated`、`ai.TranscriptionFailed`は文字起こしの前後に発火し、`Provider`、`Model`、`SegmentCount`、`Usage`（`TranscriptionUsage`）を伴います。
- `ai.GeneratingEmbeddings`、`ai.EmbeddingsGenerated`、`ai.EmbeddingsFailed`は埋め込み生成の前後に発火し、`InputCount`、`Dimensions`、`Usage`、`CacheHits`、`CacheMisses`を伴います。
- `ai.Classifying`、`ai.Classified`、`ai.ClassificationFailed`は分類の前後に発火し、`Provider`、`Model`、`QuestionCount`、`Usage`を伴います。

OpenTelemetryの[トレース](tracing.md)が有効な場合、Laravelは`gen_ai.*`属性でタグ付けされた`ai.agent.run`、`ai.step`、`ai.tool.execute`、`laravel.ai.image`、`laravel.ai.audio`、`laravel.ai.transcribe`、`ai.embed`、`laravel.ai.classify`スパンを作成しつつ、プロンプトの内容や生のエラーボディをスパン属性から除外します。

<a name="testing"></a>
## テスト

`aitest`パッケージを使って任意の`laraveltest.Client`にAIフェイクをインストールすると、実際のネットワーク呼び出しを行わずに、プロンプト、エージェント、ツール、構造化出力、承認、ストリーミング、画像、音声、文字起こし、埋め込み、分類、フェイルオーバをテストできます。

<a name="testing-agents"></a>
### エージェントのテスト

`fake.Respond(...)`でスクリプト化した返信をキューに入れ、`fake.PreventStrayPrompts()`を呼び出して予期しないモデルリクエストを大声で失敗させ、送信内容をアサートします（`AssertPromptedCount`は個々のモデルステップを数えるため、ツールを1回呼び出してから回答する実行は2として数えられます）。

```go
func TestTicketSummary(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.New(client).PreventStrayPrompts()

	fake.Respond(aitest.Text("Customer requested a billing receipt."))

	client.PostJSON("/tickets/42/summarize", map[string]any{
		"body": "Could you resend my invoice from March?",
	}).AssertOK().AssertJSON(map[string]any{
		"summary": "Customer requested a billing receipt.",
	})

	fake.AssertPromptedCount(1)
	fake.AssertPromptedText("resend my invoice")
}
```

カスタムのアサーションには、`fake.AssertPrompted(fn)`または`fake.AssertNotPrompted(fn)`へ述語を渡します。各コールバックは`Agent`、`Provider`、`Request`、`LastUserText()`を公開する`aitest.RecordedRequest`を受け取ります。`fake.AssertNothingPrompted()`でプロンプトがまったく実行されなかったことも検証できます。

構造化出力エージェントでは、Go構造体を`aitest.Structured(value)`へ渡します。

```go
fake.Respond(aitest.Structured(TicketTriage{
	Category: "billing",
	Priority: 2,
	Summary:  "Customer requested a duplicate invoice copy.",
	Tags:     []string{"invoice"},
}))
```

<a name="scripting-multi-step-tool-runs"></a>
#### 複数ステップのツール実行のスクリプト化

`aitest.Call(toolName, args)`でツール呼び出しステップをキューに入れ、その後にモデルの最終回答を続けます。データベースクエリや承認チェックを含む、実際のGoツールハンドラがテスト中に実行されます。

```go
fake.Respond(
	aitest.Call("lookup_order", map[string]any{"order_id": "ord_1042"}),
	aitest.Text("Order ord_1042 shipped yesterday."),
)

res, err := agents.OrderAgent.Prompt("Where is ord_1042?").Run(client.Context())
fake.AssertToolCalled("lookup_order")
```

`fake.AssertAgentToolCalled("order-agent", "lookup_order")`でアサーションを1つのエージェントに限定し、承認再開のテストに決定的な呼び出しIDが必要な場合は`aitest.Reply{}.CallWithID("call_1", "issue_refund", args)`を使用します。

<a name="faking-specific-agents-and-providers"></a>
#### 特定のエージェントとプロバイダのフェイク

スクリプト化した返信を特定のエージェントに限定するには、`aitest.ForAgent(fake, agent, replies...)`または`fake.For("agent-name", replies...)`を使用します。プロバイダのフェイルオーバをテストするには、`fake.ForProvider(name, replies...)`とエラーヘルパ（`aitest.RateLimited()`、`aitest.Overloaded()`、`aitest.InsufficientCredits()`、`aitest.Fail(err)`）でプロバイダごとのレスポンスをスクリプト化します。

```go
fake.ForProvider("anthropic", aitest.RateLimited())
fake.ForProvider("openai", aitest.Text("Answered by fallback provider."))

res, err := ai.Prompt("Hello").
	Failover(ai.Provider("anthropic"), ai.Provider("openai")).
	Run(client.Context())
```

受信したリクエストから返信を動的に計算するには、`fake.RespondFunc`でコールバックを登録します。

```go
fake.RespondFunc(func(req aitest.RecordedRequest) (aitest.Reply, error) {
	if strings.Contains(req.LastUserText(), "refund") {
		return aitest.Text("Please contact billing for refunds."), nil
	}
	return aitest.Text("How can I help?"), nil
})
```

<a name="testing-images"></a>
### 画像のテスト

`aitest.FakeImages(client)`を呼び出してテスト内の`ai.Image`呼び出しをインターセプトします。デフォルトでは、すべての呼び出しが有効な1x1 PNG画像を返すため、バイトを保存または転送するハンドラはライブプロバイダに到達せずに動作し続けます。

```go
func TestPostCoverGeneration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeImages(client)

	client.PostJSON("/posts/42/cover", map[string]any{
		"prompt": "A sunrise over coastal cliffs",
	}).AssertOK()

	fake.AssertGenerated(func(req aitest.RecordedImage) bool {
		return req.Contains("sunrise") && req.IsLandscape()
	})
	fake.AssertGeneratedTimes(1)
	fake.AssertNotGenerated(func(req aitest.RecordedImage) bool {
		return req.Contains("night")
	})
}
```

`AssertGenerated`へ渡されるコールバックは`aitest.RecordedImage`を受け取り、`Prompt`、`Size`、`Quality`、`Attachments`、`Mask`、`Provider`、`Model`と、`Contains(...)`、`IsSquare()`、`IsLandscape()`、`IsPortrait()`を公開します。

テストが特定の画像バイトを必要とする場合や、スクリプト化されていない呼び出しを拒否したい場合（デフォルトの1x1 PNG返信を無効化）は、`.Respond(bytes)`、`.RespondImages(...)`、`.RespondFunc(...)`で返信をキューに入れ、`.PreventStray()`をチェーンします。

```go
fake := aitest.FakeImages(client).
	Respond([]byte("fake-png-bytes")).
	PreventStray()
```

`fake.AssertNothingGenerated()`で画像が生成されなかったこともアサートできます。

<a name="testing-audio"></a>
### 音声のテスト

`aitest.FakeAudio(client)`を呼び出してテスト内の`ai.Audio`呼び出しをインターセプトします。デフォルトでは、すべての呼び出しがプレースホルダの`audio/mpeg`バイト列を返すため、音声を保存または返すハンドラはライブプロバイダに到達せずに動作します。

```go
func TestArticleNarration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeAudio(client)

	client.PostJSON("/articles/7/narrate", map[string]any{
		"voice": "female",
	}).AssertOK()

	fake.AssertGenerated(func(req aitest.RecordedAudio) bool {
		return req.Contains("Laravel") && req.IsFemale()
	})
	fake.AssertGeneratedTimes(1)
}
```

`AssertGenerated`へ渡されるコールバックは`aitest.RecordedAudio`を受け取り、`Text`、`Voice`、`Instructions`、`Provider`、`Model`と、`Contains(...)`、`IsFemale()`、`IsMale()`を公開します。

テストが特定の音声バイトを必要とする場合や、スクリプト化されていない呼び出しを拒否したい場合（デフォルトのプレースホルダ返信を無効化）は、`.Respond(bytes)`、`.RespondWithMime(bytes, mime)`、`.RespondFunc(...)`で返信をキューに入れ、`.PreventStray()`をチェーンします。

```go
fake := aitest.FakeAudio(client).
	Respond([]byte("fake-mp3-bytes")).
	PreventStray()
```

`fake.AssertNothingGenerated()`で音声が生成されなかったこともアサートでき、`fake.AssertNotGenerated(...)`で述語に一致する呼び出しがなかったことを確認できます。

<a name="testing-transcriptions"></a>
### 文字起こしのテスト

`aitest.FakeTranscriptions(client)`を呼び出してテスト内の`ai.Transcribe`呼び出しをインターセプトします。デフォルトでは、すべての呼び出しがプレースホルダの文字起こしテキストを返すため、テストがライブプロバイダへ到達することはありません。

```go
func TestVoiceNoteTranscription(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeTranscriptions(client)

	client.Upload("/voice-notes", nil, webtest.File{
		Field:   "recording",
		Name:    "note.wav",
		Content: []byte("RIFF....WAVE"),
	}).AssertCreated()

	fake.AssertGenerated(func(req aitest.RecordedTranscription) bool {
		return req.Language == "en" && req.IsDiarized()
	})
	fake.AssertGeneratedTimes(1)
}
```

`AssertGenerated`へ渡されるコールバックは`aitest.RecordedTranscription`を受け取り、`Audio`、`Language`、`Diarized`（または`IsDiarized()`）、`Provider`、`Model`を公開します。

テストが特定の文字起こしテキスト、明示的な話者セグメント、または厳密な呼び出しマッチングを必要とする場合は、`.Respond(text)`、`.RespondSegments(text, segments...)`、`.RespondFunc(...)`を使用し、`.PreventStray()`をチェーンします。

```go
fake := aitest.FakeTranscriptions(client).
	RespondSegments(
		"Ship the release tomorrow.",
		ai.TranscriptionSegment{
			Text:         "Ship the release tomorrow.",
			Speaker:      "Speaker 1",
			StartSeconds: 0.0,
			EndSeconds:   2.4,
		},
	).
	PreventStray()
```

`fake.AssertNothingGenerated()`で文字起こしが実行されなかったこともアサートでき、`fake.AssertNotGenerated(...)`で条件に一致する呼び出しがなかったことを検証できます。

<a name="testing-embeddings"></a>
### 埋め込みのテスト

`aitest.FakeEmbeddings(client)`を呼び出してテスト内の`ai.Embed`、`ai.Embeddings`、ベクトル類似クエリをインターセプトします。フェイクは要求された次元に一致する決定的なベクトルを返し、独自のインメモリキャッシュを使用するため、テストがライブプロバイダへ到達することはありません。

```go
func TestPublishingArticleGeneratesEmbedding(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeEmbeddings(client)

	client.PostJSON("/articles", map[string]any{
		"title":   "Napa Valley Guide",
		"content": "Napa Valley has great wine.",
	}).AssertCreated()

	fake.AssertGenerated(func(req aitest.RecordedEmbedding) bool {
		return req.Contains("Napa Valley") && req.Dimensions == 1536
	})
	fake.AssertGeneratedTimes(1)
	fake.AssertNotGenerated(func(req aitest.RecordedEmbedding) bool {
		return req.Contains("Other")
	})
}
```

`AssertGenerated`へ渡されるコールバックは`aitest.RecordedEmbedding`を受け取り、`Inputs`、`Dimensions`、`Purpose`、`Provider`、`Model`と、`Contains(...)`、`Texts()`を公開します。`aitest.FakeEmbedding(1536)`または`aitest.FakeEmbeddingFor("doc-1", 1536)`でデータベース行のシード用に決定的な単位ベクトルを生成し、`fake.AssertNothingGenerated()`で埋め込みが生成されなかったこともアサートできます。

<a name="testing-classification"></a>
### 分類のテスト

`aitest.FakeClassification(client)`を呼び出してテスト内の分類呼び出しをインターセプトします。単一質問の呼び出し（`Decide`、`Choose`、`ChooseFrom`）では、`bool`、`float64`の確率、または選択肢キー（`"shipping"`）を`.Respond(...)`へ直接渡します。

```go
func TestSpamCommentsAreHeldForModeration(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeClassification(client).Respond(true)

	client.PostJSON("/comments", map[string]any{
		"body": "Free crypto giveaway, click now!",
	}).AssertCreated()

	fake.AssertClassified(func(req aitest.RecordedClassification) bool {
		return req.Contains("Free crypto")
	})
	fake.AssertClassifiedTimes(1)
}
```

単一質問の返信を`.RespondFunc(...)`で動的に計算し、それらのショートハンド値のいずれかを返すこともできます。

```go
fake := aitest.FakeClassification(client).RespondFunc(func(req aitest.RecordedClassification) (any, error) {
	return req.Contains("Free crypto"), nil
})
```

`AssertClassified`へ渡されるコールバックは`aitest.RecordedClassification`を受け取り、`Input`、`Questions`（各`ai.Question`で、プロンプトテキストは`Instructions`にあります）、`Provider`、`Model`と、`Contains(...)`、`HasQuestion(...)`、`Question(...)`を公開します。単一質問の呼び出しは`"decision"`（`Decide`）、`"choice"`（`Choose`と`ChooseFrom`）、`"score"`（`Rate`と`RateScale`）のキーを使用します。

呼び出しが複数の質問をする場合（または`ai.ClassifyAs[T]`を使用する場合）は、`aitest.NewClassificationReply()`に`.Boolean(...)`、`.Choice(...)`、`.ChoiceProbabilities(...)`、`.Score(...)`をチェーンし（単一質問の返信には`.Decide(...)`、`.Choose(...)`、`.Rate(...)`）、`.PreventStray()`で予期しない呼び出しを拒否します。

```go
func TestUrgentTicketsAreEscalated(t *testing.T) {
	client := laraveltest.New(t, bootstrap.Options())
	fake := aitest.FakeClassification(client).
		Respond(
			aitest.NewClassificationReply().
				Boolean("is_urgent", 0.94).
				Choice("department", "shipping", 0.91).
				Score("frustration", 1.85, 0.05, 0.10, 0.85),
		).
		PreventStray()

	client.PostJSON("/tickets", map[string]any{
		"body": "My order arrived shattered and I need a replacement today.",
	}).AssertCreated()

	fake.AssertClassified(func(req aitest.RecordedClassification) bool {
		return req.Contains("shattered") && req.HasQuestion("is_urgent")
	})
	fake.AssertClassifiedTimes(1)
}
```

スクリプト化された返信がない場合、フェイクは各質問の型に一致する中立のデフォルトを返し、`fake.AssertNothingClassified()`で分類呼び出しが実行されなかったことをアサートできます。
