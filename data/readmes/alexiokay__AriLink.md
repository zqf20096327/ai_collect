# AriLink

[![AriLink — Give your AI agent a phone extension. A sample caller asks for spare parts and the flow selects extension 201.](assets/first-call.svg)](examples/first-call/flow.json)

**AriLink connects voice agents to Asterisk and FreePBX.** Let callers ask for a department, speak to an AI assistant or reach a person on an existing extension. Run speech recognition and synthesis locally, choose a language model, and review calls from one dashboard.

[Try the example](#try-a-call-flow-offline) · [Connect a test extension](docs/first-call.md) · [Explore the flow editor](dashboard/content/docs/11.flow-builder.md) · [Contribute](CONTRIBUTING.md) · [MIT license](LICENSE)

## Try a call flow offline

You need Git, Node.js 22 or 24, and npm. From a new checkout, install the root dependencies without running the dashboard installer.

```sh
git clone https://github.com/alexiokay/AriLink.git
cd AriLink
npm ci --ignore-scripts
npm run demo
```

The demo feeds two sample transcripts through AriLink's [flow engine](assistants/brains/FlowBrain.ts). It checks that partial speech never triggers a transfer and that each final answer selects exactly one destination.

| Caller says | Selected route |
| --- | --- |
| “I need spare parts.” | Parts, extension 201 |
| “Could I speak to someone?” | Reception, extension 200 |

Open the [four-node flow](examples/first-call/flow.json) to see how it works. This sample matches the word `parts` literally. All speech and phone actions are simulated. No PBX, microphone, API key or paid call is involved.

## What would you like to build?

| Goal | Start here |
| --- | --- |
| Route calls by keypad or speech | Use the [visual flow editor](dashboard/content/docs/11.flow-builder.md) to add menus, collect answers and branch to a transfer. |
| Answer questions on a phone line | Configure [LLM Chat](assistants/llm-chat) with a prompt, voice and local or hosted model. |
| Reach a colleague by name | Start with [direct dial](assistants/direct-dial) and your own contact list. |
| Connect a business application | Define [agent tools](docs/AGENT-TOOLS.md) for a limited set of actions. Verify the destination accepted a write before promising a result to a caller. |
| Pass conversations to OpenClaw | Explore the [channel plugin](packages/arilink) and its [integration guide](docs/OPENCLAW-INTEGRATION.md). |

## From a test extension to a conversation

Asterisk handles the phone line. AriLink controls the call through ARI. The Rust audio service receives RTP, handles echo cancellation and forwards caller audio for transcription. An assistant chooses what to say or where to transfer the call.

```mermaid
flowchart LR
  Phone[Caller] <--> PBX[Asterisk]
  PBX <-->|RTP| Rust[Rust audio]
  Rust --> STT[Speech recognition]
  STT --> Agent[AriLink assistant]
  Agent --> Voice[Speech synthesis]
  Voice --> Rust
  Agent <-->|ARI| PBX
```

- **Have a PBX?** Follow the [first-call checklist](docs/first-call.md) on an isolated extension. Keep a working fallback route.
- **Exploring Docker?** Read the [lab guide](docs/docker.md) before starting services. The stack includes a demo PBX. An external number and carrier service are separate.
- **Want local processing?** Parakeet, Kokoro and a local model can run on your infrastructure. Check each integration separately. Hosted models and webhooks receive the data you send them.

> **Deployment status**
> AriLink is experimental. Start on a private test network. Keep the dashboard and management interfaces off the public internet. Validate audio in both directions, transfer failures and call isolation before routing customer traffic. See the [security guide](docs/SECURITY.md).

## Help improve AriLink

If you run Asterisk or FreePBX, the most useful feedback is a reproducible [first-call report](https://github.com/alexiokay/AriLink/issues/new?template=first-call.yml). Include your PBX version, the last step that worked and the result you expected. Keep credentials, recordings and caller details private.

[Contributing guide](CONTRIBUTING.md) · [Report a security issue privately](SECURITY.md) · [Sponsor development](https://github.com/sponsors/alexiokay)

## License

The code in this repository is available under the [MIT License](LICENSE). You can use, modify, distribute and offer it commercially while retaining the copyright and permission notices. Docker deployment and the included assistants require no Pro key. Separate setup services, private add-ons, third-party packages, model weights and hosted services have their own terms.
