<p align="center"><img src="desktop/icon.png" width="104" height="104" alt="The Callback logo"></p>

<h1 align="center">Callback</h1>

<p align="center">A talent agent for software and AI engineers.</p>

<p align="center"><strong>It reads the job posts so you do not have to, and it tells you when not to apply.</strong><br>For the few worth an evening, your CV, letter and answers are ready. You send them.</p>

<p align="center">Made by <a href="https://github.com/rajdeepmondaldotcom">Rajdeep Mondal</a>, for friends who were laid off.</p>

<p align="center"><a href="#install-it">Install it</a> &nbsp; <a href="#what-you-need">What you need</a> &nbsp; <a href="#what-it-does-by-itself">What it does</a> &nbsp; <a href="#what-leaves-your-computer">What leaves your computer</a> &nbsp; <a href="#keep-it-or-remove-it">Update or remove it</a></p>

<p align="center"><img src="site/img/demo.gif" width="800" height="500" alt="Half a minute of Callback at work: a post it says to skip because it looks fake, the best jobs with their scores, an application that is ready, and an offer explained. Every name in it is made up."></p>

## Why I built this

One of the reasons is that many of my close friends were hit by layoffs. I could not help them directly, so I made this, to help them in whatever way I can.

If you are looking for work too, it is for you as well. I hope it makes the search a little lighter, and that you get your callback soon.

## In short

Callback is an app for your own Mac, Windows or Linux computer. It finds jobs on companies' own hiring pages and in public job lists, reads the ones that suit you best, and tells you how well each one fits you and what the catch is. It looks for signs that a job has closed or is fake, and says so when it cannot tell. For the good ones it writes a one-page CV, a letter and the form answers. It also finds who to write to there, and has the message ready. Then it stays with you through follow-ups, interview practice and the offer.

- **What it costs:** Callback is free and open source. It needs a paid plan for Claude, the AI made by Anthropic. The cheapest, Claude Pro, cost [20 dollars a month](https://claude.com/pricing) before tax on 28 December 2026. The free plan does not work.
- **What it never does:** press Submit, send a message or make an account. You do that yourself, always.
- **Where your CV goes:** to Anthropic, through your own Claude plan, and into the employer's form when you apply. There is no Callback server and no account. [Here is all that leaves your computer](#what-leaves-your-computer).
<!-- The price is also in site/index.html and web/src/components/settings/claude.tsx. Change all three together. -->

## Install it

One line installs it. It downloads about 300 MB, or 500 MB on a computer without Google Chrome, and takes a few minutes. It takes longer on a slow connection or computer, or on a Mac that first has to install Apple's command line tools. On a new computer it asks a few questions, and Enter means yes. You can read the line's script first: [install.sh](install.sh), or [install.ps1](install.ps1) for Windows, each under 200 lines.

**Mac and Linux.** Open Terminal, paste this line and press Return. On a Mac, press Command and Space and type Terminal to find it. On Ubuntu and Debian, first run `sudo apt install curl git`.

```bash
curl -fsSL https://raw.githubusercontent.com/getcallback/callback/main/install.sh | sh
```

**Windows 10 and 11.** Open PowerShell from the Start menu, paste this line and press Enter. You do not have to be an administrator.

```powershell
irm https://raw.githubusercontent.com/getcallback/callback/main/install.ps1 | iex
```

If it stops, it says why. Paste the same line again, and it goes on from there.

If your company reaches the internet through a proxy, tell the terminal its address first, and Callback keeps it: `export HTTPS_PROXY=http://proxy.example.com:8080`, or in PowerShell `$env:HTTPS_PROXY = 'http://proxy.example.com:8080'`.

Callback is an app now, with its own window: in the Applications folder of your user folder on a Mac, in the Start menu on Windows, and in the list of apps on Linux. It opens by itself the first time, and takes you through this:

1. **Claude Code.** If it is not on your computer, one button installs it.
2. **Your Claude plan.** One button opens Claude's own page in your browser. You sign in there, and Callback continues by itself. It never sees your password.
3. **Your CV.** Without one, you can tell it about your work instead. It can also read your LinkedIn page as a PDF, your GitHub, and what another AI knows about you. You tick what is right, and it asks you less. Then come a few short questions, while it looks for jobs. If you have an interview already, or one job in mind, it starts with that.

In a trial on 25 December 2026, the first real job was ready about 10 minutes after the CV, with its own CV, letter and answers.

## What you need

- **A paid Claude plan.** Callback does its thinking with [Claude Code](https://claude.com/claude-code), signed in as you. It uses your plan's limits, and costs nothing else. You can [cancel the plan at any time](https://support.claude.com/en/articles/8325617-cancel-your-pro-max-or-ultra-subscription), at least a day before the next payment. It then runs to the end of the time you paid for, and what Callback has written stays on your computer.

  You sign in yourself, with your own plan, to Claude Code as Anthropic made it, and [Anthropic's rules](https://code.claude.com/docs/en/legal-and-compliance) leave you free to do that. They also say that an app may not send requests through the plans of its users for them, that a plan is meant for ordinary use by one person, and that Anthropic can act without telling you first. Whether Callback fits those rules is for Anthropic to say, and Anthropic does not endorse it. If you would rather pay for each use, sign Claude Code in to an Anthropic Console account with `claude auth login --console`, and Callback uses that.
- **A Mac, Windows 10 or 11, or Linux**, with about 2 GB of disk.
- **Chrome, Edge or Brave**, on Windows and Linux, for a window of its own. With Firefox, Callback opens in a tab and works the same, only without the microphone.

One application, from reading about the company to a finished CV, letter and answers, uses about 8 calls to Claude and takes about 4 minutes. That was measured with three made-up jobs on 25 December 2026, and includes one draft each that the checks sent back. Finding who to write to is about 2 more calls and 1 to 2 minutes, in the background. Settings shows how much of your plan is left.

Git, Node.js and Claude Code are installed for you if they are missing, after you say yes. On Linux, you install git yourself, and it tells you how. Claude Code comes from Anthropic's own installer, which may replace another copy that was installed with npm. One that is too old is updated, also after you say yes. A copy of the Chromium browser is downloaded without asking, into the folder Playwright shares between programs.

## What it does by itself

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/img/jobs-wide-dark.webp">
  <img src="site/img/jobs-wide-light.webp" alt="The Jobs screen: the best matches on the left, and one job on the right with its score, why it fits and why it may not. Every name in it is made up.">
</picture>

- **When your CV does not say it all**, it looks through your GitHub, private repositories too, and the folders you choose. It asks you about the rest, and shows you the exact lines to add. Nothing goes in without your yes.
- **It says which job comes first, and why.** It lays the best ones side by side with everything you told it, and you can compare two or three of them yourself. A job that is close, at a company where you know somebody, is one to ask about first.
- **Every morning at seven**, once you say yes to it, it looks for new jobs, reads the ones that suit you best and gets the best few ready, until six are waiting for you to send. When you have not opened Callback for more than three days, it gets no more of them ready until you are back. It alerts you at most once a day, and only when something needs you.
- **When LinkedIn, Naukri or another site emails you new jobs**, give it the whole email. It looks for each job at the employer, reads the ones it finds, and tells you which ones to open yourself. It never opens the links to those sites.
- **While you fill in a form**, it opens the employer's own page and puts in what it knows. You check it and press Submit. When their page thanks you, and Callback still shows the form, it saves that you applied.
- **After you apply**, it keeps the days: when to write to somebody there, when to follow up, and when to stop. No follow-up falls on a weekend.
- **When a company writes back**, paste the message, or save the email in a folder that you choose for it. It says what they mean, writes your reply, and turns the times they offer into buttons in your own time zone. One press puts the time into your reply and the interview on its day. The message can also be from a stranger with an offer, and it says when that reads like a scam.
- **You change its CV like a Word document.** Every word, size, colour, margin and section is yours to change, and the page on the screen is the page that prints. It checks what you save against your own history.
- **Before an interview**, it knows the CV and letter you sent and practises with you on what they are likely to ask.
- **When an offer comes**, it reads it line by line, says what is missing and what to ask for.

## Who to write to

For each application worth sending, Callback looks up who leads the team, who hires for it, and who would be a colleague there. It names somebody only when a page that Claude's web search found says that they work there, and it shows you that page. When it is not sure of anybody, it says so.

- **The message is ready before you open the job:** a short line for the LinkedIn invitation, and a message for after they accept. One press copies it and opens LinkedIn. You send it.
- **One person at a time.** If nobody answers in three days, it brings you the next one, for up to two weeks. After one week, it is also time to follow up.
- **People you know come first.** Give it the list of connections that LinkedIn lets you download, once, and it helps you ask them for a referral. For somebody from your college or a past employer, it gives you the LinkedIn search and writes the message once you say who you found.
- **When a company has no job open for you**, it can work out what they seem to need, and write that note as well. It tells you when it would not send it.

## What it never does

- Press Submit, send a message, post anything or make an account for you. In a form, [code keeps it off the button](web/src/lib/apply/submit-guard.mjs).
- Put a number, a quote or a link in your CV that is not in your own history. A letter or an answer can also use what the job post says, but only about the job. [Code checks every draft](agent/grounding.mjs) for that.
- Track you. There are no analytics, and no server that sees your files. A company's own careers page can hold trackers, and they load when Callback opens that page to read a job, as they would in your browser.
- Ask for your Claude password. You sign in to Claude Code yourself, with Anthropic.

## What leaves your computer

Your CV, jobs, contacts and pay are kept in the Callback folder, which only your own account can read, and git ignores them. This is all that goes out:

| To | What |
|---|---|
| Anthropic, through your own Claude Code | Your CV, your notes, what you tell Callback about yourself, your LinkedIn page and what another AI knows about you if you give them, your interviews and the jobs you turn down, what you want to be paid, the least you would take and what you earn now if you say so, job posts, the text of the form you fill in, the emails and offers you paste in or save in the folder you chose for them, what you say and the code you write when you practise an interview, the letters and messages it writes and what you change in them, how your applications went, your public work on GitHub, the text of the documents and links you give it, the notes, file names, package names and change messages of the repositories you tick or link to (never the code files), a finished test you ask it to check, with its code, and the person you want to write to, with the messages between you. Claude Code sends requests to Anthropic only. Whether Anthropic may train on it is your choice, at claude.ai/settings/data-privacy-controls. |
| Claude's web search | The company and its website, the job title, level and place, what the job is about, the link to the post, the country you live in, and skills that jobs ask for and your CV does not show. When it looks for who to write to, also the person that the post names, and who has just taken over a team there. Never your CV or your notes. |
| The employer's own page, while its form is filled in with you | Your answers, your CV and your letter. The page, and anything it loads, can see them before you press Submit, and a page can send them by itself. |
| Job boards such as Greenhouse, Lever and Ashby, companies' own sites, links you give it, and pages Claude's web search finds | Requests for their pages, in Callback's own name. Himalayas and 4 Day Week also get the country you live in, because they list jobs by country. |
| `storage.stapply.ai`, GitHub and gov.uk | Requests for public lists: open jobs, about 90 of the 110 MB of each search, companies that hire, and employers that can sponsor a visa. |
| GitHub | Your username, if you give it, to read your public work. If GitHub's own program is signed in on your computer, your account, only to read what you ask Callback to look at. |
| GitHub, once a day | The question which version of Callback is the newest, with nothing about you in it. |
| Google, Apple or Microsoft, whichever makes your browser | Your voice, only after you press Speak or a microphone, and only when your computer cannot turn it into words itself. In Callback's own window it never leaves your Mac, when that window was made on macOS 26 or later with Apple's newest command line tools. The first time, your browser or your Mac may ask them for the parts it needs for your language. |
| GitHub, npm, Playwright, nodejs.org and claude.ai | Requests for the parts, only while installing or updating. From claude.ai it is Claude's own installer, only when Claude Code is not there yet and you say yes. |

Callback never reads sites whose rules keep software out, such as LinkedIn, Naukri and Glassdoor. Claude's web search can still quote them, so every fact about a company shows where it came from. When any other site refuses software or asks for a bot check, Callback stops there and gives you the link.

Callback has no password, so someone else who can log in to the same computer could open it while it runs.

## Keep it or remove it

On a Mac and Linux, in Terminal:

| To | Run |
|---|---|
| Update it, or repair it | `sh ~/callback/install.sh --update` |
| Go back to the version before the last update | `sh ~/callback/install.sh --back` |
| Remove it | `sh ~/callback/install.sh --uninstall` |

On Windows, in PowerShell:

| To | Run |
|---|---|
| Update it, or repair it | `powershell -ExecutionPolicy Bypass -File $HOME\callback\install.ps1 --update` |
| Go back to the version before the last update | `powershell -ExecutionPolicy Bypass -File $HOME\callback\install.ps1 --back` |
| Remove it | `powershell -ExecutionPolicy Bypass -File $HOME\callback\install.ps1 --uninstall` |

An update first copies your files to `.callback/copies`, in the Callback folder, and keeps those of the last two versions until you remove Callback. If it cannot copy them, it says why and asks you before it goes on. With nobody there to answer it goes on, because an update does not write over your files.

An update that does not finish, because the power or the connection went, leaves you the version you had. When the computer went off in the middle, that version is put back when Callback starts at the next login, or when you run the update again. If Callback is open while you update it, every main page is opened once before and once after, and when one no longer loads you keep the version you had.

Everything Callback makes and downloads is in the folder `callback` in your user folder, except a few things that have a place of their own:

<details>
<summary>On a Mac</summary>

| What | Where |
|---|---|
| The Chromium browser that draws the PDFs: about 200 MB, or 600 MB if there was no Google Chrome | `~/Library/Caches/ms-playwright` |
| The app, if you want it, and what its window stores | `~/Applications/Callback.app`, and files named `app.callback.desktop` in `~/Library` |
| Starting at login, if you want it | `app.callback.web.plist` in `~/Library/LaunchAgents` |
| The morning search, if you want it | `app.callback.morning.plist` in `~/Library/LaunchAgents` |
| Copies of your files, if you ask for them | `~/Callback backup` |
| Claude Code, if you let Callback install it | `~/.local` and `~/.claude` |

</details>

<details>
<summary>On Windows</summary>

| What | Where |
|---|---|
| The Chromium browser that draws the PDFs: about 200 MB, or 600 MB if there was no Google Chrome | `%LOCALAPPDATA%\ms-playwright` |
| The app, if you want it | `Callback` in the Start menu |
| Starting at login, if you want it | `Callback` in the Startup folder |
| The morning search, if you want it | `%LOCALAPPDATA%\Callback`, and the name of its alerts in the registry, at `HKCU\Software\Classes\AppUserModelId\app.callback` |
| Copies of your files, if you ask for them | `%USERPROFILE%\Callback backup` |
| Claude Code, if you let Callback install it | `%USERPROFILE%\.local` and `%USERPROFILE%\.claude` |

</details>

<details>
<summary>On Linux</summary>

| What | Where |
|---|---|
| The Chromium browser that draws the PDFs: about 200 MB, or 600 MB if there was no Google Chrome | `~/.cache/ms-playwright` |
| The app, if you want it | `callback.desktop` in `~/.local/share/applications` |
| Starting at login, if you want it | `callback-web.service` in `~/.config/systemd/user` |
| The morning search, if you want it | Files named `callback-morning` in `~/.config/systemd/user` |
| Copies of your files, if you ask for them | `~/Callback backup` |
| Claude Code, if you let Callback install it | `~/.local` and `~/.claude` |

</details>

Removing Callback asks whether to keep your CV, jobs and applications, which are in that folder, and keeps them unless you say no. It removes the rest of these lists, except the copies of your files, and Claude Code, which is a program of its own. The browser stays when another program uses it too.

When something does not work, [open an issue](https://github.com/getcallback/callback/issues) and say what you did and what you saw. Leave out your CV, names and pay. When a company writes back, [tell the next person what helped](https://github.com/getcallback/callback/issues/new?template=callback.yml). A star on GitHub helps them find it.

## Look around with a made-up person

On a Mac and Linux:

```bash
node agent/demo.mjs ~/callback-demo && cd web && CALLBACK_ROOT=~/callback-demo npm start -- -p 3199
```

On Windows:

```powershell
node agent/demo.mjs $HOME\callback-demo; cd web; $env:CALLBACK_ROOT = "$HOME\callback-demo"; npm.cmd start -- -p 3199
```

Run it in the Callback folder once Callback is installed. It needs Node.js of your own. Then the app is at <http://localhost:3199> as Tara Quill, an engineer who does not exist, with jobs, an interview and an offer.

## How it is built

**Claude does the reading and writing. Code makes the decisions that must not be wrong.** Haiku sorts titles, Sonnet reads posts and researches companies, and Opus weighs jobs, writes, reviews and coaches. Code works out the score from what Claude read, decides whether a job can be trusted, and rejects any draft with a number, quote or link that neither your history nor the job gives. A rejected draft goes back with the reason and is fixed, not started again.

| To know | Read |
|---|---|
| Where things are, and how a job goes through them | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Which files are yours | [docs/DATA_CONTRACT.md](docs/DATA_CONTRACT.md) |
| Why it does things this way, and what studies say | [docs/WHY.md](docs/WHY.md) |
| What you can run yourself in a terminal | [docs/SCRIPTS.md](docs/SCRIPTS.md) |
| How to change it, and what will not be accepted | [CONTRIBUTING.md](CONTRIBUTING.md) |

## Credits

Callback is open source, under the [MIT license](LICENSE). [CREDITS.md](CREDITS.md) says what comes from others. Anthropic does not endorse Callback.
