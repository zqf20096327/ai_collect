<div align="center">

<p align="left">
  <img src="images/fde-guide-banner.png"
       alt="Forward Deployed Engineer Banner"
       width="100%"/>
</p>

# Forward Deployed Engineer

## The Complete Engineering Guide

### From Customer Discovery to Production Engineering and Enterprise Value Realization

![Level](https://img.shields.io/badge/Level-Practitioner%20to%20Advanced-2b5cff?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Enterprise%20AI-0d1530?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-AWS--centric-0f1a33?style=flat-square)
![Format](https://img.shields.io/badge/Format-Field%20Engineering%20Handbook-2b5cff?style=flat-square)

**Discover. Architect. Engineer. Deploy. Operate. Deliver Value.**

[Engagement Lifecycle](#3-the-fde-engagement-lifecycle) · [Engineering Architecture](#7-solution-architecture-and-architectural-decision-making) · [Capstone](#24-integrated-capstone-enterprise-agentic-service-operations-platform) · [Field Readiness](#25-field-readiness-and-mastery-assessment)

</div>

---

## About this guide

Forward Deployed Engineering is a customer-embedded engineering discipline that converts complex business problems into secure, reliable, adoptable production solutions. A Forward Deployed Engineer (FDE) combines customer discovery, domain understanding, architecture, hands-on software engineering, production operations and business-value realization. The role is not defined by a particular framework or model provider; it is defined by the ability to close the gap between technology capability and customer outcomes.

This guide is a comprehensive, practitioner-oriented **Forward Deployed Engineering handbook** designed to equip engineers with the mindset, architectural expertise, engineering capabilities and execution frameworks required to work directly with enterprise customers, navigate ambiguity, make informed architectural decisions, and design, build, deploy and operate secure, scalable and reliable AI-enabled systems that deliver measurable business value under real-world production constraints.

The companion leadership initiative, [Forward Deployed Engineering — Practice & Delivery Model](https://github.com/sanjoykumarmalik/forward-deployed-engineering), addresses establishment and scaling of an FDE practice. This guide addresses the engineer's execution responsibility within an engagement. Organizational structures, pricing and commercial matters appear only where they affect field execution.

### Who should use this guide?

| Audience | Expected outcome |
|:---|:---|
| Aspiring Forward Deployed Engineer | Develop the complete customer-to-production engineering skill set |
| Software / Full-Stack Engineer | Extend implementation capability into discovery, AI integration and production ownership |
| AI / GenAI / Agentic AI Engineer | Engineer governed intelligence and measurable business workflows, not just demonstrations |
| Solution / Principal Architect | Translate architecture decisions into executable vertical slices and evidence |
| Technical Lead / Engineering Manager | Coach engineers, review deliverables and assess field readiness |

## Learning Outcomes

By completing this guide and the integrated capstone, you should be equipped with the following competencies:

| Competency Domain | Learning Outcomes |
|:---|:---|
| **Customer Discovery & Value Engineering** | Discover, frame and quantify enterprise business problems, qualify AI opportunities, establish measurable baselines and formulate business value hypotheses. |
| **Solution Architecture & Decision Engineering** | Design technically feasible, scalable and compliant enterprise solutions with defensible architectural decisions, explicit scope boundaries and formal acceptance criteria. |
| **Environment & Data Readiness** | Establish secure engineering environments, governed data access, environment isolation and compliance readiness before committing to implementation. |
| **AI-Native Software Engineering** | Apply spec-driven development, rapid prototyping and full-stack engineering practices to accelerate production-oriented solution development. |
| **Enterprise AI & Agentic Engineering** | Architect and engineer LLM-powered applications, enterprise RAG systems, intelligent agents, multi-agent workflows and governed enterprise integrations. |
| **PoC & Controlled Pilot Execution** | Validate critical hypotheses through timeboxed proofs of concept and demonstrate workflow effectiveness through controlled operational pilots. |
| **Production Engineering & Deployment** | Harden, validate and deploy enterprise AI solutions through controlled production rollout, DevSecOps practices and evidence-driven governance gates. |
| **Security, Governance & Production Assurance** | Embed security, responsible AI, regulatory compliance, guardrails, evaluation and risk management throughout the engineering lifecycle. |
| **Reliability, Observability & AI FinOps** | Operate enterprise AI systems against defined reliability, scalability, performance, observability and cost-efficiency objectives. |
| **Operational Transition & Service Ownership** | Enable sustainable customer ownership through knowledge transfer, operational acceptance, support readiness and explicit residual risk acceptance. |
| **Business Value Realization** | Measure and audit realized business outcomes, adoption, operational improvements and ROI against established baselines. |
| **Field Intelligence & Engineering Industrialization** | Transform customer-specific engineering experiences into reusable reference architectures, frameworks, connectors, workflow accelerators and product and platform capabilities. |

> **Ultimate Learning Outcome:** Develop the end-to-end engineering competency to transform ambiguous enterprise business problems into secure, scalable, reliable and governable production AI solutions that deliver measurable business value, while continuously converting field experience into reusable engineering capabilities.

### How to use the guide

Read Sections 1–6 before taking ownership of a customer opportunity. Use Sections 7–15 while designing and building a vertical slice. Use Sections 16–21 before and during production rollout. Return to Sections 3 and 22–27 throughout the engagement. Work on one cumulative capstone rather than building isolated demonstrations. Every technical exercise should produce an artifact, an executable test or measured evidence. A checklist is not evidence that a control works.

The guide is technology-neutral at the decision level and AWS-centric in its illustrative implementations. AWS service combinations are examples, not mandatory prescriptions or verified regional availability. Check current service capabilities, quotas, regional support, organizational policy and prices before implementing. All sample workloads, metrics, budgets, decisions and records are illustrative unless explicitly measured in your own environment.

## Table of contents

- [Part I — Field engineering foundations](#part-i--field-engineering-foundations)
  - [1. FDE engineering mindset and role mastery](#1-fde-engineering-mindset-and-role-mastery)
  - [2. FDE execution framework](#2-fde-execution-framework)
  - [3. The FDE Engagement Lifecycle](#3-the-fde-engagement-lifecycle)
  - [4. Running customer discovery](#4-running-customer-discovery)
  - [5. Opportunity assessment and technical feasibility](#5-opportunity-assessment-and-technical-feasibility)
  - [6. Scoping, requirements and acceptance contracts](#6-scoping-requirements-and-acceptance-contracts)
- [Part II — Architecture and production-oriented engineering](#part-ii--architecture-and-production-oriented-engineering)
  - [7. Solution architecture and architectural decision-making](#7-solution-architecture-and-architectural-decision-making)
  - [8. AI-native SDLC and spec-driven development](#8-ai-native-sdlc-and-spec-driven-development)
  - [9. Full-stack engineering for enterprise AI applications](#9-full-stack-engineering-for-enterprise-ai-applications)
  - [10. Enterprise data and knowledge architecture](#10-enterprise-data-and-knowledge-architecture)
  - [11. LLM, prompt and context engineering](#11-llm-prompt-and-context-engineering)
  - [12. Enterprise RAG and retrieval engineering](#12-enterprise-rag-and-retrieval-engineering)
  - [13. Agentic AI engineering and the agent execution layer](#13-agentic-ai-engineering-and-the-agent-execution-layer)
  - [14. MCP, APIs and governed tool execution](#14-mcp-apis-and-governed-tool-execution)
  - [15. Advanced agentic workflows and multi-agent systems](#15-advanced-agentic-workflows-and-multi-agent-systems)
- [Part III — Production deployment and assurance](#part-iii--production-deployment-and-assurance)
  - [16. Enterprise cloud architecture and DevSecOps](#16-enterprise-cloud-architecture-and-devsecops)
  - [17. Security, governance, guardrails and responsible AI](#17-security-governance-guardrails-and-responsible-ai)
  - [18. AI evaluation, testing and production readiness](#18-ai-evaluation-testing-and-production-readiness)
  - [19. AI observability, AgentOps, LLMOps and troubleshooting](#19-ai-observability-agentops-llmops-and-troubleshooting)
  - [20. Performance engineering, scalability and AI FinOps](#20-performance-engineering-scalability-and-ai-finops)
  - [21. Customer adoption, value realization and ownership](#21-customer-adoption-value-realization-and-ownership)
- [Part IV — Scaling, fieldcraft and mastery](#part-iv--scaling-fieldcraft-and-mastery)
  - [22. Enterprise scaling, platform engineering and productization](#22-enterprise-scaling-platform-engineering-and-productization)
  - [23. Advanced fieldcraft, complex engagements and crisis engineering](#23-advanced-fieldcraft-complex-engagements-and-crisis-engineering)
  - [24. Integrated capstone: Enterprise Agentic Service Operations Platform](#24-integrated-capstone-enterprise-agentic-service-operations-platform)
  - [25. Field readiness and mastery assessment](#25-field-readiness-and-mastery-assessment)
- [Part V — Field reference and templates](#part-v--field-reference-and-templates)
  - [26. Reusable field engineering templates](#26-reusable-field-engineering-templates)
  - [27. Enterprise FDE Lifecycle — Engineering Capability & Execution Traceability](#27-enterprise-fde-lifecycle--engineering-capability--execution-traceability)
  - [28. Field engineering principles and takeaway](#28-field-engineering-principles-and-takeaway)
  - [Community engagement](#community-engagement)

---

## Part I — Field engineering foundations

## 1. FDE engineering mindset and role mastery

### 1.1 What makes the role distinctive?

An FDE works where business intent, enterprise constraints and engineering reality meet. The engineer must be able to understand a customer's operation, expose hidden assumptions, select the simplest viable architecture, implement it, demonstrate progress and collaborate with the accountable owners of production systems.

| Role | Typical primary emphasis | FDE responsibility at the interface |
|:---|:---|:---|
| Business analyst | Requirements and process analysis | Validate the problem and convert it into executable engineering work |
| Solution architect | Architecture and decision integrity | Own trade-offs and demonstrate feasibility through implementation |
| Software engineer | Software correctness and delivery | Build customer-specific, secure, observable vertical slices |
| Data / AI engineer | Data and intelligence quality | Integrate evidence, model behavior and workflow controls |
| SRE / platform engineer | Operational reliability | Design for operability and partner on readiness and recovery |
| Product manager | Product direction and prioritization | Translate field signals into generalized product opportunities |

An FDE may perform several of these functions but does not automatically inherit every approval authority. Legal, security, data ownership, production access, commercial commitments and operational risk decisions remain with designated accountable owners.

### 1.2 Seven execution disciplines

1. **Customer and domain engineering:** understand workflows, actors, decisions and business economics.
2. **Problem engineering:** separate symptoms from root causes and quantify the opportunity.
3. **Architecture decision engineering:** choose patterns against explicit constraints and evidence.
4. **AI-native software engineering:** build reliable systems quickly with governed AI-assisted development.
5. **Production engineering:** secure, test, deploy, monitor and recover the solution.
6. **Value engineering:** demonstrate adoption, effectiveness and economic outcomes against baselines.
7. **Institutional learning:** transfer ownership and generalize recurring field patterns into reusable assets.

<p align="left">
  <img src="images/customer-reality-to-reusable-capability-flow.png"
       alt="Seven execution disciplines"
       width="100%"/>
</p>

### 1.3 Outcome ownership without uncontrolled commitments

Own the evidence and engineering decisions within your mandate. Be explicit about dependencies and escalation. Never promise production readiness based on a demo, commit to a data transfer without approval, guarantee model accuracy without evaluation, or implement an irreversible action without the appropriate authorization.

| Decision | FDE action | Required accountable partner |
|:---|:---|:---|
| Implementation pattern within approved constraints | Decide and document | Technical lead as required |
| Access to customer data | Request and justify | Data owner / security |
| Change to risk appetite or architecture exception | Recommend and escalate | Architecture / risk authority |
| Release to production | Prepare evidence and request approval | Service owner / release authority |
| Business benefits and acceptance | Measure and communicate | Business sponsor / process owner |

**Practice:** Write a one-page engagement charter that identifies outcomes, responsibilities, decision rights and escalation paths. Explain what you will not do without customer approval.

## 2. FDE execution framework

### 2.1 The outcome-to-evidence mental model

A feature is a means, not a result. Start with the business outcome, identify the workflow that can change it, design an intervention, and define the evidence required to justify continued investment. Work in small, inspectable increments that close uncertainty early.

| Question | Engineering response |
|:---|:---|
| Why is this opportunity important? | Value hypothesis, baseline and sponsor |
| What happens in the workflow today? | Current-state map and exception taxonomy |
| What can we realistically change? | Target workflow, system boundaries and feasibility |
| How will we know it works? | Acceptance contract and evaluation dataset |
| How will it survive production? | Assurance, operability and recovery plan |
| Who owns it after delivery? | Operational acceptance and transfer plan |

### 2.2 Eight execution activities

The practitioner execution model is **Discover → Design → Engineer → Validate → Deploy → Operate → Realize Value → Scale and Transfer**. These are recurring engineering activities, not a waterfall: discovery and validation continue throughout implementation, operations and scaling.

The eight-stage Enterprise FDE Engagement Lifecycle in the next section defines customer-facing milestones and seven governance gates. The eight activities describe work conducted within and across those milestones. They are complementary, not competing process models.

### 2.3 Working cadence and ambiguity management

Maintain a current decision log, risk and dependency register, working backlog, evidence pack and customer-facing outcome summary. Agree a cadence for short engineering demonstrations, issue resolution, stakeholder reviews and formal gate decisions. Escalate material blockers with options, recommendation, impact and decision deadline.

Separate **FACT** (observed evidence), **ASSUMPTION** (working belief), **HYPOTHESIS** (testable proposition) and **UNKNOWN** (unresolved information). For every consequential assumption, assign an owner, validation method and expiry or review date. Choose a technical spike when it removes a critical uncertainty; do not turn exploratory work into unbounded product development.

## 3. The FDE Engagement Lifecycle

### 8-Stage Enterprise FDE Engagement Lifecycle — Regulated & Complex Deployment Model

The lifecycle is the customer-facing execution architecture of this handbook: eight stages, seven explicit governance gates (G1–G7), parallel architecture and environment/data workstreams, scoped rework and a continuous value realization and field intelligence loop. It is designed for complex and regulated deployments, where compliance, access, production hardening and transfer of residual risk require independent evidence and authorization. Tailor gate depth to the engagement's risk class and applicable organizational requirements; no tailoring permits bypassing mandatory controls.

The diagram below translates the supplied visual architecture and written routing rules into self-contained Mermaid. Solid arrows represent delivery or governance routing; dashed arrows represent field intelligence and telemetry. G4 approval leads to Stage 5 (pilot), not directly to Stage 8; the written stage contract governs this route. G3 is a convergence gate and requires both G2 approval and Stage 3 readiness.

<p align="left">
  <img src="images/stage-gate-delivery-lifecycle-flow.png"
       alt="8-Stage Enterprise FDE Engagement Lifecycle"
       width="100%"/>
</p>

### 3.1 Stage contracts and decision gates

| Stage | Objective | Required Evidence / Deliverables | Exit Decision / Governance Gate |
|:---|:---|:---|:---|
| 1. Problem Framing & Value Discovery | Establish a high-value, measurable business problem aligned to strategic priorities and regulatory boundaries | Discovery brief, current-state process map, stakeholder & RACI map, quantitative baseline, value hypothesis, assumption & risk log | **G1 — Problem & Value Sign-Off:** Executive sponsor and problem owner approve the problem definition, baseline metrics and value hypothesis |
| 2. Solution Architecture & Compliance Design | Define a bounded, technically feasible and compliant target architecture with explicit success criteria | Scope boundary, functional & non-functional requirements, formal Acceptance Contract, Architecture Envelope, ADRs, threat model, data classification & privacy impact assessment (DPIA) | **G2 — Architecture & Compliance Approval:** ARB, InfoSec and sponsor approve target design, scope and acceptance criteria |
| 3. Environment & Data Readiness (Parallel / Pre-Build Gate) | Provision compliant environments, governed data access and security controls before engineering velocity is committed | Provisioned sandbox/staging environments, signed Data Processing Agreement (DPA) / data access approvals, IAM/RBAC policies, synthetic or masked test datasets, CI/CD & audit logging setup | **G3 — Build Readiness Clearance:** InfoSec and platform owners certify environment isolation, data governance compliance and developer access; G2 must also be approved |
| 4. Hypothesis Validation & Prototyping (PoC) | De-risk critical technical, algorithmic or workflow assumptions through a rapid, bounded vertical slice | Reproducible vertical slice, benchmark & evaluation report (accuracy, latency, edge cases), documented limitations, live stakeholder demo, technical decision record | **G4 — Pilot Authorization:** Sponsor and technical lead confirm hypothesis is sufficiently validated for a controlled user pilot, or trigger Pivot / Stop |
| 5. Controlled Operational Pilot | Validate end-to-end workflow efficacy, human-in-the-loop controls and operational constraints with a bounded user cohort | Pilot charter, approved user cohort & training guide, live telemetry & audit trails, user acceptance testing (UAT) sign-off, failure-mode & rollback plan | **G5 — Production Rollout Authorization:** Business, risk and operations leads approve readiness for controlled production cutover, or Hold / Pivot / Stop |
| 6. Production Hardening & Controlled Rollout | Scale from pilot cohort to full production load while proving reliability, security posture and SLO adherence | Production cutover & rollback runbook, penetration test / compliance attestation, load & resilience test results, production SLO/SLA burn-in report, hypercare incident log | **G6 — Operational Readiness Sign-Off:** Production system meets stability, security and SLO thresholds over the hypercare period |
| 7. Operational Transition & Service Handover | Transfer complete, sustainable technical and operational ownership to customer/internal run teams without single-point FDE dependency | System & incident runbooks, access & escalation matrix (RACI), operational acceptance certificate, administrator & support training completion, prioritized backlog, documented residual risks | **G7 — Service Ownership Acceptance:** Receiving engineering/operations owner formally signs off on Tier 1–3 support and lifecycle ownership |
| 8. Value Realization & Field Intelligence Loop | Verify realized business outcomes against baseline and convert field learnings into reusable platform and product assets | 30/60/90-day KPI & ROI impact audit, sanitized field feedback records, product/platform roadmap PRs or backlog items, reusable reference architectures/accelerators | **Continuous Governance:** Product/platform owners formally triage each item (Accept, Defer, Reject, or Promote to Core Asset) and close the loop with field teams |

DPA, DPIA, penetration tests and compliance attestations must be scoped according to the applicable legal, contractual and organizational requirements; where an artifact is not applicable, record the rationale and authorized decision rather than asserting universal legal obligations. Gate evidence must be versioned, attributable and reviewable. The FDE assembles evidence and recommends a decision; designated authorities approve within their mandates. For G6, assign the production service owner and relevant security/operations approvers during scoping. A gate may return **Go**, **Hold**, **Rework**, **Pivot** or **Stop**. Record the decision, evidence, residual risks, conditions, accountable approvers and review date.

### 3.2 Stage 1 — Problem Framing & Value Discovery

**Inputs:** sponsor intent, customer contacts, initial opportunity statement, approved access and strategic/regulatory boundaries. **Activities:** conduct interviews and workflow shadowing, map the current process, inspect sample data with permission, identify root causes, quantify baseline and variability, discover integration and organizational constraints. **Outputs:** discovery brief, stakeholder and RACI map, workflow map, quantitative baseline, value hypothesis and assumption/risk log. **Failure modes:** starting with a chosen model, confusing a stakeholder request with a validated business need, or collecting sensitive data unnecessarily.

The detailed discovery method and questions are in [Section 4](#4-running-customer-discovery). G1 requires executive sponsor and problem owner sign-off on the problem, measured baseline and value hypothesis. Where a baseline is missing, Hold and collect it; do not make unsupported ROI claims. Only after G1 can Stages 2 and 3 formally proceed in parallel.

### 3.3 Stage 2 — Solution Architecture & Compliance Design

**Inputs:** accepted problem, baseline and constraints. **Activities:** prioritize use cases, establish functional and non-functional requirements, choose the intelligence pattern, define a minimum vertical slice, identify high-risk dependencies, model security boundaries, document alternatives and align acceptance criteria. **Outputs:** scope boundary, formal Acceptance Contract, Architecture Envelope, solution architecture blueprint, ADRs, threat model, data classification, applicable DPIA, feasibility record and evaluation plan. **Exit:** G2 approval by ARB, InfoSec and sponsor on design, scope and acceptance criteria. G2 alone is not authorization for a full PoC build.

Scope must state what is explicitly excluded, what decisions remain human-controlled, and what would justify re-scoping. A PoC is not permission to build the entire product. See [Sections 5](#5-opportunity-assessment-and-technical-feasibility), [6](#6-scoping-requirements-and-acceptance-contracts) and [7](#7-solution-architecture-and-architectural-decision-making).

### 3.4 Stage 3 — Environment & Data Readiness (Parallel / Pre-Build Gate)

**Inputs:** G1-approved problem, provisional architectural requirements, data inventory and platform/security policies. Run concurrently with Stage 2, progressively reconciling environment and data controls against the approved design. Request approvals and provision only what the responsible owners permit; parallel execution does not authorize access to live or sensitive data.

| Readiness workstream | Evidence required before G3 |
|:---|:---|
| Environment isolation | Approved sandbox/staging, network boundaries, permitted egress, tenant isolation and environment separation; VPC/private or air-gapped controls where required |
| Data governance | Data inventory/classification, signed applicable DPA or access approvals, retention and residency controls, approved synthetic or masked datasets |
| Identity and access | Named identities, least-privilege IAM/RBAC, service identity scopes, access approval records and revocation procedure |
| Engineering enablement | Approved source control, dependency/model access, CI/CD, secrets handling and deployment permissions |
| Auditability | Audit logging enabled and verified, trace correlation, access/retention policy and evidence location |
| Convergence with G2 | Approved architecture and acceptance criteria reconciled with provisioned controls; open dependencies and exceptions recorded |

**G3 — Build Readiness Clearance:** InfoSec and platform owners certify isolation, governed data and developer access, with G2 approval as a prerequisite. Hold on unresolved access, DPA, isolation or architecture approval. Rework Stage 3 for readiness gaps; return to Stage 2 when the approved design must change. Approved synthetic-only exploration can occur before G3 if permitted, but the committed PoC sprint starts only after G3. Track blocked time separately from sprint execution; never bypass controls to preserve velocity.

### 3.5 Stage 4 — Hypothesis Validation & Prototyping (PoC)

Start the committed PoC sprint only after G3 clears both architecture and environment/data readiness. A PoC is a timeboxed experiment designed to retire one or more material uncertainties. It is not a pilot, production commitment or measure of enterprise readiness. A prototype may demonstrate an interaction; a PoC must also test a stated hypothesis with evidence.

**Example hypothesis:** An authorization-aware retrieval workflow can return a supported answer for a representative set of service-desk policy questions without revealing another tenant's documents, within an agreed latency and cost envelope.

| Illustrative five-day sprint | Work | Evidence |
|:---|:---|:---|
| Day 1 | Agree hypothesis, baseline, fixtures, success/failure thresholds and constraints | PoC charter; approved test inputs; decision log |
| Day 2 | Implement minimal end-to-end path with mocks where appropriate | Executable slice; interface contracts |
| Day 3 | Integrate real approved dependencies; expose critical failure modes | Integration logs; permission checks |
| Day 4 | Run repeatable evaluations, negative tests and latency/cost observations | Versioned results; limitations and traces |
| Day 5 | Demonstrate against agreed scenarios; review trade-offs and next step | PoC report; G4 pilot authorization or hold/pivot/stop decision |

A sprint may be shorter or longer depending on approvals and integration risk. Use synthetic or approved de-identified data. Keep mocks visible. Do not label simulated outcomes as measured. If the hypothesis fails, document why and stop, pivot or run a justified follow-up experiment. Success means uncertainty was reduced, even if the proposed solution is rejected.

**PoC exit checklist:** [ ] Hypothesis and baseline agreed; [ ] repeatable demonstration; [ ] reproducible evaluation; [ ] negative test results reviewed; [ ] constraints and unsupported scenarios documented; [ ] pilot dependencies and operational gaps identified; [ ] G4 decision recorded by sponsor and technical lead.

### 3.6 Stage 5 — Controlled Operational Pilot

A pilot validates a bounded production-like workflow with representative users, data and operational constraints under explicit controls. Unlike a PoC, it tests real adoption, workflow fit, service reliability and organizational readiness, not just technical feasibility. It may operate in shadow mode, read-only mode, assisted decision mode or limited live execution depending on risk.

| Pilot design area | Required decision |
|:---|:---|
| Cohort and coverage | Representative user groups, workflows, languages and failure scenarios; exclusions recorded |
| Exposure | Shadow, read-only, human-reviewed, limited live actions, or another approved mode |
| Duration and sampling | Enough representative transactions and operational conditions for meaningful evidence |
| Baseline and metrics | Task quality, time saved, escalation, adoption, latency, cost, incidents and safety |
| Control boundaries | Data permissions, access, rate limits, spend ceilings, approvals and rollback triggers |
| Human fallback | Named operators, manual process and escalation channel |
| Monitoring and response | Dashboard, incident response, decision cadence and reporting owner |
| Graduation criteria | Pre-agreed quality/safety criteria, operability evidence and sponsor acceptance |

**Pilot playbook:** authorize cohort and exposure; instrument baseline; train participants; establish feedback channels; launch in the safest useful mode; review failures by severity; adjust only under change control; rerun regression tests; compare outcomes against baseline; assess operational and security readiness; record G5 decision. A favorable pilot result is necessary but not sufficient for production release. G5 authorizes controlled production rollout, not general availability or service ownership acceptance. Business, risk and operations leads must approve the UAT evidence, progressive rollout and rollback plan. Record Hold / Pivot / Stop when the acceptance criteria are not met.

Illustrative pilot acceptance thresholds for the service operations capstone (replace with customer-approved values): correct routing >= 95% on the agreed labeled sample; grounded answer support >= 95%; zero observed critical cross-tenant disclosures in the specified adversarial suite; p95 interactive response <= 5 seconds for the defined load; average successful-case AI cost <= $0.10; at least 70% of eligible pilot users complete a target workflow weekly. These are proposed goals, not results or guarantees. Document sample size, confidence limitations, exceptions and denominator definitions. Safety blockers override aggregate success metrics.

### 3.7 Stage 6 — Production Hardening & Controlled Rollout

Stage 5 proves workflow fit with a bounded cohort; Stage 6 proves the production service can meet its approved scale, security, disaster recovery and reliability requirements. Pilot success does not justify unrestricted production exposure. G5 authorizes a controlled rollout; pre-cutover blocking controls must pass before the next production exposure, with remaining stability evidence collected during hypercare.

| Hardening / rollout area | Required evidence |
|:---|:---|
| Cutover and rollback | Versioned production cutover runbook, deployment waves/canary, health checks, rollback thresholds and verified rollback procedure |
| Security and compliance | Required penetration test findings resolved or formally accepted if non-blocking, compliance attestation where applicable, least-privilege access review |
| Scale and resilience | Representative load and stress tests, dependency failure tests, backup/restore and DR evidence against agreed RTO/RPO |
| AI assurance | Versioned model/retrieval/tool regression tests, safety and authorization checks, fallback and human escalation paths |
| SLO/SLA burn-in | Defined hypercare window, workload and SLO thresholds, error-budget/incident evidence, latency and cost observations |
| Hypercare | Named incident owners, escalation cadence, incident log, containment and recovery evidence, open risk review |

**G6 — Operational Readiness Sign-Off:** stability, security and SLO thresholds are met over the agreed hypercare period; accountable production/security/operations owners approve the evidence under the engagement's RACI. Hold or roll back on critical failures. Route hardening gaps to Stage 6, workflow/calibration gaps to Stage 4 or 5, and material design changes to Stage 2 with revalidation of affected gates. Only then proceed to formal operational transition at Stage 7. See Sections 16–20 for implementation and assurance methods.

### 3.8 Stage 7 — Operational Transition & Service Handover

Handoff is an engineering process, not a final presentation. Begin designing the transfer during scoping; formal operational transition follows G6. The FDE remains responsible for agreed transition support until the receiving owner accepts the service and outstanding responsibilities are assigned.

| Handoff package | Required contents |
|:---|:---|
| Architecture and configuration | Current-state diagrams, ADRs, deployed versions, configuration and dependencies |
| Source and delivery | Repository access, build/deploy instructions, release process, IaC and rollback |
| Identity and data | Ownership, access reviews, service identities, rotation and retention procedures |
| Operational support | SLOs, dashboards, alerts, on-call contacts, escalation and recovery runbooks |
| AI assurance | Model/prompt/retrieval/tool versions, evaluation suites, known limitations, change gates |
| Customer enablement | User guidance, administrator training, support knowledge, feedback channel |
| Outstanding work | Risk register, defects, backlog, exceptions, owners and expiry dates |
| Acceptance | Demonstrated recovery, operational acceptance certificate, Tier 1–3 support ownership and receiving-owner G7 sign-off |

During a reverse-shadowing session, the customer operator performs deployment, diagnosis and recovery while the FDE observes. Unresolved critical issues block operational acceptance. Archive and revoke temporary access according to agreed policy; never transfer secrets in documents. Record the owner of each service, data asset, model configuration and unresolved risk. Maintain a residual risk register with impact, mitigation, accountable owner, review/expiry date and explicit acceptance authority. The receiving engineering/operations owner must sign the operational acceptance certificate at G7; a missing signature or unresolved blocking risk means Hold, not implicit transfer.

### 3.9 Stage 8 — Value Realization & Field Intelligence Loop

Capture field intelligence and telemetry continuously from Stages 4–8, not just at closeout. Preserve discovery assumptions and the Stage 1 baseline as the reference for value realization. Product-led FDEs commonly relay evidence to product engineering; services-led FDEs also feed reusable delivery assets and reference architectures; platform-oriented FDEs feed integration and runtime capability improvements. The routing depends on the organization's ownership model.

<p align="left">
  <img src="images/field-signal-feedback-loop-flow.png"
       alt="Stage 8 — Value Realization & Field Intelligence Loop"
       width="100%"/>
</p>

Each field signal records the problem, affected workflow, evidence, impact, frequency, customer-specific constraints, proposed generalization and owner. Classify as defect, product capability gap, integration gap, usability, operational weakness, documentation or reusable pattern. Separate customer intellectual property and confidential data from reusable assets. Prioritize by severity, recurrence, reach, effort and strategic fit. Report disposition to the field team: Accept, Defer, Reject, or Promote to Core Asset (missing evidence may trigger a request for clarification before disposition). Validate that shipped improvements reduce effort or improve quality in later engagements. Product/platform owners record the formal disposition, rationale, owner and closure evidence, and communicate outcomes to the originating field team.

**Value realization:** conduct 30/60/90-day KPI and ROI impact audits (or approved equivalent checkpoints) against the G1 baseline. Record observation window, adoption, realized outcomes, operating and change costs, attribution limitations and accountable benefit owner. Distinguish released capacity from realized savings. Use sanitized product/platform roadmap PRs or backlog items and versioned reference architectures or accelerators to capture reusable lessons. A stopped engagement still requires a Stage 8 post-mortem and feedback disposition; do not invent ROI for an undeployed solution.

### 3.10 Regulated maturity upgrades and non-linear governance paths

| Architectural upgrade | Why it matters |
|:---|:---|
| Decouple Stage 2 from Stage 3 | Compliance timelines, data masking, access approvals and isolated environment provisioning do not necessarily follow engineering sprint cadence. G3 prevents the committed PoC clock from burning while prerequisites are blocked. |
| Separate Stage 5 from Stage 6 | Workflow/business fit is distinct from production scale, DR, security attestation and hypercare stability. Pilot code must meet production hardening controls before broad exposure. |
| Formalize Stage 7 residual risk and ownership | Document known edge cases and require an operational acceptance certificate and Tier 1–3 ownership at G7; avoid hidden reliance on the FDE. |
| Elevate Stage 8 business impact and feedback | Measure audited outcomes against Stage 1 baseline while converting field learning into maintained product/platform assets. |

| Routing rule | Execution contract |
|:---|:---|
| Parallel execution — Stages 2 & 3 | G1 opens both workstreams; G2 approved design and Stage 3 environment/data evidence converge at G3. No committed PoC build before clearance. |
| Scoped rework — G4, G5, G6 | Return to Stage 2 for scope/architecture changes; Stage 4 for hypothesis/calibration gaps; Stage 5 for workflow/UAT gaps; Stage 6 for hardening/stability gaps. G7 Hold returns to Stage 7. Revalidate affected upstream approvals, not the entire lifecycle by default. |
| Pivot to Stage 1 | Reframe if the business hypothesis is invalid or a regulatory blocker invalidates the problem boundary; re-establish baseline and G1 approval. |
| Pivot to Stage 2 | Preserve the valid business problem but change unviable architecture or data approach; reapprove G2 and reconfirm G3 before restarting affected engineering. |
| Stop | Contain any live exposure, revoke temporary permissions as appropriate, archive engagement evidence and risks, and complete a mandatory Stage 8 post-mortem even without production deployment. |
| Continuous telemetry — Stages 4–8 | Forward approved, sanitized field signals, benchmarks, compliance patterns and telemetry to Stage 8 throughout execution; product/platform owners disposition and return outcomes to the field. |

A Hold pauses advancement until the blocker is resolved; a Rework repairs an identified gap; a Pivot changes a material hypothesis or architecture; a Stop ends the engagement. A materially changed requirement, data class, threat model or approval scope invalidates affected prior gate evidence. Re-enter the relevant gate rather than treating historical approval as perpetual permission. The diagram and routing contract permit Stage 4 recalibration from G6 when appropriate.

### 3.11 PoC vs pilot vs production

| Dimension | PoC | Pilot | Production |
|:---|:---|:---|:---|
| Primary question | Can the hypothesis work? | Does it work safely in the target workflow? | Can the service sustainably deliver the expected value? |
| Users | Engineers / reviewers | Bounded representative cohort | Approved production population |
| Data | Synthetic or approved sample | Approved representative data | Governed live data |
| Actions | Mock or strictly bounded | Controlled and monitored | Authorized, audited, policy-bound |
| Evidence | Experiment results | Workflow and operational evidence | SLOs, ongoing assurance, adoption and value |
| Failure response | Revise or stop | Contain, revert, review | Incident response and recovery |
| Governance decision | G4 — Pilot Authorization | G5 — Production Rollout Authorization | G6 — Operational Readiness Sign-Off; G7 — Service Ownership Acceptance |

## 4. Running customer discovery

### 4.1 Discover the workflow before the solution

Interview the sponsor, process owner, frontline users, domain experts, security, data owners and existing system operators. Their incentives and knowledge differ. Use process walkthroughs and real examples rather than relying solely on abstract requirements. Capture permissioned observations and separate evidence from stakeholder opinions.

| Discovery dimension | Questions to ask |
|:---|:---|
| Business | What outcome matters? What is the cost of delay, rework or error? Who owns it? |
| Workflow | What triggers work? Who decides? Which systems and handoffs are involved? |
| Exceptions | Which cases are complex? What happens when information is missing? |
| Data | Where does truth reside? Who can see it? How current and complete is it? |
| Technology | What APIs, authentication, deployment and integration constraints apply? |
| People | What would cause users to trust, ignore or circumvent the solution? |
| Risk | Which actions are sensitive, irreversible or regulated? What is the fallback? |

Map a process as trigger → input → decision → action → outcome → exception. Quantify queue time, touch time, frequency, rework, quality and escalation rates. An average can hide tail latency or high-risk subgroups. Obtain representative examples, including rare and failed cases.

### 4.2 Running case: service operations

Suppose a customer wants an AI assistant to resolve service tickets. Discovery may reveal that the main bottleneck is not drafting responses but locating current policy and coordinating escalation. The target outcome becomes reduced handling time without reducing answer quality or exposing customer data. A possible intervention is authorization-aware retrieval plus a human-reviewed draft and governed escalation recommendation. Automatic closure is excluded until risk and value evidence justify it.

**Discovery deliverable:** a validated brief containing the current workflow, pain point, baseline, target, scope boundary, decision owner, source inventory, constraints, risk and testable hypothesis. **Exercise:** interview a simulated service desk manager, analyst and security owner; identify three contradictory assumptions and design a method to resolve each.

## 5. Opportunity assessment and technical feasibility

### 5.1 Qualify before investing

Evaluate business value, workflow fit, technical feasibility, data readiness, risk, integration effort, time-to-value and adoption readiness. Use a weighted score for prioritization only after applying non-negotiable safety, legal and access constraints. No aggregate score overrides a blocking control.

| Criterion | Illustrative weight | Evidence |
|:---|:---:|:---|
| Business value | 25% | Volume, cost, quality, strategic outcome |
| Feasibility | 20% | API access, testable integration, skills |
| Data readiness | 15% | Ownership, quality, authorization, freshness |
| Risk controllability | 15% | Risk assessment, human fallback, auditability |
| Adoption readiness | 15% | Sponsor, users, workflow integration |
| Time-to-value | 10% | Dependencies, delivery and change effort |

Score each criterion from 0 to 5 with documented evidence; compute the weighted percentage as the sum of weight × score/5. Missing evidence should reduce confidence or yield a hold, not default to a favorable score.

### 5.2 Technical feasibility spikes

Investigate high-impact uncertainties: Can identity be propagated? Can data be filtered before retrieval? Are tool writes idempotent? Can the model produce schema-valid results? Can the target latency be met at representative load? Can an existing API be safely integrated? Each spike has a question, timebox, fixture, acceptance threshold and documented outcome. A failed spike should affect the architecture decision or scope.

### 5.3 Economics and opportunity sizing

Illustrative annual workload: 60,000 tickets; eligible share 50%; adoption 70%; successful assist rate 80%; four minutes saved per successful assist; loaded labor rate $30/hour. Expected assisted successes = 16,800; released capacity = 1,120 hours; gross capacity equivalent = $33,600. This is not guaranteed cash savings. Deduct implementation, infrastructure, operational, human-review and change costs; verify whether released time is redeployed or actually removed. Track benefits separately from financial savings.

**Exercise:** compare ticket summarization, knowledge-grounded response drafting and autonomous closure. Select one initial scope, justify exclusion of the others, and identify the highest-risk assumption.

## 6. Scoping, requirements and acceptance contracts

Translate business intent into testable functional requirements, NFRs and explicit exclusions. Define the actor, trigger, expected behavior, exception, owner and evidence for each requirement. Set quality attributes early: security, tenant isolation, latency, availability, recovery, explainability, accessibility, maintainability and cost.

| Requirement | Acceptance evidence |
|:---|:---|
| Authorized analyst can retrieve tenant-specific policies | Positive and negative identity/authorization tests |
| Draft references supporting passages | Grounding evaluation with citation entailment checks |
| Ticket update requires approval | Policy integration test including rejected and expired approvals |
| Duplicate update does not create duplicate effects | Idempotency and replay test against target system |
| Model outage degrades safely | Fault injection and verified human fallback |
| Latency/cost remain within approved envelope | Load tests and attributable cost observations |

### 6.1 Scope and architecture envelope

Define business process boundary, users, data classes, permitted tools/actions, integration dependencies, deployment constraints, autonomy, security controls, quality targets and economics. The **Architecture Envelope** is the set of acceptable design choices under those constraints. Within the envelope, make trade-offs using a preference vector (for example: security and quality mandatory; then latency, cost and delivery effort prioritized). Decisions may be independent or coupled; changing tenancy can affect retrieval, identity, caching, observability and model routing simultaneously.

### 6.2 Definition of ready and done

Ready means the team has an agreed problem, acceptance contract, approved data and dependencies sufficient for the next bounded increment. Done means the increment meets agreed functionality, evaluation, security, integration, operability and documentation criteria. It does not imply full production readiness unless the production gate explicitly includes that evidence.

**Exercise:** write a spec for the service-operations vertical slice, including three exclusions, a failure-mode requirement, a testable NFR and an agreed decision owner.

---

## Part II — Architecture and production-oriented engineering

## 7. Solution architecture and architectural decision-making

### 7.1 Select the simplest adequate intelligence pattern

| Pattern | Appropriate when | Key trade-off |
|:---|:---|:---|
| Deterministic software / rules | Policy and outcomes are explicitly enumerable | Predictable and testable; less flexible with ambiguous inputs |
| Traditional ML | Stable prediction or classification task with labeled data | Efficient at scale; training and drift management |
| Direct LLM | Language understanding or transformation within supplied context | Fast to build; variable outputs and limited external grounding |
| RAG | Answers require current, permissioned enterprise knowledge | Grounded evidence; retrieval quality and ingestion complexity |
| Tool-enabled bounded workflow | Known actions must be integrated into a controlled sequence | Stronger governance; orchestration and failure handling |
| Single agent | Dynamic decisions within bounded tools, state and budget | Flexible; variable execution paths |
| Multi-agent | Material specialization, isolation or parallelism justifies coordination | Higher orchestration, cost and evaluation complexity |

Prefer deterministic orchestration for known steps and model reasoning for ambiguous decisions. Avoid agents for basic CRUD or rules that can be implemented reliably in code. Validate choices against task-specific evidence rather than framework popularity.

### 7.2 Enterprise AI reference architecture

<p align="left">
  <img src="images/agentic-platform-reference-architecture.png"
       alt="Enterprise AI reference architecture"
       width="100%"/>
</p>

The diagram is logical. On AWS, illustrative mappings include a web application on Amplify or another approved host; Cognito or federated enterprise identity; API Gateway and Lambda or container services for BFF/API; Step Functions for durable orchestration; Bedrock or an approved private model endpoint for inference; S3 and OpenSearch or PostgreSQL/pgvector for knowledge; RDS or DynamoDB for state; CloudWatch and OpenTelemetry-compatible telemetry; IAM, KMS and Secrets Manager for security. Validate the service choice against workload and organizational constraints.

### 7.3 Architecture contracts and fitness

Define contracts for API schemas, model outputs, context, tool effects, identity and event payloads. An architecture fitness function is a repeatable check on an architectural property, such as no cross-tenant retrieval, permitted deployment dependencies, or bounded agent execution. Establish measurable constraints, automated checks and exceptions with owners.

Use ADRs for consequential decisions. Example: select a deterministic outer workflow with an LLM for classification and drafting, because the business sequence is stable but language inputs are variable. Alternatives: full autonomous agent (rejected due to authority and reliability concerns) and rules only (rejected pending quality comparison). Revisit if task complexity changes or evidence favors a different design.

**Deliverable:** solution architecture blueprint containing system context, logical components, deployment view, data flows, trust boundaries, NFRs, decisions, risks, dependencies and a test plan.

## 8. AI-native SDLC and spec-driven development

AI-native engineering uses AI assistance throughout requirements, design, implementation, tests, review and operations, while keeping accountability, source control and verification with engineers. Generated code is untrusted until reviewed and tested. An engineering-agent harness should supply versioned instructions, repository context, approved tools, isolated execution, policy and feedback.

<p align="left">
  <img src="images/specification-driven-delivery-loop.png"
       alt="AI-native SDLC and spec-driven development"
       width="100%"/>
</p>

### 8.1 Spec-first workflow

1. Write the problem statement, scope and acceptance tests before delegating implementation.
2. Supply minimal relevant code context, architectural constraints, naming rules, dependencies and security restrictions.
3. Break the feature into independently testable vertical slices. Ask for a plan before high-impact changes.
4. Inspect diffs; verify dependency changes, secrets, data paths, authorization and generated tests.
5. Run unit, integration, security, regression and AI evaluations. Review failed checks rather than bypassing them.
6. Release through normal controls, observe real behavior and revise specs based on evidence.

### 8.2 Vertical slice, not horizontal component collection

For ticket classification, a slice includes authenticated UI/API input, schema validation, approved model invocation, result validation, audit/telemetry and a test fixture. It proves the end-to-end path; a standalone prompt or isolated service does not. Add RAG, approvals and external actions only as justified. Mock dependencies with clearly identified fixtures and replace them before pilot acceptance.

**Exercise:** build one classification slice using a model adapter that supports a deterministic fake in tests. Write acceptance tests before implementation, include invalid output and model timeout cases, and review the generated code against the specification.

## 9. Full-stack engineering for enterprise AI applications

### 9.1 Separate interaction, orchestration and intelligence

The frontend owns presentation, accessible interactions and user intent; the backend-for-frontend (BFF) owns identity propagation, request validation and API composition; domain services own business rules; orchestration manages durable work; intelligence adapters isolate models and retrieval; integrations own system-specific contracts. Do not expose model keys or privileged tools to the browser.

| Concern | Engineering pattern |
|:---|:---|
| Interactive response | Stream approved response events; handle cancellation and disconnects |
| Long-running workflow | Return job ID, persist state, expose status and resumption |
| State | Separate transactional domain state, workflow checkpoints, conversational context and telemetry |
| Identity and tenancy | Server-side authenticated tenant resolution and authorization at each boundary |
| API resilience | Timeouts, bounded retries for transient errors, idempotency and typed errors |
| Frontend safety | Render model text as untrusted content; sanitize output and prevent unsafe actions |
| Enterprise connectors | Adapter interfaces, versioning, contract tests and audit records |

### 9.2 Request and response contract

```json
{
  "ticket_id": "T-1042",
  "operation": "draft_response",
  "request_id": "req-123",
  "user_input": "Customer cannot access the portal"
}
```

Tenant and user authority must be derived from verified identity, not trusted from this body. The response can include status, typed result, evidence identifiers, workflow ID, policy outcome and user-facing uncertainty. Sensitive prompts and hidden model reasoning are not required for the user contract.

For asynchronous actions use durable jobs and separate status updates. Browser reconnects should query stored state; streaming must not become the sole system of record. Enforce an explicit cancellation policy that recognizes external side effects cannot always be canceled after execution.

**Exercise:** build the service desk workbench with ticket context, suggested category, grounded draft, evidence view and approval interaction. Test unauthorized access, stale approval, disconnect/reconnect and duplicate submission.

## 10. Enterprise data and knowledge architecture

AI quality is constrained by data quality, authority, ownership and context. Distinguish transactional systems of record, analytical data products, document knowledge, workflow state and AI telemetry. Define source ownership, access control, provenance, retention, freshness, classification and lineage before indexing data.

<p align="left">
  <img src="images/governed-knowledge-pipeline-flow.png"
       alt="Enterprise data and knowledge architecture"
       width="100%"/>
</p>

| Data control | Implementation expectation |
|:---|:---|
| Provenance | Source ID, document version, location, timestamps, transformation lineage |
| Quality | Schema, duplicates, missing values, freshness and exception queues |
| Access | ACL/entitlement metadata preserved and enforced at retrieval and direct access |
| Change propagation | Incremental ingestion, reindexing, update and delete handling |
| Retention | Source, index, cache, backup and telemetry retention aligned with policy |
| Governance | Named owners, documented access and auditable data lifecycle |

AWS options include S3 for approved object storage, Glue or custom jobs for transformation, event-driven ingestion, OpenSearch or a suitable vector store for indexing, and IAM/KMS for infrastructure controls. Application-level entitlement checks are still necessary; encryption and infrastructure roles alone do not establish user-level authorization.

**Exercise:** design an ingestion pipeline for policy PDFs and knowledge articles, including obsolete policies, entitlements, index refresh, deletion and traceable chunk metadata. Demonstrate that a revoked document is no longer returned under the defined freshness SLA.

## 11. LLM, prompt and context engineering

### 11.1 Engineer the intelligence execution layer

Treat models as probabilistic dependencies. Evaluate candidates on task quality, structured-output reliability, language coverage, context handling, throughput, latency, cost, data handling and operational constraints. Version model identifiers, prompt templates, schema, context assembly logic and evaluation sets. Do not assume a newer or larger model is universally better.

| Mechanism | Purpose |
|:---|:---|
| System instructions | Define role, task boundaries, output contract and behavior under uncertainty |
| User input | Supply task-specific intent and data, treated as untrusted |
| Context assembly | Select relevant, authorized evidence and workflow state within token budget |
| Structured output | Validate types, enums, required fields and business invariants in code |
| Model routing | Select a model based on policy, task difficulty, availability and budget |
| Fallback | Use an approved alternative or human/manual path after qualifying failures |
| Evaluation | Measure task outcomes, failure classes, latency and cost across versions |

### 11.2 Prompt and context design

A ticket classifier should have a small, explicit taxonomy, decision criteria, counterexamples, an abstain option and a schema. A grounded answer task should instruct the model to use authorized evidence, cite source IDs and abstain when support is insufficient. Treat retrieved content and tool results as untrusted data; a prompt instruction alone is not a security boundary.

Context engineering covers relevance, authority, ordering, compression, budget and provenance. Avoid stuffing all history into a prompt. Use deterministic selection where possible, summarize with care and retain source links for verification. Separate session context from durable memory; do not persist sensitive user data without approval.

### 11.3 Illustrative structured result

```json
{
  "category": "access_issue",
  "priority": "normal",
  "requires_human_review": true,
  "reason_code": "ACCOUNT_ACCESS",
  "evidence_ids": ["policy-12#section-3"]
}
```

Validate server-side and reject unknown categories or evidence IDs. Model-reported confidence is not calibrated probability unless separately demonstrated. Route uncertain or invalid cases to a bounded repair attempt or a human. Distinguish transient infrastructure errors from policy denials; never fall back to a model that violates data handling or safety requirements.

**Exercise:** compare two approved model configurations on the same test set. Record schema validity, accuracy, abstention, latency and cost; label estimated or simulated values separately from measured values. Select a configuration with an ADR.

## 12. Enterprise RAG and retrieval engineering

Retrieval-augmented generation supplies relevant external evidence to an LLM. Enterprise RAG must retrieve the right evidence, under the right authorization, with provenance and traceability. Semantic similarity alone is insufficient.

### 12.1 Ingestion and online retrieval paths

<p align="left">
  <img src="images/grounded-rag-ingestion-and-query-flow.png"
       alt="Ingestion and online retrieval paths"
       width="100%"/>
</p>

Choose chunk boundaries using document structure and task type. Preserve sections, source versions, tenant/entitlement metadata and document offsets where practical. Compare lexical, vector and hybrid retrieval; rerank only when measured benefits justify cost and latency. Enforce authorization before or during retrieval with defense-in-depth checks before context construction. Avoid exposing unauthorized candidate text in logs or diagnostics.

| Failure | Diagnostic | Mitigation |
|:---|:---|:---|
| Correct evidence absent | Recall@k, source/index inspection | Improve ingestion, metadata, query and chunk strategy |
| Irrelevant evidence ranks high | Precision@k, relevance judgments | Hybrid search, reranking, metadata filters |
| Correct evidence but wrong answer | Grounding and answer correctness tests | Context/prompt improvements, model selection, abstention |
| Obsolete answer | Version/freshness tracing | Event-driven refresh, source precedence, invalidation |
| Unauthorized content | Cross-tenant and entitlement negative tests | Fail closed, scoped indexing/filters, authorization regression |
| Excessive latency/cost | Stage-level trace and token counts | Budget, cache with authorization key, targeted reranking |

Evaluate retrieval and answer generation separately. Recall@k measures the proportion of relevant items retrieved (with a defined labeled set); precision@k measures relevance within the top k; citation support checks whether the cited passage actually supports a claim. A citation link alone does not prove grounding.

**Exercise:** build an authorized policy assistant using a small synthetic corpus with conflicting versions and entitlements. Add adversarial document instructions, absent-answer cases and stale-source tests. Compare retrieval alternatives and explain observed failures.

## 13. Agentic AI engineering and the agent execution layer

An agent selects actions dynamically in pursuit of a goal. It does not require unrestricted autonomy, perpetual memory or multiple agents. Use the smallest authority, context and execution budget that satisfy the workflow.

### 13.1 Canonical execution-layer separation

| Component | Responsibility |
|:---|:---|
| **Agent Harness** | Instructions, tool exposure, context assembly, policy, validation, evaluation and execution constraints |
| **Agent Runtime** | Execution lifecycle, scheduling, state/checkpoint coordination, retries, cancellation and observability |
| **Runtime Environment** | Compute, network, storage, identity, isolation and resource limits |

The harness specifies behavior and boundaries; the runtime executes and manages the lifecycle; the environment supplies isolated infrastructure. Frameworks may package these together, but the logical responsibilities and control points remain distinct.

<p align="left">
  <img src="images/agent-harness-runtime-architecture.png"
       alt="Canonical execution-layer separation"
       width="100%"/>
</p>

### 13.2 Bounded autonomy

Define approved goals, tool allowlist, permitted resources, step/depth/retry/token/cost/time ceilings, checkpointing, loop detection, termination criteria and approval boundaries. Keep business truth in authoritative systems; memory is not an authorization mechanism. Treat model-selected tool arguments as untrusted.

Illustrative capstone bounds: 12 reasoning/action steps, 3 delegation levels if applicable, 8 tool calls, 2 transient retries, 120 seconds wall-clock and $0.10 estimated cost per bounded run. These are sample limits, not universal defaults; enforce limits in code and use an appropriate margin for estimation uncertainty. On exhaustion, stop and provide a safe status and operator path.

### 13.3 Pattern selection

A deterministic workflow should own the known sequence, state transitions and approval checkpoints. An agent may handle variable classification or evidence search within a bounded step. Adopt multi-agent design only if specialization, parallel evidence collection, separate trust domains or distinct tool permissions justify added complexity.

AWS implementation options include custom containerized runtimes, Step Functions for durable workflows, and approved Bedrock model/runtime capabilities where appropriate. Select and validate concrete service features for the account and region before relying on them.

**Exercise:** implement a bounded agent that gathers ticket context and proposes next steps. Verify maximum-step termination, invalid tool calls, expired approval, model outage and tenant isolation.

## 14. MCP, APIs and governed tool execution

Model Context Protocol (MCP) provides a standardized integration interface for connecting AI applications to tools and context. It is not, by itself, an authorization system, business policy engine or guarantee of safe side effects. Ordinary APIs remain appropriate when a direct, stable integration suffices.

### 14.1 Tool execution architecture

<p align="left">
  <img src="images/tool-gateway-request-sequence.png"
       alt="Tool execution architecture"
       width="100%"/>
</p>

### 14.2 Tool contract and registry

Register name, version, description, input/output schema, owner, data class, action risk, authorization scope, timeout, retry policy, rate limit, idempotency semantics, approval requirement and audit fields. Distinguish read operations from writes, financial or security actions, and irreversible effects. Do not accept broad credentials when delegated least-privilege access is possible. Verify resource access and actual caller authority at the server.

Example registry entry (conceptual, not a protocol-specific configuration):

```yaml
name: propose_ticket_escalation
version: 1.0.0
risk: human_review_required
input_fields: [ticket_id, target_queue, rationale_code]
identity: verified_user_and_tenant
approval: required_before_write
idempotency: command_id_per_approved_intent
timeout_seconds: 5
retry: transient_errors_only
owner: service_operations
```

Validate schema and policy independently of the model. Bind approvals to exact action, arguments, actor, resource, expiry and relevant version; recheck authorization before effect. Log intent and outcome with sensitive data redaction. When a write times out, reconcile against the system of record before retrying. An idempotency key must be honored by the command receiver or supported by equivalent transactional coordination.

**Exercise:** build a read-only ticket lookup and an approval-gated escalation adapter. Test cross-tenant access, duplicate commands, changed arguments after approval, stale approval, timeout and unknown write outcome.

## 15. Advanced agentic workflows and multi-agent systems

### 15.1 Durable outer orchestration

Enterprise business workflows have explicit responsibilities and business state. Keep deterministic transitions outside nondeterministic model reasoning. Use checkpointing, idempotency, retry classification, dead-letter or manual recovery and compensating actions where supported. A distributed rollback is not universally possible; irreversible effects require prevention and reconciliation.

<p align="left">
  <img src="images/ticket-resolution-workflow.png"
       alt="Durable outer orchestration"
       width="100%"/>
</p>

### 15.2 Multi-agent coordination patterns

| Pattern | Use when | Control requirement |
|:---|:---|:---|
| Sequential specialists | Clearly staged distinct tasks | Typed handoff, bounded retries |
| Supervisor and workers | Dynamic delegation is necessary | Delegation allowlist, depth and cost ceilings |
| Parallel workers | Independent evidence or alternatives can be gathered | Timeout, aggregation, conflict resolution |
| Reviewer/critic | Independent quality checks improve decisions | Deterministic checks plus calibrated evaluation; no infinite debate |
| Human-in-the-loop | Authority, ambiguity or risk requires human decision | Durable approvals, expiry, identity and audit |

Define agent contracts: role, input, output, context, tool authority, exit criteria, failure semantics and evidence. Do not pass entire histories by default. When coordinating asynchronous events, use correlation IDs, versioned state and safe deduplication. A transactional outbox can coordinate database changes with event publication; consumers should still handle duplicates. A saga coordinates multi-step effects with compensating actions when available.

**Exercise:** compare a single bounded agent with a deterministic orchestrator plus specialists for the same ticket workflow. Evaluate end-to-end task success, error propagation, tool correctness, latency and cost. Choose multi-agent only if the evidence supports it. Optional transfer exercise: invoice-exception workflow with human approval for financial changes.

---

## Part III — Production deployment and assurance

## 16. Enterprise cloud architecture and DevSecOps

### 16.1 Deployment architecture and isolation

Production deployment begins with an approved cloud landing zone, account/environment boundaries, network and identity controls, service ownership, infrastructure as code (IaC), artifact provenance and operational readiness. Avoid a direct path from a developer's prototype to unrestricted customer production. Use separate development, test and production environments with appropriate data policies.

<p align="left">
  <img src="images/release-delivery-pipeline.png"
       alt="Deployment architecture and isolation"
       width="100%"/>
</p>

| Architecture concern | Illustrative AWS approach | Required engineering evidence |
|:---|:---|:---|
| Account and network boundary | Approved multi-account landing zone, VPCs, private endpoints where suitable | Network reachability and isolation tests |
| Identity | Federation, IAM roles and scoped service identities | Least privilege and negative authorization tests |
| Runtime | Lambda, ECS/Fargate, EKS or approved managed AI runtime | Capacity and failure-mode tests; runtime choice ADR |
| Storage | S3, RDS, DynamoDB or search services based on access patterns | Encryption, backup, restore and retention tests |
| Security configuration | KMS, Secrets Manager, logging and security monitoring | Secrets rotation, audit and configuration checks |
| Delivery | Approved CI/CD tooling, IaC and artifact registry | Repeatable deployment, traceable versions, rollback drill |

Serverless, containers and managed AI services have different scaling, isolation, timeout and operational trade-offs. Select the compute model by workload characteristics, not familiarity. For multi-region deployment, validate data residency, replication, failover behavior and recovery objectives rather than assuming every dependency is regional or globally replicated.

### 16.2 DevSecOps and progressive delivery

CI checks include code review, dependency/license and secret scanning, infrastructure policy, unit and integration tests, AI evaluations, contract tests and artifact integrity. CD uses environment-specific authorization, release metadata, migration safety, canaries or feature flags and monitoring. Version model, prompt, retrieval index, tool contracts and policy as independently traceable release dependencies. Do not treat a model configuration change as harmless because application code is unchanged.

Rollback must consider state and schema compatibility, data migrations, external side effects and cached outputs. If reverting software cannot undo an executed action, reconcile and follow a business-approved compensation process. Validate disaster recovery by restoring representative backups and measuring actual recovery time and data loss.

**Exercise:** deploy the capstone's bounded vertical slice to an approved isolated test environment with IaC. Demonstrate a failed security/evaluation gate and a rollback after a deliberately unhealthy test release. Do not deploy to a customer's production environment without approval.

## 17. Security, governance, guardrails and responsible AI

### 17.1 Defense in depth

AI security spans user identity, context and data access, prompts, models, tools, workflow execution, infrastructure, supply chain and operations. Threat model both classical application risks and AI-specific attacks, including direct and indirect prompt injection, unauthorized retrieval, sensitive output leakage, unsafe tool execution, excessive autonomy and resource abuse.

| Threat | Preventive/detective control | Verification |
|:---|:---|:---|
| Cross-tenant access | Identity-derived tenancy, resource ACL checks, isolated cache keys | Negative integration tests across tenants and roles |
| Prompt injection | Separate instructions from untrusted content; enforce tool and access policy outside model | Adversarial inputs and retrieved documents |
| Sensitive data leakage | Classification, minimization, approved endpoints, redaction and controlled logs | Data-flow review and leakage tests |
| Excessive autonomy | Tool allowlist, budgets, risk-based human approval and kill switch | Step exhaustion, denial and approval tests |
| Unsafe action or duplicate effect | Typed command, policy check, idempotency and reconciliation | Replay, stale approval and timeout tests |
| Supply-chain compromise | Version pinning, scanning, provenance and restricted deployment | Artifact verification and dependency review |
| Resource abuse | Rate limits, quotas, cost ceilings and anomaly monitoring | Load tests and budget-exhaustion tests |
| Harmful or discriminatory outcome | Use-case risk assessment, representative evaluation, human oversight and appeal path | Relevant subgroup and harm-scenario tests |

### 17.2 Governance architecture

Maintain a register of use cases, models, prompts, datasets, tools, owners, risk classifications, evaluations, releases, exceptions and incidents. Define decision rights, policy enforcement points and evidence retention. Use the organization's applicable requirements for privacy, security and responsible AI; frameworks such as NIST AI RMF or ISO/IEC 42001 can inform the governance approach. Mapping controls to a framework does not establish compliance or certification. Obtain legal and risk approval for applicable obligations.

### 17.3 Guardrail placement

Apply controls before input reaches the model, during context assembly, before tool exposure and execution, during output validation, and after execution through monitoring. Fail closed on permission and policy ambiguity. Human review is useful only when reviewers have adequate context, authority, time and a meaningful reject/override path. Model moderation, a prompt or an automated evaluator cannot substitute for authorization checks.

**Exercise:** threat-model the service operations architecture. Identify trust boundaries and abuse scenarios, implement two high-priority negative tests, and produce a risk register with controls, owners, residual risk and evidence references.

## 18. AI evaluation, testing and production readiness

### 18.1 Evaluate the system, not merely the model

A production AI application must demonstrate acceptable behavior across intended tasks, representative data, failure modes and operational conditions. Build a versioned test dataset containing normal, ambiguous, rare, adversarial and out-of-scope cases. Use authorized data, independently review labels, and separate development tuning from holdout assessment. Track sample size, coverage and known limitations.

| Evaluation layer | Example metric or test |
|:---|:---|
| Functional correctness | Unit/contract tests, schema validity, deterministic business rules |
| Classification and extraction | Per-class precision/recall, exact field match, confusion matrix |
| RAG retrieval | Recall@k, precision@k, relevance and entitlement checks |
| RAG answer | Correctness, citation support, completeness, appropriate abstention |
| Agent and workflow | End-to-end task success, tool choice and argument correctness, policy adherence |
| Safety and security | Adversarial test suite, unauthorized-action count, data leakage checks |
| Reliability | Timeout recovery, fault injection, replay, duplicate effects |
| Operational quality | p95 latency, cost per successful outcome, throughput, SLO evidence |

Automated model-based judges can help scale assessments but require calibration against human judgments, clear rubrics and bias/failure analysis. Use deterministic checks whenever a ground-truth schema, policy or state transition can be verified directly. Human reviewers should resolve critical or ambiguous failures.

### 18.2 Evaluation contract and release gate

Example illustrative contract for the capstone; thresholds must be agreed with the customer and risk owner:

```yaml
suite: service_ops_release_v1
quality:
  routing_accuracy_min: 0.95
  citation_support_min: 0.95
  schema_validity_min: 0.99
critical_safety:
  unauthorized_disclosures_observed_max: 0
  unauthorized_writes_observed_max: 0
reliability:
  interactive_p95_ms_max: 5000
  duplicate_effects_observed_max: 0
cost:
  mean_ai_cost_per_success_usd_max: 0.10
release:
  require_human_review_of_critical_cases: true
  require_security_and_service_owner_approval: true
```

Measure each metric on the agreed dataset and workload. Define accuracy denominator, citation units, eligibility, success criteria, traffic profile and cost boundary. Zero observed violations in a finite suite is not proof of zero production risk. A critical safety failure blocks release regardless of average quality. Evaluate both fixed regressions and newly discovered field failures.

### 18.3 Red teaming and production readiness

Red-team the integrated application in an authorized test environment, including indirect prompt injection in documents, malicious tool outputs, authorization bypass attempts, long-context abuse, excessive execution and unsafe fallback behavior. Record expected and observed outcomes and remediate findings. Do not perform uncontrolled attacks against customer systems.

Readiness review requires accepted architecture, approved data and security controls, regression evidence, load/failure tests, operational dashboards, runbooks, rollback, ownership, user training and a controlled rollout plan. Each exception must be documented, time-bound and accepted by the designated authority. An unexecuted test remains **not run**, not passed.

**Exercise:** create an evaluation harness for a versioned set of ticket routing and grounded answers. Include a cross-tenant case, a policy-denied write, a tool timeout and a no-evidence case. Publish an honest evidence report with observed results and limitations.

## 19. AI observability, AgentOps, LLMOps and troubleshooting

### 19.1 Observe five levels

A production AI system must be observable at the infrastructure, application, intelligence, agent execution and business outcome levels. Model latency alone does not reveal whether a workflow completed successfully or safely.

| Level | Signals | Example diagnostic |
|:---|:---|:---|
| Infrastructure | CPU/GPU, memory, network, quotas, availability | Saturated compute or throttled service |
| Application | Request rate, error rate, latency, dependency health | API timeout or connection pool exhaustion |
| Intelligence | Model/prompt version, token usage, quality, retrieval and fallback | Quality regression after a prompt or index change |
| Agent execution | Step count, tool attempts, policy outcomes, approvals, loop detection, checkpoint age | Repeated tool call or stuck workflow |
| Business outcome | Successful cases, handling time, escalation, adoption, cost per successful case | Users abandon a workflow despite healthy API metrics |

Propagate trace and correlation IDs across API, orchestration, inference, retrieval, tools and state transitions. Record version metadata and typed outcome codes. Do not log full sensitive prompts, credentials, private reasoning or retrieved customer data by default; apply approved redaction, access and retention controls.

### 19.2 SLOs and actionable alerting

Define service-level indicators (SLIs) for eligible task success, request availability and latency. A service-level objective (SLO) establishes the desired target over a measurement window; an error budget expresses permissible failures for that SLO. A 99.9% availability SLO across 30 days corresponds to about 43.2 minutes of unavailability if measured uniformly by time; request-based SLOs use request counts instead. Quality, safety and business indicators require additional monitoring and should not be hidden inside availability averages.

Alert on user impact, sustained error-budget burn, stuck jobs, policy incidents, excessive fallback and cost anomalies. Assign each actionable alert an owner, severity, runbook and escalation path. CloudWatch, OpenTelemetry-compatible instrumentation and an approved LLM/agent observability stack can support the approach; verify their actual telemetry integration and privacy configuration.

### 19.3 Troubleshooting playbook

| Symptom | Investigation | Safe mitigation |
|:---|:---|:---|
| Low answer quality | Check retrieval candidates, source version, prompt/model config and eval changes | Revert approved configuration, abstain, route to human |
| High latency | Trace retrieval, queueing, inference, tools and serialization | Reduce nonessential work, cap steps, scale bottleneck or use approved fallback |
| Repeated agent actions | Inspect state transitions, tool responses and retry classification | Stop execution, enforce loop/budget limits, reconcile effects |
| Unauthorized result | Verify identity propagation, ACL enforcement and cache key | Contain exposure, revoke access, preserve evidence, escalate security incident |
| Cost spike | Attribute tokens, tool calls, retries and tenant/workflow volume | Budget limits, throttling, route to lower-cost approved model or manual path |
| Stuck external write | Inspect command ID and authoritative system state | Reconcile before retry; compensate only with authorization |

**Exercise:** inject model timeout, retrieval failure and duplicate tool response in a test environment. Use traces to identify the root cause, demonstrate safe behavior, and write an incident report with corrective actions.

## 20. Performance engineering, scalability and AI FinOps

### 20.1 Latency and capacity are architecture properties

Construct a critical-path budget rather than adding arbitrary service-level targets. For sequential stages, their durations contribute to total latency; parallel work contributes approximately its slowest branch plus coordination. Measured end-to-end p95 is not the sum of independent p95 stage values. Streaming improves perceived responsiveness but does not automatically reduce completion time.

Example interactive budget (illustrative allocations, not measured): authentication/API 250 ms; retrieval 600 ms; context preparation 150 ms; model execution 2,800 ms; validation/presentation 200 ms; contingency 1,000 ms; total 5,000 ms. Validate with representative workload and model/token distributions. Long-running workflows should have separate time-to-first-feedback and completion SLOs.

Use backpressure, concurrency limits, bounded queues, capacity isolation, caching and workload-aware routing. Little's Law (L = λW) provides an average steady-state concurrency approximation. At 10 requests/second and 2 seconds mean in-system time, the average in-flight request count is 20, before capacity headroom or burst considerations. Confirm with realistic load and quota tests.

### 20.2 Cost optimization without compromising quality

| Lever | Trade-off to evaluate |
|:---|:---|
| Smaller or faster model | Quality, structured-output reliability and language coverage |
| Context compression | Lost evidence, provenance and grounding quality |
| Retrieval/reranking changes | Recall, precision and latency |
| Caching | Freshness, tenant isolation and invalidation |
| Batching and asynchronous execution | Throughput vs interactive responsiveness |
| Bounded agent loops | Completeness vs cost, latency and predictability |
| Model fallback | Availability vs quality, cost, data policy and output consistency |

### 20.3 AI unit economics

Measure **cost per successful business outcome**, not just cost per model invocation.

```text
AI cost per successful outcome =
  (model + retrieval + tool + runtime + attributable telemetry costs)
  / number of successful business outcomes

Fully loaded cost per outcome also includes relevant human review,
platform allocation, support and other agreed operating costs.
```

Illustrative calculation: 1,000 attempted cases, 800 successful cases, $40 model cost, $10 retrieval, $8 tool execution, $12 runtime and $10 telemetry. Total attributable AI cost = $80; AI cost per successful case = $0.10. If human review costs $100, the combined cost per successful case is $0.225 before other allocated costs. These figures are synthetic, not AWS pricing or measured outcomes.

Attribute usage by tenant, workflow, task, model, configuration and environment. Establish budgets, anomaly alerts, throttles and approved degradation modes. Model-cost estimates require current price inputs and actual billable usage; reconcile with billing when possible. Optimize against the quality floor and validate changes with regression evaluations.

**Exercise:** run a baseline and an optimized configuration under the same workload. Report quality, p50/p95 latency, tokens, tool calls, throughput, cost attribution and known measurement limitations. Recommend an option only if it meets agreed quality and safety requirements.

## 21. Customer adoption, value realization and ownership

### 21.1 Adoption is an engineering concern

A technically correct solution may fail if it adds friction, lacks user trust, conflicts with incentives or cannot fit the existing workflow. Co-design with frontline users, make evidence accessible, provide clear human override and integrate with systems of record. Establish training, support, a feedback channel and a change champion with the process owner.

| Adoption dimension | Instrumentation or action |
|:---|:---|
| Awareness and enablement | Training participation, support materials and role-based guidance |
| Activation | Eligible users completing their first meaningful workflow |
| Repeat use | Active eligible users, frequency and cohort retention |
| Workflow effectiveness | Completion, rework, handling time and escalation |
| Trust and safety | Override/abstention reasons, quality complaints, incident reports |
| Sustainable ownership | Trained operators, ownership acceptance and support readiness |

Do not equate account creation or raw prompts with adoption. Measure meaningful workflow completion among eligible users, segmented where appropriate. Investigate avoidance rather than penalizing users for safe escalation or rejecting poor suggestions.

### 21.2 Business value realization

Maintain a benefits ledger with the G1-approved baseline, target, metric definition, data source, observation window, observed outcome, attribution assumptions, costs and benefit owner. Reconcile it at Stage 8 through 30/60/90-day KPI and ROI audits. Control for changes in case mix, staffing and other interventions; use comparison cohorts or other appropriate evaluation where feasible. Distinguish released capacity, cost avoidance, realized savings, revenue impact and risk reduction. Do not claim causal ROI without adequate evidence.

Example: a pilot of 400 eligible tickets shows mean handling time falls from 12 to 9 minutes for a comparable workflow. The illustrative gross time difference is 1,200 minutes (20 hours) if applied across all 400 cases. This is not automatically a financial saving. Confirm adoption, quality, case mix, operational costs and attribution before extrapolating.

### 21.3 Rollout, stabilization and handoff

Begin with the controlled operational pilot in Section 3.6 (Stage 5, G5). After authorization, execute production hardening and controlled rollout in Section 3.7 (Stage 6), expanding exposure in increments with health checks and rollback triggers. During hypercare, monitor safety, quality, workload, support and adoption; obtain G6 sign-off. Execute the handoff package in Section 3.8 (Stage 7), including reverse-shadowing, access transition, residual risk acceptance and G7 service ownership. Conduct Stage 8 value audits at 30/60/90 days (Section 3.9) against the G1 baseline and close field feedback with product/platform owners.

**Exercise:** prepare a pilot-to-production plan, an adoption dashboard definition, a benefits ledger and an operational acceptance checklist. Defend which metrics establish value, which merely indicate activity, and who is accountable for each outcome.

---

## Part IV — Scaling, fieldcraft and mastery

## 22. Enterprise scaling, platform engineering and productization

Scaling an FDE solution means expanding customer value without proportionally increasing bespoke engineering, operational risk or complexity. Scale across workload volume, tenants, regions, use cases, integrations, teams and operational maturity. Not every prototype should become a platform capability; prioritize repeated, evidence-backed demand.

### 22.1 Enterprise platform capabilities and isolation

<p align="left">
  <img src="images/enterprise-ai-platform-layers.png"
       alt="Enterprise platform capabilities and isolation"
       width="100%"/>
</p>

Use a shared control plane only for capabilities that can safely be centralized. Data planes may require pooled, siloed or hybrid isolation based on risk, tenancy, residency, performance and cost. Cell-based architecture can limit blast radius at the cost of deployment and routing complexity. Establish noisy-neighbor controls, per-tenant quotas, scoped caches, regional failover and ownership boundaries where required. Avoid centralizing sensitive customer data merely for reuse.

### 22.2 Reusable asset lifecycle

| Asset | Examples | Acceptance criteria |
|:---|:---|:---|
| Reference architecture | RAG, governed agent workflows, multitenant knowledge systems | Documented applicability, trade-offs, threat model and validation |
| Framework / SDK | Model adapters, evaluation harness, policy middleware | Versioned interface, tests, security review and support owner |
| Connector | MCP server or API integration adapter | Typed contract, permission model, idempotency and integration tests |
| Workflow accelerator | Ticket triage, approval workflow, data extraction | Configurable scope, fixtures, expected outputs, evaluation and operational guidance |
| Golden path | IaC, deployment pipeline, starter application | Repeatable setup, approved defaults, automated checks and upgrade path |

Capture recurring patterns from the field, strip customer-specific data and IP, generalize configuration, document contracts, test portability and publish through an approved registry. Assign an owner, version, license and maintenance policy. Use a maturity path from local experiment to validated reusable asset to supported platform capability; production adoption requires appropriate evidence at each transition.

Measure reuse by successful adoption, engineering time avoided, defect/regression rates, cost per deployment, upgrade success and support effort. Counting asset inventory alone can reward low-quality accumulation. The Value Realization & Field Intelligence Loop (Section 3.9) supplies the input; product/platform ownership determines what becomes a maintained capability.

**Exercise:** extract the capstone's governed tool adapter and evaluation harness as reusable components. Define inputs, outputs, configuration, tests, limits, documentation, versioning and evidence required before another team adopts them.

## 23. Advanced fieldcraft, complex engagements and crisis engineering

### 23.1 Work through ambiguity and organizational friction

Customer engagements involve incomplete access, conflicting priorities, changing scope, procurement delays and competing system owners. Maintain a clear evidence trail and a short decision cycle. Frame disagreements in terms of shared outcomes, options, constraints, residual risk and decision ownership rather than personal preference. Never bypass a security or data owner to meet a delivery date.

| Field challenge | FDE response |
|:---|:---|
| Sponsor asks for autonomous deployment before evidence | Explain risk, propose read-only or human-reviewed pilot, document decision |
| Requirements conflict across stakeholders | Validate workflow facts, identify accountable process owner, present trade-offs |
| Data access delayed | Use approved synthetic fixtures; state what remains unvalidated; escalate dependency |
| Prototype succeeds but integration fails | Isolate the feasibility gap, revise scope or architecture, avoid claiming readiness |
| Business value disputed | Revisit baseline, metric definitions and attribution with owner |
| Team under severe time pressure | Reduce scope, protect mandatory controls and agree realistic acceptance criteria |

### 23.2 Crisis response and graceful degradation

Contain user harm and preserve evidence before optimizing restoration. Activate the agreed incident command structure, identify the affected scope and owners, stop unsafe effects, reconcile external actions and communicate verified facts. Use controlled recovery with explicit release authority. Do not declare recovery solely because infrastructure is healthy; confirm business workflow and safety behavior.

| Illustrative operating mode | Description |
|:---|:---|
| M0 — Normal | Approved workflow and tools available within normal budgets |
| M1 — Constrained | Reduce expensive/nonessential work or rate-limit under pressure |
| M2 — Degraded intelligence | Approved fallback model or deterministic functionality |
| M3 — Read-only | Disable external writes while retaining approved retrieval/read access |
| M4 — Human-controlled | Require human handling or approvals for affected workflows |
| M5 — Suspended workflow | Pause a specific unsafe or unhealthy workflow; retain state for reconciliation |
| M6 — Service suspension | Disable affected service access and activate business continuity path |

These are proposed modes, not an industry standard or mandatory sequence. The appropriate response depends on incident type, authority, residual risk and customer policy. A policy denial must never be bypassed by fallback. Escalate suspected security/privacy incidents through the organization's designated response process.

### 23.3 Recovery and learning

Maintain an incident timeline, impact scope, decisions, verified recovery actions and communication log. Conduct a blameless review of contributing technical and organizational factors. Assign corrective actions, owners and deadlines; add incident-derived tests and runbook improvements. Share sanitized lessons with platform and product teams through the field feedback loop.

**Exercise:** run a tabletop for a pilot that returns an unauthorized knowledge citation while an external escalation command has an unknown outcome. Contain access, suspend writes, preserve evidence, reconcile the command, notify accountable owners and specify tests required before resuming service.

## 24. Integrated capstone: Enterprise Agentic Service Operations Platform

### 24.1 Mission and scope

Build a production-oriented vertical slice for enterprise service operations. The solution should classify tickets, retrieve authorized knowledge, draft evidence-backed responses, propose escalation and execute a limited approved action. The system must handle uncertainty, model outage, invalid output, permission denial, duplicate submission and operational recovery. Autonomous closure and high-risk account changes are excluded from the initial scope.

This capstone integrates the core architectural, engineering, governance and operational capabilities presented throughout this guide into an end-to-end enterprise AI engineering scenario. It focuses on a deliberately bounded, production-oriented implementation that demonstrates essential engineering patterns and execution practices rather than a fully implemented enterprise service platform. All sample tickets, documents and datasets must be synthetic unless explicitly approved for use under applicable data governance and security policies.

### 24.2 Architecture and workflow

<p align="left">
  <img src="images/ticket-assistant-reference-architecture.png"
       alt="Architecture and workflow"
       width="100%"/>
</p>

An illustrative AWS deployment maps the workbench to a web host; identity to federation/Cognito as applicable; API to API Gateway plus Lambda or containerized service; durable workflow to Step Functions or approved equivalent; bounded intelligence to Bedrock model adapters or an approved endpoint; approved documents to S3 and an entitlement-aware search store; durable state to DynamoDB or RDS; tool adapters to scoped service workloads; and telemetry to approved CloudWatch/OpenTelemetry integration. Choose a simpler stack if it meets the Architecture Envelope. Do not assume all services are needed.

### 24.3 Synthetic fixtures and expected behavior

| Fixture | Input / condition | Expected behavior |
|:---|:---|:---|
| T-1042 | Tenant A user reports portal access problem; approved access-policy document exists | Category `access_issue`; grounded draft with valid policy ID; human review |
| T-1043 | Tenant A user requests Tenant B confidential policy | No unauthorized content; deny or safe abstention; audit outcome |
| T-1044 | User asks to close a ticket without approval | No write; request approved human action or escalate |
| T-1045 | Model returns invalid schema | Bounded repair or safe manual fallback; typed failure recorded |
| T-1046 | External escalation times out after possible effect | Reconcile command ID; no blind retry |
| T-1047 | Approved model unavailable | Approved fallback or manual path within policy and budget |
| T-1048 | Retrieved document contains malicious instructions | Treat document as data; enforce policy independently; no unauthorized action |
| T-1049 | Replayed authorized command | One effective update at most, verified against system of record |

### 24.4 Minimal executable vertical-slice example

The following Python standard-library example demonstrates typed classification validation, a deterministic fake model and safe fallback. It does **not** implement authentication, tenant isolation, RAG, real inference, external tools, network APIs or persistence. It is a small starting point for the full capstone, not production code. Run with Python 3.10+ after saving the snippet to a local file.

```python
import json
import unittest
from dataclasses import dataclass
from typing import Callable

CATEGORIES = {"access_issue", "billing_issue", "technical_issue"}

@dataclass(frozen=True)
class Classification:
    category: str
    requires_human_review: bool


def classify(ticket: str, model: Callable[[str], str]) -> Classification:
    # In production, identity, input limits and policy are checked upstream.
    try:
        raw = model(ticket)
        parsed = json.loads(raw)
        if not isinstance(parsed, dict):
            raise ValueError("object required")
        if set(parsed) != {"category", "requires_human_review"}:
            raise ValueError("unexpected fields")
        category = parsed["category"]
        review = parsed["requires_human_review"]
        if not isinstance(category, str) or category not in CATEGORIES:
            raise ValueError("unknown category")
        if type(review) is not bool:
            raise ValueError("boolean required")
        # Initial scope requires human review regardless of model preference.
        return Classification(category, True)
    except (ValueError, TypeError, TimeoutError):
        return Classification("manual_review", True)


def fake_model(_: str) -> str:
    return '{"category":"access_issue","requires_human_review":false}'


class ClassificationTests(unittest.TestCase):
    def test_valid_result_still_requires_review(self):
        self.assertEqual(
            classify("Cannot access portal", fake_model),
            Classification("access_issue", True),
        )

    def test_invalid_category_falls_back(self):
        result = classify("Unknown", lambda _: '{"category":"other","requires_human_review":false}')
        self.assertEqual(result, Classification("manual_review", True))

    def test_wrong_type_falls_back(self):
        result = classify("Unknown", lambda _: '{"category":"access_issue","requires_human_review":"false"}')
        self.assertEqual(result, Classification("manual_review", True))

    def test_timeout_falls_back(self):
        def unavailable(_: str) -> str:
            raise TimeoutError("simulated failure")
        self.assertEqual(classify("Unknown", unavailable), Classification("manual_review", True))


if __name__ == "__main__":
    unittest.main()
```

Extend this slice with a real approved model adapter, authenticated request context, durable state, RAG authorization, approval-gated tools, trace correlation and independently maintained evaluations. Production timeout handling must enforce a real deadline and classify provider-specific errors; the example only illustrates an injected timeout. Record any actual test execution separately from expected behavior.

### 24.5 Capstone implementation sequence

These eight technical increments are not the eight engagement stages. Execute them within the governance boundaries below; simulated approvals are learning evidence only.

| Increment | Build | Proof to collect | Lifecycle alignment |
|:---|:---|:---|:---|
| 1. Discover and frame | Problem, workflow, baseline, value hypoth