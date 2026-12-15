# boqo MCP

**boqo is an autonomous AI agent for social media**, for creators, brands and products. It finds videos worth posting, turns long videos into short vertical clips with animated captions, and schedules or auto-posts them to TikTok, Instagram and YouTube. It can also watch Twitch and Kick streams and clip the moments as they happen.

This repository is boqo's official MCP integration. It works with **any agent harness that speaks MCP**: Claude, Claude Code, ChatGPT, Cursor, VS Code, Codex, Gemini CLI and others. It holds:

- the remote MCP server's address, `https://mcp.boqo.ai/mcp` (Streamable HTTP, OAuth sign-in);
- an agent skill, [`skills/boqo/SKILL.md`](skills/boqo/SKILL.md), that tells the agent how to use boqo's tools well;
- a Claude Code plugin and marketplace that install both in one step.

## Connect

The server is one URL:

```
https://mcp.boqo.ai/mcp
```

The first time a boqo tool runs, your client opens a sign-in window. Sign in to your boqo account (or create one, free) and allow access.

### Claude (claude.ai and Claude Desktop)

Open **Settings → Connectors → Add custom connector**, name it `boqo`, paste the URL, then connect and sign in.

### ChatGPT

Open **Settings → Apps** and turn on **Developer mode**. Create an app named `boqo`, paste the URL, choose OAuth, and sign in.

### Claude Code

Install the plugin, which adds the server and the skill:

```
/plugin marketplace add boqo-ai/boqo-mcp
/plugin install boqo@boqo-mcp
```

Or add only the server, then run `/mcp` to sign in:

```
claude mcp add --transport http boqo https://mcp.boqo.ai/mcp
```

### Cursor

One click from [boqo.ai/mcp](https://boqo.ai/mcp), or add it to `mcp.json`:

```json
{
  "mcpServers": {
    "boqo": { "url": "https://mcp.boqo.ai/mcp" }
  }
}
```

### VS Code

One click from [boqo.ai/mcp](https://boqo.ai/mcp), or add it to `mcp.json`:

```json
{
  "servers": {
    "boqo": { "type": "http", "url": "https://mcp.boqo.ai/mcp" }
  }
}
```

### Codex

```
codex mcp add boqo --url https://mcp.boqo.ai/mcp
codex mcp login boqo
```

### Gemini CLI

```
gemini mcp add --transport http boqo https://mcp.boqo.ai/mcp
```

### Any other MCP client

Add `https://mcp.boqo.ai/mcp` as a remote server over Streamable HTTP. A client without OAuth sign-in, or your own script, can use an API key instead: in boqo open **Connections**, create a key under **API Keys** (it is shown once), and send it with every request:

```
POST https://mcp.boqo.ai/mcp
Authorization: Bearer <key>
```

### The skill

The plugin installs the skill in Claude Code for you. Any harness that reads [Agent Skills](https://agentskills.io) (`SKILL.md` folders) can use it too: copy `skills/boqo` into that harness's skills folder.

## What you can ask

- "Find three long podcast episodes about AI startups from this month and make clips from the best one."
- "Make clips from https://www.youtube.com/watch?v=… and send me the top one."
- "Schedule the three best clips to my TikTok, one a day at 18:00."
- "Turn on auto-post for this channel to my Instagram."
- "Watch twitch.tv/… while it's live and clip the big moments."
- "Blur faces in this clip", "clean up the audio", "make three unique copies".
- "How many credits do I have left, and how did last week's posts do?"

## What it can do

The server exposes boqo's own tools, the same things you can do in the app:

| Area | Tools |
|---|---|
| Find ideas | `find_videos`, `channel_videos`, `inspect_videos`, `follow_channel` |
| Make clips | `create_clips`, `create_upload`, `complete_upload`, `reanalyze_project`, `fix_clip`, `rerender_brand`, `create_uniqueizer`, `create_speech`, `enhance_audio`, `blur` |
| Live streams | `start_watch`, `stop_watch`, `list_moments`, `clip_moment`, `skip_moment` |
| Post | `schedule_post`, `list_schedule`, `get_posting`, `set_posting`, `move_post`, `reschedule_post`, `cancel_post`, `auto_post`, `auto_post_off` |
| Results | `get_analytics`, `list_clips`, `get_clip` |
| Workspace | `get_account`, `list_accounts`, `reconnect_account`, `list_projects`, `get_project`, `search`, `list_brands`, `remember_brand`, `set_project_brand`, `list_collections`, `set_collection_membership`, `set_favorite`, `rename_project`, `rename_clip`, `stop_project`, `retry_project`, `delete_project`, `restore_project`, `cancel_card` |

## Credits and safety

- Connecting costs nothing and is open to every account, Free included. Actions that make something spend credits from your boqo plan; posting needs a paid plan. See [pricing](https://boqo.ai/pricing).
- Every action runs as soon as the agent asks. In boqo, under **Account → Connections**, you can set a daily credit cap for each connection (an action over it returns a link for your approval instead) and revoke a connection at any time.
- Download links to clips expire after one hour.

## Links

- Website: [boqo.ai](https://boqo.ai)
- Setup for every client: [boqo.ai/mcp](https://boqo.ai/mcp)
- MCP server: `https://mcp.boqo.ai/mcp` (Streamable HTTP, OAuth or API key)
- Privacy: [app.boqo.ai/privacy](https://app.boqo.ai/privacy)
- Terms: [app.boqo.ai/terms](https://app.boqo.ai/terms)
