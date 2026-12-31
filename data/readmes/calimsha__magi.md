<p>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/images/banner-light.svg">
  <img src="docs/images/banner-dark.svg" alt="MAGI, an AI pentest harness. A run as a line: scan, lead, exploit, review, report. Before the exploit it asks: may I?" width="100%">
</picture>
</p>

MAGI runs security tests with AI models. You give it a scope and a goal. It scans the targets, investigates what looks vulnerable, and writes a report. It asks you before risky steps.

It covers pentests, external surfaces, red teams, source code audits, OSINT, bug bounties and CTF labs. It is experimental. It runs on your own Linux machine with your own API keys, which means the bill is yours too.

<img src="docs/images/overview.webp" alt="The Overview of a run: two questions waiting, two sessions at work, the worst findings" width="100%">

<sub>A run against an invented company.</sub>

## Install

You need:

- Linux on x86-64, with systemd. WSL2 should work too: it is tested with the WSL kernel, but not on Windows itself.
- [Docker Engine](https://docs.docker.com/engine/install/), installed inside WSL2 if you use that. Docker Desktop does not work.
- [uv](https://docs.astral.sh/uv/)
- [Exegol](https://docs.exegol.com/workstation/install) with one image. MAGI runs its commands in Exegol containers.
- About 200 GB of disk, as Exegol recommends
- Access to a model. MAGI runs its model sessions in [pi](https://pi.dev), so you can use any of [pi's providers](https://pi.dev/docs/latest/providers), with an API key or a login. A model server of your own works too.

```bash
git clone https://github.com/calimsha/magi.git
cd magi
./start.sh --build
```

The first time, it creates `.env` and stops. If your provider has a line in that file, put your API key there. Then run it again:

```bash
./start.sh --build
```

If your provider has no line in `.env`, [add it in pi](docs/models.md#credentials) now.

Open <http://127.0.0.1:8781> and log in with the `MAGI_WEB_TOKEN` from `.env`.

MAGI starts without a model. Follow [step 6 of the installation guide](docs/install.md#6-name-a-model-and-test-it) to add two. Take them from different vendors, because one reviews the findings of the other.

## The first engagement

1. Under **Needs you**, press **New engagement**.
2. Choose **Flag hunt** and **A lab**. Enter a name and the scope, for example `host 10.10.11.5`.
3. If the lab needs a VPN, add its file now. MAGI reads it when it creates the container.
4. Press **Create engagement**, then **Start**.

The **Overview** shows what MAGI is doing and what it needs from you. When the run ends, the documents are under **Findings**, **Report**.

[docs/walkthrough.md](docs/walkthrough.md) describes a complete run.

## What happens in a run

1. MAGI scans the targets. It lists open ports and web inputs, and sends each input a few test values. No model is involved.
2. It starts model sessions to test what the scans found. Each session works on one target, with a terminal in a container made for this engagement.
3. Before a risky step, such as a mass delete or the use of a password it found, it holds the command back and asks you. Other work goes on.
4. A model from another vendor reviews each finding. It can accept it, send it back or reject it.
5. MAGI writes the report and a list of what it did not test.

You can stop a run at any time and continue it later.

## Modes

| Mode | Risky steps | Use it for |
|---|---|---|
| `supervised` | MAGI asks you | real targets |
| `auto` | mostly refused; the run pauses when only you can decide | unattended runs |
| `ctf` | mostly approved | labs you can throw away |

Labs start in `ctf`, everything else in `supervised`.

## Limits

- Test only systems you have permission to test. MAGI cannot check that your scope is right.
- MAGI does not recognize every risky step. Code catches bursts of requests, mass deletes, the first use of a password it found, and hosts outside the scope. On the target of a client or a bug bounty program it also catches the changes, deletions and restarts it can read from a command. It does not see what a script does by itself, or what a `POST` changes. There, the model has to ask.
- MAGI reads each command before it runs and refuses hosts outside the scope. It does not see an address that is encoded, or computed while the command runs.
- To block such traffic, put a gateway in front of the container. A new engagement for a client or a bug bounty program starts with one. For any other, set `pod.gateway: enforce`. The gateway is tested with WireGuard and OpenVPN in a lab, not yet in a client network.
- The output of the tools goes to your model provider, including passwords a target reveals. You can use a model server of your own instead.
- Models make mistakes, including during review. Check the findings before you send the report to anyone.
- MAGI is made for one user.
- No benchmark results are published.

[docs/security.md](docs/security.md) lists every guarantee and its limits. Read it before you test anything but a lab.

## Questions

**Why is it called MAGI?** After the MAGI in Neon Genesis Evangelion, three computers that decide by vote. The first version had three runners, and each got one of their names. One runner is left. The name stayed.

**Does it replace a pentester?** No. You write the scope, answer its questions and check its findings. That only works if you could do the test yourself.

**Can I trust the findings?** Not blindly. In an early version, two findings passed review and then failed against the running application. Today a model from another vendor reviews them, because models from the same vendor share blind spots. High and critical findings get a second review if you have a third vendor. The last check is still yours.

**Why not one agent with a shell?** That is the obvious design, and it needs far less code. It also leaves one model to decide what is in scope, what runs next and when it is done. In MAGI, code decides that, or you do. Models get a fixed set of tools. They can ask for more, but they cannot approve their own request.

**Why do the scans run without a model?** A model can run nmap. You then pay it to wait, and the scan is lost if its session ends early. Starting a scan and waiting for it takes no judgement, so code does it.

**Why read commands instead of using a firewall?** A firewall is the tidy answer, but it only sees addresses, and one address often serves several customers. MAGI reads what a command is about to contact, so it can decide by name and say why it refuses. It misses what the command does not say. That is what the gateway is for.

**What if a model refuses?** MAGI gives that target to a model from another vendor. If there is none, it asks you.

**It runs in Docker, so why not on a Mac?** Most of it does, but the part that creates the containers runs on the machine itself. On a Mac it cannot reach Docker, which lives in a virtual machine there. A run's database would also sit in a folder shared with that virtual machine, which [can damage it](https://github.com/docker/desktop-feedback/issues/765). An x86-64 Linux virtual machine on the Mac should work, but that is untested.

**What does it cost?** That depends on the models and the targets. One day with an early version came to about $680 at list price, most of it on one model. Now you choose a model for each role, so most of the work can go to a cheap one. There is no spending limit by default, so set one.

**Is the code written by AI?** Mostly, with coding agents. My part is to understand what it does, look at how it fails, and decide which claims I make about it.

The [decision records](docs/adr/README.md) explain the design in detail.

## Documentation

| Document | Contents |
|---|---|
| [install.md](docs/install.md) | Installation, updates, common problems |
| [walkthrough.md](docs/walkthrough.md) | One run from start to finish |
| [operating.md](docs/operating.md) | Daily use, commands, troubleshooting |
| [engagement-files.md](docs/engagement-files.md) | Scope, VPN, test accounts |
| [models.md](docs/models.md) | Models, roles, cost |
| [provisioning.md](docs/provisioning.md) | Extra tools for the containers |
| [overview.md](docs/overview.md) | How a run works |
| [security.md](docs/security.md) | Guarantees and limits |
| [architecture.md](docs/architecture.md) | How it is built |
| [GLOSSARY.md](GLOSSARY.md) | Terms |

## Contributing

I maintain MAGI alone, so support comes when I have time and not before. Open an issue before you send a pull request, see [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities in private, see [SECURITY.md](SECURITY.md).

## License

[AGPL-3.0-or-later](LICENSE). [NOTICE](NOTICE) lists the works the method texts refer to.
