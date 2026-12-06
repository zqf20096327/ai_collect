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
| [**R4D**](#r4d--authorized-offensive-security) | Tests systems within an authorized scope and records findings. | [Attack-chain library](#attack-chain-coverage) · [CVE catalog](#cve-research-catalog) · [Gen3 case files](#gen3-private-security) · [Quantum Comm Ops](#gen3-quantum-comm-ops) |
| [**Nano**](#nano-language-and-its-search-mechanics) | Evaluates watchdog rules and produces a record that can be replayed. | [Nano repository](https://github.com/AetherAi4/Nano) · [Search and replay engines](#three-engines) |
| [**Model 1**](#model-1-and-self-improvement-research) | Tests whether training and replay improve decisions on held-out cases. | [Experiment records](#model-1-experiments) |
| [**BLU4**](#defensive-swarm-and-watchdog) | Uses signed observations and owner policy to govern holds, time-limited responses and recovery. | [The loop](#the-blu4-loop) · [Check a sample incident](#checking-a-blu4-record-yourself) · [AntiFlock route observations](#antiflock) · [BLU4 contract](docs/research/blu4-contract-v1.md) · [AntiFlock repository](https://github.com/AetherAi4/AntiFlock) |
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
- **BLU4 defense.** BLU4 sensors sign what they observe on web servers, workstations, and MCP servers and agents. Two independent sensors must agree before a hold, an owner-signed capability bounds any action, and every step is a record the public verifier checks offline. [AntiFlock](#antiflock) signs route observations. Scrambler moves traffic to a hardened safe-mode backend when the capability allows it, and back on recovery. Smaller responses now come first where they fit: slow one source, hold it in a tarpit, or move the service onto a clean backend. Each is reversible, expires by itself, and is off until the owner enrols it. When a response ends, the receiver seals its records into one incident bundle. A read-only adapter hands the console one snapshot of what the receiver knows. The [suite demonstration](#blu4-suite-demonstration) shows the safe-mode path in one recorded run.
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

R4D is Predator’s red team for authorized security testing. The Gen3 case files document where each test ran, what it confirmed, and what was disclosed. Quantum Comm Ops, the briefing channel tested on Gen3 research missions, is documented here too.

[P-BOX and HTB training](#p-box-htb-training) · [Attack-chain library](#attack-chain-coverage) · [CVE catalog](#cve-research-catalog) · [Gen3 case files](#gen3-private-security) · [Quantum Comm Ops](#gen3-quantum-comm-ops)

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

<a id="quantum-comm-ops"></a>

#### Gen3 Quantum Comm Ops

Quantum Comm Ops delivers short, verifiable briefings that point recipients to records in Predator’s evidence bank. In five Gen3 research missions on IBM hardware, **all 400 briefings passed their integrity checks on the first attempt in every mission**. Each mission submitted 1,200 circuits in one IBM job and billed **5.0 seconds of quantum-computer time**.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#ibm-hardware-missions"><img src="docs/assets/quantum-comm-ops-delivery.gif" width="960" alt="Animated Quantum Comm Ops study. A compiler prepares one briefing per scripted recipient; Nano and Atlas pass the batch to an IBM device, and 400 recipients check the briefings. Each of five missions delivered all 400 on the first attempt."></a><br>
  <sub><a href="docs/assets/quantum-comm-ops-overview.svg">Static overview</a> · <a href="docs/research/quantum-comm-ops.md#ibm-hardware-missions">IBM hardware results</a></sub>
</p>

##### How briefings fit into Predator

| Component | Role |
| :--- | :--- |
| **[MITRE ATT&CK library](#attack-chain-coverage)** | Gives R4D and BLU4 a shared vocabulary for describing the behavior in the evidence. R4D can attach those references to authorized testing records, and BLU4 can use them to review defensive coverage and follow-up checks. |
| **[AgentPool](#agentpool-circuitpool-and-protocol-1)** | Coordinates parallel, scoped workers for tasks such as evidence review and defensive validation. Workers return observations and proposed findings for verification. |
| **System 1** | Applies owner policy at the tool-call boundary when enabled. It can allow a call, ask an operator, or deny it. A verified briefing gives a worker evidence to read. The owner’s policy governs any action. |

The IBM runs measured delivery to scripted recipients. Separate fixture runs evaluated how workers used briefings, and Predator exercised the mission bus in shadow mode.

<a id="status-november-8-2026"></a>

##### Status, November 8, 2026

One table for where comm ops stands; each row carries its [legend](#how-to-read-our-numbers) label. Detail sections are folded below; the [guide](docs/research/quantum-comm-ops.md#november-5-8-2026) and [JSON](docs/research/quantum-comm-ops.json) (block `status_2026_11_08`) carry the pins.

| Part | Where it stands | Label |
| :--- | :--- | :--- |
| **Delivery:** 400 briefings to 400 agents | **400 of 400 intact on the first try in all five missions, one IBM job each, 5.0 s billed** (October 31 – November 1). Unchanged since; [details](#measured-on-ibm-hardware-400-agents-400-messages-one-ibm-job-five-seconds). | measured on IBM hardware |
| **The agents either side:** encoder, filter, vote, compounding | Encoder **MET**, weighted vote **MET**, compounding **MET** on fixtures (24 → 38 → 39 of 40 over three cycles); cheap-worker price **NOT MET**; "think longer" model **NOT MET**; deep cells **NOT RUN**; [details](#measured-on-fixtures-no-quantum-computer-time-what-the-agents-measured). | measured on fixtures, no quantum-computer time |
| **One mission, all four lanes** (November 3–4) | 40 agents × 3 cycles sealed into one package. IBM leg: 397 control frames, **371 of 397** first pass, 26 caught by their tag check and re-sent, **397 of 397** after rescue, 23.0 s. **No model was changed**; [details](#first-compounding-mission). | measured on fixtures + measured on IBM hardware |
| **Training our own small model** | Round 1 (November 4): learned the answer format but hit the length cap more often, **NOT MET**. Round 2, dose study (November 5): **no dose removed the looping** (NO_DOSE; judging gates **NOT RUN**; round 1's NOT MET stands). Round 3, stop-at-goal (November 8, one H100 for 24 minutes): correct **2 → 42–46 of 96** but length-cap cuts **6 → 16–19 of 96**, rule failed for every version, held-out judging **NOT RUN**, nothing promoted. Round 4, frontier-model weight patch to round 3's best: *built, not yet run* (its preregistration refuses to create a GPU without H100 capacity; none was offered; on hold). Rounds 5 onward are Model-1 and the [self-improvement loop](#self-improvement-loop): Phase A **TRANSFERS** (0.91 on 400 held-out synthetic cases); lane run R1 **BEATS THE RULE** (172 of 178 findings at 3 false alarms against 156); the loop's first test, PL1, **ONLY THE TEACHER'S SEAT ADVANCES MODEL 1, NOT ABOVE GUESSING ON BOTH KINDS OF PIN**. | measured on fixtures, no quantum-computer time |
| **Comm ops inside the mission path** | The message bus is built and was tested in *shadow mode* (watches and records, never decides) on replayed missions, at $0: frames recompiled bit-identical **379 of 379**; briefings reproduced from cache with a shuffled-reference control passing; a simulator mirror matched **394 of 394** frames at **+0.006 s** on a 90 s stage. Hand-off cost gate **NOT RUN** (80 hand-offs, 100 needed). **Not switched on.** | measured on fixtures / measured on a simulator |
| **Spend to date** | Model calls **$62.72 of the $70 stop** (818 ledger rows). IBM **277 of 600** free seconds. GPU rentals about **$122 estimated** across four rentals, invoices pending; **about $106 of that was one GPU left idle for a day awaiting a sign-in** (19 minutes of work) against a $10 line. | accounting |

No quantum advantage is claimed or demonstrated anywhere on this page. The hardware saving is IBM's billing for batched circuits that carry known bit patterns.

##### Measured on IBM hardware: 400 agents, 400 messages, one IBM job, five seconds

The benchmark encoded each 96-bit logical message and its 32-bit check code into three circuit inputs using fixture-specific framing. The device sampled each circuit five times, and a majority vote reconstructed the bits. Each recipient checked its code. The delivery protocol reserved retries for failed checks. IBM job receipts record the backend and billed quantum-computer time.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#ibm-hardware-missions"><img src="docs/assets/quantum-comm-ops-hardware-ladder.svg" width="960" alt="Seconds of quantum-computer time IBM billed for the same 400-agent mission: 162 seconds in 81 jobs on October 31 (ibm_fez), 6 seconds in two jobs (ibm_kingston), then 5 seconds in one job, repeated on three message sets, with a secret key, and on ibm_fez on November 1. Inset: three circuits compiled once bill 2.0 seconds as one job and 6.0 seconds as three jobs."></a>
</p>

**Misses, kept visible:** a 3-shot one-job run landed below its target (395 and 392 of 400; fixed at five shots); one job was cancelled after eleven hours in the queue and one was stopped by a time limit set too low; no model has been improved; the bus has not carried a live mission.

<details>
<summary><strong>The numbers: simulator vs IBM hardware, why it got cheaper, what did not work, where the evidence flowed</strong></summary>

| What we measured | Measured on a simulator (Oct 31) | Measured on IBM hardware (Oct 31 – Nov 1) |
| :--- | :--- | :--- |
| **Agents whose message arrived intact on the first try** (out of 400) | 400, 400 and 399 on three runs | **400 on all five runs**: three message sets on ibm_kingston, then two runs with a secret key (ibm_kingston, then ibm_fez) |
| **After one re-send** | 400 on every run | 400 on every run; no re-send needed |
| **IBM jobs per mission** | 1,200–1,203 | **1** (all 1,200 circuits in one request) |
| **Quantum-computer time IBM billed** | — (simulator) | **5.0 seconds**, down from **162 seconds in 81 jobs** when the mission first ran on ibm_fez |
| **Wrong bits after the majority vote** | 1 wrong piece in three runs | **0 wrong bits in 480,000 readings** across five runs; before the vote 0.41–0.52% of single readings were wrong |
| **Secret key check** | — | Wrong key: **0 of 400** pass (as intended); a scan of the run's files found the secret nowhere |
| **Does packing save money? Three circuits, same device** | — | One job: **2.0 s**. Three jobs: **6.0 s**. Same result in both orders (ibm_fez) |

**Why it got cheaper.** IBM bills by the second and charges much less for 1,200 small circuits in one job than spread over many. The saving is **IBM's billing for batched circuits**, not a quantum speed-up; the circuits carry known bit patterns. The 162 → 5 s comparison mixes devices, days and shot counts; the clean test is the three-circuit row.

**What did not work.** A one-job run at three shots had 395 and 392 of 400 messages arrive intact on the first try, below its target of 396 (a re-send fixed the rest; five shots fixed it for good). A compiler setting that looked better on paper did no better on the device and was dropped. One ibm_kingston job waited eleven hours in the queue and was cancelled; one ibm_marrakesh job was stopped by a time limit set too low. IBM finalized both on November 2: 0 seconds (30-second reservation released) and 5 seconds (settled), so the hardware programme total stays at **254 of the 600 free seconds**.

**Evidence flows onward.** Four hardware-delivered briefings (one from ibm_fez, three from ibm_kingston under the secret key) were re-checked from their signed receipts, decoded, matched to the bank, turned into a compact typed message, read by a frontier model, and scored by a deterministic checker: **4 of 4 correct end to end**. The typed-message format passed **12 of 12 held-out tasks** with zero formatting errors. The hardware programme used **254 of the 600 free seconds** and about **$18.65 of a $50 model budget**.

The simulator milestone it builds on, **three fresh 400-agent runs at three shots with a capped six-shot re-send** (1,199 of 1,200 intact first try, 1,200 of 1,200 after re-send), remains the research baseline, kept in full in the [guide](docs/research/quantum-comm-ops.md#earlier-simulator-milestone).

</details>

<a id="measured-on-fixtures-no-quantum-computer-time-what-the-agents-measured"></a>

<details>
<summary><strong>Measured on fixtures, no quantum-computer time: what the agents measured (November 1)</strong></summary>

##### Measured on fixtures, no quantum-computer time: what the agents measured

On November 1 the programme measured the **agents** on either side of the delivery step, on fixture tasks with known answers, following the same [lockpick](#crucible-adaptive-quantum-threat-modeling) Crucible uses.

| Lockpick | What it means for the 400-agent loop | Measured November 1 (fixtures, no quantum-computer time) |
| :--- | :--- | :--- |
| **Hold tension** | The bank holds every verified record with its receipt; a stronger **encoder** picks each agent's briefing; the **compiler** filters what reaches the agent | **MET for the encoder; the selection-to-agent gate was met only with the compiler filter, not as first registered.** Encoder: about **87%** of an agent's relevant records in its top eight within the agent's evidence pool (keyword search: 38%). A scripted agent verified **5 of 110** briefings without the filter and **99 of 110** with it. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |
| **Feel many pins** | 400 cheap agents each take one briefing (one IBM job, 5 s) and report **HIT / MISS / REJECT** with a short reason | **NOT MET on price.** Best mid-cost model **12 of 12** at about **63%** of the frontier price; a free-tier model **7 of 12** at about **2%**. Target: 11 of 12 at a quarter of the price or less. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |
| **Keep the pins that bind** | The program's own check decides; a verdict counts only when it type-checks and its receipt matches; disagreement is recorded as a split | **MET.** Plain majority **9 of 12**; reliability-weighted vote **12 of 12**. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |
| **Set the binding pin** | Each surviving lead gets a **deep cell**: a "think longer" model plus a frontier model | **NOT MET for the "think longer" model**: **0 of 12** at every depth, so deep cells stay frontier-only. A harder task family was found where the frontier model alone verifies **2 of 12**. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |
| **Only as many hands as we have** | Deep cells open only up to the machines we have; other leads wait with evidence intact | **NOT RUN.** The narrow-then-deepen comparison stopped at its **$5** cap before any deep cell opened; the mid-cost model verified **9 of the 9** leads it reached, 15 waiting. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |
| **Next cycle** | Each cycle's verified records feed the next cycle's briefings | **MET on fixtures.** Three cycles over the same 40 fixture chains: first-try verified **24 → 38 → 39 of 40**, cost per verified record **0.45×** cycle one. Fresh, non-fixture tasks still open. [Details](docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening) |

<p align="center">
  <a href="docs/research/quantum-comm-ops.md#agent-lanes-november-1-2026-evening"><img src="docs/assets/quantum-comm-ops-compounding.svg" width="960" alt="Compounding measured on fixture tasks with no quantum-computer time: across three cycles over the same 40 chains, agents verified first try 24, then 38, then 39 of 40; hand-offs to the mid-cost model fell from 16 to 2 to 1; and the cost per verified record fell to 0.45 times cycle one."></a>
</p>

**What the research connects.** The encoder and compiler select evidence for each briefing. Verified worker results can feed the next cycle. The hardware runs measured the 400-briefing delivery step. Separate fixture runs measured evidence selection, filtering, voting, and reuse.

<p align="center">
  <a href="docs/research/quantum-comm-ops.md"><img src="docs/assets/quantum-comm-ops-agent-loop.svg" width="960" alt="One cycle of the agent loop: the shared evidence bank feeds the encoder, which picks each agent's records (measured on fixtures: about 87 percent of relevant records in the top eight); the compiler drops other chains' and contradicted records (fixtures: 99 of 110 verified with the filter, 5 of 110 without); 400 briefings go out in one IBM job (hardware: 400 of 400 intact, 5 seconds billed); verified records are banked with their receipts; disagreements go to a reliability-weighted vote (fixtures: 12 of 12); deep cells on surviving leads are not run; and the bank feeds the next cycle (fixtures: first-try 24, 38, 39 of 40)."></a>
</p>

Why it matters: a cheap agent that cannot tell a hard lead is real discards it, so a loop that only narrows would find the easy findings and lose the hard ones; deepening on survivors is the untested hypothesis. For scale, the worker survey projects about **$4 of model calls plus 5 seconds of quantum-computer time** for a 400-agent round with the first-tier worker alone (one call per agent, no escalation), against about **$18** with a frontier model on every agent; the measured third cycle implies roughly **$9–10** per 400 verified records with escalation. These are *modelled* from measured per-call costs, not a measured 400-agent mission. The agent lanes cost about **$24** of model calls; **$42.50** of the model budget had been used at that point (cap $50 then, raised to $75 on November 3; the [status table](#status-november-8-2026) carries the current total).

</details>

<a id="first-compounding-mission"></a>

<details>
<summary><strong>First compounding mission (November 3–4, 2026): one 40-agent mission, all four lanes, sealed</strong></summary>

##### First compounding mission (November 3–4, 2026)

**One 40-agent, three-cycle mission ran all four lanes and sealed them into one package**: 249 records that verify **PASS** with the mission key and **PASS_UNSEALED** without it (Merkle root `sha256:63468836…`; key held off-repo).

- **Attack** (*measured on fixtures, no quantum-computer time*): Qwen3.5-27B on one rented H100; first-try verified **27 → 33 → 34 of 40**, cost per verified 652 → 490 → 467 units (GPU time in the gateway's cost unit, UVT); K-4a **NOT MET** (0.716× where 0.5× was needed), K-4b **MET**.
- **Repair** (*scripted*): a deterministic re-route of each verified path, 100 counterfactual pairs; no model involved.
- **Model** (*measured on fixtures, no quantum-computer time*): the frontier model may edit the weights of Qwen3.5-0.8B, which loops to its 512-token cap on 756 of 756 generations (252 tasks × 3 seeds), on CPU and GPU (L-1a **MET**: the failure is reproducible). Both cycles spent their caps on diagnosis and proposed no patch (L-1b **NOT MET**). **No model was changed.**
- **Communication** (*measured on IBM hardware*): 397 signed control frames carrying evidence references only, over ibm_fez in 6 jobs (3 first-pass, 3 re-send). First pass **371 of 397** intact; the other 26 failed their tag check (bit errors caught, never accepted) and were recovered by a re-send at 10 shots: **397 of 397** bit-exact after rescue, **23.0 s** of a 60 s line on IBM's free open plan. A transport test, not a speed claim.
- **Hosted economics, M2** (*measured on fixtures, no quantum-computer time*): on one rented H100 at $4.41 per GPU-hour, one 40-agent cycle of the 27B verified 32 of 40 at **$0.0217** of GPU time per verified agent (the 9B: 18 of 40 at $0.0118). The gateway's November 1 reference cycle (a mini first-tier model with GLM-5.3 on escalation) verified 40 of 40 at $0.0536. Hosted figures count only each phase's GPU time; setup, loading and idle (about $5 of the estimated $9.08 rental) are left out, so this is not a full cost comparison. M-2a **NOT MET** (best survey 6 of 12 with thinking off; 11 needed). The deep-cell lane stays **NOT RUN**: it needs a promoted patch first.
- **Spend**: model API ledger **$46.68** across the programme ($4.18 in this mission) against the $70 stop; GPU about **$9.08** estimated (invoice pending); **23.0 s** of quantum-computer time.

[What ran, how to check the package, and what it does not show →](docs/research/quantum-comm-ops.md#first-compounding-mission)

</details>

<details>
<summary><strong>Experiments L and M (November 3, 2026): the model lane, control packets, sealed package, economics and the model switch</strong></summary>

##### Built and reviewed offline: Experiments L and M (November 3, 2026)

Built and reviewed offline on November 3, before anything paid ran (0 new IBM seconds, 0 GPU hours at that review). The model lane and the GPU rental have since run in the [first compounding mission](#first-compounding-mission); the rest stands as reviewed.

**Experiment L: four parts** (attack, repair, model and communication lineages).

- **Model lane** (*built, not yet run* on November 3; *measured on fixtures, no quantum-computer time* since November 4). A frontier model may propose an exact edit to at most 1 % of the weights of a 0.8-billion-parameter local model that keeps failing the same way (looping, invalid output, invented steps). A judge the proposer never sees scores the patched model on hidden tasks (36 unseen, 3×40 adjacent). Promotion needs at least 4 more unseen tasks solved, at most 1 adjacent lost, no rise in the length-cap rate. An offline rehearsal with a stand-in model promoted one patch and rejected a repeat. On the real model: baseline (L-1a **MET**) and two programmer cycles that proposed no patch (L-1b **NOT MET**); no model changed. The promotion receipt is sealed with a key kept out of the repository. An independent review found the proposer's sandbox could reach the repository and the hidden tests; closed before any run.
- **Control packets** (*measured on fixtures, no quantum-computer time*). 96-bit signed messages carrying a lane, an operation, a cycle number, a 32-bit evidence fingerprint and a 32-bit tag; a reference, never a payload. **1,200 of 1,200 accepted; wrong key, 0; any flipped bit, 0; replays, 0** (L-2a **MET**). 378 packets point at real earlier records and 822 at ids minted for the test (*scripted*).
- **Sealed research package** (*measured on fixtures, no quantum-computer time*). Every patch, evaluation and message chained by hashes under one root; a 15-check verifier refuses a package where a rejected patch was used as a parent. **147 records PASS; corrupting any one of the 87,304 bytes of its lineage and manifest files fails it** (L-3a **MET**).
- **Scale model** (*modelled*, plus one fixture dry run). A 400-agent, three-lane round costs about **$30 of model calls (modelled)**; limits are the gateway's hourly call quota (about 90 calls an hour, so about 10.7 hours a round) and the frontier model's monthly allowance (about 0.4 of a month), not IBM time. IBM part about **4 jobs, about 20 seconds (modelled from the measured 5-second job)**; the IBM-leg preregistration later corrected this to about 9 jobs (a control frame needs 8 circuits). A 40-agent, three-lane dry run passed: 379 packets, 8 of 8 operations, package verified (L-4a **MET**, *measured on fixtures, no quantum-computer time*).

**Experiment M: economics and the model switch.**

- **Economics** (*modelled, not measured*). No measured token counts yet, so internal cost proxies. A mid-cost model through the gateway costs about **$0.063 per verified result**, cheaper than renting GPUs for a full-size open-weight model (about **$0.118 per verified result** on twelve rented GPUs) unless GPU rent falls to about **$1.25 per GPU-hour** or the gateway's per-call cost rises about threefold above its calibration (about 1.6× above the projected in-situ cost). The gateway's rate limit (about 90 calls an hour) makes a single-lane 400-agent round about **6 hours** (three lanes about 10.7 hours). A batched 9-billion-parameter model would cost about **$1.72 per round**, verified rate unmeasured. The one-GPU rental that measures this (M2) has run on one H100 (M-2a **NOT MET**; see the [first compounding mission](#first-compounding-mission)).
- **Model switch plumbing** (*measured on fixtures, no quantum-computer time*). A registry names sections of a model's weights; two new packet operations, "switch model" and "carry this patch's intent to another model". Weights never move between models; knowledge moves as a patch specification re-derived in the destination model. A Q-step (a small QUBO selection) picks the model and section. **40 + 40 packets, 462 frames, 0 unexpected rejects, 10 of 10 operations, package verified** (M-3a **MET**). The Q-step agreed with the plain rule on 10 of 12 cases, matched a classical control that sees the same evidence-size factor on 12 of 12, and modelled about 1 % lower cost per expected verified result (M-3b **MET**). Honest reading: it wins only because it sees evidence size, which the plain rule ignores.

**Tests and budget.** 300 tests across L and M, all passing offline at the M pin. **$42.50** of model spend used; the cap was raised from $50 to $75 on November 3 to fund the first real model-lane cycle. 0 new IBM seconds, 0 GPU hours at that review.

[Details and source pins →](docs/research/quantum-comm-ops.md#experiments-l-m)

</details>

<details>
<summary><strong>Still open, in order, and what this section does not show</strong></summary>

**Still open, in order:** a model-lane cycle that reaches a patch the judge can score (the round-4 repair in the [status table](#status-november-8-2026) is next, and a promoted patch is the entry condition for the deep-cell lane); the bus's hand-off cost gate at 100 or more hand-offs (80 today), then its two owner-gated stages (a model line, and switching it on after the shared-IR fence lifts); the 400-agent rung with the communication lane on hardware (about 9 IBM jobs, *modelled*); the narrow-then-deepen comparison at matched budget (above the $5 it ran under); the "width" lever (*built* behind a flag, *not yet run*: needs a simulator sampling change and a rebuilt host); the stronger encoder *inside* a live compounding loop; gating or replacing the cheap first-tier worker above about 20 evidence rows; then the ibm_kingston repeat after a fresh calibration, packing beyond three circuits, real key management, production dispatch. **Superposition multiplexing** (several messages in one circuit) ran on hardware but did not beat ordinary packing for *carrying* messages; whether it helps *choose* between disagreeing agents is untested against a plain vote on hardware (on a simulator a quantum-style selector only matched the weighted vote).

**What this section does not show.** Scripted agents and one synthetic message generator on the hardware missions; two devices, one day each. The agent lanes, the compounding mission's attack and model lanes, and every training round are measured on fixtures, not real software. No model has been improved. The bus has not carried a live mission. The joint5 pilot is separate, below.

</details>

**[Plain-English guide, hardware missions and open questions →](docs/research/quantum-comm-ops.md)** · [Public aggregate data and source pins](docs/research/quantum-comm-ops.json)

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

BLU4 watches a system through signed sensor reports and acts only inside limits the owner has signed. It can hold an operation, slow one source, move a service onto a clean backend or into safe mode, and undo each of those when the evidence clears. Every step is a signed record, and reviewers can check the chain offline with the public [record formats, fixtures, and verifier](docs/research/blu4-contract-v1-e2e/README.md).

Everything that acts is off until an owner enrols it and promotes a rule. No rule has been promoted on a real receiver yet, so BLU4 has not acted on real traffic. The safe-mode path has passed one acceptance run on an owned guest, by its run log, and those records are not published yet. Every other response here has run only in a container. [What has and has not been proven](#what-has-and-has-not-been-proven)

[The loop](#the-blu4-loop) · [Check a sample incident](#checking-a-blu4-record-yourself) · [Decision rules](#how-blu4-makes-a-decision) · [Automatic response](#blu4-automatic-response) · [The console](#blu4-console) · [What it does not do yet](#what-blu4-does-not-do-yet) · [Suite demonstration](#blu4-suite-demonstration)

<a id="the-blu4-loop"></a>

#### The BLU4 loop

BLU4 does the same seven things wherever it runs. Each one leaves records in a published format, so each can be checked on its own.

| Step | What happens | Format notes |
| :--- | :--- | :--- |
| **See** | Sensors with their own keys sign what they observe: errors at the edge, changes on the host, the network route, tool calls, how fast clients are asking, touches on decoys, sign-ins and key use. A sensor that goes silent shows as blind, never as quiet. | [Sensor kit](docs/research/blu4-sensor-kit-v1.md) · [Tempo](docs/research/blu4-tempo-v1.md) · [Decoys](docs/research/blu4-decoy-sensors-v1.md) |
| **Agree** | Two independent sensors on different planes must agree before a service is held or moved. The smallest steps touch one source and wear off, so they may act on one sensor's report. Receivers in one fleet can also compare what they saw, through keyed digests rather than addresses, to notice one source working across several systems. | [Contract v1](docs/research/blu4-contract-v1.md) · [Fleet tier](docs/research/blu4-fleet-v1.md) |
| **Decide** | A rule climbs from observe to would-hold to hold on recorded evidence and the owner's two signatures. Acting with no person present needs a further standing permission from the owner, with a cap on how often and for how long. | [Promotion ladder](docs/research/blu4-promotion-ladder-v1.md) |
| **Act** | The smallest step that fits: slow one source, hold it in a tarpit, move the service onto a backend rebuilt from a known-good image, or switch to safe mode. | [Graduated response](docs/research/blu4-graduated-response-v1.md) · [Evidence jump](docs/research/blu4-evidence-jump-v1.md) |
| **Confirm and end** | A process other than the one that acted must see the effect in force, or it is undone. Every effect carries an expiry and ends by itself unless fresh evidence renews it. | [Graduated response](docs/research/blu4-graduated-response-v1.md) |
| **Explain** | A why view for each decision, a signed answer from the operator, and one sealed bundle per incident with its timeline. | [Why view](docs/research/blu4-why-v1.md) · [Incident bundle](docs/research/blu4-incident-bundle-v1.md) |
| **Prove** | R4D attacks a guest that BLU4 watches, on steps written down beforehand, and the score reports detection and false holds side by side. | [Findings and gate](docs/research/r4d-findings-v1.md) · [Range scoreboard](docs/research/blu4-range-scoreboard-format.md) |

#### Checking a BLU4 record yourself

The verifier needs no account and no network. It ships as a Python package, a single Node file and a single HTML page you open from disk. All three give the same verdict on the shared test cases.

**Try it on a sample incident.** This repository carries one synthetic incident, signed with published test keys. In it a source is slowed and then held in a tarpit, the service moves to a clean backend and then into safe mode, and each step is undone on time.

1. Download [`predator-verify.html`](packages/predator-verify-web/predator-verify.html) and open it from disk.
2. Drop [`bundle.json`](tools/blu4-incident-vectors/valid/bundle.json) and [`trust.json`](tools/blu4-incident-vectors/trust.json) on it.

The page prints the incident as a timeline of 28 verified records, lists what was still in force when it closed, and ends with `Verdict PASS`. Then drop one of the [fifteen altered copies](tools/blu4-incident-vectors/refusals/) in place of the bundle. The changed or missing record is flagged where it sits, nothing is dropped from the timeline, and the verdict is FAIL.

The same check from a clone of this repository:

~~~sh
node packages/predator-verify.mjs blu4-incident \
  tools/blu4-incident-vectors/valid/bundle.json \
  --trust tools/blu4-incident-vectors/trust.json
~~~

A single chain of records is checked the same way:

~~~sh
pipx install "git+https://github.com/AetherAi4/Predator#subdirectory=packages/predator-verify-py"
predator-verify blu4 --trust trust.json observation.json hold.json action.json recovery.json
~~~

The owner's permissions carry an ML-DSA-65 signature beside the Ed25519 one. Checking it on the command line needs Node.js 24.18 or newer, or Python with `cryptography` 50 or newer. On an older runtime those records are refused, never passed. The page needs nothing installed.

A PASS means every signature verified under the keys you trusted, every record follows the one before it, and each action sat inside a capability that was valid for it. It says nothing about whether the traffic was an attack. [Install options and checksums](packages/README.md) · [Incident bundle format](docs/research/blu4-incident-bundle-v1.md)

**Re-run the shared test cases.** Four sets of BLU4 cases live in `tools/`, each with a script that runs every case in the Python and the Node shell and compares the output.

| Set | Cases | Result on 5 December 2026 |
| :--- | :--- | :--- |
| [Contract v1](tools/blu4-vectors/): a full chain and its refusals | 17 | identical in both shells |
| [Promotion ladder](tools/blu4-promotion-vectors/) | 15 | identical in both shells |
| [Why view and operator answers](tools/blu4-why-vectors/) | 9 | identical in both shells |
| [Incident bundle](tools/blu4-incident-vectors/): one valid incident and fifteen altered copies | 16 | identical in both shells and as expected |

~~~sh
node tools/blu4-incident-vectors/crosscheck.mjs --python python3
~~~

**Measured** in one Linux container with Python 3.13 and Node.js 24.23. The page gave the same verdicts on the contract and incident sets in headless Chrome. macOS, Windows, Firefox and Safari have not been run.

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
5. **Actions can be undone.** The widest response is a switch to safe mode: a hardened backend keeps answering while the problem is looked at. [Smaller steps](#blu4-automatic-response) come first where they fit. Recovery needs fresh evidence that the problem has cleared, and the recovery is signed too.
6. **Rules earn the right to act.** A rule starts in observe, moves to would-hold, and reaches hold only on recorded evidence and the owner's signature. One false hold sends it back down automatically.

[BLU4 contract v1](docs/research/blu4-contract-v1.md) · [Promotion ladder](docs/research/blu4-promotion-ladder-v1.md) · [End-to-end chain](docs/research/blu4-contract-v1-e2e/README.md)

<a id="blu4-automatic-response"></a>

#### Automatic response, within limits the owner signs

BLU4 used to have one response: with the owner's capability, switch a service to safe mode. It now has smaller steps as well, and it can take them with no person present. All of it is built and tested, none of it has run on an enrolled host, and all of it is off until the owner enrols it.

The cheapest step can be taken on weaker evidence, because it costs a real user almost nothing. BLU4 climbs only while the source keeps firing and the step below has been confirmed. The steps, smallest first:

| Step | What it does | Evidence it needs | What a legitimate visitor notices |
| :--- | :--- | :--- | :--- |
| **Slow** | Paces one source. | One plane. | Nothing, unless they share that source's address. Other sources are untouched. |
| **Tarpit** | Hands one source to a listener that answers very slowly. | One plane, after a confirmed slow. | The same. |
| **Swarm mode** | Paces every client the host has not seen before, with one rule for all of them. | One edge report that counts more firing sources than the per-source steps can take. | Clients the host already knows carry on. A new visitor is paced too, and waits. |
| **Jump** | Moves the service onto a backend rebuilt from a known-good image and checked before it serves. The backend it left is frozen as it was, for investigation. | Two planes, after a confirmed tarpit. | Nothing in the rehearsal: no request failed. |
| **Safe mode** | A hardened backend answers while the problem is looked at. | Two planes, after a confirmed jump or when no more jumps are allowed. | Reduced service until recovery. |

Cheaper steps last longer by default, so when the evidence stops the widest step falls away first.

What makes it safe to leave on:

- **A rule has to earn each step.** Every step of every rule has its own entry on the promotion ladder. Below hold, BLU4 records what it would have done and changes nothing.
- **The owner signs a standing permission.** It names the step, the host and the rule, and caps how often the step may run and for how long.
- **Every effect is confirmed.** A process other than the one that acted must see the effect in force. If it does not, the effect is undone.
- **Every effect expires.** It ends by itself unless fresh evidence renews it. Scrambler holds the same end time as a lease, so the effect ends even if the receiver has gone away.
- **A budget caps the reach.** The owner sets three limits, and none has a default: how many effects may start in an hour, what share of a host's recent visitors may be under a per-source step at once, and how many hosts may be under a host-wide step at once. The check runs before an effect starts, so one that would break a limit never starts. The first refusal pulls the stop switch, and only the owner's signed resume lifts it.
- **The owner's own addresses are off limits.** A response aimed at an address on the owner's protected list is refused.
- **One stop switch.** It stops every automatic response at once. Rules go back to recording what they would have done, and effects already in force run out at their own expiry.

Each row below is one run in a Linux container over loopback, with a real NGINX and Scrambler's own request handlers. In the first three the receiver drove Scrambler with a labelled stand-in for the promotion ladder. The fourth measured Scrambler's pacing on its own. The traffic came from local clients, not from a preregistered attack chain.

| Rehearsal | Measured |
| :--- | :--- |
| **Automatic safe mode** | Three entries, each confirmed within **1.3 s** of the first firing report, and each ended on time. **0** false holds in 60 s of benign traffic. **9,264 of 9,264** requests served. |
| **Slow, then tarpit, on one source** | The source completed about **30 times fewer** probes in the minute after the first step than in the minute before. **0 of 180** requests from a second, benign source failed, and its response times stayed within 0.1 ms of what they were. Undo restored the proxy configuration byte for byte. |
| **Jump onto a clean backend** | Serving from the clean backend **0.019 s** after the jump began. **0 of 1,000** requests failed during it. A file planted on the old backend was gone from the serving one and still present on the frozen one. A first run failed closed on a harness setting and moved no traffic. These numbers are from the second, after a harness-only fix recorded as an amendment. |
| **Swarm mode, 1,000 source addresses** | About **50 times fewer** probes completed, with one configuration block and one reload. Clients the host already knew were served faster than before, because the swarm no longer crowded them. A new legitimate client was paced too and got through about a quarter as many requests. |

Swarm mode and the budget do not have public format notes yet. Sign-in and key responses exist but only record what they would do. [Graduated response](docs/research/blu4-graduated-response-v1.md) · [Evidence jump](docs/research/blu4-evidence-jump-v1.md) · [Incident bundle](docs/research/blu4-incident-bundle-v1.md)

#### What BLU4 can watch

One sensor kit covers every kind of system below. A sensor enrols a key, signs its observations and reports its own health, so adding a new kind of system does not need a new receiver.

| System | What the sensors notice | Safe mode | Status |
| :--- | :--- | :--- | :--- |
| **Web and hosted servers** | Reverse-proxy errors at the edge, new processes and listening ports on the host, a network route that differs from the approved one, and any state-changing endpoint that answers without a credential. | Traffic moves to a hardened backend and moves back on recovery. | **built, not yet run** on an enrolled host. Rehearsed with a real NGINX: every request was served through the switch after one retry. |
| **MCP servers and AI agents** | Each tool call is recorded from both sides, the agent's client and the tool server. BLU4 notices a call outside the agent's grant, a tool list that changed since enrolment, and a burst of writes. Arguments appear only as keyed digests, never as content. | Read tools keep working. Each write waits for a person to approve that exact call. | **measured on fixtures**: 36 of 36 calls seen on both sides on a test agent and server. Not yet run with a production agent. |
| **Laptops and workstations** | New listening ports, new startup items and new outbound destinations. The sensor reads socket tables and folder entry names. It opens no file contents and makes no network connection. | Advisory only. It writes a plain note and changes nothing on the machine. | **measured** on one Linux machine: six observations, verified in both shells. Not yet run on macOS or Windows. |
| **Clusters and service meshes** | Planned: workload changes and connections between services that were never seen before. Two sensors on the same node will count as one, because they share the same failure. | Planned: per workload, never cluster-wide. | **design**. Not built. |

Four more signals cut across those systems. They were built for attackers that arrive as many fast, coordinated clients, where no single request looks wrong.

| Signal | What the sensor notices | What stays private | Status |
| :--- | :--- | :--- | :--- |
| **Request tempo** | How fast and how often clients ask, never what they ask for. Speed alone does not fire it: a health check is fast too. It also needs failures close together from one source, or a rush on endpoints nobody has used before. On the host it notices a program holding a connection to a model API the owner never accepted for it. | Client addresses, paths and counts stay on the sensor. Only a digest leaves. Thresholds are written down before any run and are not published. | **measured** on legitimate traffic: the range's 11 benign sessions through a real NGINX gave 32 reports, none firing. **built, not run** against a preregistered attack chain. |
| **Decoys** | A touch on something no legitimate client uses: a path the service already refuses, a credential enrolled nowhere, an MCP tool granted to no agent. One touch can raise an alert. A hold still needs two planes. | Each install draws its own decoys and keeps them to itself. No decoy answers with real data. | **measured** on legitimate traffic: the same 11 sessions touched none. **built, not run** on an enrolled host. |
| **Sign-ins and API keys** | Bursts of failed sign-ins, pressure on account recovery, a sign-in or a key used from a network never seen for it, and one of the owner's own keys turning up in the owner's own repositories. | It reads audit logs and key IDs, never a secret or a token. A source address is cut to its network and keyed before anything is stored. | **built, not run**: tested on local stand-ins, with no live sign-in system or key provider. No public format note yet. |
| **Fleet view** | The same source or the same kind of decoy showing up on several systems within a short window. A notice is evidence for the why view. It cannot start or extend a response. | Receivers exchange keyed digests. No address, path or token leaves a receiver. | **measured** over loopback: 1,000 sensors into one receiver with no silent loss. 99 in 100 deliveries arrived within 33 s against a target of 5 s, so that target was **missed**. |

Tempo cannot see an attacker who works at a person's pace. That is the trade the rule makes: a swarm that slows down that far has given up the reason to be a swarm. Decoys and the other sensors are there for the patient case.

Sensors send their observations to the receiver over mutual TLS. The receiver accepts only the next record in each sensor's chain and records a gap as blind. In a loopback test it caught 100 of 100 injected gaps, replays and reorders. It has not yet run between two machines.

[Sensor kit and coverage map](docs/research/blu4-sensor-kit-v1.md) · [Tempo rule](docs/research/blu4-tempo-v1.md) · [Decoy sensors](docs/research/blu4-decoy-sensors-v1.md) · [Fleet tier](docs/research/blu4-fleet-v1.md)

#### What an operator sees

- **A coverage map.** For each protected system: which sensors are live, when each last reported, and where BLU4 is blind. It is built only from signed observations.
- **Why a decision was made.** `predator-verify blu4-why` explains a hold or would-hold after verifying it: which sensor said what and when, what was not cited, which sensor later reported healthy, and what the receiver did.
- **Agree or disagree, signed.** An operator answers a decision with one command. The answer is a signed record under its own operator key, so judging a decision stays separate from authorising one. These answers are the evidence a rule needs to move up the ladder.
- **Recordings that replay.** The observations a run delivered can be recorded and replayed offline with the network blocked, so a proposed rule is tested against real history before it sees live traffic.
- **What mattered in a decision.** A replay comparison answers one question about one decision: would the rule have reached the same result without this report? It reproduces the recorded decision first, and says "Replay unavailable" if it cannot.
- **One sealed file per incident.** When a response ends, the receiver puts every record of it in one bundle: what was seen, each step's apply, confirm and undo, and the permissions it acted under. The verifier prints it as a timeline and lists what was still in force at the close. A bundle holds names, digests, counts and times. It never holds an address or a key.

[Why view and operator answers](docs/research/blu4-why-v1.md) · [Replay recording format](docs/research/blu4-replay-recording-v1.md) · [Replay comparison](docs/research/blu4-replay-comparison-v1.md) · [Incident bundle](docs/research/blu4-incident-bundle-v1.md)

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

All four are **measured on fixtures** on a loopback copy of the range. A second range run is written down for swarms of scripted workers, scored as the difference between response on and response off. No scored range run exists yet. [Finding, regression and gate records](docs/research/r4d-findings-v1.md) · [Range scoreboard format](docs/research/blu4-range-scoreboard-format.md)

#### What has and has not been proven

Three labels, used the same way in every row. **Measured** means a number came out of a run. **Built, not run** means the code and its tests exist and the real thing has not been exercised. **Design** means written down only. The last column says where a run happened and what is still missing.

| Claim | Status | Where it ran, and what is missing |
| :--- | :--- | :--- |
| One signed chain, from two observations through a hold, safe mode and recovery, verifies offline | **measured** | Test keys, one Linux machine, both command-line shells |
| The verifier shells agree on every shared BLU4 case: 17 contract, 15 ladder, 9 why-view and 16 incident-bundle | **measured** | Linux, Python 3.13 and Node.js 24. macOS, Windows, Firefox and Safari not run |
| The acceptance chain on an owned guest: observation, would-hold, hold, cutover, recovery | **measured**, by its run log | One Aether-owned WSL2 guest. Its records are not published here yet, so this row cannot be checked from this repository |
| The full web pack chain: install, coverage, would-hold, hold, safe mode under load, recovery, undo | **measured** | One rehearsal in a Linux development container, with an in-process route stand-in. Not on an enrolled host |
| The read adapter reading a running receiver, with every record it returns verifying | **measured** | The same rehearsal: 139 snapshots, 89 of 89 records pass |
| The read-only console shows each state correctly and makes no request beyond its own origin | **measured** | Signed test data, headless Chromium on Linux |
| Automatic safe mode, slow and tarpit, the jump onto a clean backend, and swarm mode each do what the [rehearsal table](#blu4-automatic-response) says | **measured** | One run each in a Linux container over loopback, with a stand-in for the promotion ladder and local clients for traffic. Not on an enrolled host, and not against a preregistered attack chain |
| Tempo and decoy sensors stay quiet on legitimate traffic | **measured** | The range's 11 benign sessions through a real NGINX in a container. Not run against an attack chain |
| No sequence of responses gets past a budget limit | **measured** | Property tests with a stand-in for Scrambler. No receiver enrols a budget yet |
| Fleet transport carries 1,000 sensors with no silent loss | **measured**, one target **missed** | Loopback, one receiver core. 99 in 100 deliveries within 33 s against a 5 s target |
| Sign-in and key sensors, and their two responses | **built, not run** | Tested on local stand-ins. No live sign-in system or key provider |
| An automatic response on an enrolled host | **built, not run** | Needs an owner to enrol it and a rule at hold |
| Any rule promoted to hold on a real receiver | **built, not run** | The ladder is tested. No owner has signed a promotion on a real receiver |
| A scored attack-and-defense range run | **built, not run** | The first run is frozen and the swarm run is written down. Neither has been scored |
| The console reading a live receiver | **built, not run** | The adapter exists. The console does not call it yet |
| BLU4 holding a real production service | **built, not run** | No production service has been enrolled |
| Clusters and service meshes | **design** | Planned. Not built |
| An upstream provider to absorb a bandwidth flood | **design** | The origin can be locked to its own front tier. No provider is wired in |

<a id="what-blu4-does-not-do-yet"></a>

#### What BLU4 does not do yet

- **It is not acting on any real system.** No rule has been promoted to hold on a real receiver. Every response here has run only as a rehearsal or an acceptance test.
- **It has not been scored against an attack.** The rehearsals used local clients. No preregistered R4D chain and no swarm of agents has been run against it.
- **It is not a service for absorbing bandwidth floods.** BLU4 can lock an origin so that only its own front tier reaches it, and move the front door when one is flooded. In a loopback rehearsal the new door was serving 0.15 s after the signal. A flood larger than the host's own link has to be absorbed upstream, and no provider is wired in.
- **Moving the front door costs legitimate clients something.** They keep failing against the old address until their DNS cache expires. In each of three rehearsal runs, 40 of about 2,700 benign requests failed, all of them in that window. The lab cache lasted 5 s. An ordinary 60 s cache makes the window twelve times longer.
- **Swarm mode makes new visitors wait.** It paces every client the host has not seen before, and that includes real ones.
- **A swarm episode cannot be sealed into an incident bundle yet.** The bundle covers slow, tarpit, jump and safe mode.
- **Sign-in and key responses only record what they would do.**
- **The console reads test data only.**
- **Nothing in BLU4 has run on macOS or Windows, or between two machines.** Every BLU4 count above came from one Linux container or one owned guest, run by hand.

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

The recording covers the safe-mode path only. The smaller response steps have their own [rehearsal table](#blu4-automatic-response), and the numbers you can reproduce from this repository are under [Checking a BLU4 record yourself](#checking-a-blu4-record-yourself). The code behind the recording lives in Aether's private repositories. On 5 December 2026 its combined BLU4 test suites passed there in one Linux container: 1,225 tests for the receiver, sensors, console and R4D records, and 609 for Scrambler with 2 skipped. Those counts cannot be re-run from here.

[Transcript, records and how to rerun](docs/media/blu4-suite/README.md) · [Earlier route-hold pilots](docs/research/blu3-watchdog-validation.md)

#### Proposed response architecture

This is a design for the investigation side of an incident. It is separate from the [response steps](#blu4-automatic-response) above, which exist in code.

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

<a id="the-pri