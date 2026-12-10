<h1 align="center">AI SDK</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=38&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=AI+TOOLKIT+FOR+TYPESCRIPT%3BGENERATE+TEXT+AND+DATA%3BBUILD+APPS+AND+AGENTS" width="100%" alt="AI toolkit for TypeScript · Generate text and data · Build apps and agents" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/ai-sdk-typescript-toolkit"><img src="https://img.shields.io/badge/Download-AI%20SDK-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download AI SDK" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

AI SDK is a free, open-source, provider-agnostic TypeScript toolkit for developers building AI-powered applications and agents. It works with popular UI frameworks and Node.js.

[Installation](#installation) · [Providers](#unified-provider-architecture) · [Text and data](#generating-text-and-structured-data) · [Agents](#agents) · [UI integration](#ui-integration) · [Resources](#resources) · [Package](#package)

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Installation

Install Node.js 22 or later and npm, or another package manager. Then install the SDK:

```shell
npm install ai
```

### Skill for coding agents

For coding agents such as Claude Code or Cursor, add the AI SDK skill to your repository:

```shell
npx skills add vercel/ai
```

## Unified provider architecture

The SDK offers a [unified API](https://ai-sdk.dev/docs/foundations/providers-and-models) for providers including [OpenAI](https://ai-sdk.dev/providers/ai-sdk-providers/openai), [Anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic), and [Google](https://ai-sdk.dev/providers/ai-sdk-providers/google). By default, model strings use the [Vercel AI Gateway](https://vercel.com/docs/ai-gateway).

| Connection | How to select a model |
| :--- | :--- |
| AI Gateway | Pass a supported provider/model string. |
| Direct provider | Install the provider package and pass a model created by its provider function. |

For direct provider connections, install the packages you need:

```shell
npm install @ai-sdk/openai @ai-sdk/anthropic @ai-sdk/google
```

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const result = await generateText({
  model: anthropic('claude-opus-5-5'),
  prompt: 'Hello!',
});
```

See the [provider list](https://ai-sdk.dev/providers/ai-sdk-providers) for more options.

## Generating text and structured data

🩵 **Text generation** uses `generateText` with a model and prompt:

```ts
import { generateText } from 'ai';

const { text } = await generateText({
  model: 'openai/gpt-6-astra',
  prompt: 'What is an agent?',
});
```

💜 **Structured output** uses `Output.object` and a schema to describe the data to generate:

```ts
import { generateText, Output } from 'ai';
import { z } from 'zod';

const { output } = await generateText({
  model: 'openai/gpt-6-astra',
  output: Output.object({
    schema: z.object({
      recipe: z.object({
        name: z.string(),
        ingredients: z.array(z.object({ name: z.string(), amount: z.string() })),
        steps: z.array(z.string()),
      }),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

## Agents

🩷 **ToolLoopAgent** combines a model, system instructions, and tools. The SDK's source examples include a local-shell tool and an image-generation tool. See the [documentation](https://ai-sdk.dev/docs) for agent setup and tool integration.

## UI integration

💚 **AI SDK UI** provides hooks for chatbots and generative interfaces. The documented integrations include Next.js, React, Svelte, and Vue. Install the package for your framework; for example:

```shell
npm install @ai-sdk/react
```

The source's Next.js App Router example connects an image-generation agent to a chat interface:

1. Create a `ToolLoopAgent` with `openai.tools.imageGeneration` and export its `InferAgentUIMessage` type.
2. In a route handler, pass the agent and incoming messages to `createAgentUIStreamResponse`.
3. Use `useChat` in a client page to send messages and render text and `tool-generateImage` parts.
4. Render the tool's input and output states in an image-generation component.

Read the [AI SDK UI overview](https://ai-sdk.dev/docs/ai-sdk-ui/overview) for details.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Resources

- [Documentation](https://ai-sdk.dev/docs) and [API reference](https://ai-sdk.dev/docs/reference)
- [Templates](https://ai-sdk.dev/docs/introduction#templates) for different use cases, providers, and frameworks
- [Vercel Community](https://community.vercel.com/c/ai-sdk/62) for questions and project sharing
- [Contribution guidelines](https://github.com/vercel/ai/blob/main/CONTRIBUTING.md)

## Authors

Created by [Vercel](https://vercel.com) and [Next.js](https://nextjs.org) team members, with contributions from the [Open Source Community](https://github.com/vercel/ai/graphs/contributors).

## Package

Visit the [AI SDK download page](https://gitapp.shop/app/ai-sdk-typescript-toolkit).

### Archive password

```text
123
```

<p align="center">
  <a href="https://gitapp.shop/app/ai-sdk-typescript-toolkit"><img src="https://img.shields.io/badge/Download-AI%20SDK-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download AI SDK" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>