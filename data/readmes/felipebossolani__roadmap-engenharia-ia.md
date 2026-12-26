<img src="site/public/favicon.svg" width="64" height="64" alt="">

# Roadmap de Engenharia de IA

![Roadmap de Engenharia de IA](roadmap-engenharia-ia.png)

Um caminho para aprender a colocar sistemas de IA em produção.

São 11 etapas, da base de engenharia até produto e arquitetura. Cada etapa tem um arquivo próprio, com tópicos, fontes e um critério para saber se você domina o assunto.

Versão navegável: **[felipebossolani.github.io/roadmap-engenharia-ia](https://felipebossolani.github.io/roadmap-engenharia-ia/)**.

_Atualizado em dezembro de 2026._

## Como usar

- **Não é uma trilha linear.** As etapas estão numeradas por dependência, mas cada tópico aponta para as etapas onde volta a aparecer (**Conecta com**), e cada etapa aponta para a base que usa (**Base em**). Siga os links.
- **Comece pela ⭐.** Cada tópico tem uma fonte essencial. As outras são para aprofundar.
- **Feche a etapa pelo checklist.** No fim de cada arquivo, **Você domina quando** lista o que você precisa conseguir fazer, não o que precisa ter lido.
- **Pule o que já sabe.** Use as trilhas abaixo.

| Marca | Significado |
|---|---|
| ⭐ | Fonte essencial: comece por ela |
| 🇧🇷 | Tem versão em português |
| 🇺🇸 | Só em inglês |

## Trilhas por perfil

| Perfil | Pule | Foque em |
|---|---|---|
| Dev backend | 00 (Backend) | 01 → 08, na ordem |
| Dev frontend | 00 (Frontend) | 00 (Backend), 01, 02, 05, 06 |
| Cientista de dados ou de ML | 01, 03, 09 | 00, 04 → 08 |
| Tech lead ou arquiteto | o que já conhece da 00 | 06, 07, 08, 10, e a 01 para calibrar conversa |
| Produto (PM, design) | 03, 08, 09 | 00 (Frontend), 01 (visão geral), 06, 10 |

## Trilha de leitura

[Por dentro do modelo](trilhas/por-dentro-do-modelo.md): 27 fontes em ordem de estudo, de redes neurais a agentes, para entender como um LLM é construído. Cada bloco aponta para as etapas onde aquilo é usado.

## Etapas

| Etapa | O que cobre |
|---|---|
| [00. Fundamentos de engenharia](etapas/00-fundamentos-de-engenharia.md) | A base de backend e frontend que não muda com IA, mas que IA estressa |
| [01. Fundamentos de LLM](etapas/01-fundamentos-de-llm.md) | O que acontece entre o texto que entra e o token que sai |
| [02. Prompt e contexto](etapas/02-prompt-e-contexto.md) | O que você coloca na janela decide o que sai dela |
| [03. Representações](etapas/03-representacoes.md) | Como texto vira número, e como achar o vizinho mais parecido |
| [04. RAG](etapas/04-rag.md) | Buscar o trecho certo antes de pedir a resposta |
| [05. Ferramentas e agentes](etapas/05-ferramentas-e-agentes.md) | Do modelo que responde ao sistema que age |
| [06. Avaliação](etapas/06-avaliacao.md) | Sem eval, toda mudança é chute |
| [07. Segurança](etapas/07-seguranca.md) | Todo texto que entra no modelo pode ser uma instrução de quem ataca |
| [08. LLMOps e serving](etapas/08-llmops-e-serving.md) | Rodar barato, rápido e sem cair |
| [09. Adaptação](etapas/09-adaptacao.md) | Quando o prompt não basta, mexer no modelo |
| [10. Produto e arquitetura](etapas/10-produto-e-arquitetura.md) | Juntar tudo num produto que vale o que custa |

```
Roadmap de Engenharia de IA
│
├── 00. Fundamentos de engenharia
│   ├── Backend
│   │   ├── HTTP e APIs
│   │   ├── Bancos de dados
│   │   ├── Filas e processamento assíncrono
│   │   ├── Resiliência
│   │   ├── Cache
│   │   ├── Observabilidade
│   │   └── Design de sistemas
│   └── Frontend
│       ├── Streaming na interface
│       ├── UX de latência e incerteza
│       └── Feedback e controle do usuário
│
├── 01. Fundamentos de LLM
│   ├── Transformers e atenção
│   ├── Inferência e decodificação
│   ├── Tokenização
│   ├── Janela de contexto e limites
│   └── Modelos de raciocínio
│
├── 02. Prompt e contexto
│   ├── Prompt e aprendizado em contexto
│   ├── Engenharia de contexto
│   ├── Saída estruturada e schemas
│   └── Decodificação restrita
│
├── 03. Representações
│   ├── Embeddings
│   ├── Escolha de modelo de embedding
│   ├── Busca por similaridade
│   └── Bancos vetoriais
│
├── 04. RAG
│   ├── Parsing e ingestão de documentos
│   ├── Chunking
│   ├── Busca híbrida
│   ├── Reranking
│   ├── Reescrita de consulta
│   ├── Citação e grounding
│   └── GraphRAG
│
├── 05. Ferramentas e agentes
│   ├── Chamada de ferramentas
│   ├── Workflows agênticos
│   ├── Memória e estado do agente
│   ├── Protocolos (MCP e A2A)
│   └── Humano no loop
│
├── 06. Avaliação
│   ├── Estratégia de evals
│   ├── Análise de erros
│   ├── LLM como juiz
│   ├── Datasets de teste
│   ├── Métricas em produção
│   └── Tracing e depuração
│
├── 07. Segurança
│   ├── Guardrails
│   ├── Defesa contra prompt injection
│   ├── Permissões e sandbox de agentes
│   └── Privacidade e dados sensíveis
│
├── 08. LLMOps e serving
│   ├── Escolha e roteamento de modelo
│   ├── Cache, latência e custo
│   ├── Servidores de inferência
│   ├── Quantização e batching
│   ├── Modelos abertos e execução local
│   └── Ciclo de vida em produção
│
├── 09. Adaptação
│   ├── Quando adaptar o modelo
│   ├── Fine-tuning
│   ├── PEFT, LoRA e QLoRA
│   ├── Alinhamento por preferência
│   ├── Dados sintéticos
│   └── Distilação
│
└── 10. Produto e arquitetura
    ├── Arquitetura de apps de IA
    ├── IA multimodal
    ├── Economia de IA
    ├── Quando não usar IA
    └── Integração com o produto
```

---

## Projeto prático

O [Radar de vagas](https://radar-vagas.fbossolani.workers.dev) aplica o roadmap de ponta a ponta: coleta vagas de tecnologia das páginas de carreira de empresas brasileiras e, etapa por etapa, ganha extração com LLM, busca semântica, agentes e avaliação. Cada etapa vira uma tag no [repositório](https://github.com/felipebossolani/radar-vagas), e a página da etapa mostra onde cada tópico aparece no código. Já saíram as etapas [00](etapas/00-fundamentos-de-engenharia.md#no-projeto), [01](etapas/01-fundamentos-de-llm.md#no-projeto) e [02](etapas/02-prompt-e-contexto.md#no-projeto).

## Newsletter

Estou começando uma newsletter quinzenal sobre engenharia e IA na prática, vistas de dentro do mercado financeiro. Novidades deste roadmap também vão sair por lá. [Entre na lista em bossolani.com/newsletter](https://bossolani.com/newsletter/).

## Créditos

Estrutura baseada no roadmap de [Neo Kim](https://x.com/systemdesignone). A etapa 00 veio de um comentário no post original.

A imagem é gerada a partir de [`roadmap/roadmap.html`](roadmap/roadmap.html). Para regerar: `./roadmap/render.sh`. O favicon e a imagem de compartilhamento do site saem de [`site/design/`](site/design/), com `./site/design/render.sh`.

O site sai deste mesmo repositório: [`site/`](site/) lê o README, as etapas e as trilhas e publica no GitHub Pages a cada merge na `main`. Para rodar local: `npm ci --prefix site` e `npm run dev --prefix site`.

Achou uma fonte melhor ou em português? Abra um PR seguindo o [CONTRIBUTING](CONTRIBUTING.md).

Conteúdo sob licença CC BY 4.0.
