# ⚡️📦 Awesome AI Sandboxes

A curated list of sandboxes for running AI agents and AI-generated code in isolated environments.

## Categories

- [Managed sandbox platforms](#managed-sandbox-platforms)
- [App platforms with sandboxes](#app-platforms-with-sandboxes)
- [Sandbox routers](#sandbox-routers)
- [WASM and isolate sandboxes](#wasm-and-isolate-sandboxes)
- [Persistent VMs for agents](#persistent-vms-for-agents)
- [Desktop and computer-use sandboxes](#desktop-and-computer-use-sandboxes)
- [Mobile OS sandboxes](#mobile-os-sandboxes)
- [Browser-use sandboxes](#browser-use-sandboxes)
- [Hyperscalers](#hyperscalers)
- [Self-hosted](#self-hosted)
- [Local-first](#local-first)
  
## Managed sandbox platforms

Hosted, pay-as-you-go sandbox services built specifically for AI agents:

- [Daytona](https://daytona.io): Linux containers by default, plus Linux VMs, Windows, macOS and GPU sandboxes. Also supports computer use.
- [E2B](https://e2b.dev): A full Linux microVM per session, with pause, resume, snapshot and fork. A desktop sandbox template is also available for computer use.
- [Modal](https://modal.com): gVisor by default, with a full VM runtime in beta. Extensive GPU support, from T4 through B200.
- [Fly Machines](https://fly.io/docs/machines/overview): Hardware-isolated Firecracker microVMs with a REST API, booting in under 300 ms on Fly's own metal.
- [Vercel Sandbox](https://vercel.com/sandbox): Firecracker microVMs with a dedicated kernel. Stopping a session saves the filesystem, not running processes.
- [Beam](https://beam.cloud): gVisor and runc isolation on an open-source (AGPL-3.0) runtime. GPUs attach with the same API, and persistent desktops support computer use.
- [Sprites](https://sprites.dev): A persistent Firecracker microVM per agent with a durable Linux filesystem. Checkpoint and restore.
- [Novita](https://novita.ai/sandbox): Firecracker microVMs, built for teams with compliance or cost needs. Works with the E2B SDK by changing two environment variables.
- [Tensorlake](https://tensorlake.ai): Stateful microVMs with live migration between machines, scaling to 5 million sandboxes per project.
- [Phron](https://phron.net/products/sandboxes/): Two classes of Linux sandbox, gVisor-isolated or VM with its own kernel and desktop, both pausable with memory kept. The E2B libraries work with Phron Sandboxes.
- [Prime Intellect Sandboxes](https://primeintellect.ai/sandboxes): Isolated Linux microVMs, each with its own kernel, built to run thousands of concurrent environments for RL training.
- [InstaBox](https://instabox.sh/): Full Linux VMs from InsForge. TypeScript SDK only.
- [Blaxel](https://blaxel.ai): Sandboxes resume from standby in under 25 ms and scale to zero after a few seconds idle. Acquired by Baseten.
- [CodeSandbox](https://codesandbox.io): VM snapshots from a long-running product. Now owned by Together.
- [Superserve](https://www.superserve.ai): Durable Firecracker microVMs that pause indefinitely and resume instantly.
- [Runloop](https://runloop.ai): MicroVM devboxes on a custom bare-metal hypervisor, booting in under two seconds from cached blueprints. Built-in benchmarks such as SWE-bench. GPU blueprints available.
- [Tangle](https://tangle.tools/services/sandbox): Docker containers by default, with Firecracker or hardware TEEs as options.
- [Freestyle](https://freestyle.sh): Micro-VMs on its own Rust KVM hypervisor. Can clone a running VM's memory without pausing it.
- [Upstash Box](https://upstash.com/box): Agent sandbox from Upstash. Not the same product as [Boat](https://boat.dev), formerly Box by Ascii.
- [Tenki](https://tenki.cloud/products/sandbox): Disposable full Linux VMs that boot in under a second and bill per second. Also sells CI runners.
- [Sail (Sailboxes)](https://sailresearch.com/sailboxes): Persistent VMs that sleep while idle. SDK also covers Sail's inference product.
- [Isorun](https://isorun.ai): Firecracker microVMs that boot in about 27 ms.
- [CreateOS Sandbox](https://createos.sh): Firecracker microVMs from NodeOps. Alpha.
- [Sandbox0](https://sandbox0.ai): Hosted sandboxes on gVisor that keep the whole root filesystem. Self-hosting is no longer supported.
- [Runtime](https://withruntime.com): A Firecracker microVM with its own kernel per sandbox. Import shims let code written for E2B, Daytona, Vercel or Blaxel run unchanged.
- [Morph](https://morph.so): Infinibranch snapshots, branches and restores whole environments in under 250 ms.
- [Platinum](https://www.platinum.dev): Cloud Hypervisor microVM sandboxes, reachable through a remote MCP server.
- [Briq](https://briq.cloud): Each service or sandbox on its own microVM, driven through a hosted MCP server and CLI.
- [Lizard Sandboxes](https://lizard.build/docs/sandboxes/): Firecracker microVMs, with a desktop template available for computer use.
- [Miosa](https://miosa.ai): Firecracker microVM sandboxes, plus desktop computers for computer use.
- [GravixLayer](https://gravixlayer.ai): Agent runtimes and templates with about 50 ms creates. SDK is alpha.
- [InstaVM](https://instavm.io): Firecracker microVMs with a dedicated kernel per sandbox. Managed over SSH as a first-class interface.
- [Leap0](https://leap0.dev): Enterprise cloud sandboxes with filesystem, git, process and desktop support.
- [Run.cloud](https://run.cloud): Firecracker microVMs. Its SDK has adapters for E2B, Modal, Daytona and others.
- [Islo](https://islo.dev): Incredibuild's sandbox giving each coding agent a persistent, isolated, policy-governed cloud machine. Each runs in a microVM.
- [Baponi](https://baponi.ai): Runs Bash, Python and Node.js in isolated containers with under 20 ms overhead. Containers, not microVMs.
- [Declaw](https://declaw.ai): Sandboxes with built-in PII scanning, prompt-injection defense and egress filtering.
- [Zipbox](https://zipbox.ai): Boots a coding agent on a Firecracker microVM in about two seconds.
- [Prized](https://prized.dev): Cloud boxes and sandboxes that pause, resume and fork, billed per second.
- [getrollouts.dev](https://getrollouts.dev): E2B-compatible, so it uses E2B's SDKs. Swiss-hosted.
- [LumiCage](https://lumicage.dev): E2B-compatible, with an MCP server.
- [B3IQ](https://b3iq.org/platform/sandboxes): Isolated Linux microVMs with snapshots, forking, egress Vault secret injection, remote MCP and TypeScript/Python SDKs.
- [Baseten Sandboxes](https://docs.baseten.co): Stateful, pause/resumable microVMs built on Blaxel's technology after Baseten's acquisition of Blaxel.
- [LangSmith Sandboxes](https://docs.langchain.com/langsmith/sandboxes): Snapshot-and-fork sandboxes tied to the LangSmith platform and Deep Agents SDK. Private preview.
- [Bunny Sandbox](https://bunny.net/magic-containers/sandbox): Disposable gVisor sandboxes from Bunny's Magic Containers, with an agent pre-installed.
- [Maritime](https://maritime.sh): Per-workload VM isolation with ephemeral Sandboxes and persistent Agent Boxes that wake in about 0.6 s and keep state at `/data`. TypeScript, Python, REST, CLI and MCP, with concurrency tiers from 5 to 500 machines.
- [Oblien](https://oblien.com): Firecracker microVMs that sleep on idle and wake on request, with disk-snapshot versioning. TypeScript SDK and REST API, built around per-customer namespace isolation for resellers and MSPs.
- [Mosaic Sandbox](https://sandbox.mosaicos.com): Firecracker/KVM microVMs for coding agents, billed only for active compute and free while hibernating, with a roughly 1 s cold start and 280 ms warm start. REST, CLI, Python, TypeScript, Go, MCP or native SSH, with a persistent `/workspace` and optional air-gapped networking.
- [Munito AI](https://munito.ai): Linux microVMs run with one CLI command (`munito agent ...`), with EU data residency and zero data retention.
- [Orble](https://orble.tech): Linux VMs with sudo and Docker access, memory snapshots and pause/resume.
- [Runta](https://a16z.com/announcement/investing-in-runta/): An a16z-backed stateful sandbox giving each agent an isolated, persistent computer with OS, network and credential access controls, spending caps and audit logging.
- [Thunder Compute](https://thundercompute.com/products/sandboxes): Firecracker microVMs with GPU passthrough, including H100 instances.
- [VoidRun](https://github.com/voidrun-ai): MicroVM-isolated sandboxes with sub-200 ms cold starts and auto-sleep/wake for effectively infinite runtime. Python and TypeScript SDKs plus a CLI cover code execution, filesystem operations, PTY sessions and background processes.
- [Watasu](https://watasu.io): EU-resident, per-second-billed Linux sandboxes reachable over SSH, HTTP or an SDK.
- [Groundbox](https://groundbox.dev): Firecracker microVMs with pause/resume/snapshot (memory and disk preserved), 24-hour preview URLs and a free trial.
- [StateSet Sandbox](https://docs.stateset.com): Self-hosted Kubernetes infrastructure with four selectable isolation runtimes (container, gVisor, Firecracker microVM or Kata/QEMU, gVisor by default), bundled with Claude Code and the StateSet CLI for commerce and inventory agents.
- [Cyqle](https://cyqle.in): Cloud Linux desktops for agents, with a free tier and API.
- [Kedge](https://kedge.dev): Per-sandbox dedicated Linux-kernel VMs with millisecond scale-to-zero resume, forkable with memory and filesystem intact, bundled with a globally replicated SQLite database.
- [BlazeBox](https://blazebox.ai): Firecracker microVMs that start warm from template snapshots and pause with memory kept, plus Kata Containers for sandboxes started from container images. Every sandbox gets its own kernel, with per-domain outbound rules. Works with OpenSandbox's SDKs and CLI.

## App platforms with sandboxes

General-purpose app and deployment platforms that have added sandbox features for agents:

- [Cloudflare Sandboxes](https://developers.cloudflare.com/sandbox/): Each sandbox runs in its own VM, built on Cloudflare Containers. Controlled from a Durable Object.
- [Render Sandboxes](https://render.com/sandboxes): Firecracker microVMs that can run Docker. Public beta.
- [Railway Sandboxes](https://railway.com/sandboxes): Isolated Linux VMs that can join your project's private network to reach its databases.
- [Ona](https://ona.com): Formerly Gitpod. Runs a team of coding agents in ephemeral sandboxed environments, editable from an embedded VS Code.
- [Deno Sandbox](https://deno.com/sandbox): Firecracker microVMs on Deno Deploy, which is being sunset in April 2027.
- [Namespace](https://namespace.so/compute/sandbox): Linux devboxes expose `/dev/kvm` for nested virtualization. macOS on Apple Silicon, and Windows in early access.
- [Archil](https://archil.com): Durable shared disks for agents, with sandboxes that run against them.
- [Northflank](https://northflank.com): Kata Containers with Cloud Hypervisor, with Firecracker and gVisor chosen per workload. Runs next to your APIs and databases. GPU sandboxes also available.
- [Koyeb](https://koyeb.com/docs/sandboxes): Public-preview sandboxes for both CPU and GPU workloads. Auto-deleted a maximum of 24 hours after creation.
- [Telnyx GPU Sandbox](https://telnyx.com/products/gpu-sandbox): Rents a whole GPU node for a container image, billed per second. Invite-only preview.
- [Buddy Sandboxes](https://buddy.works/docs/sandboxes): From the Buddy.works CI platform, with a TypeScript SDK and MCP server.
- [Together Code Sandbox](https://docs.together.ai/docs/together-code-sandbox): Successor SDK to CodeSandbox, which Together owns.
- [Depot Sandboxes](https://depot.dev/products/sandboxes): Linux microVMs on x86-64 or ARM64 that can run Docker, on the same compute as Depot CI. Node.js SDK.
- [RWX Sandboxes](https://www.rwx.com/docs/sandboxes): Sandboxes that share config and caching with your CI pipelines. CLI only.
- [DigitalOcean Managed Agents](https://docs.digitalocean.com/products/managed-agents/): One microVM per agent, with a coding sandbox and Chromium. Public preview.
- [DigitalOcean MicroVMs](https://docs.digitalocean.com/products/microvms/how-to/run-commands/): Isolated VMs that pause when idle and resume where they left off. Public preview.
- [Heroku code execution sandboxes](https://www.heroku.com/blog/code-execution-sandbox-for-agents-on-heroku/): One-off dynos exposed as a tool in the agents API.
- [Chalk Sandboxes](https://chalk.ai/use-case/agent-sandboxes): Container-based sandboxes that run inside the customer's own cloud (BYOC), starting in under a second and scaling to thousands of concurrent workloads, from the Chalk feature-store platform.
- [Inngest Sandboxes](https://www.inngest.com/docs): Isolated microVMs that boot in under a second, with pause/resume and snapshot/clone, surfaced directly inside durable-function run traces alongside steps, waits and retries. Python and TypeScript SDKs, in open beta on paid plans.
- [Zerops Box](https://zerops.io): Firecracker microVMs within the Zerops PaaS, with free instant snapshots/forks and a zero-cost pause that releases CPU/RAM while billing only disk.
- [DeepInfra Sandboxes](https://docs.deepinfra.com/sandboxes/overview): Kata Containers on QEMU/KVM microVMs with about a 1 s boot, reusing your existing DeepInfra API key. Inbound connections and SMTP are blocked.
- [Genspark SB-Box](https://genspark.ai): Hardware-virtualized VM sandboxes that resume from snapshot in 0.35–1.7 s, with clone and rollback across archived versions. Gated behind paid Genspark plans.

## Sandbox routers

Libraries and CLIs that dispatch to whichever sandbox provider you configure, rather than hosting any infrastructure of their own:

- [sandboxrouting](https://socket.dev/npm/package/sandboxrouting): Routes across 108+ sandbox providers. Picks one with free usage left and fails over when a provider refuses, tracking cost per sandbox. SDK, REST API, CLI or MCP server.
- [ComputeSDK](https://github.com/vercel/computesdk): A TypeScript interface that dispatches to E2B, Modal, Railway, Daytona, Vercel and others based on your configured credentials.
- [cased/sandboxes](https://github.com/cased/sandboxes): A Python library and CLI for a standardized interface across E2B, Modal, Daytona, Hopx, Vercel, Sprites and experimental Cloudflare. Switch providers with a one-line change.
- [Sandcovery](https://www.sandcovery.com): Routes across 133+ sandbox providers by price, start time or uptime, with no markup on your own provider keys and a 50 free-vCPU-hour/month tier. CLI, npm and PyPI packages, beta status.

## WASM and isolate sandboxes

Sandboxes that isolate with WebAssembly or a JS engine's isolate primitive, rather than a VM or container boundary:

- [Cloudflare Dynamic Workers](https://developers.cloudflare.com/dynamic-workers): Runs AI-generated code in V8 isolates, the same primitive behind Cloudflare Workers. Millisecond startup, discarded after each execution.
- [unkernel](https://github.com/pithings/unkernel): A real Linux kernel compiled to WebAssembly. The unkernel-sandbox project wraps it in an OpenSandbox-compatible API for agents, with sub-200 ms cold starts.
- [Wassette](https://github.com/microsoft/wassette): Microsoft's runtime for MCP tools compiled to WebAssembly Components, running on Wasmtime with less overhead than a container.

## Persistent VMs for agents

Long-lived virtual machines that stick around between sessions:

- [Boat](https://boat.dev): Persistent Ubuntu VMs, formerly Box by Ascii. Python and TypeScript SDKs.
- [OpenComputer](https://opencomputer.dev): Persistent cloud VMs with Python and TypeScript SDKs.
- [Agent37](https://agent37.com): Persistent agent sandboxes over a REST API.
- [Heaven](https://heaven.dev): One persistent Linux VM per agent, driven by CLI, API, SSH or MCP.
- [exe.dev](https://exe.dev): Cloud Hypervisor VMs that take about two seconds to create. Driven over SSH or HTTPS.
- [machine0](https://machine0.io): Persistent CPU and GPU VMs driven from a CLI, MCP or OpenAPI.
- [PC Place](https://pc.place): Always-on Linux VMs with a desktop, from 1 GB to 256 GB RAM, billed by the minute up to a monthly cap. E2B's, Daytona's, Vercel Sandbox's and Modal's SDKs work by changing environment variables.
- [Cubicle](https://cubicle.sh): KVM virtual machines with a desktop, billed per second. Pause keeps memory. Driven by HTTP API, CLI, SSH or a TypeScript SDK.
- [boxd.sh](https://docs.boxd.sh): Hardware-isolated KVM microVMs that boot in under 10 ms (forks in under 200 ms), with sub-millisecond suspend/resume/hibernate and snapshot/checkpoint rollback. Persistent 100 GB disks billed only for storage while idle, with a TypeScript SDK and ready-made Claude and OpenAI adapters.
- [Dedalus Machines](https://www.dedaluslabs.ai): Persistent VMs built on AWS that boot in about 50 ms, built for long-running, stateful agents rather than ephemeral sandboxes.
- [Amika](https://amika.dev): VM-level isolated devboxes that wrap your own Claude Code or Codex subscription rather than metering tokens, triggerable from Slack or GitHub to auto-fix production errors.

## Desktop and computer-use sandboxes

Full GUI virtual desktops that an agent drives with screenshots and clicks, rather than a terminal:

- [Cua](https://cua.ai): Sandboxes for Linux, macOS, Windows and Android. Cloud Windows 11 sandboxes are generally available.
- [Orgo](https://orgo.ai): Full Linux or Windows desktop VMs ready in under 500 ms, reachable over API, SDK, CLI, MCP, SSH or VNC.
- [Simular](https://www.simular.ai): A cloud computer shared by existing coding agents (Claude Code, Codex, Cursor, ChatGPT) over one remote MCP server.
- [Cyberdesk](https://cyberdesk.io): Open-source virtual desktops on KubeVirt, self-hostable on any Kubernetes cluster.
- [Computer Use Cloud](https://computeruse.run): A Linux desktop and browser sharing one sandbox, with a Python SDK and model-agnostic agent support. Preview, waitlist only — the hosted API isn't live yet.
- [Panes](https://usepanes.com/?ref=list): Windows Server desktops for agents with live browser takeover, billed by the second with nothing charged while stopped. Desktop Excel, Word and PowerPoint activate with your own Microsoft 365 plan.
- [Kubi](https://trykubi.com): Disposable Linux desktop VMs (Debian 13, 4 vCPU/8 GB, EU region), with pause/resume and snapshot-to-template, exposing a full desktop (screenshots, clicks, accessibility tree) through one TypeScript SDK.
- [Cubicles](https://cubicles.cloud): Persistent, browser-accessible desktop computers for agents, pre-installed with Chrome, VS Code, Docker and agent frameworks like Claude Code and Codex. Sleep when idle with files kept. Not the same product as [Cubicle](https://cubicle.sh).

## Mobile OS sandboxes

Cloud Android and iOS devices or simulators that agents can read and control:

- [Mobilebox](https://mobilebox.dev/): Cloud Android phones and iPhones that agents read and control over a REST API or MCP server.
- [Limrun](https://lim.run): Cloud sandboxes with remote Xcode plus iOS and Android simulators, for coding agents that build and iterate on mobile apps.
- [Mobilerun](https://mobilerun.ai): Open-source framework for controlling Android and iOS devices with LLM agents. Also offered as a hosted cloud version.
- [GBOX](https://gbox.ai): Agent-operable Android environments for app development, testing and mobile automation.
- [Argent Cloud](https://argent.swmansion.com/cloud/): Dedicated Apple hardware with ready-to-use iOS simulators for agents, from Software Mansion's open-source Argent toolkit.
- [Alibaba Cloud Phone (AgentBay)](https://www.alibabacloud.com/help/ecp/what-is-cloud-phone-mobile-use-agent): Remote Android instances with an agent layer (MobileClaw) running each task in its own isolated cloud container.
- [Google Developer Device Platform](https://cloud.google.com/products/developer-device-platform): On-demand access to real physical Android devices and virtual emulators, pay-per-minute.
- [TestMu Embody](https://www.testmuai.com/embody/): Real iPhones and Android phones, iOS simulators and Android emulators, plus macOS and Linux desktops, that agents control through one hosted MCP server.
- [Emuly](https://emuly.xyz): Free, open-source (MIT) cloud Android phones for agents, each an isolated emulator running in the user's own GitHub Codespace.

## Browser-use sandboxes

Isolated, agent-controllable browser sessions, for web automation and testing rather than general code execution:

- [Browserbase](https://browserbase.com): The broadest feature set among dedicated cloud-browser vendors, with session recording and stealth tooling.
- [Steel](https://steel.dev): Managed cloud browsers that also ship as the open-source Steel Browser, so you can self-host the same stack later.
- [Hyperbrowser](https://www.hyperbrowser.ai): Cloud browser sessions billed from a single credit balance shared across its other products.
- [Anchor Browser](https://anchorbrowser.io): Cloud browser sessions at one of the lower per-session rates in the category.
- [Kernel](https://kernel.sh): Headless cloud browser sessions, billed only for active time.
- [Firecrawl Browser Sandbox](https://docs.firecrawl.dev/features/browser): An isolated, fully managed container per agent session, pre-loaded with Playwright.
- [Telnyx Agent Browser](https://telnyx.com/products/agent-browser): Each session is an isolated Kubernetes pod behind a fail-closed egress proxy with a per-session domain allowlist.
- [Cloudflare Kitesurf](https://blog.cloudflare.com/kitesurf/): A stateless agent-first browser that runs entirely in V8 isolates on Cloudflare Workers.
- [B3IQ Browsers](https://b3iq.org/platform/browsers): Managed headless cloud browsers for AI agents with scrape, map, crawl and interactive actions over SDK, CLI and remote MCP.
- [GetSolari](https://getsolari.com): Hardware-isolated microVMs with an 8 ms browser boot and 90 ms sandbox boot, auto-pause plus snapshot/rewind/fork. SDKs in five languages, with a free tier up through enterprise plans.

## Hyperscalers

Sandbox offerings from the major cloud providers:

- [AWS Bedrock AgentCore Code Interpreter](https://aws.amazon.com/blogs/machine-learning/introducing-the-amazon-bedrock-agentcore-code-interpreter/): A dedicated sandbox per execution, tied to AgentCore Runtime.
- [AWS Lambda MicroVMs](https://aws.amazon.com/blogs/aws/run-isolated-sandboxes-with-full-lifecycle-control-aws-lambda-introduces-microvms/): Firecracker, one VM per session for up to 8 hours, with suspend and resume that keeps memory and processes.
- [Google GKE Agent Sandbox](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/machine-learning/agent-sandbox): gVisor or Kata Containers for stateful single-replica workloads.
- [Google Cloud Run sandboxes](https://cloud.google.com/blog/topics/developers-practitioners/google-cloud-run-sandboxes-are-in-public-preview): Lightweight isolation inside a Cloud Run instance. Public preview.
- [Azure Container Apps dynamic sessions](https://learn.microsoft.com/en-us/azure/container-apps/sessions): Hyper-V boundaries, offered since 2024.
- [Windows 365 for Agents](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-365-for-agents-now-in-public-preview-run-ai-agents/ba-p/4513479): Managed Cloud PCs for agents. US-only public preview.
- [Volcano Engine AIO Sandbox](https://github.com/agent-infra/sandbox): ByteDance's container-based sandbox, open-sourced as SandboxFusion, bundling browser, shell and code-interpreter access in one instance, deployable on Volcano Engine's veFaas.

## Self-hosted

Open-source sandbox platforms you run and operate yourself:

- [Coder](https://coder.com): Self-hosted cloud dev environments and coding agents, with the agent loop running in your own control plane rather than a vendor's cloud.
- [llm-sandbox](https://github.com/vndee/llm-sandbox): A Python library for running LLM-generated code in Docker, Podman or Kubernetes, with an MCP server mode. Over 100k downloads.
- [OpenSandbox](https://open-sandbox.ai): Alibaba's platform, with SDKs for Python, Java, TypeScript, C# and Go.
- [Kubernetes Agent Sandbox](https://agent-sandbox.sigs.k8s.io): A SIG project you self-host, not a hosted service.
- [Arrakis](https://github.com/abshkbh/arrakis): Cloud Hypervisor microVMs with a REST API, Python SDK and MCP server, plus snapshot and restore and VNC access for computer use.
- [Tencent CubeSandbox](https://cubesandbox.com): Compatible with the E2B SDK, with sandboxes created in under 60 ms.
- [CubePod](https://cubepod.dev): Kubernetes-native microVMs, E2B-compatible.
- [boxfork](https://boxfork.dev): Open-source service on gVisor, not a VM. Runs on your own Linux machine, with fork and GPU support.
- [mitos](https://mitos.run): Forkable Firecracker microVMs on Kubernetes.
- [PandaStack](https://pandastack-docs.pages.dev): Open-source Firecracker microVMs. The hosted cloud is still coming soon.
- [Qbox](https://qbox.sh): A self-hosted Firecracker platform whose Python SDK mirrors E2B's shape.
- [PillDrops](https://pilldrops.com): Self-hostable KVM microVM code-execution API.
- [nono](https://github.com/lukehinds/nono): Kernel-enforced capability sandboxing with Landlock on Linux and Seatbelt on macOS, no containers or VMs required.
- [HighClaws](https://highclaws.com/): Open-source cloud sandboxes for Hermes agents on Proxmox, with web console, shared browser, automatic backups and multi-tenant billing.
- [Byggflow Sandbox](https://github.com/byggflow/sandbox): Open-source daemon with three selectable isolation tiers (Docker+runc, Docker+gVisor or Firecracker microVMs) and single-digit-millisecond creation from a pre-warmed pool.

## Local-first

Lightweight sandbox runtimes that run directly on your own machine:

- [microsandbox](https://microsandbox.dev): Apache-2.0 local microVM runtime with SDKs. Documents Linux, macOS and Windows hosts and needs no long-running server.
- [BoxLite](https://boxlite.ai/oss): An embeddable microVM runtime with no daemon and no root, running on macOS and Linux.
- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes-api/install/): Experimental JavaScript and TypeScript SDK. Cloud Sandboxes run the same microVM on Docker-managed compute.
- [Celesto](https://celesto.ai): KVM-backed microVMs, using Firecracker on Linux and QEMU on macOS. Formerly called SmolVM. Not the same product as [SmolVM (smol machines)](https://smolmachines.com).
- [SmolVM (smol machines)](https://smolmachines.com): Open-source microVM engine, plus a hosted smol cloud.
- [Minimal](https://minimal.dev): Declarative libkrun microVM sandboxes for coding agents, on Linux and macOS. Command: `min`.
- [kumoba](https://docs.rs/crate/kumoba): Local libkrun microVMs, also a Rust crate.
- [brood-box](https://github.com/stacklok/brood-box): A CLI that runs coding agents in libkrun microVMs.
- [virtx](https://pypi.org/project/virtx/): Disposable Linux VMs from your own code. Can also connect to a remote server.
- [Mudroom](https://github.com/Kernel-Hunter/mudroom): Micro-VM on Mac, containers on Linux and Windows.
- [bashkit4j](https://github.com/tersePrompts/bashkit4j): Sandboxed bash in the JVM, with no real processes or host access.
- [kosa8](https://kosa8.com): Local microVMs on macOS, Linux and Windows, or kosa8 Cloud.
- [VibeBox](https://vibebox.robcholz.com/): Per-project Linux microVM for coding agents on Apple Silicon Macs, with allowlisted mounts.
- [VibeKit](https://vibekit.sh): Runs Claude Code, Codex or Gemini in isolated Docker containers, with sensitive data redaction and observability built in. Works fully offline.
- [LibreSBX](https://github.com/lirazsiri/libresbx): Local microVMs on Apple silicon Macs and Linux. Coding agents work on a copy of your Git project and return commits for review.
- [Lazaret](https://lazaret-vm.org): Local Linux microVMs for Claude Code, on Linux and Apple silicon Macs. No network card; new domains prompt on the host.
