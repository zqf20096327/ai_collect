<p align="center">
  <a href="https://githubcard.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://githubcard.com/brand/githubcard-lockup-white.svg">
      <img src="https://githubcard.com/brand/githubcard-lockup.svg" alt="GitHubCard" height="48">
    </picture>
  </a>
</p>

# GitHubCard skill

Create profile and repository cards from public GitHub data, customize their layout and add them
to a README with your agent.

## Install the skill

```sh
npx skills add https://github.com/ghcardhq/skills --skill githubcard
```

Choose your agent when prompted. The skill uses the `ghcard` CLI and can use GitHubCard
MCP tools when your agent has them configured. [Skill listing and audit](https://skills.sh/ghcardhq/skills/githubcard).

## Install the Claude Code plugin

The plugin bundles the skill with the hosted MCP server at `https://githubcard.com/mcp`.

```sh
claude plugin marketplace add ghcardhq/skills
claude plugin install githubcard@githubcard
```

Or inside Claude Code: `/plugin marketplace add ghcardhq/skills`, then
`/plugin install githubcard@githubcard`.

If you configure a **GitHubCard API key** when enabling the plugin, sign in at
[githubcard.com](https://githubcard.com), open the avatar menu top-right,
choose **Dashboard**, then **Create key** under **API keys**. The key is
stored as a secret and sent only to `githubcard.com`. You can skip it and still
browse templates, palettes, and components. Card creation needs the key.

Then ask Claude things like:

> Make a GitHubCard for my profile and put it at the top of my profile README.
>
> Create a repo card for this project with a dark navy background.

## Put a card in a local README

| Entry point | How the file is updated |
| --- | --- |
| CLI | `ghcard create octocat --readme README.md` inserts or updates the marked block. |
| Hosted MCP (including the Claude plugin) | `create_card` returns `embed.markdown`. Your agent's file editor can insert it. |
| Local MCP | Start `ghcard mcp --allow-file-writes` to enable the optional `update_readme` tool. |

For hosted or local MCP setup in Cursor, VS Code, Windsurf, Codex and other
clients, see [ghcardhq/githubcard-mcp](https://github.com/ghcardhq/githubcard-mcp).

## Privacy

Card requests go to githubcard.com and use public GitHub data only. See the
[privacy policy](https://githubcard.com/~privacy).

## License

MIT
