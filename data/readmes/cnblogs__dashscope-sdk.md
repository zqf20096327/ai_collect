# Cnblogs.DashScopeSDK

[![NuGet Version](https://img.shields.io/nuget/v/Cnblogs.DashScope.AI?style=flat&logo=nuget&label=Cnblogs.DashScope.AI)](https://www.nuget.org/packages/Cnblogs.DashScope.AI)
[![NuGet Version](https://img.shields.io/nuget/v/Cnblogs.DashScope.Sdk?style=flat&logo=nuget&label=Cnblogs.DashScope.Sdk&link=https%3A%2F%2Fwww.nuget.org%2Fpackages%2FCnblogs.DashScope.Sdk)](https://www.nuget.org/packages/Cnblogs.DashScope.Sdk)
[![NuGet Version](https://img.shields.io/nuget/v/Cnblogs.DashScope.AspNetCore?style=flat&logo=nuget&label=Cnblogs.DashScope.AspNetCore&link=https%3A%2F%2Fwww.nuget.org%2Fpackages%2FCnblogs.DashScope.AspNetCore)](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore)

A non-official DashScope (Bailian) service SDK maintained by Cnblogs.

Visit https://cnblogs.github.io/dashscope-sdk/ for living demos.

## Quick Start

### Console Application

Install NuGet package `Cnblogs.DashScope.Sdk`
```csharp
// The SDK defaults to the Beijing region, pass region if your API key belongs to another region
var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore);
var completion = await client.GetTextCompletionAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
    {
        Model = "qwen3.7-max",
        Input = new TextGenerationInput()
        {
            Messages = new List<TextChatMessage>()
            {
                TextChatMessage.System("You are a helpful assistant"),
                TextChatMessage.User("你是谁？")
            }
        },
        Parameters = new TextGenerationParameters() { ResultFormat = "message" }
    });
Console.WriteLine(completion.Output.Choices![0].Message.Content)
```

### ASP.NET Core Application

Install NuGet package `Cnblogs.DashScope.AspNetCore`

`Program.cs`
```csharp
builder.AddDashScopeClient(builder.Configuration);
```

`appsettings.json`

```json
{
    "DashScope": {
        "ApiKey": "your-api-key",
        "RegionId": "ap-southeast-1"
    }
}
```

Application class:

```csharp
public class YourService(IDashScopeClient client)
{
    public async Task<string> CompletePromptAsync(string prompt)
    {
    	var completion = await client.GetTextCompletionAsync(
        new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
        {
            Model = "qwen3.7-max",
            Input = new TextGenerationInput()
            {
                Messages = new List<TextChatMessage>()
                {
                    TextChatMessage.System("You are a helpful assistant"),
                    TextChatMessage.User("你是谁？")
                }
            },
            Parameters = new TextGenerationParameters() { ResultFormat = "message" }
        });
		return completion.Output.Choices![0].Message.Content
    }
}
```

### Using `Microsoft.Extensions.AI` Interface

Install NuGet package `Cnblogs.DashScope.AI`

```csharp
var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore).AsChatClient("qwen4-max");
var completion = await client.GetResponseAsync("hello");
Console.WriteLine(completion.Text);
```

`IChatClient` picks the endpoint and the max token parameter by the model of each request (`ChatOptions.ModelId`, or the model passed to `AsChatClient()`):

- Endpoint: the models of the multimodal whitelist (qwen3.5 / qwen3.6 series, qwen3.7-plus / qwen3.7-flash, qwen3.8 and later series, qwen3-vl, qwen3-omni, gui-plus, kimi-k2.5 and later kimi models, deepseek-v4.1 and later deepseek models) are called via the multimodal API (`MultimodalParameters`), all the other models (e.g. qwen3.7-max, deepseek-v4-pro, glm-5.3) via the text API (`TextGenerationParameters`), including the models supplied directly by third parties (e.g. `xiaomi/mimo-v2.6-pro-ultraspeed`) even when they accept images. Calling the wrong one fails with 400 "url error", and the endpoint does not follow the model version: qwen3.7-max is a text model, qwen3.8-max is a multimodal one.
- `ChatOptions.MaxOutputTokens` is sent as `max_completion_tokens` for the models that read it (qwen3.5 and later series, qwen-mt, tongyi-xiaomi-analysis, deepseek-v4-pro and later deepseek models, glm-5.x, kimi-k2.5 and later kimi models, MiniMax-M2.5), which limits the reasoning output and the answer together. It is sent as `max_tokens` for all the other models (e.g. qwen-plus, qwen-max, qwen3-vl-plus, gui-plus; the first three retire on 2027-03-01), because they silently ignore `max_completion_tokens`; `max_tokens` limits the answer only on thinking models.

Set `AdditionalProperties["useVl"]` / `AdditionalProperties["useMaxCompletionTokens"]` to `true` / `false` to force the mapping, e.g. when a new model appears before the whitelist is updated.

The endpoint can also be fixed for every request of a chat client: `AsChatClient(modelId, useVl)` takes a non-nullable `bool`, `true` for the multimodal API and `false` for the text API. Leave the argument out, or pass `null` as the options of `AsChatClient(modelId, options)`, to decide it by the model.

The endpoint whitelist is shipped with the SDK, so it can lag behind the models the service releases. To pick the endpoint by what the service reports instead, turn on `AutoSyncModelList` through `AsChatClient(modelId, options)`: a model is looked up in the [model list](#model-list) (`GET /api/v1/models?model=<modelId>`) the first time it is used, and it goes to the multimodal API when the service lists it with the `VU` or `Multimodal-Omni` capability and Bailian hosts it (except for `qwen3.8-2.4t-a95b`: the service lists it as a text model although the multimodal API serves it, the SDK corrects that). The looked up models are cached for the lifetime of the process and shared by every chat client of it, so each model costs one extra request per process. When the service does not list the model, or the lookup fails, the chat requests go on with the whitelist and the model is not looked up again for a minute. Nothing is requested when the option is off, or when `useVl` already decides the endpoint.

```csharp
var chatClient = dashScopeClient.AsChatClient(
    "qwen3.7-plus",
    new DashScopeChatClientOptions(AutoSyncModelList: true));
```

`AsEmbeddingGenerator(modelId, dimensions)` sends `EmbeddingGenerationOptions.Dimensions`, the dimensions of the generator when the options name none. The settings the options don't expose (the type of the text, the instruct of the instruct models ...) go into a `TextEmbeddingParameters` returned by `RawRepresentationFactory` or passed as `AdditionalProperties["raw"]`; the members it leaves unset are filled from the options.

The service limits the texts a request may carry (10 for `text-embedding-v3` / `v4`, 20 for the qwen3.7 series, 25 for `text-embedding-v1` / `v2`), so the generator splits the texts of a call into requests of at most 10 texts and sends them one after another. The embeddings come back in the order of the texts, the usage is the sum of the requests, and `AdditionalProperties["RequestId"]` holds the id of the request, or the ids of all the requests in their order when the call took several. A model that takes more texts gets bigger requests through the `maxBatchSize` argument of `AsEmbeddingGenerator()`, or through the `maxBatchSize` additional property of a single request:

```csharp
var generator = client.AsEmbeddingGenerator("qwen3.7-text-embedding", 1024, maxBatchSize: 20);
var embeddings = await generator.GenerateAsync(
    texts,
    new EmbeddingGenerationOptions { AdditionalProperties = new() { ["maxBatchSize"] = 20 } });
```

#### Telemetry

The chat client, the embedding generator, the text-to-speech client, the speech-to-text client, the realtime client and the image generator describe themselves to the M.E.AI telemetry and logging pipelines with a `ChatClientMetadata` / `EmbeddingGeneratorMetadata` / `TextToSpeechClientMetadata` / `SpeechToTextClientMetadata` / `ChatClientMetadata` / `ImageGeneratorMetadata` (the realtime client has no metadata type of its own, its sessions answer `GetService<ChatClientMetadata>()` as well): the provider name `dashscope`, the endpoint of the client, the default model and, for embeddings, the default dimensions. They are also returned by `GetService<ChatClientMetadata>()` / `GetService<EmbeddingGeneratorMetadata>()` / `GetService<TextToSpeechClientMetadata>()` / `GetService<SpeechToTextClientMetadata>()` / `GetService<ImageGeneratorMetadata>()`. A pipeline built with `UseOpenTelemetry()` reports them as `gen_ai.provider.name`, `gen_ai.request.model`, `server.address` and `server.port` (plus `gen_ai.embeddings.dimension.count` for embeddings):

```csharp
var chatClient = client.AsChatClient("qwen3.7-plus").AsBuilder().UseOpenTelemetry().Build();
var generator = client.AsEmbeddingGenerator("text-embedding-v4", 1024).AsBuilder().UseOpenTelemetry().Build();
var ttsClient = client.AsTextToSpeechClient("cosyvoice-v3-flash").AsBuilder().UseOpenTelemetry().Build();
var sttClient = client.AsSpeechToTextClient("qwen-audio-3.1-asr-flash-streaming").AsBuilder().UseOpenTelemetry().Build();
var realtimeClient = client.AsRealtimeClient("qwen3.8-omni-flash-realtime").AsBuilder().UseOpenTelemetry().Build();
var imageGenerator = client.AsImageGenerator("qwen-image-3.0").AsBuilder().UseOpenTelemetry().Build();
```

#### ToolCall

```csharp
var chatClient = client.AsChatClient("qwen3.7-plus").AsBuilder().UseFunctionInvocation().Build();
var options = new ChatOptions()
{
    Tools = [AIFunctionFactory.Create(GetWeather)],
    ToolMode = new AutoChatToolMode(),
    AllowMultipleToolCalls = true,
};
var stream = chatClient.GetStreamingResponseAsync("What's weather today?", options);
await foreach (var chatResponseUpdate in stream)
{
    Console.Write(chatResponseUpdate);
}
```

#### Web search

Add a `HostedWebSearchTool` to `Tools` to let the model search the web (the `enable_search` parameter, billed per search). The search results come back as `CitationAnnotation`s on the first `TextContent` of the message, on a dedicated `TextContent` when the answer has no text:

```csharp
var options = new ChatOptions { Tools = [new HostedWebSearchTool()] };
var response = await chatClient.GetResponseAsync("杭州西湖最近有什么新闻？", options);
foreach (var citation in response.Messages[0].Contents.OfType<TextContent>().First().Annotations?.OfType<CitationAnnotation>() ?? [])
{
    Console.WriteLine($"{citation.Title}: {citation.Url}");
}
```

The service returns the sources only when asked (`search_options.enable_source`), so the SDK asks for them unless `SearchOptions.EnableSource` is `false`. To refine the search, pass a `SearchOptions` in the `SearchOptions` additional property of the tool, the way other providers read the settings of a hosted tool; the options are sent as `search_options` (strategy, forced search, sites, time range ...):

```csharp
var options = new ChatOptions
{
    Tools =
    [
        new HostedWebSearchTool(new Dictionary<string, object?>
        {
            ["SearchOptions"] = new SearchOptions { SearchStrategy = SearchStrategies.Max, ForcedSearch = true }
        })
    ]
};
```

With `SearchOptions.EnableCitation` on, the model marks the passages it draws from a search result with `[1]` or `[ref_1]` (the `index` of the result), and the citations carry `AnnotatedRegions` pointing at those markers. In the streaming mode the citations arrive with the first update that carries the search results; with `EnableCitation` on they arrive in an update after the last text update instead, because a marker may be split across updates and its position in the answer is only known then.

`HostedWebSearchTool` is mapped on top of the `raw` parameters as well (see [Fallback to raw messages](#fallback-to-raw-messages)): it turns the search on and brings its `SearchOptions`, unless the raw parameters set them.

#### Hosted files

`AsHostedFileClient()` returns an `IHostedFileClient` over the OpenAI compatible file API of DashScope (`/compatible-mode/v1/files`). The hosted file client of `Microsoft.Extensions.AI` is experimental, suppress the `MEAI001` diagnostic to use it:

```csharp
var fileClient = dashScopeClient.AsHostedFileClient();
using var stream = File.OpenRead("doc.pdf");
var file = await fileClient.UploadAsync(stream, "application/pdf", "doc.pdf");
foreach (var hostedFile in await fileClient.ListFilesAsync(new HostedFileClientOptions { Limit = 10 }))
{
    Console.WriteLine($"{hostedFile.FileId}: {hostedFile.Name} ({hostedFile.Purpose})");
}
await using var content = await fileClient.DownloadAsync(file.FileId);
await fileClient.DeleteAsync(file.FileId);
```

- An upload needs a purpose, `file-extract` is used when `HostedFileClientOptions.Purpose` is left out (the other ones are `batch` and `fine-tune`). The stream passed to `UploadAsync` is left open, and the service detects the type of the file itself: the media type only names the result and the extension of a generated file name.
- `IHostedFileClient.DownloadAsync` calls `DownloadFileAsync`, which serves every stored file: the result files of batch jobs (`batch_output`) come from the content endpoint, every other file from the download link of its detail (`GetFileAsync`), which the native file API serves in the Beijing region only. The link is a signed url of the file storage, it is requested by an HTTP client of its own that carries no api key (the named client `Cnblogs.DashScope.FileStorage` with ASP.NET Core).
- DashScope keeps the files of an account in one storage, `HostedFileClientOptions.Scope` has no effect. The storage holds at most 10000 files and 100 GB, files that are not deleted count against both.

Reference an uploaded file in a chat request with a `HostedFileContent`. Only qwen-long (which retires on 2027-03-01) and qwen-doc-turbo (one file per request) read a hosted file: the chat client sends the file ids as a system message (`fileid://{id}`) right before the message that carries them, the way the service injects the file into the context. A leading system message (e.g. `ChatOptions.Instructions`) keeps the model from taking the file for its instructions.

```csharp
var chatClient = dashScopeClient.AsChatClient("qwen-doc-turbo");
var response = await chatClient.GetResponseAsync(
    new ChatMessage(ChatRole.User, [new HostedFileContent(file.FileId), new TextContent("总结这个文件")]),
    new ChatOptions { Instructions = "You are a helpful assistant." });
```

The service answers a request of any other model without the file, so the chat client throws a `NotSupportedException` for a `HostedFileContent` in a request that goes to the multimodal API. A PDF passed inline goes to the multimodal API instead, see [PDF understanding](#pdf-understanding); any other document passed inline (a `DataContent` or `UriContent` with anything but an image, a video, an audio or a PDF) throws a `NotSupportedException` on both endpoints: upload it first and pass its id as a `HostedFileContent`. All of them used to be dropped silently.

#### Text to speech client

`AsTextToSpeechClient()` returns an `ITextToSpeechClient` over the speech synthesizer websocket API (`CreateSpeechSynthesizerSocketSessionAsync`), which serves the cosyvoice models and the qwen-audio-tts models. The text-to-speech client of `Microsoft.Extensions.AI` is experimental as well, suppress the `MEAI001` diagnostic to use it:

```csharp
var ttsClient = dashScopeClient.AsTextToSpeechClient("cosyvoice-v3-flash");

// streaming: the audio arrives in DataContent chunks, the last update carries the usage
await foreach (var update in ttsClient.GetStreamingAudioAsync(
                   "博客园成立于2004年，代码改变世界。",
                   new TextToSpeechOptions { VoiceId = "longanhuan_v3", AudioFormat = "mp3", Speed = 1.1f }))
{
    foreach (var audio in update.Contents.OfType<DataContent>())
    {
        await stream.WriteAsync(audio.Data); // audio/mpeg, one update per audio frame of the service
    }
}

// not streaming: the whole audio in one DataContent
var response = await ttsClient.GetAudioAsync("欢迎来到博客园。", new TextToSpeechOptions { VoiceId = "longanhuan_v3", AudioFormat = "wav" });
```

- Every call runs a synthesis of its own on a session rented from the socket pool, so a client can be shared and called concurrently. `TextToSpeechOptions.ModelId` overrides the model passed to `AsTextToSpeechClient()`.
- `VoiceId` is required, the API has no default voice. `AudioFormat` is the format of the API (`pcm`, `wav`, `mp3` or `opus`; a media type such as `audio/mpeg` is accepted too) and names the media type of the audio. Without it the service picks the format, which is pcm today (the documentation names mp3), so the media type is read from the first bytes of the audio then. `Speed` and `Pitch` are multipliers around 1.0 like `rate` and `pitch` of the API, `Volume` is a multiplier from 0.0 (silent) to 1.0 (full volume) for the volume of the API (0 to 100), and `Language` is sent as the language hint with its primary subtag (`en-US` becomes `en`).
- The settings the options don't expose (sample rate, bit rate, seed, instruction, word timestamps, SSML ...) go into a `SpeechSynthesizerParameters` returned by `RawRepresentationFactory` or passed as `AdditionalProperties["raw"]`. The members it leaves unset are filled from the options, and the instance is never edited in place.
- The streaming updates are of the kind `AudioUpdating` with one `DataContent` each, the audio of one message of the service: an mp3 frame is 3360 bytes, a longer one (the 8000 bytes of a pcm frame for example) arrives in parts of at most 4096 bytes. They are followed by a `SessionClose` update that carries the usage: the characters of the task in `AdditionalCounts["Characters"]`, plus the token counts the qwen-audio-tts models report. A task the service fails (an unknown voice, a wrong format ...) throws a `DashScopeException`, so does a connection that breaks or an event the SDK can not read.
- The Sambert models synthesize with another calling mode and are not served by the text-to-speech client, use the session API below for them.

#### Speech to text client

`AsSpeechToTextClient()` returns an `ISpeechToTextClient` over the real-time speech recognition websocket API (`CreateSpeechRecognitionSocketSessionAsync`), which serves the paraformer-realtime models, fun-asr-realtime and the qwen-audio-*-asr-flash models. The speech-to-text client of `Microsoft.Extensions.AI` is experimental as well, suppress the `MEAI001` diagnostic to use it:

```csharp
var sttClient = dashScopeClient.AsSpeechToTextClient("qwen-audio-3.1-asr-flash-streaming");

// streaming: the recognized sentences arrive while the audio is still being sent
await using (var audio = File.OpenRead("speech.wav"))
{
    await foreach (var update in sttClient.GetStreamingTextAsync(audio, new SpeechToTextOptions { SpeechLanguage = "zh" }))
    {
        if (update.Kind == SpeechToTextResponseUpdateKind.TextUpdated)
        {
            Console.WriteLine($"{update.StartTime} - {update.EndTime}: {update.Text}");
        }
    }
}

// not streaming: one TextContent per recognized sentence
await using var file = File.OpenRead("speech.wav");
var response = await sttClient.GetTextAsync(file, new SpeechToTextOptions { SpeechLanguage = "zh" });
Console.WriteLine(response.Text);
```

- Every call runs a recognition of its own on a session rented from the socket pool, so a client can be shared and called concurrently. `SpeechToTextOptions.ModelId` overrides the model passed to `AsSpeechToTextClient()`.
- `SpeechLanguage` is sent as the language hint with its primary subtag (`en-US` becomes `en`), `SpeechSampleRate` as the sample rate. `TextLanguage` has no mapping, the API transcribes in the language of the audio and does not translate: asking for the text in another language throws a `NotSupportedException`.
- The options name no audio format, so it is read from the first bytes of the audio when the stream can rewind to its start: a RIFF/WAVE header names `wav` along with the sample rate of the file, an ID3 tag or an MPEG frame header `mp3`, an Ogg page `opus`. The sample rate matters: the service takes the audio by the one it is given, an 8 kHz pcm declared as 16000 Hz is recognized at double speed, with half the timestamps and the billing duration. Without such a header, or for a stream that cannot rewind (a live source), the `format` of the raw parameters applies, `pcm` by default.
- The settings the options don't expose (disfluency removal, punctuation, sentence splitting, hot words, the sensitive word filter ...) go into a `SpeechRecognitionParameters` returned by `RawRepresentationFactory` or passed as `AdditionalProperties["raw"]`, the conversation context of the qwen-audio models into a `SpeechRecognitionInput` passed as `AdditionalProperties["input"]`. The members the parameters leave unset are filled from the options, and the instances are never edited in place.
- An intermediate result of the service (its text may still be revised) is an update of the kind `TextUpdating` with the text so far, the final result of a sentence one of the kind `TextUpdated` with the text and its start and end time, the message of the service being the `RawRepresentation` of each. They are followed by a `SessionClose` update that carries the usage: the audio duration in seconds in `AdditionalCounts["Duration"]` for the paraformer, fun-asr and qwen-audio models, plus the token counts the qwen-audio-3.1 models report. A task the service fails (an unsupported format ...) throws a `DashScopeException`, so does a connection that breaks before the task finished.
- `GetTextAsync` leaves the intermediate results out and answers one `TextContent` per recognized sentence, the start of the first and the end of the last one as `StartTime` / `EndTime`, and the messages of the task as its `RawRepresentation`.
- The recorded speech recognition APIs (`qwen-audio-3.1-asr-flash`, the file transcription models) take a file url instead of a stream and are not served by the speech-to-text client, use `GetMultimodalGenerationAsync` / `CreateSpeechTranscriptionTaskAsync` for them.

#### Realtime client

`AsRealtimeClient()` returns an `IRealtimeClient` over the omni realtime websocket API (`CreateOmniRealtimeSocketSessionAsync`), which serves the qwen3.8-omni-flash-realtime, qwen3.5-omni-plus-realtime and qwen3.5-omni-flash-realtime models: a session understands speech, images and text and answers in speech and text, with function calling, remote MCP tools and web search on top (see [Real-Time Multimodal Conversation](#real-time-multimodal-conversation-qwen-omni-realtime) for the protocol). The realtime client of `Microsoft.Extensions.AI` is experimental as well, suppress the `MEAI001` diagnostic to use it:

```csharp
// UseFunctionInvocation runs the functions the model asks for and writes their results back
var realtimeClient = dashScopeClient.AsRealtimeClient("qwen3.8-omni-flash-realtime").AsBuilder().UseFunctionInvocation().Build();
await using var session = await realtimeClient.CreateSessionAsync(
    new RealtimeSessionOptions
    {
        Instructions = "你是个人助理小云，请你准确且友好地解答用户的问题。",
        Voice = "Tina",
        Tools = [AIFunctionFactory.Create(GetCurrentTime, "get_current_time")],

        // push-to-talk: the client commits the audio and requests the response
        VoiceActivityDetection = new VoiceActivityDetectionOptions { Enabled = false }
    });

// the messages arrive on their own stream: read them from one place while the audio goes out
var answering = Task.Run(async () =>
{
    await foreach (var message in session.GetStreamingResponseAsync())
    {
        switch (message)
        {
            case OutputTextAudioRealtimeServerMessage audio when audio.Type == RealtimeServerMessageType.OutputAudioDelta:
                await speaker.WriteAsync(Convert.FromBase64String(audio.Audio!)); // 24kHz 16bit mono pcm
                break;
            case ResponseCreatedRealtimeServerMessage done when done.Type == RealtimeServerMessageType.ResponseDone:
                Console.WriteLine($"{done.Status}, {done.Usage?.TotalTokenCount} tokens");
                break;
        }
    }
});
await session.SendAsync(new InputAudioBufferAppendRealtimeClientMessage(new DataContent(chunk, "audio/pcm"))); // 16kHz 16bit mono
await session.SendAsync(new InputAudioBufferCommitRealtimeClientMessage());
await session.SendAsync(new CreateResponseRealtimeClientMessage());
```

- Every session runs over a websocket connection of its own: the connection is established and the `session.created` event awaited before the session is returned, the session ends when it is disposed. `RealtimeSessionOptions.Model` overrides the model passed to `AsRealtimeClient()` for the session to create; the model of a session cannot change afterwards.
- `CreateSessionAsync(options)` and a `SessionUpdateRealtimeClientMessage` send a `session.update` event and wait for the confirmation: `Options` is the configuration the server applied afterwards, a configuration the server rejects throws a `DashScopeException` and ends the session. `InputAudioFormat` / `OutputAudioFormat` (a media type such as `audio/pcm` or `audio/wav`, plus the sample rate) become the format of the audio configuration, `TranscriptionOptions` turns the input audio transcription on (the model is fixed to `qwen3-asr-flash-realtime`), `MaxOutputTokens` the maximal token count of a response. `VoiceActivityDetection.Enabled` left at `true` is the VAD mode, the server detects the end of the speech and answers on its own; `false` switches to the manual mode (push-to-talk), where the audio is committed with an `InputAudioBufferCommitRealtimeClientMessage` and the response requested with a `CreateResponseRealtimeClientMessage`.
- `Tools` takes `AIFunction`s, which the client executes - the `UseFunctionInvocation()` pipeline invokes them and writes the results back - and `HostedMcpServerTool`s, remote MCP servers the server executes (answer the `ToolApprovalRequestContent` of a `ConversationItemAdded` message with a `CreateConversationItemRealtimeClientMessage` carrying its `CreateResponse()`, qwen3.8-omni-flash-realtime). The API has no tool choice: `ToolMode` is limited to `ChatToolMode.Auto`, anything else throws a `NotSupportedException`, so does the transcription session kind - use the speech-to-text client for transcription.
- The settings the options don't expose (the type of the turn detection and its thresholds, the web search, the video input, the sampling parameters ...) go into an `OmniRealtimeSession` returned by `RawRepresentationFactory`. The options that are set replace the members of it, and the instance is never edited in place.
- A `CreateResponseRealtimeClientMessage` creates its `Items` before it triggers the response; its per-response overrides (instructions, voice, ...) have no counterpart and are ignored. A `CreateConversationItemRealtimeClientMessage` takes text messages, function call results and MCP approval responses, other content throws a `NotSupportedException`: audio goes in through the input audio buffer, video frames with `AppendImageAsync` of the `OmniRealtimeSocketSession` the session hands out by `GetService<OmniRealtimeSocketSession>()`, the client events the abstraction has no message for (`response.cancel` ...) through the `RawRepresentation` of a `RealtimeClientMessage`, as the JSON of the event.
- Of the server messages: the recognized speech is `InputAudioTranscriptionDelta` / `InputAudioTranscriptionCompleted`, the reply is `OutputAudioTranscriptionDelta` / `OutputTextDelta` with the text and `OutputAudioDelta` with base64 audio in `Audio`, a turn ends with `ResponseDone` carrying the output items and the usage (the video tokens and the web searches in `AdditionalCounts`), an `error` event is `Error`. The function call the model asks for is the `FunctionCallContent` of a `ResponseOutputItemDone` message, an MCP call is reported as `McpCallInProgress` / `McpCallCompleted` / `McpCallFailed`. Every other event (speech started / stopped, argument deltas ...) is `RawContentOnly`, and every message carries its `OmniRealtimeServerEvent` as the `RawRepresentation`.
- `SendAsync` takes messages from several threads at once; `GetStreamingResponseAsync` is enumerated from one place at a time.

#### Image generator

`AsImageGenerator()` returns an `IImageGenerator` over the image generation APIs of DashScope. The image generator of `Microsoft.Extensions.AI` is experimental as well, suppress the `MEAI001` diagnostic to use it:

```csharp
var imageGenerator = dashScopeClient.AsImageGenerator("qwen-image-3.0");

// text to image: one UriContent per image, the urls are valid for 24 hours
var response = await imageGenerator.GenerateImagesAsync(
    "一只在月球上骑自行车的熊猫，水彩风格",
    new ImageGenerationOptions { ImageSize = new Size(1024, 1024) });
foreach (var image in response.Contents.OfType<UriContent>())
{
    Console.WriteLine(image.Uri);
}

// image editing: the original images and the prompt
var edited = await imageGenerator.EditImageAsync(
    new DataContent(await File.ReadAllBytesAsync("cat.png"), "image/png"),
    "给猫戴上一顶红色的帽子");

// the images as bytes instead of urls
var downloaded = await imageGenerator.GenerateImagesAsync(
    "a lighthouse at dawn",
    new ImageGenerationOptions { ResponseFormat = ImageGenerationResponseFormat.Data });
foreach (var image in downloaded.Contents.OfType<DataContent>())
{
    await File.WriteAllBytesAsync("lighthouse.png", image.Data.ToArray());
}
```

- `GenerateImagesAsync` / `EditImagesAsync` always answer the finished images. The API is picked by the model of the request (`ImageGenerationOptions.ModelId`, or the model passed to `AsImageGenerator()`): the models with a synchronous API (the qwen-image models including the edit ones, the wan2.6 / wan2.7 image models, z-image) are called via `GetMultimodalGenerationAsync`; the models that are served asynchronously only create a task that the generator queries until it ends: the kling and vidu image models (`CreateImageGenerationTaskAsync`), the wanx2.0 / wanx2.1 / wan2.2 / wan2.5 text-to-image models (`CreateImageSynthesisTaskAsync`) and wan2.5-i2i-preview / wanx2.1-imageedit (`CreateImage2ImageSynthesisTaskAsync`). The wanx2.0 / wanx2.1 / wan2.2 / wan2.5 text-to-image models and wan2.5-i2i-preview retire on 2027-03-01. An unknown model goes to the synchronous API, where the service rejects the models it does not serve. Fix the API with `AsImageGenerator(modelId, new DashScopeImageGeneratorOptions { Endpoint = DashScopeImageGenerationEndpoint.ImageGenerationTask })` when the SDK picks wrong, e.g. for a model released after the version of the SDK.
- A task is queried every 5 seconds (`PollingInterval`). A task that fails, is cancelled or produces no image throws a `DashScopeException` with the code and the message of the service. `TaskTimeout` bounds the wait (a `TimeoutException`) and the cancellation token cancels it (an `OperationCanceledException`); the task keeps running on the service in both cases.
- `Count` is sent as `n`, 1 when it is left out (the service would default to 4 for the wan text-to-image models, which costs four times as much), and `ImageSize` as `size` (`width*height`). The service answers png images only, so `MediaType` has no mapping. Leave `ImageSize` out and qwen-image picks the resolution itself: an edit of qwen-image-3.0 came back with 2048*2048 (5.5 MB, billed by the pixel area) on 2026-12-03, so set it to control the price.
- The original images are sent the way the service takes them: the url of a `UriContent`, the bytes of a `DataContent` as a base64 data uri. Any other content throws a `NotSupportedException`. wanx2.1-imageedit edits one image by function: it gets `description_edit` as the function unless the raw input names one.
- The settings the options don't expose (prompt_extend, seed, watermark, enable_thinking, aspect_ratio, a size tier such as `1K` ...) go into the parameters of the API the request goes to (`MultimodalParameters`, `ImageSynthesisParameters` or `Image2ImageSynthesisParameters`) returned by `RawRepresentationFactory` or passed as `AdditionalProperties["raw"]`. The members the asynchronous text-to-image and image-to-image APIs read from their input instead (negative_prompt, function, mask_image_url ...) go into an `ImageSynthesisInput` / `Image2ImageSynthesisInput` passed as `AdditionalProperties["input"]`. The members they leave unset are filled from the options, and the instances are never edited in place.

```csharp
var response = await imageGenerator.GenerateImagesAsync("a panda riding a bicycle", new ImageGenerationOptions
{
    ImageSize = new Size(1664, 928),
    RawRepresentationFactory = _ => new MultimodalParameters { PromptExtend = false, Watermark = true }
});

// wan2.7-image has a synchronous API and is pinned to the task API here: the generator polls the task until it
// ends, the way it does for the kling / vidu image models that are served asynchronously only. The wanx2.0 / wanx2.1
// text-to-image models (wanx2.1-t2i-turbo among them) read the negative prompt from the raw input, they retire on 2027-03-01.
var drawn = await dashScopeClient
    .AsImageGenerator("wan2.7-image", new DashScopeImageGeneratorOptions { Endpoint = DashScopeImageGenerationEndpoint.ImageGenerationTask })
    .GenerateImagesAsync("a lighthouse at dawn", new ImageGenerationOptions { ImageSize = new Size(1024, 1024) });
```

- The images come back as `UriContent`s. With `ResponseFormat = ImageGenerationResponseFormat.Data` they are downloaded into `DataContent`s by `DownloadFromUrlAsync`: the urls are signed, so the download is made by the HTTP client that carries no api key, and the media type is the one the storage answered, else the one the extension of the url names; `ImageGenerationResponseFormat.Hosted` throws a `NotSupportedException`. The message content or the result that carried an image is the `RawRepresentation` of the content, the response of the call (or the last task query) the `RawRepresentation` of the `ImageGenerationResponse`. The usage counts the images in `AdditionalCounts["ImageCount"]`, plus the input images, the width, the height and the token counts the model reports.
- The models that edit by other means than a prompt (the functions of wanx2.1-imageedit other than `description_edit`, sketch-to-image, style repaint, image translation ...) and the models that output text and images interleaved are not served by the image generator, use `GetMultimodalGenerationAsync` / `CreateImage2ImageSynthesisTaskAsync` for them.

#### Message roles and author names

The chat client sends the roles `system`, `user`, `assistant` and `tool`, which the DashScope API matches case sensitively. A message of the developer role (`new ChatRole("developer")`, the role OpenAI's reasoning models read in place of a system message, which Microsoft.Extensions.AI passes on as a custom role) is sent as a system message. A message of any other role throws a `NotSupportedException` instead of being dropped silently, which is what used to happen to the developer message.

```csharp
var response = await chatClient.GetResponseAsync(
[
    new ChatMessage(new ChatRole("developer"), "You are a professional translator."),
    new ChatMessage(ChatRole.User, "hello")
]);
```

The `AuthorName` of a message is not sent: the DashScope API has no name for a message. The service answers a `name` field without an error, but the documentation does not list it and the model does not see it (the prompt tokens are the same with and without it), so the field is ignored like any unknown one and the chat client leaves it out. Put a name into the text of the message when the model is meant to know it.

#### Fallback to raw messages

If you need to use input data or parameters not supported by `Microsoft.Extensions.AI`, you can directly invoke the underlying SDK by passing a raw `TextChatMessage` or `MultimodalMessage` via `RawRepresentation`.

Example(Using `qwen-doc-turbo`)

```csharp
var messages = new List<TextChatMessage>()
{
    TextChatMessage.DocUrl(
        "从这两份产品手册中，提取所有产品信息，并整理成一个标准的JSON数组。每个对象需要包含：model(产品的型号)、name(产品的名称)、price(价格（去除货币符号和逗号）)",
        [
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20251107/jockge/%E7%A4%BA%E4%BE%8B%E4%BA%A7%E5%93%81%E6%89%8B%E5%86%8CA.docx",
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20251107/ztwxzr/%E7%A4%BA%E4%BE%8B%E4%BA%A7%E5%93%81%E6%89%8B%E5%86%8CB.docx"
        ])
};

var response = client
    .AsChatClient("qwen-doc-turbo")
    .GetStreamingResponseAsync(messages.Select(x => new ChatMessage() { RawRepresentation = x }));
await foreach (var chunk in response)
{
    Console.Write(chunk.Text);
}
```

Similarly, to pass unsupported parameters, return a `TextGenerationParameters` (text API) or a `MultimodalParameters` (multimodal API) from `RawRepresentationFactory`, or pass it as the `raw` entry of `AdditionalProperties`. It is the base of the request and the options fill the members it leaves unset, the way other M.E.AI providers (e.g. OpenAI) do. The text API always gets `result_format: message`, the format the response is read in, and the instance is never edited in place, so it can be shared by several requests.

```csharp
// the thinking budget has no ChatOptions property, the temperature has one
var response = await client
    .AsChatClient("qwen3.7-max")
    .GetResponseAsync(
        "How many r's are in the word strawberry?",
        new ChatOptions
        {
            Temperature = 0.7f,
            RawRepresentationFactory = _ => new TextGenerationParameters { EnableThinking = true, ThinkingBudget = 1024 }
        });
```

Similarly, you can also retrieve the raw message from the `RawRepresentation` in the message returned by the model.

Example (Getting the token count for an image when calling `qwen3.7-plus`):

```csharp
var response = client
    .AsChatClient("qwen3.7-plus")
    .GetStreamingResponseAsync(
        new List<ChatMessage>()
        {
            new(
                ChatRole.User,
                new List<AIContent>()
                {
                    new UriContent(
                        "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg",
                        MediaTypeNames.Image.Jpeg),
                    new UriContent(
                        "https://dashscope.oss-cn-beijing.aliyuncs.com/images/tiger.png",
                        MediaTypeNames.Image.Jpeg),
                    new TextContent("这些图展现了什么内容？")
                })
        },
        new ChatOptions());
var lastChunk = (ChatResponseUpdate?)null;
await foreach (var chunk in response)
{
    Console.Write(chunk.Text);
    lastChunk = chunk;
}

Console.WriteLine();

// Access underlying raw response
var raw = lastChunk?.RawRepresentation as ModelResponse<MultimodalOutput, MultimodalTokenUsage>;
Console.WriteLine($"Image token usage: {raw?.Usage?.ImageTokens}");
```

## Workspace and Region

Bailian serves different regions with different endpoints. The SDK defaults to the Beijing region (`cn-beijing`). If your API key belongs to another region, specify it via the `region` parameter (or `RegionId` in configuration):

| `DashScopeRegion` | Region ID | Endpoint without workspace |
| ----------------- | --------- | -------------------------- |
| `Beijing` (default) | `cn-beijing` | `https://dashscope.aliyuncs.com` |
| `Singapore` | `ap-southeast-1` | `https://dashscope-intl.aliyuncs.com` |
| `HongKong` | `cn-hongkong` | `https://cn-hongkong.dashscope.aliyuncs.com` |
| `UsEast` | `us-east-1` | workspace required |
| `Germany` | `eu-central-1` | workspace required |
| `Japan` | `ap-northeast-1` | workspace required |

Console application:

```csharp
var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore);
```

ASP.NET Core:

```csharp
builder.Services.AddDashScopeClient("your-api-key", region: DashScopeRegion.Singapore);
```

### Workspace

If you are using a Bailian workspace (业务空间), pass the workspace id together with its region. The SDK then switches to the workspace-specific endpoint `{workspaceId}.{regionId}.maas.aliyuncs.com` and appends the `X-DashScope-WorkSpace` header automatically. Note that the `UsEast`, `Germany` and `Japan` regions do not provide a shared endpoint, a workspace id is required for them:

```csharp
var client = new DashScopeClient(
    "your-api-key",
    workspaceId: "your-workspace-id",
    region: DashScopeRegion.Singapore);
// requests are sent to https://{workspaceId}.ap-southeast-1.maas.aliyuncs.com/api/v1/
```

`appsettings.json`

```json
{
    "DashScope": {
        "ApiKey": "your-api-key",
        "WorkspaceId": "your-workspace-id",
        "RegionId": "ap-southeast-1"
    }
}
```

If you access Bailian through a proxy, set `BaseAddress`/`WebsocketBaseAddress` (or the `baseAddress` parameter) instead. An explicit base address always takes precedence over region and workspace.

### Content Inspection (AI Safety Guardrail)

Bailian supports the `X-DashScope-DataInspection` request header, which further inspects input and output content for violations using the AI safety guardrail. The inspection is disabled by default (the header is not sent). The guardrail service needs to be enabled on your account first, otherwise the API returns `403 Header.AccessDenied`. Not available for Qwen-Audio models.

Enable it for all requests on the client:

```csharp
// Console application
var client = new DashScopeClient("your-api-key")
{
    DataInspection = DataInspectionOptions.CipInputAndOutput
};

// ASP.NET Core
builder.Services.AddDashScopeClient("your-api-key");
builder.Services.Configure<DashScopeOptions>(o => o.DataInspection = DataInspectionOptions.CipInputAndOutput);
```

Or enable/override it on a single request:

```csharp
var completion = await client.GetTextCompletionAsync(new ModelRequest<TextGenerationInput, ITextGenerationParameters>
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput { Messages = new List<TextChatMessage> { TextChatMessage.User("你好") } },
    Parameters = new TextGenerationParameters { ResultFormat = "message" },
    DataInspection = DataInspectionOptions.CipInput
});
```

Available values are `Disabled` (default), `CipInput`, `CipOutput` and `CipInputAndOutput`. Request level configuration takes precedence over client level configuration, and setting `DataInspectionOptions.Disabled` on a request disables client level inspection for that request.

Client level configuration also applies to the WebSocket API (e.g. CosyVoice), which only supports enabling inspection for both directions at once, so any enabled direction turns on the `X-DashScope-DataInspection` header for WebSocket connections. The header is not sent by default. For a single WebSocket session, pass the `dataInspection` parameter when creating the session; when it differs from the client level configuration, a temporary connection is created for that session only and disposed afterwards.

### Browser (WebAssembly)

The SDK runs in a browser as well (Blazor WebAssembly, or a JavaScript frontend on top of a .NET WebAssembly backend as in the [Interactive Web Sample](#interactive-web-sample)). The API is the same, the platform differs in two points:

- The websocket api of a browser sends no custom header with its handshake. The api key goes into the uri as its `api_key` query parameter there (`wss://dashscope.aliyuncs.com/api-ws/v1/inference/?api_key=...`) instead of the `Authorization` header, which DashScope accepts. The key is visible in the network tools of the browser and in the logs of the proxies on the way: prefer a [temporary API key](#temporary-api-key).
- Data compliance inspection can not be enabled for a websocket connection, the handshake has no header for it: the request fails with a `PlatformNotSupportedException`.

DashScope answers the cross origin requests of a page, so no proxy of your own is needed. A few endpoints answer none, among them the OpenAI compatible endpoint of the [Decision Model](#decision-model-system-one), which can not be called from a browser.

## Not Covered by This SDK

The SDK covers the DashScope API of Bailian. The APIs below are not covered: each of them belongs to a protocol or a product with a client library of its own, which takes the base URL of the workspace instead (`cn-beijing` is the region id, the workspace id is described in [Workspace and Region](#workspace-and-region)):

| API | Use instead |
| --- | --- |
| [OpenAI compatible Responses API](https://docs.bailian.console.aliyun.com/zh/model-studio/qwen-api-via-openai-responses) | The `OpenAI` library, through `Microsoft.Extensions.AI.OpenAI` |
| [Anthropic compatible Messages API](https://docs.bailian.console.aliyun.com/zh/model-studio/anthropic-api-messages) | The `Anthropic` library, the official .NET SDK |
| [OpenAI compatible Agents API (Beta)](https://docs.bailian.console.aliyun.com/zh/model-studio/openai-compatible-agents-api-overview) | The `OpenAI` library has no client for it (2.15.0), the requests go to `https://{workspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1` |
| [Token Plan API](https://docs.bailian.console.aliyun.com/zh/model-studio/token-plan-api-overview) | The Alibaba Cloud SDK: it authenticates with an AccessKey signed by ACS3-HMAC-SHA256, API keys are not accepted |

### OpenAI compatible Responses API

Install NuGet package `Microsoft.Extensions.AI.OpenAI`, which brings the `OpenAI` library.

```csharp
// OPENAI001: the Responses client of the OpenAI library is experimental
#pragma warning disable OPENAI001
using System.ClientModel;
using System.ClientModel.Primitives;
using Microsoft.Extensions.AI;
using OpenAI;

var workspaceId = "your-workspace-id";
var options = new OpenAIClientOptions
{
    Endpoint = new Uri($"https://{workspaceId}.cn-beijing.maas.aliyuncs.com/compatible-mode/v1")
};
// without the workspace header the service rejects an API key that is not bound to a business workspace
options.AddPolicy(new WorkspaceHeaderPolicy(workspaceId), PipelinePosition.PerCall);

IChatClient chatClient = new OpenAIClient(new ApiKeyCredential("your-api-key"), options)
    .GetResponsesClient()
    .AsIChatClient("qwen3.7-plus");
Console.WriteLine((await chatClient.GetResponseAsync("用一句话介绍博客园。")).Text);

sealed class WorkspaceHeaderPolicy(string workspaceId) : PipelinePolicy
{
    public override void Process(PipelineMessage message, IReadOnlyList<PipelinePolicy> pipeline, int currentIndex)
    {
        message.Request.Headers.Add("X-DashScope-WorkSpace", workspaceId);
        ProcessNext(message, pipeline, currentIndex);
    }

    public override ValueTask ProcessAsync(PipelineMessage message, IReadOnlyList<PipelinePolicy> pipeline, int currentIndex)
    {
        message.Request.Headers.Add("X-DashScope-WorkSpace", workspaceId);
        return ProcessNextAsync(message, pipeline, currentIndex);
    }
}
```

### Anthropic compatible Messages API

Install NuGet package `Anthropic`.

```csharp
using Anthropic;
using Anthropic.Core;
using Microsoft.Extensions.AI;

var anthropic = new AnthropicClient(new ClientOptions
{
    ApiKey = "your-api-key",
    BaseUrl = "https://your-workspace-id.cn-beijing.maas.aliyuncs.com/apps/anthropic"
});
// the model to call, and the maximum number of tokens it may output
IChatClient chatClient = anthropic.AsIChatClient("qwen3.7-plus", 1024);
Console.WriteLine((await chatClient.GetResponseAsync("用一句话介绍博客园。")).Text);
```

## Supported APIs

- [Model Calls](#model-calls) - Call the Bailian models, grouped by modality as in the Bailian docs
  - [Text Generation and Visual Understanding](#text-generation-and-visual-understanding) - QWen3, DeepSeek, etc. Supports reasoning/tool calling/web search/translation scenarios
    - [Image and Video Understanding](#image-and-video-understanding) - qwen3.7-plus, qwen3.8-flash, etc. Understands images and videos, with reasoning
      - [Upload file for multimodal usage](#upload-file-for-multimodal-usage)
        - [Limit Upload Speed](#limit-upload-speed)
      - [Image recognition/thinking](#image-recognitionthinking)
    - [Conversation](#conversation)
      - [Quick Start](#quick-start-1)
    - [Thinking Models](#thinking-models)
      - [Streaming Output](#streaming-output)
      - [Limiting Thinking Length](#limiting-thinking-length)
    - [Structured Output (JSON Output)](#structured-output-json-output)
    - [Prefix Completion](#prefix-completion)
    - [Tool Calling](#tool-calling) - Function calling, web search, code interpreter and PDF understanding
      - [Function Calling](#function-calling)
      - [Web Search](#web-search-1)
      - [Code Interpreter](#code-interpreter)
      - [PDF understanding](#pdf-understanding) - qwen4-max, qwen3.8-max, qwen3.8-flash etc. read a PDF of a user message (url or bytes)
      - [Agents (Microsoft Agent Framework)](#agents-microsoft-agent-framework)
    - [Specialized Models](#specialized-models) - The models built for one task: long context, document mining, OCR and GUI
      - [Long Context (Qwen-doc-turbo)](#long-context-qwen-doc-turbo)
      - [PPT Generation (Qwen-doc-turbo)](#ppt-generation-qwen-doc-turbo)
      - [OCR](#ocr)
        - [Advanced Recognition](#advanced-recognition)
        - [Key Information Extraction](#key-information-extraction)
        - [Table Parsing](#table-parsing)
        - [Document Parsing](#document-parsing)
        - [Formula Recognition](#formula-recognition)
        - [Text Recognition](#text-recognition)
        - [Multilanguage](#multilanguage)
      - [GUI](#gui)
  - [Vision](#vision) - Image, video, 3D and world generation
    - [Image Generation](#image-generation) - qwen-image-3.0, wan2.7-image, etc. For text-to-image, image editing, portrait style transfer and image translation
      - [Text-to-Image](#text-to-image)
      - [Image Editing](#image-editing)
      - [Text-to-Image (Async Task)](#text-to-image-async-task)
      - [Image Translation](#image-translation)
        - [Portrait Style Transfer](#portrait-style-transfer)
        - [Background Generation](#background-generation)
      - [Portrait (FaceChain)](#portrait-facechain)
    - [Video Generation](#video-generation) - wan2.7/wan3.0, PixVerse, Kling, Vidu, etc. For text-to-video, image-to-video and video editing
    - [3D Generation (Tripo)](#3d-generation-tripo) - Tripo-H3.1/P1.0 3D generation, Gaussian Splat, mesh post-processing and animation
    - [HappyOyster (World Model)](#happyoyster-world-model) - The interactive world model: create and manage worlds, hand out travel tickets, follow the travels and fetch their videos
  - [Speech](#speech) - Speech recognition, speech synthesis and real-time voice conversation
    - [Speech Recognition](#speech-recognition) - Real-time and recorded speech recognition, and custom hotword vocabularies
      - [Real-Time Speech Recognition](#real-time-speech-recognition) - Paraformer, Qwen-Audio ASR. For streaming ASR applications
        - [Qwen3-ASR-Flash-Realtime](#qwen3-asr-flash-realtime)
      - [Recorded Speech Recognition](#recorded-speech-recognition) - Qwen-Audio ASR, Fun-ASR-Flash, qwen3-asr-flash (retires on 2027-03-01). For recorded audio files
        - [qwen3-asr-flash](#qwen3-asr-flash)
        - [Fun-ASR-Flash / Qwen-Audio-3.x-ASR-Flash](#fun-asr-flash--qwen-audio-3x-asr-flash)
        - [Long audio files (file transcription)](#long-audio-files-file-transcription)
      - [Custom Hotword Vocabularies](#custom-hotword-vocabularies)
    - [Text-to-Speech](#text-to-speech) - CosyVoice, Sambert, etc. For TTS applications
      - [Voice Cloning and Designing](#voice-cloning-and-designing)
    - [Audio Understanding](#audio-understanding)
    - [Real-Time Voice Conversation (Qwen-Audio-Realtime)](#real-time-voice-conversation-qwen-audio-realtime)
  - [Embedding and Rerank](#embedding-and-rerank) - Vectorize texts, images and videos, and rerank the documents a vector search recalled
    - [Text Embeddings](#text-embeddings)
    - [Multimodal Embedding](#multimodal-embedding) - tongyi-embedding-vision-plus/flash, qwen3-vl-embedding, qwen2.5-vl-embedding, multimodal-embedding-v1 (the last two retire on 2027-03-01). For embedding texts, images and videos into one vector space
    - [Text Rerank](#text-rerank) - qwen3-rerank, qwen3.7-text-rerank, gte-rerank-v2, qwen3-vl-rerank. For refining the documents recalled by a vector search
  - [Omni-Modal](#omni-modal) - Qwen-Omni and Qwen-Livetranslate: understand text, images, audio and video, answer in text or speech, translate live
    - [Real-Time Multimodal Conversation (Qwen-Omni-Realtime)](#real-time-multimodal-conversation-qwen-omni-realtime)
      - [Function calling and MCP tools](#function-calling-and-mcp-tools)
    - [Qwen-Omni (understanding and speech output)](#qwen-omni-understanding-and-speech-output)
    - [Real-Time Live Translation (Qwen-Livetranslate-Realtime)](#real-time-live-translation-qwen-livetranslate-realtime)
    - [Non-realtime translation (qwen3-livetranslate-flash)](#non-realtime-translation-qwen3-livetranslate-flash)
  - [Decision Model (System One)](#decision-model-system-one) - decision-model. For classification, yes/no judgement and scoring with a single forward pass, without generating text
  - [Omni-Modal Translation (Qwen-MT-Uni)](#omni-modal-translation-qwen-mt-uni) - qwen-mt-uni. For translating texts, documents, images and audio
- [Model Inference](#model-inference) - Throughput reservation, batch inference and model deployment
  - [Throughput Reservation](#throughput-reservation) - Buy input and output throughput for a model under its own model code: capacity instances, scaling, renewal, release and the overflow strategy
  - [Batch](#batch)
    - [Upload File and Create Batch Job](#upload-file-and-create-batch-job)
    - [Poll for Completion and Get Results](#poll-for-completion-and-get-results)
    - [List and Cancel Batches](#list-and-cancel-batches)
    - [Cleanup](#cleanup)
  - [Model Deployment](#model-deployment) - Publish a model as an online service: the catalog of deployable models, the model unit, LoRA, preset and dedicated throughput plans, scale, rate limits, stop, start and delete
- [Model Training](#model-training) - Fine-tune, compress and import models, and manage their checkpoints
  - [Fine-Tuning](#fine-tuning) - Create and manage fine-tune jobs of the text, image, video and speech models: datasets, hyper parameters, training log, cancel and delete
  - [Checkpoints](#checkpoints) - The checkpoints of a fine-tune job: list them, export one as a deployable model, read the validation previews of the image and video models
  - [Model Compression](#model-compression) - Compress a full parameter tuned model by quantization: the templates, the job and its log, cancel and delete
  - [Model Import](#model-import) - Import a LoRA model stored in OSS, to deploy it like a fine-tuned one
- [Application Call](#application-call)
- [Model Management](#model-management) - Query the model list, and configure the rate limits and the permissions
  - [Model List](#model-list) - Query the models of Bailian: capabilities, modalities, features, prices and token limits
  - [Model Rate Limits](#model-rate-limits)
  - [Model Permissions](#model-permissions)
- [Temporary API Key](#temporary-api-key) - A short-lived key for calling the models from an untrusted environment (browser, mobile app) without exposing the permanent key
- [Async Task Callback (EventBridge)](#async-task-callback-eventbridge) - Receive the `dashscope:System:AsyncTaskFinish` event on an HTTP callback url instead of polling a task

## Model Calls

<!-- Anchors of the headings that were renamed or split when the outline was aligned with the Bailian docs, kept so that existing links keep working -->
<a id="text-generation"></a>
<a id="long-context-qwen-long"></a>

### Text Generation and Visual Understanding

Use `dashScopeClient.GetTextCompletionAsync` and `dashScopeClient.GetTextCompletionStreamAsync()` to access text generation APIs.

Common models: `qwen3.7-max` (`qwen-plus` and `qwen-max` are served until they retire on 2027-03-01).

The text generation API serves `qwen3.7-max` and the third-party models (deepseek, glm ...) among the current models. The newer qwen models - `qwen3.7-plus`, `qwen3.7-flash`, `qwen3.8-flash`, `qwen3.8-max`, `qwen4-max` - answer it with `400 InvalidParameter: url error`: they are served by the multimodal generation API (`GetMultimodalGenerationAsync` / `GetMultimodalGenerationStreamAsync` with `MultimodalMessage` / `MultimodalParameters`, see [Image and Video Understanding](#image-and-video-understanding)), which offers the same features (thinking, structured output, tool calling, web search). `AsChatClient()` of the `Microsoft.Extensions.AI` integration picks the endpoint by the model.

Basic example (see [Workspace and Region](#workspace-and-region) for client configuration):

```csharp
var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore);
var completion = await client.GetTextCompletionAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
    {
        Model = "qwen3.7-max",
        Input = new TextGenerationInput()
        {
            Messages = new List<TextChatMessage>()
            {
                TextChatMessage.System("You are a helpful assistant"),
                TextChatMessage.User("Who are you?")
            }
        },
        Parameters = new TextGenerationParameters() { ResultFormat = "message" }
    });
Console.WriteLine(completion.Output.Choices![0].Message.Content)
```

<a id="multimodal"></a>

#### Image and Video Understanding

Use `GetMultimodalGenerationAsync`/`GetMultimodalGenerationStreamAsync`
[Official Documentation](https://help.aliyun.com/zh/model-studio/multimodal)

##### Upload file for multimodal usage

You can upload file to get an oss link before multimodal usage.

```csharp
await using var video = File.OpenRead("sample.mp4");
var ossLink = await client.UploadTemporaryFileAsync("qwen3.7-plus", video, "sample.mp4");
Console.WriteLine($"File uploaded: {ossLink}");

var messages = new List<MultimodalMessage>();
messages.Add(
    MultimodalMessage.User(
    [
        MultimodalMessageContent.VideoContent(ossLink, fps: 2),
        // MultimodalMessageContent.VideoFrames(links),
        // MultimodalMessageContent.ImageContent(link)
        MultimodalMessageContent.TextContent("这段视频的内容是什么？")
    ]));
```

The form is posted to the file storage of DashScope, which authenticates it by the fields of the upload grant. The HTTP client that posts it carries no api key, like the one that follows the download links of `DownloadFileAsync`: `DashScopeClient` keeps one for all of its instances, and with ASP.NET Core it is the named client `Cnblogs.DashScope.FileStorage`.

###### Limit Upload Speed

You can limit the upload speed for all file upload APIs (`UploadTemporaryFileAsync`, `OpenAiCompatibleUploadFileAsync`, `UploadFilesAsync`) by setting `MaximumUploadSpeed`. The default value is `-1` (no limit).

Console application:

```csharp
var client = new DashScopeClient("your-api-key", region: DashScopeRegion.Singapore);
client.MaximumUploadSpeed = 1024 * 1024; // 1 MB/s
```

ASP.NET Core application (`appsettings.json`):

```json
{
    "DashScope": {
        "ApiKey": "your-api-key",
        "MaximumUploadSpeed": 1048576
    }
}
```

##### Image recognition/thinking

```csharp
var image = await File.ReadAllBytesAsync("Lenna.jpg");
var response = dashScopeClient.GetMultimodalGenerationStreamAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.7-plus",
        Input = new MultimodalInput()
        {
            Messages =
            [
                MultimodalMessage.User(
                [
                    MultimodalMessageContent.ImageContent(image, "image/jpeg"),
                    MultimodalMessageContent.TextContent("她是谁？")
                ])
            ]
        },
        Parameters =
            new MultimodalParameters
            {
                IncrementalOutput = true,
                // EnableThinking = true,
                VlHighResolutionImages = false
            }
    });

// output
var reasoning = false;
await foreach (var modelResponse in response)
{
    var choice = modelResponse.Output.Choices.FirstOrDefault();
    if (choice != null)
    {
        if (choice.FinishReason != "null")
        {
            break;
        }

        if (string.IsNullOrEmpty(choice.Message.ReasoningContent) == false)
        {
            if (reasoning == false)
            {
                reasoning = true;
                Console.WriteLine("<think>");
            }

            Console.Write(choice.Message.ReasoningContent);
            continue;
        }

        if (reasoning)
        {
            reasoning = false;
            Console.WriteLine("</think>");
        }

        Console.Write(choice.Message.Content[0].Text);
    }
}
```

#### Conversation

##### Quick Start

The key is maintaining a `TextChatMessage` array as conversation history.

```csharp
var messages = new List<TextChatMessage>();
messages.Add(TextChatMessage.System("You are a helpful assistant"));
while (true)
{
    Console.Write("User > ");
    var input = Console.ReadLine();
    if (string.IsNullOrEmpty(input))
    {
        Console.WriteLine("Using default input: Who are you?");
        input = "Who are you?";
    }

    messages.Add(TextChatMessage.User(input));
    var completion = await client.GetTextCompletionAsync(
        new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
        {
            Model = "qwen3.7-max",
            Input = new TextGenerationInput() { Messages = messages },
            Parameters = new TextGenerationParameters() { ResultFormat = "message" }
        });
    Console.WriteLine("Assistant > " + completion.Output.Choices![0].Message.Content);
    var usage = completion.Usage;
    if (usage != null)
    {
        Console.WriteLine($"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/total({usage.TotalTokens})");
    }

    messages.Add(TextChatMessage.Assistant(completion.Output.Choices[0].Message.Content));
}
```

#### Thinking Models

The model's thinking process is stored in a separate `ReasoningContent` property. When saving to conversation history, ignore it and only keep the model's reply `Content`.

Some models accept `EnableThinking` to control deep thinking, which can be set in `Parameters`.

```csharp
var messages = new List<TextChatMessage>();
messages.Add(TextChatMessage.System("You are a helpful assistant"));
while (true)
{
    Console.Write("User > ");
    var input = Console.ReadLine();
    if (string.IsNullOrEmpty(input))
    {
        Console.WriteLine("Please enter a user input.");
        return;
    }

    messages.Add(TextChatMessage.User(input));
    var completion = await client.GetTextCompletionAsync(
        new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
        {
            Model = "qwen3.7-max",
            Input = new TextGenerationInput() { Messages = messages },
            Parameters = new TextGenerationParameters() { ResultFormat = "message", EnableThinking = true }
        });
    Console.WriteLine("Reasoning > " + completion.Output.Choices![0].Message.ReasoningContent);
    Console.WriteLine("Assistant > " + completion.Output.Choices![0].Message.Content);
    var usage = completion.Usage;
    if (usage != null)
    {
        Console.WriteLine(
            $"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/reasoning({usage.OutputTokensDetails?.ReasoningTokens})/total({usage.TotalTokens})");
    }

    messages.Add(TextChatMessage.Assistant(completion.Output.Choices[0].Message.Content));
}
```

##### Streaming Output

```cs
var request = new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput() { Messages = messages },
    Parameters = new TextGenerationParameters()
    {
        ResultFormat = "message",
        EnableThinking = true,
        IncrementalOutput = true
    }
}
```

Use `client.GetTextCompletionStreamAsync` for streaming output. It's recommended to enable `IncrementalOutput` in `Parameters` for incremental output.

Incremental output:
> Example: ["I love","eating","apples"]

Non-incremental output:
> Example: ["I love","I love eating","I love eating apples"]

Streaming output returns an `IAsyncEnumerable`. Use `await foreach` to iterate, record incremental content, then save to conversation history.

var messages = new List<TextChatMessage>();
messages.Add(TextChatMessage.System("You are a helpful assistant"));
while (true)
{
    Console.Write("User > ");
    var input = Console.ReadLine();
    if (string.IsNullOrEmpty(input))
    {
        Console.WriteLine("Please enter a user input.");
        return;
    }

    messages.Add(TextChatMessage.User(input));
    var completion = client.GetTextCompletionStreamAsync(
        new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
        {
            Model = "qwen3.7-max",
            Input = new TextGenerationInput() { Messages = messages },
            Parameters = new TextGenerationParameters()
            {
                ResultFormat = "message",
                EnableThinking = true,
                IncrementalOutput = true
            }
        });
    var reply = new StringBuilder();
    var reasoning = false;
    TextGenerationTokenUsage? usage = null;
    await foreach (var chunk in completion)
    {
        var choice = chunk.Output.Choices![0];
        if (string.IsNullOrEmpty(choice.Message.ReasoningContent) == false)
        {
            // reasoning
            if (reasoning == false)
            {
                Console.Write("Reasoning > ");
                reasoning = true;
            }

            Console.Write(choice.Message.ReasoningContent);
            continue;
        }

        if (reasoning)
        {
            reasoning = false;
            Console.WriteLine();
            Console.Write("Assistant > ");
        }

        Console.Write(choice.Message.Content);
        reply.Append(choice.Message.Content);
        usage = chunk.Usage;
    }

    Console.WriteLine();
    messages.Add(TextChatMessage.Assistant(reply.ToString()));
    if (usage != null)
    {
        Console.WriteLine(
            $"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/reasoning({usage.OutputTokensDetails?.ReasoningTokens})/total({usage.TotalTokens})");
    }
}

##### Limiting Thinking Length

Use `ThinkingBudget` in `Parameters` to limit the model's thinking length.

```cs
const int budget = 10;
Console.WriteLine($"Set thinking budget to {budget} tokens");
var messages = new List<TextChatMessage>();
messages.Add(TextChatMessage.System("You are a helpful assistant"));
while (true)
{
    Console.Write("User > ");
    var input = Console.ReadLine();
    if (string.IsNullOrEmpty(input))
    {
        Console.WriteLine("Please enter a user input.");
        return;
    }

    messages.Add(TextChatMessage.User(input));
    var completion = client.GetTextCompletionStreamAsync(
        new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
        {
            Model = "qwen3.7-max",
            Input = new TextGenerationInput() { Messages = messages },
            Parameters = new TextGenerationParameters()
            {
                ResultFormat = "message",
                EnableThinking = true,
                ThinkingBudget = budget,
                IncrementalOutput = true
            }
        });
    var reply = new StringBuilder();
    var reasoning = false;
    TextGenerationTokenUsage? usage = null;
    await foreach (var chunk in completion)
    {
        var choice = chunk.Output.Choices![0];
        if (string.IsNullOrEmpty(choice.Message.ReasoningContent) == false)
        {
            // reasoning
            if (reasoning == false)
            {
                Console.Write("Reasoning > ");
                reasoning = true;
            }

            Console.Write(choice.Message.ReasoningContent);
            continue;
        }

        if (reasoning)
        {
            reasoning = false;
            Console.WriteLine();
            Console.Write("Assistant > ");
        }

        Console.Write(choice.Message.Content);
        reply.Append(choice.Message.Content);
        usage = chunk.Usage;
    }

    Console.WriteLine();
    messages.Add(TextChatMessage.Assistant(reply.ToString()));
    if (usage != null)
    {
        Console.WriteLine(
            $"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/reasoning({usage.OutputTokensDetails?.ReasoningTokens})/total({usage.TotalTokens})");
    }
}
```

#### Structured Output (JSON Output)

Set `ResponseFormat` (remarks: **not** `ResultFormat`) in `Parameters` to JSON to force JSON output.

```csharp
var request = new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput() { Messages = messages },
    Parameters = new TextGenerationParameters()
    {
        ResultFormat = "message",
        ResponseFormat = DashScopeResponseFormat.JsonObject,
        IncrementalOutput = true
    }
}
```

To make the model strictly follow a given JSON Schema, use `DashScopeResponseFormat.JsonSchema()` with a `DashScopeJsonSchema` (`Strict` is recommended to be `true`).

```csharp
var request = new ModelRequest<MultimodalInput, IMultimodalParameters>()
{
    Model = "qwen3.8-flash",
    Input = new MultimodalInput() { Messages = messages },
    Parameters = new MultimodalParameters()
    {
        ResponseFormat = DashScopeResponseFormat.JsonSchema(new DashScopeJsonSchema(
            "calculation",
            new JsonObject
            {
                ["type"] = "object",
                ["properties"] = new JsonObject
                {
                    ["result"] = new JsonObject { ["type"] = "number" }
                },
                ["required"] = new JsonArray("result"),
                ["additionalProperties"] = false
            },
            Strict: true))
    }
}
```

Notes on using `json_schema`:

- Only a few models support `json_schema` (e.g. qwen3.7/qwen3.8 series). Check the [structured output doc](https://docs.bailian.console.aliyun.com/zh/model-studio/qwen-structured-output) before using it, otherwise fall back to `json_object`.
- Among them, qwen3.7-plus / qwen3.7-flash and the qwen3.8 series are called via the multimodal API (`MultimodalParameters`), while qwen3.7-max is called via the text API (`TextGenerationParameters`): the endpoint does not follow the model version.
- Unlike `json_object`, `json_schema` does not require the prompt to contain the word "json".
- In the `IChatClient` (Microsoft.Extensions.AI) integration, when `ChatResponseFormat.ForJsonSchema(...)` is used: whitelisted models (qwen3.7/qwen3.8 series) are automatically mapped to `json_schema`; other models fall back to `json_object` (the schema is ignored). Set `AdditionalProperties["useJsonSchema"]` to `true`/`false` to force the mapping (similar to `useVl`), e.g. when a new model supports `json_schema` before the whitelist is updated. `ChatResponseFormat.Json` is always mapped to `json_object`.

#### Prefix Completion

Place the prefix to complete as an `assistant` message at the end of the `messages` array with `Partial` set to `true`. The model will complete the remaining content based on this prefix.

Deep thinking cannot be enabled in this mode.

The text generation API and the multimodal generation API (qwen3-vl series and the other [supported models](https://docs.bailian.console.aliyun.com/zh/model-studio/partial-mode)) both support the prefix completion.

Text generation:

```cs
var messages = new List<TextChatMessage>
{
    TextChatMessage.User("Complete following C# method."),
    TextChatMessage.Assistant("public int Fibonacci(int n)", partial: true)
};

var completion = client.GetTextCompletionStreamAsync(
new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput() { Messages = messages },
    Parameters = new TextGenerationParameters()
    {
        ResultFormat = "message",
        IncrementalOutput = true
    }
});
```

Multimodal generation, the prefix continues an output from an image input:

```cs
var messages = new List<MultimodalMessage>
{
    MultimodalMessage.User(
    [
        MultimodalMessageContent.ImageContent(
            "https://img.alicdn.com/imgextra/i3/O1CN01zFX2Bs1Q0f9pESgPC_!!6000000001914-2-tps-450-450.png"),
        MultimodalMessageContent.TextContent("我要发社交媒体，请帮我想一下文案。")
    ]),
    MultimodalMessage.Assistant(
        [MultimodalMessageContent.TextContent("今天发现了一家宝藏咖啡馆")],
        partial: true)
};

var completion = client.GetMultimodalGenerationStreamAsync(
new ModelRequest<MultimodalInput, IMultimodalParameters>()
{
    Model = "qwen3-vl-plus",
    Input = new MultimodalInput() { Messages = messages },
    Parameters = new MultimodalParameters() { IncrementalOutput = true }
});
```

#### Tool Calling

##### Function Calling

Provide available tools to the model via `Tools` in `Parameters`. The model returns messages with `ToolCall` properties to invoke tools.

After receiving the message, the server needs to call the corresponding tools and insert results as `Tool` role messages into the conversation history before making another request. The model will summarize the tool call results.

By default, the model calls tools once per turn. To enable multiple tool calls, enable `ParallelToolCalls` in `Parameters`.

```
var tools = new List<ToolDefinition>
{
    new(
        ToolTypes.Function,
        new FunctionDefinition(
            nameof(GetWeather),
            "Get current weather",
            new JsonSchemaBuilder().FromType<WeatherReportParameters>().Build()))
};

var request = new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput() { Messages = messages },
    Parameters = new TextGenerationParameters()
    {
        ResultFormat = "message",
        EnableThinking = true,
        IncrementalOutput = true,
        Tools = tools,
        ToolChoice = ToolChoice.AutoChoice,
        ParallelToolCalls = true // Model can call multiple tools at once
    }
}
```

##### Web Search

Controlled mainly through `EnableSearch` and `SearchOptions` in `Parameters`.

Example request:

```cs
var request = new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
{
    Model = "qwen3.7-max",
    Input = new TextGenerationInput() { Messages = messages },
    Parameters = new TextGenerationParameters()
    {
        ResultFormat = "message",
        EnableThinking = true,
        EnableSearch = true,
        SearchOptions = new SearchOptions()
        {
            SearchStrategy = "max", // max/turbo - controls number of search results
            EnableCitation = true,  // Add source citations to model reply
            CitationFormat = "[ref_<number>]", // Citation format
            EnableSource = true, // Return search source list in SearchInfo
            ForcedSearch = true, // Force model to search
            EnableSearchExtension = true, // Enable vertical domain search, results in SearchInfo.Extra
            PrependSearchResult = true // First packet contains only search results
        }
    }
};
```

##### Code Interpreter

**This capability is mutually exclusive with Function Call and cannot be used simultaneously.**

Use the `EnableCodeInterpreter` parameter in `Parameters` to allow the model to write code and call an internal code interpreter for calculations.

Example Request:

```csharp
var completion = client.GetTextCompletionStreamAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
    {
        Model = "qwen3.7-max",
        Input = new TextGenerationInput() { Messages = messages },
        Parameters = new TextGenerationParameters()
        {
            ResultFormat = "message",
            EnableThinking = true,
            EnableCodeInterpreter = true,
            IncrementalOutput = true
        }
    });
```

The code that model generated will be included in `chunk.Output.ToolInfo.CodeInterpreter`. The invocation process can be considered part of the reasoning process.

Full example,

```csharp
var messages = new List<TextChatMessage>();
const string input = "123的21次方是多少？";
Console.Write($"User > {input}");
messages.Add(TextChatMessage.User(input));
var completion = client.GetTextCompletionStreamAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>
    {
        Model = "qwen3.7-max",
        Input = new TextGenerationInput { Messages = messages },
        Parameters = new TextGenerationParameters
        {
            ResultFormat = "message",
            EnableThinking = true,
            EnableCodeInterpreter = true,
            IncrementalOutput = true
        }
    });
var reply = new StringBuilder();
var codeGenerated = false;
var reasoning = false;
TextGenerationTokenUsage? usage = null;
await foreach (var chunk in completion)
{
    var choice = chunk.Output.Choices![0];
    var tool = chunk.Output.ToolInfo?.FirstOrDefault();
    if (codeGenerated == false && tool?.CodeInterpreter != null)
    {
        Console.WriteLine($"Code > {tool.CodeInterpreter.Code}");
        codeGenerated = true;
    }

    if (string.IsNullOrEmpty(choice.Message.ReasoningContent) == false)
    {
        // reasoning
        if (reasoning == false)
        {
            Console.WriteLine();
            Console.Write("Reasoning > ");
            reasoning = true;
        }

        Console.Write(choice.Message.ReasoningContent);
        continue;
    }

    if (reasoning && string.IsNullOrEmpty(choice.Message.Content.Text) == false)
    {
        reasoning = false;
        Console.WriteLine();
        Console.Write("Assistant > ");
    }

    Console.Write(choice.Message.Content);
    reply.Append(choice.Message.Content);
    usage = chunk.Usage;
}

Console.WriteLine();
messages.Add(TextChatMessage.Assistant(reply.ToString()));
if (usage != null)
{
    Console.WriteLine(
        $"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/reasoning({usage.OutputTokensDetails?.ReasoningTokens})/plugins({usage.Plugins?.CodeInterpreter?.Count})/total({usage.TotalTokens})");
}

/*
User > 123的21次方是多少？
Reasoning > ... (the model decides to compute the number with the code interpreter)
Assistant > 123的21次方的精确结果是：
**77269364466549865653073473388030061522211723**
为了方便阅读，加上千位分隔符如下：
77,269,364,466,549,865,653,073,473,388,030,061,522,211,723
Usage: in(1036)/out(898)/reasoning(698)/plugins(1)/total(1934)
*/
```

##### PDF understanding

The models qwen4-max, qwen3.8-max, qwen3.8-flash, qwen3.8-27b and kimi-k3.1-pro read a PDF passed in a **user** message of the multimodal API, by a public url or as its bytes: at most 150 MB and 256 pages a file. Every page is parsed and billed (0.02 CNY a page in Beijing), the parsed text and images count as input tokens, and the number of parsed pages comes back in `usage.plugins.pdf_page_parser`.

```csharp
// by url
var messages = new List<MultimodalMessage>
{
    MultimodalMessage.User(
    [
        MultimodalMessageContent.FileContent("https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260616/qmycjl/1506.02640v5.pdf"),
        MultimodalMessageContent.TextContent("What is the title of this paper? One short sentence.")
    ])
};
var completion = await client.GetMultimodalGenerationAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.8-flash",
        Input = new MultimodalInput() { Messages = messages }
    });
Console.WriteLine(completion.Output.Choices[0].Message.Content[0].Text);
Console.WriteLine($"Parsed pages: {completion.Usage?.Plugins?.PdfPageParser?.Count}");

// by bytes: sent as a base64 data uri (a third larger than the file) with the name of the document
var report = await File.ReadAllBytesAsync("report.pdf");
messages[0] = MultimodalMessage.User(
[
    MultimodalMessageContent.FileContent(report, "report.pdf"),
    MultimodalMessageContent.TextContent("What is the release codename written in the document?")
]);
```

`FileContent` takes the `oss://` link of `UploadTemporaryFileAsync` as well, the SDK asks the service to resolve it. A `fileid://` id is no url for it (`file_url must be a valid HTTP or HTTPS URL`) and no other document is read (`Input file must be a valid PDF`): upload those with the purpose `file-extract` and pass the id to qwen-doc-turbo (or qwen-long until it retires on 2027-03-01) as `TextChatMessage.File`, see [Long Context (Qwen-doc-turbo)](#long-context-qwen-doc-turbo).

With `Microsoft.Extensions.AI` the chat client maps a `DataContent` of the media type `application/pdf` to the bytes form (its `Name` names the document, `document.pdf` when it has none) and a `UriContent` to the url form:

```csharp
var chatClient = dashScopeClient.AsChatClient("qwen3.8-flash");
var report = await DataContent.LoadFromAsync("report.pdf");
var response = await chatClient.GetResponseAsync(
    new ChatMessage(ChatRole.User, [report, new TextContent("What is the release codename written in the document?")]));
Console.WriteLine($"{response.Text} (parsed pages: {response.Usage?.AdditionalCounts.GetValueOrDefault("Plugins.PdfPageParser.Count")})");
```

##### Agents (Microsoft Agent Framework)

The `IChatClient` returned by `AsChatClient()` works with [Microsoft Agent Framework](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-agent-framework-overview) (`Microsoft.Agents.AI` NuGet package). The agent keeps the conversation history itself and passes the agent-level persona via `ChatOptions.Instructions`, which this SDK maps to a leading system message; tool calls are executed by the agent loop automatically.

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

var chatClient = dashScopeClient.AsChatClient("qwen3.7-plus");
var agent = new ChatClientAgent(
    chatClient,
    instructions: "你是智能助理，可以查询天气和当前时间，回答要简洁。",
    name: "assistant",
    tools: [AIFunctionFactory.Create(GetWeather), AIFunctionFactory.Create(GetNow)]);

// The session carries the conversation history across runs.
var session = await agent.CreateSessionAsync();
while (true)
{
    Console.Write("User > ");
    var input = Console.ReadLine();
    if (string.IsNullOrEmpty(input))
    {
        return;
    }

    var response = await agent.RunAsync(input, session);
    Console.WriteLine($"Assistant > {response.Text}");
}
```

See `sample/Cnblogs.DashScope.Sample/MsExtensionsAI/AgentExample.cs` for a runnable sample. If you prefer no extra dependency, `ChatOptions.Instructions` + tool messages (`FunctionCallContent`/`FunctionResultContent`) are enough to build a minimal agent loop by hand, see [Function Calling](#function-calling).

#### Specialized Models

##### Long Context (Qwen-doc-turbo)

Upload a document and ask questions about it: `qwen-doc-turbo` reads one hosted file per request (a context of 262,144 tokens), referenced as a system message with `TextChatMessage.File` right before the question. A leading system message keeps the model from taking the file for its instructions:

```csharp
var file = new FileInfo("test.txt");
var uploadedFile = await dashScopeClient.OpenAiCompatibleUploadFileAsync(file.OpenRead(), file.Name);
var messages = new List<TextChatMessage>
{
    TextChatMessage.System("You are a helpful assistant"),
    TextChatMessage.File(uploadedFile.Id),
    TextChatMessage.User("这篇文章讲了什么？")
};
var completion = await client.GetTextCompletionAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
    {
        Model = "qwen-doc-turbo",
        Input = new TextGenerationInput() { Messages = messages },
        Parameters = new TextGenerationParameters() { ResultFormat = "message" }
    });
Console.WriteLine(completion.Output.Choices![0].Message.Content);
// Cleanup
await dashScopeClient.OpenAiCompatibleDeleteFileAsync(uploadedFile.Id);
```

qwen-long took several hosted files in one request; it retires on 2027-03-01, and its recommended replacement qwen4-max does not read hosted files: it is called via the multimodal API, which takes a PDF passed inline instead (see [PDF understanding](#pdf-understanding)).

With `Microsoft.Extensions.AI`, pass the id of an uploaded file as a `HostedFileContent` and upload it with `AsHostedFileClient()`, see [Hosted files](#hosted-files).

`DownloadFileAsync` downloads the content of a stored file whatever its purpose: the result files of batch jobs come from `GET /compatible-mode/v1/files/{file_id}/content`, which serves no other file, every other file from the download link of its detail. `OpenAiCompatibleGetFileContentAsync` calls that content endpoint alone.

```csharp
await using var content = await dashScopeClient.DownloadFileAsync(uploadedFile.Id);
```

`DownloadFromUrlAsync` downloads any resource by the url the service answered, e.g. a generated image. The urls are signed, so the request is made by the HTTP client that carries no api key, the one `DownloadFileAsync` follows the download links with (the named client `Cnblogs.DashScope.FileStorage` with ASP.NET Core). The content comes back as a `DashScopeDownloadStream`, a stream that also tells the media type the response named:

```csharp
await using var image = await dashScopeClient.DownloadFromUrlAsync(response.Output.Choices[0].Message.Content[0].Image);
Console.WriteLine(image.MediaType); // image/png
await image.CopyToAsync(File.Create("image.png"));
```

##### PPT Generation (Qwen-doc-turbo)

Use `qwen-doc-turbo` with the PPT skill to generate a presentation from a document URL or prompt. Pass the document link via `TextChatMessage.DocUrl` and enable the PPT skill through `Parameters.Skill`.

- `DashScopeModelSkill.PptCreative` — generate a presentation in creative mode (no template required).
- `DashScopeModelSkill.PptGeneral(templateId)` — generate in general mode using the given template.

The model emits the slide storyboard in `ReasoningContent`, and the final reply `Content` contains a download URL for the generated `.pptx` file.

```csharp
var messages = new List<TextChatMessage>
{
    TextChatMessage.System("You are a helpful assistant"),
    TextChatMessage.DocUrl("生成一个ppt", ["https://example.com/product-manual.docx"]),
};
var completion = client.GetTextCompletionStreamAsync(
    new ModelRequest<TextGenerationInput, ITextGenerationParameters>()
    {
        Model = "qwen-doc-turbo",
        Input = new TextGenerationInput() { Messages = messages },
        Parameters = new TextGenerationParameters()
        {
            ResultFormat = "message",
            IncrementalOutput = true,
            Skill = [DashScopeModelSkill.PptCreative]
        }
    });
var reply = new StringBuilder();
var reasoning = false;
TextGenerationTokenUsage? usage = null;
await foreach (var chunk in completion)
{
    var choice = chunk.Output.Choices![0];
    if (string.IsNullOrEmpty(choice.Message.ReasoningContent) == false)
    {
        if (reasoning == false)
        {
            reasoning = true;
            Console.Write("Reasoning > ");
        }

        Console.Write(choice.Message.ReasoningContent);
        continue;
    }

    if (reasoning && string.IsNullOrEmpty(choice.Message.Content.Text) == false)
    {
        reasoning = false;
        Console.WriteLine();
        Console.Write("Assistant > ");
    }

    Console.Write(choice.Message.Content);
    reply.Append(choice.Message.Content);
    usage = chunk.Usage;
}

Console.WriteLine();
if (usage != null)
{
    Console.WriteLine($"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/total({usage.TotalTokens})");
}

// reply.ToString() contains the .pptx download URL
```

##### OCR

Base example of OCR

```csharp
// upload file
await using var tilted = File.OpenRead("tilted.png");
var ossLink = await client.UploadTemporaryFileAsync("qwen3.5-ocr", tilted, "tilted.jpg");
Console.WriteLine($"File uploaded: {ossLink}");
var messages = new List<MultimodalMessage>();
messages.Add(
    MultimodalMessage.User(
    [
        // set enableRotate to true if your source image is tilted.
        MultimodalMessageContent.ImageContent(ossLink, enableRotate: true),
    ]));
var completion = client.GetMultimodalGenerationStreamAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.5-ocr",
        Input = new MultimodalInput() { Messages = messages },
        Parameters = new MultimodalParameters()
        {
            IncrementalOutput = true,
        }
    });
var reply = new StringBuilder();
var first = false;
MultimodalTokenUsage? usage = null;
await foreach (var chunk in completion)
{
    var choice = chunk.Output.Choices[0];
    if (first)
    {
        first = false;
        Console.Write("Assistant > ");
    }

    if (choice.Message.Content.Count == 0)
    {
        continue;
    }

    Console.Write(choice.Message.Content[0].Text);
    reply.Append(choice.Message.Content[0].Text);
    usage = chunk.Usage;
}

Console.WriteLine();
messages.Add(MultimodalMessage.Assistant([MultimodalMessageContent.TextContent(reply.ToString())]));
if (usage != null)
{
    Console.WriteLine(
        $"Usage: in({usage.InputTokens})/out({usage.OutputTokens})/image({usage.ImageTokens})/total({usage.TotalTokens})");
}
```

###### Advanced Recognition

When using this task, do not enable streaming. Otherwise, `completion.Output.Choices[0].Message.Content[0].OcrResult.WordsInfo` will be `null`.

In addition to the standard text content, this task also returns the coordinates of the text.

To call this built-in task, set `Parameters.OcrOptions.Task` to `advanced_recognition`. No additional prompt is required.

![](sample/Cnblogs.DashScope.Sample/tilted.png)

```csharp
var messages = new List<MultimodalMessage>();
messages.Add(
    MultimodalMessage.User(
    [
        MultimodalMessageContent.ImageContent(ossLink),
    ]));
var completion = client.GetMultimodalGenerationAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.5-ocr",
        Input = new MultimodalInput() { Messages = messages },
        Parameters = new MultimodalParameters()
        {
            OcrOptions = new MultimodalOcrOptions()
            {
                Task = "advanced_recognition"
            }
        }
    });
```

Output usage:

```csharp
Console.WriteLine("Text:");
Console.WriteLine(completion.Output.Choices[0].Message.Content[0].Text);
Console.WriteLine("WordsInfo:");
foreach (var info in completion.Output.Choices[0].Message.Content[0].OcrResult!.WordsInfo!)
{
    var location = $"[{string.Join(',', info.Location)}]";
    var rect = $"[{string.Join(',', info.RotateRect)}]";
    Console.WriteLine(info.Text);
    Console.WriteLine($"Location: {location}");
    Console.WriteLine($"RotateRect: {rect}");
    Console.WriteLine();
}
```

Output:

````csharp
Text:
```json
[
        {"rotate_rect": [236, 254, 115, 299, 90], "text": "OpenAI 兼容"},
        {"rotate_rect": [646, 254, 115, 269, 90], "text": "DashScope"},
        {"rotate_rect": [236, 684, 115, 163, 90], "text": "Python"},
        {"rotate_rect": [492, 684, 115, 105, 90], "text": "Java"},
        {"rotate_rect": [712, 684, 115, 85, 90], "text": "curl"}
]
```
WordsInfo:
OpenAI 兼容
Location: [46,55,205,55,205,87,46,87]
RotateRect: [125,71,159,32,0]

DashScope
Location: [272,55,415,55,415,87,272,87]
RotateRect: [344,71,32,143,90]

Python
Location: [82,175,169,175,169,207,82,207]
RotateRect: [126,191,32,87,90]

Java
Location: [234,175,289,175,289,207,234,207]
RotateRect: [262,191,55,32,0]

curl
Location: [356,175,401,175,401,207,356,207]
RotateRect: [378,191,32,45,90]
````

###### Key Information Extraction

When using built-in tasks, it is not recommended to enable streaming; otherwise, `completion.Output.Choices[0].Message.Content[0].OcrResult.KvResult` will be `null`.

To invoke this built-in task, set `Parameters.OcrOptions.Task` to `key_information_extraction`. No additional text information needs to be provided.

You can customize the output JSON format via `Parameters.OcrOptions.TaskConfig.ResultSchema` (with a maximum of 3 levels of nesting). If left blank, all fields will be output by default.

For example, suppose we want to extract objects of the following type from an image (JSON property names should, as much as possible, be based on the text present in the image):

![](sample/Cnblogs.DashScope.Sample/receipt.jpg)

```csharp
internal class ReceiptModel()
{
    [JsonPropertyName("乘车日期")]
    public string? Date { get; init; }

    [JsonPropertyName("发票")]
    public ReceiptSerials? Serials { get; init; }
}

internal class ReceiptSerials
{
    [JsonPropertyName("发票代码")]
    public string? Code { get; init; }

    [JsonPropertyName("发票号码")]
    public string? Serial { get; init; }
}
```

Property could be `null` if model failed to extract value for it.
Example request:

```csharp
await using var file = File.OpenRead("receipt.jpg");
var ossLink = await client.UploadTemporaryFileAsync("qwen3.5-ocr", file, "receipt.jpg");
Console.WriteLine($"File uploaded: {ossLink}");
var messages =
    new List<MultimodalMessage> { MultimodalMessage.User([MultimodalMessageContent.ImageContent(ossLink)]) };
var completion = await client.GetMultimodalGenerationAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.5-ocr",
        Input = new MultimodalInput() { Messages = messages },
        Parameters = new MultimodalParameters()
        {
            OcrOptions = new MultimodalOcrOptions()
            {
                Task = "key_information_extraction",
                TaskConfig = new MultimodalOcrTaskConfig()
                {
                    ResultSchema = new Dictionary<string, object>()
                    {
                        {
                            "发票",
                            new Dictionary<string, string>()
                            {
                                { "发票代码", "提取图中的发票代码，通常为一组数字或字母组合" },
                                { "发票号码", "提取发票上的号码，通常由纯数字组成。" }
                            }
                        },
                        { "乘车日期", "对应图中乘车日期时间，格式为年-月-日，比如2025-03-05" }
                    }
                }
            }
        }
    });
```

Consume:

`KvResult` is `JsonElement`，you can deserialize it to any type you desire, or you could just use `Dictionary<string, JsonElement?>` .

````csharp
Console.WriteLine("Text:");
Console.WriteLine(completion.Output.Choices[0].Message.Content[0].Text);
Console.WriteLine("KvResults:");
var model = completion.Output.Choices[0].Message.Content[0].OcrResult!.KvResult?.Deserialize<ReceiptModel>();
Console.WriteLine($"Date: {model?.Date}");
Console.WriteLine($"Code: {model?.Serials?.Code}");
Console.WriteLine($"Serial: {model?.Serials?.Serial}");

/*
Text:
```json
{
    "乘车日期": "2013-06-29",
    "发票": {
        "发票代码": "221021325353",
        "发票号码": "10283819"
    }
}
```
KvResults:
Date: 2013-06-29
Code: 221021325353
Serial: 10283819
Usage: in(524)/out(65)/image(310)/total(589)
*/
````

###### Table Parsing

To invoke this built-in task, set `Parameters.OcrOptions.Task` to `table_parsing`. No additional text information needs to be provided.

This task will extract tables from images and return them in HTML format.

Example:

![](sample/Cnblogs.DashScope.Sample/table.jpg)

```csharp
await using var file = File.OpenRead("table.jpg");
var ossLink = await client.UploadTemporaryFileAsync("qwen3.5-ocr", file, "table.jpg");
Console.WriteLine($"File uploaded: {ossLink}");
var messages =
    new List<MultimodalMessage> { MultimodalMessage.User([MultimodalMessageContent.ImageContent(ossLink)]) };
var completion = await client.GetMultimodalGenerationAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.5-ocr",
        Input = new MultimodalInput { Messages = messages },
        Parameters = new MultimodalParameters()
        {
            OcrOptions = new MultimodalOcrOptions()
            {
                Task = "table_parsing",
            }
        }
    });

Console.WriteLine(completion.Output.Choices[0].Message.Content[0].Text);
```

Return value(Model would wrap the html code in a markdown code fence):

````markdown
```html
<table>
  <tr>
    <td>Record of test data</td>
  </tr>
  <tr>
    <td>Project name：2B</td>
    <td>Control No.CEPRI-D-JS1-JS-057-2022-003</td>
  </tr>
  <tr>
    <td>Case name</td>
    <td>Test No.3 Conductor rupture GL+GR(max angle)</td>
    <td>Last load grade：</td>
    <td>0%</td>
    <td>Current load grade：</td>
  </tr>
  <tr>
    <td>Measure</td>
    <td>Load point</td>
    <td>Load method</td>
    <td>Actual Load(%)</td>
    <td>Actual Load(kN)</td>
  </tr>
  <tr>
    <td>channel</td>
    <td>V1</td>
    <td>活载荷</td>
    <td>147.95</td>
    <td>0.815</td>
  </tr>
  <tr>
    <td>V03</td>
    <td>V2</td>
    <td>活载荷</td>
    <td>111.75</td>
    <td>0.615</td>
  </tr>
  <tr>
    <td>V04</td>
    <td>V3</td>
    <td>活载荷</td>
    <td>9.74</td>
    <td>1.007</td>
  </tr>
  <tr>
    <td>V05</td>
    <td>V4</td>
    <td>活载荷</td>
    <td>7.88</td>
    <td>0.814</td>
  </tr>
  <tr>
    <td>V06</td>
    <td>V5</td>
    <td>活载荷</td>
    <td>8.11</td>
    <td>0.780</td>
  </tr>
  <tr>
    <td>V07</td>
    <td>V6</td>
    <td>活载荷</td>
    <td>8.54</td>
    <td>0.815</td>
  </tr>
  <tr>
    <td>V08</td>
    <td>V7</td>
    <td>活载荷</td>
    <td>6.77</td>
    <td>0.700</td>
  </tr>
  <tr>
    <td>V09</td>
    <td>V8</td>
    <td>活载荷</td>
    <td>8.59</td>
    <td>0.888</td>
  </tr>
  <tr>
    <td>L01</td>
    <td>L1</td>
    <td>活载荷</td>
    <td>13.33</td>
    <td>3.089</td>
  </tr>
  <tr>
    <td>L02</td>
    <td>L2</td>
    <td>活载荷</td>
    <td>9.69</td>
    <td>2.247</td>
  </tr>
  <tr>
    <td>L03</td>
    <td>L3</td>
    <td></td>
    <td>2.96</td>
    <td>1.480</td>
  </tr>
  <tr>
    <td>L04</td>
    <td>L4</td>
    <td></td>
    <td>3.40</td>
    <td>1.700</td>
  </tr>
  <tr>
    <td>L05</td>
    <td>L5</td>
    <td></td>
    <td>2.45</td>
    <td>1.224</td>
  </tr>
  <tr>
    <td>L06</td>
    <td>L6</td>
    <td></td>
    <td>2.01</td>
    <td>1.006</td>
  </tr>
  <tr>
    <td>L07</td>
    <td>L7</td>
    <td></td>
    <td>2.38</td>
    <td>1.192</td>
  </tr>
  <tr>
    <td>L08</td>
    <td>L8</td>
    <td></td>
    <td>2.10</td>
    <td>1.050</td>
  </tr>
  <tr>
    <td>T01</td>
    <td>T1</td>
    <td>活载荷</td>
    <td>25.29</td>
    <td>3.073</td>
  </tr>
  <tr>
    <td>T02</td>
    <td>T2</td>
    <td>活载荷</td>
    <td>27.39</td>
    <td>3.327</td>
  </tr>
  <tr>
    <td>T03</td>
    <td>T3</td>
    <td>活载荷</td>
    <td>8.03</td>
    <td>2.543</td>
  </tr>
  <tr>
    <td>T04</td>
    <td>T4</td>
    <td>活载荷</td>
    <td>11.19</td>
    <td>3.542</td>
  </tr>
  <tr>
    <td>T05</td>
    <td>T5</td>
    <td>活载荷</td>
    <td>11.34</td>
    <td>3.592</td>
  </tr>
  <tr>
    <td>T06</td>
    <td>T6</td>
    <td>活载荷</td>
    <td>16.47</td>
    <td>5.217</td>
  </tr>
  <tr>
    <td>T07</td>
    <td>T7</td>
    <td>活载荷</td>
    <td>11.05</td>
    <td>3.498</td>
  </tr>
  <tr>
    <td>T08</td>
    <td>T8</td>
    <td>活载荷</td>
    <td>8.66</td>
    <td>2.743</td>
  </tr>
  <tr>
    <td>T09</td>
    <td>WT1</td>
    <td>活载荷</td>
    <td>36.56</td>
    <td>2.365</td>
  </tr>
  <tr>
    <td>T10</td>
    <td>WT2</td>
    <td>活载荷</td>
    <td>24.55</td>
    <td>2.853</td>
  </tr>
  <tr>
    <td>T11</td>
    <td>WT3</td>
    <td>活载荷</td>
    <td>38.06</td>
    <td>4.784</td>
  </tr>
  <tr>
    <td>T12</td>
    <td>WT4</td>
    <td>活载荷</td>
    <td>37.70</td>
    <td>5.030</td>
  </tr>
  <tr>
    <td>T13</td>
    <td>WT5</td>
    <td>活载荷</td>
    <td>30.48</td>
    <td>4.524</td>
  </tr>
</table>
```
````

###### Document Parsing

To invoke this built-in task, set `Parameters.OcrOptions.Task` to `document_parsing`. No additional text information needs to be provided.

This task read images(usually scanned PDF) and return them in LaTeX format.

Example:

![](sample/Cnblogs.DashScope.Sample/scanned.jpg)

```csharp
await using var file = File.OpenRead("scanned.jpg");
var ossLink = await client.UploadTemporaryFileAsync("qwen3.5-ocr", file, "scanned.jpg");
Console.WriteLine($"File uploaded: {ossLink}");
var messages =
    new List<MultimodalMessage> { MultimodalMessage.User([MultimodalMessageContent.ImageContent(ossLink)]) };
var completion = await client.GetMultimodalGenerationAsync(
    new ModelRequest<MultimodalInput, IMultimodalParameters>()
    {
        Model = "qwen3.5-ocr",
        Input = new MultimodalInput { Messages = messages },
        Parameters = new MultimodalParameters()
        {
            OcrOptions = new MultimodalOcrOptions()
            {
                Task = "document_parsing",
            }
        }
    });
```

Returns:

````markdown
```latex
\section*{Qwen2-VL: Enhancing Vision-Language Model's Perception of the World at Any Resolution}

Peng Wang* \quad Shuai Bai* \quad Sinan Tan* \quad Shijie Wang* \quad Zhihao Fan* \quad Jinze Bai*? \\
Keqin Chen \quad Xuejing Liu \quad Jialin Wang \quad Wenbin Ge \quad Yang Fan \quad Kai Dang \quad Mengfei Du \\
Xuancheng Ren \quad Rui Men \quad Dayiheng Liu \quad Chang Zhou \quad Jingren Zhou \quad Junyang Lin*? \\
Qwen Team \quad Alibaba Group

\begin{abstract}
We present the Qwen2-VL Series, an advanced upgrade of the previous Qwen-VL models that redefines the conventional predetermined-resolution approach in visual processing. Qwen2-VL introduces the Naive Dynamic Resolution mechanism, which enables the model to dynamically process images of varying resolutions into different numbers of visual tokens. This approach allows the model to generate more efficient and accurate visual representations, closely aligning with human perceptual processes. The model also integrates Multimodal Rotary Position Embedding (M-RoPE), facilitating the effective fusion of positional information across text, images, and videos. We employ a unified paradigm for processing both images and videos, enhancing the mo