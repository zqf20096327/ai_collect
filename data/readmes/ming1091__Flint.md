# Flint

A local-first personal AI skills asset manager: your files, your assets, never locked in.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Overview

Flint (`local-skills-hub`) centralizes the skills used by all of your agents. It provides unified tagging, filtering and deduplication, and deploys skills into agent and project directories via symlink or copy.

The point is data sovereignty. Skills exist only as plain files on your local disk, following open formats and path conventions. There is no cloud, no account and no telemetry. Whether or not you keep using Flint, the asset is yours. If you move to another tool or ecosystem, your skills come with you at zero migration cost.

### Why data sovereignty

Many skill managers bind your skills tightly to themselves with a shared registry, an account, a proprietary format or a private directory layout. Flint takes the approach Obsidian took for notes and applies it to skills:

- **Skills exist only as plain files on your disk.** A skill body is a `SKILL.md` directory.
- **Formats and path conventions follow open ecosystem standards.** Metadata lives where the ecosystem already agrees on, not in a private database.
- **You keep full ownership.** Switch tools or ecosystems and your assets come with you and keep working.

Not owning your skills has daily costs:

- **Switching agents.** A skill you wrote for agent A is missing in agent B. Installer-style tools such as `npx` can push skills into the agents you already have, but a new agent means starting over.
- **A fixed cost on every conversation.** Agents inject the name and description of every installed skill into the system prompt. At roughly 50–100 tokens each, 200 skills is a 10k–20k token fixed cost per conversation. A longer candidate list also makes it more likely that the model picks the wrong skill or misses the right one.
- **Rework.** Skills written inside one tool's private store must be rewritten when you leave it.

### Why "Flint"

Obsidian is a volcanic glass that early humans knapped into blades, and the note-taking app takes its name from it. Flint is the companion "tool stone", applied to skills instead of knowledge. Its two properties map to the product's two core actions:

- **Knapping:** gather scattered skills, deduplicate them, tag them, and turn them into reusable personal assets.
- **Spark:** deploy skills into agent and project directories so they start doing work.

### Core ideas

- **Skills are a personal asset.** Your skill repository lives only on your local filesystem. You can manage and version it with git or anything else you like. Uninstalling Flint, replacing it, or simply not running it changes nothing about your skills.
- **Skills are your files.** A skill body is an ordinary directory on disk (`SKILL.md`). You can open, edit, diff and commit it at any time.
- **Stay close to the open ecosystem.** Tags are written as a top-level `tags` field in the frontmatter of each `SKILL.md` (recommended). This field is read natively by 40+ tools, including Claude Code and agentskills.io, and is versioned together with the skill directory and git. Tags not yet written back to frontmatter are staged in local config. The Library's "tag migration" or the Health page can write them back to `SKILL.md` in one click.
- **Reduce fragmentation.** When same-named skills come from multiple sources, deduplication keeps one copy. Duplicates, divergence and broken references are surfaced on the Health page and handled in place.

## Installation

Flint is published on npm as [`flint-skills-hub`](https://www.npmjs.com/package/flint-skills-hub).

## Usage

| Module | Capabilities |
|------|------|
| **Library** | Browse, search and filter all skills; `SKILL.md` preview, tag editing, provenance; register and edit your own and third-party repositories; collect from agents, import from directories, install from an npx command |
| **Agents** | One card per actual skill directory (agents sharing a directory merge into one card and share one strategy); set active, override directories |

Further documentation:

| Document | Contents |
|------|------|
| [README.zh-CN.md](./README.zh-CN.md) | Chinese version of this file |
| [`docs/PRD.md`](./docs/PRD.md) | Product requirements (features, rules, acceptance criteria) |
| [`docs/TECH.md`](./docs/TECH.md) | Technical architecture (data model, sync engine, API, frontend) |
| [`docs/RELEASE.md`](./docs/RELEASE.md) | Release process (versioning, release notes, npm publishing) |

## Contributing

[`AGENTS.md`](./AGENTS.md) is the development guide for contributors and AI coding assistants. It covers architecture, conventions and commands. The release process is described in [`docs/RELEASE.md`](./docs/RELEASE.md).

## License

Flint is released under the MIT license. See [LICENSE](./LICENSE).
