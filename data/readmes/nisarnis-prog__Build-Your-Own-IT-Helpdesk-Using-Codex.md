<div align="center">

<img src="assets/helpdesk-cover.svg" alt="Build Your Own IT Helpdesk with Codex — illustrated banner" width="100%">

# Build Your Own IT Helpdesk Using Codex

**A free, practical, beginner-friendly guide to planning, building and testing your own IT ticketing application — one phase at a time.**

[![Guide](https://img.shields.io/badge/Guide-FREE-22C55E?style=for-the-badge)](docs/IT-Helpdesk-Step-by-Step-Guide.pdf)
[![Learning path](https://img.shields.io/badge/Learning_Path-13_Phases-2563EB?style=for-the-badge)](prompts/Phase-by-Phase-Prompts.md)
[![Starter prompts](https://img.shields.io/badge/Codex-Ready_Prompts-8B5CF6?style=for-the-badge)](prompts/Complete-Starter-Prompt.md)
[![License](https://img.shields.io/badge/License-MIT-64748B?style=for-the-badge)](LICENSE)

**[📘 Read the free PDF](docs/IT-Helpdesk-Step-by-Step-Guide.pdf)** · **[📥 Download PDF](https://raw.githubusercontent.com/nisarnis-prog/Build-Your-Own-IT-Helpdesk-Using-Codex/main/docs/IT-Helpdesk-Step-by-Step-Guide.pdf)** · **[📖 Read online](docs/IT-Helpdesk-Step-by-Step-Guide.md)**

</div>

---

## 🚀 Start here

You do **not** need an existing helpdesk application or an expensive enterprise platform to begin learning. This repository provides educational instructions and prompts that help you use Codex to build your *own* project from scratch.

> **Important:** This repository is a **learning guide**, not a ready-to-install helpdesk or a release of private application source code. Screens and workflows are illustrative. A finished application, live integration and production security are **not guaranteed** by following prompts alone. Test each feature before using real users or data.

| Your goal | Open this |
|---|---|
| **📘 Follow the full beginner tutorial** | **[Free illustrated PDF guide](docs/IT-Helpdesk-Step-by-Step-Guide.pdf)** |
| **📥 Save the PDF to your device** | **[Download PDF](https://raw.githubusercontent.com/nisarnis-prog/Build-Your-Own-IT-Helpdesk-Using-Codex/main/docs/IT-Helpdesk-Step-by-Step-Guide.pdf)** |
| **📖 Prefer reading on GitHub?** | [Full online guide](docs/IT-Helpdesk-Step-by-Step-Guide.md) |
| **🤖 Want to start building now?** | [Complete Codex starter prompt](prompts/Complete-Starter-Prompt.md) |
| **🧭 Want one feature at a time?** | [13 phase-by-phase prompts](prompts/Phase-by-Phase-Prompts.md) |
| **🎨 Improve UI without losing progress** | [UI, continuity and recovery prompts](prompts/UI-Continuity-and-Recovery.md) |
| **🔐 Review safety and testing** | [Testing and security prompts](prompts/Testing-and-Security-Prompts.md) |

## 🧩 How the helpdesk workflow fits together

<div align="center">
<img src="assets/helpdesk-workflow.svg" alt="Illustrated workflow from support request to ticket tracking, technician resolution, and reporting" width="100%">
</div>

*Conceptual workflow: design and implementation depend on your requirements. Email-to-ticket, WhatsApp, organizational sign-in and AI integration require separate configuration, authorization and testing.*

## ✨ What can you build?

| 🎟️ Ticketing & workflow | 🧑‍💻 IT administration | 🔌 Optional advanced features |
|---|---|---|
| New tickets with unique references | Technician assignment and queues | Microsoft Entra ID sign-in |
| My Tickets and ticket tracking | Priorities and status history | Automatic email notifications |
| Web and phone ticket intake | Public replies and private notes | Incoming email-to-ticket |
| Resolve and reopen tickets | Role-based access controls | WhatsApp with technician handover |
| Search and filters | Manager dashboards and reports | Local AI chatbot with Ollama |
| Requester notifications | Testing, backups and recovery | Custom troubleshooting knowledge base |

**Build the core ticketing system first.** Introduce third-party integrations only after the fundamentals are working and their prerequisites are understood.

## 🗺️ Your 13-phase learning roadmap

| Phase | What you will learn | Validation goal |
|:---:|---|---|
| **01** | Prepare Git, Codex and your workspace | Tools and project folder ready |
| **02** | Create the first ticketing website | Tickets saved with unique references |
| **03** | Accounts and server-side permissions | Users cannot view others' private tickets |
| **04** | Ticket lifecycle and phone support | Assign, reply, resolve and reopen |
| **05** | Database backups and recovery | Restore a test backup safely |
| **06** | Microsoft Entra ID authentication | Authorized test sign-ins and role access |
| **07** | Outbound email notifications | Confirm messages and failure handling |
| **08** | Incoming email-to-ticket | Create one ticket without duplicates |
| **09** | Ollama-powered local AI | Provide safe support and human escalation |
| **10** | Your own AI knowledge base | Answer from approved troubleshooting documents |
| **11** | WhatsApp and technician takeover | Verify simulated flow, then test both live directions |
| **12** | Dashboard and reporting | Validate counts and role restrictions |
| **13** | Security, testing and release preparation | Document actual test results and approvals |

**[Open all 13 copy-ready Codex prompts →](prompts/Phase-by-Phase-Prompts.md)**

## 🛠️ How to use this guide with Codex

1. Create a **new empty project folder** for your learning project. Do not start inside an existing production application.
2. Read the **[starter prompt](prompts/Complete-Starter-Prompt.md)**. Let Codex ask requirements questions and propose a technology stack appropriate for your computer.
3. Review the plan, then progress through the **[phase-by-phase prompts](prompts/Phase-by-Phase-Prompts.md)** one phase at a time.
4. Use the **[continuity instructions](prompts/UI-Continuity-and-Recovery.md)** to maintain requirements, architecture, progress and test records across sessions.
5. Run the test checklist after every phase. Use fictional data and Git checkpoints. Do not enable live messaging, change organization systems, or deploy without authorization.

<details>
<summary><strong>📁 Suggested project documents to have Codex maintain</strong></summary>

```text
MyHelpdesk/
├── AGENTS.md                 # Rules for Codex
├── PROJECT_REQUIREMENTS.md  # Approved scope
├── ARCHITECTURE.md          # Technical design
├── DEVELOPMENT_PROGRESS.md  # Completed and pending work
├── TESTING_CHECKLIST.md     # Actual test outcomes
├── README.md                # Setup and run instructions
├── .env.example             # Placeholder configuration, never secrets
└── .gitignore               # Exclude secrets and generated files
```

These are suggested **outputs for the new application you build**, not pre-existing files inside this educational repository.

</details>

## 🔎 Understand the architecture

```mermaid
flowchart TD
    A["Requester: web / phone / email / WhatsApp"] --> B["Ticket intake"]
    B --> C["Helpdesk application"]
    C --> D[("Ticket database")]
    C --> E["Technician & manager portal"]
    E --> F["Assignment / notes / resolution"]
    F --> D
    C -. "Optional, independently tested" .-> G["Microsoft Entra ID"]
    C -. "Optional, independently tested" .-> H["Email integration"]
    C -. "Optional, independently tested" .-> I["WhatsApp Business Platform"]
    C -. "Optional, independently tested" .-> J["Ollama + approved knowledge base"]
    D --> K["Reports and audit history"]
```

*This is a conceptual reference architecture; the guide asks Codex to recommend a supported implementation based on your requirements and hardware.*

## 🔐 Before using real accounts or data

- Use **fictional users and tickets** while learning.
- Do not commit passwords, API keys, tokens, private chat histories or organizational data.
- Use a dedicated **test tenant or test accounts** for Entra ID and Microsoft Graph.
- Treat email-to-ticket and WhatsApp as **optional integrations**. Test incoming and outgoing flows, duplicate protection, failed delivery and user identity handling.
- Keep the AI under human control; do not allow the chatbot to reset credentials, bypass MFA or run privileged commands.
- Verify server-side permissions, backup restore, HTTPS, auditing and security review before production.
- Follow the [security notes](SECURITY.md) and [educational disclaimer](DISCLAIMER.md).

## 📚 Official learning references

[OpenAI Codex](https://openai.com/codex/) · [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/) · [Microsoft Graph](https://learn.microsoft.com/en-us/graph/) · [Ollama](https://ollama.com/) · [WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/) · [OWASP](https://owasp.org/www-project-top-ten/)

---

<div align="center">

### ⭐ Found this guide helpful?

Star the repository, share it with another learner, and explore more free IT projects.

**[More projects by nisarnis-prog](https://github.com/nisarnis-prog?tab=repositories)**

Created by **[Nisar Muhammad](https://github.com/nisarnis-prog)**

[MIT License](LICENSE) · [Disclaimer](DISCLAIMER.md) · [Security](SECURITY.md)

</div>