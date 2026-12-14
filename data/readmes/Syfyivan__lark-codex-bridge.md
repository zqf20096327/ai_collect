# lark-codex-bridge (`kodama-suite`)

A zero-dependency Feishu/Lark ↔ local AI coding agent bridge (`Codex` / `Claude Code` / `Coco` / `Agent Gateway` / generic API), organized as a pnpm monorepo with its shared pet-event contract:

| Package | Name | What it is |
| --- | --- | --- |
| [`packages/bridge`](packages/bridge) | `@syfyivan/lark-codex-bridge` | Zero-dependency Feishu/Lark ↔ local-agent bridge. Runs headless; publishable to npm. |
| [`packages/shared`](packages/shared) | `@syfyivan/pet-contract` | The pet-event contract both sides agree on. |
| [`packages/kodama`](packages/kodama) | `kodama` *(legacy copy)* | Legacy workspace copy (`0.1.13`). Active standalone releases of the Live2D desktop pet live in [**`Syfyivan/kodama`**](https://github.com/Syfyivan/kodama). |

> **Looking for the Live2D desktop pet?** Use the actively maintained standalone repository: [**Syfyivan/kodama**](https://github.com/Syfyivan/kodama). This repository focuses on the headless bridge (`@syfyivan/lark-codex-bridge`) and shared wire contract (`@syfyivan/pet-contract`).

## How they relate

The bridge and the pet stay **independent processes**, linked over loopback HTTP/SSE:

```
 lark-codex-bridge ──①  GET /pet/events (SSE)  ──▶ kodama (agent-sync → reactions/growth)
   (127.0.0.1:8787) ──②  task/session details   ──▶ kodama (bridge-tasks panel)
                    ──③  PET_AUTOLAUNCH spawn    ──▶ kodama process
        both sides import the event vocabulary from @syfyivan/pet-contract ──┘
```

The monorepo exists so the wire contract lives in one place (`packages/shared`)
instead of being hand-duplicated in each repo. Each package still builds,
tests, deploys and publishes on its own — the bridge stays headless-friendly and
Kodama stays a standalone Electron app.

## Develop

```bash
pnpm install            # install all workspaces
pnpm check              # run each package's check
pnpm test               # run each package's tests
pnpm bridge             # start the bridge (packages/bridge)
pnpm kodama             # start the legacy workspace pet (packages/kodama)
```

Per-package docs: [bridge](packages/bridge/README.md) · [contract](packages/shared/README.md) · [standalone kodama](https://github.com/Syfyivan/kodama) · [legacy workspace kodama](packages/kodama/README.md).

## License

[MIT](LICENSE)
