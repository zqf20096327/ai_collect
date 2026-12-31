<div align="center">
  <img src="./assets/hero.svg" alt="Alexander Davin Kristanto (@lw-xiong) — Polyglot Software & AI Infrastructure Engineer" width="100%" />
</div>

<br />

<p align="center">
  <strong>Polyglot software &amp; AI infrastructure engineer.</strong><br />
  Shipping <strong>Silica</strong> (native Obsidian alternative in Rust, 36★), maintaining <strong>9router-go</strong>,<br />
  and building <strong>pycalc-pro</strong> &amp; <strong>TingDongLe</strong> — fast, zero-dependency tools in <strong>Go, Rust, Python, C++, TypeScript, Kotlin</strong>.
</p>

<p align="center">
  <a href="https://github.com/lw-xiong"><img src="https://img.shields.io/badge/GitHub-lw--xiong-0d1117?style=flat-square&logo=github&logoColor=e6edf3" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/alexander-davin-kristanto/"><img src="https://img.shields.io/badge/LinkedIn-lw--xiong-0d1117?style=flat-square&logo=linkedin&logoColor=58a6ff" alt="LinkedIn" /></a>
  <a href="https://x.com/lwxdev"><img src="https://img.shields.io/badge/X-lwxdev-0d1117?style=flat-square&logo=x&logoColor=e6edf3" alt="X" /></a>
  <a href="https://www.reddit.com/user/lwx_dev/"><img src="https://img.shields.io/badge/Reddit-u%2Flwx__dev-0d1117?style=flat-square&logo=reddit&logoColor=e06c4f" alt="Reddit" /></a>
</p>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/neofetch-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/neofetch-light.svg" />
    <img alt="lw-xiong neofetch profile card" src="./assets/neofetch-dark.svg" width="100%" />
  </picture>
</div>

<br />

## Selected Work

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/projects-bento-v4-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/projects-bento-v4-light.svg" />
    <img alt="Selected projects bento showcase" src="./assets/projects-bento-v4-dark.svg" width="100%" />
  </picture>
</div>

<br />

## Open-Source & Production Engineering

- **[`9router-go`](https://github.com/luqman-v1/9router-go) — Core maintainer** *(Go, TypeScript, Postgres/SQLite)*

  <details>
  <summary>Selected contributions — click to expand</summary>

  - Built the **eval runner with golden-set suites** (`#2682`), complete with additive DB declarations and dashboard API routes.
  - Shipped **console log rotation, retention, tail & export** (`#2416`), unconditional **Bearer credential masking** (`#2417`), and opt-in **PII sanitization** (`#2418`).
  - Optimized prompt-cache hashing (`5 allocs → 2`, `-40%`), added per-model thinking overrides (`#2879`), and fixed dashboard security routing (`f3a986a`).

  </details>

  Core maintainer of the companion repos [`9router-go/android`](https://github.com/9router-go/android) *(Kotlin)* and [`9router-go/openwrt`](https://github.com/9router-go/openwrt) *(OpenWrt shell)*.
- **[`superradcompany/microsandbox`](https://github.com/superradcompany/microsandbox) — Contributor** *(Rust, Go, Node native bindings)*
  - 5 PRs: treat missing `pidfd_open` as absent runtime exit (`#2243`), validate per-exec and per-attach env pairs (`#2244`), reject ICMP net rules carrying a port filter (`#2246`), resolve digest-pinned images from the local cache (`#2248`), and block `SIGPIPE` on the FFI runtime's worker threads (`#2249`).
- **[`Thysrael/Horizon`](https://github.com/Thysrael/Horizon) — Contributor** *(Python)*
  - 4 PRs hardening the Reddit and Twitter scrapers: retry the HTML listing after `Retry-After`, fall back on a non-JSON listing body, keep the Apify token out of polling error logs, and read uppercase proxy variables in Playwright mode.
- **[`apache/magpie`](https://github.com/apache/magpie) — Contributor** *(Python)*
  - 2 PRs: treat a cut-off review-thread page as unknown, not clean (`#3679`); link the tool and package inventories in `CONTRIBUTING.md` (`#3640`).

<br />

## Currently

- Shipping proxy gateway reliability, observability, and eval tooling on **`9router-go`**.
- Expanding **`Silica`** (desktop + Android companion) and **`blood-anything`** multi-language backends.
- **Open to:** collaborating on desktop tooling

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
    <img alt="terminal footer" src="./assets/footer-dark.svg" width="100%" />
  </picture>
</div>