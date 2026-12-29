# Karabakom

[Official Website & Documentation](https://massimiliano81.github.io/karabakom/)

**The Enterprise Semantic Registry for AI Agents**

*Discover what an enterprise knows. Discover what an enterprise can do.*

Karabakom is an open-source registry that helps AI agents and applications find
services by what they do, understand their inputs and outputs, and retrieve
the contracts needed to use them. Providers can register at startup using
Native, OpenAPI, MCP or A2A descriptions.

**Preview** · [Run the demo](#try-it-yourself) · [Choose an SDK](#sdks-and-integrations) · [Explore Studio](#karabakom-studio) · [Deploy locally](#deployment) · [Apache 2.0](LICENSE)

## Local Studio quickstart

From a clean checkout with Docker Compose v2 and Linux containers, run

```sh
docker compose up -d
```

Open [Studio](https://localhost:8443/studio/) and choose **Local Keycloak**.
Run `docker compose logs prepare` privately to see the randomly generated
`explorer` and `operator` passwords. The first run downloads build tools
and compiles Server and Studio. Both localhost certificates are self-signed.

**Local demo only.** Anyone with access to the preparation logs can sign in.
See [first login and certificate setup](docs/platform-deployment.md#one-command-local-studio)
before use. Existing managed installations must specify `-f docker-compose.yml`.

## What can an AI agent do with Karabakom?

> Which machines exceeded their operating temperature in the last 24 hours?

To answer this question, a maintenance agent needs historical readings and
the operating limit for each machine. A sensor that reports only the current
temperature cannot answer it.

With Karabakom, the agent can look for published capabilities, inspect their
contracts and check whether they cover the time range, equipment identifiers
and units it needs. If a required capability is missing, the agent can explain
what information it lacks.

This is an illustrative workflow. The agent handles the question, calls
services under its own permissions and compares the readings. Karabakom
handles discovery. The demo below exercises the discovery step.

## Try it yourself

Find a live temperature sensor on a disposable HTTPS server. You need JDK 27
with `JAVA_HOME` set, Maven, Python 3.11+ and an active virtual environment.
Run these commands from the repository root. The demo creates temporary
identities and requires no AI model, existing account or Docker installation.

```sh
mvn -B package -DskipTests
python -m pip install cryptography jsonschema ./libraries/karabakom-provider-python ./libraries/karabakom-consumer-python
python tests/packaging/verify-integration-examples.py
```

Look for two results in the output.

- **Registration** — Each of the four formats reports `accepted and replayed once`.
  Retrying a submission returns the same registration ID. The receipt confirms
  delivery. Review and publication still follow.
- **Discovery** — A separate, previously published sensor comes online and
  shuts down. The conditional match count changes from **0 → 1 → 0**.
  `Check requirements` means the caller still needs to verify contract
  compatibility. The demo never invokes the sensor.

[Follow the integration guide](examples/integration/README.md) to connect your own application.

## How Karabakom works

1. **Register.** A provider submits its description and receives a receipt.
2. **Associate.** The deterministic English-3 matcher compares capabilities,
   inputs and outputs with the enterprise catalog. Industry ontologies and
   organization-specific concepts can coexist in the same catalog.
3. **Review and publish.** Karabakom validates the proposal. An authorized
   reviewer independently confirms complete associations before first
   publication. Unresolved proposals stay private. An unchanged restart can
   reuse a valid confirmation. Material changes trigger requalification.
4. **Discover.** Authorized consumers can search published capabilities,
   identify providers and inspect contracts. The caller decides whether
   and how to invoke a provider.

### Architecture

```mermaid
flowchart TD
    P["Provider at startup"] --> R["Registration"]
    C["Enterprise semantic catalog"] --> M["Semantic matching"]
    R --> M
    M --> V["Validation"]
    V -->|Complete| H["Independent human confirmation"]
    V -->|Unresolved| T["Private review"]
    H -->|Confirmed| G["Governed publication"]
    G --> D["Semantic discovery"]
    A["Agent or application"] <-->|Authorized search| D
    A -->|Separate invocation| S["Provider service"]
```

[Platform architecture](docs/adr/0032-consolidated-semantic-platform-architecture.md) · [Semantic discovery contract](docs/semantic-discovery.md)

## SDKs and integrations

Build the preview SDKs locally. Use a provider SDK to register a service and a
consumer SDK to discover services.

| Language | Provider | Consumer |
| --- | --- | --- |
| Java 27 | [Java Provider SDK](docs/provider-sdk.md) | [Java Consumer SDK](libraries/karabakom-consumer-sdk/README.md) · [Example](examples/consumer-sdk/SearchServices.java) |
| Python | [Python Provider SDK](libraries/karabakom-provider-python/README.md) · [Example](libraries/karabakom-provider-python/example.py) | [Python Consumer SDK](libraries/karabakom-consumer-python/README.md) · [Example](libraries/karabakom-consumer-python/example.py) |
| TypeScript (Node.js 22+) | — | [TypeScript Consumer SDK](libraries/karabakom-consumer-typescript/README.md) · [Example](libraries/karabakom-consumer-typescript/example.ts) |

All three consumer SDKs support REST and MCP searches. The optional [Python agent example](libraries/karabakom-consumer-python/luna_agent.py)
uses machine credentials for discovery and leaves provider execution to the caller.

## Semantic discovery

### Connecting an agent

In all three REST clients, `bootstrap()` reads the public
`/.well-known/karabakom` document without sending a token.
The `choices()` method performs this step automatically, then requests the
choices available to the authenticated caller. The application can select a
returned key for a search. Direct searches can also use existing configuration.

The public document helps clients locate the registry's interfaces.
Access to services and contracts still depends on the caller's permissions.

### How agents interpret contracts

Consider the contracts of two independently developed agents.

| Provider | Contract field | Shared semantic concept |
|---|---|---|
| Loan Management Agent | `outstandingBalance` | OutstandingLoanPrincipal |
| Credit Risk Agent | `residualPrincipal` | OutstandingLoanPrincipal |

Both fields represent outstanding loan principal. The reverse can happen too.
Three systems may use the same field name for different amounts.

| Provider | Contract field | Semantic concept |
|---|---|---|
| Loan Management | `balance` | OutstandingLoanPrincipal |
| Account Management | `balance` | AccountingBalance |
| Payment Management | `balance` | AvailableBalance |

Shared concepts help agents spot these differences. Callers still need to
verify technical compatibility before exchanging data.

## Karabakom Studio

Start with a provider in **Semantic Explorer** and follow its capabilities
to the concepts behind their inputs and outputs. Use **Discovery Lab** to
test a search and **Statistics** to inspect aggregate search activity.
[Studio permissions](docs/provider-security.md#studio-read-permissions)
determine which views a user can access.

[Explore the manufacturing snapshot](demo/manufacturing/README.md#explore-the-snapshot)
across three plants, six lines and twelve machines, or
[set up the Studio showcase](tests/studio_demo/README.md#showcase) to
[review a maintenance update](demo/manufacturing/README.md#review-a-maintenance-update).

## Optional AI enrichment

AI assistance is **off by default**. When enabled, it can suggest associations
for unresolved registrations after English-3 runs. Proposals still follow
the same validation and approval rules. Discovery remains deterministic
and requires no language model.

[Review the enrichment checks and remaining limitations](docs/analysis/r2-ai-optional-enrichment.md).

## Beyond Data Semantics

Understanding what a loan is tells an agent little about how to originate it,
calculate its outstanding principal, restructure repayments or assess credit
risk. Each operation has a business meaning that survives a change of API,
application or protocol.

Even when developers encode these meanings explicitly, each agent may carry
a different interpretation. A change to a business definition then requires
teams to find and update every implementation that depends on it. A shared
catalog gives those teams a place to define, review and reuse that knowledge.

## The New Semantic Debt

In 2018, [David Grover, in *Categories of Debt*](https://www.semanticdebt.com/2018/08/categories-of-debt.html), was already using the term *semantic debt* to describe the cost incurred by an organization when its data models fail to keep pace with the evolution of its business.

Building on this idea and extending it to business processes, application capabilities and the relationships that AI agents must interpret while operating, we can define a new form of semantic debt as **the cumulative cost arising from the failure to formalize, share and govern the meaning of the data, processes, functional capabilities and relationships that characterize an organization.**

This debt grows whenever the knowledge required to interpret the enterprise information system is embedded within a single technological solution, rather than being made explicit, shared and reusable.

While traditional technical debt stems from implementation and architectural decisions that make information systems increasingly difficult to evolve, semantic debt limits the ability to understand, interpret and use those systems correctly.

With the advent of agentic AI, the full implications of this debt are becoming increasingly apparent, potentially creating a structural barrier to the ability of AI agents to understand the enterprise context and operate within it reliably, consistently and at scale.

## Security and governance

Provider identity, publication authority and consumer permissions are separate.
Finding a capability grants no right to execute it. Agents communicate directly
with providers, which enforce their own access controls.

[Provider security](docs/provider-security.md) · [Report a vulnerability privately](SECURITY.md)

## Deployment

The single-node Docker Compose distribution is under qualification.
For a managed installation, start with the [local setup guide](docs/platform-deployment.md#first-local-start)
for TLS, installation files, domain selection and administrator credentials.

Build Server and Studio from the repository root.

| Platform | Command |
| --- | --- |
| Linux or macOS | `sh infrastructure/docker/build.sh --with-studio` |
| Windows PowerShell | `./infrastructure/docker/build.ps1 -WithStudio` |

Omit the Studio option for Server alone. Follow the [Compose guide](docs/platform-deployment.md#build-and-start-server-and-studio)
to enable Studio and start the installation. Keycloak is optional for the demo.

For a stopped local registry, see [backup and isolated restore](docs/platform-deployment.md#cold-backup-and-isolated-restore). Keep the original installation until recovery has been checked.

## Roadmap

The [release roadmap](ROADMAP.md) tracks implementation, qualification
evidence and remaining work before the first public release.

## Contributing

Contributions to SDKs, ontologies, examples, tests and documentation are welcome.
See the [contribution guide](CONTRIBUTING.md) for how to propose and verify a change.

## License

Original Karabakom work is [Apache 2.0](LICENSE). Keep [NOTICE](NOTICE),
[third-party notices](THIRD-PARTY-NOTICES) and applicable upstream terms
with distributions and extracts. See [offline delivery](docs/platform-deployment.md#offline-licenses-and-redistribution)
before copying packages or evidence. Check the [distribution review](docs/analysis/r2-security-licenses.md)
for open release restrictions.
