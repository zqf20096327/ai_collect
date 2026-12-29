<p align="center">
  <img src="https://raw.githubusercontent.com/lxb12123/oneclick-harness/main/assets/hero-banner.svg" alt="OneClick Harness — One Prompt, One API Key, Drop In Your Tool Folder" width="100%" />
</p>

<h1 align="center">OneClick Harness (<code>oneclick-harness</code>)</h1>

<p align="center">
  <strong>One prompt. One API key. Drop in your tool folder. Run a production AI Agent.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/oneclick-harness/"><img src="https://img.shields.io/pypi/v/oneclick-harness?style=flat-square&color=C84B28&labelColor=141413" alt="PyPI version" /></a>
  <a href="https://github.com/lxb12123/oneclick-harness/actions/workflows/ci.yml"><img src="https://github.com/lxb12123/oneclick-harness/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-141413?style=flat-square&labelColor=57554F" alt="Python 3.10+" /></a>
  <a href="https://github.com/lxb12123/oneclick-harness/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-141413?style=flat-square&labelColor=57554F" alt="License: MIT" /></a>
  <a href="https://github.com/lxb12123/oneclick-harness/stargazers"><img src="https://img.shields.io/github/stars/lxb12123/oneclick-harness?style=flat-square&color=141413&labelColor=57554F" alt="GitHub Stars" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SDKs-OpenAI%20%C2%B7%20Anthropic%20%C2%B7%20Gemini-141413?style=flat-square&labelColor=57554F" alt="Official SDKs" />
  <img src="https://img.shields.io/badge/Compatible-DeepSeek%20%C2%B7%20Qwen%20%C2%B7%20Kimi%20%C2%B7%20Ollama-141413?style=flat-square&labelColor=57554F" alt="OpenAI-Compat" />
  <img src="https://img.shields.io/badge/MCP-Frozen--Core%20Deferred-C84B28?style=flat-square&labelColor=141413" alt="MCP Native" />
</p>

<p align="center">
  <a href="https://pypi.org/project/oneclick-harness/">📦 PyPI</a> ·
  <a href="https://github.com/lxb12123/oneclick-harness/blob/main/README.zh-CN.md">🇨🇳 中文文档</a> ·
  <a href="#10-second-quickstart">⚡ Quickstart</a> ·
  <a href="#architecture-overview">🏗️ Architecture</a> ·
  <a href="#foundational-harness-design-8-core-pillars-vs-aws-strands">🧩 8 Pillars vs. AWS Strands</a> ·
  <a href="#signature-engineering-highlights">✨ Highlights</a>
</p>

---

A model-adaptive, zero-graph-boilerplate Python AI Agent Harness built on official vendor SDKs (`openai`, `anthropic`, `google-genai`) — combining **Strands-clean layered extensibility** with **production-hardened internals**: live pricing-cliff context control, prompt-cache breakpoint synergy, frozen-core zero-cache-busting MCP discovery, 4-level HTTP 400 self-healing, character-level `<think>`/DSML stream firewall, cheapest-first multi-key failover, `call_id`-granular idempotent `Interrupt/Resume`, and budgeted subagents.

---

## 10-Second Quickstart

```bash
pip install "oneclick-harness[all]"
# Or install only the official SDK(s) you use:
# pip install "oneclick-harness[openai]"
# pip install "oneclick-harness[anthropic]"
# pip install "oneclick-harness[gemini]"
```

### Level 1 — One Line, One Key (Zero Config)

```python
from oneclick_harness import Agent

agent = Agent("deepseek-chat", api_key="sk-...")
res = agent.run_sync("Analyze our checkout drop-off rate.")
print(res.text)
```

### Level 2 — Drop In Your Tools, `mcp.json`, and `SKILL.md` (`scan=`)

```python
from oneclick_harness import Agent

# Pass plain Python functions (type hints + docstrings -> automatic JSON Schema)
# OR point `scan=` at any directory containing `.py` tools, Cursor/Claude `mcp.json`, and `SKILL.md`!
agent = Agent(
    "claude-sonnet-4",
    api_key="sk-ant-...",
    scan="./my_tools",
)
res = await agent.run("Check USD/CNY rate and run margin audit.")
```

### Level 3 — Full Production Stack (Progressive Disclosure)

```python
from oneclick_harness import Agent, Steering, tool

@tool(concurrency="parallel")
def fetch_order(order_id: str) -> dict:
    """Fetch order details concurrently with other read tools."""
    return {"order_id": order_id, "amount_usd": 49.0}

@tool(concurrency="serial", approval=True)
def refund_order(order_id: str, amount_usd: float) -> dict:
    """Refund an order — pauses cleanly for human approval."""
    return {"order_id": order_id, "refunded": amount_usd}

agent = Agent(
    "claude-sonnet-4",
    api_key=["sk-ant-1", "sk-ant-2"],              # Multi-key round-robin + circuit breaker
    fallbacks=["deepseek-chat", "gemini-2.5-pro"], # Cheapest-first live-priced failover
    tools=[fetch_order, refund_order],
    scan="./my_tools",                             # Auto-scan local tools, MCP, Skills
    subagent=True,                                 # Isolated context + budget slicing + economy tier
    checkpoint="./.state",                         # Cross-process idempotent Interrupt / Resume
    budget_limit_usd=1.00,
)

res = await agent.run("Fetch order #42 and refund $49.")
if res.interrupted:
    # Even after a full server restart, already-completed read/write calls are NEVER re-executed!
    res = await agent.resume(res.checkpoint_id, approved=True)
```

---

## Architecture Overview

```mermaid
flowchart TB
    App["Your Application (FastAPI · CLI · Script · SaaS Backend)"]

    subgraph Harness["OneClick Harness (Zero Graph Boilerplate · Single Clean Loop)"]
        direction TB
        B1["1. One-Line Agent Facade + Lifecycle Hooks + 3-State ToolSteering (Proceed · Guide · Interrupt)"]

        subgraph CoreRow["Core Execution Engine"]
            B2["2. Agent Loop FSM (Explore · Converge · Synthesize · Parallel Read / Serial Write · StreamMarkupGuard)"]
            B3["3. Idempotent Turn Checkpointer (call_id State Machine · Cross-Process Interrupt/Resume · Crash Recovery)"]
        end

        subgraph BrainRow["Model-Adaptive Brain"]
            B4["4. Dual-Layer Ruler (Live Data Ruler: models.dev+LiteLLM · 6 Family Protocol Rulers)"]
            B5["5. Adaptive Context Engine (Pricing-Cliff Watermark · Append-Only · Stub Pruning · 4-Section Compaction · Slice+Turn Recall)"]
            B6["6. Cost & Reliability Router (Multi-Key Pool · Circuit Breaker · Cheapest-First Failover · 85% Soft-Cap Degrade)"]
        end

        subgraph EcoRow["Pluggable Ecosystem Slots"]
            B7["7. One-Click Scanner + Frozen-Core Deferred MCP + Budgeted Subagent + Fail-Open Memory"]
        end
    end

    subgraph WireLayer["8. Canonical IR + Official Python SDK Adapters (max_retries=0 · Cache Synergy · 400 Self-Healing)"]
        IR["Canonical IR (Cross-Provider Reasoning Sanitizer · 4-Level HTTP 400 Auto-Recovery)"]
        OA["OpenAI SDK (Responses/Chat · prompt_cache_key + TTL · extra_body escape hatch)"]
        AN["Anthropic SDK (Messages · Static+Sliding cache_control · Zero defer_loading Conflict)"]
        GM["Google GenAI SDK (cached_content · thought_signature passback · 200K Cliff Aware)"]
        OC["OpenAI-Compat Pool (DeepSeek Disk Cache · Qwen Dual Cache · Kimi K3 Verbatim Replay · Ollama)"]
    end

    App --> B1
    B1 --> B2
    B2 <--> B3
    B2 <--> B5
    B2 <--> B7
    B4 --> B5
    B4 --> B6
    B4 --> IR
    B5 --> B7
    B3 --> B7
    B2 --> B6
    B6 --> IR
    IR --> OA
    IR --> AN
    IR --> GM
    IR --> OC
```

---

## Single-Turn Execution & Idempotent Interrupt Flow

```mermaid
sequenceDiagram
    participant U as Application
    participant H as Harness Loop + Hooks
    participant C as Adaptive Context Engine
    participant R as Router + Official SDK Adapter
    participant T as Tools / MCP / Subagent

    U->>H: run(prompt) or resume(checkpoint_id, approved=True)
    H->>C: Assemble Append-Only prefix + Model-Specific CachePlan (respecting Pricing Cliff)
    H->>R: Route via healthy multi-key pool (cheapest-first failover on 429/5xx)
    R-->>H: Stream chunks filtered by StreamMarkupGuard (auto-rescues leaked DSML & heals 400s)

    loop Each tool_call (tracked per call_id)
        H->>H: Evaluate BeforeToolCall Hook (ToolSteering)
        alt Proceed
            H->>T: Run parallel read tools concurrently / serial write tools in order
            T-->>C: Offload >1,500-token outputs to ArtifactStore -> inject preview + read_artifact ID
        else Guide
            H-->>C: Skip execution & feed protocol-safe steering note back to LLM
        else Interrupt
            H->>H: Atomically persist completed + awaiting_approval call_id states to disk
            H-->>U: Return stop_reason="interrupt" + checkpoint_id (process can exit safely)
        end
    end

    H-->>U: Clean final answer + exact USD usage + checkpoint_id
```

---

## Why OneClick Harness vs. AWS Strands / LangGraph / PydanticAI?

| Production Challenge | AWS Strands Harness | LangGraph | PydanticAI | **OneClick Harness** |
| :--- | :---: | :---: | :---: | :---: |
| **1-Line Startup + `scan=` Auto-Discovery (`.py` + `mcp.json` + `SKILL.md`)** | Manual wiring | Graph boilerplate | Manual wiring | **Built-in 1-line** |
| **Live Pricing-Cliff Context Control (`models.dev + LiteLLM` Data Ruler)** | Fixed heuristics | Manual reducers | Manual | **Auto-detects `*_above_200k` cliffs** |
| **Anthropic `cache_control` vs `defer_loading` HTTP 400 Prevention** | Separate layers | Manual | Manual | **Structurally conflict-free** |
| **Zero-Cache-Busting MCP Discovery (Frozen Top-Level `tools`)** | Injects all tools upfront | Manual | Manual | **Frozen Core + Tail Schema Dispatch** |
| **Cross-Provider Reasoning Isolation & 4-Level HTTP 400 Self-Healing** | Cross-model bugs (`#1993`) | Manual | Basic | **10+ Vendor Families + Auto-Recovery** |
| **Char-Level `<think>` / DSML Stream Firewall + Rescue** | None | None | None | **0-leak sliding window + rescue** |
| **Bulky Output Recall Without Re-Bloating Context** | Whole-blob `retrieve_context` | Manual | Manual | **Precision `read_artifact` (JSONPath/grep/slice)** |
| **Parallel Tool `call_id` Idempotent Interrupt/Resume (No Graph Required)** | Partial snapshot issues | Requires DAG graph | External workflow | **Lightweight Turn Transaction Log** |
| **Cheapest-First Multi-Key Failover + Circuit Breaker + Soft-Cap Degrade** | None | None | None | **Built-in Live-Priced Router** |
| **Scoped Subagent With Budget Slicing, Economy Tier & Interrupt Bubbling** | Unbounded budget | Manual graph topology | Manual | **Atomic Budget Slice + Bubbling** |

---

## Foundational Harness Design (8 Core Pillars vs. AWS Strands)

OneClick Harness builds on the same clean **control-plane philosophy** popularized by **AWS Strands Agents** (a model-driven single loop with typed hooks, deterministic steering, interrupts, and native MCP), and systematically hardens all **8 standard pillars of a production Agent Harness**:

<p align="center">
  <img src="https://raw.githubusercontent.com/lxb12123/oneclick-harness/main/assets/harness-blueprint.png" alt="OneClick Harness — 8 Foundational Pillars Architectural Blueprint" width="100%" />
</p>

| Harness Pillar | OneClick Harness Design | Key Difference vs. AWS Strands |
| :--- | :--- | :--- |
| **1. Agent Loop** | Single model-driven loop with a 3-phase convergence FSM (`explore → converge → synthesize`, with proxy-safe `tool_choice="none"` flattening) and read/write concurrency (`parallel` reads via `asyncio.gather`, `serial` writes in order). | Same zero-DAG simplicity, plus built-in convergence narrowing (`commit_tool_name`) and read/write concurrency separation. |
| **2. Context Engineering** | Driven by a live **Dual-Layer Adaptive Ruler** (`models.dev + LiteLLM + 0ms snapshot`), enforcing `min(max_input × rot_ratio, pricing_cliff × 0.90)`, strict **Append-Only 3-slot layout** (static `system` → hot turns → tail dynamic blocks), cache-write ROI planning, and 5-stage overflow defense. | Replaces Strands' static sliding-window / summarization `ConversationManager` with live `200K` pricing-cliff, Context Rot, and `1.25x` cache-write economics awareness. |
| **3. Memory** | **4-tier memory:** Working/Episodic (4-section rolling brief + `<archived_turn_index>` + zero-cost `"turn N"` recall + `read_archived_turn`), Pinned `<session_facts>` (survives compaction), Externalized Artifact Memory (`ArtifactStore`), and Cross-Session User Memory (pluggable `MemoryBackend` + zero-dep `FileMemoryBackend` + `2s` **Fail-Open** `FailOpenMemoryManager`). | 100% vendor-neutral (no AWS AgentCore Memory / S3 lock-in); strictly **tail-injected** so dynamic memory never busts KV Prefix Cache, and fail-open so outages never crash the loop. |
| **4. Tools, MCP & Skills** | One-click `scan="./my_tools"` auto-discovery (`.py` plain functions / `@tool` / LangChain & FastMCP duck-typing + Cursor/Claude `mcp.json` + progressive `SKILL.md` via `load_skill`), backed by a **Frozen-Core Deferred Catalog** and native async JSON-RPC 2.0 `MCPClient` (Streamable HTTP/SSE & `stdio`). | Zero manual tool/MCP wiring; freezes top-level `tools` (`≤5–7` core tools) instead of injecting all MCP schemas upfront, preventing prompt bloat and cache busting. |
| **5. Control Plane** *(Hooks / Steering / Guardrails)* | 6 typed lifecycle hooks + `@agent.before_tool` decorators, 3-state deterministic `Steering` (`Proceed / Guide / Interrupt`), built-in `ApprovalGateHook` & anti-loop `DuplicateToolCallGuardHook`, protocol-safe `append_harness_steering_note`, and 5-state char-level `StreamMarkupGuard`. | Shares typed hooks & steering ergonomics, while adding protocol-safe steering (preserves intra-turn reasoning chains) and a 0-false-positive `<think>`/DSML stream firewall + rescue parser. |
| **6. Checkpointing & HITL** | `TurnCheckpoint` persists an atomic per-`call_id` transaction state machine (`pending / completed / awaiting_approval / rejected`) + cached results to disk (`FileCheckpointStore` `.tmp → replace`) after every step; supports `parent_checkpoint_id` replay and nested subagent interrupt bubbling. | Eliminates parallel-batch duplicate re-execution in coarse turn snapshots — guarantees **zero duplicate side-effects** across process restarts without a graph engine. |
| **7. Subagents** | `delegate_subagent` spawns an isolated empty context, atomically slices `max_steps` & `max_usd` from parent `BudgetSlice` (**refunding unspent USD** on completion), defaults to the cheapest `economy` model tier, caps recursion depth, returns summaries + `artifact_id`s, and bubbles child interrupts. | Prevents unbounded subagent spend with atomic budget slicing + unused-budget refunds, cheapest-tier exploration routing, and seamless nested interrupt bubbling. |
| **8. Model Layer, Router & FinOps** | Wraps official `openai`, `anthropic`, and `google-genai` SDKs at `max_retries=0` with `extra_body`/`model_extra` escape hatches; `FailoverRouter` + `BudgetStore` handle multi-key rotation, circuit breakers, live-priced cheapest-first failover, `85%` soft-cap degrade, and 4-level HTTP 400 recovery. | Eliminates cross-provider reasoning crashes (e.g., `#1993`) via `source_provider` isolation and builds FinOps failover & multi-proxy self-healing straight into Python (no external gateway required). |

---

## Signature Engineering Highlights

Beyond completing all 8 Harness pillars, four deep optimizations make OneClick Harness stand out in real production (and directly address gaps in AWS Strands and conventional harnesses):

### 1. Dual-Layer Adaptive Ruler & Cache-Economics Synergy
- **Why:** Hardcoded limits go stale fast, and advertised `1M` windows hide two silent traps — **200K 2× pricing cliffs** (Claude / Gemini Pro) and **Context Rot** — while blind prompt caching wastes Anthropic/Qwen's `1.25x` cache-write surcharge on one-off chats.
- **Optimization:** Merges live `models.dev` + `BerriAI/litellm` (**0ms bundled offline snapshot + 6h disk cache**) with wire protocol rules across 10+ families (Anthropic breakpoints, OpenAI `prompt_cache_key` + TTL, Gemini `cached_content` & `thought_signature`, DeepSeek intra-turn reasoning, **Kimi K3 verbatim multi-turn replay**). Automatically computes each model's sweet-spot ceiling `min(max_input × rot_ratio, pricing_cliff × 0.90)`, skips unprofitable cache writes on tiny chats, and pins Anthropic `cache_control` strictly to the **last non-deferred tool** (structurally preventing the `defer_loading` + `cache_control` HTTP 400 conflict).
- **vs. AWS Strands:** Static thresholds and separate caching/tool layers → live billing-aware sweet-spot sizing and conflict-free caching by construction.

### 2. 5-Stage Tool & Context Overflow Defense (Protect KV Cache, Never Re-Bloat)
- **Why:** Context overflows hit at five distinct points — tool mounting, bulky single-tool outputs, multi-step loops, long sessions, and real upstream `400/413` errors. Every stage needs the lightest intervention that keeps the prefix **Append-Only** and never re-bloats on recall:

| Stage | Trigger | How OneClick Harness Handles It | vs. AWS Strands / Naive Harnesses |
| :--- | :--- | :--- | :--- |
| **1. Tool Mount** *(Frozen Core)* | `> 5–7` core tools or any MCP server | Excess & MCP tools move to Deferred Catalog; top-level `tools` stays **100% frozen**. `search_tools` injects schemas into tail `tool_result`; `call_deferred_tool` runs through the same Hooks & Approval Gates. | Avoids upfront MCP schema bloat & 100% KV Cache invalidation from dynamic tool injection. |
| **2. Tool Return** *(Artifact Offload)* | Single tool output `> 1,500` tokens | Offloads full payload to `ArtifactStore` *before* touching context; injects `≤1,200`-char structural preview (JSON keys/samples or numbered head/tail lines) + `artifact_id`. Recalls exact slices via `read_artifact(json_path / grep / offset+limit)` (`≤6,000` chars). | Replaces whole-blob `retrieve_context` recall (which immediately re-bloats context) with surgical slicing. |
| **3. In-Loop Near Limit** *(Stub Prune)* | `>= tool_prune_watermark` (`75%` of compaction watermark) | **Zero edits below watermark** (protects KV Cache). Above watermark, keeps latest 2 tool outputs verbatim and replaces older `tool` messages with deterministic `pruned_stub` (never mangles JSON; retains `artifact_id`). | Preserves prefix cache hits instead of mutating or blindly truncating messages every step. |
| **4. Cross-Turn Near Limit** *(Rolling Compact)* | `>= compaction_watermark` (~83.5% usable, `<180K` on 200K cliffs) or `>= 150` turns | Keeps 3–6 hot turns; folds older turns into a lossless **4-section brief** appended at tail + `<archived_turn_index>`. Zero-cost auto-recall on `"turn N"` / `"第 N 轮"`, on-demand `read_archived_turn`, and automatic archive-only fallback if compaction fails. | Economics-aware trigger + tail-only injection + verbatim turn recall (not destructive sliding truncation). |
| **5. Hard Overflow** *(`HTTP 400/413`)* | Upstream returns `CONTEXT_OVERFLOW` | Router skips futile key-failover; loop runs emergency stub pruning (`keep_recent_tools=1`) and retries once in-place (saving checkpoint cleanly if nothing left to prune). Heavy exploration can also be isolated upfront via `delegate_subagent`. | Distinguishes overflow from transient failover and recovers automatically before surfacing an error. |

### 3. Zero-Leak Char-Level Stream Firewall + DSML Rescue & 4-Level HTTP 400 Self-Healing
- **Why:** Real multi-vendor production mixes official APIs with Chinese reasoning models and OpenAI-compatible proxies that leak raw `<think>` / `<｜DSML｜...>` markup or reject parameters inconsistently.
- **Optimization:** 5-state char-level `StreamMarkupGuard` strips `<think>`, leaked DeepSeek DSML, `<tool_call>`, and fabricated stubs in real time with **zero false positives on math (`x < 10`, `0 < p < 1`)**, and deterministically rescues leaked DSML back into canonical `ToolCall`s. On the wire, `source_provider` tags isolate foreign reasoning blocks across provider switches, while `classify_upstream_400_fallback` auto-heals up to 5 attempts/step (`temperature`, thinking params, `reasoning_content`, `stream=False`, and `tool_choice="none"` history flattening).
- **vs. AWS Strands:** Eliminates cross-provider reasoning conflicts (`#1993`), raw reasoning/tool tag leaks, and fragile proxy 400 failures out of the box.

### 4. Official SDKs at `max_retries=0` + Zero-Graph `call_id` Idempotency & Built-In FinOps Routing
- **Why:** Hiding official SDKs behind laggy abstractions breaks vendor features, while letting SDKs retry blindly breaks key rotation and cost failover; meanwhile, parallel-tool interrupts need crash-safe idempotency without DAG boilerplate.
- **Optimization:** Direct `AsyncOpenAI` / `AsyncAnthropic` / `google.genai.Client` at `max_retries=0` hands full control to `FailoverRouter` (multi-key round-robin, `60s` transient / `10m` auth-billing circuit breakers, live-priced cheapest-first Vision-safe failover, `85%` budget soft-cap economy degrade). Paired with atomic `call_id` `TurnCheckpoint` logs and USD-sliced `economy` subagents (with unused-budget refund & interrupt bubbling), the entire resilience + cost stack lives inside one lightweight Python loop.
- **vs. AWS Strands:** Delivers production FinOps routing, crash-safe parallel-tool idempotency, and bounded-budget subagents with zero external gateway or graph engine.

---

## Development & Tests

```bash
uv venv .venv
uv pip install --python .venv/bin/python -e ".[dev]"
.venv/bin/pytest -v
.venv/bin/ruff check src tests
```

## License

MIT © 2026 OneClick Harness Contributors
