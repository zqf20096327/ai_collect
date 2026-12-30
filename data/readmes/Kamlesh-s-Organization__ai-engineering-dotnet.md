# AI engineering with .NET

A free 12 week course to learn AI engineering in C#: RAG, evals, context engineering and agent orchestration. It uses free local models with Ollama, so it costs nothing to follow.

- 47 lessons in 7 chapters, one lesson per study evening.
- About 4 evenings a week: 45 minutes each for chapters 1 and 2 and the first half of chapter 3, then 75 minutes.
- Do the lessons in number order. You build one app, DocsHelper, from lesson 2.6 onward.

**New here? Read [START-HERE.md](START-HERE.md) first.** It shows the whole plan as a mind map and walks you to lesson 1.1.

**Prefer a website?** Read the course at [kamlesh-s-organization.github.io/ai-engineering-dotnet](https://kamlesh-s-organization.github.io/ai-engineering-dotnet/). It updates by itself when a lesson changes.

## Start your own journey

1. Fork this repo.
2. Copy templates/my-journey to a new folder called my-journey.
3. Fill in my-journey/schedule.md with your own dates.
4. After each lesson, copy templates/lesson-notes.md into my-journey/notes and fill it in.

## Chapter 1: Setup and AI basics

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 1.1 | [Set up your local AI lab](course/01-setup-and-basics/1.01-local-ai-lab/README.md) | 45 min | Ollama and 3 models running, course code cloned, first sample works |
| 1.2 | [What generative AI is](course/01-setup-and-basics/1.02-what-is-genai/README.md) | 45 min | Lesson 1 of the free course read, chat history sample works |
| 1.3 | [Chat, streaming and structured output](course/01-setup-and-basics/1.03-chat-streaming-structured/README.md) | 45 min | Streaming and JSON output samples run |
| 1.4 | [Function calling and middleware](course/01-setup-and-basics/1.04-function-calling-middleware/README.md) | 45 min | Tool call and cache samples run |

## Chapter 2: RAG

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 2.1 | [What RAG and embeddings are](course/02-rag/2.01-rag-and-embeddings/README.md) | 45 min | Notes on chunks, embeddings and vector stores |
| 2.2 | [Run the lesson 3 RAG sample on Ollama](course/02-rag/2.02-lesson3-rag-sample/README.md) | 45 min | Sample answers from its own data |
| 2.3 | [Build the .NET vector search quickstart](course/02-rag/2.03-vector-search-quickstart/README.md) | 45 min | Search works with all-minilm at 384 dimensions |
| 2.4 | [Pick your documents and plan DocsHelper](course/02-rag/2.04-plan-docshelper/README.md) | 45 min | 20 to 30 public documents and a one-page plan |
| 2.5 | [Read RAG in Agent Framework](course/02-rag/2.05-rag-agent-framework/README.md) | 45 min | Notes on how search results reach the model |
| 2.6 | [DocsHelper part 1: load, chunk and store](course/02-rag/2.06-docshelper-load-chunk-store/README.md) | 45 min | Chunks embedded and saved in a vector store |
| 2.7 | [DocsHelper part 2: answer with sources](course/02-rag/2.07-docshelper-answer-with-sources/README.md) | 45 min | Answers show the source file name |

## Chapter 3: Evals

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 3.1 | [Why evals matter](course/03-evals/3.01-why-evals/README.md) | 45 min | 3 notes on Hamel Husain's post |
| 3.2 | [Microsoft.Extensions.AI.Evaluation](course/03-evals/3.02-meai-evaluation/README.md) | 45 min | List of the checks you will use |
| 3.3 | [Evaluation quickstart](course/03-evals/3.03-eval-quickstart/README.md) | 45 min | Quickstart test passes |
| 3.4 | [Evaluation reporting](course/03-evals/3.04-eval-reporting/README.md) | 45 min | An HTML report of scores |
| 3.5 | [Write test questions, part 1](course/03-evals/3.05-test-questions-1/README.md) | 75 min | 10 questions with expected answers |
| 3.6 | [Write test questions, part 2](course/03-evals/3.06-test-questions-2/README.md) | 75 min | 20 questions in total |
| 3.7 | [Add DocsHelper.Evals](course/03-evals/3.07-docshelper-evals/README.md) | 75 min | MSTest project checking Groundedness and Relevance |
| 3.8 | [Compare two chunk sizes](course/03-evals/3.08-chunk-size-compare/README.md) | 75 min | Scores for both, the better size kept |

## Chapter 4: Context engineering

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 4.1 | [Context engineering, first read](course/04-context-engineering/4.01-context-eng-read-1/README.md) | 75 min | Summary in your own words |
| 4.2 | [Context engineering, second read](course/04-context-engineering/4.02-context-eng-read-2/README.md) | 75 min | 5 ideas to use in DocsHelper |
| 4.3 | [Measure your starting point](course/04-context-engineering/4.03-baseline/README.md) | 75 min | Baseline eval scores and prompt sizes |
| 4.4 | [Try TextSearchProvider options](course/04-context-engineering/4.04-textsearchprovider-options/README.md) | 75 min | A small test of when search runs |
| 4.5 | [Plan the three changes](course/04-context-engineering/4.05-plan-changes/README.md) | 75 min | Plan for history limit, summary, search as a tool |
| 4.6 | [Design the search tool](course/04-context-engineering/4.06-search-tool-design/README.md) | 75 min | Design for the search tool |
| 4.7 | [Chat history with a limit and a summary](course/04-context-engineering/4.07-history-limit-summary/README.md) | 75 min | Long chats stay short |
| 4.8 | [Make search a tool the model calls](course/04-context-engineering/4.08-search-as-tool/README.md) | 75 min | Eval scores before and after |

## Chapter 5: Agent orchestration

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 5.1 | [Microsoft Agent Framework overview](course/05-agent-orchestration/5.01-agent-framework-overview/README.md) | 75 min | Notes on agents, tools and workflows |
| 5.2 | [Plan the DocsHelper agent](course/05-agent-orchestration/5.02-plan-agent/README.md) | 75 min | List of its 2 tools |
| 5.3 | [Turn DocsHelper into an agent](course/05-agent-orchestration/5.03-docshelper-agent/README.md) | 75 min | Agent with a document search tool |
| 5.4 | [Add an MCP server as a tool](course/05-agent-orchestration/5.04-mcp-tool/README.md) | 75 min | Agent calls an MCP server |
| 5.5 | [Human-in-the-loop in workflows](course/05-agent-orchestration/5.05-human-in-the-loop/README.md) | 75 min | Notes on how approvals pause a workflow |
| 5.6 | [Design the two-step workflow](course/05-agent-orchestration/5.06-design-workflow/README.md) | 75 min | Drawing: draft, check, approve, save |
| 5.7 | [Build the drafter and the checker](course/05-agent-orchestration/5.07-drafter-checker/README.md) | 75 min | Second agent checks answers against sources |
| 5.8 | [Add the approval step](course/05-agent-orchestration/5.08-approval-step/README.md) | 75 min | A person approves before saving |
| 5.9 | [LangGraph, module 1](course/05-agent-orchestration/5.09-langgraph-1/README.md) | 75 min | Notes |
| 5.10 | [LangGraph, module 2](course/05-agent-orchestration/5.10-langgraph-2/README.md) | 75 min | Notes |
| 5.11 | [LangGraph, module 3](course/05-agent-orchestration/5.11-langgraph-3/README.md) | 75 min | Notes |
| 5.12 | [Compare LangGraph and Agent Framework](course/05-agent-orchestration/5.12-compare-frameworks/README.md) | 75 min | Table: graphs, state, approvals in each |

## Chapter 6: Know-about topics

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 6.1 | [Inference optimization and Hugging Face](course/06-know-about-topics/6.01-inference-huggingface/README.md) | 75 min | One paragraph on each |
| 6.2 | [AI SDK and AutoGen](course/06-know-about-topics/6.02-ai-sdk-autogen/README.md) | 75 min | One paragraph on each |
| 6.3 | [AI coding agents and voice agents](course/06-know-about-topics/6.03-coding-voice-agents/README.md) | 75 min | One paragraph on each |
| 6.4 | [AlphaEvolve and fraud detection](course/06-know-about-topics/6.04-alphaevolve-fraud/README.md) | 75 min | One paragraph on each |

## Chapter 7: Finish and show your work

| # | Lesson | Time | What you have at the end |
| --- | --- | --- | --- |
| 7.1 | [Write the DocsHelper README](course/07-show-your-work/7.01-readme/README.md) | 75 min | What it does and a diagram |
| 7.2 | [Add your eval story](course/07-show-your-work/7.02-eval-story/README.md) | 75 min | Scores before and after each change |
| 7.3 | [Record a 2 minute demo video](course/07-show-your-work/7.03-demo-video/README.md) | 75 min | Video of an answer with sources and an approval |
| 7.4 | [Update your CV](course/07-show-your-work/7.04-cv/README.md) | 75 min | One CV line on the app |

## Repo layout

- course: the lessons, the same for everyone.
- src: where you build your DocsHelper app (from lesson 2.6) and its eval tests (from lesson 3.7). It starts empty, and the lessons give you the code.
- data/docs: public documents for DocsHelper to search.
- templates: blank files to start your own journey.
- my-journey: your dates, notes and posts. You create this folder when you start.

## Contributing

Fixes, ideas and questions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) to get started, and ask questions in [Discussions](https://github.com/Kamlesh-s-Organization/ai-engineering-dotnet/discussions). Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This course is under the [MIT License](LICENSE). You can use, change and share it, as long as you keep the copyright notice. Material from the sources linked in each lesson stays under its own terms. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
