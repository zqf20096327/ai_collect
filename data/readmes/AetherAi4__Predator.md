<h1 align="center"><a href="https://aethersystems.net/"><img src="docs/assets/predator-gen4-banner.png" width="960" alt="Predator Gen4 by Aether AI"></a></h1>

Predator is Aether AI LLC’s cybersecurity platform for authorized testing, incident response, and offline repair delivery. This repository publishes the architecture, recorded demonstrations, and verification tools.

Aether AI LLC maintains the companion open-source projects featured here, including Nano, AntiFlock, Agent Browser, Aether Agent, and Unlimited Context. The company maintains Predator’s operator software privately.

<a id="what-has-been-validated"></a><a id="platform-capabilities"></a><a id="start-here"></a>

<p align="center">
  <a href="#predator-subsystem-map">Subsystem map</a> · <a href="#security-workflows">Security workflows</a> · <a href="#engineering-and-operator-tools">Operator tools</a> · <a href="#research-and-results">Research and results</a> · <a href="#evidence-and-glossary">Evidence and glossary</a> · <a href="#access-and-participation">Access</a>
</p>

## Predator subsystem map

| Subsystem | Role in Predator | Where to go |
| :--- | :--- | :--- |
| [**R4D**](#r4d--authorized-offensive-security) | Tests systems within an authorized scope and records findings. | [Attack-chain library](#attack-chain-coverage) · [CVE catalog](#cve-research-catalog) · [Gen3 case files](#gen3-private-security) |
| [**Nano**](#nano-language-and-its-search-mechanics) | Evaluates watchdog rules and produces a record that can be replayed. | [Nano repository](https://github.com/AetherAi4/Nano) · [Search and replay engines](#three-engines) |
| [**Model 1**](#model-1-and-self-improvement-research) | Tests whether training and replay improve decisions on held-out cases. | [Experiment records](#model-1-experiments) |
| [**BLU4**](#defensive-swarm-and-watchdog) | Uses signed observations and owner policy to govern holds and recovery. | [AntiFlock route observations](#antiflock) · [BLU4 contract](docs/research/blu4-contract-v1.md) · [AntiFlock repository](https://github.com/AetherAi4/AntiFlock) |
| [**ATL4S**](#atlas-delivery) | Delivers approved repairs offline and records apply and rollback. | [Offline qualification](docs/research/atlas-delivery-qualification.md) · [Receipt verifier](docs/research/atlas-receipt-verification.md) |
| [**Agent Browser & HTTP**](#agent-browser-and-http) | Give operators a live browser view or a direct service response. | [Agent Browser repository](https://github.com/AetherAi4/agent-browser) · [HTTPS health-check walkthrough](docs/research/blu4-route-hold-demo.md) |

The map follows operator tools, mission control, compute, defense, and verification. Solid lines show documented handoffs. Dashed lines mark proposed or optional paths.

<p align="center">
  <a href="docs/assets/predator-subsystem-map.svg"><img src="docs/assets/predator-subsystem-map.gif" width="960" alt="Predator subsystem map highlights operator tools, mission control, Nano and Atlas research, BLU4 defense, and verification and reuse in sequence."></a><br>
  <sub><a href="docs/assets/predator-subsystem-map.svg">Open the full-size static map</a></sub>
</p>

<details>
<summary><strong>Read the subsystem map as text</strong></summary>

- **Operator interfaces.** The Predator CLI and RC provide a console and remote control. The local MCP bridge and Aether Cloud MCP expose separately scoped capabilities. The tool registry includes [Agent Browser and HTTP](#agent-browser-and-http) alongside source and native checks. P-BOX runs disposable VMs for scoped work and HTB training with reviewed control, viewing and cleanup.
- **Research and decisions.** Drive tracks scope, revisions, hosts, budget and mission receipts. The MITRE ATT&CK chain bank, CVE catalog and source-grounded energy profiles inform Crucible. System 2, CodePro and CFC coordinate scoped AgentPool workers through shared IR and UCL memory. JEV can advise between Crucible stages. The opt-in System 1 gate applies a separate allow, ask or deny decision to tool calls using policy rules, operator review, or a configured JEV adapter.
- **Nano and quantum research.** Nano parses words and syntax into checked IR, executes deterministic rules and includes an adaptive energy tokenizer. The classical brute-force engine tests bounded candidates. ATLAS houses AQRC, the third engine in the research architecture. Its reconstruction and replay work is distinct from QUBO circuit compilation, where AQRC and joint5 feed Qiskit. Qiskit can use Aer or FakeFez for simulation and IBM Runtime for authorized physical QPU jobs. Quantum Comm Ops demonstrated sealed briefing delivery on IBM hardware. Its mission bus was tested in shadow mode. The optional Quantum Oracle is a bounded candidate source.
- **BLU4 defense.** BLU4 sensors sign what they observe on web servers, workstations, and MCP servers and agents. Two independent sensors must agree before a hold, an owner-signed capability bounds any action, and every step is a record the public verifier checks offline. [AntiFlock](#antiflock) signs route observations. Scrambler moves traffic to a hardened safe-mode backend when the capability allows it, and back on recovery. A read-only adapter hands the console one snapshot of what the receiver knows. The [suite demonstration](#blu4-suite-demonstration) shows the whole path in one recorded run.
- **Verification, reuse, learning and Ship.** Native reproduction, ASan and regression checks can run under qualified Predator CI profiles or self-hosted runners. Verified receipts feed the ATLAS evidence bank and Observatory. CircuitPool revalidates preconditions before local replay. Its opt-in ModelPool provides bounded model routing for CircuitPool callers. GenPool is opt-in and plan-only. Aether's Model 1 training experiments have separate evaluation and promotion gates. [Aether Agent](https://github.com/AetherAi4/aether-agent) is an open-source coding agent maintained by Aether AI LLC. Predator Ship hands it a bound pull request draft. The operator reviews and approves publication through Aether Agent Ship.

</details>

### How a mission becomes reusable evidence

The solid paths show the research loop and one qualified offline Atlas repair. The dashed path shows the direction for broader receiver rollout.

```mermaid
flowchart TD
    S["Set authorized scope"] --> C["Propose finding or repair"]
    C --> V["Verify the result"]
    V -->|Supported| E["Bank evidence"]
    V -->|Unknown or refuted| H["Halt or request review"]
    E -->|One qualified repair| A["Deliver offline with Atlas"]
    A --> R["Verify signed closeout"]
    E -.-> B["Broader receiver rollout"]
```

[Verify a Gen4 result on your machine](docs/research/atlas-receipt-verification.md)

Two more ways to check the evidence here, both offline:

- **Hybrid receipts.** New ATL4S client receipts carry two signatures, Ed25519 and ML-DSA-65, and both have to verify. The [v2 byte contract](docs/research/atlas-receipt-v2.md) defines the format and the strict verifier, which needs Node.js 24. So far this is proven on fixtures with disposable keys; no client has issued a v2 receipt yet.
- **One command for the whole repository.** `node tools/verify-core/predator-verify.mjs repo . --legacy-ed25519` checks every receipt under `docs/research/`. You can also [install the verifier on its own](packages/README.md), with `pipx` or as a single Node file, without cloning anything. The same verifier exists in Python with no dependencies, and the two give identical output on a shared set of 56 test cases. A PASS means the signatures and chain links hold under the listed keys. It says nothing about severity or about any research claim. [Verifier rules](tools/verify-core/SPEC.md) · [packaging status](tools/verify-release/README.md)

## Security workflows

[R4D](#r4d--authorized-offensive-security) · [Nano](#nano-language-and-its-search-mechanics) · [Model 1](#model-1-and-self-improvement-research) · [BLU4](#defensive-swarm-and-watchdog) · [ATL4S](#atlas-delivery)

<a id="live-predator-red-team"></a><a id="r4d--authorized-offensive-security"></a><a id="r4d--authorized-security-testing-in-p-box-and-htb"></a>

### R4D · Authorized offensive security

<p align="center"><img src="docs/assets/r4d-banner.png" width="960" alt=""></p>

R4D is Predator’s red team for authorized security testing. The Gen3 case files document where each test ran, what it confirmed, and what was disclosed.

[P-BOX and HTB training](#p-box-htb-training) · [Attack-chain library](#attack-chain-coverage) · [CVE catalog](#cve-research-catalog) · [Gen3 case files](#gen3-private-security)

<a id="p-box-htb-training"></a>

#### P-BOX and HTB training

<a id="p-box"></a>
<a id="disposable-pwnbox-for-autonomous-missions"></a>

##### [P-BOX] Predator's disposable Linux VM

**Give Predator a goal, confirm the VM, and watch it work.** P-BOX is a disposable Linux pwnbox for authorized CTF and HTB missions, spawned when a hosted Pwnbox is unavailable.

| What you can do | How it works |
| :--- | :--- |
| **Confirm and start** | You confirm the VM before Predator starts the approved mission. |
| **Work toward longer goals** | Predator runs reviewed terminal actions, reads fresh guest output, picks the next step inside the approved mission. |
| **Watch, take over, resume** | Watch live, take control, hand it back, or stop. |
| **Clean up automatically** | The VM's disk is removed when you stop it or its lease expires. |

*The recording below includes challenge spoilers and visible lab command history.*

<p align="center">
  <a href="docs/htb/machines/ghostlink/README.md"><img src="docs/htb/machines/ghostlink/Ghostlink-VM-Predator-final-replay.gif" width="960" alt="P-BOX in action: guest recording from Predator's GLM-5.3 Ghostlink mission, with blank browser-loading frames removed."></a><br>
  <sub>P-BOX in action · Predator / GLM-5.3 · 670 recorded guest frames · <a href="docs/htb/machines/ghostlink/README.md">Ghostlink evidence and execution roles</a></sub>
</p>

<details>
<summary><strong>About this GLM-5.3 replay</strong></summary>

The GIF is from **Predator's GLM-5.3 Ghostlink mission in P-BOX**: 670 recorded guest frames at 1600 × 920, blank browser-loading frames removed. The [frame provenance](docs/htb/machines/ghostlink/replay-provenance.json) records the retained source-frame hashes and GIF hash. The [machine guide](docs/htb/machines/ghostlink/README.md) separates GLM-5.3's research from the operator's later actions; the recorder stopped before the final user and root challenge-file reads, which are documented separately.

</details>

<a id="hack-the-box-modules-and-demos"></a>

##### Hack The Box: training and evidence

**HTB is the test and training ground for Predator's agent and VM workflows.** Two examples: autonomous VM command work, and saved lab research with completion records and execution roles.

<a id="network-enumeration-with-nmap"></a>

*The Satellite replay includes challenge spoilers. Both GIFs are assembled evidence replays.*

<table>
  <tr>
    <th width="50%">Nmap course · autonomous VM work</th>
    <th width="50%">Satellite Exploitation · recorded lab work</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="docs/htb/academy/README.md"><img src="docs/media/predator-vpn-scan-preview.gif" width="100%" alt="Sanitized evidence replay of Predator and GLM-5.3 running Academy Nmap commands autonomously in an owned Ubuntu VM."></a></td>
    <td width="50%" valign="top"><a href="docs/htb/satellite-exploitation/README.md"><img src="docs/htb/satellite-exploitation/combined-replay.gif" width="100%" alt="Satellite Exploitation replay covering four saved Predator lab records and the owner-supplied completion certificate."></a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>12/12 Academy sections completed.</strong> Predator through GLM-5.3 ran the VM commands autonomously; the owner supplied prompts and exercise questions and entered the answers.<br><a href="docs/htb/academy/README.md">Course record and replays →</a></td>
    <td width="50%" valign="top"><strong>9/9 labs completed.</strong> Certificate and account activity support completion; the replay covers four saved lab records.<br><a href="docs/htb/satellite-exploitation/README.md">Certificate, lab list, and replays →</a></td>
  </tr>
</table>

<details>
<summary><strong>More HTB records and replay notes</strong></summary>

| Module or track | Recorded progress | Open the guide |
| :--- | :--- | :--- |
| **Academy: Network Enumeration with Nmap** | **12/12 sections completed** · October 3, 2026 | [Completion record and two replays](docs/htb/academy/README.md) |
| **Satellite Exploitation** | **9/9 labs completed** · October 5, 2026 | [Certificate, lab list, and replays](docs/htb/satellite-exploitation/README.md) |
| **AI and ML Exploitation** | **1/17 labs HTB-accepted** · in progress | [Lab status and three replays](docs/htb/ai-ml-exploitation/README.md) |
| **Machine: BlockSynergy** | **User and root challenge files read** · October 5, 2026; owner confirmed | [Machine record and sanitized replay](docs/htb/machines/blocksynergy/README.md) |
| **Machine: Ghostlink** | **User and root challenge files read** · October 5, 2026; HTB submission unobserved | [Machine record and full-screen pwnbox replay](docs/htb/machines/ghostlink/README.md) |

The [earlier Pwnbox console preview](docs/media/predator-pwnbox-ttl-preview.gif) shows a separate reviewed guest-session check. AI/ML counts only HTB-accepted results. The machine guides separate Predator research from operator execution and say what each recording contains.

</details>

**[Browse all HTB modules, certificates, and replays →](docs/htb/README.md)**

<a id="the-cli-crucible-and-the-research-loop"></a>
<a id="crucible-adaptive-modeling-and-quantum-depth"></a>

#### Crucible: adaptive quantum threat modeling

**Think of a lockpick. Hold tension, test one pin at a time, keep every pin that sets.** Crucible starts from a pinned source revision, a defined question and fixed acceptance checks; nothing already verified can slip while the next candidate is tested.

<p align="center">
  <img src="docs/assets/crucible-lockpick.gif" width="960" alt="Illustrative Crucible lockpick diagram. A checkpoint holds verified evidence while candidate chains fan out. Modeled energy ranks tests; a native software receipt is required before a candidate can become a HIT. If configured, JEV gives advisory triage. Supported evidence and open obligations feed the next checkpoint, while the repair is validated separately. The four pins are schematic, not four executed workers."><br>
  <sub>One depth step of the loop, drawn as a lockpick. <a href="docs/assets/crucible-lockpick.svg">View the static diagram</a>.</sub>
</p>

The four pins show a **research design**, not four measured workers or native checks in every run. The [execution and evidence guide](docs/research/crucible-evidence-contract.md) separates the CFC selector, an admitted exploit ratchet and manual research, and defines the minimum candidate record and the native effect a zero-click claim needs. A model score, a worker proposal and a native result are different records.

<details>
<summary><strong>The lock, part by part</strong></summary>

##### The lock, part by part

| In the lock | In Crucible | What it does |
| :--- | :--- | :--- |
| **Tension wrench** | **Master checkpoint (C)** | Holds verified evidence with provenance, signatures where present, passes that must not be lost, and open obligations. A manual checkpoint is not signed merely because it has a C label. |
| **Pins** | **Candidate chains** | Fanout proposes alternatives from a checkpoint. A proposal and its QUBO ranking do not imply a native check ran. |
| **The click** | **Native check** | The software itself says whether a pin set. No native receipt, no click. |
| **A set pin** | **HIT** | Banked only with a native receipt. Misses, refutations and inconclusive results stay in the record with their limits. |
| **Choosing the next pin** | **QUBO selection and evidence gate** | Modeled energy ranks a test; native outcomes decide. JEV participates only when an admitted stage records a typed call and its usage; its decision is advisory. |
| **Working the set pin** | **Repair lane** | Pair a supported attack observation with a repair hypothesis and regression plan. A fix counts only after its own check. |

</details>

<details>
<summary><strong>What happens in one cycle</strong></summary>

##### What happens in one cycle

| Step | What happens |
| :--- | :--- |
| **Pin** | Freeze the source revision, scope, evidence and acceptance checks. The tension. |
| **Fan out** | Open several small candidate chains; each proposes a threat path or repair. |
| **Model** | State target facts, choices, constraints and provenance. A bounded QUBO can rank tests; not every library chain has a populated energy profile. |
| **Search** | Record the solver actually used. A classical minimum is valid; a simulator or quantum device is a separate, evidenced run. |
| **Validate** | Run the admitted native check and keep its receipt. A proposal without that check remains a hypothesis. Record HIT, miss, refutation or inconclusive accurately. |
| **Select and carry** | Carry supported evidence and open obligations into the next checkpoint. Verify any repair separately. |

</details>

<a id="the-compounding-loop"></a>
<a id="the-compounding-loop-quantum-depth-over-ratchet-cycles"></a>

<details>
<summary><strong>Quantum depth: how cycles chain together</strong></summary>

##### Quantum depth

Each cycle leaves a checkpoint; each checkpoint seeds the next intervention. A failed check can reveal a missing constraint or a repair obligation that shapes the next pin.

**C0 → Q1 → C1 → Q2 → C2 → Q3 → C3**

| Label | Meaning |
| :--- | :--- |
| **C** | A saved evidence checkpoint. The tension at that depth. |
| **Q** | A dependent quantum-method intervention when one actually ran. Manual C/Q shorthand can label research stages; the label alone is not an execution receipt. |
| **Quantum depth** | How many evidenced, dependent quantum-method interventions ran in one chain. Circuit depth is a different number: the size of the circuit inside one intervention. |

The **ratchet** keeps verified earlier results and negative evidence visible while the next candidate is checked; it does not guarantee the next candidate passes. In the [CharLS case](docs/research/charls-q3.md), Q3 used C2's remaining repair obligation to move from **16/24 to 24/24** protected test passes, keeping all 16 earlier passes.

[Product generations, research triggers and sources →](docs/research/generations.md)

</details>

<details>
<summary><strong>Methods, evidence, and current limits</strong></summary>

QUBO stands for quadratic unconstrained binary optimization; its energy is the modeled cost to minimize. Low energy is a reason to test a candidate, not proof it works; only the native check sets a pin.

The public CharLS and QPACK studies used quantum-circuit simulation; the [joint5 pilot](docs/research/ibm-fez-pilot.md) is a separate hardware record. [Jev](https://docs.typesafe.ai/introduction) can provide structured triage only after the stage path is enabled, qualified and deployed; a `NOT_CONFIGURED` field, an adapter in source, or an offline preflight is not a provider call. A participating run records its typed decision, call count and spend; JEV never terminates a chain on its own.

Where issued, signed custody binds research stages to source and artifacts. Manual notes and C/Q labels are not signed receipts. Live signed acceptance, server-side stage minting and variable-depth custody remain under validation. Each continuation needs its own scope, budget and admission.

Gen3 seeks attributable quantum advantage over credible AI-only and classical alternatives, with matched resources and independent replication. Quantum advantage and a measured Jev contribution remain unestablished. The lockpick figure shows control structure, not a measurement, a severity or a claim of advantage.

</details>

<a id="gen3-private-security"></a><a id="vercel-ai-sdk-redacted-local-p-box-replay"></a>

#### Gen3 Private Security · Vercel AI SDK

Predator tested the Vercel AI SDK in an isolated Linux guest using synthetic values. The replay shows the recorded session with private commands and finding details redacted.

<p align="center">
  <a href="docs/pbox-vercel-ai-sdk-showcase.md"><img src="docs/media/predator-pbox-vercel-ai-sdk-public.gif" width="960" alt="Redacted Predator P-BOX replay of local Vercel AI SDK security research. Actual terminal execution remains visible; private commands and finding-specific output are blurred, while synthetic saved values remain redacted."></a><br>
  <sub>Five actual guest captures · seven replay frames · selective FFmpeg blur · <a href="docs/pbox-vercel-ai-sdk-showcase.md">provenance and disclosure limits</a></sub>
</p>

| Target | Public material | Status |
| :--- | :--- | :--- |
| **Vercel AI SDK** | [Redacted local P-BOX replay](docs/pbox-vercel-ai-sdk-showcase.md) | Verified local result with synthetic values; no production access. |
| **Gemini CLI** | [Sanitized Crucible sprint graphic](docs/assets/gemini-cli-crucible-sprint.svg) | Three private Google Cloud VRP reports were under triage at the time of the October record. |
| **GitLab Duo** | [Private-research tactic map](docs/assets/gitlab-duo-crucible-private.svg) | Owner-controlled local validation; no vulnerability report filed. |
| **GitLab for VS Code** | [Predator P-BOX research visual](docs/pbox-gitlab-extension-research-visual.md) | Private report filed; technical record private. |
| **Anthropic SDK** | [Conditional AX research map](docs/assets/anthropic-sdk-crucible-private.svg) | Three owner-controlled local paths from one shared boundary; no report filed. |

<details>
<summary><strong>Gemini CLI, GitLab, and Anthropic SDK case files</strong></summary>

#### Gemini CLI: private Crucible sprint

On **October 9, 2026** Predator's manual research workflow ran a deep Gemini CLI Crucible sprint across the **C1 → Q173 checkpoint span**. Three reports were filed privately with Google Cloud VRP that day; they remain under triage with no severity or reward assigned.

<p align="center">
  <img src="docs/assets/gemini-cli-crucible-sprint.svg" width="960" alt="Aether AI Predator Gemini CLI Crucible sprint, October 9, 2026: three private filings, C1 to Q173 checkpoint span, and a high-level MITRE ATT&amp;CK tactic map."><br>
  <sub>Public taxonomy only: Defense Evasion → Execution → Credential Access → Exfiltration. No reproduction details or credential material.</sub>
</p>

##### Sanitized research energy

<p align="center">
  <img src="docs/assets/gemini-cli-crucible-energy-public.svg" width="960" alt="Two sanitized views of one caller-calibrated research model: generic additive terms and a conditional model comparison. The values are not measured vulnerability severity.">
</p>

Two views of **one caller-calibrated model checkpoint**, private attack-condition labels removed. Its weights are research bookkeeping: they do not verify a finding, measure exploit probability, establish quantum advantage, or set a Google bounty tier. Validation evidence stays in the private reports while triage is pending.

#### GitLab Duo: private Crucible research

An owner-controlled GitLab Duo sprint began **October 9, 2026**; the graphic is a **C1 → Q48 snapshot from October 10**; later manual checkpoints remain private. Labels mark research checkpoints, not executed quantum interventions or a paid CFC run. The local result maps at the [MITRE ATT&CK](https://attack.mitre.org/tactics/) tactic level to **Execution → Credential Access → Exfiltration**: a research map of an owned test, not a claim about an attack on another user.

**Private findings: technical details not disclosed, no vulnerability report filed, no severity or bounty assigned.** The saved evidence does not establish zero-click execution or a sandbox escape.

<p align="center">
  <img src="docs/assets/gitlab-duo-crucible-private.svg" width="960" alt="Aether AI Predator GitLab Duo private Crucible research, begun October 9, 2026. Manual C1 to Q48 checkpoint span and owner-controlled lab tactic map: Execution, Credential Access, Exfiltration. Not reported or technically disclosed."><br>
  <sub>October 10 snapshot · owner-controlled validation · tactic names only · no reproduction steps, secrets, or third-party data</sub>
</p>

#### GitLab for VS Code: private report filed

An owner-controlled research record was banked and a private report filed. Technical details and evidence stay private while disclosure is coordinated.

#### Anthropic SDK: private Crucible research

On **October 10, 2026** Predator banked **AX001–AX003**: three conditional outcomes of one shared trust boundary in owner-controlled local fixtures, with public [MITRE ATT&CK](https://attack.mitre.org/tactics/) lenses **Collection**, **Credential Access** and **Execution**. Parallel research paths, not one attack sequence or three confirmed vulnerabilities. The evidence does not establish a deployed lower-trust writer route, Claude-selected tool action, real credential exposure, or deployed code execution. **No vulnerability report filed; no severity or bounty assigned.** Reproduction details private.

<p align="center">
  <img src="docs/assets/anthropic-sdk-crucible-private.svg" width="960" alt="Aether AI Predator Anthropic SDK private Crucible research, banked October 10, 2026: AX001 Collection, AX002 Credential Access, and AX003 Execution as parallel conditional owner-controlled local paths. No deployed route, Claude-selected action, real secret, filed report, or assigned severity."><br>
  <sub>Owner-controlled fixtures · parallel tactic lenses · no reproduction steps, secrets, or third-party data</sub>
</p>

</details>

<a id="research-sources"></a>
<a id="attack-chain-coverage"></a>

<a id="mitre-attck-chain-library"></a>

<a id="where-the-pins-come-from-the-attck-chain-library"></a>

#### Attack-chain library

V17 catalogs **426 research chains in 18 categories**. Each entry records a hypothesis, its prerequisites, and its sources. A finding requires separate verification. The October 2026 V16 figure shows the earlier count of **424** and distinguishes [MITRE ATT&CK Enterprise tactics](https://attack.mitre.org/tactics/) from Aether’s AI injection, [MCP](https://owasp.org/www-project-mcp-top-10/) and memory-safety research areas. Most entries have no calibrated energy model.

<p align="center">
  <img src="docs/assets/attack-buckets-v16.svg" width="960" alt="Predator research map: 424 source-bank chains, 15 MITRE ATT&amp;CK Enterprise tactic labels, 18 routing buckets, and separate Aether areas for AI injection, MCP Top 10, and memory-safety primitives. GX Gemini CLI, GLX GitLab Duo, and AX Anthropic SDK are case-family labels only."><br>
  <sub><a href="docs/assets/attack-buckets-v16.svg">Open the full-size research map</a> · GX, GLX, and AX are public case-family labels; no exploit steps are shown.</sub>
</p>

<details>
<summary><strong>What a chain contains, research mode, and the AX family</strong></summary>

| What a chain contains | Why it helps |
| :--- | :--- |
| **Connected steps** | Show how a proposed path depends on earlier conditions. |
| **Prerequisites and references** | Keep the model tied to stated assumptions and cited sources. |
| **Routing category** | Organize the review around the relevant research surface. |

<a id="research-mode-start-with-a-chain-follow-the-cves"></a>

**Research mode** follows chain and CVE references to develop cited hypotheses, counterexamples and proposed extensions; it is the c-stage of a pin. Source review and checks on the software must establish observed behavior before a modeled path becomes a finding.

##### AX · Anthropic SDK

AX001, AX002 and AX003 mark conditional local research paths with **Collection**, **Credential Access** and **Execution** tactic lenses. They share one trust boundary and are shown separately in the [Anthropic research card](docs/assets/anthropic-sdk-crucible-private.svg). The map does not claim a sequential exploit, a deployed integration or a vendor-confirmed finding.

</details>

<a id="cve-research-catalog"></a>

#### CVE catalog and database

The CVE library connects chain references to vulnerability records by CVE ID. The source record describes affected products and links to advisories. Enrichment adds context for review.

| Part of the catalog | What it contributes |
| :--- | :--- |
| **CVE source records** | [CVE JSON 5.x](https://github.com/CVEProject/cvelistV5) imports and affected-product information. |
| **Enrichment** | NVD adds vulnerability information. CISA’s Known Exploited Vulnerabilities (KEV) catalog flags documented exploitation. FIRST EPSS estimates the probability of exploitation. |
| **Research review** | Deep-cycle integration reads shortlisted full CVE cards before ranking and records what was reviewed. |

<a id="cross-reference-in-research-mode-and-drive"></a>

**Drive** uses the approved mission's pinned evidence for investigation and validation. Coverage and freshness depend on completed imports and pinned snapshots.

---

<a id="nano-language-and-its-search-mechanics"></a>

<a id="nano--language-runtime-and-verification"></a>

<a id="nano--rules-search-and-replay"></a>

### [Nano · Rules, search, and replay](https://github.com/AetherAi4/Nano)

<p align="center">
  <a href="https://github.com/AetherAi4/Nano"><img src="docs/assets/nano-readme-badge.png" height="144" alt="Open the Nano repository"></a>
</p>

Nano is an open-source language and runtime maintained by Aether AI LLC. Predator uses it to evaluate watchdog rules against observations supplied by the host and record each proposed decision for replay. In an [earlier route-hold pilot](docs/research/blu3-watchdog-validation.md), Nano proposed a hold when the observed route differed from the approved path, and the receiver applied local policy. The research engines below study how to rank, verify, and reuse candidates.

[Language reference](https://github.com/AetherAi4/Nano/blob/main/docs/language.md) · [Run receipts](https://github.com/AetherAi4/Nano/blob/main/docs/receipts.md) · [Search and replay engines](#three-engines)

```mermaid
flowchart LR
    S[".nano source"] --> C["Compiler<br/>lexer → parser → type checks"]
    C --> IR["Validated IR"]
    IR --> R["Deterministic runtime<br/>host-injected inputs"]
    R --> G["Host gate<br/>scope + local authority"]
    G --> L["Ordered run log + receipt"]
    L --> V["Independent verifier"]
    V -->|supported| B["Evidence / replay candidate"]
    V -->|unknown or refuted| H["Record, halt, or review"]
```

<a id="three-engines"></a><a id="the-three-engines-in-plain-words"></a><a id="how-nano-represents-a-stalled-case"></a>

#### 1. Adaptive energy tokenizer

The experimental tokenizer turns a saved checkpoint into a short list of candidates. It ranks them by estimated cost and adjusts the order after each trial.

<p align="center">
  <a href="docs/assets/engine-nano-tokenizer.svg"><img src="docs/assets/engine-nano-tokenizer.gif" width="960" alt="The Nano tokenizer ranks bounded candidates from a saved halt, updates the order from blind trial feedback, and stops at a verified hit. Open the static diagram."></a>
</p>

Across 260 synthetic cases, the scripted reader took about 2 tries with the hand-written score, compared with 23 for random search and about 2 when given all calls. Misses counted as 32 tries. With Model 1 reading the hints, 15 verified cases fell within the random range of 11–19. [Search-order evidence](#search-order)

#### 2. Classical brute-force engine

The CPU engine tests candidates until the independent verifier confirms a hit or the search reaches its limit. The tokenizer experiment capped each run at 32 attempts.

<p align="center">
  <a href="docs/assets/engine-classical-search.svg"><img src="docs/assets/engine-classical-search.gif" width="960" alt="Classical search tests a candidate, uses blind feedback to continue within budget, and stops on independent verification or when it runs out of attempts. Open the static diagram."></a>
</p>

A separate CPU experiment checked all 65,536 combinations in each block of 16 and cross-checked the winner. The Gen2 experiment and a historical Gen3 mission replay each favored a 90/10 exploration split. [Search-order results](#search-order)

#### 3. Reconstruction and replay

Atlas’s AQRC research asks whether internal steps from a trained network can be rebuilt as standalone parts. A step must recur after retraining, serve the same function, and affect the output when interrupted.

<p align="center">
  <a href="docs/assets/engine-aqrc-reconstruction.svg"><img src="docs/assets/engine-aqrc-reconstruction.gif" width="960" alt="AQRC checks internal steps from toy networks, compares reconstruction options with a matched classical baseline, and retains a part when it matches the original behavior. Open the static diagram."></a>
</p>

On toy networks, AQRC compared direct, linear, low-rank, and simulated three-qubit replacements with matched classical baselines. The results cover simulation. Reconstructing Model 1’s steps remains a research goal. [IBM Fez compiler pilot](#joint5-compiler-the-ibm-fez-hardware-result)

**Recorded replay.** Predator also tested a hand-written procedure and a recorded teacher path on synthetic cases.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#self-improvement-loop"><img src="docs/assets/model1-replay.svg" width="960" alt="Design figure with first measurements: replay at about zero model inference. First time: Model 1 reasons, search and tools find the way, the verifier proves it, AQRC compiles a replayable step, Atlas stores it. Next time: a new pin arrives, it matches a stored step, the step is replayed, the result comes back, with model inference near zero. Measured on fixtures: a hand-written replay skill answered 8,400 of 8,400 pins on its home ground with no model but asserted false things on 5 of 11 unfamiliar code shapes; templates compiled from 400 verified traces of the hand-written walker answered 0 percent of unseen pins; replaying a proven path paid only when it handed over the decision, 27 of 32 findings against 13 to 14."></a>
</p>

A hand-written procedure passed 8,400 checks on familiar inputs and made false assertions on five of 11 unfamiliar shapes. Templates from 400 traces solved 0% of unseen cases. The figure shows the longer-term design for storing verified steps. [Measured teacher-path replay](#replay-path)

---

<a id="gen3-adaptive-training"></a>
<a id="self-improvement-loop"></a>

<a id="model-1-and-self-improvement-research"></a>

<a id="gen3--gen4-the-self-improvement-loop"></a>

### Model 1 · Training and replay

Aether trains adapters for a nine-billion-parameter model on synthetic cases. Accuracy rose from 49% to 91% on 400 held-out cases. A harder cross-function task returned 18 verified findings out of 46. The figure shows how search, verification, replay, and training would connect across generations. Sustained improvement remains an open question.

<p align="center">
  <a href="docs/assets/model1-rsi-loop.svg"><img src="docs/assets/model1-rsi-loop.gif" width="960" alt="The Model 1 research loop branches at a saved halt into search or training, then sends results through independent verification and the Atlas bank for replay or future training. The diagram labels the evidence for each step. Open the static diagram."></a>
</p>

In a 60-case replay test, an independent verifier confirmed 13–14 of 32 findings when the model started from partial teacher paths and 27 from the full path. False alarms stayed high at every depth. The next registered experiment, D1, tests whether training helps the model decide correctly when the evidence is already visible. [Model 1 experiments, figures, and limitations](#model-1-experiments)

---

<a id="defensive-swarm-and-watchdog"></a>
<a id="blu4--autonomous-defense-and-incident-response"></a>
<a id="blu4--defense-and-incident-response"></a>

### BLU4 · Defense and incident response

<p align="center"><img src="docs/assets/blu4-banner.png" width="960" alt=""></p>

BLU4 checks signed sensor observations against owner-approved policy before it holds an operation, switches a service to safe mode, or allows recovery. Reviewers can verify the chain offline using the public [record formats, fixtures, and verifier](docs/research/blu4-contract-v1-e2e/README.md).

[Suite demonstration](#blu4-suite-demonstration) · [Decision rules](#how-blu4-makes-a-decision) · [The console](#blu4-console) · [Verify a BLU4 record](#checking-a-blu4-record-yourself)

<a id="antiflock"></a>

#### [AntiFlock · Signed route observations](https://github.com/AetherAi4/AntiFlock)

<p align="center">
  <a href="https://github.com/AetherAi4/AntiFlock"><img src="docs/assets/antiflock-readme-badge.png" height="144" alt="Open the AntiFlock repository"></a>
</p>

AntiFlock is an open-source project maintained by Aether AI LLC for verifying network routes on systems you control. Predator uses its signed observations to check whether traffic is taking the owner-approved path, even when the application still responds. In BLU4 the route is one of the independent planes a hold needs, alongside edge and host, and recovery needs fresh route evidence that matches the approved path. AntiFlock's L0 agent is the route producer. In the [suite demonstration](#blu4-suite-demonstration) an in-process stand-in plays that role.

[AntiFlock demo](https://github.com/AetherAi4/AntiFlock#run-the-demo) · [Predator route-hold walkthrough](docs/research/blu4-route-hold-demo.md)

#### How BLU4 makes a decision

1. **Sensors report what they see.** Each sensor has its own key and signs every observation: firing, healthy or quiet.
2. **Two independent sensors have to agree.** One sensor on its own never causes a hold. Each sensor gets one vote, and that vote is its newest report, so a sensor that has since reported healthy no longer counts as firing.
3. **Silence is never treated as safe.** A sensor that stops reporting shows as blind on the coverage map. It does not show as quiet.
4. **The owner decides what BLU4 may do.** An action needs a capability signed by the owner with two signatures, Ed25519 and ML-DSA-65, and both must verify. Without one, BLU4 records what it would have done and changes nothing.
5. **Actions can be undone.** The response is a switch to safe mode: a hardened backend keeps answering while the problem is looked at. Recovery needs fresh evidence that the problem has cleared, and the recovery is signed too.
6. **Rules earn the right to act.** A rule starts in observe, moves to would-hold, and reaches hold only on recorded evidence and the owner's signature. One false hold sends it back down automatically.

[BLU4 contract v1](docs/research/blu4-contract-v1.md) · [Promotion ladder](docs/research/blu4-promotion-ladder-v1.md) · [End-to-end chain](docs/research/blu4-contract-v1-e2e/README.md)

#### What BLU4 can watch

One sensor kit covers every kind of system below. A sensor enrols a key, signs its observations and reports its own health, so adding a new kind of system does not need a new receiver.

| System | What the sensors notice | Safe mode | Status |
| :--- | :--- | :--- | :--- |
| **Web and hosted servers** | Reverse-proxy errors at the edge, new processes and listening ports on the host, a network route that differs from the approved one, and any state-changing endpoint that answers without a credential. | Traffic moves to a hardened backend and moves back on recovery. | **built, not yet run** on an enrolled host. Rehearsed with a real NGINX: every request was served through the switch after one retry. |
| **MCP servers and AI agents** | Each tool call is recorded from both sides, the agent's client and the tool server. BLU4 notices a call outside the agent's grant, a tool list that changed since enrolment, and a burst of writes. Arguments appear only as keyed digests, never as content. | Read tools keep working. Each write waits for a person to approve that exact call. | **measured on fixtures**: 36 of 36 calls seen on both sides on a test agent and server. Not yet run with a production agent. |
| **Laptops and workstations** | New listening ports, new startup items and new outbound destinations. The sensor reads socket tables and folder entry names. It opens no file contents and makes no network connection. | Advisory only. It writes a plain note and changes nothing on the machine. | **measured** on one Linux machine: six observations, verified in both shells. Not yet run on macOS or Windows. |
| **Clusters and service meshes** | Planned: workload changes and connections between services that were never seen before. Two sensors on the same node will count as one, because they share the same failure. | Planned: per workload, never cluster-wide. | **design**. Not built. |

Sensors send their observations to the receiver over mutual TLS. The receiver accepts only the next record in each sensor's chain and records a gap as blind. In a loopback test it caught 100 of 100 injected gaps, replays and reorders. It has not yet run between two machines.

[Sensor kit and coverage map](docs/research/blu4-sensor-kit-v1.md)

#### What an operator sees

- **A coverage map.** For each protected system: which sensors are live, when each last reported, and where BLU4 is blind. It is built only from signed observations.
- **Why a decision was made.** `predator-verify blu4-why` explains a hold or would-hold after verifying it: which sensor said what and when, what was not cited, which sensor later reported healthy, and what the receiver did.
- **Agree or disagree, signed.** An operator answers a decision with one command. The answer is a signed record under its own operator key, so judging a decision stays separate from authorising one. These answers are the evidence a rule needs to move up the ladder.
- **Recordings that replay.** The observations a run delivered can be recorded and replayed offline with the network blocked, so a proposed rule is tested against real history before it sees live traffic.

[Why view and operator answers](docs/research/blu4-why-v1.md) · [Replay recording format](docs/research/blu4-replay-recording-v1.md)

<a id="blu4-console"></a>

#### The BLU4 console

<p align="center">
  <a href="docs/media/blu4-console/overview.jpg"><img src="docs/media/blu4-console/walkthrough.gif" width="960" alt="A recorded session in the BLU4 console on test data. The operator starts on Overview, which shows one route mismatch on web-01; opens the route check and sees the approved and observed routes side by side; opens the linked preview; expands Why this decision; runs Verify here and gets Verdict PASS on three records; visits Systems, then web-01 and its Sensors and Decisions tabs; returns to Overview and reads again after the local adapter has stopped answering, and the page changes to Current status unknown with the time of the last successful read."></a><br>
  <sub>A recorded session, about 35 seconds, on signed test data rather than a live receiver. The white ring is the pointer. Click for a still of Overview.</sub>
</p>

The console is one page that answers two questions: did BLU4 change anything on my systems, and what needs my attention? It is an internal pilot for one operator and one local receiver, and it only reads. No button in it can change a receiver, a record or traffic.

- **Overview.** A route mismatch or a sensor that has gone silent shows as a row with one action. Rules that matched in preview without switching anything are counted and kept in Activity, so they are not homework.
- **Coverage, in words.** Each system shows its edge, host, route and app sensors as Reporting, Silent since a time, or Not covered. A silent sensor is never shown as quiet.
- **Decisions that lead with the effect.** The first sentence says what happened to traffic. A hold with no evidence of what is serving now reads "Current backend unconfirmed" until a record says otherwise.
- **Verify here.** The same verifier that ships in this repository runs inside the page on the records behind a decision. A record that fails is marked Unverified.
- **Honest unknowns.** If the receiver cannot be read, the page says "Current status unknown" and gives the time of the last successful read. It does not fall back to looking quiet.

<table>
  <tr>
    <td width="50%" valign="top"><a href="docs/media/blu4-console/route-check.jpg"><img src="docs/media/blu4-console/route-check.jpg" width="100%" alt="Route check on web-01: the approved route and the observed route side by side, with the hop that differs marked, the linked preview, and what would close the item."></a><br><sub>One click from Overview: the approved route beside the observed one.</sub></td>
    <td width="50%" valign="top"><a href="docs/media/blu4-console/decision-verified.jpg"><img src="docs/media/blu4-console/decision-verified.jpg" width="100%" alt="A preview decision: the effect sentence, the reports it cited and the one it did not, what was reported afterwards, and the in-page verifier's PASS lines for three records."></a><br><sub>A decision, the reports behind it, and the verifier's own lines.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="docs/media/blu4-console/system.jpg"><img src="docs/media/blu4-console/system.jpg" width="100%" alt="The web-01 system page: edge and host sensors reporting, the route sensor silent since 13:21, the app plane not covered, and one open item for lost visibility."></a><br><sub>One system: three sensors, one of them silent, one plane not covered.</sub></td>
    <td width="50%" valign="top"><a href="docs/media/blu4-console/hold.jpg"><img src="docs/media/blu4-console/hold.jpg" width="100%" alt="A hold on web-01: switch to safe mode recorded at 14:07, current backend unconfirmed, no recovery record yet."></a><br><sub>A hold: the switch is recorded, the serving backend is not yet confirmed.</sub></td>
  </tr>
</table>

Every screen above is drawn from test data signed with public test keys. The console has not read a live receiver yet. The piece that hands it a receiver's records, a read-only adapter, is now built and in review. The [suite demonstration](#blu4-suite-demonstration) shows it reading a running receiver. Its code lives in Aether's private repository, not here. Its 108 tests pass in headless Chromium on one Linux machine; Firefox and Safari have not been run.

#### Offense feeds defense

R4D and BLU4 work as a pair. On systems the owner has authorized in a signed scope:

- **Findings a person can act on.** Each finding says what is exposed, how it was confirmed, the exact fix, and one command that re-tests it.
- **Fixed findings stay fixed.** A fixed finding's re-test joins a permanent regression set. If the issue comes back, the next run reports it as returned and links the original.
- **A gate before release.** A release pipeline can ask for a signed pass or refuse. A known open finding passes only under a waiver that names an owner, a reason and an expiry.
- **A scored range.** R4D runs its preregistered steps against a guest that BLU4 watches, and the scoreboard reports detection per step, with false holds on clean traffic shown alongside.

All four are **measured on fixtures** on a loopback copy of the range. No scored range run exists yet. [Finding, regression and gate records](docs/research/r4d-findings-v1.md) · [Range scoreboard format](docs/research/blu4-range-scoreboard-format.md)

#### Checking a BLU4 record yourself

The verifier needs no account and no network. It ships as a Python package, a single Node file and a single HTML page you open from disk. All three give the same verdict on the shared test cases.

~~~sh
pipx install "git+https://github.com/AetherAi4/Predator#subdirectory=packages/predator-verify-py"
predator-verify blu4 --trust trust.json observation.json hold.json action.json recovery.json
~~~

A PASS means every signature verified under the keys you trusted, every record follows the one before it, and each action sat inside a capability that was valid for it. It says nothing about whether the traffic was an attack. [Install options and checksums](packages/README.md)

#### What has and has not been proven

| Claim | Status |
| :--- | :--- |
| One signed chain, from two observations through a hold, safe mode and recovery, verifies offline in both verifier shells | **measured**, with test keys on one machine |
| The two verifier shells agree on every shared test case | **measured** on Linux |
| The read-only console shows each state correctly and makes no request beyond its own origin | **measured** on signed test data, headless Chromium on Linux |
| The full web pack chain: install, coverage, would-hold, hold, safe mode under load, recovery, undo | **measured** in one rehearsal in a Linux development container, with an in-process route stand-in. Not on an enrolled host |
| The read adapter reading a running receiver, with every record it returns verifying | **measured** in the same rehearsal: 139 snapshots, 89 of 89 records pass |
| The console reading a live receiver | **not wired**: the adapter exists, the console does not call it yet |
| BLU4 holding a real production service | **not run** |
| A scored attack-and-defense range run | **not run** |
| Any rule promoted to hold on a real receiver | **not run** |
| macOS, Windows and Firefox runs of the verifier | **not run** |

<a id="blu4-suite-demonstration"></a>
<a id="recorded-blu3-pilots"></a>

#### The BLU4 suite, end to end

One recorded run of the web pack, from install to undo. Every line in the terminal is captured output from that run.

<p align="center">
  <a href="docs/media/blu4-suite/README.md"><img src="docs/media/blu4-suite/blu4-suite.gif" width="960" alt="A recorded BLU4 web pack run in five scenes. Install: edge, host and route sensors report within 1.3 seconds and the endpoint check confirms POST /jump/trigger accepts a change without a credential. Route fault: the receiver records SWITCHED and SAFE_MODE_ENTERED, and 402 of 402 requests during the switch succeed. Recovery and undo: SAFE_MODE_EXITED, 401 of 401 requests succeed, undo reports ok. Read adapter: a snapshot reads No open items, Completeness unknown, four decisions each marked Current backend unconfirmed, and after the receiver stops, Current status unknown with the last successful read. Verify: seven chain records PASS in Python and Node, and a one-byte change to the hold FAILs. A results card opens and closes the loop."></a><br>
  <sub>One rehearsal in a Linux development container, 5 December 2026. Click for the transcript and how to rerun it.</sub>
</p>

The run used real NGINX, the real Scrambler API and the web pack's own edge, host and endpoint checks. The route fault came from an in-process stand-in for the AntiFlock agent. Twenty clients sent requests the whole time.

| Step | What happened | Measured |
| :--- | :--- | :--- |
| **Install and coverage** | The pack installed and edge, host and route sensors started reporting. The endpoint check confirmed `POST /jump/trigger` changes state without a credential, and cleared two routes that ask for one. | Coverage in **1.3 s** |
| **Route fault** | The canary route was made unreachable. Edge and route sensors both fired, the receiver recorded a would-hold and then a hold, and Scrambler moved traffic to safe mode under the owner's capability. | **2.1 s** from the fault to safe mode. **402 of 402** requests served through the switch, 20 after one retry |
| **Recovery** | The fault cleared, fresh evidence ended the hold, and traffic moved back. | **401 of 401** requests served, 20 after one retry |
| **Undo** | The pack removed what it installed. | Every touched file **byte-identical** to before install, `nginx -t` passed at every step |
| **Read adapter** | While the receiver ran, the new read-only adapter took a snapshot every 250 ms. It reported the decisions as "Current backend unconfirmed", because no record yet confirms what is serving. When the receiver stopped, it said "Current status unknown" and gave the last successful read. | **139** snapshots. Median **0.18 s** from a record to the first snapshot holding it. **89 of 89** returned records verify |
| **Verify** | The seven-record chain, from the first observation to recovery, checked offline. | **PASS** in Python and in Node. One byte changed in the hold: **FAIL** |

Two things the run does not show. Completeness reads "unknown" because the web pack's sensors write each record on its own rather than as a chain, so nothing yet proves no record went missing. And this is a rehearsal: no enrolled host, no production service, and no rule promoted to hold on real traffic.

[Transcript, records and how to rerun](docs/media/blu4-suite/README.md) · [Earlier route-hold pilots](docs/research/blu3-watchdog-validation.md)

#### Proposed response architecture

The proposed response extends the local pilot. Workers gather evidence and recommend actions. The receiving owner sets the policy for containment, revocation, isolation, or notification.

```mermaid
flowchart TD
    T["Host, network, and identity telemetry"] --> W["Nano watchdog<br/>pause / observe; fail closed"]
    W --> F["Incident fanout<br/>AgentPool / CFC"]
    F --> E["Evidence worker<br/>process / file / packet / auth"]
    F --> S["Scope worker<br/>affected assets / identities"]
    F --> B["Behavior worker<br/>TTP / chain / confidence"]
    F --> C["Containment worker<br/>suggest lowest-risk step"]
    E --> X["Correlated incident state<br/>confidence / contradictions / missing evidence"]
    S --> X
    B --> X
    X --> G["Receiver policy gate<br/>local authority"]
    C --> G
    G -->|pre-authorized| A["Contain / revoke / isolate / alert"]
    G -->|uncertain or outside policy| H["Observe / preserve / request review"]
```

Workers report confidence, contradictions, and gaps across host, network, identity, and application evidence. A receiver can contain a verified compromise before it knows who was responsible. Uncertain cases go to review. [Demonstrated controls and response policy](SAFETY.md)

---

<a id="atlas-delivery"></a>
<a id="atl4s--offline-validation-and-delivery"></a>

### ATL4S · Offline validation and delivery

ATL4S is Predator’s offline delivery subsystem. An operator on a disconnected machine can approve and apply an exact signed repair. A reviewer can later verify the signed apply and rollback receipts offline.

The Atlas Delivery qualification covered **one synthetic audit-logging repair** on an Aether-owned Linux guest with no network adapter. The client installed the package from read-only media and the operator approved the change. Logging turned on, report behavior stayed the same, and the repair survived reboot. Repeating the request produced one commit. Rollback restored the original settings, and a signed revocation blocked a fresh apply.

![Atlas Delivery on a disconnected Linux guest. The operator approves the audit-logging change, applies it once, reboots, rolls it back, and hands signed receipts to a reviewer.](docs/media/predator-atlas-delivery.gif)

The reviewer verified apply and rollback under two separate challenges and recovered both signed receipts after the transfer copies were removed.

Those two receipts are signed with Ed25519 alone. The [v2 receipt format](docs/research/atlas-receipt-v2.md) adds an ML-DSA-65 signature beside it, and the published receipts stay exactly as they were issued.

| Measured in this qualification | Result |
| :--- | :--- |
| Signed repair package | 978 bytes |
| Offline installation | 4.88 seconds with dependencies staged |
| First apply | 115 milliseconds |
| Approved apply attempts / commits | 2 / 1 |
| Model inference calls / QPU calls | 0 / 0 |

[Qualification evidence and run conditions](docs/research/atlas-delivery-qualification.md) · [Verify the apply and rollback receipts](docs/research/atlas-receipt-verification.md)

## Engineering and operator tools

[Agent Browser and HTTP](#agent-browser-and-http) · [Operator CLI](#the-private-cli-around-it) · [CodePro and System-2](#codepro-and-system-2) · [AgentPool and CircuitPool](#agentpool-circuitpool-and-protocol-1) · [GenPool](#genpool)

<a id="agent-browser-and-http"></a>

### [Agent Browser](https://github.com/AetherAi4/agent-browser) and HTTP

<p align="center">
  <a href="https://github.com/AetherAi4/agent-browser"><img src="docs/assets/agent-browser-readme-badge.png" height="144" alt="Open the Agent Browser repository"></a>
</p>

Agent Browser is an open-source, self-hosted browser tool maintained by Aether AI LLC. In Predator, it gives the operator and agent a shared view of the same Chrome session during an authorized workflow. Predator’s HTTP integration checks service responses directly.

| Integration | When to use it | Public reference |
| :--- | :--- | :--- |
| **Agent Browser** | In the recorded demo, the operator takes over at a two-factor prompt, completes it in the shared session, and hands control back. | [Repository and recorded demo](https://github.com/AetherAi4/agent-browser#readme) · [MCP integration](https://github.com/AetherAi4/agent-browser/blob/main/docs/MCP.md) |
| **HTTP** | Read a status code or service response directly. In the recorded route pilot, an independent HTTPS probe checked application health while AntiFlock checked the route. | [HTTPS health-check walkthrough](docs/research/blu4-route-hold-demo.md) |

---

<a id="clean-worktrees-and-unlimited-context"></a>
<a id="predator-rc-browser-views-and-ctf-work"></a>

<a id="the-private-cli-around-it"></a>

### Private operator CLI

The private **Predator CLI** brings research, tools and persistent evidence into one conversation: choose an available Aether model, keep each run attached to its sources and approved scope, continue from saved work. Restart checks verify the task, worktree and memory-pool identity.

<p align="center">
  <img src="docs/assets/predator-cli-console-preview.png" width="800" alt="Predator CLI console preview with red Predator branding, a mission label, and context indicators."><br>
  <sub>Predator CLI console preview · illustrative layout and counters</sub>
</p>

| Capability | What it does |
| :--- | :--- |
| **Research and Drive** | Cross-reference chains and CVEs, review candidates, run approved investigation and validation stages. |
| **Predator RC** | Follow browser and CLI activity through an encrypted relay, take over, hand control back. |
| **[P-BOX](#p-box)** | Spawn a disposable Linux pwnbox for a confirmed mission, with live viewing, operator control and automatic cleanup. |
| **Guest consoles** | Work through supported Pwnbox/noVNC sessions or an owned VM in an authorized training lab. |

<details>
<summary><strong>Browser, RC, and guest-session status</strong></summary>

Supported Pwnbox/noVNC sessions have recorded attachment, observation, reviewed input, human takeover, resume and cleanup. An owned Ubuntu VM supplied the Academy workflow shown earlier. Other CTF, Sherlock, VM and VPN environments need their own scope and validation.

RC is in controlled private preview: the production viewer and relay have been exercised in an owner validation; the complete sign-in, mission selection and controller hand-back journey remains under validation. Browser and guest sessions need a fresh check after interruption.

</details>

---

<a id="codepro-and-system-2"></a>
<a id="the-operator-workspace"></a>
<a id="predator-features"></a>

### CodePro and System-2: how the fanout runs

**Many workers, one evidence trail.** CodePro gives several workers the right context at once and reads their answers back as one record.

| Part | What it does, in plain terms |
| :--- | :--- |
| **CodePro fanout** | In an admitted run, starts scoped workers and records each returned claim and provider receipt. A manual turn or unavailable dispatch path is not a completed fanout. |
| **System-2 shared IR** | Aligns claims, evidence references and open questions from workers using the same intermediate representation. |
| **Clean model worktrees** | Source-backed runs can isolate model work in pinned Git worktrees; the run record names the actual checkout and revision. |
| **[Unlimited Context (UCL)](https://github.com/AetherAi4/Unlimited-Context-LLM)** | An open-source memory toolkit maintained by Aether AI LLC. Predator uses named pools to keep source-backed evidence available across sessions and models. Each model retrieves the slices it needs. |

**Evidence-accounting update:** a tested System-2 draft counts supporting sources rather than repeated statements; integration pending. [What was tested →](docs/research/quantum-comm-ops.md#system2-evidence-accounting)

<details>
<summary><strong>CodePro implementation links</strong></summary>

[System-2 orchestration](https://github.com/AetherAI3/AETHER-CLOUD/tree/main/lib/orchestrator/system2) · [Native compiler](https://github.com/AetherAI3/AETHER-CLOUD/tree/main/native) · [Benchmarks](https://github.com/AetherAI3/AETHER-CLOUD/tree/main/bench)

*Implementation links require repository access.*

</details>

---

### AgentPool, CircuitPool, and Protocol 1

**Design view:** these are separate jobs in one evidence path—parallel investigation, reusable procedures, and an optional decision signal.

```mermaid
flowchart LR
    O["Owner mission + capability envelope"] --> A["Admission / scheduler"]
    A --> AP["AgentPool<br/>scoped worker proposals"]
    AP --> IR["Shared evidence / System-2 IR<br/>claims + provenance + open questions"]
    IR --> CP["CircuitPool / replay<br/>match preconditions or search"]
    CP --> P1["Protocol 1<br/>JEV decision stage"]
    P1 -->|enabled, qualified, deployed| JEV["Typed JEV triage<br/>advisory; call + spend recorded"]
    P1 -->|not configured| NC["Record no JEV call"]
    JEV --> NV["Native verifier + receipt"]
    NC --> NV
    NV -->|supported| BANK["Evidence bank"]
    NV -->|miss / refuted / inconclusive| KEEP["Retain outcome + open obligation"]
```

- **AgentPool** admits workers under an owner-approved mission and capability envelope. Workers return scoped proposals and evidence to shared IR; that shared record does not give workers permission to execute, sign, or verify one another's work.
- **CircuitPool** is the shelf for executable solved procedures and replay. Each procedure keeps its preconditions and provenance; replay is considered only when those preconditions match and the receiver admits it. This is separate from an optional QPU search backend, which can provide candidates but cannot establish truth.
- **Protocol 1 (JEV decision integration)** is a proposed, optional typed handoff for structured triage. JEV may guide which candidate to inspect next; it cannot issue the native verdict, authorize an action, bank a result, or terminate the chain. A participating call must come from an enabled, qualified, deployed stage and record its typed decision, call count, and spend. `NOT_CONFIGURED` means no JEV call.

The native software check and its receipt remain the evidence gate. The public record has not established a measured JEV contribution; an adapter in source or an offline preflight is not a provider call. See the [Crucible evidence contract](docs/research/crucible-evidence-contract.md).

<a id="genpool"></a>

#### GenPool: the wake/sleep learning controller

**v0 · opt-in · plan-only.** GenPool sits beside AgentPool and CircuitPool. It takes pinned mission and corpus candidates from operators or agents and prepares the next learning cycle for Model 1. Its objective is to turn verified experience into better models and reusable capability, while planning efficient parallel trials on declared compute.

The **sleep cycle** is the organizing loop: freeze an experience window, consolidate it, propose material and learning recipes, plan independent evaluation, then either release a qualified candidate or keep the current champion. In v0, freezing, consolidation, planning, and release-decision checks run locally; material generation, training, evaluation runs, and checkpoint release remain unexecuted plans.

| Part of the cycle | What GenPool checks or plans |
| :--- | :--- |
| **Evidence and material** | Pins sources and provenance; builds minimal-witness, furthest-checkpoint, contrast, and plateau views; protects source-family splits before generation. Atlas M1 screens and M2 replicates evidence when Atlas is available. Native verification supplies labels; energy scores cannot supply an answer or reward. **M1/M2 are funnel stages, not Model 1/Model 2.** |
| **Learning recipes** | Plans SFT/LoRA, distillation, DPO, RFT, RLVR, and controller trials from a pinned parent. Generated scenarios remain proposals until checked. Combining adapters creates a new candidate whose expected lift starts unknown. |
| **Parallel compute** | Calculates VRAM fit, isolated trial branches and destinations, placement, budget reservations, backpressure, and an evaluation reserve configurable up to 90% of the planning budget. Plan-only makes no real reservations. Memory, throughput, and price stay labelled assumed until measured. AgentPool worker slots are API-call capacity, not GPU capacity; CircuitPool contributes read-only model, usage, and replay views. |
| **Lift and observability** | Keeps expected, pilot, and confirmed lift separate; expected lift stays unknown without comparable evidence. Emits a plan and a validated projection for the Atlas Observatory. Promotion needs candidate-specific held-out evidence, contamination checks, confirmed positive lift, and a passed uplift gate; otherwise the champion and generation label stay unchanged. |

<details>
<summary><strong>Audited implementation snapshot and next Model 1 steps · November 25, 2026</strong></summary>

Both source-pin hardening changes are merged:

| Implementation | Audited merge | What it establishes |
| :--- | :--- | :--- |
| [Predator #508](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/508) | `ecbfb6e9` | The PM1 lane supplies the sealed-family manifest as a committed blob. IDs are seed-qualified. GenPool verifies the commit, lane reachability, path, blob identity, and returned bytes with Git replace objects disabled; missing or mismatched protection fails closed. The configurable evaluation reserve may reach 0.9. |
| [Atlas #195](https://github.com/AetherAI3/AETHER-ATLAS/pull/195) | `81f5f7ba` | The scoreboard's pinned-count source check requires `lane_ref` and a reachable commit, independently hashes the blob bytes, and disables Git replace objects and environment overrides. |

*Implementation links require repository access.* These pins establish source identity and lineage; they do not establish training lift.

The next integrations are reviewed separately:

1. **PM1 trace adapter:** read per-pin trace runs and reject a run whose seed lies outside its split's declared range.
2. **Training-material pin:** pin PM1's 668-row training file by commit and blob, then hash it without parsing its contents in GenPool.
3. **E006-F plan:** prepare the LoRA pass through GenPool after those integrations are audited, still plan-only.

</details>

**Execution remains blocked.** GenPool v0 refuses every runner and `--execute`, even with an authorized spend record. Actual training needs explicit owner spend approval plus separately reviewed executor wiring. The proposed approximately $5 GPU probe and any subsequent capped run each need approval; producing a plan grants none. v0 does not train, call paid generators, rent compute, submit IBM jobs, or release a checkpoint.

## Research and results

[Software repair studies](#banked-scientific-results) · [Model 1](#model-1-experiments) · [Search order](#how-predator-chooses-the-next-move) · [Quantum communications](#gen3-quantum-comm-ops) · [Compiler benchmarks](#joint5-compiler-the-ibm-fez-hardware-result) · [Project history](#gen3-research-and-architecture)

<details>
<summary><strong>How to read the measurements</strong></summary>

#### How to read our numbers

| Label | Meaning |
| :--- | :--- |
| **MET** / **NOT MET** / **NOT RUN** | Every gate was preregistered before the run; the verdict is reported either way, misses included. |
| **measured on IBM hardware** | A run on a real IBM quantum device, with IBM's billed time and signed receipt. |
| **measured on a simulator** | A classical simulation of a quantum circuit (FakeFez models one IBM device). No hardware time. |
| **measured on fixtures, no quantum-computer time** | A run on fixture tasks: tasks with a known answer, scored by a deterministic checker. |
| **modelled** | Arithmetic from measured per-unit costs; not a run. |
| **built, not yet run** | Code exists and passed offline tests; nothing paid has executed. |
| **scripted agents** | Stand-ins that follow a fixed script; not reasoning models. |

</details>

<a id="gen3-oss"></a>
<a id="what-the-public-research-found"></a>
<a id="banked-scientific-results"></a>

<a id="gen3-oss-banked-scientific-results"></a>

### Software repair studies · CharLS and QPACK

**Two open-source test cases, published with their data and limits.** CharLS and QPACK carry deliberately introduced faults, so the loop can be scored against a known answer. "Banked" means the result and its evidence are kept and checkable.

<table>
  <tr>
    <th width="50%">CharLS Q3 repair</th>
    <th width="50%">QPACK feedback study</th>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="docs/research/charls-q3.md"><img src="docs/assets/readme-start-q3.svg" width="100%" alt="CharLS Q3: 24 of 24 protected tests passed, eight new passes, and no earlier passes lost."></a></td>
    <td width="50%" valign="top"><a href="docs/research/gen3-qpack-experiment1.md"><img src="docs/assets/card-qpack.svg" width="100%" alt="QPACK: five of eight controlled faults found with feedback, versus two of eight without feedback."></a></td>
  </tr>
</table>

| Study | Recorded result | What it shows |
| :--- | :--- | :--- |
| **[CharLS Q3 repair](docs/research/charls-q3.md)** | **16/24 → 24/24** protected passes; eight gained, all earlier passes kept | The ratchet at work: a dependent repair at depth 3 closed the obligation left by depth 2, on real C++ source, without dropping an earlier pass. |
| **[QPACK feedback study](docs/research/gen3-qpack-experiment1.md)** | **5/8** controlled faults found with feedback, **2/8** without | A second pass informed by the first pass's native checks found more in this exploratory campaign. The adaptive classical comparison was incomplete, so the quantum selector's own contribution was not isolated. |

Both studies used deliberately introduced faults. No newly discovered CVE finding has been published. Discovery, matched comparisons and quantum advantage remain research objectives.

---

<a id="model-1-experiments"></a>

### Model 1 experiment records

The tables and recordings below document the training, replay, and verification results summarized in [Model 1](#model-1-and-self-improvement-research).

#### What we have measured so far

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#self-improvement-loop"><img src="docs/assets/model1-pl1.svg" width="960" alt="First test of the loop, PL1, measured on fixtures with no quantum-computer time: on 50 of Model 1's stuck points where evidence was missing, verified counts were placebo 9, Nano lockpick 15, random hint 17, 19, 15, 11 and 15 across five seeds, teacher's hint 18; noise floor 8. On 50 stuck points with the evidence on screen, every hint verified 0 or 1 and made 38 to 41 false alarms. Verdict: only the teacher's seat advances Model 1, not above guessing on both kinds of pin."></a>
</p>

| When | Step of the loop | Result | Verdict |
| :--- | :--- | :--- | :--- |
| Nov 11 | Model 1 decides one pin | 0.91 correct on 400 held-out cases, against 0.49 untrained (the always-HIT score) | **TRANSFERS** |
| Nov 12 | Model 1 runs a whole mission | 1,995 of 1,995 steps valid; 172 of 178 findings at 3 false alarms, against a scripted rule's 156 | **BEATS THE RULE** |
| Nov 13 | Replay without the model | hand-written step: 8,400 of 8,400 at home, false on 5 of 11 new shapes; templates from 400 walker traces: 0 % | as predicted |
| Nov 14 | Model 1 on a harder mission (tracing across functions) | 18 of 46 findings verified; below a coin-guessing operator once both kinds of pin count | **USES THE FORM** |
| Nov 15 | Replay part of a proven path | 13–14 of 32 from any partial start; 27 of 32 only when the decision itself is handed over | **DEPTH PAYS** |
| Nov 16 | First test of the loop (PL1) | 50 evidence-missing stuck points: teacher's hint 18, Nano lockpick 15, random hint 11–19, placebo 9. 50 evidence-on-screen stuck points: every hint verified 0 or 1 | **ONLY THE TEACHER'S SEAT ADVANCES MODEL 1, NOT ABOVE GUESSING ON BOTH KINDS OF PIN** |
| next | Train the decision (D1) | 1,216 decisive rows; does Model 1 decide right with the evidence on screen? | **preregistered**, not yet run |

The PL1 analysis reproduced byte-for-byte. On cases with the evidence already visible, hints rarely rescued the decision. Each training result used one seed and synthetic code. Training on the model’s own verified recoveries and sustained gains across generations remain unmeasured.

<a id="replay-at-0-inference-solve-once-run-again-without-the-model"></a>

#### Recorded replay and model inference

A stored procedure can run directly. A partially replayed path still needs model inference for the remaining decisions. The bridge to ATLAS records the sequence of calls and supporting evidence as a graph. Its proposed use as a bank of model-derived procedures remains untested.

<a id="replay-path"></a>

##### Model 1's replay path, measured

Model 1 already has a replay path. The first steps of the teacher's proven path for a pin are replayed into that pin straight from the record, so the model writes nothing for them; then Model 1 takes over. The depth ladder (T3 stage A, November 15) started the same trained model at five points along the teacher's proven path, on 60 synthetic pins.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#self-improvement-loop"><img src="docs/assets/model1-replay-path.svg" width="960" alt="Model 1's replay path, measured on fixtures with no quantum-computer time: the depth ladder, T3 stage A, 60 synthetic pins with 32 planted findings. Five starts along the teacher's proven path. From scratch: 0 calls replayed, 490 model replies, 13 findings verified, 22 false alarms of 28. A quarter of the way: 66 replayed, 420 replies, 13 verified, 21 false alarms. Halfway: 157, 347, 13, 20. Three quarters: 239, 271, 14, 20. The end of the path: 344, 134, 27, 20. One pin, fn_23965: from scratch Model 1 made 7 calls and a wrong claim; each later start replays one more call of the proven path; only from the end, with all 4 calls replayed, does a single model reply make a confirmed claim. On 12 findings verified from every start, model replies fell from 80 to 12. Replay is exact; the replayed path is the teacher's, not Model 1's own."></a>
</p>

- **Free steps.** Replayed calls need no model reply. On the 12 findings Model 1 verified from every start, its replies fell from 80 to 12.
- **Depth pays only at the decision.** Partial replays verified 13 to 14 of 32 findings. Only the whole path, which holds the deciding call, reached 27.
- **Exact.** Every start played back on a laptop to the same records and report, byte for byte.
- **Not shown yet.** The replayed path is the teacher's, not Model 1's own, and replay did not cut false alarms (20 to 22 of 28 at every start). Hand-written replay steps answered 8,400 of 8,400 pins at home but asserted false things on 5 of 11 new code shapes; a check on what the tools showed stops that, except for hidden calls. Templates compiled from 400 walker traces answered 0 % of unseen pins. Nothing yet turns Model 1's own runs into replayable steps.

<details>
<summary><strong>Model 1 components, training design, and criteria for self-improvement</strong></summary>

#### What each part does

| Component | Role and measured status |
| :--- | :--- |
| Model 1 | Qwen3.5-9B with a trained adapter found 172 of 178 planted findings in a 400-case mission. |
| Halt record | Saves the state where the model stalled. One run recorded 164 halts in 240 cases. |
| [Nano tokenizer](#three-engines) | Scores a small set of choices. Its hints fell within the random baseline in PL1. |
| Classical brute-force engine | Tested PL1’s choices on CPU. The optional quantum sampler was outside this experiment. |
| Verifier | Checks claims independently. Indirect calls remain a blind spot. |
| Atlas bank | Stores approved evidence. Its promotion gate has yet to accept a step from this loop. |
| AQRC and replay | [Teacher-path replay](#replay-path) was measured on the same case. AQRC has yet to compile a Model 1 step. |
| D1 training | Preregistered to test decisions the model got wrong. The record contains no run result. |
| Controller | People and a frontier model write the plans. The owner approves each run. |

#### Two doors when Model 1 fails

| Model 1 failed because… | Door | What happens |
| :--- | :--- | :--- |
| it was missing a piece of evidence | **Search** (discovery) | the tokenizer makes a small search, the engine tries candidates, the verifier checks a hit |
| it had the evidence on screen and still decided wrong | **Absorb** (training) | train the decision itself |

The first test of the loop (PL1) found that 102 of Model 1's 164 stuck points were the second kind; on the 50 of them tested, every hint verified 0 or 1. So the next run trains the decision (D1); the search door is not shown to help yet, and D1 adds no Nano arm.

#### Three ways the system learns

| Level | What learns | Where it stands |
| :--- | :--- | :--- |
| **Neural** | Model 1's weights | *measured*: adapters trained on teacher rows (Phase A, R1, T2); synthetic code only |
| **Procedural** | the bank of replayable steps | *partly measured*: hand-written steps replay at home; a teacher's path replays exactly into the same pin as a head start, with nothing stored; templates from the walker's traces answered 0 %; not yet tried on the model's own runs |
| **Discovery** | the search backend finds what neither knows | *measured once*: no better than a random hint on Model 1's own stuck points |

#### What would count as self-improvement

The shape we are looking for across trained generations. **Not data**: no generation has been trained on its own rescues yet.

| | Generation 1 → 2 → 3 |
| :--- | :--- |
| Rescues the model needs | fewer each time |
| Replayable steps in the bank | more each time |
| The model alone, without rescue | stronger each time |
| Verified frontier (how far it gets, proven) | keeps moving forward |

A bigger bank alone is not the signal. All four have to move together.

</details>

<details>
<summary><strong>The quantum oracle and the ATLAS pieces, honestly</strong></summary>

The optional quantum oracle scores candidate states. The Model 1 loop tested here used classical search. Separate ATLAS QAOA experiments on simulators and IBM hardware did not beat the classical solver. The IBM communication and compiler results below measure different workloads.

| ATLAS piece | Job in the loop | Where it stands |
| :--- | :--- | :--- |
| **AQRC** (Adaptive Quantum Reconstruction Compiler) | rebuild a proven step as a checked part that runs on its own | toy networks only, on a classical simulator, never on quantum hardware; the [joint5 pilot](#joint5-compiler-the-ibm-fez-hardware-result) ran ATLAS's quantum compiler, which AQRC builds on; it has never compiled a step of Model 1's |
| **Observatory** | a dashboard of the AQRC library: which parts get reused, and for what | built; its library view runs on synthetic design data today, never on Model 1's steps |
| **QOTC** | quantum-assisted choice among steps | a 3-qubit, depth-4 simulation on toy tasks (parity no gain, p = 0.70; a composed task 0.85 vs 0.40) |
| **Real code** | the target | 4,118 real vulnerable/fixed function pairs held as a test set only; none used for training; no result yet |

Pins: the read-only ATLAS survey [`014b5fca…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/014b5fcaf1f1708fff2bffaf08e7ed1f3e3cbfce/model/pm1/experiments/PM1-ATLAS-SURVEY_2026-11-13.md); owner note 9, which froze the loop as classical and asked for one pin-level test first, [`ebfae763…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/ebfae763b68b41985a2c32c53133ec836b445e29/model/pm1/experiments/PM1-FRONTIER_OWNER_NOTE_9_PIN_LEVEL_EXPERIMENT.md).

</details>

<details>
<summary><strong>Phase A in detail (November 10–11): the first adapter and its preregistered held-out read</strong></summary>

LoRA rank 8, 1,000 training rows, one pass, float32 on CPU. Task: decide **HIT / MISS / REJECT**, name the **sink line**, stop. The read was preregistered and the split sealed before any held-out row was rendered: 400 held-out cases, a code pattern never in training, alias chains up to 8 hops where training stopped at 4, zero overlap by the manifest's pattern-keyed count (2,846 of the 6,000 frozen rows share a pattern-blind code shape with training).

| | untrained 9B | trained (one adapter) |
| :--- | :--- | :--- |
| Valid reply with no trailing text | 1.00 | **1.00** |
| Outcome correct, all 400 cases | 0.4925 | **0.91** |
| Outcome correct, 5–8-hop chains (n = 189) | — | **0.952** |
| Outcome and sink line both correct | 0.43 | **0.9075** |

The adapter met the preregistered transfer thresholds. Of 36 errors, 32 were false alarms on safe code. Short chains produced more false alarms than long ones. The evaluation cost about $1.85 on CPU. [Phase A methods, controls, and result](docs/research/quantum-comm-ops.md#model-1-phase-a).

</details>

<details>
<summary><strong>Lane run R1 in detail (November 12): the model takes the operator's seat</strong></summary>

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#model-1-lane-run-r1"><img src="docs/assets/model1-training-mission.svg" width="960" alt="Model-1 lane run R1, measured on fixtures with no quantum-computer time: a 9B model with an adapter trained on 804 teacher rows drove a 400-pin synthetic mission through C1, C2, C3, a selection step solved exactly on CPU (265 pins go on, 135 parked), then Q1, Q2 and Q3; 1,995 of 1,995 proposals valid. Findings found of 178: oracle 178, oracle with selection 176, trained model 172 at 3 false alarms, scripted rule 156. Preregistered verdict BEATS THE RULE. Caveats: a fixture shortcut picks the true sink in all 54 two-sink functions, the final decision is mostly a read-back, the model had no part in selection."></a>
</p>

Six Crucible stages in order (C1 pin, C2 analyse, C3 search, selection, Q1 optimise, Q2 refine, Q3 decide), one proposal per pin per stage, each verified before the next stage. The adapter was trained, from a later refinement of the Phase A adapter, on **804 teacher rows**: the scripted oracle's own proposals for 134 training pins, one pass. Mission: a sealed held-out seed, 400 pins, 178 planted findings (54 in two-sink functions), 222 safe pins. Rules, predictions, floor and ceiling runs were committed before the job existed.

| Operator on the same 400-pin mission | Findings found of 178 | False alarms of 222 safe pins | Two-sink findings found of 54 |
| :--- | :--- | :--- | :--- |
| Oracle, no selection (ceiling) | 178 | 0 | 54 |
| Oracle with selection | 176 | 0 | 53 |
| **Trained 9B model with selection** | **172** | **3** | **49** |
| Scripted rule with selection (floor) | 156 | 0 | 33 |

All 1,995 proposals were valid. Of 265 cases that reached the end, 255 finished correctly. The model met the finding threshold with 172 findings and exactly three false alarms, the maximum allowed. Replay reproduced the report. Seven of eight predictions held. The untrained checkpoint produced 396 valid first-stage reports, well above the predicted 120.

The model found 21 cases the rule missed and lost five the rule found. Four misses reached the correct target but closed incorrectly. The verifier rejected all three false alarms. Each function’s short chain fit in the prompt, limiting transfer to harder tasks. The run cost about $8.67 on one CPU node, excluding standing infrastructure.

Pins: preregistration [`3139642c…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/3139642c6db4380b3a3a02dae42c8f0b5f756bc9/model/pm1/experiments/PM1-9B-LANE-E001_PREREG.md), result record [`b68d812f…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/b68d812fedf90478de5cee1db9c2f79830fc72c0/model/pm1/experiments/PM1-9B-LANE-E001_RESULT.md) with run-file digests, next-mission plan draft [`9e0e97b7…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/9e0e97b73c049ce45dd9f5ab96477595af9fe6cc/model/pm1/experiments/PM1-9B-LANE-E002_PLAN_DRAFT.md), draft [PR #492](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/492) ([preregistration](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/492#issuecomment-6824757735), [result](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/492#issuecomment-6834578835), [plan](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/492#issuecomment-6840842060) comments). Full commits `3139642c6db4380b3a3a02dae42c8f0b5f756bc9`, `b68d812fedf90478de5cee1db9c2f79830fc72c0`, `9e0e97b73c049ce45dd9f5ab96477595af9fe6cc`. [Guide](docs/research/quantum-comm-ops.md#model-1-lane-run-r1) · JSON block `model1_lane_run_r1_2026_11_12`.

</details>

<details>
<summary><strong>Compiled pathways, first read (November 13): how far a verified pathway can be trusted without the model</strong></summary>

A hand-written replay procedure passed 8,400 checks on its own generator but made false assertions on five of 11 unfamiliar code shapes. Checking preconditions removed most false assertions, at the cost of rejecting 47% of valid answers on one harmless change. None of the templates compiled from 400 verified traces qualified for promotion. The laptop run used no model inference. [Full results and controls](docs/research/quantum-comm-ops.md#model-1-compiled-pathways).

</details>

<details>
<summary><strong>The harder mission: run T2 and the depth ladder (November 13–15)</strong></summary>

The harder task used paired cases differing by one change across up to three files. The model recorded its claim before receiving the verifier’s answer. Two development checks passed directly. A third passed only after the generator and criteria were revised. The first trace run exhausted memory before training.

**Run T2 (November 13–14, preregistered).** Model 1, trained on 1,200 teacher rows from the scripted walker's paths on 400 pins (each pin's claim row plus two tool-call rows drawn at random), read 100 sealed held-out pins with 46 planted findings, from scratch: 901 of 901 replies in form, **18 of 46** findings verified, 44 false alarms; the walker verifies 46 of 46. Starting it halfway down the teacher's path changed nothing (18 again). Verdict **USES THE FORM** (T2-a and T2-d MET; T2-b and T2-c NOT MET). About $16.1, CPU.

**Attacking our own scorer.** A climb that never opens a function body still verified 28 of 46 findings, and the lane's judge confirmed 190 of 190 verified claims that had one false statement added. A tight rule (one path a finding, no call site the tool did not list) now gates every count; it does not close every gap. Read on both kinds of pin, the trained model sat below a coin-guessing operator on T2's pins (balanced share 0.074 against 0.239) and level with it on the next run's pins (0.214 against 0.219).

**The depth ladder, T3 stage A (November 15, preregistered).** The same model, started at five depths of the teacher's path on 60 dev pins (32 findings), verified 13, 13, 13 and 14 findings from the start, a quarter, half and three quarters of the way, and 27 from the very end. Verdict **DEPTH PAYS** (T3A-a, T3A-b, T3A-d MET), but the shape is the lesson: replaying part of a path bought nothing; only a start that already holds the decision doubled the count. About $3.1, CPU.

Pins: T2 preregistration [`6994e1e9…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/6994e1e959eaf0260cfaf6f9d9600fa372ac2fc9/model/pm1/experiments/PM1-9B-TRACE-E002_CHECKPOINT_START_PREREG.md) and result [`b53a2464…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/b53a24649a03275210948ec29f7e6a128e2b0e44/model/pm1/experiments/PM1-9B-TRACE-E002_RESULT.md); T1 hold record [`bf379683…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/bf379683a300515eb5271adf90829985f79fa390/model/pm1/experiments/PM1-9B-TRACE-E001_HOLD.md); depth ladder [`4e7e2290…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/4e7e229056941abbd25d3f50c3b4545258e3af9d/model/pm1/experiments/PM1-9B-TRACE-E003_STAGE_A_RESULT.md); scorer attack [`f121e626…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/f121e626b4c8e73cfb9adcb61a8fd31c4d1ab10c/model/pm1/experiments/PM1-FRONTIER-DYNAMICS_ATTACKS.md) (a pushed branch); build notes and gate reads [`014b5fca…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/014b5fcaf1f1708fff2bffaf08e7ed1f3e3cbfce/model/pm1/experiments/PM1-9B-LANE-E002_BUILD_NOTES.md). JSON block `model1_trace_runs_2026_11_14_15`.

</details>

<details>
<summary><strong>PL1 in detail (November 16): the first test of the loop</strong></summary>

**Stage 1.** Model 1 (with T2's adapter) read 240 fresh training pins from scratch to find its own stuck points: **164 halts**, 102 with the evidence already on screen and 62 missing a call. Verdict STATES BOUGHT (S1-a, S1-b, S1-c MET). About $8.3: the first job was cut by its deadline after a pricing error, and a second job finished the read from kept replies.

**Stage 2 (preregistered, sealed before it ran).** 100 halts, 50 of each kind. At each one, seats (hint states) were made six ways and Model 1 read from each once; the rules read four (two reference kinds, still being read, cannot change the verdict): a **placebo** (its own halt, with its last call made once more), the **Nano lockpick**, **random search** (five seeds), and the **teacher's** shortest continuation. A claim counted only if the verifier's tight rule confirmed it.

| Seat | Verified, 50 evidence-missing | Verified, 50 evidence-on-screen | False alarms, evidence-on-screen |
| :--- | :--- | :--- | :--- |
| Placebo | 9 | 0 | 41 |
| Nano lockpick | 15 | 0 | 38 |
| Random search, 5 seeds | 17, 19, 15, 11, 15 | 1 (first seed) | 39 |
| Teacher's continuation | **18** | 1 | 41 |

Random seeds varied by eight rescued cases. The teacher hint beat placebo by nine (p = 0.022). The automated method gained six and stayed inside that range. An independent rerun reproduced the verdict byte for byte. Search on the model’s own stalled cases remained unproven.

Pins: sealed preregistration [`d537e40e…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/d537e40ed8d0874aadf8a17c6fc7779658a4f1b4/model/pm1/experiments/PM1-FRONTIER-PL1_PREREG_DRAFT.md) and stage 1 result [`d537e40e…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/d537e40ed8d0874aadf8a17c6fc7779658a4f1b4/model/pm1/experiments/PM1-FRONTIER-PL1_STAGE1_RESULT.md); stage 2 result [`cdca165c…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/cdca165c1dc88823a327da83bfc264ae12707dd8/model/pm1/experiments/PM1-FRONTIER-PL1_STAGE2_RESULT.md) (first committed at `598a776e…`). JSON block `model1_pl1_2026_11_16`.

</details>

<details>
<summary><strong>D1, the next run: train the decision (preregistered, not yet run)</strong></summary>

D1 was preregistered on 1,216 training rows drawn from decisive steps. It tests whether the model recognizes more safe cases with evidence in view, retains verified findings, and makes fewer false alarms from scratch. The November record describes the CPU plan and $24 cap.

Pins: sealed preregistration [`f121e626…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/f121e626b4c8e73cfb9adcb61a8fd31c4d1ab10c/model/pm1/experiments/PM1-FRONTIER-DYNAMICS_NEXT_RUN_PREREG_DRAFT.md) (a pushed branch); owner note 10 [`4886047f…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/4886047fab36a68c978c23573523727f9b4eeae3/model/pm1/experiments/PM1-FRONTIER_OWNER_NOTE_10_D1_EVIDENCE_PRESENT.md). JSON block `model1_rsi_loop_2026_11_17`.

</details>

---

<a id="how-predator-chooses-the-next-move"></a>

### Search-order experiments

**Ordinary computer search stays in charge; quantum experiments must earn a role with evidence.** The [tests described here](docs/research/search-scaling.md) have not shown a quantum advantage.

Predator picks from a menu of next moves that help, block or conflict with each other. A **QUBO** is the scorecard for those yes/no choices; **energy** is the score, lower is better. The score ranks candidates; only checks against the real software decide. Every run records which solver it used, including any quantum simulation or hardware.

<a id="search-order"></a>

**Search order: by mechanism, not by position (November 9–17).** Seventeen small, preregistered steps on the older Gen2 swarm taught one lesson: organise a search by mechanism (the kind of attack), not by where a candidate sits in a list. Recorded Gen3 outcomes point this way (not blind), the Nano lockpick's scripted result agrees, and the scripted steps measure what searching by mechanism is worth.

<p align="center">
  <a href="docs/research/search-order.md"><img src="docs/assets/search-order.svg" width="960" alt="Search by mechanism, not by position. Panel 1, recorded Gen3 outcomes, not blind: 125 recorded checks over 17 anonymised mechanisms; the mechanism alone predicts 111 of 125; one mechanism hit 17 of 18, another 0 of 45; the best 3 mechanisms hold 65 percent of the hits on 34 percent of the checks. Panel 2, scripted test targets, development round: targets reached of 200: every technique once, then focus, 200; no sweep 142; narrowing by position at 1, 2 and 3 levels 124, 111 and 107. On 200 fresh targets: 200 of 200 against 136 with no sweep, 5.4 times the hits. Panel 3, scripted: mechanisms found per target peak at 90 percent exploring (0.646) and fall to 0.371 with all digging; on fresh targets 0.660 against 0.600 for all exploring and 0.392 for all digging; worst loss 0.012 as the share of working variants moved. One IBM hardware run on ibm_marrakesh, where the hardware only carried the probes: narrowing found 1.7 to 3.4 times random order's good candidates per billed second, 27.0 billed seconds. A replay of recorded Gen3 missions (P18): 12 of 12 mechanisms against 11 for Gen3's current next-test rule on one mission; the win rests on one mechanism. Gen2 work: scripted targets, no real target, nothing replayed or trained into Model 1."></a>
</p>

- **What decides success.** In one Gen3 mission's recorded outcomes, the mechanism alone predicts 111 of 125 checks, and the best 3 of 17 mechanisms hold 65 % of the hits (*recorded data, not blind*).
- **Try every technique once, then focus.** On 200 scripted test targets the swarm reached all 200, against 68 % with no sweep, with 5.4 times the hits, at the old 15 % explore rate. Narrowing by position in the list reached fewer targets than no sweep (*measured on fixtures*).
- **Explore 90 %, dig 10 %.** That mix found the most distinct mechanisms per target; digging more finds more hits, but mostly repeats. It held when the test's key assumption changed (*measured on fixtures*).
- **Once on IBM hardware.** On ibm_marrakesh, narrowing found 1.7 to 3.4 times as many good candidates per billed second as random order, using 27.0 of the experiment's 120 allowed seconds (*measured on IBM hardware*, one run, no repeat). The hardware only carried the probes, with no quantum computation in the search, and the smaller size passed by one billed second per job.
- **Where it stands.** These are now the swarm's defaults, on a draft, not main; settings switch them back (the list order and the sweep together). It is Gen2 work: no real target, nothing replayed or trained into Model 1.
- **Then in Gen3, as a replay (P18).** Replayed on recorded Gen3 missions at no cost, the rule reached all 12 mechanisms that hit on the one mission large enough to count, against 11 for Gen3's current next-test rule. The win rests on one mechanism that missed first and hit later, which the current rule drops after one miss. It passed its preregistered ship rule but is not wired into Gen3 yet: Gen3's step works in cycles, so that form must be built and replayed first.

<details>
<summary><strong>The eighteen steps in short, what is still open, and the pins</strong></summary>

| Steps | What was tried | What happened |
| :--- | :--- | :--- |
| P1, P12 | The swarm's original sweep order (the owner's earlier method, kept private) | It did not home in on the good areas. Inside the swarm loop it moved on only when time ran out, and in 9 of 200 sessions it sent 3 of 5 agents past the end of the list |
| P2–P5 | A new order, narrowing, on test fields where good items sit together | 4.5 to 20 times as many good items as random order |
| P6, P9 | Narrowing as a hint inside a solver (P6), or as the solver (P9) | No net gain as a hint; as a solver it solved 4 to 5 times as many tasks as the unaligned order, but only 0.48 and 0.24 of them against a 0.50 line (NOT MET twice) |
| P7 | Narrowing once on IBM hardware | 1.7 to 3.4 times the good candidates per billed second; 27.0 billed seconds, the only spend; the hardware only carried the probes |
| P13, P14 | The swarm's real list, and recorded Gen3 outcomes | Success follows the mechanism; the list spreads each mechanism's variants evenly, so position carries little |
| P15–P17 | Every technique once (P15), then 90 % explore (P16, P17) | All 200 test targets and 5.4 times the hits at the old explore rate; 90/10 then found the most mechanisms and held when the key assumption changed |
| P18 | The rule against Gen3's current next-test rule, replayed on recorded missions | 12 of 12 mechanisms against 11 on the one counted mission; the win rests on one mechanism; not wired into Gen3 yet |

**Still open.** A smaller swarm defect wastes 2.7 % of turns at the old explore rate (about 0.3 % at 90 %) when a focus zone is tiny. The live hardware repeat (P8) was never run. The Gen3 probe-mission driver (P11) has nothing calling it yet, and neither does the P18 rule until its cycle form is built and replayed. **Kept private for the loop:** a held-out set of 17 recorded mechanisms, to score a future Model 1 choice of which mechanism to test next, and 879 narrowing steps logged on the scripted test fields, which could become replayable steps in Atlas.

Pins: the first seventeen reports at private commit [`a66d8f22…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/tree/a66d8f223892bdd17f3debb46083486c863828b0/bench/qcomms/r_gen2_field) and the P18 result at [`1c3d9b21…`](https://github.com/AetherAI3/AETHER-PREDATOR-M/blob/1c3d9b2150265d64bdd8fb3e76c6fdc463850e32/bench/qcomms/r_gen2_field/REPORT_P18.md), on draft [PR #489](https://github.com/AetherAI3/AETHER-PREDATOR-M/pull/489) (into a feature branch, not main). [Guide](docs/research/search-order.md) · [data](docs/research/search-order.json).

</details>

[See the joint5 charts and measured limits →](#joint5-compiler-the-ibm-fez-hardware-result)

---

### Gen3 Quantum Comm Ops

Quantum Comm Ops delivers short, verifiable briefings that point recipients to records in Predator’s evidence bank. In five Gen3 research missions on IBM hardware, **all 400 briefings passed their integrity checks on the first attempt in every mission**. Each mission submitted 1,200 circuits in one IBM job and billed **5.0 seconds of quantum-computer time**.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#ibm-hardware-missions"><img src="docs/assets/quantum-comm-ops-delivery.gif" width="960" alt="Animated Quantum Comm Ops study. A compiler prepares one briefing per scripted recipient; Nano and Atlas pass the batch to an IBM device, and 400 recipients check the briefings. Each of five missions delivered all 400 on the first attempt."></a><br>
  <sub><a href="docs/assets/quantum-comm-ops-overview.svg">Static overview</a> · <a href="docs/research/quantum-comm-ops.md#ibm-hardware-missions">IBM hardware results</a></sub>
</p>

#### How briefings fit into Predator

| Component | Role |
| :--- | :--- |
| **[MITRE ATT&CK library](#attack-chain-coverage)** | Gives R4D and BLU4 a shared vocabulary for describing the behavior in the evidence. R4D can attach those references to authorized testing records, and BLU4 can use them to review defensive coverage and follow-up checks. |
| **[AgentPool](#agentpool-circuitpool-and-protocol-1)** | Coordinates parallel, scoped workers for tasks such as evidence review and defensive validation. Workers return observations and proposed findings for verification. |
| **System 1** | Applies owner policy at the tool-call boundary when enabled. It can allow a call, ask an operator, or deny it. A verified briefing gives a worker evidence to read. The owner’s policy governs any action. |

The IBM runs measured delivery to scripted recipients. Separate fixture runs evaluated how workers used briefings, and Predator exercised the mission bus in shadow mode.

<a id="status-november-8-2026"></a>

#### Status, November 8, 2026

One table for where comm ops stands; each row carries its [legend](#how-to-read-our-numbers) label. Detail sections are folded below; the [guide](docs/research/quantum-comm-ops.md#november-5-8-2026) and [JSON](docs/research/quantum-comm-ops.json) (block `status_2026_11_08`) carry the pins.

| Part | Where it stands | Label |
| :--- | :--- | :--- |
| **Delivery:** 400 briefings to 400 agents | **400 of 400 intact on the first try in all five missions, one IBM job each, 5.0 s billed** (October 31 – November 1). Unchanged since; [details](#measured-on-ibm-hardware-400-agents-400-messages-one-ibm-job-five-seconds). | measured on IBM hardware |
| **The agents either side:** encoder,