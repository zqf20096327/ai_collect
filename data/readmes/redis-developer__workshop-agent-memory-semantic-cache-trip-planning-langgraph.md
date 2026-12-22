# Workshop: Reuse Knowledge for Agentic AI

Learn how to provide your agent with working and long-term memory, and cut cost and latency by reusing what it already knows.

## Table of contents

- [Introduction](#introduction)
- [Set up](#set-up)
- [Run the application](#run-the-application)
- [Workshop instructions](#workshop-instructions)
- [If something looks wrong](#if-something-looks-wrong)
- [Resources](#resources)
- [Learn more](#learn-more)
- [Maintainers](#maintainers)

## Introduction

You will give a trip-planning agent two kinds of memory: what was said in this conversation, and what it should remember about the traveler next time. You will also add a semantic cache, so the agent can skip redundant LLM calls by reusing answers it already has.

- The agent runs on [LangGraph](https://langchain-ai.github.io/langgraph/), [FastAPI](https://fastapi.tiangolo.com/) and OpenAI.
- It finds places and the weather with [Google Maps](https://developers.google.com/maps/ai/maps-experience-agent-tools/reference/mcp).
- Everything it remembers is kept in [Redis Agent Memory](https://redis.io/docs/latest/develop/ai/context-engine/agent-memory/?utm_source=devrel&utm_medium=workshop).
- The answers it reuses are stored in a Redis semantic cache, which the app accesses through the [RedisVL](https://redis.io/docs/latest/develop/ai/redisvl/?utm_source=devrel&utm_medium=workshop) library.

![The trip planner: place cards on the left, the chat and the steps the agent took on the right](docs/images/trip-planner.png)

## Set up

Pick **one** of these three ways to run the workshop. Each step below shows the command for each of them where they differ.

**Option 1: Docker** (nothing to install except [Docker](https://docs.docker.com/get-started/get-docker/)): get the code, then follow the steps below. Where a step has a `uv` command, the Docker command is next to it.

**Option 2: GitHub Codespaces** (nothing to install): open the repository in a Codespace.

**Option 3: Your machine** (needs [uv](https://docs.astral.sh/uv/); it fetches Python 3.15 for you): get the code, then install uv with one of these (see the [installation guide](https://docs.astral.sh/uv/getting-started/installation/)):

- macOS with Homebrew: `brew install uv`
- macOS and Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

> [!IMPORTANT]
> Already have uv? Make sure it is recent: it must be version 0.13.9 or newer to find Python 3.15. Check with `uv --version`, and update with `uv self update` (or `brew upgrade uv` if you installed it with Homebrew).

Then install the packages once:

```bash
uv sync
```

## Set environment variables

```bash
cp .env.example .env
```

Each step below gives you environment variables. Put them in `.env`, or in a Codespace add them as secrets (when it asks, or in your Codespaces settings).

### 1. OpenAI API key

Create a key on the [OpenAI API keys page](https://platform.openai.com/api-keys). This is your `OPENAI_API_KEY`.

### 2. Google Maps API key

The agent finds places and the weather through Google's own [Google Maps MCP server](https://developers.google.com/maps/ai/maps-experience-agent-tools/reference/mcp). It needs a key to connect. In the [Google Cloud console](https://console.cloud.google.com/), use a project with billing enabled, enable the **Maps Experience agent tools** API, and create an API key. This is your `GOOGLE_MAPS_API_KEY`.

### 3. Redis Agent Memory

The agent keeps everything it remembers in a Redis Agent Memory service, which lives on a Redis database in Redis Cloud. Set them up in one of two ways.

#### Option 1: Set up Redis Agent Memory automatically

1. In the [Redis Cloud console](https://cloud.redis.io/), open **Access Management → API Keys**. Copy the **API account key**, and create an **API user key** (it is shown only once). Put them in your `.env`, or in a Codespace add them as secrets:

   ```text
   REDIS_API_ACCOUNT_KEY=your_api_account_key
   REDIS_API_USER_KEY=your_api_user_key
   ```
2. Create a database by following [Set up a Redis database](docs/setup/redis-database-setup.md), and copy its `REDIS_URL` into your `.env`. Then run the script with the ID of your database (it is on the database page):

   ```bash
   uv run python scripts/create_agent_memory.py --database-id <database-id>
   ```

   **With Docker:**

   ```bash
   docker compose run --rm app python scripts/create_agent_memory.py --database-id <database-id>
   ```

   Have an Essentials subscription and want the script to create the database too? Skip the database guide and pass `--subscription-id <subscription-id>` instead. Add `--dry-run` to see what it would do without sending anything. All the scripts are described in [docs/scripts.md](docs/scripts.md).

This creates the Agent Memory service with the settings in the manual guide, adds the `traveler_preference` memory type, and fills in `REDIS_URL` (when it created the database), `IRIS_AGENT_MEMORY_URL`, `IRIS_AGENT_MEMORY_STORE_ID` and `IRIS_AGENT_MEMORY_API_KEY` in your `.env`.

#### Option 2: Manual setup via Redis Cloud Console

Follow the guides. Each one adds its own values to your `.env`:

| What | What it is for | Values it adds to `.env` | Set up by hand |
|---|---|---|---|
| Redis database | Holds the semantic cache, and the service's data | `REDIS_URL` | [Guide](docs/setup/redis-database-setup.md) |
| Agent Memory | Remembers the conversation and what each traveler likes | `IRIS_AGENT_MEMORY_URL`, `IRIS_AGENT_MEMORY_STORE_ID`, `IRIS_AGENT_MEMORY_API_KEY` | [Guide](docs/setup/redis-agent-memory-setup.md) |

### 4. Check it

```bash
uv run python scripts/check.py
```

With Docker (the first time, this builds the image, which takes a few minutes):

```bash
docker compose run --rm app python scripts/check.py
```

It tests your memory service, OpenAI and Google Maps, and says what is missing or wrong.

## Run the application

### Option #1: Start the app (with Docker)

```bash
docker compose up --build
```

Open http://localhost:3000 and type a name to log in. The name is the traveler's ID, so what the agent learns about you is kept under it.

### Option #2: Start the app with uv

Run this on your machine or in a Codespace:

```bash
uv run uvicorn backend.main:app --port 3000 --reload      # restarts when you save a file
```

Open http://localhost:3000 (in a Codespace, open port 3000) and type a name to log in. The name is the traveler's ID, so what the agent learns about you is kept under it.

### See the finished app (optional)

```bash
./solve run --port 5010
```

With Docker (the app must be running):

```bash
docker compose exec app ./solve run --port 5010
```

Open http://localhost:5010 (in a Codespace, open port 5010).

## Seed some sample data

### The users

Run the following to create sample data for a few users: 

```bash
uv run python scripts/seed_agent_memory.py
```

With Docker:

```bash
docker compose run --rm app python scripts/seed_agent_memory.py
```
This will give three sample travelers (ashwin, bhavana and kyle) some memories already, so there is something to find in exercises 4 and 5. Pick one of them on the login page to use them. Add `--reset` to delete their memories and start them over.

### Seed the semantic cache (for exercise 6)

```bash
uv run python scripts/seed_semantic_cache.py
```

With Docker:

```bash
docker compose run --rm app python scripts/seed_semantic_cache.py
```

This fills the cache with answers to 15 questions about popular places (Goa, Bali, Paris, New York and more), each with its place cards, so there is something to find in exercise 6. It uses the database from your `REDIS_URL`.

It is safe to run again: it empties the cache first, including any answer the cache kept by itself in exercise 7, then adds these answers.

## Workshop instructions

You spend your time on the memory code. The rest of the app is already written. The app you start with has no memory at all, and each exercise adds one piece.

To see how the pieces fit together, and which ones each exercise adds, open the [architecture diagram](frontend/architecture.html). With the app running, it is at http://localhost:3000/architecture.html.

### How to work on the files (your choice)

**In your own editor.** Open the files from the table, edit them and save. The running app only sees what you save, and `--reload` restarts it when you do.

**Or run them as notebooks in JupyterLab (optional).** The exercise files can be run cell by cell, so you can try a step on its own before the app uses it. Register the kernel once (a Codespace and Docker already have it; with Docker, JupyterLab is already running at http://localhost:8888, so skip these two commands), then start JupyterLab:

```bash
uv run python -m ipykernel install --sys-prefix --name workshop-agent-memory-semantic-cache-trip-planning-langgraph --display-name "Reuse Knowledge for Agentic AI" --env PYTHONPATH "$(pwd)"
uv run jupyter lab
```

Right-click an exercise file and choose **Open With → Notebook**. When it asks for a kernel, choose **Reuse Knowledge for Agentic AI**: it is the one with this project's packages, so a cell that says a module is missing is on another kernel.

### Overview

#### Part 1: Agent memory

| Exercise | What to do |
|---|---|
| 1. See what no memory looks like | Run the app and watch it forget |
| 2. Working memory | Remember the conversation so far |
| 3. Storing long-term memory | Let the model save a lasting fact |
| 4. Retrieving long-term memory (the model decides) | Let the model search what it saved |
| 5. Retrieving long-term memory (the code decides) | Look up memories before the agent runs |

#### Part 2: Semantic cache

| Exercise | What to do |
|---|---|
| 6. Semantic caching: check the cache | Find a stored answer for a question with a similar meaning, and skip the agent on a match |
| 7. Semantic caching: store in the cache | Keep answers that are worth reusing, so similar questions find them |

### Exercises

Where to write: look for `# TODO` in the files.

> [!TIP]
> Stuck? You have two ways to get the solution:
>
> - **Copy it from the file.** Under each step there is a collapsed **Show solution** block with the finished code. Open it and copy what you need. It shows when you open the file as a notebook in JupyterLab, or in VS Code's notebook view.
> - **Run `./solve`.** Each step gives a `./solve` command. It saves your version of the files in `.solve-backup/`, then copies the finished code over them. A solution includes what the earlier steps in the same file did, so run them in order if you skip one. `./solve all` runs every step. On Windows, run it as `python solve 2a`. With Docker, run it as `docker compose run --rm app ./solve 2a`.

#### Exercise 1: See what no memory looks like

Nothing to write. Run the app and ask for a 3-day food trip in Tokyo, then say your budget is mid-range and ask for a plan. Then press **New session** and ask "can you adjust it for a family of four?". The assistant has no idea what you mean. Without memory, every conversation starts from nothing.

---

#### Exercise 2: Working/Session Memory

Make the agent remember the conversation so far.

**Step A.** Write two functions. One saves a message to the session in Redis Agent Memory, whether it's from the traveler, or the response from the assistant. The other fetches the conversation for that session: the earlier messages from both the traveler and the assistant, in order, plus a summary of the older ones.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_memory/session_memory.py"><code>session_memory.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 2a</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 2a</code></td></tr>
</table>

**Step B.** Load the conversation before the agent runs, and save the turn after it. Ask "which city did I just ask about?" to try it. Then change how many of the latest messages the model gets (`MAX_MESSAGES_IN_PROMPT`), and watch what it forgets.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/index.py"><code>index.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 2b</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 2b</code></td></tr>
</table>

Apply all steps in this exercise:

<table>
  <tr><th align="left">On local</th><td><code>./solve 2</code></td></tr>
  <tr><th align="left">With Docker</th><td><code>docker compose run --rm app ./solve 2</code></td></tr>
</table>

---

#### Exercise 3: storing long-term memory (the model decides)

Make a lasting fact outlive the conversation.

**Step A.** Create a long-term memory with its text, its owner (the traveler), a type (semantic for a preference, episodic for something that happened) and topics.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_memory/long_term_memory.py"><code>long_term_memory.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 3a</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 3a</code></td></tr>
</table>

**Step B.** Write the `save_memory` tool and give it to the agent, by adding it to the `memory_tools` list at the bottom of its file. Say "I'm vegetarian", then open the **Memory** tab.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/tools/memory_tools.py"><code>memory_tools.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 3b</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 3b</code></td></tr>
</table>

Apply all steps in this exercise:

<table>
  <tr><th align="left">On local</th><td><code>./solve 3</code></td></tr>
  <tr><th align="left">With Docker</th><td><code>docker compose run --rm app ./solve 3</code></td></tr>
</table>

The service also reads each conversation and extracts memories on its own, about 5 minutes after the turn. `save_memory` writes straight away, and the model chooses what to keep.

---

#### Exercise 4: retrieving long-term memory (the model decides)

Let the model look up what it saved.

**Step A.** Search a traveler's long-term memories by meaning, only their own, with an optional memory type.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_memory/long_term_memory.py"><code>long_term_memory.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 4a</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 4a</code></td></tr>
</table>

**Step B.** Write the `search_memories` tool and add it to the `memory_tools` list. Start a new session and ask for something in different words, such as "any food restrictions I should remember?". The search is by meaning, not by keyword.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/tools/memory_tools.py"><code>memory_tools.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 4b</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 4b</code></td></tr>
</table>

Apply all steps in this exercise:

<table>
  <tr><th align="left">On local</th><td><code>./solve 4</code></td></tr>
  <tr><th align="left">With Docker</th><td><code>docker compose run --rm app ./solve 4</code></td></tr>
</table>

---

#### Exercise 5: retrieving long-term memory (the code decides)

Instead of waiting for the model to ask, look up memories before the agent runs, so it has them from the first word.

- Write `retrieve_memories` in `nodes.py`, which searches for what the traveler just said.
- Log in as `ashwin`, say "hey", and see what the agent already knows. Then try logging in as your own user.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/nodes.py"><code>nodes.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 5</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 5</code></td></tr>
</table>

---

#### Exercise 6: semantic caching, check the cache

A question that was already answered does not need the agent again. Check the cache first, and if a similar question is in it, return that answer straight away. The cache is stored in the Redis database from your `REDIS_URL`, and the app accesses it through RedisVL's [semantic cache](https://redis.io/docs/latest/develop/ai/redisvl/user_guide/how_to_guides/llmcache/?utm_source=devrel&utm_medium=workshop). It compares the meaning of questions, not their words.

**Seed the cache.** Fill the cache with answers to 15 questions about popular places (Goa, Bali, Paris, New York and more), the way the traveler memories were seeded. Each answer comes with its place cards:

```bash
uv run python scripts/seed_semantic_cache.py
```

With Docker: `docker compose run --rm app python scripts/seed_semantic_cache.py`

**Step A.** Look a question up in the cache, so that a question with a similar meaning finds the stored answer and its cards.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/semantic_cache/public_cache.py"><code>public_cache.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 6a</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 6a</code></td></tr>
</table>

**Step B.** Write `check_cache` in `nodes.py`. On a hit the graph ends there, and on a miss it goes on to the agent. Start a new session and ask "What should I see in Paris?".

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/nodes.py"><code>nodes.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 6b</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 6b</code></td></tr>
</table>

Apply all steps in this exercise:

<table>
  <tr><th align="left">On local</th><td><code>./solve 6</code></td></tr>
  <tr><th align="left">With Docker</th><td><code>docker compose run --rm app ./solve 6</code></td></tr>
</table>

---

#### Exercise 7: semantic caching, store in the cache

Let the cache fill itself. After the agent answers, keep the question and its answer to be reused for others.

**Step A.** Store a question together with its answer in the cache.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/semantic_cache/public_cache.py"><code>public_cache.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 7a</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 7a</code></td></tr>
</table>

**Step B.** Write `store_in_cache` in `nodes.py`. Ask something you haven't asked before, then ask it again: the second answer comes from the cache.

An answer with the weather, one written with a traveler's memories, one without places, or follow-up questions such as "and the second one?" are left out.

<table>
  <tr><th align="left">Relevant files</th><td><a href="backend/modules/ai/agent_workflow/nodes.py"><code>nodes.py</code></a></td></tr>
  <tr><th align="left">Apply the solution</th><td><code>./solve 7b</code></td></tr>
  <tr><th align="left">Apply the solution (Docker)</th><td><code>docker compose run --rm app ./solve 7b</code></td></tr>
</table>

Apply all steps in this exercise:

<table>
  <tr><th align="left">On local</th><td><code>./solve 7</code></td></tr>
  <tr><th align="left">With Docker</th><td><code>docker compose run --rm app ./solve 7</code></td></tr>
</table>

## If something looks wrong

See [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Resources

- [Try Redis free](https://redis.io/try-free/?utm_source=devrel&utm_medium=workshop)
- [Redis Agent Memory](https://redis.io/docs/latest/develop/ai/context-engine/agent-memory/?utm_source=devrel&utm_medium=workshop)
- [LangGraph](https://langchain-ai.github.io/langgraph/)
- [Google Maps MCP server](https://developers.google.com/maps/ai/maps-experience-agent-tools/reference/mcp)

## Learn more

- [What is agent memory?](https://redis.io/blog/what-is-agent-memory?utm_source=devrel&utm_medium=workshop)
- [Which AI agent memory should you use?](https://redis.io/blog/which-ai-agent-memory-should-you-use/?utm_source=devrel&utm_medium=workshop)
- [When to cache, and when not to: semantic caching in agentic AI](https://dev.to/redis/semantic-caching-in-agentic-ai-determining-cache-eligibility-and-invalidation-5d7g)

## Maintainers

- **Ashwin Hariharan** - [LinkedIn](https://www.linkedin.com/in/iyerashwinhariharan/)
- **Bhavana Giri** - [LinkedIn](https://www.linkedin.com/in/bhavana-anant-giri-0a43109b/)
