# mega-skills

> **English first, Português abaixo.** A curated collection of skills for AI coding agents across security, architecture, data, development, delivery, operations, AI, education, content production and engineering management. Each skill is a `SKILL.md` that says when to use it, how to run the workflow and what to verify before delivering.

## Overview

- One skill per folder: `skills/<name>/SKILL.md`, usable alone or chained with related skills.
- Every skill follows the same format and is checked in CI (`scripts/check-conventions.py`): frontmatter, bilingual description, links between skills, no orphans, and an index that matches the folders.
- New skills must be compared with the existing ones first, so the catalog grows by gaps, not duplicates. See [CONTRIBUTING.md](CONTRIBUTING.md) and [ROADMAP.md](ROADMAP.md).
- Retrieval coverage is enforced in CI: every canonical skill must have a nonempty test request in both English and Portuguese. Coverage is not ranking accuracy; the lexical top-3 gate is evaluated separately.
- Skill descriptions are bilingual (English and Portuguese). Every skill ships in both languages: `SKILL.md` in English (the file installers read) and `SKILL.pt-BR.md` in Portuguese, and CI requires both. The catalog table below is still in Portuguese; an English catalog is on the roadmap.

## Install

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --all -g
```

List the catalog before installing:

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --list
```

Install a single skill:

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --skill "rest-api-design" -g -y
```

[Supported agents and installer options](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

### Start here: bundles by role

Not sure where to begin? Install a focused bundle of 11 to 12 skills instead of the whole catalog. Each command comes from [`bundles/bundles.json`](bundles/bundles.json); print it with `python3 scripts/bundles.py <bundle>` and list them with `python3 scripts/bundles.py --list`.

| Bundle | For | Install command |
|---|---|---|
| `security` | Threat modeling, secrets, auth, injection, supply chain | `python3 scripts/bundles.py security` |
| `backend-and-data` | Schemas, migrations, performance, data quality | `python3 scripts/bundles.py backend-and-data` |
| `architecture` | Boundaries, trade-offs, events, modernization | `python3 scripts/bundles.py architecture` |
| `delivery` | Pipelines, releases, flags, progressive rollout | `python3 scripts/bundles.py delivery` |
| `operations` | Observability, incidents, SLOs, capacity | `python3 scripts/bundles.py operations` |
| `ai-engineering` | RAG, agents, evaluation, guardrails | `python3 scripts/bundles.py ai-engineering` |
| `data-analytics` | Pipelines, lineage, governance, analysis | `python3 scripts/bundles.py data-analytics` |
| `content-and-media` | Video, audio, editorial, social | `python3 scripts/bundles.py content-and-media` |

Each command prints a ready-to-run `npx skills add` line; copy and run it.

### Plugins nativos para Antigravity, Codex e Cursor

Os três plugins usam o catálogo em `skills/`, com o mesmo conteúdo disponível para o Claude Code.

**Antigravity** — instale diretamente pelo CLI.

```bash
agy plugin install https://github.com/dclaumanndeveloper/mega-skills
```

**Codex** — adicione o marketplace pelo CLI e selecione **Mega Skills** no diretório de plugins do Codex.

```bash
codex plugin marketplace add dclaumanndeveloper/mega-skills
```

**Cursor** — em **Customize → From GitHub Repository**, importe `dclaumanndeveloper/mega-skills` e instale **Mega Skills**. Em versões com marketplace de equipe, o mesmo repositório pode ser usado como fonte do catálogo.

Para instalar somente uma seleção de skills, use o comando `npx skills add` da seção de instalação.

### Claude Code plugins

The repository is also a Claude Code plugin marketplace. Add it once:

```text
/plugin marketplace add dclaumanndeveloper/mega-skills
```

Then install one bundle, or everything:

```text
/plugin install mega-skills-security@mega-skills
```

```text
/plugin install mega-skills@mega-skills
```

Bundle plugins are named `mega-skills-<bundle>` (`security`, `backend-and-data`, `architecture`, `delivery`, `operations`, `ai-engineering`, `data-analytics`, `content-and-media`). `.claude-plugin/marketplace.json` is generated from `bundles/bundles.json` with `python3 scripts/bundles.py --write-marketplace`, and CI fails if they drift apart.

## License

[MIT](LICENSE)

---

## Português

Coleção de skills em português para agentes de IA. Os fluxos cobrem engenharia de software, segurança, bancos de dados, infraestrutura, operação, machine learning, produção de conteúdo e gestão de engenharia.

Cada skill fica em `skills/<nome>/` com `SKILL.md` (inglês) e `SKILL.pt-BR.md` (português) e define quando usar o fluxo, como executá-lo e o que verificar antes de entregar. Você pode usar uma skill isoladamente ou encadear várias no mesmo projeto.

## Instalação em um comando

Com Node.js, npm e Git disponíveis, execute no terminal:

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --all -g
```

O comando instala todas as skills nos agentes suportados pelo instalador, sem pedir seleção. A opção `-g` deixa as skills disponíveis entre projetos. Para uma instalação limitada a um projeto, execute na raiz dele e remova `-g`.

Se o repositório estiver privado, configure no terminal o acesso de uma conta autorizada, pelo Git, GitHub CLI ou SSH. Se o seu acesso usa SSH, você pode passar `git@github.com:dclaumanndeveloper/mega-skills.git` como origem.

Para instalar todas as skills só no Codex, Claude Code e Cursor:

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --skill "*" --agent codex claude-code cursor -g -y
```

Para consultar o catálogo pelo instalador antes de instalar:

```bash
npx --yes skills add dclaumanndeveloper/mega-skills --list
```

[Agentes suportados e opções do instalador](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

## Como usar

Peça ao agente para aplicar uma skill pelo nome e informe o projeto, os arquivos de entrada, o objetivo e o ambiente de destino. Você também pode pedir que leia um `SKILL.md` diretamente. Para usar fluxos encadeados, instale as skills relacionadas junto com a escolhida.

Exemplo de pedido

> Use `skills/orm-schema-validation/SKILL.md` para comparar os modelos e as migrations deste projeto. Se houver acesso autorizado, compare também com o banco de homologação e gere o relatório de divergências.

A execução depende das ferramentas, acessos e integrações disponíveis no ambiente. Deploys, publicações, envio de alertas e ações em produção seguem a autorização informada na tarefa.

- **Modo auditoria vs. implementação:** nas skills mistas (diagnóstico e correção), pedidos de revisão ou auditoria mantêm o agente em **modo somente leitura** — sem editar arquivos, alterar CI, fazer deploy ou modificar o ambiente — entregando apenas diagnóstico e plano priorizado. O modo implementação só inicia quando autorizado explicitamente.
- **Fallback em instalações parciais:** quando uma skill referenciar `` `../<outra-skill>/SKILL.md` `` e a skill irmã não estiver instalada localmente, o agente aplica a verificação mínima equivalente e registra o que ficou fora de escopo ou pendente em vez de falhar.

### Esquema mínimo de achados

Para consolidar relatórios multi-skill de forma uniforme, as skills de revisão e auditoria reportam cada achado no esquema:

`Severidade | Origem | Evidência | Aplicabilidade/Estado | Ação recomendada`

| Campo | Conteúdo esperado |
| --- | --- |
| **Severidade** | `Crítica`, `Alta`, `Média`, `Baixa` ou `Informativa`. |
| **Origem** | Skill/etapa e origem no projeto (introduzido no PR, preexistente ou indeterminado). |
| **Evidência** | Arquivo, linha, manifesto/lockfile, comando ou log sanitizado. |
| **Aplicabilidade/Estado** | `Confirmado`, `Descartado`, `Mitigado` ou `Pendente de verificação` (com motivo). |
| **Ação recomendada** | Correção objetiva ou próximo passo e critério para revalidar. |

## Painel local de uso

Em uma cópia deste repositório, com Node.js 22.13 ou superior, inicie o painel:

```bash
node monitor/usage.mjs serve
```

Acesse <http://127.0.0.1:4317>. O painel atualiza a cada dois segundos e exibe:

- **Visão geral**, com execuções, taxa de sucesso, duração média e quantas skills do catálogo já foram usadas, filtrada por período (7, 30, 90 dias ou todo o histórico).
- **Execuções por dia**, nos últimos 30 dias, com alternativa em tabela.
- **Em execução**, com agente, etapa, progresso numérico quando o agente conhece o total de etapas e um aviso quando a execução está sem atualização há mais de 30 minutos.
- **Uso por skill**, com busca e ordenação por qualquer coluna, taxa de sucesso, **tokens estimados** (cerca de 4 caracteres por token do `SKILL.md` que o agente carrega) e data da última execução, além do uso **por agente**.
- **Cobertura do catálogo**, com a lista de skills que nunca foram usadas e a contagem estimada de tokens de cada skill do catálogo, da maior para a menor.
- **Histórico recente**, com filtro por status e a linha do tempo de cada execução, incluindo o tempo entre as etapas.

### Configurar seus agentes

O painel recebe eventos explícitos de agentes com acesso ao terminal e à mesma pasta de dados. A instalação das skills com `skills add` não instala o painel ou ativa a coleta. Para acompanhar um projeto, copie a instrução abaixo para o arquivo de instruções que o agente carrega, como `AGENTS.md` no Codex ou `CLAUDE.md` no Claude Code. Substitua `/caminho/mega-skills` pelo caminho absoluto da cópia do repositório.

> Quando iniciar a aplicação de uma skill do mega-skills, execute `node "/caminho/mega-skills/monitor/usage.mjs" start <skill> <agente> [total]` e guarde o ID retornado. Use o nome do agente em minúsculas, como `codex` ou `claude-code`. Ao mudar de etapa, execute `node "/caminho/mega-skills/monitor/usage.mjs" progress <id> "<etapa>" [concluídas] [total]`. Omita os números quando o total for desconhecido. Ao encerrar, execute `node "/caminho/mega-skills/monitor/usage.mjs" finish <id> <completed|failed|cancelled>` conforme o resultado real. Use um ID diferente para cada execução. Envie apenas rótulos curtos de etapas, sem prompts, segredos ou conteúdo de arquivos. Se o registro falhar, prossiga com a tarefa e sinalize a falha.

Para verificar a integração pelo terminal, na raiz deste repositório:

```bash
run_id=$(node monitor/usage.mjs start database-modeling codex 2)
node monitor/usage.mjs progress "$run_id" "Mapear entidades" 1
node monitor/usage.mjs progress "$run_id" "Validar relacionamentos" 2
node monitor/usage.mjs finish "$run_id" completed
```

O histórico fica em `~/.mega-skills/usage.sqlite`. Para usar outra pasta, configure `MEGA_SKILLS_DATA_DIR` com o mesmo caminho absoluto no painel e nos agentes. O servidor aceita apenas conexões pela interface local e não recebe eventos via HTTP. Uma execução interrompida sem evento final continua aberta. Use o ID listado em `/api/usage` para encerrá-la com `finish <id> cancelled`, ou cancele de uma vez todas as que estão sem atualização há mais de 2 horas com `node monitor/usage.mjs cancel-stale`. Informe outro prazo, em minutos, como argumento, por exemplo `cancel-stale 30`.

## Catálogo

Cada skill aparece uma vez, na área que melhor descreve seu uso principal.

| Área | Skills |
| --- | ---: |
| Segurança | 51 |
| Arquitetura | 40 |
| Dados | 51 |
| Desenvolvimento | 122 |
| Entrega e CI/CD | 14 |
| Operação e desempenho | 31 |
| IA e agentes | 32 |
| Educação e treinamento | 14 |
| Produção de conteúdo e mídia | 144 |
| Produto e gestão de engenharia | 12 |
| **Total do repositório** | **511** |

### Segurança

| Skill | Quando usar |
| --- | --- |
| [`cybersecurity-review`](skills/cybersecurity-review/SKILL.md) | Revisa código, dependências e alertas de CVE e entrega um relatório priorizado. |
| [`defensive-red-team`](skills/defensive-red-team/SKILL.md) | Revisa controles de aplicações e APIs e simula a resposta a incidentes de infraestrutura. |
| [`threat-hunting-and-attack-coverage`](skills/threat-hunting-and-attack-coverage/SKILL.md) | Caça ameaças com hipóteses testáveis, mede a cobertura do MITRE ATT&CK e transforma achados em detecções. |
| [`phishing-defense-and-reporting`](skills/phishing-defense-and-reporting/SKILL.md) | Reduz o impacto de phishing com barreiras técnicas, canal de denúncia, triagem, resposta e exercícios. |
| [`ransomware-readiness-and-response`](skills/ransomware-readiness-and-response/SKILL.md) | Prepara e conduz a resposta a ransomware: backups imutáveis, contenção, decisões, restauração limpa e verificação. |
| [`cybersecurity-remediation`](skills/cybersecurity-remediation/SKILL.md) | Verifica os achados do relatório, aplica correções e registra a validação. |
| [`secrets-and-credential-management`](skills/secrets-and-credential-management/SKILL.md) | Audita segredos e permissões, configura armazenamento e conduz rotações autorizadas. |
| [`cryptographic-key-lifecycle`](skills/cryptographic-key-lifecycle/SKILL.md) | Rotaciona chaves gerenciadas e valida leitura histórica, restauração e aposentadoria. |
| [`tls-certificate-and-pki-management`](skills/tls-certificate-and-pki-management/SKILL.md) | Automatiza renovação TLS e valida a troca de autoridades e a confiança mútua entre serviços. |
| [`dns-and-domain-security`](skills/dns-and-domain-security/SKILL.md) | Protege domínios e registradores e valida mudanças de zona, delegações e migrações DNS. |
| [`email-domain-authentication`](skills/email-domain-authentication/SKILL.md) | Configura SPF, DKIM e DMARC e valida o alinhamento e a entrega dos remetentes autorizados. |
| [`cloud-iam-least-privilege`](skills/cloud-iam-least-privilege/SKILL.md) | Revisa o acesso efetivo na nuvem e reduz permissões com testes e reversão. |
| [`oauth-app-consent-governance`](skills/oauth-app-consent-governance/SKILL.md) | Revisa consentimentos OAuth de terceiros e valida redução, aprovação e revogação de acessos. |
| [`authentication-and-session-management`](skills/authentication-and-session-management/SKILL.md) | Audita e implementa login, SSO, MFA, passkeys com WebAuthn/FIDO2, vinculação e desvinculação de contas, recuperação de conta e revogação de sessões. |
| [`enterprise-sso-and-user-provisioning`](skills/enterprise-sso-and-user-provisioning/SKILL.md) | Implementa e revisa SSO corporativo (SAML, OIDC) e provisionamento com SCIM e desligamento de usuários. |
| [`dual-control-and-approval-workflows`](skills/dual-control-and-approval-workflows/SKILL.md) | Define e testa alçadas por valor e risco, segregação de funções e aprovação independente de operações críticas. |
| [`secure-support-impersonation`](skills/secure-support-impersonation/SKILL.md) | Controla o acesso temporário do suporte à conta do cliente com consentimento, revogação e auditoria por operador. |
| [`authorization-and-tenant-isolation`](skills/authorization-and-tenant-isolation/SKILL.md) | Implementa RBAC, ABAC, convites e isolamento de dados e operações entre organizações. |
| [`security-threat-modeling`](skills/security-threat-modeling/SKILL.md) | Modela ameaças com evidências do projeto e orienta a implementação e validação de controles defensivos. |
| [`sensitive-code-ownership`](skills/sensitive-code-ownership/SKILL.md) | Mapeia responsáveis por código sensível e corrige e valida a cobertura do CODEOWNERS. |
| [`secure-mcp-server-development`](skills/secure-mcp-server-development/SKILL.md) | Cria ou reforça servidores MCP com autorização por operação, proteção de dados e testes de isolamento. |
| [`agent-prompt-injection-defense`](skills/agent-prompt-injection-defense/SKILL.md) | Preserva a origem de dados externos e valida a autorização na passagem do agente para ferramentas. |
| [`untrusted-code-execution-sandboxing`](skills/untrusted-code-execution-sandboxing/SKILL.md) | Isola a execução de código e valida limites de recursos, acessos e entrega de artefatos. |
| [`post-quantum-api-security`](skills/post-quantum-api-security/SKILL.md) | Cria ou reforça APIs e avalia criptografia pós-quântica por componente. |
| [`post-quantum-microservices`](skills/post-quantum-microservices/SKILL.md) | Cria ou extrai microserviços e verifica a proteção do tráfego entre eles. |
| [`secure-redundant-apis`](skills/secure-redundant-apis/SKILL.md) | Implementa segurança e redundância na API, no banco e nas filas e limita retentativas para evitar falhas em cascata. |
| [`business-flow-abuse-prevention`](skills/business-flow-abuse-prevention/SKILL.md) | Protege regras de negócio em cupons, indicações, reservas e créditos com validação e testes. |
| [`ddos-waf-and-bot-protection`](skills/ddos-waf-and-bot-protection/SKILL.md) | Protege a borda contra DDoS, bots e explorações web: WAF em camadas, desafios a bots, credential stuffing e resposta a ataques. |
| [`injection-and-ssrf-prevention`](skills/injection-and-ssrf-prevention/SKILL.md) | Protege entradas contra injeções, XSS, path traversal, desserialização insegura e SSRF e valida os controles com testes de regressão. |
| [`sbom-and-artifact-provenance`](skills/sbom-and-artifact-provenance/SKILL.md) | Gera SBOMs, assina artefatos e verifica atestações de proveniência no fluxo de release. |
| [`vulnerability-status-and-vex`](skills/vulnerability-status-and-vex/SKILL.md) | Classifica e comunica o status de vulnerabilidades por versão ou artefato usando VEX. |
| [`coordinated-vulnerability-disclosure`](skills/coordinated-vulnerability-disclosure/SKILL.md) | Estrutura o recebimento privado de relatos e a coordenação de avisos de segurança aprovados. |
| [`ci-cd-workflow-hardening`](skills/ci-cd-workflow-hardening/SKILL.md) | Reforça permissões, isolamento de runners e identidades de deploy e valida a separação entre PRs e releases. |
| [`infrastructure-security-policy-as-code`](skills/infrastructure-security-policy-as-code/SKILL.md) | Versiona controles de segurança e valida planos de infraestrutura e exceções antes da aplicação. |
| [`security-audit-logging`](skills/security-audit-logging/SKILL.md) | Registra ações sensíveis e valida integridade, acesso e entrega das evidências de auditoria. |
| [`third-party-risk-management`](skills/third-party-risk-management/SKILL.md) | Reavalia riscos de fornecedores contratados, monitora evidências e verifica a retirada de acessos no desligamento. |
| [`security-compliance-controls-and-evidence`](skills/security-compliance-controls-and-evidence/SKILL.md) | Mapeia controles a SOC 2, ISO 27001 ou PCI DSS, avalia lacunas, reúne evidências de auditoria e automatiza a recertificação de acessos. |
| [`incident-evidence-preservation`](skills/incident-evidence-preservation/SKILL.md) | Preserva evidências digitais e valida integridade, proveniência e cadeia de custódia. |
| [`data-loss-prevention`](skills/data-loss-prevention/SKILL.md) | Classifica conteúdo e aplica políticas de saída por canal e destino em exportações e compartilhamentos. |
| [`privacy-rights-and-consent-management`](skills/privacy-rights-and-consent-management/SKILL.md) | Atende pedidos de acesso, correção, portabilidade e eliminação de titulares e registra e propaga consentimentos e revogações. |
| [`privacy-impact-assessment-and-privacy-by-design`](skills/privacy-impact-assessment-and-privacy-by-design/SKILL.md) | Avalia o impacto à privacidade antes de construir: dados pessoais, base legal, minimização, riscos, salvaguardas e decisão documentada. |
| [`security-detection-engineering`](skills/security-detection-engineering/SKILL.md) | Versiona e testa regras que transformam eventos de segurança em alertas investigáveis. |
| [`security-testing-automation`](skills/security-testing-automation/SKILL.md) | Configura SAST, DAST, varredura de segredos e fuzzing no CI, com linha de base, triagem de falsos positivos e bloqueio de merge. |
| [`container-runtime-hardening`](skills/container-runtime-hardening/SKILL.md) | Restringe privilégios, montagens, identidades e rede de contêineres Docker e Kubernetes e valida os controles. |
| [`linux-server-hardening-and-administration`](skills/linux-server-hardening-and-administration/SKILL.md) | Protege e opera servidores Linux: SSH, privilégios, firewall, serviços, logs e verificação de linha de base. |
| [`cloud-network-segmentation`](skills/cloud-network-segmentation/SKILL.md) | Restringe e valida fluxos entre redes, ambientes e contas ou projetos de nuvem. |
| [`secure-remote-access-and-zero-trust`](skills/secure-remote-access-and-zero-trust/SKILL.md) | Protege o acesso remoto de pessoas e dispositivos com zero trust, acesso condicional e acesso privilegiado sob demanda. |
| [`browser-security-headers`](skills/browser-security-headers/SKILL.md) | Configura e valida CSP, restrições de incorporação, HSTS e CORS na resposta final ao navegador. |
| [`desktop-application-security`](skills/desktop-application-security/SKILL.md) | Protege credenciais locais, permissões e comunicação entre processos em aplicativos desktop nativos. |
| [`mobile-app-security`](skills/mobile-app-security/SKILL.md) | Audita e reforça apps Android e iOS quanto a armazenamento local, confiança na rede, deep links, integridade e proteção do binário. |
| [`dependency-license-compliance`](skills/dependency-license-compliance/SKILL.md) | Audita licenças de dependências, gera avisos de terceiros e aplica verificações no CI e nos releases. |

### Arquitetura

| Skill | Quando usar |
| --- | --- |
| [`rabbitmq-implementation`](skills/rabbitmq-implementation/SKILL.md) | Implementa ou otimiza produtores, consumidores, filas, confirmações e retries. |
| [`event-replay-and-dlq-recovery`](skills/event-replay-and-dlq-recovery/SKILL.md) | Diagnostica filas de falhas e planeja e executa reprocessamentos autorizados. |
| [`incremental-legacy-modernization`](skills/incremental-legacy-modernization/SKILL.md) | Moderniza legados por modularização ou extração gradual, com transferência de escrita e reversão. |
| [`architecture-tests-and-module-boundaries`](skills/architecture-tests-and-module-boundaries/SKILL.md) | Verifica ciclos e fronteiras de módulos e detecta desvios entre diagramas C4, código e traces do OpenTelemetry. |
| [`architecture-documentation-and-decisions`](skills/architecture-documentation-and-decisions/SKILL.md) | Documenta a arquitetura com diagramas C4 versionados e registros de decisões arquiteturais. |
| [`domain-driven-architecture`](skills/domain-driven-architecture/SKILL.md) | Define contextos delimitados, donos de regras e contratos e valida os limites em um fluxo de negócio. |
| [`hexagonal-architecture`](skills/hexagonal-architecture/SKILL.md) | Isola dependências de infraestrutura com portas e adaptadores e valida o caso de uso pelo fluxo real. |
| [`serverless-architecture`](skills/serverless-architecture/SKILL.md) | Projeta, revisa e migra cargas para funções serverless, com limites, concorrência, cold start, idempotência e custo. |
| [`api-gateway-and-edge-routing`](skills/api-gateway-and-edge-routing/SKILL.md) | Projeta e revisa gateway, proxy reverso e ingress: rotas, TLS, autenticação na borda, timeouts e implantação gradual. |
| [`architecture-tradeoff-analysis`](skills/architecture-tradeoff-analysis/SKILL.md) | Compara alternativas de arquitetura com critérios mensuráveis, experimentos e ADRs. |
| [`modular-monolith-design`](skills/modular-monolith-design/SKILL.md) | Organiza módulos em um monólito, preservando interfaces, propriedade dos dados e transações. |
| [`saas-tenant-placement-architecture`](skills/saas-tenant-placement-architecture/SKILL.md) | Define a alocação e o roteamento de clientes SaaS em ambientes compartilhados ou dedicados. |
| [`api-composition-and-bff`](skills/api-composition-and-bff/SKILL.md) | Compõe respostas de vários serviços por canal, com limites de latência e regras para falhas parciais. |
| [`event-sourced-domain-state`](skills/event-sourced-domain-state/SKILL.md) | Usa eventos como fonte oficial do estado de domínio e valida gravação concorrente e reconstrução. |
| [`plugin-extension-architecture`](skills/plugin-extension-architecture/SKILL.md) | Define pontos de extensão, compatibilidade e ciclo de vida de plugins na aplicação. |
| [`database-sharding-architecture`](skills/database-sharding-architecture/SKILL.md) | Define chaves de distribuição, roteamento e rebalanceamento de shards de banco de dados. |
| [`distributed-service-configuration`](skills/distributed-service-configuration/SKILL.md) | Valida e distribui configurações de execução entre serviços com versões diferentes. |
| [`distributed-coordination-and-leader-election`](skills/distributed-coordination-and-leader-election/SKILL.md) | Coordena réplicas com eleição de líder, concessões temporárias e rejeição de escritas de líderes antigos. |
| [`service-mesh-architecture`](skills/service-mesh-architecture/SKILL.md) | Avalia e implanta malhas de serviços com mTLS, autorização, controle de tráfego e medição de custos. |
| [`distributed-consistency-architecture`](skills/distributed-consistency-architecture/SKILL.md) | Define e testa garantias de leitura entre serviços, caches e réplicas após escritas e durante falhas. |
| [`long-running-operation-architecture`](skills/long-running-operation-architecture/SKILL.md) | Projeta operações de longa duração com HTTP 202, consulta de progresso, cancelamento, retomada por checkpoints e migração entre versões. |
| [`service-discovery-architecture`](skills/service-discovery-architecture/SKILL.md) | Resolve e atualiza destinos de serviços em execução e valida sua retirada e substituição. |
| [`workload-failure-isolation`](skills/workload-failure-isolation/SKILL.md) | Isola recursos entre cargas e testa a degradação controlada e a recuperação gradual de fluxos críticos. |
| [`multi-region-architecture`](skills/multi-region-architecture/SKILL.md) | Projeta e testa a arquitetura multirregião, com roteamento de tráfego, posicionamento de estado, consistência, residência de dados e failover regional. |
| [`cloud-migration-planning`](skills/cloud-migration-planning/SKILL.md) | Planeja e executa a migração de cargas para a nuvem: inventário, estratégia, ondas, virada e reversão. |
| [`control-plane-reconciliation`](skills/control-plane-reconciliation/SKILL.md) | Provisiona recursos por estado desejado e valida a reconciliação do ciclo de vida. |
| [`outbound-webhook-architecture`](skills/outbound-webhook-architecture/SKILL.md) | Define assinaturas, destinos e entrega confiável de webhooks de saída. |
| [`migration-risk-classification`](skills/migration-risk-classification/SKILL.md) | Classifica migrações de banco, aplicações e infraestrutura por impacto, risco e reversibilidade. |
| [`system-decommissioning`](skills/system-decommissioning/SKILL.md) | Desativa sistemas legados em etapas e valida dependências, retenção e baixa de recursos. |
| [`microfrontend-architecture`](skills/microfrontend-architecture/SKILL.md) | Compõe microfrontends com contratos de navegação, deploy independente e reversão por rota. |
| [`domain-state-machine-design`](skills/domain-state-machine-design/SKILL.md) | Define e valida estados, transições e invariantes de entidades de negócio. |
| [`business-decision-table-design`](skills/business-decision-table-design/SKILL.md) | Modela e testa decisões de negócio com regras versionadas, precedência e vigência. |
| [`temporal-data-modeling`](skills/temporal-data-modeling/SKILL.md) | Modela vigência e data de registro para consultas históricas e correções retroativas. |
| [`service-catalog-and-ownership`](skills/service-catalog-and-ownership/SKILL.md) | Cria catálogos em YAML e integra serviços, responsáveis e referências operacionais ao Backstage. |
| [`distributed-transactions-and-sagas`](skills/distributed-transactions-and-sagas/SKILL.md) | Desenha, revisa, implementa e testa sagas e compensações entre serviços. |
| [`event-schema-evolution`](skills/event-schema-evolution/SKILL.md) | Revisa, planeja, implementa e testa a evolução de esquemas de eventos e CDC. |
| [`kafka-stream-processing`](skills/kafka-stream-processing/SKILL.md) | Planeja, implementa e testa consumidores Kafka e topologias Kafka Streams. |
| [`transactional-outbox`](skills/transactional-outbox/SKILL.md) | Revisa, implementa e testa publicação confiável de eventos por worker ou CDC com Kafka e RabbitMQ. |
| [`transactional-inbox`](skills/transactional-inbox/SKILL.md) | Planeja, implementa e testa recebimento transacional e deduplicação em Kafka, RabbitMQ e webhooks. |
| [`read-models-and-projections`](skills/read-models-and-projections/SKILL.md) | Avalia, implementa e testa modelos de leitura, projeções e reconstruções. |

### Dados

| Skill | Quando usar |
| --- | --- |
| [`database-modeling`](skills/database-modeling/SKILL.md) | Modela bancos relacionais ou documenta esquemas existentes com Mermaid, dicionário e SQL quando aplicável. |
| [`database-migration`](skills/database-migration/SKILL.md) | Migra dados entre instâncias ou motores, valida a integridade e planeja a transferência de escritas. |
| [`database-maintenance-and-version-upgrades`](skills/database-maintenance-and-version-upgrades/SKILL.md) | Planeja manutenção rotineira de bancos e upgrades de versão com ensaio, reversão e verificação. |
| [`zero-downtime-schema-migrations`](skills/zero-downtime-schema-migrations/SKILL.md) | Revisa, implementa e ensaia mudanças de esquema com tráfego ativo. |
| [`data-quality-validation`](skills/data-quality-validation/SKILL.md) | Diagnostica problemas de qualidade de dados e configura verificações contínuas com alertas. |
| [`exploratory-data-analysis-and-statistics`](skills/exploratory-data-analysis-and-statistics/SKILL.md) | Explora dados para responder perguntas: perfil, hipóteses, métodos estatísticos, incerteza e relatório reprodutível. |
| [`web-scraping-and-data-collection`](skills/web-scraping-and-data-collection/SKILL.md) | Coleta dados da web com limites legais e éticos, robots.txt, limite de taxa, parsing resiliente e proveniência. |
| [`cross-system-data-reconciliation`](skills/cross-system-data-reconciliation/SKILL.md) | Diagnostica divergências entre sistemas e configura conciliação recorrente e reparos autorizados. |
| [`entity-resolution-and-record-linkage`](skills/entity-resolution-and-record-linkage/SKILL.md) | Vincula registros que representam a mesma entidade e valida correspondências ambíguas. |
| [`dimensional-data-modeling`](skills/dimensional-data-modeling/SKILL.md) | Modela fatos e dimensões para analytics e testa agregações sem dupla contagem. |
| [`analytics-semantic-layer`](skills/analytics-semantic-layer/SKILL.md) | Publica métricas versionadas e valida sua consistência entre relatórios. |
| [`data-visualization-and-dashboards`](skills/data-visualization-and-dashboards/SKILL.md) | Projeta e revisa gráficos e dashboards: tipo de gráfico, leitura honesta, acessibilidade, desempenho e correção dos números. |
| [`data-contract-design-and-validation`](skills/data-contract-design-and-validation/SKILL.md) | Versiona e valida garantias de esquema, significado e atualização de conjuntos de dados. |
| [`data-product-ownership-and-data-mesh`](skills/data-product-ownership-and-data-mesh/SKILL.md) | Trata dados como produtos com dono, consumidores, níveis de serviço, catálogo, versões e governança federada. |
| [`reference-data-management`](skills/reference-data-management/SKILL.md) | Versiona códigos compartilhados e valida mapeamentos, leitura histórica e compatibilidade entre consumidores. |
| [`historical-data-backfill`](skills/historical-data-backfill/SKILL.md) | Recalcula recortes históricos e valida sua publicação em paralelo à carga corrente. |
| [`point-in-time-training-data`](skills/point-in-time-training-data/SKILL.md) | Reconstrói datasets históricos de ML e valida cortes temporais, dados atrasados e maturidade dos rótulos. |
| [`ml-feature-serving-and-consistency`](skills/ml-feature-serving-and-consistency/SKILL.md) | Serve atributos de ML em lote e tempo real e valida consistência entre treino e inferência. |
| [`lakehouse-table-maintenance`](skills/lakehouse-table-maintenance/SKILL.md) | Compacta tabelas lakehouse e valida a expiração de versões com ingestão e consultas ativas. |
| [`data-pipeline-orchestration`](skills/data-pipeline-orchestration/SKILL.md) | Orquestra pipelines pela prontidão das partições e valida a publicação das saídas. |
| [`incremental-analytics-transformations`](skills/incremental-analytics-transformations/SKILL.md) | Aplica mudanças em tabelas analíticas e compara a carga incremental com uma reconstrução completa. |
| [`analytics-data-access-governance`](skills/analytics-data-access-governance/SKILL.md) | Aplica e valida políticas de acesso em consultas, painéis, caches, exportações e relatórios. |
| [`differential-privacy-for-analytics`](skills/differential-privacy-for-analytics/SKILL.md) | Protege divulgações de estatísticas e valida limites de contribuição, orçamento acumulado e utilidade. |
| [`data-warehouse-cost-governance`](skills/data-warehouse-cost-governance/SKILL.md) | Atribui custos de warehouse por carga e valida otimizações sem comprometer metas de atualização. |
| [`reproducible-data-sampling`](skills/reproducible-data-sampling/SKILL.md) | Seleciona amostras reproduzíveis e valida cobertura e estimativas de auditoria. |
| [`data-incident-response`](skills/data-incident-response/SKILL.md) | Contém erros em dados publicados e verifica a correção nos consumidores afetados. |
| [`federated-analytics-queries`](skills/federated-analytics-queries/SKILL.md) | Combina fontes em tempo de consulta e valida consistência, custo e impacto na origem. |
| [`geospatial-data-modeling-and-queries`](skills/geospatial-data-modeling-and-queries/SKILL.md) | Modela pontos e áreas e valida consultas espaciais por distância e pertencimento. |
| [`address-validation-and-geocoding`](skills/address-validation-and-geocoding/SKILL.md) | Normaliza, valida e geocodifica endereços com controle de precisão e revisão de ambiguidades. |
| [`time-series-data-modeling`](skills/time-series-data-modeling/SKILL.md) | Modela séries temporais e valida agregações, retenção por resolução e medições atrasadas. |
| [`graph-data-modeling-and-queries`](skills/graph-data-modeling-and-queries/SKILL.md) | Modela nós e relações e testa consultas em grafos com ciclos e múltiplos caminhos. |
| [`document-database-modeling`](skills/document-database-modeling/SKILL.md) | Modela coleções e valida incorporação, referências e consistência em bancos de documentos. |
| [`key-value-data-modeling`](skills/key-value-data-modeling/SKILL.md) | Modela chaves em bancos chave-valor persistentes e valida paginação, escritas condicionais e partições quentes. |
| [`financial-ledger-and-audit-trail`](skills/financial-ledger-and-audit-trail/SKILL.md) | Modela e implementa partidas dobradas e trilha de auditoria para pagamentos, estornos e carteiras. |
| [`marketplace-seller-payouts`](skills/marketplace-seller-payouts/SKILL.md) | Calcula comissões, saldos e repasses de vendedores com conciliação e reversões. |
| [`electronic-invoicing-and-tax-compliance`](skills/electronic-invoicing-and-tax-compliance/SKILL.md) | Implementa emissão de documentos fiscais eletrônicos e cálculo de impostos com regras versionadas, idempotência e guarda. |
| [`monetary-data-and-currency-conversion`](skills/monetary-data-and-currency-conversion/SKILL.md) | Padroniza valores monetários, câmbio, arredondamento e rateios reproduzíveis entre sistemas. |
| [`data-lineage-catalog`](skills/data-lineage-catalog/SKILL.md) | Mapeia origens, transformações e consumidores e mantém catálogos de dados atualizados. |
| [`vector-search-and-embedding-indexes`](skills/vector-search-and-embedding-indexes/SKILL.md) | Projeta, opera e ajusta índices vetoriais de busca semântica e híbrida, com ciclo dos embeddings, filtros por metadados e reindexação. |
| [`change-data-capture`](skills/change-data-capture/SKILL.md) | Desenha, implementa e testa captura contínua de alterações com retomada e reconciliação. |
| [`data-retention-lifecycle`](skills/data-retention-lifecycle/SKILL.md) | Audita retenção e implementa rotinas de arquivamento, anonimização e exclusão aprovadas. |
| [`safe-test-data`](skills/safe-test-data/SKILL.md) | Gera dados sintéticos e mascara cópias autorizadas para testes e homologação. |
| [`database-performance-optimization`](skills/database-performance-optimization/SKILL.md) | Diagnostica gargalos em bancos relacionais e NoSQL e compara o efeito de melhorias. |
| [`database-observability-and-alerting`](skills/database-observability-and-alerting/SKILL.md) | Configura coleta contínua e alertas de conexões, latência, bloqueios e replicação em bancos. |
| [`database-connection-pooling`](skills/database-connection-pooling/SKILL.md) | Dimensiona pools de banco e testa saturação, reconexão e compatibilidade de sessões. |
| [`orm-schema-validation`](skills/orm-schema-validation/SKILL.md) | Detecta ORMs, compara modelos, migrations e catálogo e gera um relatório. |
| [`orm-schema-remediation`](skills/orm-schema-remediation/SKILL.md) | Implementa correções a partir do relatório de validação do ORM. |
| [`backup-and-recovery`](skills/backup-and-recovery/SKILL.md) | Configura backups, testa restauração e conduz recuperações autorizadas. |
| [`desktop-local-data-and-recovery`](skills/desktop-local-data-and-recovery/SKILL.md) | Protege bancos e documentos locais em apps desktop, com gravação segura, migração e restauração testada. |
| [`database-replication-and-failover`](skills/database-replication-and-failover/SKILL.md) | Configura replicação e ensaia a promoção segura, o roteamento e a reintegração do antigo primário. |
| [`document-extraction-and-validation`](skills/document-extraction-and-validation/SKILL.md) | Extrai campos de PDFs, imagens e planilhas com referência à origem e validação de dados. |

### Desenvolvimento

| Skill | Quando usar |
| --- | --- |
| [`project-review-router`](skills/project-review-router/SKILL.md) | Detecta stack e fase do pedido e seleciona e ordena as skills para revisão encadeada. |
| [`skill-catalog-validation-and-maintenance`](skills/skill-catalog-validation-and-maintenance/SKILL.md) | Verifica arquivos de skills, links, subtotais, instalação e correspondência com o catálogo remoto. |
| [`frontend-design`](skills/frontend-design/SKILL.md) | Cria e refina interfaces com identidade visual, acessibilidade e responsividade. |
| [`accessible-web-media-player`](skills/accessible-web-media-player/SKILL.md) | Implementa players web acessíveis com controles de reprodução, faixas e recuperação de falhas. |
| [`frontend-file-upload-experience`](skills/frontend-file-upload-experience/SKILL.md) | Implementa seleção, prévia, progresso por arquivo e recuperação de falhas de upload. |
| [`rich-text-editor-development`](skills/rich-text-editor-development/SKILL.md) | Desenvolve editores de texto rico com colagem, histórico e documentos versionados. |
| [`command-palette-and-keyboard-shortcuts`](skills/command-palette-and-keyboard-shortcuts/SKILL.md) | Implementa paletas de comandos e atalhos contextuais acessíveis. |
| [`browser-print-layouts`](skills/browser-print-layouts/SKILL.md) | Implementa layouts de impressão web e valida paginação e registros incluídos. |
| [`frontend-routing-and-navigation`](skills/frontend-routing-and-navigation/SKILL.md) | Implementa rotas web, links diretos, histórico e restauração de foco. |
| [`accessible-drag-and-drop`](skills/accessible-drag-and-drop/SKILL.md) | Implementa ordenação e movimentação acessíveis com alternativas a arrastar. |
| [`pwa-installation-and-updates`](skills/pwa-installation-and-updates/SKILL.md) | Configura instalação de PWAs e valida atualizações com sessões abertas. |
| [`interactive-data-tables-and-grids`](skills/interactive-data-tables-and-grids/SKILL.md) | Implementa tabelas interativas, seleção entre páginas e ações em lote. |
| [`complex-forms-and-multistep-flows`](skills/complex-forms-and-multistep-flows/SKILL.md) | Implementa formulários em etapas com ramificações, rascunho e retomada. |
| [`ui-motion-and-transitions`](skills/ui-motion-and-transitions/SKILL.md) | Implementa animações de interface acessíveis e interrompíveis. |
| [`ui-microcopy-and-messaging`](skills/ui-microcopy-and-messaging/SKILL.md) | Define e valida rótulos, mensagens de erro, feedback e confirmações. |
| [`ui-prototyping-and-design-handoff`](skills/ui-prototyping-and-design-handoff/SKILL.md) | Leva a ideia ao design aprovado: wireframes, protótipo clicável, revisão e entrega à engenharia com estados e especificações. |
| [`design-system-and-component-library`](skills/design-system-and-component-library/SKILL.md) | Cria ou consolida design systems com tokens, componentes acessíveis e testes de regressão visual. |
| [`react-component-composition`](skills/react-component-composition/SKILL.md) | Cria e refatora APIs de componentes React com composição, slots, variantes e testes de interação. |
| [`frontend-state-and-data-fetching`](skills/frontend-state-and-data-fetching/SKILL.md) | Organiza estado e busca de dados no frontend: cache do servidor, carregamento e erro, mutações e formulários. |
| [`internationalization-and-localization`](skills/internationalization-and-localization/SKILL.md) | Planeja e implementa suporte a idiomas e formatos regionais em aplicações novas e existentes. |
| [`accessibility-audit-and-remediation`](skills/accessibility-audit-and-remediation/SKILL.md) | Audita acessibilidade, prioriza achados e implementa correções com testes de regressão. |
| [`frontend-performance-optimization`](skills/frontend-performance-optimization/SKILL.md) | Audita Core Web Vitals, corrige gargalos e configura limites de desempenho no CI. |
| [`react-nextjs-performance`](skills/react-nextjs-performance/SKILL.md) | Mede e corrige gargalos em React e Next.js com App Router e Pages Router. |
| [`react-native-expo-performance`](skills/react-native-expo-performance/SKILL.md) | Mede e corrige gargalos em Expo e React Native com validação em dispositivos. |
| [`mobile-end-to-end-testing`](skills/mobile-end-to-end-testing/SKILL.md) | Implementa testes de ponta a ponta em Android e iOS, localmente e no CI. |
| [`native-ios-android-development`](skills/native-ios-android-development/SKILL.md) | Constrói e revisa apps nativos Swift/SwiftUI e Kotlin/Compose: arquitetura, ciclo de vida, concorrência e permissões. |
| [`mobile-accessibility`](skills/mobile-accessibility/SKILL.md) | Audita e corrige acessibilidade em apps móveis com VoiceOver, TalkBack, texto dinâmico e alvos de toque. |
| [`desktop-accessibility-audit-and-remediation`](skills/desktop-accessibility-audit-and-remediation/SKILL.md) | Audita e corrige acessibilidade em apps desktop nativos com teclado, leitores de tela e APIs de plataforma. |
| [`game-development`](skills/game-development/SKILL.md) | Projeta e revisa jogos em Unity, Unreal ou Godot: game loop, desempenho, dados salvos, multiplayer e playtests. |
| [`web-canvas-and-3d-graphics`](skills/web-canvas-and-3d-graphics/SKILL.md) | Constrói e revisa gráficos 2D e 3D no navegador com Canvas, WebGL e WebGPU, com desempenho e acessibilidade. |
| [`iot-and-embedded-systems`](skills/iot-and-embedded-systems/SKILL.md) | Projeta e revisa IoT e firmware: restrições de energia e memória, identidade, atualização segura e operação de frotas. |
| [`web-end-to-end-testing`](skills/web-end-to-end-testing/SKILL.md) | Projeta, estabiliza e executa testes de ponta a ponta de aplicações web no navegador, localmente e no CI. |
| [`visual-regression-testing`](skills/visual-regression-testing/SKILL.md) | Detecta regressões visuais de páginas e jornadas com capturas reproduzíveis e revisão de referências no CI. |
| [`cross-browser-and-device-compatibility`](skills/cross-browser-and-device-compatibility/SKILL.md) | Define e audita o suporte a navegadores e dispositivos com detecção de recursos, polyfills e melhoria progressiva. |
| [`desktop-and-browser-extension-development`](skills/desktop-and-browser-extension-development/SKILL.md) | Desenvolve e revisa apps desktop e extensões de navegador: isolamento, permissões, IPC, assinatura e atualização. |
| [`native-desktop-application-development`](skills/native-desktop-application-development/SKILL.md) | Desenvolve e revisa apps desktop nativos em WPF, WinUI 3, SwiftUI/AppKit e Qt, com testes de ciclo de vida e integração por sistema. |
| [`desktop-end-to-end-testing`](skills/desktop-end-to-end-testing/SKILL.md) | Automatiza jornadas em apps desktop instalados, com diálogos nativos, foco, persistência e evidências no CI. |
| [`technical-seo-and-indexing`](skills/technical-seo-and-indexing/SKILL.md) | Audita e implementa rastreamento, indexação, metadados e validação de migrações de sites. |
| [`application-search-and-relevance`](skills/application-search-and-relevance/SKILL.md) | Implementa busca interna no banco ou em motor dedicado e avalia relevância, latência e permissões. |
| [`transactional-notifications-and-delivery`](skills/transactional-notifications-and-delivery/SKILL.md) | Implementa e-mail transacional, push e avisos no aplicativo com filas, deduplicação e acompanhamento de entrega. |
| [`file-upload-and-object-storage`](skills/file-upload-and-object-storage/SKILL.md) | Implementa uploads pelo backend ou com URLs assinadas, validação de arquivos e downloads autorizados. |
| [`bulk-data-import-and-export`](skills/bulk-data-import-and-export/SKILL.md) | Implementa importação e exportação de CSV e Excel com validação, reprocessamento e controle de acesso. |
| [`pdf-and-report-generation`](skills/pdf-and-report-generation/SKILL.md) | Gera PDFs e relatórios a partir de dados: modelos, paginação, acessibilidade, segurança do renderizador e testes. |
| [`realtime-updates-and-streaming`](skills/realtime-updates-and-streaming/SKILL.md) | Implementa atualizações em tempo real com WebSocket e SSE, reconexão e retomada de eventos. |
| [`webrtc-and-video-calls`](skills/webrtc-and-video-calls/SKILL.md) | Constrói chamadas de áudio e vídeo com WebRTC: sinalização, STUN/TURN, topologia SFU, qualidade e segurança. |
| [`real-time-collaborative-editing`](skills/real-time-collaborative-editing/SKILL.md) | Projeta edição simultânea por vários usuários com CRDT ou OT, presença, desfazer e testes de convergência. |
| [`scheduled-jobs-and-background-processing`](skills/scheduled-jobs-and-background-processing/SKILL.md) | Implementa tarefas periódicas e processamento assíncrono com filas, workers e recuperação de falhas. |
| [`date-time-and-timezone-handling`](skills/date-time-and-timezone-handling/SKILL.md) | Trata datas, horas, fusos, horário de verão e eventos recorrentes sem erros de conversão. |
| [`appointment-booking-and-availability`](skills/appointment-booking-and-availability/SKILL.md) | Implementa disponibilidade, reservas concorrentes, cancelamentos e remarcações de pessoas e recursos. |
| [`workflow-automation-and-integrations`](skills/workflow-automation-and-integrations/SKILL.md) | Automatiza fluxos entre sistemas com low-code ou scripts: gatilhos, mapeamento, erros, credenciais e monitoramento. |
| [`cache-strategy-and-invalidation`](skills/cache-strategy-and-invalidation/SKILL.md) | Audita e implementa cache e invalidação no navegador, na CDN e no backend. |
| [`offline-first-and-data-sync`](skills/offline-first-and-data-sync/SKILL.md) | Implementa consulta e edição offline, sincronização e resolução de conflitos em aplicações web e desktop. |
| [`automated-regression-testing`](skills/automated-regression-testing/SKILL.md) | Cria ou amplia testes e configura checks obrigatórios de merge. |
| [`changed-code-test-coverage`](skills/changed-code-test-coverage/SKILL.md) | Mede cobertura de linhas e ramificações alteradas no PR e valida critérios no CI. |
| [`combinatorial-testing-and-coverage`](skills/combinatorial-testing-and-coverage/SKILL.md) | Gera matrizes de testes combinatórios e verifica a cobertura de interações no CI. |
| [`qa-planning-and-exploratory-testing`](skills/qa-planning-and-exploratory-testing/SKILL.md) | Planeja QA por risco, conduz testes exploratórios manuais e orienta triagem e revalidação de defeitos. |
| [`user-acceptance-testing`](skills/user-acceptance-testing/SKILL.md) | Conduz homologação com usuários e registra o aceite de negócio para o build validado. |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Aplica o ciclo vermelho, verde e refatoração a funcionalidades novas e mudanças em código legado. |
| [`mutation-testing-and-assertion-quality`](skills/mutation-testing-and-assertion-quality/SKILL.md) | Mede a qualidade das asserções com testes de mutação, orienta melhorias e integra a análise ao CI. |
| [`property-based-testing`](skills/property-based-testing/SKILL.md) | Verifica invariantes de funções e fluxos com estado usando entradas geradas e contraexemplos reproduzíveis. |
| [`differential-testing-and-migration-validation`](skills/differential-testing-and-migration-validation/SKILL.md) | Compara implementações e valida refatorações, trocas de bibliotecas e migrações entre serviços ou stacks. |
| [`flaky-test-diagnosis-and-remediation`](skills/flaky-test-diagnosis-and-remediation/SKILL.md) | Diagnostica e corrige testes intermitentes unitários, de integração e de ponta a ponta no navegador. |
| [`systematic-bug-diagnosis`](skills/systematic-bug-diagnosis/SKILL.md) | Investiga causas de bugs de aplicação e valida correções com testes de regressão. |
| [`parallel-processing-and-worker-pools`](skills/parallel-processing-and-worker-pools/SKILL.md) | Paraleliza tarefas intensivas em CPU com pools limitados de workers e compara desempenho e resultados com a execução sequencial. |
| [`concurrency-and-race-condition-diagnosis`](skills/concurrency-and-race-condition-diagnosis/SKILL.md) | Diagnostica e previne condições de corrida, deadlocks e atualizações perdidas com testes de concorrência. |
| [`smart-contract-development-and-security`](skills/smart-contract-development-and-security/SKILL.md) | Escreve, revisa e testa smart contracts: controle de acesso, reentrância, upgrade e implantação segura. |
| [`webassembly-development-and-integration`](skills/webassembly-development-and-integration/SKILL.md) | Compila e integra módulos WebAssembly: toolchain, fronteira com JS, desempenho, tamanho e segurança. |
| [`shell-scripting-and-automation`](skills/shell-scripting-and-automation/SKILL.md) | Escreve e reforça scripts de shell: aspas, erros, portabilidade, idempotência e testes. |
| [`technical-debt-assessment-and-prioritization`](skills/technical-debt-assessment-and-prioritization/SKILL.md) | Identifica, mede e prioriza dívida técnica e define um plano de pagamento justificado. |
| [`custom-linter-and-static-analysis`](skills/custom-linter-and-static-analysis/SKILL.md) | Cria regras de análise estática com AST, diagnósticos de arquitetura, correções automáticas e testes de regressão. |
| [`compiler-and-transpiler-development`](skills/compiler-and-transpiler-development/SKILL.md) | Cria compiladores e transpiladores com gramática, AST, diagnósticos, transformações, geração de código e validação diferencial. |
| [`code-refactoring-and-safe-restructuring`](skills/code-refactoring-and-safe-restructuring/SKILL.md) | Reestrutura código sem mudar o comportamento: passos pequenos, testes de caracterização, codemods e separação da mudança de funcionalidade. |
| [`dotnet-csharp-development`](skills/dotnet-csharp-development/SKILL.md) | Constrói e corrige aplicações .NET e C#: nulidade, async, injeção de dependência, EF Core, analisadores e testes. |
| [`rust-development-and-cargo`](skills/rust-development-and-cargo/SKILL.md) | Desenvolve aplicações e bibliotecas Rust com ownership, erros, concorrência, workspaces Cargo e testes multiplataforma. |
| [`native-language-bindings-and-ffi`](skills/native-language-bindings-and-ffi/SKILL.md) | Integra bibliotecas nativas entre linguagens com FFI, contratos ABI, ownership, erros e testes de consumidores reais. |
| [`typescript-strict-typing`](skills/typescript-strict-typing/SKILL.md) | Adota TypeScript estrito: opções do tsconfig, remoção de any, estreitamento de tipos e validação nas fronteiras. |
| [`nodejs-runtime-and-streams`](skills/nodejs-runtime-and-streams/SKILL.md) | Desenvolve runtime Node.js com event loop, streams, backpressure, cancelamento e liberação de recursos. |
| [`javascript-framework-creation`](skills/javascript-framework-creation/SKILL.md) | Cria frameworks JavaScript e TypeScript com núcleo, API pública, aplicação de exemplo e primeira publicação automatizada no npm. |
| [`framework-scaffolding-and-project-generators`](skills/framework-scaffolding-and-project-generators/SKILL.md) | Cria geradores de projetos para frameworks com npm create, templates configuráveis, instalação e testes multiplataforma. |
| [`javascript-framework-evolution`](skills/javascript-framework-evolution/SKILL.md) | Atualiza frameworks próprios em JavaScript e TypeScript, testa compatibilidade e migrações e automatiza novas versões no npm. |
| [`framework-plugin-development`](skills/framework-plugin-development/SKILL.md) | Desenvolve plugins instaláveis para frameworks existentes, com contratos públicos, hooks, isolamento, matriz de versões e testes em consumidor separado. |
| [`python-development-and-typing`](skills/python-development-and-typing/SKILL.md) | Desenvolve código Python com tipagem estática, asyncio, validação, recursos e testes multiplataforma. |
| [`python-packaging-and-pyproject`](skills/python-packaging-and-pyproject/SKILL.md) | Descreve, constrói e publica pacotes Python com pyproject.toml, dependências, wheels e publicação confiável. |
| [`chat-bot-and-messaging-app-development`](skills/chat-bot-and-messaging-app-development/SKILL.md) | Cria bots e apps para Slack, Teams, Discord, Telegram e WhatsApp: eventos, assinatura, permissões, limites e entrega confiável. |
| [`spreadsheet-modeling-and-automation`](skills/spreadsheet-modeling-and-automation/SKILL.md) | Projeta, audita e automatiza planilhas no Excel e no Google Sheets: estrutura, fórmulas, validação, proteção e scripts. |
| [`application-error-handling`](skills/application-error-handling/SKILL.md) | Projeta e audita a classificação, a propagação, a retentativa, o registro e a comunicação de erros da aplicação. |
| [`code-review-and-pr-feedback`](skills/code-review-and-pr-feedback/SKILL.md) | Revisa PRs, implementa feedback aplicável e valida correções por comentário. |
| [`business-rules-engine-development`](skills/business-rules-engine-development/SKILL.md) | Implementa motor de regras JSON com editor visual, simulação, cache e ativação reversível de versões. |
| [`spec-to-implementation`](skills/spec-to-implementation/SKILL.md) | Transforma requisitos de funcionalidades novas ou existentes em alterações verificáveis. |
| [`requirements-discovery-and-solution-design`](skills/requirements-discovery-and-solution-design/SKILL.md) | Define requisitos e valida soluções para funcionalidades novas e fluxos existentes. |
| [`usability-testing-and-ux-research`](skills/usability-testing-and-ux-research/SKILL.md) | Planeja e conduz testes de usabilidade e pesquisa com usuários e prioriza correções com evidência. |
| [`git-worktree-workflows`](skills/git-worktree-workflows/SKILL.md) | Cria e valida worktrees isoladas para funcionalidades, correções e revisão de PRs. |
| [`integration-test-dependencies`](skills/integration-test-dependencies/SKILL.md) | Provisiona serviços descartáveis e simula APIs externas para testes de integração isolados. |
| [`unused-code-and-data-cleanup`](skills/unused-code-and-data-cleanup/SKILL.md) | Identifica código e dados sem uso, verifica remoções de código e prepara operações de dados para aprovação. |
| [`api-contract-compatibility`](skills/api-contract-compatibility/SKILL.md) | Verifica compatibilidade de APIs HTTP, eventos RabbitMQ e gRPC e integra a revisão ao CI. |
| [`api-documentation-and-sdks`](skills/api-documentation-and-sdks/SKILL.md) | Documenta APIs HTTP com OpenAPI e exemplos executáveis e gera e valida SDKs de integração. |
| [`grpc-and-protobuf-development`](skills/grpc-and-protobuf-development/SKILL.md) | Desenvolve clientes e serviços gRPC com Protobuf, streaming, controle de fluxo, prazos e cancelamento. |
| [`graphql-api-design-and-security`](skills/graphql-api-design-and-security/SKILL.md) | Projeta e protege APIs GraphQL com esquema, desempenho de resolvers, limites de custo, autorização por campo e persisted queries. |
| [`rest-api-design`](skills/rest-api-design/SKILL.md) | Projeta e revisa APIs HTTP/REST: recursos, métodos, erros, paginação, filtros, idempotência e convenções. |
| [`api-product-and-developer-portal`](skills/api-product-and-developer-portal/SKILL.md) | Oferece uma API como produto: portal do desenvolvedor, segurança e rotação de chaves de API, planos e cotas, versões e métricas de uso. |
| [`cli-design-and-development`](skills/cli-design-and-development/SKILL.md) | Cria e moderniza CLIs para pessoas e automações com saídas previsíveis e testes de instalação. |
| [`reproducible-development-environments`](skills/reproducible-development-environments/SKILL.md) | Padroniza ambientes nativos e em contêineres e valida a instalação a partir de um clone limpo. |
| [`technical-documentation-and-maintenance`](skills/technical-documentation-and-maintenance/SKILL.md) | Cria e revisa guias técnicos de instalação, contribuição e manutenção, inclusive governança de projetos abertos, com validação dos exemplos. |
| [`documentation-site-and-docs-as-code`](skills/documentation-site-and-docs-as-code/SKILL.md) | Monta e mantém um site de documentação junto ao código: estrutura, navegação, busca, versões, verificações no CI e publicação. |
| [`agent-project-onboarding`](skills/agent-project-onboarding/SKILL.md) | Configura e migra instruções de projetos para agentes de IA e valida sua descoberta por escopo. |
| [`load-and-capacity-testing`](skills/load-and-capacity-testing/SKILL.md) | Mede capacidade sob carga e configura verificações de regressão de desempenho no CI. |
| [`service-resilience-testing`](skills/service-resilience-testing/SKILL.md) | Planeja e executa testes de falha controlados e verifica a recuperação dos serviços. |
| [`ab-testing-experimentation`](skills/ab-testing-experimentation/SKILL.md) | Planeja, instrumenta e analisa testes A/B e conduz experimentos autorizados. |
| [`product-analytics-instrumentation`](skills/product-analytics-instrumentation/SKILL.md) | Audita eventos de produto, implementa coleta e valida funis e painéis. |
| [`rate-limiting-and-backpressure`](skills/rate-limiting-and-backpressure/SKILL.md) | Implementa limites de tráfego e proteção contra sobrecarga em APIs, filas e workers. |
| [`idempotency-and-reconciliation`](skills/idempotency-and-reconciliation/SKILL.md) | Evita efeitos duplicados e reconcilia operações com resultado incerto em APIs, webhooks e filas. |
| [`subscription-billing`](skills/subscription-billing/SKILL.md) | Planeja e implementa assinaturas de valor fixo e cobrança por consumo. |
| [`payment-checkout-integration`](skills/payment-checkout-integration/SKILL.md) | Planeja e implementa checkout de pagamentos avulsos e assinaturas, confirmação e estornos. |
| [`pix-and-boleto-payments`](skills/pix-and-boleto-payments/SKILL.md) | Cobra no Brasil com Pix e boleto: cobranças, QR Code, webhooks, devoluções e conciliação com o extrato. |
| [`shopping-cart-and-price-quotes`](skills/shopping-cart-and-price-quotes/SKILL.md) | Implementa carrinho de visitante, mesclagem após login e cotação de preço antes do checkout. |
| [`inventory-and-stock-reservations`](skills/inventory-and-stock-reservations/SKILL.md) | Gerencia estoque, reservas, expiração e transferências por produto e local. |
| [`product-catalog-and-variants`](skills/product-catalog-and-variants/SKILL.md) | Modela produtos, SKUs, variantes e kits e controla publicação por canal. |
| [`order-fulfillment-and-shipment-tracking`](skills/order-fulfillment-and-shipment-tracking/SKILL.md) | Implementa expedição, etiquetas, rastreamento e entregas parciais por pacote. |
| [`order-returns-and-exchanges`](skills/order-returns-and-exchanges/SKILL.md) | Implementa devoluções e trocas por item, inspeção e estorno vinculado. |
| [`payment-disputes-and-chargebacks`](skills/payment-disputes-and-chargebacks/SKILL.md) | Trata disputas e chargebacks, acompanha prazos e concilia lançamentos com o provedor. |
| [`subscription-entitlements-and-quotas`](skills/subscription-entitlements-and-quotas/SKILL.md) | Define e aplica permissões, limites de assentos e cotas de consumo por plano. |
| [`windows-wsl-setup`](skills/windows-wsl-setup/SKILL.md) | Instala e diagnostica WSL e configura Git, Docker e VS Code. |

### Entrega e CI/CD

| Skill | Quando usar |
| --- | --- |
| [`mobile-release-and-distribution`](skills/mobile-release-and-distribution/SKILL.md) | Automatiza builds móveis assinados e valida a entrega pelo TestFlight e pelas faixas de teste do Google Play. |
| [`desktop-release-and-distribution`](skills/desktop-release-and-distribution/SKILL.md) | Empacota, assina e distribui apps desktop nativos, com verificação de instalação, atualização e recuperação. |
| [`delivery-verification`](skills/delivery-verification/SKILL.md) | Confere requisitos de código, PRs, deploys e artefatos publicados com evidências por entrega. |
| [`ci-failure-diagnosis-and-remediation`](skills/ci-failure-diagnosis-and-remediation/SKILL.md) | Diagnostica, corrige e valida falhas em GitHub Actions, GitLab CI e Azure Pipelines. |
| [`development-branch-integration`](skills/development-branch-integration/SKILL.md) | Integra branches por PR ou localmente, valida o resultado e orienta a limpeza segura. |
| [`monorepo-build-and-ci`](skills/monorepo-build-and-ci/SKILL.md) | Organiza monorepos JavaScript/TypeScript e híbridos e otimiza builds e testes no CI. |
| [`release-readiness-review`](skills/release-readiness-review/SKILL.md) | Emite um parecer de release e integra o bloqueio de deploy ao CI. |
| [`release-versioning-and-publishing`](skills/release-versioning-and-publishing/SKILL.md) | Automatiza versões, changelogs e publicação de aplicações, bibliotecas e SDKs. |
| [`dependency-update-automation`](skills/dependency-update-automation/SKILL.md) | Automatiza atualizações de dependências e orienta migrações de versões principais com validação no CI. |
| [`hostinger-auto-deploy`](skills/hostinger-auto-deploy/SKILL.md) | Configura deploy automático independente para hPanel ou VPS. |
| [`vercel-auto-deploy`](skills/vercel-auto-deploy/SKILL.md) | Configura previews e deploy de produção pela integração Git ou pelo CI. |
| [`preview-environments`](skills/preview-environments/SKILL.md) | Cria ambientes temporários por PR com Docker Compose no CI e previews remotos. |
| [`progressive-delivery`](skills/progressive-delivery/SKILL.md) | Planeja e executa implantações canário ou blue-green com critérios de avanço e reversão. |
| [`feature-flag-management`](skills/feature-flag-management/SKILL.md) | Implementa e testa feature flags e conduz liberações autorizadas por público. |

### Operação e desempenho

| Skill | Quando usar |
| --- | --- |
| [`microservices-observability`](skills/microservices-observability/SKILL.md) | Instrumenta métricas, logs e traces e configura painéis e alertas. |
| [`telemetry-schema-and-compatibility`](skills/telemetry-schema-and-compatibility/SKILL.md) | Versiona contratos de telemetria e valida compatibilidade de consultas, alertas e SLOs. |
| [`prometheus-and-grafana-operations`](skills/prometheus-and-grafana-operations/SKILL.md) | Configura coleta Prometheus, regras PromQL e painéis Grafana versionados. |
| [`loki-and-tempo-operations`](skills/loki-and-tempo-operations/SKILL.md) | Opera ingestão, retenção, consultas e correlação de logs e traces com Loki e Tempo. |
| [`telemetry-governance-and-cost-control`](skills/telemetry-governance-and-cost-control/SKILL.md) | Atribui custos de telemetria e valida limites de ingestão, cardinalidade e retenção. |
| [`datadog-agent-apm-and-monitors`](skills/datadog-agent-apm-and-monitors/SKILL.md) | Configura Datadog Agent, APM, correlação e monitores. |
| [`opentelemetry-collector-configuration`](skills/opentelemetry-collector-configuration/SKILL.md) | Configura e valida pipelines, filas e exportação do OpenTelemetry Collector. |
| [`uptime-and-endpoint-monitoring`](skills/uptime-and-endpoint-monitoring/SKILL.md) | Configura checagens externas HTTP, TCP e TLS e confirma incidentes por região. |
| [`network-observability-and-diagnostics`](skills/network-observability-and-diagnostics/SKILL.md) | Diagnostica DNS, TCP, TLS e resposta da aplicação a partir da rede das cargas. |
| [`slo-and-error-budget`](skills/slo-and-error-budget/SKILL.md) | Define metas de confiabilidade, mede o orçamento de falhas e integra alertas e revisão de release. |
| [`incident-monitoring-setup`](skills/incident-monitoring-setup/SKILL.md) | Versiona regras de alerta e testa disparo, entrega e resolução. |
| [`status-page-and-incident-communications`](skills/status-page-and-incident-communications/SKILL.md) | Opera páginas de status, assinaturas e atualizações autorizadas de incidentes e manutenção. |
| [`on-call-and-operational-readiness`](skills/on-call-and-operational-readiness/SKILL.md) | Estrutura plantão, escalonamento, qualidade dos alertas e revisões de prontidão operacional antes de assumir um serviço. |
| [`business-continuity-and-disaster-recovery-planning`](skills/business-continuity-and-disaster-recovery-planning/SKILL.md) | Planeja continuidade e recuperação de desastres: impacto, RTO e RPO, governança e exercícios de recuperação coordenada de bancos, filas e serviços. |
| [`sentry-error-monitoring-and-triage`](skills/sentry-error-monitoring-and-triage/SKILL.md) | Configura captura e triagem de erros no Sentry para web, APIs e aplicativos móveis. |
| [`mobile-app-observability`](skills/mobile-app-observability/SKILL.md) | Monitora abertura, travamentos e jornadas móveis por versão e faixa de aparelho. |
| [`desktop-app-observability`](skills/desktop-app-observability/SKILL.md) | Monitora abertura, travamentos e falhas nativas de apps desktop por build, sistema e arquitetura. |
| [`incident-response`](skills/incident-response/SKILL.md) | Investiga incidentes, executa mitigações autorizadas, verifica a recuperação e conduz a revisão pós-incidente com runbooks. |
| [`browser-monitoring`](skills/browser-monitoring/SKILL.md) | Monitora jornadas de sites e diagnostica consumo de recursos do navegador local. |
| [`real-user-monitoring`](skills/real-user-monitoring/SKILL.md) | Instrumenta RUM e mede regressões por jornada, dispositivo e versão com privacidade. |
| [`docker-compose-performance`](skills/docker-compose-performance/SKILL.md) | Mede, melhora e monitora o desempenho de Docker e Docker Compose, incluindo build multi-stage, cache do BuildKit e tamanho da imagem por plataforma. |
| [`windows-resource-management`](skills/windows-resource-management/SKILL.md) | Mede gargalos no Windows e aplica ajustes reversíveis. |
| [`cross-platform-performance`](skills/cross-platform-performance/SKILL.md) | Diagnostica desempenho em diferentes sistemas e avalia upgrades de hardware. |
| [`home-and-office-network-optimization`](skills/home-and-office-network-optimization/SKILL.md) | Diagnostica e melhora a internet doméstica ou de escritório: Wi-Fi, roteador, latência, DNS e QoS. |
| [`application-profiling`](skills/application-profiling/SKILL.md) | Diagnostica gargalos de CPU, memória, bloqueios e I/O de aplicações no servidor com profilers e flame graphs. |
| [`infrastructure-as-code`](skills/infrastructure-as-code/SKILL.md) | Provisiona ou importa infraestrutura com Terraform ou OpenTofu e revisa o plano antes de aplicar. |
| [`cloud-cost-optimization`](skills/cloud-cost-optimization/SKILL.md) | Audita custos de infraestrutura, estima economia e valida ajustes autorizados. |
| [`sustainable-software-and-carbon-aware-computing`](skills/sustainable-software-and-carbon-aware-computing/SKILL.md) | Mede e reduz energia e emissões de software e infraestrutura: desperdício, eficiência, região e horário, relato honesto. |
| [`autoscaling-and-capacity-management`](skills/autoscaling-and-capacity-management/SKILL.md) | Dimensiona serviços e implementa e testa políticas de escalonamento automático. |
| [`kubernetes-operations`](skills/kubernetes-operations/SKILL.md) | Revisa e opera cargas no Kubernetes: manifestos, probes, recursos, rollouts, disponibilidade e diagnóstico de falhas. |
| [`host-and-runtime-patch-management`](skills/host-and-runtime-patch-management/SKILL.md) | Planeja e executa a atualização de sistemas operacionais, runtimes e imagens base, com inventário, fim de suporte, janelas e reversão. |

### IA e agentes

| Skill | Quando usar |
| --- | --- |
| [`multi-agent-engine`](skills/multi-agent-engine/SKILL.md) | Implementa coordenação de tarefas e colaboração entre agentes com decisões humanas. |
| [`machine-learning-development`](skills/machine-learning-development/SKILL.md) | Treina, avalia, implanta e monitora modelos de machine learning. |
| [`llm-fine-tuning-and-evaluation`](skills/llm-fine-tuning-and-evaluation/SKILL.md) | Adapta LLMs com fine-tuning (LoRA e QLoRA): dados, treino e avaliação antes e depois com regressão. |
| [`ml-model-lifecycle-and-registry`](skills/ml-model-lifecycle-and-registry/SKILL.md) | Gerencia o ciclo de vida dos modelos em produção: registro, promoção, retreino, monitoramento, reversão e aposentadoria. |
| [`recommendation-and-ranking-systems`](skills/recommendation-and-ranking-systems/SKILL.md) | Projeta e avalia recomendação e ranqueamento personalizado: candidatos, partida a frio, diversidade e experimentos. |
| [`text-classification-and-nlp-pipelines`](skills/text-classification-and-nlp-pipelines/SKILL.md) | Constrói e avalia classificação de texto e pipelines de PLN, comparando modelos clássicos, embeddings e LLMs. |
| [`forecasting-and-anomaly-detection`](skills/forecasting-and-anomaly-detection/SKILL.md) | Constrói previsões e detecção de anomalias em séries temporais com linhas de base, backtesting e limiares. |
| [`annotation-and-label-quality`](skills/annotation-and-label-quality/SKILL.md) | Cria e audita conjuntos rotulados com guias de anotação, concordância entre anotadores, amostragem de qualidade e correção de ruído. |
| [`computer-vision-pipelines`](skills/computer-vision-pipelines/SKILL.md) | Constrói pipelines de visão computacional: dados, rotulagem, avaliação por condição, implantação e privacidade. |
| [`ai-system-improvement`](skills/ai-system-improvement/SKILL.md) | Diagnostica e melhora sistemas com LLMs, RAG, agentes ou ML tradicional. |
| [`ai-context-engineering`](skills/ai-context-engineering/SKILL.md) | Seleciona arquivos, contratos e testes para o contexto de agentes de programação e valida o orçamento de tokens. |
| [`skill-behavioral-testing`](skills/skill-behavioral-testing/SKILL.md) | Testa o comportamento de skills, efeitos permitidos e entregas entre idiomas. |
| [`agent-evaluation-and-regression`](skills/agent-evaluation-and-regression/SKILL.md) | Avalia agentes de programação, atendimento e automação com cenários reproduzíveis e testes de regressão. |
| [`rag-and-grounded-answers`](skills/rag-and-grounded-answers/SKILL.md) | Implementa busca em Git, Notion e Google Drive com respostas citadas e controle de acesso. |
| [`rag-retrieval-and-grounding-evaluation`](skills/rag-retrieval-and-grounding-evaluation/SKILL.md) | Avalia recuperação de evidências, fundamentação, citações e abstenção em RAG. |
| [`llm-observability-and-cost-control`](skills/llm-observability-and-cost-control/SKILL.md) | Instrumenta chamadas a modelos, agentes e pipelines RAG com métricas, rastreamento e controle de custos. |
| [`local-llm-inference`](skills/local-llm-inference/SKILL.md) | Dimensiona e valida inferência local com Ollama, llama.cpp ou vLLM, incluindo memória, latência e qualidade. |
| [`llm-routing-and-fallback`](skills/llm-routing-and-fallback/SKILL.md) | Configura seleção de modelos e fallback entre provedores com testes de compatibilidade e falhas. |
| [`prompt-versioning-and-release`](skills/prompt-versioning-and-release/SKILL.md) | Versiona, avalia, publica e reverte prompts de aplicações, agentes e pipelines RAG. |
| [`ai-progressive-delivery`](skills/ai-progressive-delivery/SKILL.md) | Implanta mudanças de IA em etapas, compara versões e testa a reversão. |
| [`ai-incident-response`](skills/ai-incident-response/SKILL.md) | Diagnostica, contém e valida a recuperação de incidentes em aplicações de IA. |
| [`ai-agent-action-approval`](skills/ai-agent-action-approval/SKILL.md) | Configura aprovação na conversa ou por fila e valida autorização e retomada de ações sensíveis. |
| [`ai-agent-memory-governance`](skills/ai-agent-memory-governance/SKILL.md) | Gerencia contexto e retomada de sessões, com governança da memória persistente. |
| [`ai-provider-migration`](skills/ai-provider-migration/SKILL.md) | Migra integrações de IA entre provedores com testes de contrato, reindexação e reversão. |
| [`llm-structured-outputs-and-tool-contracts`](skills/llm-structured-outputs-and-tool-contracts/SKILL.md) | Define e valida respostas JSON e contratos de entrada e saída de ferramentas de IA. |
| [`mcp-client-and-tool-discovery`](skills/mcp-client-and-tool-discovery/SKILL.md) | Integra clientes MCP com negociação, descoberta paginada, autorização local, validação e encerramento de sessões. |
| [`conversational-assistant-design`](skills/conversational-assistant-design/SKILL.md) | Desenha assistentes conversacionais: fluxos de diálogo, memória, limites de canal e repasse a atendente humano. |
| [`realtime-voice-agents`](skills/realtime-voice-agents/SKILL.md) | Constrói voz em tempo real: fala para texto, texto para fala e agentes de voz com interrupção e orçamento de latência. |
| [`llm-output-safety-guardrails`](skills/llm-output-safety-guardrails/SKILL.md) | Projeta e valida filtros de entrada e saída de aplicações com LLM para dados pessoais, conteúdo proibido, recusas e políticas por tenant. |
| [`ai-governance-and-risk-management`](skills/ai-governance-and-risk-management/SKILL.md) | Classifica o risco de sistemas de IA, documenta modelos e dados, define supervisão humana e controle de mudanças. |
| [`durable-ai-workflows`](skills/durable-ai-workflows/SKILL.md) | Persiste e retoma pipelines de IA em lote e tarefas longas de agentes, com controle de falhas e duplicidade. |
| [`llm-caching-and-invalidation`](skills/llm-caching-and-invalidation/SKILL.md) | Configura cache de prefixos e respostas de IA com invalidação, isolamento e medição de custo e latência. |

### Educação e treinamento

| Skill | Quando usar |
| --- | --- |
| [`course-and-learning-path-design`](skills/course-and-learning-path-design/SKILL.md) | Cria cursos e reorganiza materiais em trilhas com objetivos, exercícios e critérios de avaliação. |
| [`workshop-and-live-training-facilitation`](skills/workshop-and-live-training-facilitation/SKILL.md) | Projeta e conduz workshops e treinamentos ao vivo: roteiro com tempos, atividades, gestão do grupo e avaliação. |
| [`lms-course-publishing`](skills/lms-course-publishing/SKILL.md) | Publica e valida cursos em LMS, com checagem de importação, avaliações e conclusão. |
| [`course-content-localization`](skills/course-content-localization/SKILL.md) | Adapta cursos e materiais de treinamento a outros idiomas e regiões, com glossário, avaliações, sincronização e validação no LMS. |
| [`learning-analytics-and-course-improvement`](skills/learning-analytics-and-course-improvement/SKILL.md) | Diagnostica dificuldades de aprendizagem e valida melhorias com dados agregados do LMS. |
| [`accessible-course-audit-and-remediation`](skills/accessible-course-audit-and-remediation/SKILL.md) | Audita a acessibilidade de cursos, corrige barreiras e valida jornadas de aluno no LMS. |
| [`learning-assessment-design`](skills/learning-assessment-design/SKILL.md) | Cria e valida avaliações, gabaritos e rubricas alinhados aos objetivos de aprendizagem. |
| [`course-gamification-design`](skills/course-gamification-design/SKILL.md) | Projeta gamificação em cursos a serviço dos objetivos de aprendizagem, com equidade e privacidade. |
| [`assessment-integrity-and-academic-honesty`](skills/assessment-integrity-and-academic-honesty/SKILL.md) | Protege a validade das avaliações com bancos de questões, regras de tentativas, verificação de plágio e revisão justa de suspeitas de fraude. |
| [`learning-feedback-and-remediation`](skills/learning-feedback-and-remediation/SKILL.md) | Transforma evidências de avaliações em feedback, prática direcionada e reavaliação. |
| [`ai-course-tutor-design`](skills/ai-course-tutor-design/SKILL.md) | Cria e valida tutores de IA com fontes do curso e regras de ajuda em avaliações. |
| [`learning-credential-issuance`](skills/learning-credential-issuance/SKILL.md) | Emite e valida certificados de curso, incluindo verificação, reemissão e revogação. |
| [`hands-on-learning-lab-design`](skills/hands-on-learning-lab-design/SKILL.md) | Cria e valida laboratórios reproduzíveis com dados de exemplo e reinicialização isolada. |
| [`hands-on-lab-autograding`](skills/hands-on-lab-autograding/SKILL.md) | Automatiza a correção de código, SQL e notebooks com feedback por critério. |

### Produção de conteúdo e mídia

Para reutilizar uma identidade visual, peça à skill [brand-identity-and-content-design](skills/brand-identity-and-content-design/SKILL.pt-BR.md) um `brand-profile.json` na raiz do projeto ou indique o arquivo no briefing. As skills integradas leem o perfil ao preparar as peças. Veja o [exemplo fictício](skills/brand-identity-and-content-design/references/brand-profile.example.json) e o [esquema](skills/brand-identity-and-content-design/references/brand-profile.schema.json). Substitua os caminhos ilustrativos pelos arquivos da marca.

Para definir o estilo de escrita, use [brand-voice-and-editorial-style](skills/brand-voice-and-editorial-style/SKILL.pt-BR.md). O campo `voice` mantém o resumo do tom. O bloco opcional `editorial` detalha vocabulário, formalidade, humor, emoção e exemplos por público e canal. Perfis antigos continuam válidos. Atualize as instalações que usam o esquema anterior antes de incluir o novo bloco.

| Skill | Quando usar |
| --- | --- |
| [`audio-transcription-and-validation`](skills/audio-transcription-and-validation/SKILL.md) | Gera transcrições pesquisáveis e legendas SRT ou WebVTT, com revisão textual e de sincronismo. |
| [`sign-language-video-production`](skills/sign-language-video-production/SKILL.md) | Produz e revisa vídeos em Libras e outras línguas de sinais com janela fixa ou selecionável, interpretação ao vivo e validação linguística. |
| [`live-captioning-and-cart-production`](skills/live-captioning-and-cart-production/SKILL.md) | Opera legendagem acessível ao vivo e CART com identificação de falantes, correção em tempo real e monitoramento de atraso. |
| [`live-audio-description-production`](skills/live-audio-description-production/SKILL.md) | Planeja e opera audiodescrição ao vivo com deixas de cena, canais de escuta, controle de atraso e contingência humana. |
| [`accessible-media-production`](skills/accessible-media-production/SKILL.md) | Produz e valida legendas descritivas e audiodescrição para mídia acessível. |
| [`data-sonification-and-auditory-graphs`](skills/data-sonification-and-auditory-graphs/SKILL.md) | Converte séries de dados em áudio e gráficos sonoros interativos e verifica a fidelidade dos sons aos valores originais. |
| [`sound-design-and-original-scoring`](skills/sound-design-and-original-scoring/SKILL.md) | Compõe trilhas originais e cria vinhetas, ambientes, Foley e efeitos sincronizados em faixas separadas. |
| [`audio-cleanup-and-mixing`](skills/audio-cleanup-and-mixing/SKILL.md) | Restaura voz gravada e finaliza a mixagem de diálogo, música e efeitos para vídeo. |
| [`documentary-production`](skills/documentary-production/SKILL.md) | Produz documentários com cronologia, entrevistas, acervos e reconstituições identificadas, vinculando cada trecho às fontes. |
| [`interview-research-and-production`](skills/interview-research-and-production/SKILL.md) | Pesquisa convidados e prepara entrevistas para podcasts, vídeos e lives com roteiro cronometrado, perguntas de aprofundamento e briefing separado. |
| [`radio-and-web-radio-production`](skills/radio-and-web-radio-production/SKILL.md) | Produz programas de rádio, automatiza grades de 24 horas e monitora audiência, silêncio e recuperação da transmissão. |
| [`podcast-production-and-distribution`](skills/podcast-production-and-distribution/SKILL.md) | Planeja, produz e distribui episódios de podcast, com show notes, capítulos, feed RSS válido e verificações de publicação. |
| [`live-translation-and-simultaneous-interpretation`](skills/live-translation-and-simultaneous-interpretation/SKILL.md) | Organiza interpretação simultânea, canais de áudio por idioma, legendas traduzidas ao vivo e transição entre IA e intérpretes. |
| [`video-localization-and-dubbing`](skills/video-localization-and-dubbing/SKILL.md) | Localiza vídeos com legendas traduzidas, dublagem autorizada e validação por idioma. |
| [`authorized-voice-cloning`](skills/authorized-voice-cloning/SKILL.md) | Cria clones de voz autorizados e gera áudio com clones existentes. |
| [`immersive-video-and-vr-production`](skills/immersive-video-and-vr-production/SKILL.md) | Produz vídeos imersivos de 180° e 360° com áudio espacial e verifica a reprodução em YouTube 360°, Meta Quest e WebXR. |
| [`audiovisual-production-planning-and-budgeting`](skills/audiovisual-production-planning-and-budgeting/SKILL.md) | Transforma roteiros em orçamentos, cronogramas e ordens do dia e recalcula custos por cena após revisões. |
| [`video-conforming-and-online-finishing`](skills/video-conforming-and-online-finishing/SKILL.md) | Reconecta o corte aprovado aos originais de câmera e confere a montagem quadro a quadro antes da correção de cor e masterização. |
| [`music-and-effects-international-mixing`](skills/music-and-effects-international-mixing/SKILL.md) | Prepara trilhas internacionais de música e efeitos (M&E) para dublagem, recupera sons de cena e verifica resíduos de fala. |
| [`automated-dialogue-replacement`](skills/automated-dialogue-replacement/SKILL.md) | Prepara sessões de ADR e substitui falas comprometidas no idioma original, preservando sincronismo labial e acústica da cena. |
| [`production-sound-and-location-recording`](skills/production-sound-and-location-recording/SKILL.md) | Planeja a captação de som direto, orienta a gravação multicanal e identifica falas que precisam ser repetidas na locação. |
| [`on-set-media-management-and-dailies`](skills/on-set-media-management-and-dailies/SKILL.md) | Transfere e verifica cartões de câmera e som, sincroniza tomadas e prepara proxies e diárias para revisão. |
| [`script-supervision-and-continuity`](skills/script-supervision-and-continuity/SKILL.md) | Registra claquetes e tomadas, acompanha a continuidade entre diárias e identifica falas e ações sem cobertura para a montagem. |
| [`video-shooting-and-cinematography`](skills/video-shooting-and-cinematography/SKILL.md) | Planeja filmagens, desenha o cenário, orienta câmera, luz e microfones e avalia gravações de teste. |
| [`photogrammetry-and-3d-reconstruction`](skills/photogrammetry-and-3d-reconstruction/SKILL.md) | Reconstrói modelos 3D a partir de fotos ou vídeos, valida escala e otimiza malhas e texturas. |
| [`visual-effects-and-compositing`](skills/visual-effects-and-compositing/SKILL.md) | Integra efeitos visuais e objetos 3D a filmagens com chroma key, rotoscopia e rastreamento de câmera. |
| [`professional-video-editing`](skills/professional-video-editing/SKILL.md) | Edita vídeos, sincroniza gravações multicâmera, alterna planos por falante, trata áudio e cor e exporta versões para redes sociais. |
| [`video-restoration-and-upscaling`](skills/video-restoration-and-upscaling/SKILL.md) | Restaura vídeos degradados, desentrelaça VHS e compara ampliação e interpolação com IA por trecho. |
| [`adaptive-video-streaming-and-vod`](skills/adaptive-video-streaming-and-vod/SKILL.md) | Prepara vídeo sob demanda em HLS e MPEG-DASH, configura distribuição por CDN e valida a troca automática de qualidade em diferentes redes. |
| [`imf-mastering-and-streaming-delivery`](skills/imf-mastering-and-streaming-delivery/SKILL.md) | Masteriza e valida pacotes IMF completos ou suplementares para streaming, com controle de versões por episódio, idioma e território. |
| [`digital-cinema-mastering-and-dcp`](skills/digital-cinema-mastering-and-dcp/SKILL.md) | Masteriza e valida pacotes DCP para cinemas e festivais, com imagem XYZ, áudio multicanal, legendas e relatório técnico. |
| [`color-vision-accessibility-remediation`](skills/color-vision-accessibility-remediation/SKILL.md) | Simula daltonismo, corrige informações que dependem de cores e verifica contraste e pistas visuais alternativas. |
| [`photosensitive-content-safety-audit`](skills/photosensitive-content-safety-audit/SKILL.md) | Avalia riscos de fotossensibilidade, identifica flashes por intervalo, corrige efeitos estroboscópicos e revalida cada saída. |
| [`video-quality-control-and-export`](skills/video-quality-control-and-export/SKILL.md) | Audita nitidez, movimento e sincronismo e valida exportações verticais e horizontais. |
| [`fulldome-and-planetarium-production`](skills/fulldome-and-planetarium-production/SKILL.md) | Produz filmes hemisféricos para planetários e cúpulas, com simulações astronômicas, áudio espacial e validação do Dome Master. |
| [`projection-mapping-and-immersive-visuals`](skills/projection-mapping-and-immersive-visuals/SKILL.md) | Planeja projeções imersivas, adapta animações a superfícies físicas e calibra a geometria e a sobreposição de projetores. |
| [`multicamera-concert-and-show-production`](skills/multicamera-concert-and-show-production/SKILL.md) | Dirige shows multicâmera com cortes por deixas musicais e coreográficas, mixagem multicanal e sincronização de luz e painéis de LED. |
| [`sports-broadcast-and-commentary-production`](skills/sports-broadcast-and-commentary-production/SKILL.md) | Sincroniza narração esportiva, placar, cronômetro, estatísticas e replays com os lances da transmissão. |
| [`live-streaming-production`](skills/live-streaming-production/SKILL.md) | Planeja, executa e revisa transmissões ao vivo, com codificação, redundância, moderação, acessibilidade e pós-transmissão. |
| [`video-color-correction-and-grading`](skills/video-color-correction-and-grading/SKILL.md) | Corrige diferenças de cor entre planos e valida o estilo visual na exportação de vídeos. |
| [`long-video-to-short-clips`](skills/long-video-to-short-clips/SKILL.md) | Seleciona trechos com marcações de tempo e edita e exporta cortes curtos de vídeos longos. |
| [`video-thumbnails-and-titles`](skills/video-thumbnails-and-titles/SKILL.md) | Cria e valida títulos, miniaturas e capas para YouTube, Shorts, Reels e TikTok. |
| [`short-form-video-scriptwriting`](skills/short-form-video-scriptwriting/SKILL.md) | Cria roteiros de vídeos curtos com apresentador, falas cronometradas, teleprompter, lista de tomadas e ganchos para testes A/B. |
| [`cross-platform-content-repurposing`](skills/cross-platform-content-repurposing/SKILL.md) | Transforma uma fonte em peças de formatos distintos por canal, com referências aos trechos originais e calendário de distribuição. |
| [`social-audience-intelligence`](skills/social-audience-intelligence/SKILL.md) | Analisa comentários, dúvidas e tendências para priorizar pautas e séries por canal com evidências da audiência. |
| [`sponsored-content-production`](skills/sponsored-content-production/SKILL.md) | Produz anúncios e roteiros UGC com verificação de alegações, identificação de publicidade e aprovação por versão. |
| [`social-video-editorial-planning`](skills/social-video-editorial-planning/SKILL.md) | Planeja pautas, calendários e campanhas de vídeo para um canal ou várias redes. |
| [`narrated-animated-video`](skills/narrated-animated-video/SKILL.md) | Produz vídeos animados originais com movimento em cena e narração autorizada. |
| [`animated-video-script-and-storyboard`](skills/animated-video-script-and-storyboard/SKILL.md) | Cria roteiros, storyboards e animatics para vídeos animados curtos e explicativos mais longos. |
| [`script-fact-checking-and-source-verification`](skills/script-fact-checking-and-source-verification/SKILL.md) | Verifica fontes e corrige afirmações em roteiros e vídeos já produzidos. |
| [`interactive-branching-storytelling`](skills/interactive-branching-storytelling/SKILL.md) | Cria histórias ramificadas para navegador, preserva escolhas e valida caminhos, retomada e finais alternativos. |
| [`audio-drama-and-fiction-production`](skills/audio-drama-and-fiction-production/SKILL.md) | Cria audiodramas e séries de ficção sonora com direção de elenco, ambientes espaciais e continuidade entre episódios. |
| [`accessible-wayfinding-and-signage`](skills/accessible-wayfinding-and-signage/SKILL.md) | Planeja sinalização acessível, placas direcionais e táteis e mapas de localização com verificação dos percursos de ida e volta. |
| [`interactive-audio-guide-production`](skills/interactive-audio-guide-production/SKILL.md) | Cria audioguias multilíngues com narração por parada, percursos acessíveis, QR Codes, geolocalização e reprodução offline. |
| [`audiobook-production-and-mastering`](skills/audiobook-production-and-mastering/SKILL.md) | Produz audiolivros, confere a narração com o manuscrito e prepara capítulos em M4B, MP3 e WAV. |
| [`comics-and-webtoon-production`](skills/comics-and-webtoon-production/SKILL.md) | Cria quadrinhos, mangás e webtoons com quadros, balões, leitura vertical e exportação em CBZ, PDF e EPUB. |
| [`event-scripting-and-stage-management`](skills/event-scripting-and-stage-management/SKILL.md) | Planeja o cerimonial, redige falas para o mestre de cerimônias e coordena entradas de palco, áudio, luz e vídeo por minuto. |
| [`speechwriting-and-public-speaking`](skills/speechwriting-and-public-speaking/SKILL.md) | Redige discursos e palestras, prepara ensaios cronometrados e avalia ritmo, clareza e vícios de linguagem em gravações. |
| [`accessible-emergency-alert-production`](skills/accessible-emergency-alert-production/SKILL.md) | Prepara alertas de emergência acessíveis e multilíngues em CAP e testa atualizações e cancelamentos em canais simulados. |
| [`crisis-communication-and-reputation-management`](skills/crisis-communication-and-reputation-management/SKILL.md) | Coordena comunicados de crise por público, verifica rumores e acompanha correções e compromissos de recuperação da confiança. |
| [`press-relations-and-media-kit-production`](skills/press-relations-and-media-kit-production/SKILL.md) | Planeja relações com a imprensa, prepara releases, kits de mídia e porta-vozes e acompanha a cobertura jornalística. |
| [`data-journalism-and-investigative-reporting`](skills/data-journalism-and-investigative-reporting/SKILL.md) | Apura reportagens de interesse público com bases abertas, cálculos reproduzíveis e evidências rastreáveis para cada número publicado. |
| [`magazine-and-newspaper-production`](skills/magazine-and-newspaper-production/SKILL.md) | Planeja e produz edições de revistas e jornais com espelho editorial, diagramação, publicidade identificada e controle de erratas. |
| [`textbook-and-educational-workbook-production`](skills/textbook-and-educational-workbook-production/SKILL.md) | Cria livros didáticos e apostilas com matriz curricular, edição do aluno e manual do professor com gabaritos comentados. |
| [`childrens-activity-and-coloring-books`](skills/childrens-activity-and-coloring-books/SKILL.md) | Cria livros infantis de atividades e desenhos para colorir com dificuldade progressiva e gabaritos verificados. |
| [`illustrated-childrens-book-production`](skills/illustrated-childrens-book-production/SKILL.md) | Cria livros infantis ilustrados por faixa etária, coordenando texto, imagens, viradas de página e leitura acessível. |
| [`daisy-and-synchronized-epub-production`](skills/daisy-and-synchronized-epub-production/SKILL.md) | Produz livros DAISY e EPUB 3 com narração sincronizada por SMIL, destaque de texto e navegação acessível. |
| [`office-document-accessibility-remediation`](skills/office-document-accessibility-remediation/SKILL.md) | Audita e corrige a acessibilidade de DOCX, XLSX e PPTX preservando conteúdo editável, fórmulas e recursos interativos. |
| [`pdf-accessibility-audit-and-remediation`](skills/pdf-accessibility-audit-and-remediation/SKILL.md) | Audita e corrige PDFs existentes conforme o perfil PDF/UA e critérios aplicáveis das WCAG, com OCR, estrutura semântica, tabelas e formulários. |
| [`ebook-layout-and-publishing`](skills/ebook-layout-and-publishing/SKILL.md) | Diagrama capa e miolo, gera PDF e EPUB 3 e valida edições para Kindle, Google Play Livros e Apple Books. |
| [`accessible-math-and-scientific-notation`](skills/accessible-math-and-scientific-notation/SKILL.md) | Recupera e converte fórmulas entre LaTeX, MathML e OMML e verifica fidelidade matemática e navegação com leitores de tela. |
| [`accessible-sheet-music-and-braille-notation`](skills/accessible-sheet-music-and-braille-notation/SKILL.md) | Adapta partituras para baixa visão e musicografia braille, recupera notação por OMR e gera áudio de estudo por instrumento. |
| [`braille-and-tactile-graphics-production`](skills/braille-and-tactile-graphics-production/SKILL.md) | Transcreve documentos em braille, prepara BRF e PEF para impressão em relevo e cria mapas e gráficos táteis em SVG. |
| [`augmentative-and-alternative-communication`](skills/augmentative-and-alternative-communication/SKILL.md) | Cria pranchas de Comunicação Aumentativa e Alternativa (CAA) e agendas visuais com pictogramas, saída de voz e acesso adaptado. |
| [`plain-language-and-easy-read-production`](skills/plain-language-and-easy-read-production/SKILL.md) | Adapta documentos para linguagem simples e leitura fácil, preserva regras e exceções e testa a compreensão com leitores. |
| [`translation-quality-and-terminology-audit`](skills/translation-quality-and-terminology-audit/SKILL.md) | Audita traduções com MQM, corrige inconsistências entre documentos e mantém glossários TBX e memórias TMX. |
| [`systematic-review-and-meta-analysis`](skills/systematic-review-and-meta-analysis/SKILL.md) | Planeja revisões sistemáticas, registra a seleção de estudos conforme PRISMA e realiza meta-análise quando apropriada. |
| [`scientific-video-abstract-production`](skills/scientific-video-abstract-production/SKILL.md) | Produz resumos científicos em vídeo com gráficos animados, narração, legendas e evidências por cena para periódicos e redes sociais. |
| [`scientific-graphical-abstract-design`](skills/scientific-graphical-abstract-design/SKILL.md) | Cria e valida resumos gráficos científicos em uma única imagem para periódicos e redes sociais. |
| [`scientific-poster-and-conference-design`](skills/scientific-poster-and-conference-design/SKILL.md) | Cria e valida pôsteres científicos impressos e e-pôsteres interativos conforme as normas do congresso e os dados da pesquisa. |
| [`scientific-peer-review-and-rebuttal`](skills/scientific-peer-review-and-rebuttal/SKILL.md) | Elabora pareceres científicos e respostas aos revisores e confere as alterações do manuscrito antes da ressubmissão. |
| [`qualitative-research-and-thematic-analysis`](skills/qualitative-research-and-thematic-analysis/SKILL.md) | Codifica entrevistas, grupos focais e respostas abertas e vincula temas e interpretações aos trechos originais. |
| [`scientific-survey-and-questionnaire-design`](skills/scientific-survey-and-questionnaire-design/SKILL.md) | Cria e avalia questionários científicos com pré-testes, escalas, ramificações, pontuação e análise de confiabilidade. |
| [`research-informed-consent-and-ethics`](skills/research-informed-consent-and-ethics/SKILL.md) | Prepara e revisa TCLE, TALE, materiais acessíveis e documentos para avaliação ética de pesquisas com participantes humanos. |
| [`research-preregistration-and-study-protocols`](skills/research-preregistration-and-study-protocols/SKILL.md) | Prepara protocolos e pré-registros científicos e compara as análises executadas com o plano registrado. |
| [`research-data-publishing-and-fair`](skills/research-data-publishing-and-fair/SKILL.md) | Prepara dados científicos para depósito segundo os princípios FAIR e verifica metadados DataCite, integridade, acesso e reprodutibilidade. |
| [`research-grant-proposal-and-funding`](skills/research-grant-proposal-and-funding/SKILL.md) | Prepara projetos para editais de fomento científico e verifica elegibilidade, orçamento, cronograma e critérios de avaliação. |
| [`research-grant-reporting-and-accountability`](skills/research-grant-reporting-and-accountability/SKILL.md) | Acompanha metas e despesas de projetos científicos financiados e organiza relatórios, pedidos de alteração e prestação de contas. |
| [`academic-thesis-and-dissertation`](skills/academic-thesis-and-dissertation/SKILL.md) | Planeja e formata TCCs, dissertações e teses, prepara a defesa e acompanha as correções da banca até o depósito institucional. |
| [`science-communication-and-public-engagement`](skills/science-communication-and-public-engagement/SKILL.md) | Transforma pesquisas em conteúdo de divulgação científica e verifica a comunicação de riscos, causalidade e incertezas. |
| [`scientific-article-and-jats-publishing`](skills/scientific-article-and-jats-publishing/SKILL.md) | Prepara artigos científicos em JATS XML, confere referências e DOI e monta pacotes para OJS e SciELO. |
| [`digital-scholarly-editions-and-tei`](skills/digital-scholarly-editions-and-tei/SKILL.md) | Compara manuscritos e produz edições críticas em TEI/XML com aparato de variantes e fac-símiles IIIF. |
| [`digital-collections-and-iiif-publishing`](skills/digital-collections-and-iiif-publishing/SKILL.md) | Digitaliza acervos culturais, cataloga objetos com Dublin Core e integra OCR e HTR à busca em visualizadores IIIF. |
| [`web-content-archiving-and-preservation`](skills/web-content-archiving-and-preservation/SKILL.md) | Preserva versões de publicações web em WARC e WACZ, verifica integridade e testa a reprodução offline. |
| [`cms-content-migration-and-validation`](skills/cms-content-migration-and-validation/SKILL.md) | Migra acervos entre CMS em lotes retomáveis e compara conteúdo, mídias, permissões, metadados e URLs entre origem e destino. |
| [`content-freshness-and-decay-audit`](skills/content-freshness-and-decay-audit/SKILL.md) | Audita acervos publicados, verifica informações desatualizadas e quedas de tráfego e prioriza revisões e consolidações. |
| [`content-syndication-and-feed-management`](skills/content-syndication-and-feed-management/SKILL.md) | Gera e audita feeds RSS, Atom e JSON Feed com atualização incremental, cache HTTP, notificações WebSub e monitoramento. |
| [`editorial-corrections-and-retractions`](skills/editorial-corrections-and-retractions/SKILL.md) | Coordena erratas e retratações após a publicação, rastreia republicações e verifica correções por canal. |
| [`editorial-governance-and-release-management`](skills/editorial-governance-and-release-management/SKILL.md) | Coordena aprovações por versão, embargos e publicação editorial em vários canais e fusos horários. |
| [`editorial-content-production`](skills/editorial-content-production/SKILL.md) | Produz artigos, newsletters e e-books: briefing, estrutura, edição em camadas, checagem de fatos e publicação. |
| [`video-privacy-and-redaction`](skills/video-privacy-and-redaction/SKILL.md) | Identifica e protege dados sensíveis na imagem, no áudio, nas legendas e nos metadados de vídeos. |
| [`software-tutorial-video-production`](skills/software-tutorial-video-production/SKILL.md) | Produz videoaulas reproduzíveis de interfaces web e móveis, terminal, código e APIs. |
| [`video-chapters-and-navigation`](skills/video-chapters-and-navigation/SKILL.md) | Cria capítulos para YouTube e índices temporizados para cursos e documentação. |
| [`motion-graphics-and-animated-infographics`](skills/motion-graphics-and-animated-infographics/SKILL.md) | Produz e valida textos, elementos gráficos, gráficos de dados e diagramas animados. |
| [`interactive-stories-production`](skills/interactive-stories-production/SKILL.md) | Cria Stories interativos para Instagram e Facebook e sequências de Status do WhatsApp com peças verticais e guia de interações nativas. |
| [`social-carousel-production`](skills/social-carousel-production/SKILL.md) | Cria carrosséis para Instagram, LinkedIn, Facebook e TikTok com cards, legendas, textos alternativos e arquivos editáveis. |
| [`presentation-and-slide-deck-design`](skills/presentation-and-slide-deck-design/SKILL.md) | Planeja e projeta apresentações: narrativa, layout legível, notas do apresentador, acessibilidade e exportação. |
| [`template-based-video-rendering`](skills/template-based-video-rendering/SKILL.md) | Cria templates reutilizáveis e renderiza vídeos em lote a partir de CSV, JSON ou API. |
| [`audiovisual-review-and-approval`](skills/audiovisual-review-and-approval/SKILL.md) | Consolida comentários por cena, acompanha correções entre cortes e registra a aprovação explícita de cada versão pelo cliente. |
| [`audiovisual-project-archiving-and-preservation`](skills/audiovisual-project-archiving-and-preservation/SKILL.md) | Consolida projetos audiovisuais editáveis e suas dependências, verifica hashes e testa a reabertura em ambiente isolado. |
| [`media-asset-and-rights-management`](skills/media-asset-and-rights-management/SKILL.md) | Organiza e versiona ativos de mídia e verifica direitos, atribuições e restrições antes da publicação. |
| [`brand-voice-and-editorial-style`](skills/brand-voice-and-editorial-style/SKILL.md) | Define a identidade verbal da marca, adapta o tom por público e canal e entrega manual editorial em Markdown e PDF. |
| [`brand-identity-and-content-design`](skills/brand-identity-and-content-design/SKILL.md) | Cr