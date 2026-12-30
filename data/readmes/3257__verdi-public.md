<p align="center">
  <img src="Verdi/Media.xcassets/AppIcon.appiconset/verdi-128@2x.png" alt="Verdi app icon" width="112">
</p>

<h1 align="center">Verdi</h1>

<p align="center">
  <strong>AI-assisted GitHub PR reviews, with you in control.</strong><br>
  A native macOS app. It reads the pull request, shows findings beside the code, and posts only what you choose.
</p>

<p align="center">
  <a href="#get-started">Get started</a> ·
  <a href="#from-a-pasted-list-to-a-posted-review">Tour</a> ·
  <a href="#what-makes-verdi-different">Features</a> ·
  <a href="#set-it-up-for-your-team">Configure</a> ·
  <a href="#your-code-and-your-data">Privacy</a> ·
  <a href="#documentation">Documentation</a>
</p>

<p align="center">
  <a href="docs/user-guide/readme/walkthrough.mp4">
    <img src="docs/user-guide/readme/walkthrough.gif" alt="A walkthrough: paste a list of pull request links, start three reviews, decide each finding, check it against the diff, and preview the post" width="900">
  </a>
</p>

<p align="center">
  <sub>Paste a list of PR links, start the reviews, decide each finding, post. The names, repositories and code here are fictional demo data; any match with a real account is a coincidence.</sub>
</p>

## From a pasted list to a posted review

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/clipboard.png">
        <img src="docs/user-guide/readme/clipboard.png" alt="The clipboard sheet lists four pull requests found in a pasted message; three are ticked and one has no new commits" width="100%">
      </a>
      <p><strong>1. Paste the list.</strong> Copy a message with PR links from Slack, email, or a browser, then press ⇧⌘V. Verdi finds each PR and reads its title. New PRs are ticked; a PR with no new commits is not.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/in-progress.png">
        <img src="docs/user-guide/readme/in-progress.png" alt="The In progress list with two running reviews and one queued review" width="100%">
      </a>
      <p><strong>2. Start the batch.</strong> One click queues them. Reviews run a few at a time, each with its repository's configuration. You can stop or skip any of them.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/deck.png">
        <img src="docs/user-guide/readme/deck.png" alt="One finding at a time with its code, and Keep and Skip keys" width="100%">
      </a>
      <p><strong>3. Decide each finding.</strong> The deck shows one finding with its code. Press Space to keep it or X to skip it. Investigate, ask, or edit when you are not sure.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/diff.png">
        <img src="docs/user-guide/readme/diff.png" alt="The diff window with findings and a teammate's comment below the lines they refer to" width="100%">
      </a>
      <p><strong>4. Check it against the code.</strong> The diff window puts each finding below its line, next to what your teammates already said.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top" align="center">
      <a href="docs/user-guide/readme/post.png">
        <img src="docs/user-guide/readme/post.png" alt="The confirmation sheet with the review verdict and a preview of the text" width="60%">
      </a>
      <p><strong>5. Post what you kept.</strong> Choose the verdict and read the preview. Nothing goes to GitHub before you confirm.</p>
    </td>
  </tr>
</table>

<p align="center">
  <sub>These pictures show the Dracula palette, the tidy review screen and the findings deck. Each one is an option; the classic layout stays the default. The <a href="docs/user-guide/screenshots.md">screenshot gallery</a> shows the other screens.</sub>
</p>

## What makes Verdi different

**It reviews with the context a person would use**

- **Your local clone, not an API excerpt.** The PR is checked out into a pooled git worktree, so agents read the real code from disk.
- **The PR description, screenshots and videos.** Agents get what the author attached, including still frames of each video.
- **Stacked PRs.** A review also reads the PR that this one is based on, and the open PRs based on it.
- **The discussion so far.** Agents read the PR's threads and do not repeat a concern that is already settled.
- **Your team's rules.** Add guidance per repository, or point at files such as `CLAUDE.md`. Verdi reads them at the merge base, so a PR cannot rewrite its own review rules.
- **Review memory.** What your team posted and rejected before shapes the next review of that repository.

**It keeps you in charge of every comment**

- **Investigate a finding.** One agent checks the claim against the reviewed commit and returns confirmed, refuted, or needs a person.
- **Ask about a finding.** Open a chat about one finding with the agent that reviewed the PR.
- **Reply in the existing thread.** When a finding repeats a teammate's comment, post it as a short reply there.
- **One-click suggestions.** Small confident fixes post as GitHub suggestion blocks the author can apply.
- **Keyboard first.** Move, keep, skip, edit and investigate findings without the mouse.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/investigate.png">
        <img src="docs/user-guide/readme/investigate.png" alt="A finding with a Confirmed verdict, its one-line summary and its cost" width="100%">
      </a>
      <p><strong>Investigate.</strong> A second agent checks the claim against the reviewed commit. The verdict, its evidence and its cost stay with the finding.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/ask.png">
        <img src="docs/user-guide/readme/ask.png" alt="A chat about one finding: two questions and the agent's answers, with code" width="100%">
      </a>
      <p><strong>Ask.</strong> Question one finding before you post it. Each answer shows its cost, and the conversation is saved beside the review.</p>
    </td>
  </tr>
</table>

**It respects your time and your budget**

- **Review only what changed.** After new commits, a follow-up review reads the delta and gives each earlier finding a verdict.
- **Five review configurations.** From Quick (one low-effort agent) to Exhaustive (four agent groups), plus a Security specialist.
- **Cost in sight.** See live progress and cost, stop a review at any time, and read which actions cost more before you click.
- **A watcher with duty days.** Optionally check selected repositories for PRs that need you, only on the weekdays you choose. It can also review every PR that a named author or bot opens.
- **Merge-order warnings.** Open PRs that touch the same files are badged, at no agent cost.

**It fits your setup**

- **Your provider.** Claude Code, Codex CLI, or a custom command, app-wide or per repository.
- **Your account per repository.** Reviews never change your `gh` account.
- **Your look.** Five palettes in light and dark, and layout options that sit beside the classic ones.
- **Your records.** Mirror notes and review history to a Git folder, encrypted if you want.

The [feature catalog](FEATURES.md) describes all of these, and the rest.

## Set it up for your team

Verdi works with its defaults. These settings make its reviews match how your team works.

### Choose how deep a review goes

A configuration sets the number of agents, their reasoning effort and their models.

| Configuration | What runs | Use it for |
|---|---|---|
| **Quick** | One low-effort agent | A fast first pass, or a small change |
| **Balanced** | One medium-effort agent, security included | Most pull requests. This is the default. |
| **Deep** | Two high-effort agent groups | A change that touches shared or risky code |
| **Exhaustive** | Four high-effort agent groups | A release-critical change, where cost matters less than coverage |
| **Security** | A focused security pass | Authentication, payments, input handling |

More agents and higher effort find more and cost more. You can set the configuration in three places:

1. **For one review:** choose it in the review action menu. The menu shows the agent count and the effort before you start.
2. **For the app:** open **Settings → Review → Review** and select the configuration. **Advanced configuration** holds the strategy, budgets, models and focus areas. **Duplicate** makes your own configuration from a built-in one.
3. **For one repository:** see the next section.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/configurations.png">
        <img src="docs/user-guide/readme/configurations.png" alt="Settings, Review: the Balanced configuration is selected, with what it runs" width="100%">
      </a>
      <p><strong>The app default.</strong> The line below the preset says what a review will run: provider, agents, model and effort.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/repository-review.png">
        <img src="docs/user-guide/readme/repository-review.png" alt="The repository editor, Review page: provider, preset, effort and what a review will run" width="100%">
      </a>
      <p><strong>One repository.</strong> Each value follows the app default until you change it.</p>
    </td>
  </tr>
</table>

### Give each repository its own rules

Open **Settings → Repositories** and edit a repository. The editor has four pages; **Save** applies all of them.

| Page | What you set for this repository |
|---|---|
| **Repository** | Display name, tags, local clone, GitHub account or token, severity words |
| **Review** | Provider, provider configuration, review configuration, effort, concurrent batch reviews |
| **Revalidation** | The model and effort that Investigate uses, and automatic revalidation |
| **Guidance** | Rules for reviewers, guidance files, risk paths, and what agents can load |

To add review instructions for a repository:

1. Open the **Guidance** page and expand **Review guidance**.
2. Write your rules in **Repository rules for reviewers**: team conventions, what not to flag, review etiquette. Verdi adds them to every agent prompt for that repository.
3. List files in **Guidance files**, one path per line, for example `CLAUDE.md` or a style guide. Verdi reads them at the merge base, so a PR cannot rewrite its own review rules. A path that starts with `/` or `~` is a local file on your Mac.
4. Select **Save**.

Rules and files share a 30 KB budget. The review log states which rules and files each review used.

To get a deeper review for the code where a wrong change is costly, list globs in **Risk paths**, one per line, for example `**/Auth/**` or `**/*Credential*`. A PR that touches one is reviewed at the Large plan or above and High effort or above, with the security area on. This applies whatever the PR's size or the chosen configuration, including the watcher's. Risk paths never make a review shallower.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/repository-guidance.png">
        <img src="docs/user-guide/readme/repository-guidance.png" alt="The Guidance page with four team rules and two guidance files" width="100%">
      </a>
      <p><strong>Guidance.</strong> Short rules work best: what your team cares about, and what reviewers must ignore.</p>
    </td>
    <td width="50%" valign="top">
      <a href="docs/user-guide/readme/watch.png">
        <img src="docs/user-guide/readme/watch.png" alt="Settings, Watch, Schedule page: PR duty days, the check interval and Check now" width="100%">
      </a>
      <p><strong>Watch.</strong> Select the repositories and the weekdays. Each watched repository shows what its reviews will run.</p>
    </td>
  </tr>
</table>

### Let Verdi watch for you

The watcher is off until you turn it on in **Settings → Watch**. Select the repositories to watch and your PR-duty weekdays. On those days Verdi lists the open PRs that need you. It reviews them with each repository's configuration, or it only notifies you. Days that are not selected cost nothing.

### Make it yours

**Settings → Layout** shows each layout as a picture beside the classic one. A click switches to it, and a click switches back. Palettes and text size are in **Settings → General**.

<p align="center">
  <a href="docs/user-guide/readme/layout.png">
    <img src="docs/user-guide/readme/layout.png" alt="Settings, Layout: three or two columns, and the classic or tidy review screen, each as a small picture" width="60%">
  </a>
</p>

The [settings guide](docs/user-guide/settings-and-troubleshooting.md) covers every setting.

### Drive it from a terminal or an agent

Verdi includes a command line tool, `verdi`. Each command goes to the running app, so a review started from the terminal shows in the app like any other. If the app is not running, the tool starts it in the background. Link the tool once, using the path of your `Verdi.app`:

```bash
mkdir -p ~/.local/bin
ln -sf /Applications/Verdi.app/Contents/Helpers/verdi ~/.local/bin/verdi
```

If another tool named `verdi` is already on your `PATH`, for example the AiiDA command line, give the link another name, such as `~/.local/bin/verdi-review`. The tool works under any name; its help text still says `verdi`.

```bash
pbpaste | verdi review        # queue every PR link on the clipboard
verdi prs                     # open PRs that need you, per repository, with their review state
verdi repos add owner/repo    # add a repository after GitHub confirms access
verdi repos set new/name --previous-name old/name   # keep review memory after a rename or move
verdi status --json           # running and queued reviews, for an agent
verdi wait owner/repo#12      # block until that review ends; exit 1 if it failed
verdi results owner/repo#12   # the findings, with ids
verdi skip owner/repo#12 --finding 1a2b3c4d --reason "pre-existing"   # skip a finding, as Skip in the app
verdi stop owner/repo#12      # stop a review, or drop it from the queue
verdi doctor                  # gh, account, providers and repositories
```

To let the tool post, turn on **Allow the verdi command line tool to post** in Settings → Review. Every posting command then shows what it would send, and posts only with `--confirm`:

```bash
verdi post owner/repo#12 --finding 1a2b3c4d                  # dry run: account, commit, text
echo '{"findings":[{"id":"1a2b3c4d","body":"Reworded"}]}' \
  | verdi post owner/repo#12 --plan - --confirm              # post an agent's own wording
verdi comment owner/repo#12 --body "Can you add a screenshot?" --confirm
```

Run `verdi help` for every option.

## How a review goes

```mermaid
flowchart LR
    Browse["Browse All PRs"] --> Choose["Choose PRs"]
    Paste["Paste PR links"] --> Choose
    Choose --> Run["Run a review"]
    Run --> Inspect["Inspect findings<br/>beside the diff"]
    Inspect --> Triage["Verify · edit · reject"]
    Triage --> Post["Post selected<br/>comments"]
```

You choose which PRs to review. Verdi posts findings only after you confirm them, unless you turn on automatic posting for the watcher. That setting is off by default.

## Get started

Verdi has no packaged download yet. You build it from source, which takes a few minutes.

**You need:** macOS 14 or later, a current Xcode (verified with Xcode 27.2; CI uses the `macos-latest` runner), the [GitHub CLI](https://cli.github.com/) signed in, and one review provider: [Claude Code](https://claude.com/claude-code), [Codex CLI](https://github.com/openai/codex), or a custom CLI.

1. Clone the repository and open the project.

   ```bash
   git clone https://github.com/3257/verdi-public.git Verdi
   cd Verdi
   open Verdi/Verdi.xcodeproj
   ```

2. In Xcode, select the **Verdi** scheme and run it.
3. Follow first-run setup. It checks GitHub and your provider, then helps you add a repository.
4. Open **All PRs**, select a pull request, and start a review.

The [setup guide](docs/user-guide/getting-started.md) covers tokens, signing with your own team, and provider configuration.

## Your code and your data

- Verdi runs on your Mac. There is no Verdi server that receives your tokens, code, prompts or diffs.
- A review sends the pull request and its code context to the provider you configured. That provider's terms apply.
- GitHub credentials stay with the GitHub CLI. A token that you enter in Settings is stored in the macOS Keychain.
- Verdi sends no crash reports or usage analytics.
- A pull request can contain text that tries to instruct the review agent. Verdi limits what an agent can do, and some risk remains.

Read the full [privacy note](docs/PRIVACY.md) and the [security model](SECURITY.md#security-model).

## Documentation

| Guide | What it covers |
|---|---|
| [Get started](docs/user-guide/getting-started.md) | Build, connect GitHub, configure a provider, add a repository |
| [Review a PR](docs/user-guide/review-a-pr.md) | One PR, a pasted batch, and follow-up reviews of new commits |
| [Watch and activity](docs/user-guide/watch-and-activity.md) | Automatic checks on selected repositories and the activity log |
| [Notes and Insights](docs/user-guide/notes-and-insights.md) | Review notes, exports, and usage reports |
| [Settings and troubleshooting](docs/user-guide/settings-and-troubleshooting.md) | Every setting, and what to do when a check fails |
| [Feature catalog](FEATURES.md) | The complete list of what Verdi does |

## Project

[Contributing](CONTRIBUTING.md) · [Developer notes](docs/development.md) · [Security reporting](SECURITY.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Apache License 2.0](LICENSE) · [NOTICE](NOTICE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Verdi is an independent project. It is not affiliated with or endorsed by GitHub, Anthropic, OpenAI, Bitrise, Slack, Atlassian, Amazon Web Services, or any other company whose product it names or works with. Those names belong to their owners.

The pictures and the video on this page come from a scripted run over fictional demo data; any match with a real account is a coincidence. The [developer notes](docs/development.md#readme-media) say how to record them again. The [golden screenshots](docs/testing/golden-snapshots/README.md) are separate: they are regression baselines.
