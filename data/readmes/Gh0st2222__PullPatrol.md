<h1>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="docs/brand/lockup-light.png">
    <img alt="PullPatrol, the pull request companion" src="docs/brand/lockup-dark.png" width="520">
  </picture>
</h1>

A Windows app that looks after the pull requests and issues of your GitHub repositories. AI reviewers read every change and explain it in plain words, agents fix issues and test the fix, and you decide with one click.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/review-light.png">
  <img alt="A reviewed pull request. Three lamps say that it doesn't work yet, is safe, and fits with one concern. Below stands what it adds and changes, and at the bottom are the buttons Approve, Request changes, Comment, Decline and Merge." src="docs/pictures/review-dark.png">
</picture>

## Everything in its place

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/list-light.png">
  <img alt="The stages of the pull requests at the left with their numbers, among them Being reviewed, Review queue, To review, Your decision, Delivered, Not delivered yet and Ready to merge. The open one says that joan pushed 2 new commits after your request, with a button See what is new." src="docs/pictures/list-dark.png">
</picture>

Pull requests move through stages, and the numbers at the left say how many are where: what is to review, what waits for your decision, whether the changes you asked for were delivered, and what can be merged. What fails its checks stands apart from what passes them and from what is still being checked. Issues and agents have stages too.

Each row says in one sentence how it stands, with a sign and a colour:

- **Blue**: something new came in, such as commits after your request for changes, or an answer to you.
- **Purple**: you decide.
- **Red**: it has to be fixed.
- **Green**: ready to merge.
- **Amber**: it waits for somebody else.
- **Plain**: nobody has looked at it yet.
- **Grey with a dashed frame**: a draft.
- **Grey with a moving ring**: an AI is at work on it.

## Three lamps for every change

Three reviewers look at a pull request without seeing each other's answers, and each lights one lamp:

- **Works:** does it do what it says, also at the edges? Is it tested?
- **Safe:** can it harm your users, your data or your build? Does it break anyone?
- **Fits:** does it follow the rules and the style of this repository?

Rings mean that there are newer commits than the review. A fourth reader, the lead, then checks each finding against the code and drops the wrong ones, so you don't read three times as many false alarms. You can see what was dropped, and why.

The reviewers follow what your repository says in `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` and similar files. They are read from the branch a change goes into, so a pull request can't rewrite the rules it is judged by.

## Warning signs that can't be talked away

Some signs are found by plain code, before any AI: downloads that run at once, secrets being collected, install scripts, more rights for a workflow, hidden characters, removed tests, or a description that gives orders to an AI reviewer. While a serious one stands, PullPatrol never recommends an approval.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/danger-light.png">
  <img alt="A pull request called Speed up the build. A red box lists that its description talks to an AI, that it downloads something and runs it at once, and that it takes all environment variables. The AI would decline it." src="docs/pictures/danger-dark.png">
</picture>

## Decide fast

**Approve**, **Request changes**, **Comment**, **Decline** and **Merge** are always at the bottom, and each has a key. The text for the author is already written, with remarks on the right lines. All remarks are ticked, and marked if the AI wasn't certain. You read it, change it, take out what you don't want, and send it. Nothing is ever posted without your click.

Click the plus sign next to a line to write a remark of your own, with other code if you like. The author can take suggested code over with one click, yours and the AI's. What you type is kept until you send it, also after closing the app.

On your own pull request, where GitHub takes no request for changes, **Copy the problems** puts everything a review found into one text that you can give to any other AI.

When the author pushes again, **New since your review** shows only what is new. The next AI review reads only that too, with everything in mind that was found before, and says which problems are solved. It costs a fraction of the first one. Under **Ask** you can ask the AI anything about the change. Only you see that.

**Run checks**, above the list, starts the checks of all pull requests where they haven't run. GitHub holds them back when somebody from outside sends a change. PullPatrol says which ones change the checks themselves, so you can look first.

Select several pull requests, and they go into the review queue. It waits for the project's checks, so nothing is spent on a change that doesn't build. You can change the order, start one at once or pause it. Pull requests that solve the same issue or change the same files warn you before you merge the wrong one first.

## Together, without doing it twice

If others look after the same repositories with PullPatrol, make a team in the settings and invite them. Everybody sees what the others are reviewing right now and reads their reviews, so the same version isn't paid for twice. If a teammate's AI is reading a pull request already, yours waits for the result and uses it. You can still run your own at any time. Hand a pull request or an issue to a teammate with a few words, and it moves from your inbox to theirs.

A team is a private repository on GitHub that belongs to one of you. There is no other server, and it works for any number of people and repositories.

## Everything that needs you, in one list

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/inbox-light.png">
  <img alt="The inbox lists reviews to decide and new issues of all repositories, each with the reason why it is there." src="docs/pictures/inbox-dark.png">
</picture>

The inbox covers all your repositories: agents that wait for you, reviews to decide, your own pull requests with a problem, people who wait for an answer, what was handed to you, and what is new. PullPatrol looks at GitHub every few minutes, and Windows tells you when a review is finished or an agent has a question. If you want, new pull requests of a repository are reviewed as they come in.

## Pictures and videos, right there

Pictures and videos from descriptions, comments and changed files play inside the app. Compare a picture before and after side by side or laid over each other, zoom in, and step through a video frame by frame.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/viewer-light.png">
  <img alt="The viewer shows a picture of a tide clock before and after the change, side by side." src="docs/pictures/viewer-dark.png">
</picture>

## Give issues to agents

For issues the lamps say whether something is **Real**, **Clear** and **Fits** the project. You also see where in the code it happens, how it could be solved, what is missing, and which other issue says the same.

Then give one or several to agents, bugs and feature requests alike. Each works in its own copy of the repository. It shows the problem with a test, fixes it, and runs the project's checks. The three reviewers look at the result, and what they confirm goes back to the agent once. You get the report, the changes, and a list of the commands that really ran. Send it back with a note, open the pull request, or throw it away.

When reviewers comment on the pull request or a check fails, press **Continue**. The agent answers the comments you choose, repairs the checks, and you push the result. After the merge its copy is deleted.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/pictures/agent-light.png">
  <img alt="An agent has fixed the issue Clock shows 24:00 instead of 00:00. The report says what was wrong, what changed and how it was tested. Below stands which commands really ran." src="docs/pictures/agent-dark.png">
</picture>

## PullPatrol Pro: three reviewers, a lead, and one bill

PullPatrol stays free with your own key. **PullPatrol Pro** is the same app with the AI included: pick a plan, and it reviews pull requests, triages issues and fixes bugs with no API key to juggle. Usage shows as simple percentages of your limits.

| | **Starter** $20/mo | **Pro** $50/mo · *Most popular* | **Max** $100/mo | **Max X2** $200/mo |
|---|---|---|---|---|
| For | Your own projects | Maintainers with a queue | Busy repositories | Heavy queues and the biggest days |
| AI included / month · approx. | **≈ $110+ worth** | **≈ $290+ worth** | **≈ $590+ worth** | **≈ $1,190+ worth** |
| In any 5 hours | 10% of the month | 10% of the month | 10% of the month | 10% of the month |
| In any week | 50% of the month | 50% of the month | 50% of the month | 50% of the month |
| Model | DeepSeek V4.1 Flash 1214 | Same | Same | Same |
| Reviews at once | 1 | 2 | 4 | 8 |
| Agents at once | 1 | 2 | 4 | 8 |
| Repositories with auto-review | 3 | 15 | Unlimited | Unlimited |
| Computers | 1 | 2 | 3 | 5 |
| Commercial-use licence | ✓ | ✓ | ✓ | ✓ |

- **Plans right in the app.** **Subscribe or sign in** under Settings opens the four plans as cards — the price, what each plan includes, and what it adds to the plan before it (Pro: *2.6× the AI usage of Starter*, 15 repositories with auto-review). Pick one and PullPatrol shows a code and takes you to checkout. Once you are on a plan, **Upgrade** opens the same screen: pick the plan you want and the billing portal opens in your browser — a higher plan applies at once, and a lower plan takes effect at the end of the period you already paid for. Your current plan is marked. **Continue with Google** or **Continue with GitHub** at the top of the plans dialog links the plan to your account instead of one computer: buy once, and every computer where you sign in to that account joins the plan by itself.
- **Every plan gets DeepSeek V4.1 Flash 1214**, the same model on every plan. Plans differ only in how much AI you get and how much can run at once. Pro's 2 reviews + 2 agents at once is the normal setting; Starter halves it, Max and Max X2 go up to 8.
- **Visible limits, simple percentages.** In any 5 hours up to 10% of your month's AI (20% of a week's share), in any week up to 50%, and each month the full allowance — checked on the gateway before every call, so nothing can overshoot. In the app the plan card (AI page and Costs page) shows three bars — 5 hours, week, month — with the percentage used, and each review on Pro ends with `Included in PullPatrol Pro`. Dollars appear only for services you pay for yourself (Costs → What your own services cost).
- **One bill.** Cancel any time; the plan runs to the end of the period. Payments are non-refundable, like other AI providers, and unused AI does not roll over. Every plan includes a commercial-use licence for one person on the plan's computers.
- **Or stay free:** OpenCode, Anthropic, OpenAI, Google, Ollama, LM Studio and any compatible server keep working, with or without Pro.

[Plans, limits, privacy and how connecting works](docs/PRO.md) · [Pricing page and checkout](https://pro.gh0sting.dev/) (the Pro gateway address; your PullPatrol shows it too).

## Start

You need Windows 10 or 11, [Git](https://git-scm.com/downloads/win), [GitHub CLI](https://cli.github.com), and either a key for an AI service, models on your own computer with Ollama or LM Studio, or a [PullPatrol Pro](docs/PRO.md) plan with the AI included. Get the installer from the [latest release](https://github.com/Gh0st2222/PullPatrol/releases/latest), or [build it yourself](docs/BUILDING.md). The installer isn't signed, so Windows may warn you: choose **More info** and **Run anyway**. The first screen helps with the rest.

PullPatrol tells you when a new version is out, shows what is new, and installs it with one click. The installer brings two builds, one of them for processors with AVX2, and picks the one that suits your computer.

| Key | |
|---|---|
| `I` | Inbox |
| `?` | What the signs mean |
| `1` `2` `3` | Pull requests, issues, agents |
| `J` `K` | Next and previous |
| `R` | Review a pull request, look into an issue |
| `A` `X` `C` | Approve, request changes (on your own: copy the problems), comment |
| `F` | Give an issue to an agent |
| `/` | Find |

There is also `patrol` for the terminal, for example `patrol review owner/repo#12`. It prints the review and posts nothing. It ends with 0 if it would approve and with 3 if not.

## What you should know

- **What the AI service sees.** Changes, the files the reviewers open, descriptions, comments and pictures go to the service you chose. With PullPatrol Pro they pass through the Pro gateway on their way to the AI provider; it keeps usage in dollars (model, tokens, cost, time) and never stores or logs prompts, diffs or answers. Without Pro, PullPatrol has no server of its own and collects nothing. Names and prices of models come from models.dev, and agents may look things up on the web.
- **Your GitHub account.** PullPatrol works through `gh` and never sees your token.
- **What a team sees.** The reviews of the repositories you share, what you are reviewing, which issues your agents have, and what you hand over. Not what it cost, your drafts, or your instructions for the AI. Whoever is in the team can write to its repository, so invite only people you trust, and remember that a shared review of a private repository can be read by the whole team.
- **Reviews run nothing.** Reviewers only read. They have no terminal, no network and no way to post.
- **Agents do run code.** To test a fix, an agent runs commands from the repository on your computer, with your rights. That isn't a sandbox. Risky commands ask first, and you can have every command ask. If you trust one agent, a click lets it go on without asking, except where a command could erase a drive or show a secret to the AI. Once an agent has seen something secret, it asks before it contacts a website, until you allow that for good.
- **Checks run code too.** Starting the checks of a pull request runs its code on the project's build servers. GitHub asks for a maintainer's yes for a reason, so look at a stranger's change first. PullPatrol only starts the version you were shown.
- **Costs.** Settings show what the AI has cost, by day, month and repository, and you can set a limit per month. That page counts your own API keys and local models only; with PullPatrol Pro the plan card there shows how much of each AI limit is used as a percentage, and Pro turns are not counted as money.
- **Space on your drive.** Repositories are copied without their old file versions, and copies you haven't used for long go when a limit is reached. Settings show what takes how much, and a button cleans up. When you uninstall, tick **Delete the application data** and nothing stays.
- **Updates.** PullPatrol asks GitHub for a new version when it starts and every 5 minutes. You can choose how often, or switch it off. Nothing is installed without your click, and a download that isn't exactly the file GitHub describes is thrown away.
- **An AI can be wrong.** Three green lamps are advice, not a guarantee.

It can't change someone else's pull request, and it only knows GitHub and Windows.

## Licence

**Free for personal use. Pro for work.** The [PullPatrol Source Licence 1.0](LICENSE.md) — the same terms as [Ghost](https://github.com/Gh0st2222/ghost-harness), whose agent engine PullPatrol is built on — lets you read, change, run and share PullPatrol for personal, educational and evaluation use. Use at work, for a business or for clients needs any [PullPatrol Pro](docs/PRO.md) plan (one per person, covering the plan's computers) or a written commercial licence. [Selling PullPatrol itself](COMMERCIAL.md) or offering it as a hosted service needs an agreement. [Contributions](CONTRIBUTING.md) are welcome.
