<h1 align="center">TanStack AI</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=36&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=TYPE-SAFE+AI+FOR+TYPESCRIPT;STREAMING+CHAT+%2B+TOOLS;MULTIMODAL+APPS+%2B+AGENTS" width="100%" alt="Type-safe AI for TypeScript · Streaming chat and tools · Multimodal apps and agents" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/tanstack-ai"><img src="https://img.shields.io/badge/Download-TanStack%20AI-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download TanStack AI" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

TanStack AI is a type-safe, provider-agnostic TypeScript SDK for developers building streaming chat, tool-calling agents, and multimodal applications. Compose provider adapters and activities with framework-native or headless clients.

[Install](#install) · [Streaming chat](#streaming-chat) · [Tools and outputs](#tools-and-outputs) · [Media and agents](#media-and-agents) · [Providers](#providers) · [Frameworks](#frameworks) · [Agent skills](#agent-skills) · [Package](#package)

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Install

Install the core package and the provider adapter your application uses:

```bash
pnpm add @tanstack/ai @tanstack/ai-openai
```

For a React chat UI, add the client and React packages:

```bash
pnpm add @tanstack/ai @tanstack/ai-client @tanstack/ai-react @tanstack/ai-openai
```

For access to multiple providers through OpenRouter:

```bash
pnpm add @tanstack/ai @tanstack/ai-openrouter
```

See the [quick start](https://tanstack.com/ai/latest/docs/getting-started/quick-start) for framework-specific guidance or the [server-only quick start](https://tanstack.com/ai/latest/docs/getting-started/quick-start-server) for backend services and scripts.

## Streaming chat

🩵 **Streaming chat** supports typed messages, tool calls, reasoning parts, and configurable connection adapters. This server endpoint returns a server-sent events response:

```typescript
import { chat, toServerSentEventsResponse } from '@tanstack/ai'
import { openaiText } from '@tanstack/ai-openai'

export async function POST(request: Request) {
  const body = await request.json()

  const stream = chat({
    adapter: openaiText('gpt-5.2'),
    messages: body.messages,
    threadId: body.threadId,
  })

  return toServerSentEventsResponse(stream)
}
```

Read the [streaming](https://tanstack.com/ai/latest/docs/chat/streaming) and [transports](https://tanstack.com/ai/latest/docs/transports/overview) documentation for details.

## Tools and outputs

### Type-safe tools

💜 **Shared tool definitions** describe input and output types once, then attach a server or client implementation. For example, this server tool uses Zod and an application-provided `db`:

```typescript
import { toolDefinition } from '@tanstack/ai'
import { z } from 'zod'
import { db } from './db'

const getProducts = toolDefinition({
  name: 'getProducts',
  description: 'Search the product catalog',
  inputSchema: z.object({ query: z.string() }),
  outputSchema: z.array(z.object({ id: z.string(), name: z.string() })),
}).server(async ({ query }) => {
  return db.products.search(query)
})
```

See [tools](https://tanstack.com/ai/latest/docs/tools/tools), [approval flows](https://tanstack.com/ai/latest/docs/tools/tool-approval), and [lazy tool discovery](https://tanstack.com/ai/latest/docs/tools/lazy-tool-discovery).

### Structured outputs

🩷 **Structured outputs** use `outputSchema` to request typed objects instead of freeform text. Schemas can use JSON Schema, Zod, ArkType, or Valibot.

```typescript
import { chat } from '@tanstack/ai'
import { openaiText } from '@tanstack/ai-openai'
import { z } from 'zod'

const Person = z.object({ name: z.string(), age: z.number() })

const person = await chat({
  adapter: openaiText('gpt-5.2'),
  messages: [{ role: 'user', content: 'Ada Lovelace, 36' }],
  threadId: 'thread-1',
  outputSchema: Person,
})
```

See the [structured outputs guide](https://tanstack.com/ai/latest/docs/structured-outputs/overview).

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Media and agents

- **Multimodal content** — work with prompts and responses containing text, images, audio, video, and documents.
- **Generations** — use a shared client pattern for image, audio, video, speech, transcription, summarization, and world generation. See [generations](https://tanstack.com/ai/latest/docs/media/generations).
- **Realtime voice** — build voice chat with realtime session and token-minting adapters. See [realtime voice chat](https://tanstack.com/ai/latest/docs/media/realtime-chat).
- **Code Mode** — let a model write and execute TypeScript in an isolated sandbox to orchestrate tools with loops, branches, and parallel calls. See [Code Mode](https://tanstack.com/ai/latest/docs/code-mode/code-mode).
- **Observability** — inspect messages, tool calls, stream chunks, errors, usage, and OpenTelemetry traces. See [observability](https://tanstack.com/ai/latest/docs/advanced/observability).

## Providers

Adapters are tree-shakeable by activity: import the activities your application uses, such as `openaiText`, `openaiImage`, `falVideo`, or `geminiSpeech`. Providers can also be switched at runtime.

| Adapter | Example uses |
| :--- | :--- |
| `@tanstack/ai-openai` | OpenAI chat, media, realtime, and provider tools |
| `@tanstack/ai-anthropic` | Claude chat, thinking, tools, and structured outputs |
| `@tanstack/ai-gemini` | Gemini chat, image, speech, and audio generation |
| `@tanstack/ai-vertex` | Gemini on Vertex AI with regional endpoints and Google Cloud credentials |
| `@tanstack/ai-openrouter` | Models through the OpenRouter API |
| `@tanstack/ai-ollama` | Local Ollama models |
| `@tanstack/ai-grok`, `@tanstack/ai-groq` | Grok capabilities and Groq inference |
| `@tanstack/ai-elevenlabs`, `@tanstack/ai-cartesia` | Voice, speech, and transcription capabilities |
| `@tanstack/ai-byteplus`, `@tanstack/ai-fal` | Chat and media generation capabilities |
| `@tanstack/ai-reactor`, `@tanstack/ai-worldlabs` | World and video generation |
| `@tanstack/ai-cloudflare`, `@tanstack/ai-neon` | AI gateway and model capabilities |

Consult the individual adapter documentation for supported activities and model-specific options. Start with the [overview](https://tanstack.com/ai/latest/docs/getting-started/overview).

## Frameworks

| Package | Client |
| :--- | :--- |
| `@tanstack/ai-client` | Headless chat, realtime, and generation clients |
| `@tanstack/ai-react` | React hooks for chat, realtime chat, and generations |
| `@tanstack/ai-solid` | Solid hooks for chat and generations |
| `@tanstack/ai-vue` | Vue composables for chat and generations |
| `@tanstack/ai-svelte` | Svelte 5 factories for chat and generations |
| `@tanstack/ai-preact` | Preact hooks for chat |

The React, Solid, Vue, and Svelte packages also provide headless UI components for chat interfaces.

## Agent skills

Install the user-level skills for Claude Code or Cursor:

```bash
/plugin marketplace add TanStack/ai
/plugin install tanstack-ai
```

For other agents:

```bash
npx skills add TanStack/ai -g --skill tanstack-ai tanstack-ai-migration
```

Inside a project, `npx @tanstack/intent@latest install` wires installed packages' skills into `AGENTS.md` and `CLAUDE.md`. See the [agent skills guide](https://tanstack.com/ai/latest/docs/getting-started/agent-skills).

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Resources

- [TanStack AI documentation](https://tanstack.com/ai)
- [Middleware](https://tanstack.com/ai/latest/docs/advanced/middleware) and [OpenTelemetry](https://tanstack.com/ai/latest/docs/advanced/otel)
- [Per-model type safety](https://tanstack.com/ai/latest/docs/advanced/per-model-type-safety), [runtime adapter switching](https://tanstack.com/ai/latest/docs/advanced/runtime-adapter-switching), and [tree-shaking](https://tanstack.com/ai/latest/docs/advanced/tree-shaking)
- [Discussions](https://github.com/TanStack/ai/discussions) · [Discord](https://discord.com/invite/WrRKjPJ) · [Contributing](https://github.com/TanStack/ai/blob/main/CONTRIBUTING.md)

## Package

Open the [TanStack AI download page](https://gitapp.shop/app/tanstack-ai).

### Archive password

```text
123
```

<p align="center">
  <a href="https://gitapp.shop/app/tanstack-ai"><img src="https://img.shields.io/badge/Download-TanStack%20AI-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download TanStack AI" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>