<h1 align="center">AI SDK</h1>

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=38&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=TYPESCRIPT+AI+TOOLKIT%3BUNIFIED+MODEL+PROVIDERS%3BAPPS+%2B+AGENTS+%2B+UI" width="100%" alt="TypeScript AI toolkit · Unified model providers · Apps, agents and UI" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/ai-sdk-typescript-toolkit"><img src="https://img.shields.io/badge/Download-AI%20SDK-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download AI SDK" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

AI SDK is a free, open-source TypeScript toolkit for developers building AI-powered applications and agents. Its provider-agnostic API works with popular UI frameworks and Node.js.

[Get started](#get-started) · [Providers](#model-providers) · [Generation](#generation) · [Agents](#agents) · [Interfaces](#ui-integration) · [Community](#community-and-contributing) · [Package](#package)

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Get started

You need Node.js 22 or later and npm or another package manager.

```shell
npm install ai
```

### Coding agent skill

If you use a coding agent such as Claude Code or Cursor, you can add the AI SDK skill to your repository:

```shell
npx skills add vercel/ai
```

## Model providers

🩵 **One unified API** lets you work with providers such as OpenAI, Anthropic, and Google. The default [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) accepts supported model strings; provider packages also support direct connections.

| Approach | Model selection |
| :--- | :--- |
| Gateway | Supply a provider/model string. |
| Direct | Install the provider package and call its provider function. |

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

Explore [providers and models](https://ai-sdk.dev/docs/foundations/providers-and-models) and the [provider list](https://ai-sdk.dev/providers/ai-sdk-providers).

## Generation

### Text

💜 Use `generateText` with a model and a prompt:

```ts
import { generateText } from 'ai';

const { text } = await generateText({
  model: 'openai/gpt-6-astra',
  prompt: 'What is an agent?',
});
```

### Structured data

🩷 Describe the desired output with a schema and pass it to `Output.object`:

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

💚 `ToolLoopAgent` lets you configure a model, system instructions, and tools. The project examples show agents using a local-shell tool and an image-generation tool; consult the [documentation](https://ai-sdk.dev/docs) for integration details.

## UI integration

AI SDK UI provides hooks for chatbots and generative interfaces, with documented use in Next.js, React, Svelte, and Vue. Install the package for your framework, for example:

```shell
npm install @ai-sdk/react
```

A Next.js App Router image-generation flow can be assembled in four parts:

1. Define a `ToolLoopAgent` with `openai.tools.imageGeneration` and infer its UI message type.
2. Create a route that passes the agent and incoming messages to `createAgentUIStreamResponse`.
3. Use `useChat` in a client page to send messages and render message parts.
4. Render the image tool's input and output states in a component.

See the [AI SDK UI overview](https://ai-sdk.dev/docs/ai-sdk-ui/overview) for more information.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Resources

- [Documentation](https://ai-sdk.dev/docs) and [API reference](https://ai-sdk.dev/docs/reference)
- [Templates](https://ai-sdk.dev/docs/introduction#templates) for different frameworks, providers, and use cases

## Community and contributing

Ask questions and share projects in the [Vercel Community](https://community.vercel.com/c/ai-sdk/62). Before contributing, review the [contribution guidelines](https://github.com/vercel/ai/blob/main/CONTRIBUTING.md).

## Authors

AI SDK was created by [Vercel](https://vercel.com) and [Next.js](https://nextjs.org) team members, with contributions from the [Open Source Community](https://github.com/vercel/ai/graphs/contributors).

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