<div align="center">

<img src="assets/logo.svg" width="112" alt="FirstSequence">

# FirstSequence · 第一序列

**One hunter · one target.** Self-hosted, hypothesis-driven autonomous penetration testing.

[![Release](https://img.shields.io/github/v/release/v-yun/FirstSequence?include_prereleases&label=release)](../../releases)
[![License](https://img.shields.io/badge/license-proprietary-%23b91c1c)](LICENSE)
[![Stars](https://img.shields.io/github/stars/v-yun/FirstSequence?style=flat)](../../stargazers)
[![Docker](https://img.shields.io/badge/docker-compose-2496ED?logo=docker&logoColor=fff)](docker-compose.yml)

[English](README.md) · [中文说明](#中文说明) · [User guide](docs/user-guide.md) · [使用手册](docs/user-guide.zh.md)

</div>

<img src="assets/demo.gif" alt="FirstSequence demo: switching the UI to English, opening the battle map, the situation board and a finding certificate" width="100%">

Give it a target and a business profile — what the business is, where the money and the data live, what you are authorized to test. A team of AI agents (**planner, executors, verifier, side auditor, reporter**) then builds the target model, seeds hypotheses, dispatches routes, proves real impact with reproducible evidence, and writes the findings. You watch it work on a battle map and can step in at any moment.

> **Binaries only.** The source is not published (see [`LICENSE`](LICENSE)). The program ships as a Docker image; nothing to build, no toolchain to install.

## Why it is different

- **Hypothesis-driven, not checklist-driven.** The planner first models the business (flows, trust boundaries, roles) and turns it into falsifiable hypotheses. Every route is the cheapest test of one hypothesis, ranked by value. You can switch this off and fall back to plain goal decomposition.
- **A finding is not a finding until it is proven.** "I am done" from an executor counts for nothing: a separate verifier model checks every acceptance item against the evidence, sends weak work back, and records negative facts when a hypothesis dies.
- **Guardrails are on by default.** Out-of-scope hosts are blocked *before* a command runs; DELETE requests to the target always go to human approval; the model cannot widen its own scope; a side audit watches for drift and off-scope behavior and hard-stops it.
- **No endgame, no claim.** It cannot declare completion while routes are unfinished or a finding has no horizontal / deeper follow-up.
- **Everything is traceable.** Each conclusion links back to the route, the tool output and the request/response pairs that produced it. Export a finding as docx with the evidence and screenshots embedded.
- **Chinese / English.** One button switches the whole UI; each task has a working language that the agents write in.

## Screens

| Battle map — what is running, what is queued, what was found | Situation board — goals, hypotheses, routes |
|---|---|
| <img src="assets/screenshots/en/battlemap.png" alt="Battle map"> | <img src="assets/screenshots/en/situation.png" alt="Situation board"> |

| Finding certificate — proof chain, evidence, PoC | Configuration — intercept rules |
|---|---|
| <img src="assets/screenshots/en/findings.png" alt="Finding certificate"> | <img src="assets/screenshots/en/config_intercept.png" alt="Intercept rules"> |

| 中文界面 — 作战图 | 中文界面 — 任务档案 |
|---|---|
| <img src="assets/screenshots/zh/battlemap.png" alt="作战图"> | <img src="assets/screenshots/zh/hypotheses.png" alt="任务档案"> |

## Deploy

You need Docker with Compose v2 and nothing else — the database comes with the compose file.

**On your machine**

```bash
git clone https://github.com/v-yun/FirstSequence.git
cd FirstSequence
cp .env.example .env          # set a database password; optionally add your model key
docker compose up -d
```

Open http://127.0.0.1:8787, set the admin password, configure the model (or pass it through `.env`), create a task and go.

**Updating**

`./update.sh` — or by hand:

```bash
git pull && docker compose pull && docker compose up -d
```

With the default `TAG=latest` that moves you to the newest release; your data lives in the Docker volumes (`pgdata`, `data`) and is untouched. To stay on a fixed version set `TAG=v0.0.71` in `.env`. The app also shows a notice when a newer release exists; in Docker it cannot update itself, so pull the image.

**On a server**

Same three commands, plus in `.env` set `BIND=0.0.0.0:8787` (or keep it on 127.0.0.1 and put Nginx / Caddy / Traefik in front with HTTPS). Data lives in two Docker volumes (`pgdata`, `data`). Details, upgrade and backup: [docs/deployment.md](docs/deployment.md).

## What a task looks like

1. **Target assets** — domains / IPs / URLs and the scope you are authorized to test. A top-level domain means all its subdomains; a specific host means only that host.
2. **Business profile** — one paragraph: what the business is, where the money and data are, which roles exist, what the high-risk actions are.
3. **Endgame** — what counts as winning (for example: read another tenant's records / take over an operator account / one RCE).
4. Press start. The planner breaks the goal into verifiable items and hypotheses; executors pick routes; you watch, approve, send back, re-verify with another model, or stop.

See the [user guide](docs/user-guide.md) for the battle map, the actions you can take on a route, and how reports are produced.

## Guardrails (read this)

- **Scope red line**: commands to out-of-scope hosts/ports are blocked. There is no "just this once".
- **DELETE to the target always goes to approval**; unattended runs reject it unless you decide otherwise.
- **The model cannot widen its own scope**: destinations it adds outside the neighborhood of what you authorized need your approval.
- It is a guardrail against a model going astray, **not** a boundary against a determined attacker: commands that read hosts from files, follow redirects out of scope, or run scripts with invisible contents are only catchable at the network layer. See [docs/guardrails.md](docs/guardrails.md) for the honest list and for the optional egress proxy / sandbox layer.
- **Only test targets you are explicitly authorized to test.** You are responsible for how you use it.

## Documentation

- [Deployment](docs/deployment.md) — local, server, reverse proxy, upgrade, backup
- [User guide](docs/user-guide.md) · [使用手册](docs/user-guide.zh.md)
- [Guardrails](docs/guardrails.md) — what is blocked by default, what is not, and how to turn things up or down
- [Configuration](docs/configuration.md) — environment variables and settings
- [FAQ](docs/faq.md)

## License

Proprietary, image only: you may download, install and run the released image; you may not redistribute, modify or resell it. Third-party notices ship with each release. See [`LICENSE`](LICENSE).

---

## 中文说明

**第一序列（FirstSequence）**：自托管的、假设驱动的自主渗透测试平台——**一个猎人 · 一个目标**。写下目标档案（是什么业务、钱和数据在哪、授权范围），一队 AI agent（规划者、执行者、验证者、旁路审计、报告员）自主拆目标、立假设、派路线、把危害证实到可复现的证据，在一张作战图上看着它打、随时可介入。

- 默认就严的护栏：范围外主机在命令发出前被拦；对目标发 DELETE 一律进审批；模型不能自己扩自己的授权；收货门、收口门、旁路审计。
- 中英文一键切换；每个任务有自己的工作语言。
- 只以 Docker 镜像发布，不开源（见 [`LICENSE`](LICENSE)）。

部署：`git clone` → `cp .env.example .env`（改数据库口令，可选填模型 key）→ `docker compose up -d` → 打开 http://127.0.0.1:8787。服务器部署把 `.env` 里的 `BIND` 改成 `0.0.0.0:8787`（建议前面挂 HTTPS 反向代理）。详见 [使用手册](docs/user-guide.zh.md) 与 [部署说明](docs/deployment.md)。

**只对你已获得明确授权的目标使用。**
