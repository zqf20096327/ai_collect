<p align="center">
  <img src="docs/images/logo.svg" width="112" alt="Dossier logo">
</p>

<h1 align="center">Dossier</h1>

<p align="center">Finds jobs that match your profile, tailors your CV, and fills in the applications for you.</p>

<p align="center">
  <a href="https://github.com/GuerinecheMI/Dossier/releases"><img src="https://img.shields.io/github/v/release/GuerinecheMI/Dossier?include_prereleases&amp;filter=%21companies&amp;color=black" alt="Latest release"></a>
  <a href="https://github.com/GuerinecheMI/Dossier/actions/workflows/tests.yml"><img src="https://github.com/GuerinecheMI/Dossier/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
  <a href="https://github.com/GuerinecheMI/Dossier/actions/workflows/installer.yml"><img src="https://github.com/GuerinecheMI/Dossier/actions/workflows/installer.yml/badge.svg" alt="Installer"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-black.svg" alt="License: MIT"></a>
  <br>
  <a href="#install"><img src="https://img.shields.io/badge/systems-Windows%20%7C%20Linux%20and%20macOS%20from%20source-black.svg" alt="Made for Windows first, runs on Linux and macOS from source"></a>
  <a href="#install"><img src="https://img.shields.io/badge/browsers-Chrome%20%7C%20Edge-black.svg" alt="Works with Chrome and Edge"></a>
  <img src="https://img.shields.io/badge/python-3.9%2B-black.svg" alt="Python 3.9 or newer">
</p>

Dossier runs on your own computer, as an app with a browser window of its own or as an extension in the browser you use. It searches job sites and careers pages, scores every job against your profile, prepares a letter and a resume for the ones you like, and fills in the application forms. You press submit, or let it send applications within limits you set.

There is no account and no subscription. Your profile, resumes and applications stay on your computer.

![The Jobs screen: a list of jobs with scores, and one job with the reasons for its score](docs/images/jobs.png)

## What it does

- **Finds jobs.** It searches about 20 job sites and the careers pages of companies that hire remotely. It finds those companies by itself, and you can add your own.
- **Explains every score.** Each job gets 0 to 100 points, with the reasons listed next to it. Pay is shown by the hour, and remote jobs show the working hours you share.
- **Tailors your resume.** A PDF or Word resume and a letter for each job, made only from what your profile says.
- **Fills in forms.** It opens its own browser tabs and fills in Greenhouse, Lever, Ashby and Workable forms, and many forms on other sites if you allow it. If you prefer your own browser, use the extension.
- **Scores the resume too.** It says what is weak for this job and shows each better wording before and after, for you to accept or turn down.
- **Collects the replies.** If you connect your mailbox, employers' answers are listed next to your applications. It only reads.
- **Helps with the interview.** Likely questions, what you can say from your own work, and what to ask them.
- **Reads LinkedIn along with you, if you want.** A side panel rates the jobs on your screen, keeps the good ones and drafts a message to whoever is hiring. You send it, or let Dossier send it within limits you can read about. [LinkedIn doesn't allow this](docs/companion.md#linkedins-rules), so it's off until you accept that.
- **Asks when it doesn't know.** A question it can't answer goes to you. Answer it once and it's used again.
- **Starts from what you have.** Your profile comes from your GitHub page, LinkedIn's own PDF or an old resume.
- **Works without AI.** AI is optional, and you choose which one.

Dossier works for any kind of job. The built-in job sites mostly list remote work, so for other jobs add the careers pages you care about, or save a job from any page with the extension.

The pictures show an invented person and invented companies.

## Status

Dossier is in beta. The current version is 0.4. Please read this before you rely on it.

- The automated tests cover scoring, resumes, form filling and sending, on **sample forms only**. No real application has been sent with it yet, so watch the first few closely.
- In a measurement on 28 December 2026, 81% of 300 random listings led to a form without help. On saved copies of 56 real forms, it filled in 237 of 238 name, contact and resume fields, but only about half of all required fields. The rest were mostly opinions, experience and consent, which are yours to answer.
- It's made for Windows first. It also runs on Linux and macOS from the source code, without an installer, a desktop icon or automatic start.
- The extension isn't in the Chrome Web Store. If you want to use it, you load it from this folder.

## Install

There are two ways, with the same screens and the same results. A backup from one can be restored in the other. If you use Claude, there is a third: the [Claude skill](#claude-skill).

| | Full extension | App |
|---|---|---|
| You install | One browser extension | Windows: one installer. Linux and macOS: Python and Dossier |
| Forms open | In tabs of your browser | In tabs of its own window |
| It works | While your browser is open | By itself, also with your browser closed |

### Full extension

You need Chrome or Edge 137 or newer. It's new, and hasn't been tried on the live job sites yet.

1. Unpack the ZIP named `dossier-extension` from the [releases](https://github.com/GuerinecheMI/Dossier/releases). If the latest release doesn't have one yet, make it with `python tools/build_extension.py`.
2. Open `chrome://extensions`, turn on Developer mode, press **Load unpacked** and choose the unpacked folder.
3. Dossier opens by itself and helps you make your profile.

Your data is kept inside the extension, so removing it deletes your data. Save a backup now and then. More in [docs/full-extension.md](docs/full-extension.md).

### App

On Windows 10 or 11, there is nothing else to install:

1. Download `Dossier-Setup.exe` from the [releases](https://github.com/GuerinecheMI/Dossier/releases) and run it. If the latest release doesn't have one yet, start Dossier from the source code, as below.
2. Windows may say "Windows protected your PC", because the installer isn't signed; a certificate costs money every year. Press **More info**, then **Run anyway**.
3. Dossier opens in a window of its own and helps you make your profile. It uses the Chrome or Edge you already have, apart from your own tabs and sign-ins.

It needs no administrator rights, starts with Windows unless you untick that, and is removed under **Installed apps** like any other program.

On Linux and macOS, or to work on the code, you need [Python 3.9 or newer](https://www.python.org/downloads/) and Chrome or Edge:

```
git clone https://github.com/GuerinecheMI/Dossier.git
cd Dossier
python3 dossier.py
```

That's all. To have forms filled in inside your everyday browser instead, open Settings, choose **My browser** and follow the three steps there.

To look around first with invented data, run `python tests/demo.py`.

[Using Dossier](docs/using-dossier.md) explains every screen.

### Claude skill

If you have a [Claude](https://claude.com) account, Claude can do the search with you, in a conversation. It uses Dossier's job search, scores, resumes and fact checks, and does the reading and writing itself. With a browser that Claude can use, it also fills in the forms, and sends one only after your yes.

Get the ZIP named `dossier-skill` from the [releases](https://github.com/GuerinecheMI/Dossier/releases), or make it with `python tools/build_skill.py`, and upload it to Claude as a skill. The steps, and what each Claude plan can do, are in [docs/skill.md](docs/skill.md).

## Filling in forms

![A sample form, filled in, with a bar that lists the three questions left for the person](docs/images/form.png)

- **I check and submit** is the default. The form opens in a tab, filled in, and nothing is sent until you press the site's own button.
- **Send in the background** submits by itself on supported sites, also when you have no window open. It's off until you turn it on, has a daily limit, and never sends the same posting twice.

Dossier doesn't solve CAPTCHAs, sign in for you, guess about visas or salary, tick consent boxes on its own, or touch Indeed. On LinkedIn it sends only if you turn that on.

## AI is your choice

Computers differ, so every AI is optional and all of them are off at first. Without one, Dossier still finds jobs, makes resumes and fills in forms with plain rules.

| Choice | Cost | What it needs | Where your work history goes |
|---|---|---|---|
| None | Free | Nothing | Nowhere |
| Chrome's built-in AI | Free | Chrome with 22 GB of free space and a strong enough computer | Stays on your computer |
| An open-source model inside the extension, [Qwen3.5 2B](https://huggingface.co/Qwen) | Free | A 1.3 GB download, and patience without a good graphics card | Stays on your computer |
| Ollama | Free | [Ollama](https://ollama.com) and a model | Stays on your computer |
| Your own Cloudflare relay | Free within Cloudflare's daily allowance | A Cloudflare account and a [short setup](relay/README.md) | Your Cloudflare account |
| Your own OpenAI or Anthropic key | You pay the company | An API key | That company |

Dossier doesn't make or sell an AI model. It uses the one you pick for the writing and for form fields it doesn't recognise. We compared the open-source models with Claude Opus 5.6 on the same eight letters, answers and resumes:

| Model | Points, with Claude at 100% | Answers written | Unusual form labels understood |
|---|---|---|---|
| Qwen3.5 2B, the one Dossier uses | about 27% | 1 of 4 | 17 of 24 |
| Qwen3.5 0.8B, not used | about 21% | 0 of 4 | 6 of 24 |

Claude did the scoring, so these are rough. It's a small helper for simple drafts, and a larger model should write better. How it was done is in [docs/ai.md](docs/ai.md#tested-and-not-tested).

No AI ever gets your name, email, phone or links. What it writes is checked against your profile, and invented skills, numbers and employers are turned down or pointed out. More in [docs/ai.md](docs/ai.md).

## Privacy

- The program listens only on your own computer, and other websites are refused. The full extension doesn't listen at all.
- There are no analytics, and no scripts or fonts are loaded from outside.
- What leaves your computer: requests to job sites and companies' public pages, a daily download of the [company database](docs/companies.md) from GitHub, your GitHub name if you import from GitHub, the applications you send, what the AI you chose needs, and requests to your email provider if you connect a mailbox.

The full list is in [PRIVACY.md](PRIVACY.md).

## Contributing

Contributions are welcome, and small ones count: a careers page that isn't read, a form that isn't filled in, a job site to add. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to run the tests and what to keep in mind.

| Read | About |
|---|---|
| [Architecture](docs/architecture.md) | Which file does what, and how a job moves through Dossier |
| [Companies](docs/companies.md) | How Dossier finds companies, and the database that updates itself |
| [The full extension](docs/full-extension.md) | How the program runs inside the browser |
| [Auto-apply](docs/auto-apply.md) | How the program and the extension talk to each other |
| [The app's own browser](docs/own-browser.md) | How Dossier opens and runs its own tabs |
| [Finding forms](docs/finding-forms.md) | From a listing to its form, and how that is measured |
| [AI](docs/ai.md) | The choices, the guidelines and the checks |
| [LinkedIn companion](docs/companion.md) | What it reads, what it asks the AI, and LinkedIn's rules |
| [Resumes](docs/resumes.md) | Resumes and job matching |
| [Replies](docs/replies.md) | Reading employers' answers from the person's own mailbox |
| [The Claude skill](docs/skill.md) | Using Dossier inside Claude, and how the skill is made |
| [Interface](docs/interface.md) | Screens, routes and the look |

## License

[MIT](LICENSE). Some of the form filling comes from two other open-source projects, see [NOTICES.md](NOTICES.md). The extension includes [wllama](https://github.com/ngxson/wllama), also under the MIT license, see `extension/ai/llama/LICENSE`. The full extension also includes [Pyodide](https://github.com/pyodide/pyodide), under the MPL 2.0 license. The model it can download, Qwen3.5 2B, comes from Hugging Face under its own license, Apache 2.0.
