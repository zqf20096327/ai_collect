<p align="center">
  <img src="assets/chatway-logo.png" alt="Chatway" width="96" height="96">
</p>

<h1 align="center">Chatway MCP Server: Connect AI Agents to Customer Support</h1>

<p align="center">
  Let ChatGPT, Claude, Gemini, Grok Build, and other AI agents read and manage your
  <a href="https://chatway.app">Chatway</a> live chat conversations, support tickets, and contacts.
</p>

<p align="center">
  <a href="https://developers.chatway.app/mcp/guides.mcp_create_account"><strong>Get started with Chatway MCP</strong></a> ·
  <a href="https://developers.chatway.app/mcp/guides.mcp_connect_clients">Setup guides</a> ·
  <a href="https://developers.chatway.app/mcp/guides.mcp_overview">Documentation</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/io.github.Chatway-app%2Fchatway/versions/latest">Chatway on the Official MCP Registry</a>
</p>

---

The Chatway MCP server connects AI agents to your Chatway inbox over the
[Model Context Protocol](https://modelcontextprotocol.io). Ask your assistant to find
conversations, summarize customer issues, reply to customers, assign agents, add private notes,
search your knowledge base, and organize contacts, all in plain language. Pair it with
[Chatway webhooks](#real-time-events-with-webhooks) to trigger your agents and workflows the moment
a new message or event happens.

**Available on every Chatway plan, including Free.** There is nothing to install or host and no
API key to manage. Connect Chatway to your AI client and create a free account during OAuth
authorization without setting a password, or sign in to your existing account.

[Chatway Live Chat](https://chatway.app) is an AI-powered customer support platform for live chat,
AI chatbots, WhatsApp, Facebook Messenger, Instagram, and more, with a shared team inbox,
automation, knowledge base, and mobile apps for iOS and Android.

| | |
|---|---|
| Server URL | `https://mcp.chatway.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.1 (create an account or sign in during authorization, no API key) |
| Who can connect | New users, who create a free account while connecting, and owners and admins of existing workspaces |
| Plans | All plans, including Free. Tags, custom data and Help Center management require a plan that includes those features. |
| Registry name | `io.github.Chatway-app/chatway` |

<p align="center">
  <img width="1280" height="800" alt="ChatGPT connected to Chatway through the Chatway MCP server, managing live chat conversations" src="https://github.com/user-attachments/assets/cf8e4e15-13d4-4c8f-a61e-0b6dc6e2db69" />
</p>

<p align="center"><em>
  Chatway MCP in action: Connect ChatGPT and other AI agents to your website live chat to manage
  customer conversations, reply to messages, and access your knowledge base. Use webhooks to
  trigger real-time workflows when new messages or events occur, allowing your AI agents to respond
  faster and automate customer support without constantly checking for updates.
</em></p>

## Quick start

No existing Chatway account is required. Connect Chatway to your MCP client and create a free
account directly during OAuth authorization, or sign in to your existing account.

1. Using Claude or Claude Code? [Connect the official Chatway connector](https://claude.ai/customize/connectors/id/chatway). Using ChatGPT or Codex? [Install the official Chatway plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac4cc03229c8191a4ee6465d9c514f8). For other clients, add `https://mcp.chatway.app/mcp` as a remote MCP connector.
2. Start the connection. Create a free Chatway account without a password, or choose **Sign in** if you already have an account.
3. Select the widgets, channels, and permissions to share and approve access.

   To manage Help Center content, enable Help Center access, select the Help Centers your assistant may use and grant the relevant permissions. Help Center access is disabled by default, including for existing connections.

4. Ask your assistant: "Show my latest unresolved Chatway conversations."

New users receive an email to verify their address and set a password later. Verifying signs out
other dashboard sessions; connected AI agents stay connected if you open the link in the browser
you signed up in, and otherwise need to reconnect. See
[Create a Chatway account with your AI agent](https://developers.chatway.app/mcp/guides.mcp_create_account).

## Supported clients

**Tested by Chatway**

| Client | Setup |
|---|---|
| ChatGPT | [Install the official plugin](#chatgpt) |
| Codex | [Install the official plugin](#codex) |
| Claude and Claude Code | [Connect the official connector](#claude) |
| Gemini CLI | [Install the extension](#gemini-cli) |
| Grok Build | [Install the plugin](#grok-build-formerly-cursor) |
| GitHub Copilot (VS Code) | [Add the server](#github-copilot-vs-code) |
| Cline | [Add the server](#cline) |
| goose | [Add the extension](#goose) |
| Replit | [Add to Replit](#replit) |
| Hermes Agent | [Install the plugin](#hermes-agent) |
| Kiro | [Add to Kiro](#kiro) |

**Works with any client that supports remote MCP servers with OAuth**

Grok, Devin, OpenCode, [Docker MCP Toolkit](#docker-mcp-toolkit), and others. See the
[step-by-step setup guides](https://developers.chatway.app/mcp/guides.mcp_connect_clients)
for each client.

## What you can do

| Area | Capabilities |
|---|---|
| Conversations | List and search conversations, read message history, resolve and reopen |
| Replies and notes | Reply to customers, add private notes for your team |
| Assignment | List agents, assign conversations, hand off from AI to a human agent |
| Contacts | Search contacts and view visitor details |
| Knowledge base | Search help articles to answer customer questions |
| Help Center management | List Help Centers, categories and articles; draft, edit, move, publish, unpublish and delete articles; create, rename, reorder, publish, unpublish and delete empty categories (eligible plans) |
| Tags and custom data | Tag conversations, add and update contact custom data (paid plans) |
| Website installation | Get your account's installation script and check whether Chatway is installed on a website |

See the [tool reference](https://developers.chatway.app/mcp/guides.mcp_tool_reference) for
every tool and its parameters.

## Agent Skills: Ready-to-use AI Customer Support Workflows

[![Skills.sh Installs](https://skills.sh/b/Chatway-app/chatway-mcp-server)](https://skills.sh/Chatway-app/chatway-mcp-server)

Make your AI agents more powerful with **Chatway Agent Skills**, ready-to-use workflows that help ChatGPT, Claude, Grok Build, Codex, and other compatible AI agents manage customer support through Chatway.

While the [Chatway MCP Server](https://mcp.chatway.app/mcp) gives AI agents access to your customer conversations, contacts, and support tools, **Agent Skills teach them how to use those tools to complete specific customer support tasks.**

### Available Agent Skills

| Skill | What it does |
|---|---|
| [**Support Triage**](skills/chatway-support-triage/SKILL.md) | Review unresolved conversations, identify customers waiting for replies, and prioritize urgent support requests. |
| [**AI Reply Assistant**](skills/chatway-ai-reply-assistant/SKILL.md) | Draft accurate customer support responses using conversation history and your knowledge base. Send replies with your approval. |
| [**Smart Routing**](skills/chatway-smart-routing/SKILL.md) | Identify conversations requiring human attention, recommend the right agents, and assist with assignments and handoffs. |
| [**Customer Context**](skills/chatway-customer-context/SKILL.md) | Retrieve customer conversation history, identify previous issues, and summarize important details before responding. |
| [**Support Insights**](skills/chatway-support-insights/SKILL.md) | Analyze support conversations, identify recurring customer issues, and discover opportunities to improve your knowledge base and support workflows. |
| [**Install Chatway**](skills/chatway-install/SKILL.md) | Install Chatway live chat and AI chatbot on a website: detects the framework or platform (Next.js, React, Vue, Shopify, Wix, WordPress, Webflow and more), adds the script once, and verifies it. |
| [**Real-time Events**](skills/chatway-real-time-events/SKILL.md) | Subscribe to Chatway MCP Events and handle new conversations, visitor messages, assignments, resolutions, and human handoff requests as they happen. |
| [**Connect Channels**](skills/chatway-connect-channels/SKILL.md) | Connect WhatsApp Business, Facebook Messenger, Instagram and email to your Chatway inbox: checks what's already connected, guides you through each channel's sign-in, and confirms it with a test message. |

### Install Chatway Agent Skills

Install the skills directly from the official Chatway GitHub repository:

```bash
npx skills add Chatway-app/chatway-mcp-server
```

Or install a specific skill:

```bash
npx skills add Chatway-app/chatway-mcp-server --skill chatway-support-triage
```

Then connect your AI agent to the Chatway MCP server:

`https://mcp.chatway.app/mcp`

[View Chatway MCP setup guides](https://developers.chatway.app/mcp/guides.mcp_connect_clients)

Agent Skills and MCP connections are separate. Your AI client must support installing or loading Agent Skills, and you must separately authorize the Chatway MCP connection. Skill availability and installation methods vary by client.

### Example Prompts

Once installed, ask your AI agent:

- "Review my unresolved Chatway conversations and prioritize the ones needing attention."
- "Draft responses for customers waiting for a reply, but don't send them yet."
- "Find conversations that require human support and recommend who should handle them."
- "Summarize this customer's previous conversations and outstanding issues."
- "Analyze this week's support conversations and identify the most common customer problems."
- "Install Chatway live chat and AI chatbot on my website."
- "Connect my WhatsApp Business number and Instagram account to Chatway."

**Why use Chatway Agent Skills?**

- **Save time:** Turn complex customer support workflows into simple natural-language requests.
- **Get better AI responses:** Help agents follow structured workflows using actual conversation history and knowledge-base content.
- **Keep humans in control:** Review proposed responses and approve sensitive actions.
- **Work with your favorite AI agents:** Use compatible Agent Skills clients alongside Chatway MCP.
- **Start for free:** Chatway MCP is available on all plans, including Free. Some capabilities require a paid plan.

[Explore Chatway Agent Skills](https://github.com/Chatway-app/chatway-mcp-server/tree/main/skills) | [Get started with Chatway MCP](https://developers.chatway.app/mcp/guides.mcp_create_account)

## Real-time events with webhooks

MCP lets your agent act in Chatway when you ask it to. [Chatway webhooks](https://developers.chatway.app/webhooks/guides.webhooks_overview)
work the other way: Chatway sends a signed HTTPS request to your endpoint as soon as something
happens, such as a new visitor message, a new conversation, or a new contact. Use webhooks to wake
up your AI agent or automation (n8n, Zapier, Make, or your own server) instead of polling, then let
it read and reply through MCP or the [Chatway API](https://developers.chatway.app).

Webhooks are available on all plans, including Free. Set them up in Chatway under
**Settings → Developer Tools → Webhooks**.

### Example: Automatically answer customer support conversations

Combine Chatway webhooks with MCP to build an AI-powered customer support workflow that responds to incoming messages in real time.

Here's how it works:

1. **Customer sends a message:** A visitor sends a question through the Chatway website live chat widget.
2. **Webhook triggers the workflow:** Chatway instantly sends a webhook notification to your AI agent or automation platform (such as n8n, Make, Zapier, or your own server).
3. **AI agent retrieves context:** The agent uses Chatway MCP to read the conversation history, access customer information, and search your knowledge base for accurate answers.
4. **AI agent responds automatically:** The agent generates a relevant response and, when configured and authorized, automatically sends it to the customer through Chatway, without requiring human intervention. Alternatively, the agent can prepare a draft for human review and approval.
5. **Support team stays informed:** The entire conversation remains accessible in the Chatway shared inbox and mobile apps for iOS and Android. Human agents can take over whenever needed.

**Fully automated customer support:** With Chatway webhooks and MCP, you can connect external AI agents to automatically handle incoming customer messages, answer questions, and manage support conversations 24/7.

**Note:** MCP provides access to Chatway's tools and data, while webhooks notify your automation when events occur. Automatic responses require an external AI agent or workflow runner configured to process incoming events and execute MCP actions. MCP alone does not continuously monitor conversations.

[Learn more about Chatway webhooks](https://developers.chatway.app/webhooks/guides.webhooks_overview) | [Explore Chatway MCP](https://developers.chatway.app/mcp/guides.mcp_overview)

## Real-time events with MCP Events

Clients that support MCP Events (such as ChatGPT Work and OpenClaw) can subscribe to Chatway events
through the MCP connection itself, with no separate webhook setup. When you connect, enable
**Receive real-time events** along with **Read conversations** and **Read conversation messages**.
The agent then subscribes with `events/subscribe` and receives signed callbacks for
`conversation.created`, `message.received`, `agent.assigned`, `conversation.resolved`, and
`conversation.human_handoff_requested` in the widgets and channels you shared. Events contain IDs only; the agent reads the
details through MCP tools. See the [Real-time Events skill](skills/chatway-real-time-events/SKILL.md).

## Example prompts

- "Summarize today's unresolved support conversations."
- "Find customers waiting more than 2 hours for a reply."
- "Draft replies for all pricing questions, but don't send them yet."
- "Assign today's billing conversations to Alex."
- "Find conversations about refund issues this week."
- "Search the knowledge base for our refund policy and draft an answer for this customer."
- "Summarize the conversation with jane@example.com and add a private note with next steps."
- "Tag this visitor as `vip` and resolve the conversation."
- "Install Chatway on this website."
- "Which messaging channels are connected to my Chatway account?"

## Connect WhatsApp, Messenger, Instagram and email with your agent

Ask your agent to help connect messaging channels to your Chatway inbox with the
[Connect Channels skill](skills/chatway-connect-channels/SKILL.md):

```bash
npx skills add Chatway-app/chatway-mcp-server --skill chatway-connect-channels
```

The agent checks which channels are already connected with `get-installation-status`, explains each
channel's requirements, and tells you exactly what to click. You complete the Meta or Instagram
sign-in, or set up email forwarding, yourself in the Chatway dashboard; the agent never needs your
passwords. It then confirms the connection and helps you check it with a test message. See
[Connect channels with AI agents](https://developers.chatway.app/mcp/guides.mcp_connect_channels).

## Install Chatway on your website with a coding agent

Coding agents such as Claude Code, Codex, Grok Build, and Replit can add Chatway to your website
without you copying the script from the dashboard. For step-by-step help with your framework or
platform (Shopify, Wix, WordPress, Webflow, Squarespace and more), add the
[Install Chatway skill](skills/chatway-install/SKILL.md):

```bash
npx skills add Chatway-app/chatway-mcp-server --skill chatway-install
```

Then:

1. Connect the Chatway MCP server. Create a free account during OAuth authorization or sign in to
   your existing account, then approve access.
2. Ask the agent: "Install Chatway on this website."
3. The agent calls `get-installation-code` and gets your account's `script_html`. The installation
   ID identifies your Chatway account, not a widget, so no widget needs to be chosen.
4. The agent checks that the script is not already on the site, then adds it once to the global
   layout, just before `</body>`. The agent edits your files; the Chatway server does not.
5. After you deploy, the agent calls `get-installation-status` with your domain.
   `widget_operational` (visitors have started conversations there) and `script_detected` (the
   script is in the page HTML) confirm the installation. Single-page apps that add scripts after
   the page loads return `unverified_spa`: open the site, start a test chat, then check again.

| Tool | Parameters | Returns |
|---|---|---|
| `get-installation-code` | None | `installation_id`, `script_url`, `script_html`, `placement`, `duplicate_check` |
| `get-installation-status` | `domain` | `status`, `script_detected`, `widget_operational`, `detected_by`, `last_conversation_date`, `message` |

The same code is available over the REST API with `GET /installation/code`. See the
[tool reference](https://developers.chatway.app/mcp/guides.mcp_tool_reference#get-installation-code).

## Client setup

### ChatGPT

Connect Chatway to ChatGPT to search customer conversations, manage support tickets, access contacts, and work with your knowledge base directly from ChatGPT.

**Recommended: install the official Chatway plugin**

1. [Install the Chatway plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ac4cc03229c8191a4ee6465d9c514f8).
2. Click **Install** and connect Chatway. Create a free account during authorization or sign in to your existing account.
3. Select the widgets, channels, and permissions you want ChatGPT to access.
4. Start a conversation and ask: "Show my latest unresolved Chatway conversations."

**Advanced: custom MCP connection**

1. Open [ChatGPT](https://chatgpt.com) on the web and go to **Settings → Apps**.
2. Enable **Developer mode** (requires an eligible ChatGPT plan).
3. Open **Browse Plugins**, click **+**, and create a custom MCP app named `Chatway`.
4. Enter `https://mcp.chatway.app/mcp` as the MCP server URL and select **OAuth** authentication. Leave the Client ID and Client Secret empty.
5. When Chatway's authorization screen opens, create a free account without a password or sign in to your existing account, then authorize the widgets, channels, and permissions you want ChatGPT to access.

Custom connections depend on your ChatGPT plan and workspace settings.

[Full ChatGPT setup guide](https://developers.chatway.app/mcp/guides.mcp_connect_clients#chatgpt)

### Codex

**Recommended:** [install the official Chatway plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac4cc03229c8191a4ee6465d9c514f8) and connect Chatway. Create a free account during authorization or sign in to your existing account.

**Advanced:** add the server manually with the CLI. The configuration is shared with the ChatGPT desktop app and the IDE extension.

```bash
codex mcp add chatway --url "https://mcp.chatway.app/mcp"
codex mcp login chatway
```

[Full Codex setup guide](https://developers.chatway.app/mcp/guides.mcp_connect_clients#codex)

### Claude

Connect Chatway to Claude to manage customer conversations, draft or send replies, assign support tickets, and search your knowledge base.

**Recommended:** use the official Chatway connector.

1. Open the [official Chatway connector](https://claude.ai/customize/connectors/id/chatway).
2. Click **Connect**. When Chatway's authorization screen opens, create a free account without a password or sign in to your existing account.
3. Select the widgets, channels, and permissions Claude can access.
4. Ask Claude: "Summarize my latest Chatway support conversations."

The connector works in Claude's supported chat interfaces, including Claude Desktop. No separate Claude plugin installation is needed. On Team and Enterprise plans, an organization owner may need to enable the connector before members can connect.

**Claude Code:** if Claude Code is signed in with the same Claude account, it can use the same connector without adding another MCP server. Open a new session, run `/mcp`, and confirm Chatway is connected. Sessions that use an API key or a third-party model provider may not load Claude connectors; use the manual setup below instead.

**Advanced: manual setup.** In Claude, go to **Customize → Connectors → Add custom connector**, enter `Chatway` as the name and `https://mcp.chatway.app/mcp` as the URL, then connect and authorize. In Claude Code, run `claude mcp add --transport http --scope user chatway "https://mcp.chatway.app/mcp"`, then authenticate using `/mcp`. Use either the connector or a manual entry, not both, to avoid duplicate connections. No API key or manually created client credentials are required.

[Full Claude setup guide](https://developers.chatway.app/mcp/guides.mcp_connect_clients)

### Gemini CLI

Install the Chatway extension in [Gemini CLI](https://github.com/google-gemini/gemini-cli):

```bash
gemini extensions install https://github.com/Chatway-app/chatway-mcp-server
```

Then start `gemini` and authorize Chatway:

```
/mcp auth chatway
```

A browser window opens where you can create a free account without a password or sign in to your existing account, then approve access. Once connected, `/mcp list`
shows the `chatway` server and its tools.

| Task | Command |
|---|---|
| Update | `gemini extensions update chatway` |
| Uninstall | `gemini extensions uninstall chatway` |
| Re-authenticate | `/mcp auth chatway` |

Gemini CLI receives the OAuth callback on `localhost`, so complete authorization on the same
machine where Gemini CLI is running.

### Grok Build (formerly Cursor)

**Desktop app**

Install the **Chatway** plugin from the [Grok Build Marketplace](https://cursor.com/marketplace).
The plugin adds the Chatway MCP server and a Chatway rule that guides the agent to confirm before
sending replies or making destructive changes.

1. Install the plugin, then open **Settings → MCP** (or **Tools & MCP**).
2. Next to the `chatway` server, click **Connect** (or **Needs login**). When Chatway's authorization screen opens, create a free account without a password or sign in to your existing account, then approve access.
3. Once connected, the Chatway tools are listed under the server and available to the agent.

If you previously added Chatway manually in `~/.cursor/mcp.json`, remove that entry so only the
plugin's server is used.

**Terminal**

This repository is also a Grok Build terminal plugin: it bundles the Chatway MCP server
(`.mcp.json`) and the [Agent Skills](#agent-skills-ready-to-use-ai-customer-support-workflows) in
`skills/`.

Open `/plugins` in Grok Build, go to the **Marketplace** tab, and install **chatway**. Then open
`/mcps`, select `chatway`, and press `i` to authorize Chatway in your browser: create a free account without a password or sign in to your existing account, then approve access.

To add only the MCP server:

```bash
grok mcp add --transport http chatway https://mcp.chatway.app/mcp
```

Grok Build opens Chatway's authorization screen, where you can create a free account or sign in, the first time it uses the server and stores the token in
`~/.grok/mcp_credentials.json`. Then try: "List my 5 most recent unresolved Chatway conversations."

### GitHub Copilot (VS Code)

Chatway works with GitHub Copilot Chat in VS Code in **Agent** mode.

1. Open the Command Palette (`Cmd/Ctrl + Shift + P`) and run **MCP: Add Server**.
2. Choose **HTTP**, then **Workspace** or **Global**.
3. Paste `https://mcp.chatway.app/mcp` and name the server `chatway`.
4. Trust the server when VS Code asks. In the browser window that opens, create a free account without a password or sign in to your existing account, then approve access.
5. In Copilot Chat, switch to **Agent** mode. The Chatway tools appear in the tools picker.

Or add it to `mcp.json` yourself (`.vscode/mcp.json` for a workspace, or **MCP: Open User
Configuration** for all workspaces):

```json
{
  "servers": {
    "chatway": {
      "type": "http",
      "url": "https://mcp.chatway.app/mcp"
    }
  }
}
```

The root key is `servers` (not `mcpServers`), and `"type": "http"` is required.

> **One-click install from the GitHub MCP Registry** (searching `@mcp Chatway` in VS Code
> Extensions) will be available once Chatway is accepted into the curated
> [GitHub MCP Registry](https://github.com/mcp). Until then, use the steps above.

### Cline

Ask Cline: "Set up the Chatway MCP server from https://github.com/Chatway-app/chatway-mcp-server".
Cline follows [llms-install.md](llms-install.md) to add the server.

To add it yourself, open **MCP Servers → Remote Servers**, enter `chatway` as the name, paste
`https://mcp.chatway.app/mcp`, choose **Streamable HTTP**, click **Add Server**. When Chatway's
authorization screen opens, create a free account without a password or sign in to your existing
account, then approve access. Or add this to Cline's MCP settings JSON:

```json
{
  "mcpServers": {
    "chatway": {
      "type": "streamableHttp",
      "url": "https://mcp.chatway.app/mcp",
      "disabled": false
    }
  }
}
```

`"type": "streamableHttp"` is required. Without it, Cline uses the legacy SSE transport and the
connection fails with HTTP `400`.

### goose

**goose Desktop:** open **Extensions → Add custom extension**, enter `Chatway` as the name, choose
**Streamable HTTP**, paste `https://mcp.chatway.app/mcp` as the endpoint, and click **Add**. A
browser window opens so you can create a free Chatway account without a password or sign in to your
existing account, then choose what goose can access.

Or paste this install link into your browser to add it in one step:

```
goose://extension?type=streamable_http&url=https%3A%2F%2Fmcp.chatway.app%2Fmcp&id=chatway&name=Chatway&description=Manage%20Chatway%20live%20chat%20conversations%2C%20contacts%2C%20and%20knowledge%20base
```

**goose CLI:** run `goose configure`, choose **Add Extension → Remote Extension (Streamable HTTP)**,
enter `chatway` as the name and `https://mcp.chatway.app/mcp` as the endpoint. Leave the request
headers empty: goose opens Chatway's authorization screen in your browser the first time it connects. Create a
free account without a password or sign in to your existing account, then approve access.

Then try: "List my 5 most recent unresolved Chatway conversations."

### Replit

[![Add to Replit](https://replit.com/badge?caption=Add%20to%20Replit)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IkNoYXR3YXkiLCJiYXNlVXJsIjoiaHR0cHM6Ly9tY3AuY2hhdHdheS5hcHAvbWNwIn0=)

Click **Add to Replit** above, then **Test & save**. When Chatway's authorization screen opens, create a free account without a password or sign in to your existing account, then approve access. To add it manually,
open [replit.com/integrations](https://replit.com/integrations), choose **MCP → + Add MCP server**,
enter `Chatway` as the display name and `https://mcp.chatway.app/mcp` as the server URL.

The connection is saved to your Replit account, so Replit Agent can use it in any app. Try:
"Use Chatway to list my 5 most recent unresolved conversations." To react to new messages in an
app you build on Replit, pair it with [Chatway webhooks](#real-time-events-with-webhooks).

### Docker MCP Toolkit

Chatway is available in the [Docker MCP Catalog](https://hub.docker.com/mcp). In Docker Desktop,
open **MCP Toolkit → Catalog**, search for **Chatway** and add it. Then open its **OAuth** tab,
click **Authorize**. When Chatway's authorization screen opens, create a free account without a password or sign in to your existing account, then approve access. Connect your AI client under **MCP Toolkit → Clients**.

From the command line:

```bash
docker mcp server enable chatway
docker mcp oauth authorize chatway
```

### Hermes Agent

Install the Chatway plugin in [Hermes Agent](https://github.com/NousResearch/hermes-agent). It adds
the Chatway MCP server and the [Chatway Agent Skills](#available-agent-skills). No Chatway code runs
inside Hermes: every tool call goes to Chatway's hosted server at `https://mcp.chatway.app/mcp`.

```bash
hermes plugins install Chatway-app/chatway-mcp-server --no-enable
hermes plugins enable chatway
```

Then sign in to the server the plugin added:

```bash
hermes mcp login chatway
```

A browser window opens on the machine running Hermes. Create a free account without a password or
sign in to your existing account, then choose the widgets, channels and permissions Hermes can use.
Hermes keeps the token in its own MCP token store. Run the same command to sign in again.

**Approvals.** The plugin marks the Chatway server as untrusted, so Hermes asks before each Chatway
tool call (Once, Session or Always for that tool). In cron jobs, the messaging gateway and other
unattended runs, calls that need approval are refused, and the first sign-in can't be completed.

**Actions to know about**

| Effect | Tools |
|---|---|
| Sends a message the customer sees | `send-message` |
| Changes conversations or contacts in your inbox | `assign-conversation`, `handoff-to-human`, `resolve-conversation`, `unresolve-conversation`, `add-note`, `add-tag`, `remove-tag`, `add-custom-data`, `update-custom-data`, `remove-custom-data` |
| Sends feedback to the Chatway team, only after you approve the report | `send-feedback` |
| Changes Help Center articles or categories | Subject to the granted permissions and plan: create, update, publish, unpublish or delete articles and categories; move articles between categories; reorder categories within a Help Center |
| Reads Help Center content | List and retrieve the selected Help Centers, categories and articles, including drafts |
| Reads other account data | List and search conversations, messages, contacts, agents, tags, custom fields and knowledge-base content; check installation status and retrieve the website installation code |

Conversation, contact and help-center content that the tools return is sent to the model provider
you use with Hermes. The plugin has no telemetry, background process or self-update.

Skills load as `chatway:<skill>`, for example `chatway:chatway-support-triage`. Try:

- "Find my unread Chatway conversations and summarize each one."
- "Look up the contact in my latest conversation and show their past chats."
- "Draft a reply to the newest WhatsApp conversation. Show it to me before sending."

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=chatway&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.chatway.app%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Click **Add to Kiro** above and confirm in Kiro. It adds `https://mcp.chatway.app/mcp` with the
server enabled and no tools auto-approved. The first time Kiro connects, Chatway's authorization
screen opens in your browser: create a free account without a password or sign in to your existing
account, then choose the widgets, channels and permissions Kiro can use.

To add it yourself, put this in `~/.kiro/settings/mcp.json` (all workspaces) or
`.kiro/settings/mcp.json` (one workspace):

```json
{
  "mcpServers": {
    "chatway": {
      "url": "https://mcp.chatway.app/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

**Kiro CLI:** run `kiro-cli mcp add --name chatway --url https://mcp.chatway.app/mcp --scope global`, then
sign in when the browser opens. Use `/mcp auth` in a chat to sign in again.

Leave `autoApprove` empty so no Chatway tool is pre-approved. Kiro then asks before Chatway tool
calls unless you choose **Always allow** or the **Approve for me** mode. Keep an eye on
`send-message`, which sends a reply the customer sees. Then try: "List my 5 most recent unresolved
Chatway conversations."

### Other clients

Add `https://mcp.chatway.app/mcp` as a remote MCP server using the Streamable HTTP transport and
complete Chatway authorization: create a free account without a password or sign in to your
existing account, then approve access. Client-specific steps for Grok, Devin, and others are in the
[setup guides](https://developers.chatway.app/mcp/guides.mcp_connect_clients).

## Troubleshooting

- **Tools missing or `401` errors:** reconnect or re-authenticate the `chatway` server in your
  client. Tokens are revoked when the connection is disconnected in Chatway.
- **Can't approve access:** in an existing workspace, only owners and admins can connect an
  assistant. New users can create a free account during authorization instead.
- **Connection stopped working after verifying your email or resetting your password:** reconnect the
  Chatway MCP server in your AI client. Verifying from a different browser than the one you signed
  up in, or resetting your password, disconnects AI agents.
- **A tool isn't available:** that permission wasn't granted, or the tool requires a paid plan.
  Change permissions under **AI → External AI** in Chatway, or reconnect.

## Security and data protection

- **You choose what to share.** During authorization you pick which widgets, channels, and permissions
  the connection gets. Tools without a granted permission are not offered to the assistant.
- **Role-checked.** Only workspace owners and admins can connect an assistant, and every action
  is limited by the authorizing user's Chatway role.
- **Server-side confirmation for bulk conversation actions and sensitive Help Center changes.**
  Chatway requires approval before resolving, reopening or assigning multiple conversations,
  publishing or unpublishing articles or categories, deleting Help Center content, editing published
  articles, or renaming a category containing published articles. Routine actions within granted
  permissions do not require a Chatway confirmation. The AI client can independently ask for
  approval. See [Permissions & access](https://developers.chatway.app/mcp/guides.mcp_permissions_and_access#confirmation-policy).
- **No passwords or API keys shared.** Connections use OAuth 2.1; your AI client never sees your
  Chatway password.
- **Revocable at any time.** Owners and admins can change permissions or disconnect from
  **AI → External AI** in Chatway; disconnecting revokes the token immediately.
- **Hosted by Chatway.** The server runs on Chatway's infrastructure over HTTPS. This repository
  contains no server code or secrets.

Details: [Permissions & access](https://developers.chatway.app/mcp/guides.mcp_permissions_and_access) ·
[Manage connections](https://developers.chatway.app/mcp/guides.mcp_manage_connections) ·
[Security policy](SECURITY.md) ·
[Privacy policy](https://chatway.app/privacy-policy) ·
[Terms of service](https://chatway.app/terms-of-service)

## About this repository

This repository holds Chatway's public listings for the
[official MCP Registry](https://registry.modelcontextprotocol.io), the
[Gemini CLI extension gallery](https://geminicli.com/extensions/browse/), the
[Grok Build Marketplace](https://cursor.com/marketplace), the
[xAI plugin marketplace](https://github.com/xai-org/plugin-marketplace), and the
[Cline MCP Marketplace](https://github.com/cline/mcp-marketplace): manifests, logos, and setup
guides. Maintainers: see [MAINTAINING.md](MAINTAINING.md).

## Support

Visit the [Chatway Help Center](https://chatway.app/help) or contact the support team through
live chat on [chatway.app](https://chatway.app).

## License

The manifests, configuration, and documentation in this repository are available under the
[MIT License](LICENSE). The Chatway name and logos are trademarks of Chatway and are not covered by
this license. The hosted Chatway service and MCP server are proprietary.
