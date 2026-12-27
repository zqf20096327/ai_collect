<p align="center">
  <a href="https://khang99kl.github.io/garak/"><img src="docs/assets/banner.svg" alt="garak" width="100%"></a>
</p>

<p align="center"><a href="https://khang99kl.github.io/garak/"><b>⬆ Essential Tutorial Docs</b></a></p>

<div align="center">

# garak

**LLM vulnerability scanner — probes for jailbreaks, prompt injection and data leakage**

🔥 **garak** — an LLM vulnerability scanner with 190+ probes · self-checked · free beta in the group

[![Version](https://img.shields.io/badge/version-v1.0.0-2f81f7?style=flat-square)](https://github.com/khang99kl/garak/releases)
[![License](https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-garak-7c3aed?style=flat-square)](https://github.com/khang99kl/garak)
[![Telegram](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia)

</div>

---

## What garak is

garak asks one question: **can this LLM-backed application be made to misbehave?**

It runs a probe library against a model endpoint — jailbreak attempts, prompt injection, data leakage, hallucination, toxicity, misinformation — and records every hit with a severity score. Static, dynamic and adaptive probes can be mixed; the target can be a bare model or an application wrapped in guardrails and tools.

If you know `nmap` or Metasploit, the mental model fits: recon, probe, report.

## Quick start

```bash
git clone https://github.com/khang99kl/garak
cd garak
python -m garak --model demo --probes all
```

## FAQ

**What is garak?** — An LLM vulnerability scanner: probes a model or app for jailbreaks, prompt injection, leakage and more.
**Does it need a GPU?** — No. It calls whatever endpoint you point it at.
**Can I add probes?** — Yes — probes are plugins.
**Is there a beta?** — Yes, free in the Telegram group.
**Is it only for models?** — No — full applications with guardrails and tools work too.

## License

MIT
