<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/cover-dark.webp">
    <img src=".github/cover.webp" alt="Intersection, a self-hosted LLM gateway: keys, limits, usage, SSO" width="838">
  </picture>
</h1>

<p align="center">
  <a href="https://coolthingsinc.github.io/intersection/quick-start">Quick start</a> ·
  <a href="https://coolthingsinc.github.io/intersection">Documentation</a> ·
  <a href="https://coolthingsinc.github.io/intersection/compare">Compared with Bifrost and LiteLLM</a> ·
  <a href="https://coolthingsinc.github.io/intersection/ru">По-русски</a>
</p>

<p align="center">
  <a href="https://github.com/CoolThingsInc/intersection/releases/latest"><img src="https://img.shields.io/github/v/release/CoolThingsInc/intersection?style=flat&labelColor=222222&color=0e6a80" alt="Latest release"></a>
  <a href="https://github.com/orgs/CoolThingsInc/packages/container/package/intersection"><img src="https://img.shields.io/badge/image-ghcr.io-0e6a80?style=flat&labelColor=222222" alt="Docker image"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/CoolThingsInc/intersection?style=flat&labelColor=222222&color=0e6a80" alt="License"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/pull_requests-welcome-0e6a80?style=flat&labelColor=222222" alt="Pull requests are welcome"></a>
</p>

People, bots and products reach every model through one address, with keys that you issue. You see who called what, for which project, and what it cost.

```sh
docker run -d --name intersection -p 127.0.0.1:8080:8080 \
  -v intersection:/data ghcr.io/coolthingsinc/intersection
docker logs intersection   # prints the link for the first sign-in
```

That is all of it: one container and one volume. Everything else is set up in the console.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/overview-dark.webp">
  <img src="docs/screens/overview.webp" alt="The overview of a made-up company: what needs attention, spend by day and by model, and the requests running now">
</picture>

## Limits that hold

In dollars or tokens, for an hour, a day, a week or a month: on a key, a person or a project. Once one is reached, new requests are refused; those already running finish and are paid for. A model without a price is refused under a money limit instead of being counted as free.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/keys-dark.webp">
  <img src="docs/screens/keys.webp" alt="The list of keys: whose each one is, what it spent this month and how much of its limit is used">
</picture>

## Errors that explain themselves

A refusal says what happened and when it works again, right in Claude Code, Codex, [omp](https://omp.sh) or OpenCode. Its link opens the request, next to the button that fixes it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/refusal-dark.webp">
  <img src="docs/screens/refusal.webp" alt="A refused request: Data labelling used 104,310 of 100,000 tokens this hour, it works again at 16:00, and a button raises the limit">
</picture>

## One line connects a computer

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screens/connect-dark.webp">
  <img align="right" width="360" src="docs/screens/connect.webp" alt="The window that connects a computer: a switch for each program, and the line to copy">
</picture>

Choose the programs, copy the line, paste it into the terminal. It shows what it is going to change and asks first, then tries every program and says which ones work. Another line undoes it.

**Your request stays yours.** When the model speaks the format of your program, requests and answers pass byte for byte, apart from the name of the model. When it needs another format, Intersection translates, so Claude Code works with GPT and Codex with Claude, and it names what had to be left out.

**Nothing is paid for twice.** A request moves on to another account or model only if the first one cannot have started to work on it.

**Everything is included.** Sign-in with Google, Entra, Okta or any OpenID Connect provider, roles, SCIM, projects, audit log, alerts, OpenTelemetry. There is no paid edition.

<br clear="both">

## Small and fast

The server is one program of 23 MB, written in [Blood](https://github.com/anomalyco/blood). It keeps everything in one SQLite file, so there is no database to run beside it. The Docker image is 15 MB, and at rest the server takes 60 MB of memory.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/memory-dark.webp">
  <img src=".github/memory.webp" alt="Memory with 1,000 answers at once: Intersection 96 MB, Bifrost 1.9 GB, 19 times more, LiteLLM with its PostgreSQL 7.4 GB, 77 times more">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/speed-dark.webp">
  <img src=".github/speed.webp" alt="Requests per second: Intersection 16,078, Bifrost 4,977, LiteLLM 149. Delay added to each of 100 requests at once: 0.1 ms, 27 ms, 430 ms. First start: 0.2 s, 6.5 s, 30 s">
</picture>

Measured by us on one server with 4 cores, with Intersection 0.6.4, Bifrost 2.10.0 and LiteLLM 1.116.0. Each had 20 keys with limits in money and tokens, and a log of requests without texts. [All numbers, the settings and what the others do better](https://coolthingsinc.github.io/intersection/compare#measured), and [the program that measured](bench), to repeat it.

## Before you rely on it

> [!WARNING]
> Intersection is new, and so is the language its server is written in. The makers of [Blood](https://github.com/anomalyco/blood) call it early pre-alpha. Its cryptography and TLS are unaudited, and they [advise against using them in production](https://github.com/anomalyco/blood#readme). Nobody from outside has audited Intersection either.

This is what we do about it:

- **TLS to providers is OpenSSL,** which also checks their certificates. The TLS of Blood is not in the program.
- **From Blood we still use** SHA-256 for fingerprints of secrets, Argon2id for passwords, AES-256-GCM for the secrets we store, such as providers' keys, a comparison in constant time, and random numbers for new secrets. SHA-256, Argon2id and AES-256-GCM are tested against official test vectors and against OpenSSL or BoringSSL.

What can still go wrong: [Security](docs/en/security.md). It runs as one server, not a cluster, and it does not filter content, cache answers or run tools. If you need that, [another gateway fits better](https://coolthingsinc.github.io/intersection/compare).

It does not answer? [Troubleshooting](docs/en/troubleshoot.md), and [going back a version or restoring a backup](docs/en/upgrade.md). Every gateway also serves the documentation of its own version under `/docs`.

## Build it yourself

On macOS 15 or newer with Apple silicon, or on Linux: arm64, or x86-64 since Intel Haswell and AMD Zen. A compiler and a few common tools come from the system, on Linux as root:

```sh
xcode-select --install                                                                # macOS
apt install clang curl git lld make perl sqlite3                                      # Debian 13, Ubuntu 24.04
dnf install clang curl git lld make perl sqlite                                       # Fedora
pacman -S --needed clang curl git lld make perl sqlite                                # Arch
apk add bash build-base clang curl gcompat git linux-headers lld perl sqlite tzdata   # Alpine
```

On Alpine also `export BLOOD_NATIVE_TARGET=$(uname -m)-unknown-linux-musl` in the shell you build in: the compiler is itself a program for glibc and has to be told about musl.

[mise](https://mise.jdx.dev) brings the rest, in the versions we use:

```sh
curl https://mise.run | sh && export PATH="$HOME/.local/bin:$PATH"
git clone https://github.com/CoolThingsInc/intersection && cd intersection
mise trust
mise run build
(cd console && mise x -- bun install && mise x -- bun run build)
out/ix dev   # a gateway with a fake provider and a ready key
```

The first build downloads about 330 MB and compiles OpenSSL, which takes a few minutes. Later ones take seconds.

## Repository layout

```
ix/        the server, in Blood
console/   the console, in React
connect/   the script that sets up a computer, for sh and PowerShell
docs/      the documentation in English and Russian, served by every gateway
internals/ how each part works inside, and why
deploy/    Docker Compose, Helm, systemd and examples for proxies
config/    presets of providers and the list of prices
bench/     the benchmark and its results
tests/     tests of the whole program from outside
ops/       what builds a release
tools/     documentation engine, prices, pictures
vendor/    the HTTP package of Blood with our fixes, and the layer over OpenSSL
```

[ARCHITECTURE.md](ARCHITECTURE.md) shows the main parts of the gateway, and [internals](internals/README.md) explains the decisions behind each of them.

## Contributing

Pull requests are welcome, small and large. [CONTRIBUTING.md](CONTRIBUTING.md) says how to start, [AGENTS.md](AGENTS.md) what to know about each folder; coding agents read it by themselves. Before you send one:

```sh
mise run check           # types, lints, tests and a release build
mise run console-check   # the console
mise run docs            # the documentation
```

## License

[Apache-2.0](LICENSE). What others made keeps its own terms here:

- `vendor/http`, a changed copy of a library of [Blood](https://github.com/anomalyco/blood): [MIT](vendor/http/LICENSE)
- `config/prices.json`, made from [models.dev](https://models.dev): [MIT](ops/licenses/models.dev.txt)
- icons in `tools/docs/engine/icons.ts`, from [Lucide](https://lucide.dev): [ISC](ops/licenses/Lucide.txt)
- the cases under `wycheproof` in `tests/vectors/crypto.json`, a part of [Project Wycheproof](https://github.com/C2SP/wycheproof), copyright Google LLC and contributors: Apache-2.0

A release contains more. `THIRD-PARTY-NOTICES.txt`, in `/app` of the image and `app` of the archive, lists all of it with its terms.

Names and logos of other companies and products belong to their owners. They are here only to say what Intersection works with.
