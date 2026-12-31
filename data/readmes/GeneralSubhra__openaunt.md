<h1 align="center"><img src="docs/assets/openaunt-wordmark.png" alt="OpenAunt" width="360"></h1>

<p align="center"><em>Your coding aunt reviews your code and judges everything.</em></p>

<p align="center">
  <strong>Open-source AI code review and security scanning that runs on your own machine.</strong><br>
  Bugs, leaked secrets, vulnerable dependencies, risky code and SBOMs, in one tool.
</p>

<p align="center">
  <a href="https://github.com/GeneralSubhra/openaunt/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/GeneralSubhra/openaunt/actions/workflows/tests.yml/badge.svg?branch=main"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-0b6b5d"></a>
  <img alt="Python 3.11 or newer" src="https://img.shields.io/badge/python-3.11%2B-0b6b5d">
  <a href="CONTRIBUTING.md"><img alt="Contributions welcome" src="https://img.shields.io/badge/contributions-welcome-0b6b5d"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-it-checks">What it checks</a> ·
  <a href="#as-a-github-action">GitHub Action</a> ·
  <a href="#what-leaves-your-machine">Privacy</a> ·
  <a href="#limits">Limits</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

![The Overview page of the OpenAunt dashboard: the open findings, vulnerable packages, failed quality gate and most urgent problems of a demo project](docs/images/overview.png)

## Why OpenAunt

- **Useful without an API key.** Secrets, static analysis, vulnerable dependencies, supply-chain risks, container images, licences, infrastructure files, cryptography, antipatterns, complexity, duplicates, dead code and missing documentation are checked by built-in scanners. No account is needed.
- **AI review when you want it.** A model reviews your changes, a pull request or the whole repository with your own key, and checks each finding a second time before you see it. It is Claude unless you [choose another provider](#choosing-the-ai-model), which can be Ollama on your own computer.
- **Runs on your computer.** The built-in scanners read your code locally, and there is no telemetry. Only the AI features send code, to the provider of the model. Known vulnerabilities can be looked up in a database on your computer. [What leaves your machine](#what-leaves-your-machine) has the details.
- **One place for all findings.** A ranked hotlist, quality gates, reports, and SBOM and CBOM export across your repositories.
- **It does not change your code.** Suggested fixes are shown as a diff. And it says what it [cannot do](#limits).

Try it in a minute, in any git repository and without a key:

```sh
pipx install git+https://github.com/GeneralSubhra/openaunt
openaunt --full --secrets-only   # look for secrets in the whole repository
openaunt scan                    # run the built-in security checks offline
openaunt ui                      # start the dashboard, then scan everything else
```

If it finds something useful, a star helps other people find the project.

<details>
<summary>A scan report</summary>

![The report of a full scan: the quality gates that failed, the totals, and a card for each kind of finding](docs/images/scan.png)

Both pictures show a small made-up project with planted problems.

</details>

## Install

Requires Python 3.11 or newer and git.

```sh
pipx install git+https://github.com/GeneralSubhra/openaunt
```

Or, in a clone of this repository, `python -m pip install .`

This puts `openaunt` on your PATH. `python -m openaunt` does the same. Pip installs `anthropic` and `PyYAML` along with their dependencies. The YAML reader runs in a separate process with time and structural limits.

The tool is written in Python. The earlier Node implementation in `src/` is being retired.

The parts that use the model need a sign-in to the Claude API, or the key of [another provider](#choosing-the-ai-model):

```sh
ant auth login   # or set ANTHROPIC_API_KEY, ant CLI: https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart
```

## Quick start

There are three ways to use it. There is also a job for [GitLab CI](#gitlab-ci) and an [extension for Visual Studio Code](#the-editor-extension), neither of which has run in the real product yet.

### On the command line

In a git repository:

```sh
openaunt --secrets-only                      # look for secrets in your uncommitted changes, without a key
openaunt                                     # review your uncommitted changes with the model
```

The other commands and options are under [The command line](#the-command-line).

### As a GitHub Action

Add your Anthropic API key to the repository as a secret named `ANTHROPIC_API_KEY`, then add this workflow, for example as `.github/workflows/openaunt.yml`. Replace each `<commit SHA>`: a tag or a branch can be moved to other code later, a commit cannot.

```yaml
name: OpenAunt
on:
  pull_request:
    types: [opened, synchronize, reopened]
permissions:
  contents: read
  pull-requests: write
concurrency:
  group: openaunt-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  review:
    runs-on: ubuntu-24.04
    steps:
      # The SHA: git ls-remote https://github.com/actions/checkout v4 'v4^{}' (the last line, if there are two)
      - uses: actions/checkout@<commit SHA>
        with:
          ref: ${{ github.event.pull_request.head.sha }}
          fetch-depth: 0
          persist-credentials: false
      # The SHA: git ls-remote https://github.com/GeneralSubhra/openaunt main
      - uses: GeneralSubhra/openaunt@<commit SHA>
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

The tag `v1` is the earlier Node implementation. In the commit you choose, `action.yml` must run `python3`. The inputs and how it behaves are under [The GitHub Action](#the-github-action).

### As a local dashboard

```sh
openaunt ui                   # port 4319; another one with --port <n>, any free one with --port 0
```

This starts a server on your computer and prints an address like `http://127.0.0.1:4319/#token=...`. Open it in a browser. The part after `#` is the key to the dashboard and is new on every start, so do not share it. Add a folder under Repositories, open it and choose "Start new scan".

Signing in to GitHub is optional. It lists your GitHub repositories, so that you can scan them and review their pull requests. The dashboard only reads from GitHub. "Continue with local folders only" goes on without it.

The data is stored in `%APPDATA%\openaunt` on Windows and in `$XDG_CONFIG_HOME/openaunt` or `~/.config/openaunt` elsewhere. Set `OPENAUNT_HOME` to use another directory. The pages are described under [The dashboard](#the-dashboard).

## What it checks

- **AI review** (command line, Action, dashboard). The model reads changes or whole files, looks for bugs and for security, performance and quality problems, and checks each finding a second time. It is a model's reading of the code within the [limits](#limits) on files and size: it can miss things and be wrong.
- **Secrets** (command line, Action, dashboard). Finds nineteen kinds of keys and tokens by their form, without the model. It also flags high-entropy values assigned to credential names. Add `--history N` to `openaunt scan` to check recent commits. See [Secrets](#secrets).
- **Static analysis** (dashboard and `openaunt scan`). 35 rules for risky code in Python, JavaScript and TypeScript, such as commands and SQL built from variables, unsafe deserialisation and certificate checks that are turned off. In Python, data from outside is also followed through functions and files to the dangerous call, which adds path traversal, server-side request forgery, open redirects and unescaped HTML. Many findings are debatable, and each says what [evidence](#evidence-of-static-analysis) there is.
- **Infrastructure files** (dashboard and `openaunt scan`). Checks Dockerfiles, Compose files, Kubernetes manifests, Terraform files and GitHub Actions workflows. It flags privileged containers, ports open to the internet and untrusted event text inserted directly into shell commands or `actions/github-script` JavaScript. It reads the files only. It does not connect to a cloud account or a cluster.
- **Dependencies and licences** (dashboard and `openaunt scan`). Inventories exact package versions in [supported formats](#dependency-coverage). With a look-up, at OSV.dev or in a [database on your computer](#scanning-without-a-network), it checks them for known vulnerabilities and malicious releases. It identifies copyleft or unknown licences where the files provide licence metadata. In the dashboard, "Resolve unpinned Python requirements", off by default, also follows requirements without an exact version and retrieves licences from PyPI.
- **Supply chain** (dashboard and `openaunt scan`). Reads manifests, lock files, `.npmrc` and pip settings, without running anything. It flags installation scripts that run downloads or encoded code, send credentials or write outside the project; locked packages with no checksum, only SHA-1, a plain http address, or the address of another package or version; and dependencies from unpinned Git repositories, direct addresses, unexpected hosts or mixed package indexes. A lock entry is accepted only if its address clearly names the package, or if a manifest asks for that repository, address or folder. If a private registry has addresses of its own form, the scan says how many it could not check. Signatures and provenance, such as Sigstore and SLSA, are not verified, nor are the hashes and addresses in `uv.lock`, `poetry.lock`, `Pipfile.lock`, `pdm.lock` and `bun.lock`, or the checksums and source repositories in `composer.lock`; the scan lists such files as skipped. The script rules look for patterns, so a hidden attack can get past them: `cd scripts && node x.js`, downloads inside `node -e "…"` and `npx` with an address are not recognised.
- **Container images** (command line, `openaunt image`). Lists the packages in a saved image and looks up their vulnerabilities, see [Container images](#container-images).
- **Cryptography** (dashboard and `openaunt scan`). An inventory of the algorithms, protocols, certificates and keys in Python, JavaScript and TypeScript code and in key files, rated by what to fix now and what to migrate later because of quantum computers. It knows common libraries only.
- **SBOM and CBOM** (dashboard and `openaunt scan`). Exports the packages of a repository as CycloneDX 1.5 and its cryptography as CycloneDX 1.6. They hold what the scanners for dependencies and cryptography found, no more. The SBOM can carry your [decisions about vulnerabilities](#reports-and-decisions).
- **Antipatterns** (dashboard). 53 fixed rules for bad practices, 22 for Python and 31 for JavaScript and TypeScript, such as a bare `except`, a mutable default argument, an empty `catch` block or a conditional expression inside another. They are about quality, not security, and some name a place to look at and not a defect, such as `await` in a loop. Test files and `migrations/` folders are left out. An `openaunt: ignore` comment that names rule ids silences only those rules, an unknown id silences nothing and is listed among the skipped items, and `console.log` is reported only in browser code.
- **Complexity, duplicates, dead code, documentation** (dashboard). In Python, JavaScript and TypeScript: functions with a cognitive complexity over 15, and separately the others of more than 150 lines; unused imports, variables and private functions, and code that is never reached; and missing documentation, that is on Python functions, methods and classes of 8 lines or more, private and nested ones included, and on named JavaScript functions of 12 lines or more and exported classes. In these, HTML, YAML, CSS and some other languages: repeated blocks of 10 lines or more, with their lines counted once for each block and over all copies. All four leave out test files. Dead code can be a false match where names are used dynamically.
- **Coverage and quality gates** (dashboard). Reads the coverage report of your test tool, and passes or fails each full scan by conditions that you set. It does not run your tests, and a failed gate blocks nothing outside the dashboard.
- **AI security audit** (dashboard, "Pentest"). The model maps where input enters the application, traces attack paths from there and tries to refute each candidate. It only reads source code: nothing is run or attacked. It stops at a limit that you set, from 40 to 150 requests and 100 by default. An audit that did not get to everything is marked as partial. It can miss things and be wrong.
- **Passive web checks** (dashboard, "DAST"). At most six plain requests to a site whose ownership you have verified. They check TLS, headers, cookies, the front page and `security.txt`. They do not crawl or sign in, and never test whether a weakness can be exploited.
- **Domain discovery** (command line, `openaunt recon`; dashboard, "DAST"). Lists the public hosts of a domain, its DNS records, email authentication, providers and technologies, with the passive web check for up to 15 hosts. The dashboard requires a DNS record at the domain, see [DAST](#dast). The command requires only `--authorized`, your statement that you own the domain or may assess it, which is not verified.
- **Assessment reports** (dashboard). Combine the newest audits, scans and web checks, and a discovery if you choose one, in one report, with CWE and OWASP categories, a grade and the history of each finding. They say what the grade rests on and what was not examined. See [Assessment reports](#assessment-reports). The table for SOC 2 and ISO/IEC 27001 is indicative: it is made from the classes of the findings, tests no control and is not an audit opinion.
- **AI triage** (dashboard). The model labels the findings of static analysis, infrastructure files and dead code in the newest scan as real, a likely false positive or uncertain, and gives a reason. The label is only advice, see [AI triage](#ai-triage).
- **Suggested fixes** (command line, `openaunt fix`). The model explains findings and suggests a fix and a test as a diff, see [Suggested fixes](#suggested-fixes).

### Security scans from the command line

`openaunt scan [path]` checks tracked files in the working tree, including uncommitted edits. It runs the secrets, static analysis, infrastructure, dependency, licence, supply-chain and cryptography scanners without a model or API key. It stays offline by default. **Known vulnerabilities and malicious packages are found only with `--lookup` or `--local`.** The first sends public package names and versions to OSV.dev, the second sends nothing and needs a [downloaded database](#scanning-without-a-network). An offline inventory does not establish that a package is safe.

```sh
openaunt scan --history 20 --fail-on major
openaunt scan --lookup --fail-on major
openaunt scan --local
openaunt scan --json > scan.json
openaunt scan --sarif > findings.sarif
openaunt scan --sbom > software.cdx.json
openaunt scan --cbom > cryptography.cdx.json
```

All formats run the same checks and apply the same [exit codes](#exit-codes). The default threshold is `critical`. Use `major` or `minor` to include lower severities. Findings in tests count too. Progress goes to stderr. Use `--json` for skipped files, scanner errors, inventory and findings together.

If known test data trips the threshold, `--ignore-fixtures` keeps suspected secret fixtures in the report but excludes them from the exit decision. Check the `fixture` reasons in JSON before enabling this option. Classification is heuristic and can mistake real credentials for examples.

**Only new findings.** Keep a scan, and compare later ones with it:

```sh
openaunt scan --json > ../baseline.json
openaunt scan --baseline ../baseline.json --fail-on major
```

The exit code then counts only findings that the baseline does not have. One whose code changed is new. If a kind cannot be compared, for example because it was off or failed in the baseline, its findings count as well, and a notice says so. In CI, make the baseline from the target branch and never take it from the merge request.

"Existing" means that the text of the finding is unchanged, not that the code around it is. The text is the whole statement in Python, the whole file for a script that an installation runs, and otherwise the line with its continuations. A value that is set on another line and reaches an unchanged one is not seen. A finding without a digest in one of the scans, as in a baseline from an earlier version, is not compared, counts as well, and a notice says so. A baseline can hold slow hashes of lines with a password, so keep it as private as the repository.

### Reports and decisions

`--html report.html` also writes one page without scripts, which a browser can print to PDF. `--gitlab <folder>` writes the reports for [GitLab](#gitlab-ci) to a new folder.

`--vex` prints the software inventory with a state for each known vulnerability, and `--openvex` only these states, as OpenVEX. Both need `--lookup` or `--local`. The decisions come from `.openaunt-vex.json` at the root of the repository, which Git has to track:

```json
{"statements": [{"id": "CVE-2021-23337", "package": "lodash", "status": "not_affected",
  "justification": "code_not_reachable", "note": "template() is never called"}]}
```

The status is `in_triage`, `exploitable`, `not_affected`, `false_positive` or `resolved`. Without a decision it is `in_triage`. A decision never removes a finding from a scan.

### Scanning without a network

```sh
openaunt advisories update                      # for the lock files of this repository, or all six ecosystems
openaunt advisories update --ecosystem npm --ecosystem PyPI
openaunt advisories status
openaunt scan --local
```

`advisories update` downloads the public advisories for npm, PyPI, crates.io, Go, Maven and Packagist, the CISA list of known exploited vulnerabilities (KEV) and the EPSS probabilities of exploitation. Later updates normally fetch only what changed. [What leaves your machine](#what-leaves-your-machine) has the hosts and sizes. The data is in `advisories.sqlite` in the data directory of the dashboard, about 150 MB for all six.

`scan --local` sends nothing, so it also checks packages whose registry is uncertain. If the database has nothing for an ecosystem that you use, that is an error with exit code 2. It warns when the data is 7 days old. A version that cannot be compared with an advisory is listed as "could not be judged", not as safe.

With this data, every look-up of vulnerabilities also adds `exploit` to the findings in JSON: whether KEV has it, since when, whether ransomware uses it, and its EPSS score. Without the field, nothing is known.

### Evidence of static analysis

| Dashboard | JSON | Meaning |
| --- | --- | --- |
| Input traced | `high` | Data from a request was followed to the call, and no check on the way was recognised. The steps are listed. |
| Pattern or partly traced | `medium` | Only the pattern matched, the data comes from the command line or the environment, or a check on the way could not be judged. |
| Likely safe | `low` | Every value that gets there is constant or was made safe. It is rated minor, and not hidden. |

**"Input traced" is a reason to look and not a verdict.** On 11 real open-source applications that were not used for tuning, 3 of 8 such findings were right, so do not block a merge on one alone. Checks in your own helper functions can be missed, and so can flows through callbacks, stored files or a database. HTML templates are not analysed, so most cross-site scripting is missed. In JavaScript and TypeScript no data is followed, and every finding is `medium`.

### Container images

```sh
docker save -o app.tar app:latest
openaunt image app.tar                          # list the packages
openaunt advisories update --ecosystem Debian   # or Ubuntu, Alpine; PyPI and npm for those packages
openaunt image app.tar --local                  # check them, send nothing
openaunt image app.tar --lookup --fail-on major
```

`openaunt image` reads the output of `docker save`, or an OCI layout as a tar, also compressed with gzip. It needs no Docker, pulls nothing and runs nothing. It lists the packages of Debian, Ubuntu and Alpine, and Python and npm packages, with the layer that brought each one. `--json`, `--sarif` and `--sbom` print a document, and `--platform linux/arm64` chooses one of several images in a file. Images that were not chosen are named in a notice.

`--lookup` sends the names and versions of the distribution's packages to OSV.dev. Those of Python and npm packages can be private, so they are sent only with `--lookup-unverified`. `--local` checks all of them and sends nothing.

A finding says what the distribution says: fixed, not fixed yet, unimportant, no longer supported, or fixed only in Ubuntu Pro. For Alpine and for Debian 11 and older, only problems that have a fix are known. OSV.dev does not say when a distribution has decided to ignore a problem, so that shows as not fixed yet.

Each layer is checked against the digest in the image. If a part is damaged, missing or over a limit, or can be read in more than one way, that is an error with exit code 2, and the SARIF and SBOM documents say that they are incomplete.

What is not checked:

- RPM packages are not read, and an image that has them always ends with exit code 2. So does a distribution or release without advisories, such as Debian sid or Alpine edge, when you look up vulnerabilities.
- The headers of the Linux kernel are listed but not checked, because a container runs on the kernel of its host.
- Python and npm packages that belong to a package of the distribution are not listed on their own.
- Python packages with only an `egg-info` folder, and programs without package data, such as Go binaries and JAR files, are not found.
- Layers compressed with zstd need Python 3.14. With an older version they are an error.

### Dependency coverage

| Ecosystem | Files | Coverage |
| --- | --- | --- |
| npm | `package-lock.json`, `npm-shrinkwrap.json` | Versions 1-3, dependency paths and recorded licences |
| npm | `yarn.lock` | Classic v1 and modern Yarn npm resolutions. Workspace and unsupported modern protocols are skipped. |
| npm | `pnpm-lock.yaml` | Versions 6 and 9, package entries only |
| Python | `poetry.lock`, `uv.lock`, `Pipfile.lock`, `requirements*.txt`, `requirements/*.txt` | Exact versions by default |
| Rust | `Cargo.lock` | Registry and Git entries. Workspace and path packages without sources are omitted. |
| Go | `go.mod` | Declared direct and indirect requirements. Replaced modules are skipped. These versions may differ from the final build. |
| Java / JVM | `gradle.lockfile` | Locked Maven coordinates |
| PHP | `composer.lock` | Release versions, development status and recorded licences |

**No lock file.** A manifest with dependencies but without a lock file from this table is not checked, and the scan says so: `package.json`, `pyproject.toml`, `setup.py`, `setup.cfg`, `Pipfile`, `pom.xml`, `build.gradle`, `Gemfile`, `composer.json`, `Cargo.toml` and `*.csproj`.

**Registry privacy.** A normal lookup skips packages whose origin the new readers cannot establish. These include Go and Gradle declarations, modern Yarn npm resolutions, pnpm entries with only integrity metadata and Composer archives on supported hosts. Inspect the `registryUnverified` field in offline JSON first. If the names and versions are safe to share, `openaunt scan --lookup --lookup-unverified` includes them in OSV.dev requests. Private names could be disclosed and unrelated public packages could match. Explicit local paths and private registry URLs remain excluded. The dashboard does not enable this option for OSV.dev.

The older `python -m openaunt.scanners <path>` command still supports individual scanners. By default it sends the names and versions of packages to OSV.dev. Use `--offline` to turn that off.

A line with `openaunt:ignore` is left out of the findings of static analysis, infrastructure files, supply chain, cryptography, dead code and documentation, and a repeated block if its first line has it. JSON files have no comments to put it in. For antipatterns the marker has to be in a comment, on the line itself or alone on the line before, and rule ids after it, such as `openaunt:ignore OC-AP-PY-001`, limit it to these rules. The scan says how many findings were left out this way in each file.

## What leaves your machine

Nothing, until you use one of these:

- **AI features**, to the provider of the model, which is the Claude API unless you [chose another one](#choosing-the-ai-model). A review sends the diff, or in a full review the content of the reviewed files, the rules and learnings files, and the contents of allowed files the model chooses to read. An audit sends the repository files that the model reads. Triage sends the rule, title, severity, file and line of the findings, and up to 30 lines of code before and after each one. `openaunt fix` sends the chosen findings and the tracked files that the model reads. Conversation state is not kept on the server between turns.
- **Ollama**, at its default address, runs the model on this computer, so the code stays here. **Models whose name ends in `cloud` are different: Ollama sends the code to ollama.com.**
- **The dependency check**, to OSV.dev: eligible package names and versions as described under [dependency coverage](#dependency-coverage). On the command line that is `openaunt scan --lookup`, and the older `python -m openaunt.scanners` without `--offline`. In the dashboard each repository has three choices: "Do not look them up", "At OSV.dev", which is the default, and "In the database on this computer". The last one and `scan --local` send nothing.
- **The check of an image**, to OSV.dev, only with `openaunt image --lookup`: the names and versions of the distribution's packages. Those of Python and npm packages, which can be private, go there only with `--lookup-unverified` as well.
- **The local advisory database**, only when you run `openaunt advisories update` or choose "Update the database" on the Settings page. It downloads public files from `osv-vulnerabilities.storage.googleapis.com` (OSV.dev), `www.cisa.gov` and `epss.empiricalsecurity.com`. No package names are sent. The hosts can see your network address and which ecosystems you ask for. At the end of 2026 the first download was 226 MB for npm, 39 MB for PyPI, 4 to 13 MB for each of crates.io, Go, Maven and Packagist, and 5 MB for KEV and EPSS, which are fetched whole every time. For images, Alpine is 11 MB, Debian 96 MB and Ubuntu over 1 GB.
- **Resolving Python requirements**, to pypi.org, the public Python package index: the names and versions of the Python packages of the project and of all that these need in turn, one request per name and at most one per version. It is the switch "Resolve unpinned Python requirements" in the dashboard, off by default. Nothing is sent when a requirements file, a pip or uv configuration file, `pyproject.toml` or a lock file in the repository names another package index. An index that is set only elsewhere, such as in a Dockerfile, a CI configuration, `setup.cfg` or your own pip settings, is not seen. **Do not switch it on for a project that gets private packages that way: their names would go to the public index.**
- **GitHub**, from the dashboard when you sign in or open a GitHub repository, and from the Action, which posts its comments there. Your browser sends GitHub the text of a [pre-filled issue](#full-scan) when you continue to its page.
- **Web checks**, to the site you check. **Verifying its ownership** asks Cloudflare's DNS-over-HTTPS service for the host name and the domains above it, and the site for one file.
- **Domain discovery**, in the dashboard and with `openaunt recon`, to two public services: crt.sh gets the domain, and Cloudflare's DNS-over-HTTPS service gets the domain, the host names found and a few standard names under the domain, such as `www` and those of mail records. Up to 15 hosts of the domain get the requests of the web check.

pip downloads packages from your package index when you install OpenAunt, and the Action and the GitLab job do so on every run. There is no telemetry.

About secrets and private files:

- Secrets of the kinds that the scan knows are redacted in the results that OpenAunt prints, posts or stores.
- **OpenAunt masks recognised secrets before sending repository text to the model.** This covers review prompts, guidance, audit, triage and fix messages, and repository tool output. It also masks common inline password assignments, URL credentials and bearer tokens. The allow-secret marker suppresses a local finding only. Redaction is best effort. Unrecognised formats, encoded values, split strings and fragments without a key header can still reach the provider. Exclude sensitive files and run `--secrets-only` first for a local check.
- "Open print view" opens a report at an address with a random key. It works for 10 minutes for whoever has the address, on your computer.
- The GitHub token of the dashboard stays in the memory of the server. It is sent to GitHub only, and is never written to disk or given to the browser page.
- Gitignored files are never read. A file that is committed to git is not treated as ignored, even if it matches `.gitignore`.

The default model is `claude-sonnet-5-6`. `--model` changes it on the command line, and the Profile page in the dashboard. If a Claude model declines a request for safety reasons, the Claude API can answer it with a fallback model, except for Claude Haiku.

## Configuration

In a repository: the [rules and learnings](#rules-and-learnings) in `.openaunt/rules.md` and `.openaunt/learnings.md`. `.openaunt-vex.json` has your [decisions about vulnerabilities](#reports-and-decisions). The command line has no other configuration file: everything else is an option, such as `--exclude`, or one of the variables below.

In the dashboard, for each repository: files to exclude, security findings only, whether a full scan includes the AI review and the resolving of unpinned Python requirements, where it looks up vulnerabilities, the coverage target and the quality gates. The command line does not use these.

Environment variables:

| Variable | Meaning |
| --- | --- |
| `ANTHROPIC_API_KEY` | the key for the Claude API; not needed after `ant auth login` |
| `OPENAUNT_PROVIDER`, `OPENAUNT_MODEL`, `OPENAUNT_BASE_URL` | the provider, the model and the address for the command line, see [Choosing the AI model](#choosing-the-ai-model) |
| `OPENAI_API_KEY`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `AZURE_OPENAI_API_KEY`, `OLLAMA_API_KEY`, `LITELLM_API_KEY`, `SARVAM_API_KEY`, `OPENAUNT_API_KEY` | the key of another provider, only when you choose it |
| `ANTHROPIC_LOG` | the log level of the `anthropic` package; `debug` is lowered to `info`, because request bodies hold your code |
| `OPENAUNT_HOME` | the data directory of the dashboard and of the advisory database, instead of the one under `APPDATA` or `XDG_CONFIG_HOME` |
| `GH_TOKEN`, `GITHUB_TOKEN` | a GitHub token that the dashboard uses if you choose it on the sign-in page; with `--github`, `GITHUB_TOKEN` posts the comments |
| `OPENAUNT_GITHUB_CLIENT_ID` | the client ID of another OAuth app, with Device Flow enabled |
| `OPENAUNT_GITHUB_CLIENT_SECRET` | the client secret of that app; turns on the sign-in by redirect |
| `OPENAUNT_GITHUB_WEB_URL` | the address of GitHub Enterprise Server instead of `https://github.com` |
| `OPENAUNT_GITHUB_API_URL` | its API, such as `https://ghe.example.com/api/v3`, instead of `https://api.github.com` |
| `GITHUB_EVENT_PATH`, `GITHUB_REPOSITORY`, `GITHUB_API_URL` | set by GitHub Actions, read with `--github` only |

The `anthropic` package reads more variables that start with `ANTHROPIC_`, such as `ANTHROPIC_BASE_URL`. OpenAunt does not read a `.env` file.

## Choosing the AI model

The AI review, the audit, the triage and the suggested fixes use Claude unless you choose another provider: on the Profile page of the dashboard, for all repositories, or with options on the command line. The two do not share the choice.

**OpenAunt was built and checked with Claude models only. Nothing here was run against the real API of any other provider**: that part is written from their documentation and tested with local stand-ins. Other models also differ in how well they follow instructions and use tools, so expect more missed problems and more wrong findings from some. OpenAunt does not know what a model costs. Look up the prices at the provider.

| Provider | `--provider` | Key | You also give |
| --- | --- | --- | --- |
| Claude (Anthropic), the default | `anthropic` | `ANTHROPIC_API_KEY`, or `ant auth login` | |
| GPT (OpenAI) | `openai` | `OPENAI_API_KEY` | the model |
| Gemini (Google) | `gemini` | `GEMINI_API_KEY` | the model |
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` | the model |
| Azure AI Foundry | `azure` | `AZURE_OPENAI_API_KEY` | the address, such as `https://<resource>.openai.azure.com/openai/v1`, and the name of your deployment as the model |
| Ollama, on your computer | `ollama` | none, or `OLLAMA_API_KEY` if the server asks for one | the model, such as one that `ollama list` shows |
| LiteLLM proxy | `litellm` | `LITELLM_API_KEY`, if the proxy asks for one | the address, such as `http://127.0.0.1:4000/v1`, and the model |
| Sarvam | `sarvam` | `SARVAM_API_KEY`, or `OPENAUNT_API_KEY` | the model |
| Another OpenAI-compatible endpoint | `custom` | `OPENAUNT_API_KEY`, if it asks for one | the address and the model |

- **OpenAI and Azure.** OpenAunt speaks the chat-completions API. The newest models of OpenAI may need another API that it does not speak yet: they refuse the tools that the review and the audit need. Some others accept tools only with the reasoning effort `none`. Claude models on Azure do not work here either.
- **Gemini.** The terms of Google for unpaid use say that content is used to improve its products and that people may read it.
- **Ollama.** Needs version 0.12.6 or newer and a downloaded model that supports tools. Its default context window can be as small as 4096 tokens, too little for most reviews: set `OLLAMA_CONTEXT_LENGTH` to 64000 or more and restart Ollama, which needs more memory. What does not fit is reported as an error and not cut. No real Ollama model has been tried, only a stand-in.
- **Sarvam.** OpenAunt uses its `/v2` API, as its documentation describes it. Only models that Sarvam marks as supporting tools can do the review.

On the command line:

```sh
openaunt --provider openai --model <model-id>
openaunt --provider ollama --model <model>
openaunt --provider litellm --base-url http://127.0.0.1:4000/v1 --model <model-id>
```

`OPENAUNT_PROVIDER`, `OPENAUNT_MODEL` and `OPENAUNT_BASE_URL` stand in for the options. When `--provider` names another provider than `OPENAUNT_PROVIDER`, the other two variables do not count.

On the Profile page you choose from the models that the provider lists, or type the id of one that is not listed. There are two ways to give a key: the environment variable, set before the dashboard starts, or a key for the session, which stays in the memory of the dashboard and is lost when it stops. The dashboard never writes a key to disk and never shows it again. For another endpoint you can name a different variable there, and for Ollama another address.

"Test connection" sends one small request, which uses a few tokens of your account, and shows whether the model accepts tools and a JSON schema. A model that refuses tools cannot do the review or the audit. The triage works without them.

What is sent is the same for every provider, see [What leaves your machine](#what-leaves-your-machine). It goes to the address you configured and nowhere else: a redirect is not followed. The address has to start with `https://`, or with `http://` for a program on this computer. A proxy, a cloud model of Ollama or a service such as OpenRouter then passes the code on by its own rules. Nothing in a repository can change the provider, the model or the address.

The GitHub Action still uses Claude only. The editor extension runs the command line, so the variables above count for it if the editor has them.

## The command line

Run it inside a git repository. `openaunt review` is the same as `openaunt`.

```sh
openaunt                      # everything not yet committed, including untracked files
openaunt --staged             # only what is staged
openaunt --base main          # everything since the merge-base with main, plus uncommitted work; not with --staged
openaunt --full               # every file of the last commit, not only changes; not with --staged, --base or --github
openaunt --exclude 'gen/**'   # do not review matching files; can be repeated
openaunt --security-only      # report only security findings
openaunt --secrets-only       # only the secrets scan: no model, API key or network; not with --github
openaunt --json               # one JSON document on stdout: {findings, skipped, errors}
openaunt --sarif ../out.sarif # also write the findings to a file as SARIF 2.1.0
openaunt --fail-on major      # exit 1 on major or critical findings (default: critical)
openaunt --effort high        # low, medium (default), high, xhigh or max; for other providers none, low, medium or high
openaunt --model <model-id>   # use another model of the provider
openaunt --provider <name>    # use another provider, with --model and for some --base-url: see Choosing the AI model
openaunt --help               # show the help

# Used by the Action: post the review to the pull request of the current GitHub Actions run.
# --comment-on: comment inline at this severity or above (default: major)
openaunt --base refs/remotes/origin/main --github --comment-on minor

# Store a coverage report in the dashboard. Without the options: this repository, its HEAD and its current branch.
openaunt coverage coverage.xml --repo ../app --commit <commit-id> --branch main

openaunt scan --lookup                   # the built-in security checks: see Security scans from the command line
openaunt image app.tar --local           # packages and vulnerabilities of a saved container image
openaunt advisories update               # the database for --local
openaunt fix findings.json               # suggest fixes: see Suggested fixes
openaunt recon example.com --authorized  # discovery and front-page checks of a domain
openaunt ui --port 0                     # the dashboard, on any free port
```

`--full` reviews every file as it is in the last commit. Uncommitted changes and untracked files are not part of it. It sends the reviewed files to the provider of the model and costs accordingly: up to 200 files and 1.5 MB of content. Before the first request it prints how many files and how much content that is. In a repository over these limits, source code goes first, then the other text files, each in path order, and the rest is listed as skipped.

With `--secrets-only`, `--full` scans every tracked file for secrets without the model. It reads the files as they are on disk, including uncommitted edits. The two limits do not apply, but files over 1 MB are skipped. The first 500 skipped files are listed, and `--json` then gives the number of others as `skippedMore`.

Findings go to stdout. Progress, skipped files and errors go to stderr.

`openaunt recon <domain> --authorized` discovers hosts from public certificate-transparency and DNS data, checks email authentication, and assesses up to 15 discovered front pages using the existing passive web checks. `--authorized` confirms that you own the domain or may assess it. The JSON output includes the discovered hosts, records, providers and technologies, email-security grade, per-host findings, request evidence and errors. Only Cloudflare DNS-over-HTTPS, crt.sh and discovered hosts under the entered domain are contacted; unrelated names from those services are discarded. It always prints JSON. Look in its `errors`, because the exit code is 0 also when it found nothing or refused to start.

`--sarif` works in every mode and does not change the other output. The file is written only when no part of the review failed, even with no findings, so a failed run does not close alerts; a file already at that path is then left as it is. It does not cover files OpenAunt skipped, such as excluded files and those over the file or size limits. If it cannot be written, the exit code is 2, whatever was found. When running locally, write it outside the repository or to a gitignored path, otherwise the next run reviews it as a change.

`--exclude` takes a git `:(glob)` pathspec relative to the repository root: `*` does not match `/`, `**` matches any number of directories, matching is case-sensitive, and the plain name of a directory covers everything under it. A pattern with wildcards needs a trailing `/**` to cover a directory: `**/node_modules/**`, not `**/node_modules`. Excluded files are listed as skipped and do not count toward the file limit. The review also applies these patterns to guidance and to the model's file reads, searches and listings.

To check for secrets before every commit, put this in `.git/hooks/pre-commit` and make it executable:

```sh
#!/bin/sh
openaunt --staged --secrets-only
```

### Suggested fixes

```sh
openaunt scan --json > ../findings.json
openaunt fix ../findings.json --max 3 --output ../fixes.patch
git apply --whitespace=nowarn ../fixes.patch     # after you have read it
```

`openaunt fix` takes the output of `openaunt --json` or `openaunt scan --json`, from a file or with `-` from standard input. For the most severe findings, 3 by default, or for the one that you name with `--finding <key or number>`, it asks the model for the root cause, a fix and a regression test. It takes the same `--provider`, `--model`, `--base-url` and `--effort` as a review. For a leaked secret, and for a vulnerable package with a known fixed version, it gives fixed advice without a model.

It never changes your files and never runs the test. OpenAunt checks that the patch applies and that Python files still parse, not that the fix is right. **Read the diff before you apply it**: text in the repository can mislead the model. Above each diff it names the other files that change, and marks those that can run by themselves, such as build scripts and CI files.

The diff on the screen has recognised secrets masked. The patch in `--output` and `--json` does not, because it would not apply otherwise. A warning says when one seems to quote a secret.

## Secrets

Every review also scans the added lines for secrets, without the model. With `--full`, those are all lines of the reviewed files. Each recognised token format is reported as a critical security finding, even if the model part of the review fails. It finds AWS access key IDs, GitHub tokens, GitLab tokens, Slack tokens, Slack webhook URLs, Stripe live keys, Google API keys, Anthropic API keys, OpenAI API keys, npm tokens, SendGrid API keys, PyPI API tokens, Hugging Face access tokens, DigitalOcean tokens, Shopify tokens, Slack app tokens, Discord webhook URLs, private keys and JSON Web Tokens.

The secret itself is never printed or posted, only its kind, its first four characters and its length, or a fixed text for a private key. If the model quotes a secret of one of these kinds in a finding, it is redacted there too. A private key quoted without its header line is not recognised as one. The hidden marker in a secret's comment and the `--json` output carry a short hash of the secret (`fingerprint` in the JSON).

To silence a false match, put `openaunt:allow-secret` on that line, or leave the file out with `--exclude`.

High-entropy credential assignments are **major** findings. The heuristic checks 24-256 character literals next to credential names such as `API_KEY`, `clientSecret`, `SERVICE_TOKEN` and `DB_PASSWORD`. It can miss real credentials and flag random test data. A known token format takes precedence.

Run `python -m unittest discover -s tests -p test_scanner_benchmark.py` from a checkout to check the synthetic secret corpus. It tests detections, false alerts, rule selection and masking in model input and reported findings. It does not measure accuracy on real repositories.

`openaunt scan --history N` also checks added lines in the latest 1-100 first-parent commits available locally from HEAD. It never fetches missing history. A secret already present in the same file is reported once. Otherwise the latest matching commit and original line are included. Historical findings count toward the exit threshold. The scan skips generated and binary files and file patches over 200 KiB. It reports a partial-scan error at the 32 MiB cumulative patch budget, 5,000 historical findings or a 60-second time check between files or commits. A shallow clone only covers the commits it contains.

By default the scan checks the requested files or changes only. Skipped files and anything after the first 10,000 characters of a line are not scanned. A token joined directly to other letters, digits, `_` or `-` is not matched. Values that look like placeholders are ignored: those containing `example`, `your`, `placeholder` or `xxxx`, and Slack, Anthropic and OpenAI keys without a digit.

On a line that holds a secret, a security finding from the model is replaced by the secret finding.

## Rules and learnings

Two optional Markdown files steer every review:

- `.openaunt/rules.md`: what the reviewer must apply, such as project conventions and things to always flag.
- `.openaunt/learnings.md`: facts about the project that explain away findings, so the same false finding is not reported again.

They apply to all files. They can change what is reported, but not the output format or what the tools may read. With `--security-only`, a broken rule is reported only if the model labels it a security problem.

A file that is over 32 KB, starts with a UTF-16 byte order mark or contains NUL bytes is not applied and is listed as skipped. Local reviews read both files from the working tree, where the same goes for a gitignored file or one reached through a link.

With `--github`, OpenAunt reads both files from the base branch as it is when the review runs. A pull request that adds or edits them is reviewed under the base branch's version until it is merged. This does not cover the workflow file: a pull request from the same repository can still edit that.

## The dashboard

`openaunt ui` starts a local server for a dashboard over your repositories and prints the URL to open. It runs until you press Ctrl+C. It is made for one user: there are no accounts and no roles.

### DAST

Open **DAST**, add a site and optionally link a repository. Publish the displayed DNS TXT record or verification file and choose **Verify ownership**. Loopback sites are verified automatically. **Run passive check** examines the front page, HTTP and TLS configuration, headers, cookies and security.txt. It does not sign in or crawl application routes.

Open a check in the **Check history** of the site for request timings, checks that were not evaluated, remediation guidance and downloads as HTML, JSON or Excel. The report compares the selected check with earlier retained checks for that site. A previously reported rule must explicitly pass to count as fixed. A failed or skipped check leaves it unverified. Removing a site removes its checks. Separately saved combined reports remain in Reports.

**Discover hosts on a domain** lists the hosts of a domain, its DNS records, email authentication, providers and technologies. Up to 15 of the hosts get the same passive check of their front page. A discovery needs the DNS record at the domain itself: a verification file, or a record at a name below or above the domain, is not enough. The page shows the record to publish. A discovery takes up to 10 minutes and can be repeated after an hour, and the newest 20 are kept. No real discovery had been run when this was written, only simulated ones.

### Assessment reports

Under **Reports**, select one repository or site, all of them, or exclude either source. You can add a finished discovery that the dashboard ran. The JSON result of `openaunt recon` cannot be attached. What a discovery found counts as evidence like the rest: the web checks of its hosts, and weak or missing SPF, DKIM and DMARC records, are findings of the report. Findings in test code count here too. Download a report as HTML, JSON or Excel. The Excel workbook has the sheets Summary, Findings, History, Requests, Rules, Hosts, Email and Coverage. Open the HTML in a browser to print or save a PDF.

Each finding has a status, from this report and the earlier ones with the same name, scope label and selection:

- Open: it is in the newest results.
- Reopened: it was found again after it had been fixed.
- Fixed: the rule of a scanner, a web check or the email records was evaluated again and did not report it.
- Unverified: it is not in the newest results, but nothing shows that it is gone. Findings of the AI audit and the AI review never become fixed automatically, because a model that does not report something again proves nothing. They count as unverified until you set them aside, which means dismissing them or marking them as false positives.

The grade, from A to F, follows from the number and the severity of the findings that are open or unverified. Findings that you set aside are listed separately and do not count, nor do unverified ones that had been fixed before. There is no grade when no repository or site was examined: email records alone give none. Findings of web checks and of email records cannot be set aside.

Before the grade, the report says what it rests on: which repositories were audited or scanned, which sites were checked, and what was partial or failed. What was not examined is shown as that, not as zero findings. The report comes from reading code, public records and a few plain requests. Nothing in it was tested by attack, so it is no penetration test, and no finding is claimed to be exploitable.

### Engineering metrics

Select **Engineering metrics** and a repository. Insights shows Git trends. It counts commits by the same rules as Dev metrics, Leaderboard and Team analytics: non-merge commits reachable from HEAD, by UTC committer date, with one contributor for each email address after the repository's `.mailmap`. Bots (names ending in `[bot]`) are left out of the contributors and counted separately. Commits with a later date count at the end of the period. For a GitHub repository, the period ends when the dashboard last fetched its copy. A figure that the data cannot support is shown as "Not enough data" with the reason, not as 0: every figure from the history of a shallow clone, and rates and medians from too few deployments or reviews. Team means everyone contributing to that repository. The leaderboard sorts by commit count, which does not measure productivity. PR analytics is for GitHub repositories only: it shows the review and merge times of the 12 most recently updated pull requests, with at most 100 reviews of each.

**DORA metrics** accepts a JSON file containing production deployments. Supply a complete history for the reporting window. Rates cover the part of the window between the first and the last imported deployment, which must be at least 14 days with 3 deployments, and a median needs 3 samples. Imports replace the repository's previous data. The dashboard stores up to 4,000 deployments within a 1 MB request. CI clients can use the authenticated dashboard API with the same payload at `PUT /api/repos/{id}/delivery`. Read summaries with `GET /api/repos/{id}/delivery?days=28` and contributor activity with `GET /api/repos/{id}/activity?days=28`.

```json
{
  "deployments": [
    {
      "id": "release-101",
      "committedAt": "2026-12-29T08:00:00Z",
      "deployedAt": "2026-12-29T09:00:00Z",
      "failed": true,
      "restoredAt": "2026-12-29T09:30:00Z"
    }
  ]
}
```

Use unique deployment IDs and timestamps with time zones. Mark a production change that required remediation as failed. Frequency is deployments per week over the chosen rolling period. Change failure rate is the percentage marked failed. Median lead time uses one supplied commit per deployment. Median recovery time uses deployment to restoration for failed changes with a restoration timestamp. Missing optional timestamps reduce the sample counts.

### Pentest and cloud security

**Pentest** starts the AI security audit of a repository and shows the stored ones. Choose a repository, optionally the files whose entry points to examine, the exclusions and the limit of requests. "Preview cost" shows how much code the audit can read and the most requests it can send, but not a price. The report has the findings, each with its attack path, impact and fix, the entry points, the candidates that were refuted and what could not be determined.

**Cloud security** shows the findings about infrastructure files from the newest full scan of each repository. It does not look at a running cloud account.

### Dashboard pages

- Overview: what to do next, the most urgent findings, counts by severity and by kind, packages, quality gates, coverage, audits and web targets, and the newest runs. It says which repositories and checks the numbers do not cover.
- Hotlist: the open security findings of all repositories, audits and web checks, the most urgent first, with filters by kind, severity, repository, AI triage and environment. See [The Hotlist](#the-hotlist).
- Repositories: when signed in to GitHub, the list of your GitHub repositories, with your local folders in a second view. Click a GitHub repository to open it. Under local folders, add a repository. "Scan" at the top checks the uncommitted changes of your local folders and the files of the GitHub repositories you have opened for secrets. "Scan" beside a repository asks for a full scan of it, with the AI review switched off at first. Click a repository for its own page, described below.
- AI code review: the open pull requests of the GitHub repositories you have opened, and in a second tab the runs of all repositories in which the model gave an answer.
- History: every run, named by what it did. A full scan is a "Full scan with AI review" only if the model gave an answer, and otherwise a "Full scan".
- Code quality, Coverage: the test coverage of a repository over time, the files below its target and the lines that no test ran.
- Code quality, Quality gates: whether each scan passed the gates of its repository, and why not.
- Code quality, AI bug finding: the full scans with AI review, in all repositories.
- Code security, SBOM: the packages of all repositories, from the newest completed scan of each. Find a package or an advisory, see the advisories of a day and known malicious packages, and export the list of a repository as a CycloneDX file.
- Code security, CBOM: where the repositories use cryptography, what to fix now and what to migrate later. Test and example code is left out until you switch it on. The list of a repository can be downloaded as a CycloneDX file.
- Code security, Secrets: only the secrets among the current findings.
- Findings (`#/findings`, not in the menu): the current findings of all repositories, by kind, the most severe first.
- Reports: made on your computer from what is stored.
  - Issues fixed over time: what is new, back, fixed or no longer reported between the stored full scans of your repositories. What a scan could not examine again does not count as fixed.
  - Security dashboard: one repository in the newest scan of its tracked branch, with its newest audit and web checks.
  - Quality dashboard: complexity, duplicates, dead code, documentation and antipatterns of all repositories side by side.
  - Report catalogue: every document that you can download or print, such as the current findings as HTML or Markdown.
  - Security assessment: described above.
- IDE: how to try the [editor extension](#the-editor-extension), and a git hook that looks for secrets before each commit. The page installs nothing.
- Pentest, Cloud security, DAST, Engineering metrics: described above.
- Profile: the provider, the model and the key of the AI features, and a test of the connection. See [Choosing the AI model](#choosing-the-ai-model).
- Settings: the version, the data directory, the defaults, the local advisory database with its update, and the GitHub connection, with a button to sign out or in.

Current findings are those of the latest completed full scan of the [tracked branch](#full-scan), and what later reviews and secrets scans of that branch added. Reviews of pull requests are on the board of pull requests only. Without a full scan they are those of the latest completed review and of a secrets scan after it. Findings that you dismissed or marked as false positives are not among them. The code shown with a finding is the file as it is now.

### The Hotlist

The order comes from a score that is OpenAunt's own, not a standard one. The details of a finding list every part of it with its points:

- The severity is the base. Smaller parts are added or taken away: the CVSS score of a dependency, its EPSS probability of exploitation, whether the project names the package itself, an available fix, use only in development, the evidence of static analysis, a link to a site that you marked as production, a path that the AI audit found or confirmed, and the AI triage.
- A vulnerability in CISA's list of known exploited ones (KEV) comes before all findings of the next severity that are not in it.
- A malicious package and an exposed secret come before any severity. A likely false positive with high confidence counts as one severity less, but stays in the list.

The data about exploitation comes from the [local advisory database](#scanning-without-a-network). Without it the details say that nothing is known, which is not the same as "not exploited", and no points are given. There is no reachability analysis, so the score does not say whether your code reaches the vulnerable part of a package.

### The page of a repository

It shows the latest scan, the list of all scans and the button "Start new scan". Other pages open from two rows of buttons:

- Configure: "AI code review" has the review settings (security findings only) and says which model is used. "Analysis configuration" has the files to exclude, the settings for full scans described below, the limits of the AI review, and the button that removes the repository from the dashboard. "Quality gates" has the conditions described below.
- View: the findings, the pull requests of a GitHub repository or "Review changes" for a local folder, the history, the metrics and the rules. Rules are the two files described above: you can edit those of a local folder, and if a file changed on disk in the meantime, the page asks before it overwrites it. "Review changes" reviews uncommitted changes, staged changes or everything since a branch.

The page also has the security score of the latest scan, from 0 to 100 with a letter by the rules of the [assessment reports](#assessment-reports), and lists every deduction. It counts open security findings, without test code, audits and web checks. Without the AI review there is a score, with a line that says so.

- **"Incomplete", no number:** a scanner failed, a lock file could not be read, vulnerabilities were not looked up, or there were more than 500 notes about dependency files.
- **99 at most:** something else was not checked, such as a file over a limit, a folder named vendor, an `exclude`, a requirement without an exact version, or a manifest without a lock file. The list says what.
- **No cost, but always listed:** generated and minified files, findings left out by `openaunt:ignore`, and what the format of a lock file never records. In a repository that is not yours, look at that list: a comment such as `@generated` keeps a file out of the static analysis.

### Full scan

"Start new scan" checks the whole repository, not only changes: static analysis, secrets, infrastructure files, dependencies and their licences, supply chain, cryptography, antipatterns, missing documentation, complex functions, duplicated and dead code. All of this runs on your computer. Three settings, preset in "Analysis configuration", say what may leave it:

- "Include the AI review" sends every tracked file as it is in the latest commit, without uncommitted changes, to the provider of the model you [chose](#choosing-the-ai-model), and costs accordingly. The model can read other files of the repository as well. It takes at most 200 files and 1.5 MB, source code first. Files over that, binary files, lockfiles, generated files and files over about 200 KB are skipped. The dialog shows the numbers and the review settings before anything is sent. Without this switch a scan needs no API key.
- "Look up known vulnerabilities of the dependencies": at OSV.dev, which gets the names and versions of the packages in the lock files, in the database on this computer, which sends nothing, or not at all. Download the database on the Settings page first.
- "Resolve unpinned Python requirements", off by default, resolves the project's Python requirements without an exact version, and follows the requirements that those packages declare, to the newest matching releases of that day. It does so for CPython on 64-bit Linux, in the version that `requires-python` or `.python-version` declares, or else 3.13; the scan says which. The result is what a new installation there would most likely get, not what is deployed, and packages that a lock or compiled file pins keep that version. It takes the newest version that fits and does not go back to try older sets, as pip does, so some versions can differ from those that pip installs. Packages whose requirements exclude each other are listed under "Requirements conflicts". It sends the names and versions of all those packages to pypi.org, with at most 600 requests in a scan, and is skipped when a file in the repository names another package index; see [What leaves your machine](#what-leaves-your-machine) before you use it with private packages.

A scan can be of any branch, which you choose when you start it. For a GitHub repository it downloads or updates the copy of that branch first; copies of the five branches used last are kept beside the one of the default branch. In a local folder the branch that is checked out is scanned as it is on disk, with uncommitted changes. Any other branch is scanned from its committed files, which are exported to the data directory for as long as the scan runs. Your working tree, index, branches and `.git` are not touched.

One branch of each repository is the **tracked branch**: the default branch on GitHub, or the branch of the first scan of a local folder. Change it on the page of the repository. The current findings, the Overview, the Hotlist, the quality gates and the dashboards are about tracked branches only, and "Issues fixed over time" compares scans of one branch. Scans of other branches have their own reports. A finding that you dismissed is dismissed on every branch.

Under "File scope" you can name files to scan or to skip, with the same patterns as the exclusions. Such a scan is marked as partial, and changes no number outside its own report. When the newest scan of the branch was of the same commit, options and files, the dialog says so and links to it.

Click a scan in the list for its report: one card for each kind of finding, with the number of open ones. Each card opens a page with the findings, where you can search and sort them, see one with its code in a side panel, copy a link to it or a prompt for a coding assistant, and dismiss it or mark it as a false positive with a reason. That decision also holds in later scans, until you reopen the finding.

Findings of the secrets, static analysis and cryptography checks in test code are shown apart, as "in test code" on the card and in a tab of that name, and are in no number of open findings. That says where they are, not that they are false. Test code is what is in a folder `test`, `tests`, `__tests__`, `spec`, `fixtures`, `__fixtures__`, `__snapshots__` or `examples`, and files named `test_*.py`, `*_test.py`, `conftest.py`, `*.test.*` or `*.spec.*`. Scans from before this was added count all of them as open.

A real key can be in a test file. So a secret in test code still counts as open, with the label "In a test file", unless one of these says that it is made up:

- The line above it has the marker `openaunt:allow-secret`. On the line itself the marker leaves the secret out altogether.
- It is an example from published documentation.
- One of the words example, test, dummy, fake, sample, placeholder or xxxx is in it, or in the name that it is given to on that line, as a word of its own: `TEST_KEY` or `sk-proj-test-…`, but not `latest_key` or letters inside of random text.
- It only repeats itself: its random part is one block over and over, or at least half of it is one character in a row.
- It is the header of a private key with no key behind it: fewer than 40 Base64 characters before the footer, or before the end of the text in quotes or of the paragraph.
- It is a JSON Web Token whose header says `"alg": "none"`, or whose signature is empty or shorter than 43 characters, which is the length for HS256. The repetition above and the import below do not count for these tokens.
- The file imports a module of the repository that finds secrets, known by its name, such as `secretscan` or `secret_detector`.

"Code lines" in the report are the lines that are neither blank nor only a comment, without test, vendored and generated files and documents.

A vulnerable dependency has two severities. The pages about dependencies show that of the advisory, as critical, high, medium or low: from its CVSS 3.0 or 3.1 score, or else from its label. Without either there is none. Quality gates, and the counts in the lists of scans and repositories, use the three levels of the other scanners, critical, major and minor. There a package that is used only for development counts one level lower, and a malicious one is always critical.

A dependency is shown as direct or transitive, and a transitive one with the direct dependencies that it is "brought in by" and a path to it, as far as the files tell:

- `package-lock.json`, `npm-shrinkwrap.json`, `poetry.lock`, `uv.lock`, and a `requirements*.txt` that pip-compile or uv wrote with `# via` comments: the relation and the path. A `poetry.lock` needs its `pyproject.toml` beside it, and either npm lock file of version 1 needs its `package.json`. Yarn Classic can identify direct dependencies from an adjacent `package.json` when the version is unambiguous. It does not reconstruct dependency paths.
- `Pipfile.lock`: only the relation, with the `Pipfile` beside it.
- Any other `requirements*.txt`: neither.

Where the path is recorded, the page of the vulnerable packages of a scan draws the ways to them as a graph, or as a list, with at most 60 packages at a time. Scans from before this was added need a new scan.

"Download report" has the scan as HTML, JSON, SARIF, CycloneDX with VEX and OpenVEX. In VEX a finding that you marked as a false positive is a decision, and so is what `.openaunt-vex.json` says. A dismissed one stays "in triage", because accepting a risk does not mean that you are not affected.

For a GitHub repository, "Open an issue on GitHub" fills in a new issue for a finding, except for a secret. It has the check, rule, weakness, file, line, severity, commit and the scanner's explanation, but no code. For a finding of the AI review it has only the check, file, line, severity and a fixed sentence, nothing that the model wrote. The dialog shows the text first. The dashboard sends nothing itself: your browser opens GitHub's page with the text in the address, and there is no issue until you submit it there.

### AI triage

"Triage with AI", in the report of the newest scan, lets the model judge the open findings of static analysis, infrastructure files and dead code by the code around them. Each gets a label, real, likely false positive or uncertain, with a reason and a confidence. Triage only labels. It never removes or changes a finding, and severities, counts and gates stay as they are until you decide. You can filter by the label or hide likely false positives, which is off at first. Only the order of the [Hotlist](#the-hotlist) takes the labels into account.

- What is sent: the findings and up to 30 lines of code before and after each, with secrets redacted line by line. The dialog shows how much before you start. Findings about secrets are never sent.
- The budget: 1 to 60 requests, 20 by default, the most severe findings first. Requests that are sent again after a failure count too. What is left over has no label.
- The limits: the model sees only that code, so what depends on another file should come back as uncertain. A secret without a recognisable name, or on the line below its name, may be sent. Triage has been tried with the real model only on two small samples with planted weaknesses, so its accuracy on real code is not known.

Findings whose code changed since the scan are left out. A new scan has no labels.

### Test coverage

The dashboard does not run your tests. It reads the coverage report that your test tool writes, as Cobertura XML or LCOV, of at most 20 MB. Choose "Upload report" on the Coverage page, or in a script or in CI on this computer:

```sh
openaunt coverage coverage.xml   # in the folder of the repository; or --repo <path>, --commit <id>, --branch <name>
```

The repository must be in the dashboard already, which need not be running. A report with a document type declaration is refused. Istanbul and gcovr write one into their XML, so upload their LCOV report instead. The newest 200 uploads of a repository are kept.

### Quality gates

A gate is a condition that describes failure, such as "more than 0 open findings of static analysis at or above critical" or "total coverage below 80%". The enabled gates of a repository are checked at the end of every full scan, and the scan fails when one of the conditions is true. Only open findings count, and those in test code only when "Also count findings in test code" is on for the condition, which it is not at first. When a scanner failed, its gate fails too. A gate about something that the scan did not look for, or about coverage without a report for the scanned commit, is not applicable.

Security policies are further conditions, and none is on at first: vulnerabilities known to be exploited, an EPSS probability at or above a limit, vulnerabilities with a fix available, security findings open for more than a number of days, and packages with a denied class of licence. A condition about static analysis can also count only findings from some [evidence](#evidence-of-static-analysis) on. Each policy needs only the data that it uses. Those about exploitation and available fixes, and the gate about vulnerable dependencies, need a complete look-up of every dependency file. The one about licences needs the licences, and the one about age the stored scans. When that is missing, for example because of an unpinned requirement or a `pom.xml`, the result says that it cannot be judged, and the scan does not fail for it unless a violation is already known. "Not judged" as the result of a scan means that no gate could be judged, or not the one about vulnerable dependencies.

At first, any open secret and any open critical finding of static analysis, infrastructure files, dependencies, supply chain or the AI review fails a scan. Change this under "Quality gates" on the page of a repository. A stored result stays as it is: after dismissing findings, uploading a report or changing the gates, choose "Re-evaluate" in the report of a failed scan.

### GitHub repositories

Opening a repository only adds it to the dashboard. Its first run downloads a copy, with the full history of the default branch and all tags, into `clones` in the data directory. Every later run updates that copy first and discards anything changed in it. Repositories over 1 GB are refused.

- "Scan secrets" checks every tracked file on the default branch as it is now, not only changes. It skips binary files, lockfiles, generated files, files over 1 MB and the files excluded in the review settings, and does not search the history.
- Reviews are started from the pull requests, on the AI code review page or on the repository's "Pull requests" page. "Review" compares the pull request with its base branch. It asks first, because it costs money. Click a pull request to see when it was reviewed, with a link to each report.
- "Review recent commits", on the repository's "Pull requests" page, reviews the last 1 to 50 commits on the default branch.

Both kinds of review use the review settings and exclusions of the repository. For a local folder these settings fill in the review form, where you can change them for each run. The limits on files and size at the end of this document apply. The rules and learnings come from the base: the tip of the base branch, or the commit before the ones reviewed.

The status of a pull request:

- Not reviewed: no review of it is stored.
- In progress: a review is running.
- Completed: the latest review finished. The risk and the number of findings are beside it, and "Incomplete" when part of the review failed.
- Stale: the latest review finished, but new commits arrived since.
- Failed: the latest review failed. Click the pull request to see why.

The list has only repositories you have opened, with at most 100 open pull requests of each. GitHub is asked about each repository at most once a minute, or every five minutes when you are not signed in, so a change can take that long to appear.

The dashboard never writes to GitHub. Removing a repository deletes its copies, and its past runs stay.

Downloads use the token of your GitHub session. Without a session, only public repositories can be downloaded. The credentials that git has stored for you are not used. The token is not written to the copy. A `.netrc` file or an `http.extraHeader` in your own git configuration still applies, because git reads those itself.

### Signing in to GitHub

The dashboard opens on a GitHub sign-in page. There are two ways to sign in with an OAuth app:

- With a code: GitHub's device flow with the project's OAuth app, which needs no setup. The page shows a code, and you enter it on GitHub.
- By redirect: with `OPENAUNT_GITHUB_CLIENT_SECRET` set, "Sign in with GitHub" takes you to GitHub and back, with no code to type. You need the client secret of an OAuth App you control, whose callback address is `http://127.0.0.1:4319/`, and its client ID in `OPENAUNT_GITHUB_CLIENT_ID`. Set both in the environment before you start `openaunt ui`, and never commit the secret.

What you can choose to include:

- Public repositories only: asks for no permission beyond public information.
- Include private repositories: asks for the `repo` scope, because GitHub has no read-only one for private repositories. GitHub words this permission as full access to your private repositories. OpenAunt only reads.

If you gave the app the larger permission before, GitHub can grant it again. Settings shows what was granted. To take it back, remove the app in your GitHub settings under Applications.

The page can also use the login of the `gh` command-line tool, or `GH_TOKEN` or `GITHUB_TOKEN` from the environment. It does so only when you choose it. "Continue with local folders only" works without GitHub, for that browser tab.

The token is held in the server's memory only and never reaches the browser page. So you sign in again after a restart, or after about 8 hours. The dashboard only reads from GitHub: your login name, the list of your repositories, at most 1,000, and the content, pull requests and reviews of those you open.

For GitHub Enterprise Server set the client ID and both addresses, see [Configuration](#configuration). With only one of the two, the dashboard does not start, because a token for one host could go to the other. The addresses must be `https:`, except on `127.0.0.1` and `localhost`.

### Good to know

- A link to a page works in every tab of the same browser until the server restarts. After that, open the newly printed URL once.
- Network paths (`\\server\share`) cannot be added.
- About 50 runs are kept per repository, always including the newest completed review and the newest completed secrets scan. A pull request whose reviews are no longer kept shows as not reviewed.
- A hung review cannot be cancelled from the page. Restart `openaunt ui`, and it is marked failed.
- The data directory holds the list of repositories with their settings, their runs and inventories, the states of findings, coverage uploads, deployments, sites with their checks, discoveries, assessment reports, the advisory database and the copies of GitHub repositories. Nothing is written to your local repositories except the two rules files, when you save them.

### Security model

- The server listens only on this machine (127.0.0.1), over plain http.
- Its API needs the token in the printed URL, which is new on every start. Requests with another host name or from another website are refused.
- Anyone with that URL can, on this machine, read the files of the registered repositories, see the list of your GitHub repositories while you are signed in, and start reviews that cost API money.
- The token for GitHub is only in the memory of the server. The results are plain files in the data directory, not encrypted.
- Add only local repositories you trust: the dashboard runs git in every repository you add, and git runs the clean filters a repository configures. A repository's own git configuration can also point git at other locations, including network shares, when it is added.
- No code of a repository is run by the dashboard itself, apart from what its git configuration makes git run.
- Text from repositories, websites, GitHub and the model is untrusted, and the pages show it as text.

## The GitHub Action

Workflows that use the Action under the repository's old name must change their `uses:` line, because GitHub does not redirect Actions after a repository is renamed.

The workflow is under [Quick start](#as-a-github-action). It needs the two permissions shown there, and the Anthropic API key as a secret.

- It supports Linux runners (x86-64 and arm64) with Python 3.11, 3.12 or 3.13 as `python3`, such as `ubuntu-24.04`. `ubuntu-22.04` has an older one: run `actions/setup-python` before it there. On macOS and Windows runners it does not work.
- It runs OpenAunt from the commit you chose, without building it. On every run pip gets the `anthropic` package and what that needs from pypi.org into a new environment outside the repository, which is deleted afterwards. `action/requirements.lock` pins each package to one version and to the SHA-256 hashes of its files, so that the commit SHA fixes these as well.
- Nothing of the repository under review is imported or run, not even when the workflow has `PYTHONPATH`, `PIP_CONSTRAINT` or an entry of `PATH` that leads into it. This does not hold for a workflow that takes the Action from the repository under review, with `uses: ./`.
- Of the workflow's environment it uses only `PATH`, `HOME`, `LD_LIBRARY_PATH`, the usual proxy variables (such as `HTTPS_PROXY`) and certificate variables (such as `SSL_CERT_FILE`), `ANTHROPIC_BASE_URL`, and what GitHub sets. Set `ANTHROPIC_BASE_URL` to send the requests to the Claude API through a gateway of your own; it then receives the API key and the code. pip settings, such as a mirror, and other `ANTHROPIC_` variables have no effect.
- Findings at or above `comment-on` (default `major`) are posted inline on the changed lines. A later push does not repeat a comment already posted for the same file, line and category. A secret is matched by which secret it is as well, so a different secret on that line still gets its own comment.
- With a custom `github-token`, comments from earlier runs are not recognised, so every run posts again.
- One summary comment, updated on each push, holds the risk level, the findings not posted inline, skipped files and errors.
- The check fails when a finding is at or above `fail-on` (default `critical`). `model` and `effort` are also inputs.
- `exclude` takes `--exclude` patterns, one per line. `security-only: true` reports only security findings (default `false`).
- Only committed changes in the pull request are reviewed, and the model can read only files git tracks, not untracked files left by earlier steps. Pull requests from forks and from Dependabot are skipped, because GitHub does not give them secrets.
- To skip draft pull requests, add `if: github.event.pull_request.draft == false` to the `review` job and `ready_for_review` to the event `types`.
- `sarif-file` writes the findings to that path as SARIF, as `--sarif` does. The Action refuses to run if something already exists at that path, and it does not upload the file. Its output `sarif-written` is `true` when the file was written.

To show the findings in the repository's Security tab, add `security-events: write` to the workflow's `permissions`, set `sarif-file`, and upload the file in an extra step. Private repositories also need `actions: read` and GitHub's code security feature enabled.

```yaml
      - uses: GeneralSubhra/openaunt@<commit SHA>
        id: openaunt
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          sarif-file: ${{ runner.temp }}/openaunt.sarif
      # The SHA: git ls-remote https://github.com/github/codeql-action v4 'v4^{}' (the last line, if there are two)
      - uses: github/codeql-action/upload-sarif@<commit SHA>
        if: always() && steps.openaunt.outputs.sarif-written == 'true'
        with:
          sarif_file: ${{ runner.temp }}/openaunt.sarif
```

`always()` uploads the file even when the check fails, and the `sarif-written` part skips the step when no file was written, such as for a failed review or a pull request from a fork. Dismissing an alert there is handled by GitHub, not by OpenAunt.

To update the pinned packages, or after changing the dependencies in `pyproject.toml`, run `python action/lock.py` and commit `action/requirements.lock`. It takes the newest versions that `pyproject.toml` allows, asks only pypi.org and its file host, and prints what changed.

## GitLab CI

Copy the job in [`ci/gitlab.yml`](ci/gitlab.yml) into your `.gitlab-ci.yml`, and set `OPENAUNT_REF` to the full commit id of the OpenAunt that you reviewed. It has not been run on GitLab yet.

- It runs `openaunt scan` on merge requests and on the default branch, in a runner with Docker. It needs no key or token and posts nothing. It is offline unless you set `OPENAUNT_OPTIONS` to `--lookup`.
- In a merge request it scans the target branch first, and only findings that this does not have, at or above `OPENAUNT_FAIL_ON` (default `critical`), fail the job. If that scan fails, all findings count.
- Findings are written as a Code Quality report, which merge requests show on every tier, as SAST and dependency scanning reports, which need GitLab Ultimate to be shown, and as an HTML page. The dependency report is there only with a look-up.
- A merge request can change the job as well. The comments in the file say how to enforce it.

## The editor extension

`ide/vscode/` has an extension for Visual Studio Code. It runs the `openaunt` that you installed and shows the findings in the Problems panel: a secrets scan, the scanners without the OSV.dev lookup, and a review of your uncommitted changes with the model, which asks for confirmation the first time in each repository. It refuses to run a program that is located inside an opened folder or the repository around it, so that a repository cannot choose what runs.

It has not been run in a real editor yet, only in tests with a stand-in on Windows. It is not packaged or published. How to install and try it, and its limits, are in [`ide/vscode/README.md`](ide/vscode/README.md).

## How a review works

1. Plan: if there is more than one batch of files, the model reads the whole diff and lists possible cross-file problems. A `--full` review skips this when the files are over 200 KB in total.
2. Review: files are reviewed in batches of at most five files and 250 KB of diff, up to six batches at a time.
3. Verify: a second pass checks each finding against the code and drops the ones it cannot confirm.

The model has three read-only tools: read a file, search file contents, and list files. They only reach files in the repository that git tracks or would track.

## Exit codes

Of a review or a secrets scan:

| Code | Meaning |
| --- | --- |
| 0 | No finding at or above `--fail-on` |
| 1 | At least one finding at or above `--fail-on` |
| 2 | The review could not run, or part of it failed |

If part of the review failed and there is also a finding at or above `--fail-on`, the exit code is 1.

Of the other commands:

| Command | 0 | 1 | 2 |
| --- | --- | --- | --- |
| `openaunt scan` | No finding at or above `--fail-on` | At least one, and with `--baseline` one that it does not have | A scanner failed or a part could not be read, whatever was found |
| `openaunt image` | No finding at or above `--fail-on`, or only a list of packages | At least one | The file could not be read completely, or packages of its distribution could not be checked, whatever was found |
| `openaunt fix` | A fix or advice for each chosen finding | Some have no usable fix | Something failed, or the report was incomplete |
| `openaunt advisories update` | Everything was updated, except for a few single records at most. A notice has their number, and the next update asks for them again | | Some part was not updated. Its earlier data stays |

## Limits

- 50 files per review, or 200 files and 1.5 MB in total with `--full`, and 200 KB of diff per file. Anything over is listed as skipped.
- Deleted, binary and unreadable files, submodules, lockfiles and generated files (`.min.js`, `.min.css`, `.map`, `.snap`) are skipped and listed. So are conflicted files, but only with `--staged`.
- With `--staged`, the model's tools read the working tree, so line numbers can be off if a staged file also has unstaged edits. The same goes for `--full` and files with uncommitted edits.

What has not been verified, and what does not exist:

- Before the application got its present name, its tests ran on Linux, macOS and Windows with Python 3.12, and on Linux with Python 3.11. What came with the new name and since has been tested on Windows only, with Python 3.12 and once with 3.11. Python 3.13 has not been verified. Apart from the tests, the dashboard has been used on Windows only.
- The GitHub Action in its Python form has only run under the earlier name, on small pull requests to this repository, on `ubuntu-24.04`. It has not run under the new name. `ubuntu-latest` has a newer Python than it accepts.
- No provider of models other than Claude has been tried, and no real Ollama model, only stand-ins. How good the suggestions of `openaunt fix` are is not known.
- The GitLab job has not been run on GitLab. Its reports were checked against GitLab's published schemas and rules.
- `openaunt image` has been tried on eight public images, but not on a file that Docker itself wrote. It stops after 10 minutes, at 500 layers, 3 million files or 16 GB in one layer, and says so.
- The data flow of static analysis covers Python only, and HTML templates are not analysed. See [how often it was right](#evidence-of-static-analysis).
- The editor extension has not been run in a real editor.
- No real domain discovery has been run.
- Signing in to GitHub has been tested in the Python dashboard only with a stand-in for GitHub.
- Triage and the security audit have been run with the real model only outside the dashboard, on small samples with planted weaknesses. In the dashboard they have been tested with a stand-in for the model.
- The dashboard has not been tested in Firefox or Safari, or with a screen reader. How GitHub shows a pre-filled issue has not been tried.
- There is no active security testing: nothing sends attacks, guesses credentials or exploits a weakness.
- The dashboard is for one user on one computer.

## Development

```sh
python -m pip install -e .
python -m unittest discover -s tests
```

The tests need no API key. Where a test needs a provider of models or GitHub, it uses a local stand-in. The whole suite can take more than half an hour; `-p test_cvss.py` runs one file.

- `openaunt/cli.py`: the command line. `gitdiff.py` collects the changes, `review.py` runs the review, `tools.py` has what the model may read, `secretscan.py`, `sarif.py` and `github.py` the secrets scan, the SARIF output and the pull request comments.
- `openaunt/llm.py` and `chat.py`: the providers of models. `legacy.py`: the names from before the application was renamed, which still work.
- `openaunt/scanners/`: the scanners that work without the model.
- `openaunt/advisories.py`, `baseline.py`, `vex.py`, `gitlab.py`, `htmlreport.py`, `fix.py`: the local advisory database, the comparison with an earlier scan, the decisions about vulnerabilities, the reports for GitLab and as HTML, and the suggested fixes.
- `openaunt/audit.py`, `triage.py`, `dast.py`, `recon.py`, `coverage.py`, `cvss.py`, `assessment.py`: the security audit, the triage, the web checks, the discovery, the coverage reports, the CVSS scores and the assessment reports.
- `openaunt/ui/`: the dashboard. `server.py` starts with a description of its API, and `public/` has the page.
- `action.yml` and `action/`: the GitHub Action and its pinned packages. `ci/gitlab.yml`: the job for GitLab. `ide/vscode/`: the editor extension, with its own tests. `tests/`: the tests of the tool.

## Renamed from OpenCAnt

The tool was called OpenCAnt, its command and Python package `opencant`, and its repository `GeneralSubhra/codecant`. They are now OpenAunt, `openaunt` and `GeneralSubhra/openaunt`. Everything that the tool writes and shows has the new name, with one exception: the web check still calls itself `opencant-passive-check`. The rule ids of the scanners, such as `OC-AP-PY-001`, did not change.

This keeps working without any action. Where both names are there, the new one counts:

- The command `opencant` and `python -m opencant`, such as in git hooks.
- The environment variables that start with `OPENCANT_`. One under the new name counts also when it is empty.
- Your data. The first start of the dashboard copies the old data directory, `%APPDATA%\opencant` or `~/.config/opencant`, to the new one and says so. The old one stays as a backup, and what the old version still writes there is not taken over, so stop a dashboard of the old version first. If the copy fails, the old one is still used. With `OPENAUNT_HOME` or `OPENCANT_HOME` set, nothing is copied.
- The folder `.opencant/` in a repository, as long as there is no `.openaunt/`. The two are never mixed. When you save rules or learnings in the dashboard, it writes both files to `.openaunt/` and leaves the old folder as it is.
- The markers `opencant:allow-secret` and `opencant:ignore` in code.
- The comments of earlier runs on open pull requests: they are updated and not posted again.
- Verified sites. A DNS record at `_opencant-verify.<domain>` or a file at `/.well-known/opencant-verify.txt` still counts, also when it is looked for again after 30 days, and for a domain discovery. New sites are told the new names.
- Scripts that send the token of the dashboard as `X-OpenCAnt-Token`, what the browser remembers of the dashboard, and the `opencant.*` settings of the editor extension.

Three things you have to do yourself, if they apply to you:

1. Change `uses: GeneralSubhra/codecant@…` in your workflows to `GeneralSubhra/openaunt`. GitHub does not redirect it, so those workflows fail until then.
2. Rename `.opencant/` to `.openaunt/` and the markers in your code when it is convenient. A later version can drop the old names.
3. If a firewall lets the web check through by its name, allow `openaunt-passive-check` as well. A later version will use that name.

The rule ids in SARIF files now start with `openaunt/` instead of `opencant/`, so change filters that name them.

GitHub does not carry code-scanning alerts over that were uploaded under the old name of the tool: they are listed as those of another tool, and alerts that you dismissed there come back as new ones.

## License

[MIT](LICENSE)
