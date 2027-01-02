<div align="center">

[![NeoHub · AI-native interest groups](docs/media/en/cover.webp)](docs/media/en/tour.mp4)

# NeoHub

**Work with people and AI agents in groups, remember shared decisions and turn conversations into reusable work.**

**English** · [简体中文](README.zh-CN.md) · [36-second silent tour](docs/media/en/tour.mp4) · [Group intelligence](#group-intelligence) · [Technical architecture](#technical-architecture) · [Group memory](#ai-native-group-context-and-memory) · [Recovery and replay](#context-recovery-and-event-replay) · [Quick start](#quick-start) · [Setup](#connect-your-services)

`Web`　`macOS · Apple Silicon`　`Admin console`　`Self-hosted`　`0.5.0`

</div>

NeoHub gives your group a chat and a shared shelf of references. Each member gets a personal workspace to draw, create files with an agent and reuse those files in another conversation.

[Local demo](#try-starlight-gallery) · [Docker Core](#docker-core) · [Contribute](CONTRIBUTING.md) · [Changes](CHANGELOG.md)

### Why NeoHub

- **Remember decisions.** See who confirmed a group rule and when.
- **Trace answers.** Follow a citation back to a discussion or a specific reference version.
- **Own your drafts.** Take selected context into your workspace and submit a copy for review.

[Three local walkthroughs](docs/group-guide.md) · [10 bilingual templates](examples/templates) · [Contribute a template](CONTRIBUTING.md)

## Quick start

### Docker Core

```sh
git clone https://github.com/melonlee/NeoHub.git
cd NeoHub
docker compose up -d --build
docker compose exec core npm run admin:init -- you@example.com
```

Use Compose 2.24+. Replace the email, set a password and [sign in](http://127.0.0.1:3001/login). Only loopback is published. Back up the core-data volume before upgrades. Stop with `docker compose down`. Core includes groups, the Library and administration. Configure a model for group answers and an image provider for drawing. Personal Chat and Build file tasks default to CCB, excluded from Core.

With Node 24 on the host, run `npm run configure`. Confirm the provider before testing its catalog and saving the selected model and key in .env.local. Run `npm run doctor` to check the catalog, then `docker compose up -d --force-recreate`. This does not test generation or tools. Container localhost refers to the container itself. Use a reachable provider origin. Restrict registration and configure HTTPS before public access.

### Local source

Tested on an Apple Silicon Mac with Node.js 24, npm 11, Git and Xcode Command Line Tools. Use a fresh data directory. Keep an existing local environment file if you have one.

```sh
npm ci
cp -n .env.example .env.local
```

### Try Starlight Gallery

Run `npm run demo` and sign in using the temporary URL and account printed in your terminal. In Groups, open 星光画廊 and ask “@Nova What do the gallery guidelines say about clicking a star?” Check the citation, choose **Continue in workspace**, then ask Chat for an exhibition page. In a new chat, select the page from the Library and request an “open call”. Submit the resulting Markdown file to the group and review it under **Submissions**.

The demo uses scripted replies, images and files. Build opens in standby. No keys or CCB installation are needed. Press Ctrl+C to stop and remove the temporary database.

### Set up your own instance

Local storage is the default. To use **MySQL 8.4**, [configure a dedicated empty database](docs/mysql.md) before creating the administrator. For an existing instance, stop the server, back up the data and run `npm run db:import:mysql` before restarting.

1. Keep `NEOHUB_HOST=127.0.0.1`. Before accepting registrations, run `npm run admin:init -- you@example.com` with your email and enter the password at the prompt. Repeating the command leaves passwords and existing user roles intact.
2. Run `npm run dev`, [sign in](http://127.0.0.1:5173/login) and issue invitations in Admin. The first administrator gets Creator. Build voice, HD images and group creation require Creator.
3. Set `NEOHUB_LAB_GROUP_SEEDS=1` before initial startup for optional sample groups. Legacy admin email settings only reserve addresses. Existing roles are preserved. Email ownership is unverified, so restrict registration before exposing the service.

You can explore accounts, navigation, groups and the empty Library without a provider. For web-only development, use `ELECTRON_SKIP_BINARY_DOWNLOAD=1 npm ci` if Electron fails to download. The desktop app needs its binary installed.

## How a group puts on an online exhibition

The Starlight Gallery team wants each star on its website to open a work of art. Mia asks the group, “@Nova What happens when someone clicks a star?” Nova answers with a citation to the guidelines on the group shelf.

![Nova cites the gallery guidelines in the group chat](docs/media/en/groups.webp)

Select a citation to check the [original passage](docs/media/en/citation.webp). A notice flags later edits. Choose **Continue in workspace** to review the excerpt before using it in a Chat draft or a Build file task.

![Review the answer and sources before continuing](docs/media/en/handoff.webp)

### Which version should Nova revise?

The blue version reveals a painting when you click a star. The orange one shows everything at once. When Mia says “@Nova Revise this one,” she can pick the blue version before sending. **Answer context** shows her question, the selected thread, the sources Nova received and which versions it cited.

| Pick the target before sending | Check the answer against its sources |
| --- | --- |
| ![Selecting a public message about the blue version](docs/media/en/clarify.webp) | ![Reviewing the thread, confirmed memory and source version](docs/media/en/context.webp) |

Choose **Review workspace brief** to edit the question, selected thread, answer, active memories and citations before taking them into Chat or Build. Unrelated recent messages stay out. New answers store a context record with message and version references, retrieval methods and relationship identifiers.

<details>
<summary>What if Mia wants to ask about using a pen name in private?</summary>

Mia can ask Nova privately. Only she sees the exchange at first.

![Mia asks Nova about pen names in private](docs/media/en/private.webp)

She can choose to share the answer with the group. A manager can then save the exchange to the shelf for future contributors.

![The shared answer in the group conversation](docs/media/en/shared.webp)

</details>

### Draw the last train to orbit

Open Draw in the composer, choose a format and describe the mountains, night sky and train. Download the illustration or use it as a reference for another edit.

![Draw controls and the illustration of a train in the night sky](docs/media/en/draw.webp)

### Build an interactive exhibit in Chat

Ask Chat for an HTML page that reveals the artwork, artist credit and a one-line story when a visitor clicks a star. Open the file alongside the conversation to preview the exhibit, inspect its source or download it.

![Chat with an interactive preview of Starlight Gallery](docs/media/en/preview.webp)

[See the file card before opening the preview](docs/media/en/chat.webp)

### Reuse the exhibit in the next open call

In a new chat, select `starlight-gallery.html` from the Library and ask for a Markdown invitation based on the last show.

![Selecting a gallery page from the Library in a new conversation](docs/media/en/pick.webp)

Once [the draft is ready](docs/media/en/followup.webp), find it alongside the page and illustration by date. **Your Library and the group shelf are separate.** Joining a group keeps your files private.

![The Library calendar with the artwork, gallery page and new invitation](docs/media/en/library.webp)

### Bring the open call back to the group

Submit a copy of a Markdown file or image from your Library. A manager checks the copy before it appears on the shelf. Rejection leaves the original intact.

![Submitting a copy of the invitation to Starlight Gallery](docs/media/en/submit.webp)

Open **Digest** to review decisions, questions and new references. Check the message count and allowance notice before generating. Private exchanges and deleted messages stay out. Follow a digest item or saved answer back to the discussion. Managers can revise notes and inspect versions. Owners can export a group template.

### Talk through edits in Build

Switch to Build to discuss a change by voice or start a file task. This is the standby screen before a call.

![Build ready for a voice session](docs/media/en/build.webp)

### Manage the community

Review group applications, see who runs each group and check its assistant settings. The admin console also handles invitation codes, user roles and usage reports.

![Starlight Gallery listed as live in the admin console](docs/media/en/admin.webp)

> Screenshots and video show the running app with fictional accounts, scripted model responses and prepared artwork. No live voice call was recorded. The sample gallery is not installed by default. See [distribution](#distribution) for license and runtime restrictions.

### Start from a group template

Search, preview, download and import templates when applying for a group. Review instructions and notes before choosing visibility. Type `@` at the start of a message for Scout (research), Pixel (design), Patch (implementation) or Review (acceptance). One assistant responds per turn using the shared model, references and the asker's allowance. These specialists have no tool access.

![Group template catalog](docs/media/en/catalog.webp)

### Shared projects and decisions

Open **Projects** or **Link project** on a public message. Create a task, claim it and request review. Group managers can accept or return it. Save Markdown, TXT, JSON or HTML as text, linking the copy to a task, discussion and note version. Managers can approve and restore older content as a new version. Remove private content first. All members can read the full project history. Each project allows 12 files, 40 versions per file and 1 MiB total. Copy your draft before reloading a stale revision.

Group memory distinguishes decisions, constraints, preferences, goals, progress, open questions and background knowledge. Set an expiry or explicitly supersede a decision. Retired versions stay on the shelf and are excluded from routine retrieval. Reply to one message and add up to three other public references. Simple weekday and color conflicts offer a one-time override without editing decisions. Find current tasks and decisions in the digest.

![Group tasks and reviewed files](docs/media/en/projects.webp)

For public groups, expand **Showcase** on a file. Author consent, manager approval and publication are separate steps. Visitors can see the filename, version and plain text, including HTML source. [Check the publication and withdrawal rules](docs/group-guide.md).

## Group intelligence

> When are entries due, why did the deadline move, and who is updating the call for artists?

A group member can check the Friday deadline on the shelf, follow the decision back to the discussion, then find the person who claimed the update and the file they submitted.

![How hybrid search, reviewed memory and project relationships inform an answer](docs/media/en/flow.webp)

### Find the source in your own words

Ask “When should I send my painting?” to find a note about the artwork deadline. Open **Answer context** to check the passage, its version and whether the assistant cited it. NeoHub merges keyword and semantic rankings. If the embedding service fails, keyword search still works.

| From a question to a passage | From a task to a decision and a file |
| --- | --- |
| [![Semantic match and cited passage](docs/media/en/semantic.webp)](docs/media/en/semantic.webp) | [![A task linked to its project, assignee, decision and file revision](docs/media/en/graph.webp)](docs/media/en/graph.webp) |

### Let the group choose what to remember

Choose **Suggest memory** on a public member message. Owners can also turn on automatic extraction in **Group memory**. Each batch of 20 new public member messages can produce suggestions with quotes. Group managers can edit, merge, replace or dismiss them. Pending suggestions stay out of answers. Extraction skips private exchanges and assistant replies.

Open **Knowledge graph** to follow up to two recorded links from a memory, project, task or file. Jump back to the discussion or select a project to ask about it. The graph distinguishes the person who confirmed a decision from the task assignee and the file author.

| Review a suggestion | Manage models and usage |
| --- | --- |
| [![Review a quote, category and expiration](docs/media/en/suggestions.webp)](docs/media/en/suggestions.webp) | [![Independent controls for retrieval, extraction and the graph](docs/media/en/intelligence.webp)](docs/media/en/intelligence.webp) |

These screenshots show the running local demo with sample messages and scripted model responses. **All three features default to off.** Instance admins can enable them separately under **Admin console → Interest groups → Group intelligence**. Web and macOS share the server configuration. SQLite or MySQL stores the vectors and relationships. Review [setup, data sharing and checks](docs/group-intelligence.md) before enabling a provider.

## Technical architecture

![Groups clarify references, select threads and reviewed memory, and track sources. Members can take a brief into Claude Code Best for file tasks.](docs/media/en/architecture.webp)

**Where does work run?** Web runs the agent and keeps workspace files on the server. On macOS, Electron starts a local Node.js process, so tasks and files stay on the Mac. Both clients use the self-hosted server for accounts, group references, model access and quotas. The server can store its data in [MySQL](docs/mysql.md).

**How does the CC agent core work?** Chat and Build use the same [runtime adapter](docs/runtime-adapter.md) for file tasks. Setup builds **Claude Code Best (CCB)** separately with Bun. The adapter starts it as a Node.js subprocess and exchanges instructions, session events and permission requests over `stream-json`. The agent calls the model gateway with a per-run token. The workspace streams progress over SSE and saves generated files to the Library for reuse.

### AI-native group context and memory

The group is discussing two exhibit pages, one blue and one orange. When Mia says “Revise this one,” Nova needs to know which page she means and which requirements the group has agreed on.

- **Clarify the target.** For short references like this, NeoHub holds the draft. Pick a public message, add detail or choose **Send without history**. Until you confirm, the group sees no post and the model receives no request. More complex conflicts rely on the assistant asking a follow-up and need human review.
- **Choose the conversation.** A reply follows up to six public messages in the selected thread. An ordinary question uses up to eight recent public messages. Private exchanges and deleted messages stay out of that history. Sending without history still allows group memory and shelf search.
- **Confirm lasting decisions.** In **Group memory**, owners and group admins can review and confirm up to 32 active notes of 600 characters each. Each answer receives up to four selected by retrieval relevance, category and recency. Edits require fresh confirmation. Explicit history questions can retrieve retired notes with a status label. Suggestions and AI answers never become group decisions automatically.

| Confirm the gallery guidelines | Compare the revised note with the earlier version |
| --- | --- |
| [![A confirmed memory with its reviewer and date](docs/media/en/memory.webp)](docs/media/en/memory.webp) | [![The new Friday deadline and the earlier guidelines in Version history](docs/media/en/versions.webp)](docs/media/en/versions.webp) |

### Context recovery and event replay

**Check what informed an answer.** Open **Answer context** under a new reply to see the question, selected messages, sources supplied to the assistant and versions it cited. Select a message to return to the discussion. NeoHub checks access again, hides deleted content and flags changed sources. Owners and group admins can inspect the last 20 previous versions of a note in **Version history**.

Suppose Mia adds a Friday deadline after Nova answers. The old answer flags the change so members can check what the guidelines said at the time. To continue the work, select **Review workspace brief**, edit the excerpt and take it to Chat or Build.

| What happened | How NeoHub recovers |
| --- | --- |
| The client reconnects | Groups catch up on visible message changes by revision. Tasks resume the event stream after the last sequence number and skip duplicates. Replaying events updates the display without executing tools again. |
| You reopen a task | The server loads a saved snapshot and applies later events in order to reconstruct recorded text, tool steps, file references and task status. |
| A model connection drops | For eligible transient errors, NeoHub can attempt to continue the same task up to twice if the runtime session is recoverable and its task token is still valid. |
| The task host restarts | Saved progress remains visible. Interrupted tasks are marked failed. Check the files already created before retrying to avoid repeating external actions. |

<details>
<summary>How can developers verify replay?</summary>

With an authorized session, open an SSE connection to `/api/groups/{slug}/events?after={rev}` or `/api/runs/{id}/events?after={seq}` using the last revision or sequence number received. The group stream sends up to 500 changed messages per connection before switching to live updates. It retains the current state of each message. It cannot replay every token of an earlier reply or recover deleted text.

</details>

### Real-time voice in Build

![Audio, tool calls and task events between Build, the Node.js voice relay, Seeduplex and the CC agent core](docs/media/en/voice-flow.webp)

Build captures 16 kHz mono PCM in 20 ms frames. The Node.js relay at `/api/lab/voice` carries audio and transcripts over WebSocket. The client plays replies at 24 kHz. The voice provider key stays on the server.

Ask “Turn this painting into an exhibit page” and Seeduplex can call `start_task`. On Web, the server starts the task. On macOS, a desktop bridge starts it on your Mac. You can keep talking as files appear in the workspace. The assistant reads out a summary when the task finishes.

## Connect your services

Set secrets only in the server environment. Restart after changes. Keep keys out of browser variables and desktop builds.

Set `LLM_BASE_URL` to the compatible API endpoint, `LLM_MODEL` to the model ID and `LLMKEY` to the server key. To use lowercase `llmkey`, replace the uppercase variable name in the example.

| Feature | Variables | Requirements |
| --- | --- | --- |
| Chat, Build tasks and group assistant | `LLM_BASE_URL`, `LLMKEY`, `LLM_MODEL`, `NEOHUB_MODELS` | OpenAI-compatible model listing and tool calls. Replace the wildcard with allowed model IDs before granting access. |
| Draw and edit | `IMAGE_API_URL`, `IMAGE_API_KEY`, `IMAGE_MODEL`, `IMAGE_EDIT_MODEL` | Images generation and edits with Base64 responses. The edit model defaults to the generation model. |
| Build voice | `SEEDUPLEX_API_KEY` | Seeduplex and microphone permission |

For local Ollama set `LLM_PROVIDER=ollama` and an installed `LLM_MODEL`. It defaults to `http://127.0.0.1:11434/v1` and ignores LLMKEY. Other compatible endpoints support `LLM_API_FORMAT=chat-completions` or `responses`. Web operators may [supply a trusted runtime module](docs/runtime-adapter.md). Legacy FANTASY_ server keys are accepted. NEOHUB_ takes priority within a configuration layer.

### Install Claude Code Best (CCB)

The source archive includes the adapter, setup scripts and compatibility patches. Try `npm run demo` for scripted examples. Group answers use the language provider directly and drawing uses the image provider. Real file tasks in Chat and Build require a separate runtime.

Read the [upstream education and research restriction](https://github.com/claude-code-best/claude-code/blob/77a7934e15d69da13879112ed7db695c9ee7a52a/README_EN.md#license) first. For eligible use, prepare Git, Bun 1.3.11+ and the system sandbox on the machine that runs tasks. After `npm ci`, run this in the project root.

```sh
npm run agent:prepare
```

The script fetches pinned revision `77a7934`, builds in `.runtimes/` and uses a mock model to exercise the real CCB process. It reads a file and writes and archives `result.json`. Look for `"status": "completed"`. This check needs no model key. Configure the model and restart the server. Repeat setup if you move the checkout. Run `npm run agent:smoke` to retest an existing installation. See the [adapter interface](docs/runtime-adapter.md) for other runtimes.

### Web and Mac

Run `npm run build` and `npm start` for the [web app and API](http://127.0.0.1:3001). In a second terminal, run `npm run desktop`. Rebuild after UI changes. To use a remote server, supply an HTTPS origin in `NEOHUB_CLOUD_URL` when launching Electron.

| | Web | macOS |
| --- | --- | --- |
| Conversations, files and task execution | On the host, with data in `.neohub/` | On this Mac, with access to selected local files and folders |
| Accounts, groups, allowances and administration | Self-hosted server | Same server |

The configured providers receive relevant requests. The Mac client uses the `~/NeoHub` workspace and `~/Library/Application Support/NeoHub` data paths. Full access permits local file and network operations. Desktop usage reporting is opt-in via `NEOHUB_USAGE_REPORTS=1`. Web activity is recorded on the host. Do not point this snapshot at an earlier product database.

![NeoHub running in the macOS desktop client with an English interface](docs/media/en/mac.webp)

### Checks

Import the [gallery](examples/templates/gallery.neohub.json), [book club](examples/templates/book-club.neohub.json) or [builders](examples/templates/builders.neohub.json) template when creating a group. Review the notes and instructions, choose a new slug and submit for approval.

See the [runtime adapter guide](docs/runtime-adapter.md) and run `npm run test:runtime` for the standalone fixture. For the browser regression, install Chrome and run `npm install --no-save --package-lock=false playwright-core` followed by `npm run test:demo`.

```sh
npm run build
npm test
# Optional, after agent setup
FANTASY_TEST_CCB_REAL=1 npm test
npm run agent:smoke
```

## Distribution

Original code is licensed under [Apache-2.0](LICENSE). See [exclusions and third-party notices](THIRD_PARTY.md). The pinned CCB runtime describes educational and research use in its [upstream README](https://github.com/claude-code-best/claude-code/blob/77a7934e15d69da13879112ed7db695c9ee7a52a/README_EN.md#license). The source archive excludes the runtime and includes integration scripts and patches. Desktop packaging embeds the runtime. Resolve redistribution rights before release. See [scope and release checks in Chinese](docs/open-source-scope.md).

[Roadmap](ROADMAP.md) · [Security](SECURITY.md)
