# Diff Walkthrough

**Understand a code change before you approve it.** Diff Walkthrough uses the AI agent you already have to explain a
change step by step, in an order that makes sense, right next to the diff.

![A recording of VS Code. A pull request link is entered, the walkthrough is written, two steps explain the change above the code, and a draft comment is saved on a line.](images/demo.gif)

_A walkthrough of a small pull request with Claude Code. Waiting and typing are sped up._

- **See what changed and why.** Each step says what the code did before, what it does now, why it changed, and what to
  double-check.
- **Know where a reason comes from.** When a commit message, a comment, or your own prompt gives the reason, the step
  quotes it. Otherwise it is marked "Inferred".
- **Miss nothing without knowing.** Changes that no step explains are listed.
- **Review pull requests in VS Code.** Paste a GitHub link, comment on lines, and submit your review.
- **Use your own agent.** It works with Claude Code, or a model in VS Code such as GitHub Copilot's. There is no other
  account to create, and the extension collects no usage data.

![A step titled "Retry failed uploads". It explains the code before and now, why it changed, and two points to double-check, above the diff.](images/step.png)

**It explains changes. It does not approve them.** Explanations are written by AI and can be wrong, so always
check them against the code beside them.

> **This is an early preview.** It may have bugs, and things may change between versions. It has been used by hand only
> in VS Code on Windows so far. The automated tests also pass on macOS and Linux. Editors based on VS Code, such as
> Cursor, are untested.

## What you need

- VS Code 1.105 or later, and Git
- One of these agents:
  - **Claude Code** 2.1.358 or later, installed and signed in
  - **a model in VS Code** that can use tools, for example from GitHub Copilot

## Install

The extension is not in the VS Code Marketplace yet, so you build it yourself. You also need
[Node.js](https://nodejs.org) 24.5 or later.

```powershell
git clone https://github.com/greggnog/diff-walkthrough.git
cd diff-walkthrough
npm install
npm run package
code --install-extension diff-walkthrough-0.0.1.vsix
```

If VS Code was open, run **Developer: Reload Window** from the Command Palette. To update later, run `git pull` and
then the last three commands again, with `--force` at the end of the last one.

Please do not share the `.vsix` file that you build. It includes the Claude Agent SDK, which is not open source.

## Use

Open a folder that is in a Git repository, except for pull requests. Then press **Ctrl+Shift+P** (**Cmd+Shift+P** on a Mac) and run one of
these commands:

| Command | What it does |
|---|---|
| **Walk Through Uncommitted Changes** | Explains your staged, unstaged, and new files |
| **Walk Through a Branch** | Explains what a branch changed since it split from another one. Nothing is checked out. |
| **Walk Through a Commit** | Explains one commit |
| **Walk Through a Pull Request** | Explains a pull request on github.com, from its link. No folder needs to be open. |
| **Open a Saved Walkthrough** | Continues where you stopped, without using the agent |
| **Delete All Saved Walkthroughs** | Deletes those of the folder that is open, and of all pull requests |

For uncommitted changes, you can also select the numbered-list button at the top of the **Source Control** view.

<img src="images/start.png" width="600" alt="The start screen, where you choose the agent and the files, and can add background">

On the start screen, choose the agent and the files, and add background if it helps. Then select **Start**. The
overview appears first, and you can read each step as soon as it is finished. **Alt+Right** and **Alt+Left** move
between steps.

To review a teammate's branch, run `git fetch` first. The extension does not do this for you.

### Pull requests

Copy the link of a pull request, run **Walk Through a Pull Request**, and press **Enter**. The walkthrough shows
existing comments below their lines.

To write a comment of your own, select a line number. Hold **Shift** and select another to include more lines. Next
to a "Double-check" point, **Comment on this** fills in its text for you to edit. Comments are saved as drafts on
your computer, and **Your drafts** lists them all.

![A step of a pull request, with a draft comment marked "Not posted" below a changed line.](images/pull-request.png)

**Submit review** shows everything that will be posted, with your account and the version you read. Nothing is posted
until you select its button. Choose to comment, approve, or request changes. Nothing is chosen or suggested for you.
Your drafts and overall comment are posted as one review with that decision. If the connection is lost while posting,
the extension asks you to check GitHub before you can submit again, so that nothing is posted twice.

The first time, VS Code asks you to sign in to GitHub. The extension uses VS Code's own sign-in and never stores your
token. VS Code will say that the `repo` permission allows **reading and writing** your repositories. GitHub has no
narrower permission for private pull requests with this kind of sign-in. The extension writes only one thing: a review,
when you post it.

If the pull request belongs to your employer, check that their rules allow its code to be sent to the agent you
choose. Your organization may also have to approve VS Code's access on GitHub.

Only github.com works, not GitHub Enterprise Server. Git 2.31 or later is needed.

## Privacy

**Nothing is sent before you select Start.** After that, these go to the agent you chose, and nowhere else:

- the changes in the files you included
- commit messages, when you review a branch, commit, or pull request
- the title and description of a pull request, unless you leave them out
- the background and prompts you left on the start screen
- other files that the agent looks up in the repository to understand the change

The agent can look up any file that Git tracks, and new files that Git does not ignore. **If a file with secrets is
committed to the repository, the agent can read it**, unless the file is part of the change and you leave it out.
The agent cannot read files that Git ignores and does not track, files you leave out, or anything outside the
repository. It cannot change files or run commands.

What the agent's provider does with this is covered by your own agreement with them. Each walkthrough also counts
toward your usage limits or costs with them.

**Your prompts:** for uncommitted changes, the extension looks through your Claude Code conversations on this
computer for the prompts behind the changes. It shows them on the start screen, where you can edit or clear each one.
Those that led to a change are selected at first, so check them before you start.

**Pull requests:** the extension contacts GitHub only for the pull request whose link you gave, to read it, its
comments, your own reviews of it, and whether it has new commits, and to post a review when you select the button for
it. Comments are not sent to the agent. The code is downloaded to a temporary
folder in VS Code's storage, which is deleted when you close the walkthrough. Your own repositories are not touched.

**Saved walkthroughs** stay on your computer, in VS Code's storage for the folder. Those of pull
requests are stored for your user, so every window lists them. They contain the explanations, the
code of the changed files you included, and any background and prompts you added. For pull requests, they also contain
the title, description, and earlier version of the changed files, including files you left out. They are kept until you delete them.
Draft comments are stored there too. They are never sent to the agent, and are deleted with the last saved walkthrough
of their pull request, after a warning. While a review is being posted, a copy of its overall comment is kept until
the result is known.

The extension collects no usage data. Its log, under **View > Output > Diff Walkthrough**, is also only on your
computer and does not record your code or prompts.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `diffWalkthrough.maxChangedLines` | 10,000 | The largest change to send. The agent's own limit can be lower. |
| `diffWalkthrough.generatedFiles` | Lock files, `dist/**`, and similar | Files that are left out unless you include them |
| `diffWalkthrough.claudePath` | Empty | Where `claude` is, if it is not found automatically |

## Known limits

- On Windows, only `claude.exe` is found automatically. For other installs, set `diffWalkthrough.claudePath`.
- Some Copilot models are listed but refuse requests from extensions. If that happens, choose another one.
- A Claude Code sign-in is used from your own settings, but not from a repository's `.claude` folder.
- Prompts are found only in Claude Code conversations. Edits made by its subagents are missed.
- Walkthroughs that are stopped or fail are not saved.
- Replying to existing comments, resolving them, and merging are only possible on GitHub.
- Binary files and submodules are listed, but not explained.
- Very long lines and very large files are shown without colors.

## If something goes wrong

The message says what failed and what to try. For more, open **View > Output** and choose **Diff Walkthrough**.

### The walkthrough is blank

VS Code may also show "Error loading webview" and "Could not register service worker". This is a
[known VS Code problem](https://github.com/microsoft/vscode/issues/247035) that affects other extensions too.
Finished walkthroughs are saved, so you can open them again afterwards.

1. Save your work and close **all** VS Code windows. Reloading one window may not be enough.
2. Check that VS Code is no longer running, for example in Task Manager on Windows. Then open it again.
3. If it is still blank, close VS Code again and delete its `Service Worker` folder, which is a cache. On Windows it is
   `%APPDATA%\Code\Service Worker`, on a Mac `~/Library/Application Support/Code/Service Worker`, and on Linux
   `~/.config/Code/Service Worker`. This has helped some people, but not everyone.

### Something else

If that does not help, or an explanation is wrong or inappropriate,
[open an issue](https://github.com/greggnog/diff-walkthrough/issues/new/choose). Say which agent and model you used, and leave
out private code, because issues are public. You can also report bad output from a Copilot model to GitHub at
copilot-partners@github.com.

## Contributing

Ideas, bug reports, and code are welcome. Start with the
[contributing guide](https://github.com/greggnog/diff-walkthrough/blob/main/CONTRIBUTING.md). Report security problems
[privately](https://github.com/greggnog/diff-walkthrough/blob/main/SECURITY.md), not in an issue.

The project follows [spec-driven development](https://github.com/greggnog/diff-walkthrough/blob/main/docs/spec-driven-development.md),
and its requirements and decisions are in
[specs](https://github.com/greggnog/diff-walkthrough/tree/main/specs).

## License

[MIT](https://github.com/greggnog/diff-walkthrough/blob/main/LICENSE). Some files come from other projects, as listed
in the [notices](https://github.com/greggnog/diff-walkthrough/blob/main/THIRD-PARTY-NOTICES.md). The Claude Agent SDK,
which npm installs, is under Anthropic's own terms.

Diff Walkthrough is an independent project. It is not made or endorsed by Anthropic, GitHub, or Microsoft.
