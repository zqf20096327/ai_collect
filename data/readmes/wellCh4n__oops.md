# OOPS
> Kubernetes Is All You Need

<img src="web/public/icon.png" width="120" alt="OOPS logo">

OOPS is a Kubernetes PaaS where **humans and AI Agents are equal first-class operators**. Deploy applications, manage multiple clusters, run sandboxed commands, and configure domains — all from a clean web UI, or driven programmatically through the built-in MCP server (`/mcp`), OpenAPI, or the bundled [OOPS CLI Skill](skills/oops/SKILL.md).

[中文](docs/README.zh.md)

[![React Doctor](https://www.react.doctor/share/badge?p=oops&s=84&w=232&f=60)](https://www.react.doctor/share?p=oops&s=84&w=232&f=60)

## Why OOPS?

KubeSphere, Rainbond, and ArgoCD each solve a real slice of the Kubernetes problem — and each one assumes a **human** is the only operator. OOPS keeps the human experience intact and lets Agents drive the same platform through the same surface:

| Project | Built for | How OOPS differs |
|---|---|---|
| **KubeSphere** | Platform teams building enterprise IDPs through plug-in ecosystems | Small, focused surface — same actions usable from UI or API, no plug-in framework to navigate |
| **Rainbond** | Developers who don't want to learn Kubernetes | Same simplicity for developers, plus a programmatic surface so Agents can drive the platform too |
| **ArgoCD** | GitOps pipelines reconciling Git → cluster | Humans or Agents can deploy from Git, a ZIP code archive, or a prebuilt container image — Git is supported but not required |

## Features

### Deploy any app
Deploy from **Git**, a **ZIP archive**, or a **prebuilt container image**. For Git and ZIP sources, choose a repository Dockerfile or an inline one, enable optional Buildah remote registry layer caching, and watch per-step build logs stream in real time over SSE. For prebuilt images, publish directly by tag with no build step. Roll back to any previous successful release in one click — it reuses the existing image and skips the build entirely.

### Tune every deployment
Set CPU and memory requests and limits, replica count, liveness/readiness probes, ServiceAccounts, and node affinity per environment — without hand-writing YAML. Manage ConfigMaps, Secrets, and mounted config files with groups, comments, and dotenv import/export. Schedule an automatic rolling restart per environment with a simple cron picker.

### Multi-cluster management
Connect any number of clusters and manage them side by side from a single console — switch deployment targets without leaving the UI. Inspect cluster nodes with live CPU/memory usage and pod request/limit allocation, pause or resume node scheduling, and migrate applications across namespaces when you need to reorganize.

### Teams and access control
Invite multiple users with ADMIN or USER roles, or sign in via Feishu (Lark) OAuth with optional automatic account deactivation on offboarding. Every application has an owner who can share access with collaborators; pipeline operations are restricted to owners, collaborators, and admins, while destructive actions stay restricted to owners and admins.

### Watch what's running
Live pod logs (with time-window downloads), in-browser terminal, editable pod files, Kubernetes events, rollout status, per-pod CPU/memory usage, and Prometheus-backed historical usage charts with request/limit guide lines at a glance.

### Notifications & alerts
Get build and deploy status pushed straight to chat — created, build succeeded, deploying, rolling out, succeeded, failed, or stopped — plus opt-in resource alerts when a pod's CPU or memory stays near its limit. Delivered to Feishu (Lark) today.

### A sandbox built for Agents
Agent-grade sandbox capability built in (similar to [OpenSandbox](https://github.com/alibaba/OpenSandbox)) — give your Agent an isolated workspace to run commands, install tools, edit files, or debug. Use one-shot streamed executions or long-lived sandbox instances with a browser or API terminal.

### Built-in MCP server, OpenAPI & CLI Skill
Connect AI clients (Claude Code, Cursor, Codex, VS Code, etc.) directly to OOPS's stateless Streamable HTTP MCP server at `/mcp`, call the `/openapi/**` REST surface, or use the self-updating Python CLI launcher in [skills/oops](skills/oops/SKILL.md). All three share per-user personal access tokens and enforce the exact same permissions as the UI.

### IDEs and static assets
Launch optional code-server IDE instances for Git-backed applications, and manage object-storage-backed static assets from the UI.

### Multi-domain management
Manage environment-scoped domains from a single console. Configure automatic HTTPS via certificate resolvers or upload your own TLS certificates, protect exposed hosts with HTTP Basic Auth, and use wildcard domains.

## Requirements

| Component | Required | Purpose |
|---|---|---|
| Kubernetes cluster (1.22+) | Yes | Runtime for applications, pipelines, and IDEs |
| MySQL 8.x | Yes | Persistence for OOPS metadata and multi-server locks |
| Container image registry | For Git/ZIP builds | Pipeline image push / pull and optional layer cache |
| Traefik v3 | No | Ingress, HTTPS routing, and HTTP Basic Auth |
| S3-compatible object storage | No | ZIP source uploads and static assets |
| Prometheus-compatible backend | No | Historical pod CPU/memory usage charts and resource alerts |

## Quick Start

```bash
cp docker/application.yml.example docker/application.yml
# edit docker/application.yml — change secrets, datasource, and any optional features
```

### Docker Compose (prebuilt images)

Pulls `ghcr.io/wellch4n/oops-backend:latest` and `ghcr.io/wellch4n/oops-frontend:latest` from GitHub Container Registry.

```bash
docker compose -f docker/docker-compose.yml up -d
```

Then open <http://localhost:8080> and sign in with `admin` / `admin123`.

### Docker Compose (build from source)

Build images locally instead of pulling from GHCR.

Bundled MySQL:

```bash
docker compose -f docker/docker-compose.build.yml up -d --build
```

Existing MySQL — edit the `spring.datasource` section in `docker/application.yml` first:

```bash
docker compose -f docker/docker-compose.local.yml up -d --build
```

### Run from source

Requires JDK 25 and Node.js 20+ with pnpm.

```bash
# Backend
cp config/application.yml.example config/application.yml
./mvnw spring-boot:run

# Frontend
cd web && pnpm install && pnpm dev
```

Default admin credentials: `admin` / `admin123` (override `oops.admin.password` in `application.yml`).

## How it works

### Application Build & Deploy Pipeline

```mermaid
flowchart TD
    Start([User triggers deploy]) --> Src{Source}
    Src -->|GIT| Fetch["① Fetch<br/>git clone"]
    Src -->|ZIP| Upload["Upload ZIP<br/>(presigned S3 URL)"]
    Upload --> FetchZ["① Fetch<br/>curl from S3"]
    Src -->|IMAGE| Mode{Deploy mode}
    Fetch --> Dockerfile["② Dockerfile<br/>(optional inline USER Dockerfile)"]
    FetchZ --> Dockerfile
    Dockerfile --> Compile["③ Compile<br/>(optional per-env command)"]
    Compile --> Publish["④ Publish<br/>Buildah build & push"]
    Publish --> Scan{"Job result<br/>(K8s Informer / 10s scan)"}
    Scan -->|Failed| Err([ERROR ❌])
    Scan -->|Succeeded| Mode
    Mode -->|MANUAL| Wait([BUILD_SUCCEEDED ⏸️<br/>awaits trigger])
    Mode -->|IMMEDIATE| Deploy["Apply K8s<br/>StatefulSet · Service · IngressRoute"]
    Wait --> Deploy
    Deploy --> Rollout{"Rollout health<br/>(K8s Informer / 10s scan)"}
    Rollout -->|Ready| Ok([SUCCEEDED ✅])
    Rollout -->|Failed / timeout| Err

    style Start fill:#4CAF50,color:#fff
    style Ok fill:#4CAF50,color:#fff
    style Err fill:#f44336,color:#fff
    style Wait fill:#FF9800,color:#fff
```

### Pipeline State Machine

```mermaid
stateDiagram-v2
    direction TB
    [*] --> INITIALIZED: Pipeline created
    INITIALIZED --> RUNNING: K8s Job submitted
    INITIALIZED --> BUILD_SUCCEEDED: IMAGE source (MANUAL mode)
    INITIALIZED --> DEPLOYING: Rollback / IMAGE (IMMEDIATE)

    RUNNING --> BUILD_SUCCEEDED: Job succeeded<br/>(MANUAL mode)
    RUNNING --> DEPLOYING: Job succeeded<br/>(IMMEDIATE mode)
    RUNNING --> ERROR: Job failed
    RUNNING --> STOPPED: User cancels

    BUILD_SUCCEEDED --> DEPLOYING: User triggers deploy
    BUILD_SUCCEEDED --> STOPPED: User cancels

    DEPLOYING --> ROLLING_OUT: K8s resources applied
    DEPLOYING --> ERROR: Deploy failed
    DEPLOYING --> STOPPED: User cancels

    ROLLING_OUT --> SUCCEEDED: Rollout ready
    ROLLING_OUT --> ERROR: Rollout failed

    SUCCEEDED --> [*]
    ERROR --> [*]
    STOPPED --> [*]
```

## Snapshots

![applications.png](snapshots/applications.png)

![app_deploy.png](snapshots/app_deploy.png)

![pod_status.png](snapshots/pod_status.png)

![pod_terminal.png](snapshots/pod_terminal.png)

![env_manager.png](snapshots/env_manager.png)

![quick_command.png](snapshots/quick_command.png)

![web_ide.png](snapshots/web_ide.png)

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
