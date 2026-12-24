# Claude for Alexa

**Pergunte qualquer coisa ao Claude pela sua Alexa, usando a assinatura do Claude que você já tem. Sem chave de API, sem AWS, sem domínio e sem abrir portas.**

[![Testes](https://github.com/netobasilio/claude-for-alexa/actions/workflows/test.yml/badge.svg)](https://github.com/netobasilio/claude-for-alexa/actions/workflows/test.yml)
[![Licença: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

🇺🇸 [Read in English](README.en.md)

> **Você:** Alexa, pergunta pro Cláudio quem foi Santos Dumont
> **Echo:** Santos Dumont foi um inventor brasileiro, pioneiro da aviação…
> **Você:** e onde ele nasceu?
> **Echo:** Em Minas Gerais, em 1873.

É uma skill da Alexa particular, que roda na sua máquina e responde com o [Claude Code](https://code.claude.com). Ela mantém a conversa, pesquisa na internet quando precisa e fala português e inglês.

## Começo rápido

Você precisa de um computador Linux ou Mac (no Windows, use o WSL2), [Node.js 22+](https://nodejs.org), [Claude Code](https://code.claude.com/docs/en/setup) já logado, uma conta grátis na [Cloudflare](https://dash.cloudflare.com/sign-up) e uma conta grátis de [desenvolvedor da Amazon](https://developer.amazon.com/alexa/console/ask) **com o mesmo e-mail do seu Echo**.

```bash
git clone https://github.com/netobasilio/claude-for-alexa.git
cd claude-for-alexa
npm run setup
```

O assistente faz algumas perguntas, abre os dois logins e cuida do resto: túnel, endereço público, skill, modelo de voz e serviço em segundo plano. Se algo falhar, corrija e rode de novo; o que já foi feito é reaproveitado.

Depois é só dizer: **"Alexa, abrir cláudio"**. Para conferir cada parte: `npm run doctor`.

Prefere que uma IA instale? Abra esta pasta no Claude Code e diga *"instala isso pra mim"*; o [CLAUDE.md](CLAUDE.md) ensina como.

## Escolhendo o nome que você fala

O projeto se chama Claude for Alexa, mas **o nome que você fala para o Echo é você quem escolhe**. O assistente pergunta. Para trocar depois, edite `INVOCATION_NAME` no `.env` e rode:

```bash
npm run skill
```

| Nome | Observação |
|---|---|
| `cláudio` | Padrão. Funcionou bem em um Echo de verdade, em português. |
| `claude` | O Echo costuma ouvir **"cloud"** e responder "não sei como posso ajudar". |
| `cloud` | O truque para quem quer *falar* "Claude": registrar o que o Echo escuta. |
| `meu assistente`, `professor`, `jarvis`… | Duas palavras é o mais seguro, e é o que a Amazon recomenda. |

Dicas:
- Use letras minúsculas, sem números nem símbolos, e evite "Alexa", "Echo", "Amazon", "skill" e "app".
- **Se a Alexa não achar a skill**, abra o app Alexa → *Mais → Atividade → Histórico de voz* e veja o que ela ouviu. Registre essa palavra.
- Evite nomes de skills famosas ou de artistas: a Alexa pode abrir a outra coisa.

## O que dá para falar

| | |
|---|---|
| Começar uma conversa | "Alexa, abrir cláudio" |
| Perguntar de uma vez | "Alexa, usa o cláudio e me responda por que o céu é azul" |
| Continuar o assunto | é só falar enquanto a luz estiver acesa |
| Ouvir uma resposta demorada | "continua" (pesquisas podem levar mais do que a Alexa espera) |
| Encerrar | "parar", "obrigado" |

## Como funciona

```mermaid
flowchart LR
  E[Echo] --> A[Amazon Alexa]
  A -->|HTTPS assinado| W[Cloudflare Worker]
  W -->|túnel privado| S[Servidor Node.js<br/>seu computador ou VPS]
  S --> C[Claude Code<br/>com o seu login]
```

1. A Amazon transforma a voz em texto e manda um pedido assinado para um Worker grátis da Cloudflare.
2. O Worker repassa por um túnel privado. Sua máquina não abre nenhuma porta.
3. O servidor confere a assinatura da Amazon e se o pedido é da *sua* skill.
4. Ele roda o `claude -p` com o seu login e devolve a resposta para ser falada.

A Alexa espera cerca de 8 segundos. Respostas comuns levam de 2 a 3 segundos; pesquisas na internet levaram de 8 a 17 nas nossas medições, então a resposta demorada fica guardada até você dizer "continua".

## Onde rodar

| Opção | Custo | Boa para |
|---|---|---|
| Seu computador (serviço no Linux ou Docker) | grátis | começar; precisa ficar ligado |
| VPS com Docker | plano grátis ou alguns dólares por mês | funcionar sempre |
| Hospedagem de contêiner com HTTPS próprio | varia | quem já usa uma |
| Hospedagem comum (cPanel, PHP), Workers, Pages, Lambda | – | **não serve**: não roda bem o Claude Code |

Passo a passo de cada uma: **[docs/hosting.md](docs/hosting.md)**

## Opções

Tudo fica no `.env`, criado pelo assistente e explicado no [.env.example](.env.example).

| Configuração | Valores |
|---|---|
| `CLAUDE_MODEL` | `haiku` (padrão, gasta menos do plano), `sonnet`, `opus` |
| `CLAUDE_AUTH` | `subscription` (padrão, assinatura) ou `api-key` (paga por uso) |
| `SKILL_LOCALE` | `pt-BR`, `en-US` ([adicione o seu](CONTRIBUTING.md#adicionar-um-idioma)) |
| `INVOCATION_NAME` | o nome que você fala |
| `HOME_CITY` | para "vai chover amanhã?" funcionar sem dizer a cidade |

Depois de editar, reinicie: `systemctl --user restart claude-for-alexa` ou `docker compose up -d`.

## Tecnologias

| Parte | Para quê |
|---|---|
| Node.js 22+ | servidor e assistente, com **zero dependências npm** |
| Claude Code (`claude -p`) | respostas e pesquisa na internet |
| Alexa Skills Kit + ASK CLI | skill personalizada, criada pela linha de comando |
| Cloudflare Workers + Workers VPC + Tunnel | endereço HTTPS público grátis, sem domínio |
| Docker Compose, Caddy, systemd | rodar em segundo plano |

## Segurança e privacidade

- Só passa pedido com assinatura válida da Amazon, dos últimos 150 segundos e da sua skill.
- Pela voz só dá para conversar e pesquisar: o Claude não recebe arquivos, comandos, plugins nem servidores MCP, e roda numa pasta vazia.
- As perguntas passam por Amazon, Cloudflare e Anthropic. O servidor guarda na memória as últimas 6 trocas por 10 minutos e nunca grava perguntas ou respostas em disco ou log.
- A skill fica em modo de desenvolvimento: só os aparelhos da sua conta Amazon conseguem usar.

Mais em [SECURITY.md](SECURITY.md).

## Uso responsável da assinatura

Cada pessoa que instala entra no Claude Code oficial com a **própria** conta. As respostas contam nos limites normais do seu plano. Esses limites supõem uso comum e individual, então não publique a skill nem atenda outras pessoas com o seu login; para isso, use `CLAUDE_AUTH=api-key`. Leia os [termos da Anthropic](https://code.claude.com/docs/en/legal-and-compliance) e decida por você.

## O que já foi testado

| | Situação |
|---|---|
| Respostas, conversa, "continua" e verificação de assinatura | ✅ em um Echo de verdade, em português (no projeto que deu origem a este) |
| Servidor no Linux, testes automáticos no Node 22 e 24 | ✅ |
| Imagem Docker e os dois arquivos compose | ✅ sobem e se comunicam; falta testar com um `setup-token` real |
| `npm run setup` | ✅ do início ao fim com Amazon e Cloudflare simuladas; ⏳ falta a primeira vez com contas reais |
| Inglês em um Echo de verdade, macOS, WSL2, ARM | ⏳ conte como foi |

Algo não funcionou? Veja [docs/troubleshooting.md](docs/troubleshooting.md) ou abra uma issue.

## Licença

[MIT](LICENSE). Projeto não oficial da comunidade, sem vínculo, endosso ou patrocínio da Anthropic ou da Amazon. Claude e Claude Code são marcas da Anthropic; Alexa e Echo são marcas da Amazon.
