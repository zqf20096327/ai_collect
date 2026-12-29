<h1 align="center">
  <a href="https://autolocal.app/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/autobahn-lockup-dark.svg">
      <img src="assets/autobahn-lockup.svg" width="380" alt="Autobahn">
    </picture>
  </a>
</h1>

<h3 align="center">Autobahn makes your computer the most productive local AI workstation.</h3>

<p align="center">
  Get things done on your machine, powered by the fastest AI inference engine on Windows, macOS and Linux.<br>
  Run local LLMs and connect them to Claude Code, Codex or OpenCode.
</p>

<p align="center">
  <a href="https://github.com/tebjan/autobahn/releases/latest"><img src="https://img.shields.io/badge/Download_Autobahn-8EDBE8?style=for-the-badge&logo=github&logoColor=14110C" alt="Download Autobahn" height="40"></a>
  &nbsp;
  <a href="https://discord.gg/A2TcnRJXmQ"><img src="https://img.shields.io/badge/Join_the_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Autobahn Discord" height="40"></a>
</p>

<p align="center">
  <a href="https://autolocal.app/"><strong>Website</strong></a> &nbsp;·&nbsp;
  <a href="https://autolocal.app/guides/">Guides</a> &nbsp;·&nbsp;
  <a href="#performance">Benchmarks</a>
</p>

<p align="center">
  <!-- Windows icon: Devicon, MIT License. See assets/devicon-LICENSE.txt. -->
  <img src="https://img.shields.io/badge/Windows-4A4A4E?style=flat-square&logo=data:image%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMjggMTI4Ij48cGF0aCBmaWxsPSIjZmZmZmZmIiBkPSJNNjcuMzI4IDY3LjMzMWg2MC42NjlWMTI4SDY3LjMyOHptLTY3LjMyNSAwaDYwLjY2OVYxMjhILjAwM3pNNjcuMzI4IDBoNjAuNjY5djYwLjY2OUg2Ny4zMjh6TS4wMDMgMGg2MC42Njl2NjAuNjY5SC4wMDN6Ii8+PC9zdmc+" alt="Windows">
  <img src="https://img.shields.io/badge/macOS-4A4A4E?style=flat-square&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Linux-4A4A4E?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <a href="https://github.com/tebjan/autobahn/stargazers"><img src="https://img.shields.io/github/stars/tebjan/autobahn?style=flat-square&color=4A4A4E&labelColor=4A4A4E" alt="GitHub stars"></a>
  <a href="https://github.com/tebjan/autobahn/releases"><img src="https://img.shields.io/github/v/release/tebjan/autobahn?style=flat-square&color=8EDBE8&labelColor=4A4A4E&label=Release" alt="Latest release"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/showcase-2x/workflows-dark.png">
  <img src="docs/assets/showcase-2x/workflows-light.png" width="100%" alt="A workflow in Autobahn: every week it reviews the project notes and drafts the weekly brief.">
</picture>

## Download Autobahn

Download from the [Releases page](https://github.com/tebjan/autobahn/releases).

| Platform | Download | Notes |
| --- | --- | --- |
| Windows (x64) | [Latest `.exe`](https://github.com/tebjan/autobahn/releases/latest) | Alpha |
| Linux (x64) | [Latest `.AppImage` / `.deb`](https://github.com/tebjan/autobahn/releases/latest) | Alpha |
| macOS | [Releases page](https://github.com/tebjan/autobahn/releases/latest) | Alpha |

New here? Read [What is Autobahn?](https://autolocal.app/guides/what-is-autobahn/) to see how the app works and what it does for you.

## Easy, helpful and productive

A complete workstation and local AI provider, tuned for your hardware and ready in minutes. You can [attach documents](https://autolocal.app/docs/chats-and-tasks/), schedule a [weekly review](https://autolocal.app/docs/workflows/) or [connect your phone](https://autolocal.app/docs/getting-started/) to the same model.

## No limits

<img src="assets/autobahn-no-speed-limit-sign.svg" alt="Autobahn sign: end of all speed limits" height="64">

After installation, Autobahn scans your machine, picks the best models it can run and downloads everything optimized for your hardware. And the best thing: it gets faster every week.

## Connect a coding agent

Start a model in Autobahn. Paste this prompt into [Claude Code, Codex or OpenCode](https://autolocal.app/guides/install-with-ai-agent/) to connect it to your local model.

```text
Run "autobahn clients list"
to find your client name.
Run "autobahn clients connect"
with that name.
```

Autobahn saves your previous settings. To restore them, run `autobahn clients disconnect` with the same name.

## Performance

Best measured on an RTX 5090 Laptop GPU (24 GB, 175 W). Prefill is how fast the model reads your prompt, and decode is how fast it writes the answer, both in tokens per second.

| Model | Decode | Prefill |
| :--- | ---: | ---: |
| [Qwen4-35B-A3B](https://autolocal.app/benchmarks/qwen4-35b-a3b-rtx-5090-laptop/) | 822 | 15,590 |
| [Qwen3.8 27B](https://autolocal.app/benchmarks/qwen3-8-27b-rtx-5090-laptop/) | 576 | 6,054 |
| [Mistral 5 Nano Preview](https://autolocal.app/benchmarks/mistral-5-nano-preview-rtx-5090-laptop/) | 237 | 6,714 |
| [Muse Glimmer 1.5 30B](https://autolocal.app/benchmarks/muse-glimmer-1-5-30b-rtx-5090-laptop/) | 514 | 6,248 |

[All benchmarks](https://autolocal.app/benchmarks/) · [How we measure](https://autolocal.app/benchmarks/method/)

### Benchmark your computer

Open **Devices**, select this computer and choose an installed model under **Benchmark**. Select **Start**, then **View** to read the report.

Your result stays on your computer unless you choose **Send**. We publish [reviewed summaries](https://autolocal.app/benchmarks/start/) and keep individual reports private.

## Continuous optimization

Autobahn started with a week of tuning GPU kernels on a laptop. By the end of that week, eight coding agents were running on it in parallel, generating over 700 tokens per second in total.

We’ve been programming GPUs for over two decades and tune every kernel by hand. Our optimization agents work on the engine around the clock. They write new GPU kernels from our research and an optimization concept no one else has. Each new release improves speed, memory and accuracy.

## Alpha testing

Download from the [Releases page](https://github.com/tebjan/autobahn/releases). Report issues on [Discord](https://discord.gg/A2TcnRJXmQ) with your operating system, Autobahn version and the steps that lead to the problem. [Star](https://startrack.vercel.app/star/tebjan/autobahn) and [watch](https://github.com/tebjan/autobahn/subscription) this repository for updates.
