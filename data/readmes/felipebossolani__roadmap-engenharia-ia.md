# Roadmap de Engenharia de IA

![Roadmap de Engenharia de IA](roadmap-engenharia-ia.png)

Um caminho para aprender a colocar sistemas de IA em produção, não só a escrever prompt.

São 11 etapas, da base de backend até arquitetura de produto. Cada etapa tem os tópicos e pelo menos três fontes para estudar.

Fontes marcadas com 🇧🇷 têm versão em português.

```
Roadmap de Engenharia de IA
│
├── 00. Fundamentos de backend
│   ├── HTTP e APIs
│   ├── Bancos de dados
│   ├── Filas e processamento assíncrono
│   └── Design de sistemas
│
├── 01. Fundamentos de LLM
│   ├── Transformers e atenção
│   ├── Inferência e decodificação
│   ├── Tokenização
│   └── Janela de contexto e limites
│
├── 02. Prompt e contexto
│   ├── Prompt e aprendizado em contexto
│   ├── Engenharia de contexto
│   ├── Saída estruturada e schemas
│   └── Decodificação restrita
│
├── 03. Representações
│   ├── Embeddings
│   ├── Busca por similaridade
│   ├── Bancos vetoriais
│   └── Recuperação híbrida
│
├── 04. RAG
│   ├── Chunking
│   ├── Busca híbrida
│   ├── Reranking
│   ├── Reescrita de consulta
│   └── GraphRAG
│
├── 05. Ferramentas e agentes
│   ├── Chamada de ferramentas
│   ├── Workflows agênticos
│   ├── Memória e estado do agente
│   ├── MCP
│   ├── A2A e interoperabilidade
│   └── Humano no loop
│
├── 06. Avaliação
│   ├── Evals
│   ├── Datasets de teste
│   ├── Métricas em produção
│   └── Tracing e depuração
│
├── 07. Segurança
│   ├── Guardrails
│   ├── Segurança de IA
│   └── Defesa contra prompt injection
│
├── 08. LLMOps e serving
│   ├── Escolha e roteamento de modelo
│   ├── Cache, latência e custo
│   ├── vLLM e TGI
│   ├── Quantização e batching
│   └── Ciclo de vida em produção
│
├── 09. Adaptação
│   ├── Fine-tuning
│   ├── PEFT
│   ├── LoRA e QLoRA
│   └── Distilação
│
└── 10. Avançado
    ├── IA multimodal
    ├── Grafos de conhecimento
    ├── Arquitetura de apps de IA
    └── Integração com o produto
```

---

## 00. Fundamentos de backend

Feature de IA cai em produção pelos mesmos motivos que qualquer outra: timeout, fila entupida, banco lento. Antes do modelo, a base.

- [MDN: Visão geral do HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP) 🇧🇷
- [The System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Designing Data-Intensive Applications, de Martin Kleppmann](https://dataintensive.net/)
- [Documentação do PostgreSQL](https://www.postgresql.org/docs/)

## 01. Fundamentos de LLM

Entender o que acontece entre o texto que entra e o token que sai.

- [The Illustrated Transformer, de Jay Alammar](https://jalammar.github.io/illustrated-transformer/)
- [Attention Is All You Need, o artigo original](https://arxiv.org/abs/1706.03762)
- [Let's build GPT, de Andrej Karpathy](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [Curso de LLM da Hugging Face](https://huggingface.co/learn/llm-course)

## 02. Prompt e contexto

O que você coloca na janela decide o que sai dela.

- [Engenharia de prompt, documentação da Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [Effective context engineering for AI agents, da Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Structured Outputs, documentação da OpenAI](https://developers.openai.com/api/docs/guides/structured-outputs)
- [Outlines, biblioteca de decodificação restrita](https://github.com/dottxt-ai/outlines)

## 03. Representações

Como texto vira número, e como achar o vizinho mais parecido.

- [What are embeddings, de Vicki Boykis](https://vickiboykis.com/what_are_embeddings/)
- [Sentence Transformers](https://sbert.net/)
- [pgvector: busca vetorial dentro do PostgreSQL](https://github.com/pgvector/pgvector)
- [FAISS, da Meta](https://github.com/facebookresearch/faiss)

## 04. RAG

Buscar o trecho certo antes de pedir a resposta.

- [Contextual Retrieval, da Anthropic](https://www.anthropic.com/news/contextual-retrieval)
- [GraphRAG, da Microsoft](https://microsoft.github.io/graphrag/)
- [Documentação do LlamaIndex](https://developers.llamaindex.ai/python/framework/)
- [What we learned from a year of building with LLMs](https://applied-llms.org/)

## 05. Ferramentas e agentes

Do modelo que responde ao sistema que age.

- [Building effective agents, da Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent2Agent Protocol](https://a2a-protocol.org/)
- [AI Agents for Beginners, da Microsoft](https://github.com/microsoft/ai-agents-for-beginners) 🇧🇷
- [Agent Engineer, de Addy Osmani](https://addyosmani.com/agents/)

## 06. Avaliação

Sem eval, toda mudança é chute.

- [Your AI product needs evals, de Hamel Husain](https://hamel.dev/blog/posts/evals/)
- [Task-specific LLM evals, de Eugene Yan](https://eugeneyan.com/writing/evals/)
- [Convenções de GenAI do OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

## 07. Segurança

Todo texto que entra no modelo pode ser uma instrução de quem ataca.

- [OWASP Top 10 para aplicações com LLM](https://genai.owasp.org/llm-top-10/)
- [Prompt injection, por Simon Willison](https://simonwillison.net/tags/prompt-injection/)
- [NeMo Guardrails, da NVIDIA](https://github.com/NVIDIA/NeMo-Guardrails)

## 08. LLMOps e serving

Rodar barato, rápido e sem cair.

- [Documentação do vLLM](https://docs.vllm.ai/)
- [Text Generation Inference, da Hugging Face](https://huggingface.co/docs/text-generation-inference)
- [Patterns for building LLM-based systems, de Eugene Yan](https://eugeneyan.com/writing/llm-patterns/)
- [Prompt caching, documentação da Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

## 09. Adaptação

Quando o prompt não basta, mexer no modelo.

- [Documentação do PEFT, da Hugging Face](https://huggingface.co/docs/peft)
- [LoRA, o artigo original](https://arxiv.org/abs/2106.09685)
- [QLoRA, o artigo original](https://arxiv.org/abs/2305.14314)
- [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- [Documentação do Unsloth](https://unsloth.ai/docs)

## 10. Avançado

Juntar tudo em um produto.

- [Building a generative AI platform, de Chip Huyen](https://huyenchip.com/2024/07/25/genai-platform.html)
- [AI Engineering, livro de Chip Huyen](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)
- [Visão, documentação da Anthropic](https://platform.claude.com/docs/en/build-with-claude/vision)
- [GraphAcademy, cursos gratuitos de grafos da Neo4j](https://graphacademy.neo4j.com/)

---

## Créditos

Estrutura baseada no roadmap de [Neo Kim](https://x.com/systemdesignone). A etapa 00 veio de um comentário no post original.

Achou uma fonte melhor ou em português? Abra um PR.

Conteúdo sob licença CC BY 4.0.
