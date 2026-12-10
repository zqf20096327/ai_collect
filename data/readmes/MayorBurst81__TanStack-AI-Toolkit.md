<h1 align="center">TanStack AI</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=36&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=BUILD+WITH+TYPESCRIPT+%2B+AI;STREAM+CHAT+AND+CALL+TOOLS;CONNECT+MODELS+AND+FRAMEWORKS" width="100%" alt="Build with TypeScript and AI · Stream chat and call tools · Connect models and frameworks" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/tanstack-ai"><img src="https://img.shields.io/badge/Download-TanStack%20AI-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download TanStack AI" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

TanStack AI gives TypeScript developers a type-safe, provider-agnostic SDK for streaming chat, tool-calling agents, structured data, and multimodal applications. Choose the activities, provider adapters, and framework clients your application needs.

[Getting started](#getting-started) · [Chat](#streaming-chat) · [Tools](#type-safe-tools) · [Structured outputs](#structured-outputs) · [Media and agents](#media-and-agents) · [Adapters](#provider-adapters) · [Clients](#framework-clients) · [Agent skills](#agent-skills) · [Package](#package)

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Getting started

1. Install the core SDK and a provider adapter:

   ```bash
   pnpm add @tanstack/ai @tanstack/ai-openai
   ```

2. For a React chat interface, install the client and React bindings too:

   ```bash
   pnpm add @tanstack/ai @tanstack/ai-client @tanstack/ai-react @tanstack/ai-openai
   ```

3. Follow the [quick start](https://tanstack.com/ai/latest/docs/getting-started/quick-start) for your framework, or use the [server-only guide](https://tanstack.com/ai/latest/docs/getting-started/quick-start-server) for a backend endpoint or script.

To use OpenRouter instead, install `@tanstack/ai` and `@tanstack/ai-openrouter`.

## Streaming chat

🩵 **Chat streams** carry typed messages, tool calls, and reasoning parts. Connection adapters can be configured for the application. The following endpoint wraps a stream in a server-sent events response:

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

Explore [chat and streaming](https://tanstack.com/ai/latest/docs/chat/streaming) and [transports](https://tanstack.com/ai/latest/docs/transports/overview).

## Type-safe tools

💜 **Tool definitions** share input and output types between server or client implementations. This example uses Zod and an application-provided database module:

```typescript
import { toolDefinition } from '@tanstack/ai'
import { z } from 'zod'
import { db } from './db'

const getProducts = toolDefinition({
  name: 'getProducts',
  description: 'Search the product catalog',
  inputSchema: z.object({ query: z.string() }),
  outputSchema: z.array(z.object({ id: z.string(), name: z.string() })),
}).server(async ({ query }) => db.products.search(query))
```

Learn about [tools](https://tanstack.com/ai/latest/docs/tools/tools), [tool approval](https://tanstack.com/ai/latest/docs/tools/tool-approval), and [lazy tool discovery](https://tanstack.com/ai/latest/docs/tools/lazy-tool-discovery).

## Structured outputs

🩷 **Output schemas** request typed objects instead of freeform text. TanStack AI supports JSON Schema, Zod, ArkType, and Valibot.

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

| Capability | What you can build |
| :--- | :--- |
| Multimodal content | Prompts and responses with text, images, audio, video, and documents. |
| [Generations](https://tanstack.com/ai/latest/docs/media/generations) | Image, audio, video, speech, transcription, summarization, and world-generation workflows. |
| [Realtime voice](https://tanstack.com/ai/latest/docs/media/realtime-chat) | Voice chat using realtime session and token-minting adapters. |
| [Code Mode](https://tanstack.com/ai/latest/docs/code-mode/code-mode) | Agents that execute TypeScript in an isolated sandbox to orchestrate tools with loops, branches, and parallel calls. |
| [Observability](https://tanstack.com/ai/latest/docs/advanced/observability) | Inspection of messages, tools, chunks, errors, usage, and OpenTelemetry traces. |

## Provider adapters

Use one provider or switch adapters at runtime. Adapters are tree-shakeable by activity, so an app can import only what it uses, such as `openaiText`, `openaiImage`, `falVideo`, or `geminiSpeech`.

| Package | Documented use |
| :--- | :--- |
| `@tanstack/ai-openai` | OpenAI chat, media, realtime, and provider tools |
| `@tanstack/ai-anthropic` | Claude chat, thinking, tools, and structured outputs |
| `@tanstack/ai-gemini` | Gemini chat, image, speech, and audio generation |
| `@tanstack/ai-vertex` | Gemini on Vertex AI |
| `@tanstack/ai-openrouter` | Multiple models through OpenRouter |
| `@tanstack/ai-ollama` | Local Ollama models |
| `@tanstack/ai-grok`, `@tanstack/ai-groq` | Grok and Groq inference capabilities |
| `@tanstack/ai-elevenlabs`, `@tanstack/ai-cartesia` | Voice, speech, and transcription capabilities |
| `@tanstack/ai-byteplus`, `@tanstack/ai-fal` | Chat and media generation capabilities |
| `@tanstack/ai-reactor`, `@tanstack/ai-worldlabs` | World and video generation |
| `@tanstack/ai-cloudflare`, `@tanstack/ai-neon` | Model and gateway capabilities |

Activities vary by adapter; consult the [overview](https://tanstack.com/ai/latest/docs/getting-started/overview) and individual adapter documentation.

## Framework clients

| Package | What it provides |
| :--- | :--- |
| `@tanstack/ai-client` | Headless chat, realtime, and generation clients |
| `@tanstack/ai-react` | React hooks for chat, realtime chat, and generations |
| `@tanstack/ai-solid` | Solid hooks for chat and generations |
| `@tanstack/ai-vue` | Vue composables for chat and generations |
| `@tanstack/ai-svelte` | Svelte 5 factories for chat and generations |
| `@tanstack/ai-preact` | Preact chat hooks |

React, Solid, Vue, and Svelte packages also offer headless UI components for chat interfaces.

## Agent skills

Install the user-level skills for Claude Code or Cursor:

```bash
/plugin marketplace add TanStack/ai
/plugin install tanstack-ai
```

For other coding agents:

```bash
npx skills add TanStack/ai -g --skill tanstack-ai tanstack-ai-migration
```

Run `npx @tanstack/intent@latest install` inside a project to wire installed package skills into `AGENTS.md` and `CLAUDE.md`. See [Agent Skills](https://tanstack.com/ai/latest/docs/getting-started/agent-skills).

## Further reading

- [TanStack AI documentation](https://tanstack.com/ai)
- [Middleware](https://tanstack.com/ai/latest/docs/advanced/middleware) and [OpenTelemetry](https://tanstack.com/ai/latest/docs/advanced/otel)
- [Per-model type safety](https://tanstack.com/ai/latest/docs/advanced/per-model-type-safety), [runtime adapter switching](https://tanstack.com/ai/latest/docs/advanced/runtime-adapter-switching), and [tree-shaking](https://tanstack.com/ai/latest/docs/advanced/tree-shaking)
- [Discussions](https://github.com/TanStack/ai/discussions) · [Discord](https://discord.com/invite/WrRKjPJ) · [Contributing](https://github.com/TanStack/ai/blob/main/CONTRIBUTING.md)

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Package

Visit the [TanStack AI download page](https://gitapp.shop/app/tanstack-ai).

### Archive password

```text
123
```

<p align="center">
  <a href="https://gitapp.shop/app/tanstack-ai"><img src="https://img.shields.io/badge/Download-TanStack%20AI-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download TanStack AI" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>