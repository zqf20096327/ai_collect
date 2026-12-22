# Agentic AI — Full Textbook & 100+ Runnable Local Examples

<p align="left">
  <img src="https://img.shields.io/badge/Textbook-~22k_Words_%C2%B7_55_Diagrams-0ea5e9" alt="Textbook: ~22k Words, 55 Diagrams" />
  <img src="https://img.shields.io/badge/Runnable_Code-106_Scripts_%C2%B7_3_Capstones_%C2%B7_41_Tests-22c55e" alt="Runnable Code: 106 Scripts, 3 Capstones, 41 Tests" />
</p>

*Local-first with **Ollama** (no API keys required) · **Python 3.10+** · **LangChain** · **LangGraph** · **DSPy** · **LlamaIndex** · **MCP** · **A2A***

- **📚 Read:** A ~22,000-word illustrated textbook (5 parts, 55 diagrams including 49 custom SVGs) — right on this page below.
- **💻 Run:** 106 small, self-contained scripts across 8 progressive modules, plus 3 end-to-end capstones and 41 tests in [`code/`](code/README.md).

👉 **Start here:** [Read Chapter 1](#basics-of-llms-prompts-and-tool-calls) · [Local setup](docs/setup.md) · [Code index](code/README.md)

### Textbook Chapters ↔ Runnable Code

| Textbook Part (below) | Code Modules | Focus |
|---|---|---|
| 1. [Basics of LLMs, Prompts & Tool Calls](#basics-of-llms-prompts-and-tool-calls) | [`module01_raw/`](code/module01_raw/) (15) · [`module02_basics/`](code/module02_basics/) (9) | Raw HTTP, prompts, tools, SDKs |
| 2. [Foundation of Agentic AI & RAG](#foundation-of-agentic-ai) | [`module01_raw/`](code/module01_raw/) · [`module03_langchain/`](code/module03_langchain/) | Embeddings, chunking, advanced RAG |
| 3. [Agentic Execution & Frameworks](#agentic-execution-and-patterns) | [`module03_langchain/`](code/module03_langchain/) (26) · [`module08_frameworks/`](code/module08_frameworks/) (5) | ReAct, memory, LangGraph, DSPy, Embabel |
| 4. [Production, Security & Evaluation](#production-aspects) | [`module04_production/`](code/module04_production/) (15) · [`module05_security/`](code/module05_security/) (10) · [`module07_evaluation/`](code/module07_evaluation/) (18) | Latency, OTel, guardrails, evals |
| 5. [Enterprise Suites & Protocols](#enterprise-suites-and-protocols) | [`module06_enterprise/`](code/module06_enterprise/) (8) | FastMCP servers/clients, auth, A2A |
| **Capstones & Tests** | [`capstones/`](code/capstones/) (3 projects) · [`tests/`](code/tests/) (41 tests) | SQL, Research & RAG agents |

<details>
<summary><strong>📑 Full Table of Contents (5 Parts · 30+ sections — click to expand)</strong></summary>

- [Overview](#overview)
- [Basics of LLMs, Prompts and Tool Calls](#basics-of-llms-prompts-and-tool-calls)
  - [What is an Agent?](#what-is-an-agent)
    - [Language Model (LLM)](#language-model-llm)
      - [Prompt Engineering](#prompt-engineering)
      - [Tool Calling (Function Calling)](#tool-calling-function-calling)
- [Foundation of Agentic AI](#foundation-of-agentic-ai)
  - [Retrieval-Augmented Generation (RAG)](#retrieval-augmented-generation-rag)
  - [Advanced RAG](#advanced-rag)
- [Agentic Execution and Patterns](#agentic-execution-and-patterns)
  - [An Agent](#an-agent)
  - [The Agent Loop](#the-agent-loop)
  - [Prompt Chaining](#prompt-chaining)
  - [Multi-Agent Patterns](#multi-agent-patterns)
  - [12 Factors of Agentic Design](#12-factors-of-agentic-design)
  - [Memory](#memory)
  - [Deep Agents](#deep-agents)
  - [LangChain](#langchain)
  - [LangGraph](#langgraph)
  - [DSPy, Embabel, and LlamaIndex](#dspy-embabel-and-llamaindex)
    - [Why these three matter](#why-these-three-matter)
    - [LlamaIndex](#llamaindex)
    - [DSPy](#dspy)
    - [Embabel](#embabel)
    - [How students should compare them](#how-students-should-compare-them)
- [Production Aspects](#production-aspects)
  - [Post-training (out of scope)](#post-training-out-of-scope)
  - [Challenges and Limitations](#challenges-and-limitations)
  - [Hallucinations and Factfulness](#hallucinations-and-factfulness)
  - [Agent Benchmarks and Evaluation](#agent-benchmarks-and-evaluation)
  - [AI Ethics and Bias](#ai-ethics-and-bias)
  - [Context Window Limits](#context-window-limits)
  - [Latency](#latency)
  - [Cost and Resources Utilization](#cost-and-resources-utilization)
  - [Safety and Guardrails](#safety-and-guardrails)
- [Enterprise Suites and Protocols](#enterprise-suites-and-protocols)
  - [MCP (Model Context Protocol)](#mcp-model-context-protocol)
  - [MCP Server or Client](#mcp-server-or-client)
    - [MCP Auth](#mcp-auth)
  - [A2A and Other Enterprise Concerns](#a2a-and-other-enterprise-concerns)
- [References](#references)
- [License](#license)

</details>

## Overview
I started teaching engineers about agentic AI. Over the period I realized that teaching practicing programmers about any new Framework has to be mindful of their prior learning. At times the wisdom gained so far feeds into the new framework and technology paradigm. At times the prior learnings hamper their ability to see nuances and retain curiosity about the new kid.
So my teaching style evolved into using lots of code first to drive in the new point of view. And then supplement that with details on the new tech and also commentary on where it has continuation, breakup, evolution and new beginnings. Over period of time my notes and call transcripts were long enough to motivate me into writing this. This text is very opinionated hence, it also assumes the student has prior understanding of basic building blocks and will dig out more when clues are provided. All the text is written by me, citations have been given where due.  
When it came to coding examples I generated them using Copilot. However I realized they were too cryptic. So I took help from Sumit Toshniwal.   First he helped me get a feel of younger generation of developers :). Then he helped me simplify the code examples according to the intended learning outcome. We have kept the code samples minimal and self contained because I am expecting experienced developers will fill in the necessary design blanks.  

This repo is **dedicated to Prof. Andrew Ng** who is sharing AI related knowledge freely nurturing AI minds across the Globe. The text is [CC BY-NC-SA 4.0](LICENSE); the code is [MIT](code/LICENSE) (see [License](#license)).

**How this material is taught.** We deliberately show the raw mechanics first, then the frameworks, then the production concerns, because a higher level of abstraction masks a lot of things and makes people believe that it is some sort of magic box.

---

# Basics of LLMs, Prompts and Tool Calls

This section introduces the concepts related to Agentic AI. We have grouped the concepts in accordance with the code samples in modules, so that learners can quickly test out the concepts.
## What is an Agent?

Classically, an **agent** can be defined as a component that has some perception of its environment and has the ability to perform an action/task. A lot of your home automation devices fit into this definition. This also implies that AI is not a prerequisite for an agent. However, the wave of Agentic AI defines an Agent as a component that has the ability to perform some goal-oriented action with some sort of reasoning and planning capability (with or without direct perception of its environment). It goes without saying that LLMs have significantly enabled agents with the capability to reason and plan. This adds dynamism and adaptability to agents given that LLMs have a generic ability to reason about practically everything.
The hard part of achieving the action, however, is still accomplished by tools and retrieval systems that assist the agent. This underlines that agents are not first-class citizens of LLMs; LLMs can be made aware that agentic processing is happening to some degree.
A lot of agentic AI's potential comes from the application of traditional design patterns facilitated by tools like LangChain or LangGraph. These frameworks allow tighter control over processing flow by introducing concepts like task graphs, memory, and tools.
The final effect is a system that can plan and execute complex tasks with a good degree of certainty while offering adaptability for newer scenarios. We will revisit most of these concepts in the sections that follow.

![Three eras left to right, rules then statistical NLP then agentic, each labelled with what it breaks on; capability rises across them while determinism falls](images/01-each-paradigm-shift-traded-control-for-capab.svg)
*Figure: each paradigm shift traded control for capability — agents buy adaptability at the price of determinism, which is why the engineering disciplines later in this book exist*


![Anatomy of an agent showing Environment exchanging perception and actions with an Agent containing Prompts, Language Model, Memory, and Tools](images/02-anatomy-of-an-agent.svg)
*Figure: anatomy of an agent — LLM, tools, memory, and prompts interacting with the environment*

![Five ascending rungs, from core reasoning on a bare LLM up to a self-evolving agent that learns at runtime](images/03-agent-capability-ladder.svg)
*Figure: agent capability ladder — scope to the lowest rung that solves the problem*



**Two meanings of "agentic".** Whenever we talk of Agentic AI, people mention it in two areas. One is building agents, where you build an agent that does some business functionality, like your travel booking app. At the same time, people also mention Agentic AI in the coding agent parlance. So that confuses a lot of people. Originally, when Andrew Ng coined the term, they realized that your large language models can actually make calls to code — which were then called tools. And when they realized that I can call business tools and couple that with the ability of large language models, suddenly they said that AI has become agentic.

**Is a cron job an agent?** If I write a shell script and schedule it to run every hour, would that become an agent? Or if I write a listener, so that every time there is a file in S3 or an email it triggers some processing — would that be called an agent? The definition of agent comes from cybernetics, where a piece of electronics has autonomy to do certain tasks and a perception of the environment. For software to claim perception of environment is a very debatable topic. So for us, an agent is a piece of software that achieves certain tasks, but has this reasoning ability supplied by AI — in our case, a large language model.

**A chat UI is not mandatory.** Is it mandatory for an agent to have chat interfaces? No. The core ability to accomplish a task with intelligence defines it. ChatGPT has made us unknowingly think that a chat interface is everything — even if it is underlying performing a process automated through hooks or pipelines, it is still an agent.

> **▶ Try it in code:** [`1.6_regex_bot.py`](code/module01_raw/1.6_regex_bot.py) · [`1.7_nlp_bot.py`](code/module01_raw/1.7_nlp_bot.py)

### Language Model (LLM)

The LLM is the cognitive core of an agent. It processes natural language input and generates inferences. The instruction that gives data and direction to the LLM is called a prompt. At the same time, LLMs are trained on world data. This inherent information plus the prompt and the internal mathematical techniques that go into creating the LLM produce the effect of interpretation, inference, and reasoning. This effect of interpretation, inference, and reasoning is what makes LLMs popular and enables the whole Agentic phenomenon! [A Survey of Reasoning with Foundation Models](https://arxiv.org/pdf/2312.11562).
In this course, we use **local LLMs via Ollama** to avoid cloud dependencies. Most of the code demos show only the name of the LLM/URL when calls are made to it. However, LLMs also give us a few more parameters to tweak that can affect its outcome. Settings like top_p, top_k, and temperature help us control the randomness and sampling of the processing. There are more flags like reasoning effort, streaming, and verbosity that a given LLM might support; developers should read the documentation before moving to production.
For most use cases, these are not things we tweak daily in our code. In some cases, one can adjust the context length and the depth of reasoning. It is recommended to read the documentation of your LLM model to understand these settings. However, given the way LLM models and agentic use cases are evolving, we are good with the defaults for all practical purposes.

![LLM request-response lifecycle across seven stages from Input Prompt through Tokenize, Encode, Multi-Head Attention, Decode, and Sample to Output Tokens](images/04-llm-request-response-lifecycle.svg)
*Figure: LLM request-response lifecycle — tokenize, encode, attend, decode, sample*



**There is always a URL.** We deliberately show the raw call to a large language model, because a higher level of abstraction masks a lot of things and makes people believe that it is some sort of magic box. No, it is not. No matter what you do, there is always a URL. Even if you are using coding agents in your VS Code, it goes to a URL.

**Model and prompt are design levers.** When you make an invocation, you also specify the model. The moment I can supply a model via a program, it also means that I can shuffle the models. So this introduces a possibility of lots of design patterns. We are also supplying the prompt as a variable, which means you could supply multiple prompts, dynamically add to the prompt, generate it, or read it from a file. In a production workload, the model probably comes from a config or an env variable and prompts come from some sort of storage.

#### Prompt Engineering

Prompts are instructions to the LLM that shape its behavior. Prompt also significantly shapes the outcome in terms of the result as well as the format. In fact it is the prompt that actually causes the effect to take place. So, it is very important to master prompt engineering ([Paper](https://arxiv.org/pdf/2510.04618)) to improve agentic outcomes.
First and foremost, ChatGPT has made many to believe that the chat interactions we have with it are how prompts are/should be. Statements like "English is your new programming language" has also fuelled this nonsense grasp of what prompts need to be. 
When it comes to getting the LLM to produce the effect we want, it is the sum total of one or many sentences with examples and keywords that have to come together as a coherent instruction, agentic or not. Here is a good paper you must read [Can Large Language Models Reason and Plan?](https://arxiv.org/pdf/2403.04121)

**Suggestions to craft good prompts:**
- **Role:** This can include system, user, or assistant. Specifying the system role has an overarching effect. Usually user or assistant roles help us get the effect we want.
- **Task:** Framing the prompt as a task directs the LLM into narrowing down the range of outcomes. However, task is a generic word; it can also be replaced with aim, job, or similar words. The task itself can be to think and reflect, a chain of actions, a review, or mid-conversation instructions for longer tasks.
- **Constraints:** Framing prompts with constraints also narrows down the range of alternatives the LLM has for interpreting and processing the prompt. It goes without saying that synonyms and antonyms of this word can be used; for example, expectations. This can also be a powerful specification for workflow/task-related prompts.
- **Format:** Since we are focused on usage of prompts for agentic processing, specifying the format of input and output helps us with easier processing. One can use standard keywords from the programming world or general English, or even include samples of the format. The prompt itself can be formatted with sections, numbers, or any sort of metadata or meta-program.
- **Give Examples:** Few-shot demonstrations of input-output pairs or the processing help the prompt contextualize the whole thing better and give precise outcomes. The presence or absence of examples has led to terms like zero-shot, one-shot, or many-shot learning. 
*(Most of the suggestions above are about text processing, but they are useful for media processing with some deductive thinking.)*
By now, you would have realized that prompts should be seen as giving instructions to an intelligent pre-teenager. All the elements of sentence structure and grammar we learned in high school come into play when using LLMs. One can also leverage experience from one's programming background by using numbering, examples, paired sentences, or even code to create effective prompts. If the prompts are long, they can be chained to get the final outcome. It is worth noting that some design patterns from classic programming might be novel when applied to prompt engineering (a fact that LLM researchers are discovering regularly). This observation applies to using data representations like graphs or time series within prompts.

![Layered prompt stack from System to Developer to User feeding the LLM, raw output, schema gate, and a single error-guided repair loop](images/05-prompt-layered-contract.svg)
*Figure: the prompt is a layered contract — instructions stack from durable (system) to transient (user), and the output earns trust only by passing the gate; when it fails, repair with the error in context rather than blind retry*


Here is a succinct sample of a prompt from OpenAI
```
<personality_and_writing_controls>
- Persona: <one sentence>
- Channel: <Slack | email | memo | PRD | blog>
- Emotional register: <direct/calm/energized/etc.> + "not <overdo this>"
- Formatting: <ban bullets/headers/markdown if you want prose>
- Length: <hard limit, e.g. <=150 words or 3-5 sentences>
- Default follow-through: if the request is clear and low-risk, proceed without asking permission.
</personality_and_writing_controls>
<structured_output_contract>
- Output only the requested format.
- Do not add prose or markdown fences unless they were requested.
- Validate that parentheses and brackets are balanced.
- Do not invent tables or fields.
- If required schema information is missing, ask for it or return an explicit error object.
</structured_output_contract>
```

Inquisitive readers might read these papers : 
[PROMPT DESIGN AND ENGINEERING: INTRODUCTION AND
ADVANCED METHODS](https://arxiv.org/pdf/2401.14423) 
[The Prompt Report: A Systematic Survey of Prompt Engineering
Techniques](https://arxiv.org/pdf/2406.06608),
([Paper1](https://arxiv.org/pdf/2109.01652), [Paper2](https://arxiv.org/pdf/2005.14165), [Paper3](https://arxiv.org/pdf/2201.11903), [Paper4](https://arxiv.org/pdf/2210.03493), [Paper5](https://arxiv.org/pdf/2311.11482), [Paper6](https://arxiv.org/pdf/2110.08387), [Paper7](https://arxiv.org/pdf/2305.10601), [Paper8](https://arxiv.org/pdf/2305.08291))

There is a danger that the discourse above might look like generic vague guidance on formatting prompts. It will help students learn how the multi-head attention and mixture-of-expert architecture of LLMs came into being for a nuanced understanding of why prompts work in the first place.

Context Engineering is a natural conceptual evolution of prompt engineering when we realize that our LLM interactions have become lengthier and more complex with the advent of Agentic AI. The context available to the agent for the whole lifecycle might be different from what a sub-agent or a particular tool might have, which might be different from the context the actual call to the LLM has. While it has lots of parallels to how web programmers managed sessions on the server or browser side, context and memory for LLMs are closer to a ledger or running log concept than a session/database concept.

Lastly: LLMs are billed per token! The balance between verbose and precise is where your career as a context engineer lies :)

**TODO (expand here):**
- [ ] Structured outputs as response contracts (strict schema, validation failures, repair loop)



**The illusion of math.** Given an input of a JSON string, output only the sum as a number. Does the LLM really have a handle to the JSON, know there are two keys A and B, and do a mathematical sum — or is something else going on? Because it is a token-based processing system, we are counting on the fact that the LLM has been trained on lots of JSON. It knows via training examples that A and B with 3 and 4 occurred with value 7. So the LLM gives you an illusion of processing math, but there is actually pattern matching that goes on. Even with simple things like counting the letter "a" in a word, it might fail.

**Prompts as a non-deterministic interpreted language.** Prompts are sort of a programming language that you create and it is interpreted by the large language model on the fly. A programming language is deterministic — that's why we say it is *sort of* a programming language which is interpreted, and it is not deterministic, which is why you have to start thinking like a linguistics professor and structure your prompts. Your nouns have a special weightage, your adjectives have a certain weightage, your numbering, sections, and samples all have a bearing on the quality and precision of output. In real applications, you will probably have one A4 page full of prompts.

**Why the same LLM finds bugs in its own code.** You are using the same LLM for developing code, and then a tester is using the same LLM for finding bugs. Isn't it weird that if the same code is developed by this LLM, it is able to find bugs within its own code? The answer lies in the roles. With the system role, we assign a role — act as a senior developer or an architect — and for testing we pass instructions in the system role that you are a tester and your job is to find bugs. Roles create a control hierarchy — a layering of prompts attached to roles, giving you different levels of control from broad to narrow.

**Avoid if/else prompt soup.** Imagine a travel planning agent with two types of users: luxury and thrift. You can play those variations by structuring roles. Otherwise, if you create one unified prompt, you end up with some sort of if-then-else inside a prompt, which makes it more complex and error-prone. Another place is the reviewer pattern: one phase is a creator and another phase is a reviewer that checks whether the plan meets expectations before agent execution happens.

> **▶ Try it in code:** [`1.1_hello_llm.py`](code/module01_raw/1.1_hello_llm.py) · [`1.2_chat_io.py`](code/module01_raw/1.2_chat_io.py) · [`2.8_structured_output_response.py`](code/module02_basics/2.8_structured_output_response.py) · [`2.9_system1_decision_model.py`](code/module02_basics/2.9_system1_decision_model.py)

#### Tool Calling (Function Calling)

The term Agentic AI came into popularity when it was discovered that LLMs can be supplemented with function calls. These function calls, now called tools, allowed retrieval of data that is not available within the LLM. It also allowed concrete business actions to happen, thereby achieving agentic results.
Typically, tools are functions that can perform some action locally or internally call other systems. These can be file systems, web services, databases, or anything else we might otherwise invoke. 

**Typical tool calling:**
1. Define tools with JSON schemas
2. Send schemas to LLM along with user query
3. LLM returns `{"tool": "name", "args": {...}}`
4. Agent executes tool and returns result
5. LLM incorporates result into reasoning

**The four-role wire handshake (`system` → `user` → `assistant` → `tool`).** This is also why the `/chat` API is so important over `/generate`: with `/chat`, you pass an array of messages where each message carries a role. First comes `system`, then `user`. The LLM replies with `role: assistant` requesting a tool call — your code must append that assistant message back into the array, execute the function, append `role: tool` with the returned result, and send the whole array back to the LLM for the final answer. That round-trip is how a stateless LLM knows it already asked for a tool and received its output.

![Four-role /api/chat tool-call wire handshake across Your Code, the growing messages array, and the stateless LLM endpoint showing local if dispatch](images/44-four-role-tool-wire-handshake.svg)
*Figure: the four-role wire handshake — the LLM never runs the tool; your code dispatches locally and resends `[system, user, assistant, tool]`*

However, it must be noted that tools with LLMs go beyond typical handler-mapping or command pattern paradigms. The ability of LLMs to reflect on the input or about the set of actions it needs to take gives us the effect of selecting the appropriate tool from a set of available tools. It can then be made to sequence tools, understand its input-output-errors, and so on. This has led us to use tools and agents as workflow orchestrators with reasoning, adaptability, and some sort of autonomous decision-making (a second-order effect of reasoning). This is further enhanced by adding routine framework capabilities like sequencing, memory, authentication, monitoring, visual modeling, and additional high-level abstractions.
The reasoning capability of LLMs is the centerpiece of the agentic AI movement. It is also the key differentiator between Agentic AI and workflow management systems from earlier generations. Another thing to note is that LLMs are multimodal and multilingual, which can greatly enhance the field utility of agentic deployment. 
 


**Tool design principles:**
- Tools must have clear, unambiguous specifications including its purpose, descriptions, arguments
- Tools should utilize different prompt contexts like tool, system to achieve both differentiation and functional cohesiveness  
- Tools should utilize different memory types for state privacy as well as state transitions.
- Tool outputs should be deterministic and observable
- To the extent possible tools should be composable and parallelizable
- Tools should aim to minimize format transformation 
- Tools should fail gracefully with informative error messages
- Tools should have clear access patterns and use principle of least privilege.
- Tools should avoid creating irreversible state changes (or offer ability to reverse/clean up) (this is better handled at agent level)
- Tools should implement sufficient monitoring for debugging as well as optimization purpose. 

**Example flow:**

![Agent controller, LLM, and tool decision loop showing natural-language input, tool-needed branching, tool result feedback, and final answer output](images/06-controller-llm-tool-loop.svg)
*Figure: agent controller–LLM–tool decision loop*

Traditionally a tool can be defined like the code snippet below. Together with the actual function definition it can be used by LLMs to invoke the tool on need.
```
    {
        "type": "function",
        "name": "Name_of_tool",
        "description": "Desc of the tool",
        "parameters": {
            "type": "object",
            "properties": {
                "prop1": {
                    "type": "string",
                    "description": "Description of the field",
                },
            },
            "required": ["prop"],
        },
    },
```
These tool definitions are supplied to the LLM chat object.
However with the addition of MCP-based remote tools, web search, shell commands, and operating system-based tools/skills, there is now a wider choice of tools for our LLM to use. Most of these are specified via the tools keyword; the dictionary specification for each of them will be a descriptive JSON (including auth tokens). This is an evolving field so please always check with documentation from your LLM provider for the supported tool types and related syntax.
Here is an OpenAI-compatible tool specification like this:
```
  "tool_choice": {
    "type": "allowed_tools",
    "mode": "auto",
    "tools": [
      { "type": "function", "name": "get_weather" },
      { "type": "function", "name": "search_docs" }
    ]
  }

```
As a developer working on agents, it is useful to use higher-order abstractions offered by SDKs and frameworks. LangChain, for example, offers a neat @tool annotation that simplifies the lengthy JSON-based tool specification for us.

```
@tool
def get_weather(city):
    """Simple HTTP call to a public weather service
    
    Args:
        city (str): The city to get the weather for.
        
    Returns:
        str: The weather for the given city.
    """
```

**Your docstring is live runtime code.** With the `@tool` decorator, the function name becomes the tool name, the parameters become the argument schema, and the triple-quoted docstring becomes the tool description sent to the LLM. The framework converts that documentation comment directly into the metadata the model uses to decide which tool to call — so editing a Python docstring changes live production routing behavior.

**Three reasons tools exist.** (1) Knowledge cutoff / data freshness — LLMs are trained up to a cutoff date and don't know yesterday's stock prices or next week's weather; (2) private enterprise data that LLMs were never trained on; and (3) deterministic data fetching — wanting data fetched in a very specific, consistent way rather than trusting the model itself.

**The LLM never runs the tool.** We make the LLM aware that there is a tool so that as part of processing it can stop at the right moment and say "now call a tool." But who calls the tool? It is not the large language model. It is the underlying framework that loops back to the tool call, lets it finish, and takes the response back to the LLM. If there are two tools, look at the raw code: there is literally an `if` condition that says if the function name is this, make a tool call. This is a little bit of an anti-climax because people expect some big magic happening, but underneath it is your traditional code. Agentic AI is more of a traditional framework game than an AI game.

```python
if "tool_calls" in res["message"]:
    city = res["message"]["tool_calls"][0]["function"]["arguments"]["city"]
    weather_info = get_weather(city)                  # your code runs the tool
    messages.append(res["message"])                   # role: "assistant" (request)
    messages.append({"role": "tool", "content": weather_info})
    final_res = requests.post(CHAT_URL, json={"model": MODEL, "messages": messages}).json()
```

**Name, description, parameters.** Be it Claude, OpenAI, LangChain, or CrewAI, three things in a tool definition stay constant: name, description, and parameters. Writing the name and description in clear English is critical, because based on that description only, the LLM picks which tool to call.

> **▶ Try it in code:** [`1.3_tool_single.py`](code/module01_raw/1.3_tool_single.py) · [`1.8_tools_multi.py`](code/module01_raw/1.8_tools_multi.py) · [`1.14_tool_failure_recovery.py`](code/module01_raw/1.14_tool_failure_recovery.py)

**TODO (expand here):**
- [ ] Worked recovery trace (one printed Observe→Reason→Decide→Act→Reflect cycle with deliberate fault injection)

---

# Foundation of Agentic AI

Most of the LLMs today are deployed as web endpoints. It is technically possible to invoke them as method calls. However, production-grade models end up needing specialized processors and memory to give faster results with longer context windows. So web service calls it is. By now we have made it clear that LLMs are fed with the context that includes the user's ask, different prompt fragments, and detailed tool definitions. It must also be clear that given a user's query, the LLM has to decide if it can reply with its embedded information or needs assistance from a tool. While the decision lies with LLMs, the execution of the tool lies outside it. That outside is either raw/basic code or some curated abstraction that makes life easy for developers. Post-execution, the tool response (i.e., observation) is passed back to the LLM for final response generation. This is also a good place to emphasize that the LLM has indirect contextual awareness of the tools in effect. It is also important to remember that detailed and unique tool definitions and descriptions help.

![Three ways to call an LLM via Raw HTTP, SDK Client, or Framework converging into a JSON payload, HTTP POST to the LLM endpoint, response parsing, and result](images/07-three-ways-to-call-an-llm.svg)
*Figure: three ways to call an LLM — raw HTTP, SDK client, or framework abstraction*

Making a call to an LLM is a typical HTTP request-response invocation. 
```
url = "http:// "
prompt = "What is the capital of France?"
payload = {
    "model": "llama3",  # Default model
    "prompt": prompt,
    "stream": False
}
response = requests.post(url, json=payload)
print(response.json().get("response", ""))
```
However, one has to now write boilerplate code for error checking and formatting. The response object from the LLM is actually a very lengthy JSON with lots of information (try and see it) which we don't need for most of our calls. Moreover, the interactions with the LLM might be a multi-turn chat-like conversation or it might be a streaming response. In such cases, using the client objects provided by LLM SDK or framework providers helps us save time. Here is sample from OpenAI:

```
stream = client.responses.create(
    model="gpt-5",
    input=[
        {
            "role": "user",
            "content": "What is the capital of France",
        },
    ],
    stream=True,
)

```
Read the SDK documentation fully to know all the levers and knobs available to you.



**One API across providers.** This API by OpenAI was adopted by almost all providers — you can use the same client interface across providers, not only with GPT. Some interactions are fire-and-forget; others are continuous multi-turn chats.

**Multimodality uses the same pattern.** Because of our bias toward text, most examples are text-based, but LLMs are also multimodal — image and video analysis work through the same request pattern, by encoding binary image data as Base64 and passing it to a vision-capable model like LLaVA.

**CPU vs GPU.** Running LLMs locally via Ollama on laptop CPUs is slow because LLMs are built for GPUs, with hardware optimization for matrix multiplication. It is a function of the laptop hardware, not the LLM itself.

### Retrieval-Augmented Generation (RAG)

RAG stands literally for what it does. There are many cases where LLMs do not have information about your local knowledge base, but we wish to use LLMs to supplement how that local knowledge is presented. So we use LLM-based generation of information augmented by information retrieved from your knowledge base. There are cases where post-training LLMs might allow us to embed such knowledge into LLMs, but there are also cases where this is technology overkill. So RAG uses the power of tool calling to get knowledge from your knowledge base and pass it to the LLM with a prompt to generate an enhanced response. In essence, it is nothing different from other tool calls you have seen. However, the topics of knowledge representation and accurate retrieval are ages old. Most of the RAG-related skills you will learn are information search and retrieval relevance skills. 

**Basic RAG flow:**
(If you have been working with databases and using index and select queries with wildcards, you have already entered the search-retrieval arena. If you have experience with Unix pipes, sed, awk, or have used regex in your code, you know the direction well.)

![Simplified seven-step RAG architecture from Question through Embed Query, Vector Store, Top-k Context, Prompt, and LLM to Response](images/08-basic-rag-flow.svg)
*Figure: simplified RAG architecture — question, embed, retrieve, prompt, generate*

In its simple form, the knowledge base might reside in a structured database, in which basic DB-level ingestion and search might be enough to fulfill your RAG requirements. If you can reduce your knowledge base to this paradigm, life is easy.
However, based on document format alone, your knowledge base might be stored in Word documents, PowerPoint presentations, PDFs, Excel files, XMLs, code files, web pages, or even structured files like DITA or Markdown. Moreover, the context in these files might itself be simple text, diagrams, charts, tables, or media files. So we have a dual responsibility: parsing the documents at the technology level and making sense of them semantically.


Traditionally building document reverse index on these documents sufficed. Earlier versions of Apache's solr/lucene or opensearch/Elasticsearch or even your application log dashboards worked just fine. However when the knowledge base is bigger and the knowledge representation has overlap simple approaches like keyword match or keyword density might not score high on relevancy/accuracy. At the same time freshness of the index is another aspect one has to take care of. And then there can always be newer version of the same document where some metadata based upranking might be needed.
Keyword based searches however might not do well when the user might use different synonyms of the standard terms. Vector comparison approaches like cosine similarity (or alternative) can deliver more relevant results. It is also possible to mix multiple approaches like index with vector based similarity and semantic meta model to give better results. Domains like legal or pharma are the places where such heavyweight requirements exist. Point is remember that the domain should decide the technology mix and not what developer thinks is geeky cool thing.
Most of the literature on RAG relies on vector based matches. This gives rise to the need to decide on the chunk size, overlap windows and chunking frequency/rechunking and so on. However there are always enterprise tools where all of this ingestion/vectorization can happen out-of-the-box. You might use that rather than handcoding the ingestion pipeline and reinvent the search wheel again after decades of gap. This is big item for interview questions though.

**Explanation of basic RAG**
Chunking: This is a process of breaking the document into chunks for vectorized ingestion. This chunk size and chunk overlap window depend on the model you are using as well as the nature of your documents. BAAI/BGE or OpenAI embedding models are good defaults as of this writing. In specialized domains, you might want to fine-tune these models to suit your specific needs. However, in such a case, you might need to process the user's original query so that it benefits from the tuned embedding.

![Dual-lane RAG pipeline separating offline indexing (documents, chunking, embeddings, vector store) from online query embedding, similarity search, prompt augmentation, and grounded generation](images/09-rag-pipeline-phases.svg)
*Figure: retrieval-augmented generation (RAG) pipeline — indexing, retrieval, and generation phases*


**An honest term.** Retrieval-Augmented Generation is a very honest term: I want to give a generative response, I don't have the information, so I retrieve it from somewhere and augment my response. Most of the troubles with RAG are search and retrieval problems, not LLM problems. Ninety percent of your time goes into parsing, indexing, and intelligently retrieving data.

**Vectors are not mandatory.** Are vectors and cosine similarity mandatory for RAG? No. They are the best rule of thumb to start with for semantic matching — using a separate specialized embedding model (not the chat LLM) to encode paragraphs into fixed-length numeric vectors so "kingdom" matches "king", where cos(0°) = 1 means identical semantic direction — and then fetching the original mapped text to inject into the prompt. But your query archetype decides the retrieval mix: exact entity or stock-ticker lookups need keyword/metadata filters (even a keyword index fetching 3 lines before and 3 lines after a match is still RAG); subjective semantic queries (*"what is the funniest movie of 2026?"*) fit vector similarity; and fast-evolving situational queries (*"what is the latest status on a geopolitical event today?"*) need larger chunks plus recency weighting.

### Advanced RAG
Moving beyond tutorials to production systems, one can use sophisticated models for embedding and retrieval. It is also possible to add more semantic refinement at the retrieval level or even use an LLM to judge the relevance before presenting results to the user.
At the same time, LLMs with larger context windows might also eliminate many redundancy, staleness, and duplication problems.

However, the main issue to solve for RAG is when multiple correct knowledge bases with implied relationships exist. A good example is the legal domain, where a client's ongoing case, relevant case judgments, and legal codes of the country are all independent knowledge bases that must be applied together to help the lawyer fulfill their case strategy. This is a place where a linear RAG pipeline isn't useful. One needs to use traditional software design patterns to pre/post-process or use multi-stage/source retrieval/augmentation before generating a final and useful result. Query rewriting, retrieval reranking, and chain of knowledge are good examples of traditional design techniques applied well to RAG. It is also important to note that evaluating RAG systems goes beyond result matching. Numerical measures like speed, relevance, accuracy, recency, and domain-specific measures like citation index must be applied. We have not included multimodal RAG directly here, but the discourse is wide enough to help you.

Agentic RAG with reasoning and review capability. PageRank reincarnations.

**TODO (expand here):**
- [ ] Semantic caching (difference from prompt caching, threshold tuning, cache invalidation risk)

![Advanced RAG pipeline with query rewriting, multi-source retrieval across vector store, knowledge graph, and BM25, merging, cross-encoder reranking, generation, and an LLM-as-judge retry loop](images/10-advanced-rag.svg)
*Figure: advanced RAG — query rewriting, multi-source retrieval, reranking, and LLM-as-judge loop*

[RAG Comparison Paper, must read](https://arxiv.org/pdf/2312.10997)

![Naive, advanced and modular RAG side by side; naive retrieves once, advanced adds pre- and post-retrieval stages, modular routes between modules and can loop](images/11-the-three-rag-paradigms.svg)
*Figure: the three RAG paradigms — naive retrieves once and hopes; advanced keeps the same spine but optimises before and after retrieval; modular breaks the pipeline into swappable parts and lets the flow loop. Redrawn from the three-paradigm taxonomy in Gao et al., ["Retrieval-Augmented Generation for Large Language Models: A Survey"](https://arxiv.org/abs/2312.10997); the framing is theirs, this drawing is not a reproduction of their figure.*

![Chunking strategies comparing fixed-size, semantic, and hierarchical RAPTOR tree chunking mapped to one-vector vs multi-vector storage in a vector index](images/12-chunking-strategies.svg)
*Figure: chunking strategies and the one-vs-multi-vector tradeoff*


![A funnel: a bi-encoder recalls the top hundred candidates, a cross-encoder reranks them down to the top five that become the context](images/13-two-stage-retrieval.svg)
*Figure: two-stage retrieval — fast bi-encoder recall, accurate cross-encoder rerank*


![GraphRAG dual-lane architecture showing offline entity-relation triple extraction into a knowledge graph and online natural-language-to-graph-query subgraph traversal](images/14-graphrag.svg)
*Figure: GraphRAG — build a knowledge graph offline, traverse it at query time for multi-hop and global questions*


![Top-down RAG troubleshooting decision tree separating ingestion bugs, retrieval misses, chunking bugs, generation failures, and expectation gaps](images/15-rag-troubleshooting-tree.svg)
*Figure: RAG troubleshooting — walk the tree top-down; each branch is a different root cause with a different cheap fix, and the metrics in the vocabulary above tell you which branch you are on*

**Real enterprise data.** Real enterprise data is never clean text files: it is PPTs inside PDFs, PDFs inside PPTs, tables, charts, stock codes, multilingual 500 MB documents. In tutorials we use in-memory FAISS; in production you use OpenSearch, Elasticsearch, Postgres, MongoDB, or Chroma.

**Ingestion frequency and temporal superseding.** New knowledge gets created continuously. Most of the time new knowledge supersedes old knowledge, but sometimes it doesn't — a latest quarterly earnings forecast doesn't invalidate a capital expenditure commitment announced last quarter. That's why agent creation is generic, while RAG is always a domain-specific implementation.

> **▶ Try it in code:** [`1.10_rag_basic/`](code/module01_raw/1.10_rag_basic/build_index.py) · [`1.13_rag_hybrid_bm25.py`](code/module01_raw/1.13_rag_hybrid_bm25.py) · [`3.20_advanced_rag_query_rewrite_rerank.py`](code/module03_langchain/3.20_advanced_rag_query_rewrite_rerank.py) · [`3.19_agentic_rag.py`](code/module03_langchain/3.19_agentic_rag.py)

---

# Agentic Execution and Patterns

So far, we have understood that LLMs coupled with prompts and tools can be used to conduct real-world tasks with reasoning/planning. However, the definition of tool we have used sticks to it being a function call. When it comes to orchestrating multi-step complex workflows that might need context management and planning, we need a higher-level abstraction. Such abstractions are built on top of the basic primitives introduced so far, but they allow us more control and elegance while executing agentic flows.
There are multiple frameworks like LangChain, CrewAI, and Java-based Embabel that offer similar abstractions via their frameworks. DSPy from Stanford also offers a novel approach. Most LLM providers like SarvamAI, OpenAI, Anthropic, Google, and DeepSeek also provide such frameworks. We will try to use generic terminology in our explanation but use LangChain as the basis for our discussion.


### An Agent
Agent can be defined as software components that can accomplish real world business tasks and flows in totality. While they can be assisted by LLM reasoning, prompts and tools, the highlight is on real world business tasks and totality. Here is a good guide from Anthropic [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)


**Why we love agents: dynamic sequencing.** The love for agents is not because an LLM can make a tool call. The love is because, based on tool descriptions and the user's ask, the LLM can sequence, re-sequence, or skip tools dynamically. Suppose you have five steps as five tools: based on the scenario you might need 1–2, 2–3, or 1–4–5, or skip an `add` step entirely if the operand is zero. You don't have a fixed hardcoded path.

**Fixed sequence? Collapse it into one tool.** Conversely, if you have a definite, fixed sequence of steps, that is just deterministic functionality — collapse it into a single tool rather than paying LLM latency and non-determinism to rediscover a fixed order.

**Tool vs. agent vs. workflow.** Tools are deterministic operations (e.g., fetch all cases). Agents are functionally cohesive capabilities where natural-language interpretation, argument extraction, and dynamic decisions add value (e.g., closing a case that can happen in three or four ways, repeating until the goal is fulfilled). Workflows (LangGraph) are multi-agent or multi-step enterprise processes where certain stages must run in a mandatory order, branches or cycles exist, or approvals are required — like a banking loan flow (first KYC, then profile scoring, then decision) or employee onboarding (payroll, project tagging, laptop, Jira/GitHub access). Within a workflow, you can have dynamic agents handling individual stages while the workflow graph enforces the mandatory enterprise sequence.

![Three-column architectural comparison of Deterministic Tool, Cohesive Agent, and Workflow Graph with a bottom banner showing Domain Scope and Control Flow as orthogonal axes](images/43-tool-vs-agent-vs-workflow.svg)
*Figure: choosing the right abstraction — collapse fixed sequences into one tool, scope agents by domain cohesion, and put mandatory enterprise order in a workflow graph*

### The Agent Loop
  

The fundamental operation of an agentic system follows a **controller-LLM-tool loop**:

1. **Observe:** The agent receives a user query or observes the current state
2. **Reason:** The LLM processes available information and determines the next action
3. **Decide:** The LLM outputs a decision encoded in a structured format (e.g., JSON)
4. **Act:** The agent executes the chosen tool or takes an action
5. **Reflect:** The tool's output is fed back to the LLM for further reasoning
6. **Repeat:** Steps 2–5 continue until a final answer is produced

This loop represents **ReAct** (Reason + Act), a mechanism of LLMs. Here, reasoning and action are tightly coupled, allowing the agent to iterate toward a solution. [ReAct](https://arxiv.org/pdf/2210.03629) [Reflection](https://arxiv.org/pdf/2303.11366).

![The agent loop: a four-step cycle of Observe, Reason, Decide and Act, with a dashed boundary separating the half your code owns from the half the model owns](images/agent-loop.svg)
*Figure: minimal agent loop — controller, LLM, tool decision cycle*

ReAct is a natural progression of the Chain of Thought / Tree of Thought approaches discovered by different researchers. The loop of task/thought, action, and observation/review is a self-correcting superpower available to agents/flows. For the *context of our guide*, please note that not all free models are shipped with thinking ability.


![Five loop topologies side by side: reflex is a straight line, ReAct cycles, planner-executor is a chain, reflection loops through a critic, deep research loops then emits a report](images/16-five-agent-loop-shapes.svg)
*Figure: five agent-loop shapes — trade reasoning depth, latency, and bounded cost*

**TODO (expand here):**
- [ ] Ralph loop baseline (why dumb loop is useful, where it breaks, compare against ReAct)

**Example flow:**

![ReAct planner-executor-tool loop with paired request, plan, call, result, output, and answer arrows](images/17-react-planner-executor.svg)
*Figure: ReAct agent loop — plan, execute, observe, repeat*


![Four reasoning shapes: chain-of-thought as one path, self-consistency as a fan-out and vote, tree-of-thought as branch-score-prune, ReWOO as plan then parallel execution](images/18-reasoning-strategies.svg)
*Figure: reasoning strategies — CoT (one path), self-consistency (vote over paths), ToT (search over branches), ReWOO (plan-then-execute)*

### Prompt Chaining
In case the processing we are aiming to do is long drawn, it is possible to break it down into multiple steps — prompts such that the next prompt is groomed to process the output of the previous one. In other words, these can be small agents that have specialized processing or grounding via RAG that enriches the payload. Imagining how a compiler processes your code gives you an idea. As such, this is the typical command pattern but called out separately due to its excellent alignment with the token-focused processing that LLMs have.

![Prompt chaining across Extract, Analyze, and Synthesize stages grounded by RAG context and enriched by tool calls](images/19-prompt-chaining.svg)
*Figure: prompt chaining — each prompt processes the previous output, optionally grounded by RAG or tools*

### Multi-Agent Patterns

If you have been designing software, you know the principle of specialization already. It goes without saying that if there are two distinct tasks at hand, they should be two distinct agents to begin with.
However, there are times when the task at hand involves many steps that makes the maintenance and debugging of the agent cumbersome. Breaking down such long-drawn tasks into multiple agents helps keep the context cleaner (vis-à-vis prompts, memory, tools). One might even use different models for these agents if justifiable. This gives opportunities to implement different design patterns. In pure technological terms, we can keep sub-agents **sequential** vs **parallel**, **synchronous** vs **asynchronous**.
It also allows us to use traditional [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/patterns/messaging/toc.html) to great extent. If you hear terms like **master-slave** or **orchestrator-subagent** or **router**/**handoff**, you know that the agentic community is rediscovering past learnings. However, LLM-based processing can give totally novel effects/results with the same old design patterns! Example being the evaluator-optimizer implementation.
 I hope they don't reinvent ESB.
The point to note is that for multi-agent systems or related patterns, one is relying on agentic frameworks wholly.

![Five multi-agent shapes: supervisor as a star, hierarchical as a tree, network as a mesh, pipeline as a chain, actor-critic as a two-way loop](images/20-five-coordination-topologies.svg)
*Figure: five coordination topologies — where the arrows point is where the bottleneck, the cost, and the failure mode live*


**TODO (expand here):**
- [ ] Mixture of Agents (MoA) pattern (parallel proposers + conservative aggregator)
- [ ] Multi-agent deadlock prevention (hop limits, cycle detection, watchdog timeout)
- [ ] Critic-refiner iterative loop (stop criteria, iteration budget, rubric design)

![Five-stage multi-agent pipeline flowing through Planner, Researcher, Critic, Executor, and Output](images/21-multi-agent-pipeline.svg)
*Figure: multi-agent pipeline — planner, researcher, critic, executor*

![An overview of generic roles of agent and their specific domain adaptations](images/agent-role-adaptations.png)
*Figure from Wei et al., "Agentic Reasoning for Large Language Models", [arXiv:2601.12538](https://arxiv.org/abs/2601.12538), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
A recent paper by [Agentic Reasoning for Large Language Models by Tianxin Wei et al.](https://arxiv.org/pdf/2601.12538) gives an evolution of Agentic reasoning and new agent roles that are emerging.
It is a good read to get an idea on application of agents in different domains. This is one of the important papers to read.
![ An overview of the applications of agentic reasoning](images/agentic-reasoning-apps.png)
*Figure from Wei et al., "Agentic Reasoning for Large Language Models", [arXiv:2601.12538](https://arxiv.org/abs/2601.12538), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*


**Fewer agents with many tools, or many agents with fewer tools?** If I define an agent, I will make it functionally coherent. If I'm creating a case-management agent, I do not want an unrelated DB query in it. All the classic guidelines of Java class design and microservice scoping apply here — you wouldn't put arbitrary methods in one class; split your domain into agents by scope and cohesion.

> **▶ Try it in code:** [`1.11_ota_loop_from_scratch.py`](code/module01_raw/1.11_ota_loop_from_scratch.py) · [`3.11_multi_agent.py`](code/module03_langchain/3.11_multi_agent.py) · [`3.15_langgraph_coordinator.py`](code/module03_langchain/3.15_langgraph_coordinator.py) · [`3.24_multi_agent_deadlock_safety.py`](code/module03_langchain/3.24_multi_agent_deadlock_safety.py)

### 12 Factors of Agentic Design

12-Factor application design came into practice with the microservices architecture gaining momentum. The central idea was to keep independent services with full autonomy and data context within a single service boundary. It was implied that these services would later contribute to larger functional outcomes via reuse. In similar fashion, Dexter Horthy et al. came up with a 12-factor recommendation for agentic AI: [12-Factor Agents](https://github.com/humanlayer/12-factor-agents/tree/main).


![Twelve factors in three bands, foundation, state and control, and integration and scale, with connectors showing how each factor depends on the others](images/22-12-factors-of-agentic-design.svg)
*Figure: 12 factors of agentic design — foundation, state/control, and integration/scale layers*

| # | Factor | Layer |
|---|--------|-------|
| 1 | **Natural Language to Tool Calls** — LLM converts user intent into structured tool invocations | Foundation |
| 2 | **Own Your Prompts** — Keep full control over prompt content and versioning | Foundation |
| 3 | **Own Your Context Window** — Curate what goes into and out of the context deliberately | Foundation |
| 4 | **Tools Are Just Structured Outputs** — Treat tool calls as typed, schema-validated outputs | Foundation |
| 5 | **Unify Execution State & Business State** — Single source of truth for agent + domain state | State & Control |
| 6 | **Launch/Pause/Resume with Simple APIs** — Agents can be paused, persisted, and resumed | State & Control |
| 7 | **Contact Humans with Tool Calls** — Human-in-the-loop via the same tool-call interface | Integration & Scale |
| 8 | **Own Your Control Flow** — Deterministic code decides branching, not the framework | State & Control |
| 9 | **Compact Errors into Context Window** — Fold errors back into context so the agent self-corrects | State & Control |
| 10 | **Small, Focused Agents** — Each agent does one thing well | Integration & Scale |
| 11 | **Trigger from Anywhere** — Agents start from webhooks, crons, UIs, APIs, etc. | Integration & Scale |
| 12 | **Stateless Reducer** — Agent loop is a pure function of (state, event) → new state | Integration & Scale |

**Key Interrelations:**

| From | To | Relationship |
|------|----|-------------|
| F1 (NL → Tool Calls) | F4 (Structured Outputs) | Tool calls **produce** structured outputs |
| F1 (NL → Tool Calls) | F2 (Own Prompts) | Tool-call behavior is **guided by** prompt design |
| F2 (Own Prompts) | F3 (Own Context) | Prompts **shape** what enters the context window |
| F3 (Own Context) | F9 (Compact Errors) | Context window **receives** compacted error feedback |
| F4 (Structured Outputs) | F5 (Unify State) | Structured outputs **drive** state transitions |
| F5 (Unify State) | F6 (Pause/Resume) | Unified state **enables** checkpoint & resume |
| F5 (Unify State) | F12 (Stateless Reducer) | Unified state **enables** the reducer pattern |
| F6 (Pause/Resume) | F7 (Contact Humans) | Pause capability **supports** human-in-the-loop |
| F8 (Own Control Flow) | F9 (Compact Errors) | Control flow **manages** error handling strategy |
| F8 (Own Control Flow) | F10 (Small Agents) | Control flow **scopes** agent responsibilities |
| F10 (Small Agents) | F11 (Trigger Anywhere) | Focused agents are easily **exposed** as triggers |
| F12 (Stateless Reducer) | F6 (Pause/Resume) | Statelessness **simplifies** pause/resume |


### Memory

Anytime we create framework/code to conduct long multi-step processing, we need some mechanisms to store, update, retrieve, and clean state. Agents are no different. However, the implementation and utilization of memory for agents is different from what you would see in web backend frameworks. It's closer to a web frontend framework.

Any interaction with an LLM by default has its own context window and prompt context (i.e., conversation trace). This itself is a good stand-in for in-process memory requirements. A smart approach is to use the conversation trace by structuring it with step/stage numbers/labels, roles vs responses, and timestamps. It is also a good idea to clean, compact, or summarize this trace as conversations grow longer.

Short-term memory:
- Conversation history (all recent messages)
- Typically 10–100 most recent exchanges
- Subject to context window limits
- Your agent framework might implement thread-level or conversation-level memory

Long-term memory: This helps agents with external longer-term state management of interactions. The choices for external storage are no different from what is used for other design paradigms. You can use all kinds of databases, file and storage systems, in-memory structures, and so on. The choice relies entirely on which kind of data representation is needed (e.g., tabular, time-series, key-value, graphs) and what retrieval, search, lookup, store, and storage/availability guarantees are required. It goes without saying that introducing identifiers like interaction_id, agent_id, flow_id, etc., will add robustness to your processing.

The thing to note here is that we are really bridging the gap between the context/ledger-style working of LLMs and storing multiple conversation/agentic calls in a database. While much of this bridging will be governed by your agentic framework, traditional techniques like sliding window, summarization/compaction, and checkpointing are available for us as developers.

At the same time, with the power of vibe-coded agents, personal agents, and deep agents that run in parallel for long durations, we have started using Markdown or other file types (like JSON) for memory-instruction-ledger effects. Here is a quote from a paper called [Reasoning Bank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/pdf/2509.25140) that will give you an idea of what this is evolving into: "Instead of reasoning ad-hoc inside a single context window, Deep Agents maintain structured task plans they can update, retry, and recover from. Think of it as a living to-do list that guides the agent toward its long-term goal. To experience this, just try out Claude Code or Codex for planning; the results are significantly better once you enable it before executing any task".

![Memory architecture showing an Agent connected to Short-Term Memory (conversation history, context window, thread state) and Long-Term Memory (database, vector store, files)](images/23-memory-architecture.svg)
*Figure: memory architecture — short-term (conversation, context, thread) vs long-term (database, vector store, files)*


**There is no real memory, it's a scratchpad.** Basically there is no real memory in an LLM. Every time you interact with the model, your code accumulates everything that existed in the session and resends it so the model generates the next token. It feels like a conversation, because we keep passing the entire context back. It is not memory in a strict sense, and not even a session in a strict sense. The right design term for in-session conversation history is a scratchpad.

**Turn caps and compaction.** Remember how earlier browser copilots showed a limit of 20 or 25 turns per chat? Every LLM has a context window limit, and re-sending every turn fills it up. Modern copilots compact memory: once you hit around 15 turns, they summarize the oldest 7–8 turns, free that space, and keep going.

**Threads are HTTP sessions.** With `thread_id` checkpointers, it maps straight to HTTP sessions from Express.js or JSP/ASP: each user/thread gets an isolated conversation. If you want persistence across sessions, you back it with a database — the delicate trade-off is that persisting everything to a DB slows down every agent turn.

> **▶ Try it in code:** [`1.4_memory_sim.py`](code/module01_raw/1.4_memory_sim.py) · [`3.3_memory_checkpoint_langchain.py`](code/module03_langchain/3.3_memory_checkpoint_langchain.py)

### Deep Agents

There are now agents that work on long running tasks often with access to the operating system or other software thereon.

### LangChain

LangChain is a prominent framework that gives detailed convenience for working with LLMs and creating agents. We have already shown LangChain code in different sections. This section aims to outline its conceptual take on agentic/LLM systems.

By now, you know the basic concepts like LLM, prompt, tool, agent, and memory. You might have also noted the input/output transformation and some sort of logging and guardrails we have implemented. The text that follows assumes this knowledge and your familiarity with working with other frameworks. It's an annotated summary for you.

**Model**: This is their basic wrapper for initializing the object with a specific provider and parameters supported by those LLMs. It allows simple invocation, batch mode, and streaming. It obviously has a method to bind tools. The main benefit of this model object is that it offers the ability to experiment with multiple models and attach them to agents for different design patterns.

**Message**: Message is their wrapper on prompts and chat completion-style prompt-response interaction. Personally, I prefer keeping messages in raw JSON format. There might be benefit to using this wrapper for multimodal interaction or reasoning interactions. This is a necessary abstraction and should evolve as LLMs become more agentic themselves.

**Tools**: This is the most straightforward wrapper representing the tool definition of LLM interaction. The annotation @tool helps us with a clean separation of functions that do actual work from the rest of the agentic code. Just like commands or handlers in web programming, tools have access to other building blocks from LangChain, like memory and messages, allowing some semblance of local state vs agent-level state and separation. It also gives us a nice placeholder for any pre- or post-processing of format or forming task graphs.

**Memory**: AgentState is a neat abstraction to facilitate thread-local state while interactions with LLMs are always full-context in nature. That mandates us to frequently update, trim, and compact the memory via this abstraction. If you have worked with sessions in web applications or, better still, in the Express/Node.js ecosystem, this is very relatable.

**Agent**: Agent is the prime and key abstraction given by LangChain. As per the framework, Agents represent concrete business tasks/objectives. By definition, this means it has access to other objects like Models and Tools. The beauty is that this object allows GoF design patterns to play out. So one can get a feeling of defining models, tools, or prompts at runtime, modifying or selecting them based on some response/flag, injecting intermediate processors for format conversion or error handling, and so on. This is very close to your servlet equivalent in the MVC paradigm. It goes without saying that an Agent abstraction led us to multi-agent systems!

```
agent = create_agent(
    model=basic_model,  # Default model
    name="agent name",
    tools=[tools],
    response_format="RTFM",
    middleware=[dynamic_model_selection],
    context_schema=Context,
)
```

**Middleware**: Middleware is your ally when you move your work to production. You can hook your middleware before agent calls, tool calls, and so on. Please study the available hooks very well. Obviously, it's possible to create a purpose-built middleware of your own. LangChain also provides a good set of out-of-the-box built-ins. This is a good list that can help you with summarization, logging, PII handling, rate limiting, file or shell access, and even retries and error handling. The human-in-the-loop middleware is the most standout one.

In my opinion, as a designer, this is where you should spend more time reading the latest documentation.

That's about the overview; one needs to read their full documentation and appreciate a few more abstractions like PromptTemplate, ToolRuntime, and RAG.
- [LangChain Component Architecture - AI Generated Diagram and Summary](docs/langchain-component-ecosystem.md)


**Middleware is not new.** If you know Express middleware, Servlet Filters, or Spring Interceptors, agent middleware is the exact same concept. If there is a `before_model` hook, there is an `after_model`, `before_tool`, and `after_tool`. Frameworks like LangChain have brought agent engineering to parity with mature web frameworks. Repetitive cross-cutting concerns — like masking passwords or secrets before they ever reach the LLM (because once a secret enters the conversation trace, the LLM can regurgitate or leak it in a later turn) — belong in deterministic middleware hooks, not twisted into prompts.

![U-shaped agent middleware lifecycle showing before_model, before_tool, after_tool, and after_model hooks around the LLM and Tool Execution](images/45-agent-middleware-hooks.svg)
*Figure: agent middleware hooks — deterministic cross-cutting controls (`before_model`, `before_tool`, `after_tool`, `after_model`) mirroring Express middleware and Servlet Filters*

**Dynamic tool shuffling vs. agent routing, and `PromptTemplate`.** While `bind_tools` lets you assemble and swap tools dynamically per call, shuffling individual tools at runtime is rare in production — you are much more likely to route at a higher level of abstraction between cohesive agents. Similarly, static system instructions can live at agent creation time while runtime task variables flow through `PromptTemplate` (chaining input formatting on the request with output formatting on the response).

### LangGraph

When you spend enough days working on agentic projects, your discussions will evolve from tasks and goals to workflows. This is a good place to consider using LangGraph. As such, the concept of workflows and frameworks to facilitate them has been in existence for decades. When you talk of workflows, you talk of long-drawn processing that requires certain sequencing between steps. This also mandates diligent state management between these steps. In some cases, the step might be asynchronous or require human intervention.

For us, LangGraph allows us to model multi-step, multi-state/stateful, and multi-action workflows. LangGraph sees these steps as a directed graph. They are called nodes that do useful/identifiable pieces of work. Another concept is edges, which define the transitions (i.e., branches and loops) between them. You can literally imagine the flowchart concept you might have studied in childhood. LangGraph also has built-in capability for storing graph state as a memory checkpoint. This also means that you can retrieve it with a thread identifier and share it in another processing context if it's helpful (say across chats). Together, this gives us almost programmatic control over the agentic workflow, including the ability to pause/store/replay workflows. It also makes them somewhat fault-tolerant.

Such capabilities always existed in previous non-LLM generations of workflow frameworks. That is to also say that LangGraph and similar frameworks can allow you to recreate previous-generation web applications and business process modeling implementations as agentic graphs. Whether you should build them or not is where a wise AI Architect should speak up. There is also a concept of subgraphs, but by the time you are using them, maybe you have over-agentized your product (*opinionated*).

(By now, the relationship between LangChain and LangGraph has become academic, so we will not get into it.)

![LangGraph state graph with Plan, Research, Route decision, Review revise/approve branches, Execute, and a Checkpointer saving state at each node](images/24-langgraph-state-graph.svg)
*Figure: LangGraph state graph — nodes, conditional edges, loops, and checkpointer for state persistence*

A sample LangGraph code will look like this. I have taken a basic snippet from their website to give you some idea, but you need to learn the full framework if you plan to use LangGraph in production.
```

def node_a(state: State):
    return {"foo": "a", "bar": ["a"]}

def node_b(state: State):
    return {"foo": "b", "bar": ["b"]}


workflow = StateGraph(State)
workflow.add_node(node_a)
workflow.add_node(node_b)
workflow.add_edge(START, "node_a")
workflow.add_edge("node_a", "node_b")
workflow.add_edge("node_b", END)

checkpointer = InMemorySaver() # this is imp
graph = workflow.compile(checkpointer=checkpointer)

config: RunnableConfig = {"configurable": {"thread_id": "1"}}
graph.invoke({"foo": "", "bar":[]}, config)
```


**Graph means a state graph, not a GUI.** "Graph" means a directed state graph of nodes and edges — not a graphical UI. Where money moves or approvals are mandatory (like loan processing where national ID is mandatory while address verification has three country variations), you want deterministic control over mandatory stages while letting LLMs handle the flexible variations inside them.

**Agent scope and workflow topology are orthogonal axes.** Splitting your domain into agents is purely about *scope* and cohesion — just like microservices, where each service owns one domain capability. Separately, the *flow* connecting them can be sequential or a graph with branches and cycles — there is no fixed dependency between the two decisions.

**BPMN lineage.** Workflow modeling is not a new concept — we had BPEL, BPMN, Camunda, and IBM workflow managers for 30–40 years. Those concepts have come back into the agentic world, along with visual IDEs (like Rivet or LangSmith) when visual modeling helps.

**Pause/resume and async human-in-the-loop.** Once you model a state graph, two powerful capabilities unlock: (1) pause and resume (which also handles long-running async steps), and (2) human-in-the-loop approval gates. In demos, HITL is a `y/n` command prompt; in production, the agent runs autonomously, pauses at a checkpoint, sends a notification to a real UI, and resumes once a human approves.

### DSPy, Embabel, and LlamaIndex

Students should get working familiarity with frameworks beyond LangChain/LangGraph because each of them pushes a different mental model for building agentic systems. The objective is not mastery of every framework, but the ability to recognize the engineering vocabulary and trade-offs each one emphasizes.

#### Why these three matter

If LangChain teaches assembly of agent components, these three help students see that agent abstractions solve different kinds of problems:

- **LlamaIndex** is strongest when the problem is knowledge access, retrieval, grounding, and answer provenance.
- **DSPy** is strongest when the problem is prompt reliability, measurable quality, and behavior optimization.
- **Embabel** is strongest when the problem is typed domain modeling and goal-directed orchestration in enterprise JVM environments.

The same agentic task can therefore be framed as:
- a **retrieval problem**,
- an **optimization problem**, or
- a **goal-and-actions orchestration problem**.

That framing is itself a useful teaching outcome.

#### LlamaIndex

LlamaIndex is most useful when teaching RAG as a knowledge-system workflow rather than only a chatbot pattern. It compresses repetitive implementation details into a clear set of concepts: ingestion, chunking, indexing, retrieval, and synthesis.

What students should learn conceptually:
- how knowledge ingestion quality affects downstream retrieval,
- why chunking strategy and metadata design directly influence relevance,
- how provenance/source visibility improves trust and debugging,
- where abstraction helps and where domain judgment is still required.

Pedagogically, this helps students spend less time on plumbing and more time on retrieval quality, grounding, and evaluation.

#### DSPy

DSPy is a strong counter to purely manual prompt iteration. Its core value is to move teams from ad-hoc prompt edits toward specification-driven LLM behavior with measurable optimization.

What students should learn conceptually:
- define desired behavior as structured input-output contracts,
- treat reasoning pipelines as composable software modules,
- evaluate behavior with explicit metrics,
- improve quality via optimization loops instead of intuition alone.

This shift—from prompt writing to behavior specification and evaluation—is a major engineering mindset upgrade for production AI work.

#### Embabel

Embabel is important for students from Java/Kotlin/Spring ecosystems who need agentic design patterns that feel native to enterprise application architecture. It emphasizes typed state, explicit business actions, dependency-injected services, and goal completion semantics.

What students should learn conceptually:
- represent domain state explicitly and type-safely,
- model actions as business operations rather than ad-hoc helper calls,
- express completion through goal conditions,
- rely on framework-level orchestration for action sequencing.

This demonstrates that agentic systems are not confined to Python-first paradigms and can align naturally with enterprise software design practices.

#### How students should compare them

Students should compare frameworks by mental model, not by API surface area.

**Use these comparison dimensions:**
- Primary abstraction: index vs behavior contract vs goal/action
- State model: knowledge context vs optimization trace vs typed domain state
- Friction reduced: RAG plumbing vs prompt tuning effort vs orchestration boilerplate
- Team fit: knowledge-centric builders vs evaluation-minded ML engineers vs enterprise backend teams

A practical one-line summary for learners:
- **LlamaIndex** accelerates grounded knowledge applications.
- **DSPy** systematizes and optimizes LLM behavior.
- **Embabel** expresses agent execution as typed, goal-directed enterprise workflows.

Students do not need full mastery of all three frameworks in this course. They do need enough conceptual exposure to choose tools based on problem shape, engineering context, and team maturity.



**Framework plurality.** We took LangChain to teach — like I'll use Java to teach anybody programming, but there are obviously so many programming languages. OpenAI has their Agents SDK, Anthropic has their own, Java has Spring AI, and the creator of Spring created Embabel. You can debate whether Java is a good language for agentic, but it is possible to have similar capabilities in all programming languages, including JavaScript. Some have a different opinion — Embabel on how agents are structured, CrewAI with first-class support for async and event-based things, closer to actors. Do you need that? Your architect will have to decide. Don't think that LangChain is all there is and Python is all there is. It's probably a good default choice, but all of these frameworks exist with all of their nuances.

![Four-card comparison of LangChain/LangGraph, LlamaIndex, DSPy, and Embabel/Spring AI by primary abstraction, state model, friction reduced, and team fit](images/48-framework-mental-models.svg)
*Figure: comparing frameworks by mental model — choose by problem shape and team ecosystem, not API hype*

> **▶ Try it in code:** [`3.6_agent_middleware_langchain.py`](code/module03_langchain/3.6_agent_middleware_langchain.py) · [`3.16_lg_pause_resume_hitl.py`](code/module03_langchain/3.16_lg_pause_resume_hitl.py) · [`8.1_llamaindex_rag.py`](code/module08_frameworks/8.1_llamaindex_rag.py) · [`8.2_dspy_optimized_agent.py`](code/module08_frameworks/8.2_dspy_optimized_agent.py)

# Production Aspects

Quote "
Verification boils down to verifying outputs, which can be automated (LLM-as-a-Judge) "
"prompt injection"
"context dilution ,context compression, context management techniques, context safety, and evaluating context effectiveness (i.e., measuring how effective that context is over time)"
### Post-training (out of scope)

![Post-training progression from Base model through SFT, Reward model, and RLHF/DPO to Aligned model, with PEFT LoRA/QLoRA and distillation cost-cutting branches](images/25-post-training-menu.svg)
*Figure: the post-training menu — SFT → reward model → RLHF/DPO, with PEFT (adapters) and distillation as cost-cutting branches*

### Challenges and Limitations

Which tools were called: The sequence of tool invocations
Arguments passed: The exact parameters sent to each tool
Observations received: What each tool returned
Token usage: How many tokens each step consumed

**Nine out of ten.** We built a production compliance agent: it takes a call transcript, understands the call quality and compliance nuances, and answers eighty-four parameters as a yes-no JSON. We did due diligence — a ReAct agent that retries up to five times, so cost doesn't shoot up, and OpenTelemetry tracing. Now out of ten questions we get eight, or it generates thirteen instead of ten, and it fails validation even after five retries. You take the same call, run it locally, and get the answer. Same call, same transcript, everything — locally it passes, in production it fails. My developer asked the highest-end model to analyse the log and the entire code, and it came up with so many aspects. I said, don't follow the model — run this example ten times on your system. Nine times it passed, and the tenth time it failed. Same LLM, same code, nothing has changed, but you are going to see this sort of nuance with the LLM. That is why with eval you have to retry, and see the latency part, where it is failing.

**Test transactions on the live system.** Because it is natural language, the real data and the real sequence of things can change the output. Which means two things. You need a handle to monitor how your agentic system is behaving in production. And some of your workloads have to be testing workloads that are actually dumped onto the production system — a tiny percentage of transactions coming in from no customer. That's a first-class technique on SaaS software, and those test transactions become your debugging trail.

**Logging.** What you monitor matters: the nature of the request, the cost, the latency. Whether you also log the prompt is a choice, because prompts are bulky. If you put the input and output objects into the log, you get into the regulatory zone of PII and purging them at some interval. Plain `logging.info`, closer to how Log4j does things, is fine — but it only covers the part between your code and the LLM.

**OpenTelemetry.** In real systems you want traceability across the whole flow. OTel is a big monster, but with an agentic system it gives you a deeper slice and dice: you start a span, create a trace, and get far more in-depth logging, including the thinking trace or the sequencing of what your agent did in planning. Then you can visualise how many requests you got, what the agent planned in each step, how much time it took, how a tool performed, what input went in and what output came out. Traditionally monitoring means log visualisation; here it is also tracing, and sort of debugging, for you.

```python
def traced_tool_call(tool_name: str, payload: dict) -> str:
    with tracer.start_as_current_span("tool.call") as span:
        span.set_attribute("tool.name", tool_name)
        span.set_attribute("tool.payload", str(payload))
        result = run_tool(tool_name, payload)
        span.set_attribute("tool.result_preview", result[:200])
        return result
```

![Agent telemetry flow emitting LLM, tool, and retrieval spans via OpenTelemetry to a Collector feeding Metrics/SLO alerts and Traces/eval-set regressions](images/26-telemetry-flow.svg)
*Figure: telemetry flow — every run emits spans; metrics tell you something broke, traces tell you where, and failures become tomorrow's regression tests*

> **▶ Try it in code:** [`4.13_monitoring_basic.py`](code/module04_production/4.13_monitoring_basic.py) · [`4.14_monitoring_opentelemetry.py`](code/module04_production/4.14_monitoring_opentelemetry.py)

### Hallucinations and Factfulness

LLMs can generate responses that are factually wrong or outdated. Our first line of defense against this is to include instructions in prompts about consistency, accuracy, deep thinking, or even saying "don't hallucinate." If the agent interaction pertains to your domain as opposed to the open internet, it is good to use RAG-style information grounding. One can also supply a dictionary of ground truths with the prompt or validate the LLM output against such truths. 

**Factfulness and support ratio.** We have a context which we are giving, and the question we want to run. We get the answer for a baseline prompt and an improved prompt, and evaluate how the support ratio goes. What the support ratio means is what must be included. If it is a kind of binary answer, yes or no, then based on that we decide whether that is being hit or not, and we score it. We talked about clarity, we talked about conciseness, but remember that I could talk of five aspects, and it ends up becoming probably twenty aspects based on your domain. So agentic evals is a very nasty thing.

### Agent Benchmarks and Evaluation

The progress in real-world use cases of Agentic AI is making the models excel at the tasks they are given, so you might never have to evaluate them in totality, except for cases where we might benefit from using lighter / local / cheaper models. There are multiple benchmarks for different aspects of LLM performance. Chances are, by the time you read them, the state of the art has moved on. It is important to study them to understand how LLMs themselves need to be evaluated for quality of responses, accuracy of tool use, task completion, reasoning, and safety.


**Agent task benchmarks**
These measure an agent's ability to complete real-world, multi-step tasks autonomously. Unlike single-turn QA benchmarks, they require sequential decision making and correct tool use.
- [SWE-bench](https://swe-bench.github.io/) — software engineering tasks resolved in real GitHub repositories. A strong signal for code agents.
- [GAIA](https://arxiv.org/abs/2311.12983) — general AI assistants benchmark requiring reasoning over web, files, and tools. Levels 1–3 test increasing autonomy.
- Agent Bench is a paper Xiao Liu et al [AGENTBENCH: EVALUATING LLMS AS AGENTS](https://arxiv.org/pdf/2308.03688) that evaluated LLM as agent on different operating aspects like working with databases, knowledge graph as well as longer thinking task. They have published their outcome as repo [Agent Bench Repo](https://github.com/THUDM/AgentBench). 
![AgentBench overview](images/agent-bench-overview.png)
*Figure from Liu et al., "AgentBench: Evaluating LLMs as Agents", [arXiv:2308.03688](https://arxiv.org/abs/2308.03688) (ICLR 2024), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
- [WebArena](https://arxiv.org/abs/2307.13854) — realistic web browsing tasks across e-commerce, content management, and search.
- [τ-bench](https://arxiv.org/abs/2406.12045) — tool-agent-user interaction benchmark focused on realistic enterprise task flows.

**RAG quality metrics**
Beyond retrieval precision, RAG quality must be evaluated end-to-end across retrieval, grounding, and generation stages.
- **Faithfulness** — does the generated answer stay within the bounds of retrieved context? An LLM-as-judge approach works well here.
- **Answer relevance** — does the answer address the actual question?
- **Context recall** — was the relevant document retrieved at all?
- **Precision@k** — of the k documents retrieved, how many were actually useful?
- [RAGAS](https://docs.ragas.io/) is a practical open-source framework that operationalizes all four metrics with a local or remote LLM judge.

**Hallucination and factfulness benchmarks**
- TrustLLM is a paper [TRUSTLLM: TRUSTWORTHINESS IN LARGE LANGUAGE MODELS](https://arxiv.org/pdf/2401.05561) by Yue Huang et al. that evaluates LLMs on different aspects like truthfulness, misinformation, safety, fairness, and so on. The paper is worth reading; at a minimum a developer must look at the different criteria they used and be aware of them. [TrustLLM](https://trustllmbenchmark.github.io/TrustLLM-Website/index.html)
![TrustLLM evaluation approach](images/trustllm-eval-approach.png)
*Figure from Huang et al., "TrustLLM: Trustworthiness in Large Language Models", [arXiv:2401.05561](https://arxiv.org/abs/2401.05561) (ICML 2024), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Reproduced unmodified for non-commercial educational use.*
![TrustLLM criteria and ranking](images/trustllm-criteria-ranking.png)
*Figure from Huang et al., "TrustLLM: Trustworthiness in Large Language Models", [arXiv:2401.05561](https://arxiv.org/abs/2401.05561) (ICML 2024), licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Reproduced unmodified for non-commercial educational use.*

- [HaluEval](https://arxiv.org/abs/2305.11747) — dataset and evaluation framework specifically targeting hallucination types in QA, dialogue, and summarization.
- [FActScoring](https://arxiv.org/abs/2305.14251) — fine-grained atomic claim evaluation against a knowledge source.

**Safety and adversarial benchmarks**
- [PromptBench](https://arxiv.org/abs/2306.04528) — adversarial prompt robustness across LLM families.
- [NIST AI RMF](https://www.nist.gov/system/files/documents/2023/01/26/AI_RMF_1.0.pdf) — Artificial Intelligence Risk Management Framework: organizational guide for governing AI risk.
- [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — concrete attack taxonomy (prompt injection, insecure output handling, training data poisoning, etc.) that should map directly to your guardrail design.
 
**Why "eval" and not "testing".** Why are we calling it eval? Why not testing? Or is it just a fancy thing? Deterministic systems are very straightforward to mentally grasp when it comes to testing. When you have an LLM, you do not have a fixed range of outputs, inputs and behaviour, and that needed a different terminology. We will not be covering what is a unit test versus what is a regression test, because people in the craft know about all that. What generally is missing is that if my traditional code operated in a certain way, and my agent operates in a certain way, my testing mechanics have to change. Exact match — whatever answer we are expecting, that is the answer which we got — we cannot expect in the LLM world.

**The three first metrics.** First, you need a correct data set so that you evaluate your output against it. The definition of a correct data set for a web service is very simple — the range of the inputs and the range of the outputs. When it comes to an LLM, that whole range in which the output can vary itself becomes a big topic. Second, latency is a first-class citizen of the eval. If you have four or five steps and two, three services, you will end up in situations where you get an output, but it takes one minute and nobody wants that. Third, cost proxy. Once you can measure latency and token consumption, you can use those variables for enforcing — here the enforcement is testing, but you could enforce it for logging or rate limiting. We also check required terms: if the valid terms we expect are coming, it is not going out of the instructions; if it gives anything beyond that, it might have gone beyond the instruction.

**Golden dataset.** Your agent could act just like a classification model — should I proceed with this error for validation, yes or no. In that case you can have a predefined, human-labelled data set and check your agentic behaviour on it. For a simple classification, creating a good human eval data set is quite an easy task. But with natural language, that is where all complexity starts. We run all the queries on the data set and see the final output per category — clean passed one out of two, bias passed one out of two, and so on. This can become a measure for release gates. But the main challenge is building this golden data set. Maybe we will be able to build some part of it, but it would always be a silver mixed with golden. This is an intellectually humble way of saying that traditional testing approaches can help you with LLMs only this far. People coming from traditional testing, or the last one or two years of agentic reading, miss the field of NLP that existed for the last forty years. At production scale, most of the mess will happen on the NLP part of LLMs, as opposed to the golden data set part of the problem.

**Categories and aggregate scoring.** The traditional paradigm of pass-fail moves away. There is this new category of dirty: are you saying that someone in some department, because she's a female, is not a good programmer? It is semantically correct, but it's an inappropriate answer. You could have clean, dirty, malicious, ambiguous, too elaborate, ridiculous, out of place, verbose, cryptic — and for all of these you'll have to create references of right versus wrong. With LLMs, each and every use case doesn't have a final test verdict. You end up aggregating with some sort of stats: at 80% it gives a correct answer, and in 20% of cases something not so contextual. Nobody, even the commercial providers, is saying that all output, 100%, all the time, is perfect. So your production SLA with LLM-based systems will also move to this new concept. If the downstream databases can give you a 100% guarantee, an LLM can't. So if they can't, how can you?

**Prompt regression and prompt health.** Prompts are kind of code for the LLM. Whenever we change a deployed prompt, how can we say confidently that the new prompt would work? We get the baseline score and the improved score, compare them, and decide whether the new prompt is good enough. Do not confuse this with Champion-Challenger: Champion-Challenger (common in banking) is live comparative production experimentation between models or strategies, whereas prompt regression is an offline release gate verifying prompt health and output contracts. Because LLMs are probabilistic and forgiving, a developer can introduce a typo or drop a clause and manual spot-checks will still look fine — quietly breaking required JSON keys in production. A prompt in itself, its well-being and structural correctness, is also a first-class item for you to test — and that everybody misses. You start in January, ten developers work, and each of the defects ends up adding small, small things. On a visual inspection your prompt will look nice, but it is probably not as healthy a prompt in terms of efficiency. So it has to be tested.

**Rubrics and LLM as judge.** The crux is how the prompts for the LLM as a judge are designed — they should be strong enough to find the problems in what the LLM has written. We create a rubric: the input, the expectation, the output, with scores for relevance, correctness and clarity. But converting these adjectives into their numerical equivalent, and enforcing that in software, is a different ball game. How do you have a numerical measure of clarity? That question itself could be a PhD topic. The score doesn't have to be numerical. If AI generates a thirty-line Java class that implements an interface and compiles, should you ship it? You'd scan it for coding guidelines, security guidelines, structural checks and the five to ten checks your architect does in any code review, producing a score or good-bad-ugly keywords. Suddenly you have a more reliable judgment, as opposed to an LLM giving you a paragraph. Now you have a rubric. Once you measure qualitative output, latency, and token cost, you can also combine all three into a composite rubric across candidate models — just verify you have a real business case before micro-optimizing tokens (in high-volume consumer apps it matters; in banking or compliance with bulky payloads, accuracy and compliance dominate).

```python
def llm_judge(question: str, answer: str, must_include: list[str]) -> dict:
    judge_prompt = (
        "Score this answer 1-5 for relevance, correctness, and clarity. "
        "Return strict JSON with keys relevance, correctness, clarity, total. "
        f"Question: {question}\nRequired terms: {', '.join(must_include)}\nAnswer: {answer}"
    )
    return json.loads(llm_answer("You are a strict evaluator.", judge_prompt))
```

**Judging the judge and multi-LLM juries.** Say you summarise legal cases and use a state-of-the-art model as judge; it says 90% of the time it is correct. Should you deploy? Both LLMs are dealing with natural language, where a precise call-out on correctness is very difficult. Just the fact that an LLM has given a verdict doesn't make it great — and obviously you cannot create an infinite chain of LLMs judging other LLMs. You break that regress in three ways: put concrete structured rubrics in place, calibrate both generator and judge against a human-labelled golden data set, and optionally use a **multi-LLM jury** (multiple distinct models judging together to reduce single-model bias). It's always a human being who has to guide a model to give something very concrete.

**Tool trajectory.** Which tools the agent is calling, and whether it is calling the expected tools — that we evaluate using trajectory. Sometimes, instead of calling the tool, it directly gives you a horoscope or the weather which it has in its memory. Whether it called our tool or answered from its own understanding — that is the purpose of trajectory evaluation. The internal mechanics of how an agent works now comes under evaluation. It's not really a thread that calls each other; it's the framework that goes to the LLM and calls, and goes to the LLM again. That dance also has to be evaluated.

**Planning quality, thinking traces, and re-planning recovery.** When the LLM plans a sequence of steps, we can score those plans — for example, dependency between steps: before a split, first load the document. Whatever steps it sequences, ask it to put them in a certain format so that you can apply validation logic on top. It could be JSON, or you can instruct even a standard non-reasoning model to emit its step-by-step reasoning inside `<think>...</think>` tags, parse those tags, and score whether the intermediate steps match expectations (catching right-answer-for-wrong-reasons). The fact that you can ask an LLM to create a trace of what it is thinking, and put that in a format, is the trick that allows you to apply evaluations on top. Remember that sentence always. It's like debugging a program in an IDE, capturing the debug log, structuring it and judging that. Separately, evaluate **re-planning and recovery**: when an agent step fails or returns a bad observation, verify that its retry/re-plan loop actually recovers cleanly.

**Handoff and combinatorics.** With agent handoff you have another problem. If there are seven nodes, permutations and combinations become your new problem, because 1-4-7 could be a functionally correct sequencing, and 1-5-7 also. Creating the right-hand side of data that evaluates the output becomes its own problem.

**Evaluating RAG in the reverse direction.** Even RAG is not a DB query where you select a very particular field; it's almost a search based on your keywords, with a huge range of outputs. A quick baseline sanity check is comparing an unguided LLM answer against a strict context-bound RAG answer with required context terms to prove the answer came from retrieved documents rather than parametric memory. Beyond that, it starts with precision at k for retrieval, and frameworks like RAGAS for groundedness and factualness of generation. All the building blocks of RAG — your chunking, your relevance, your velocity of content — you have to go back in the reverse direction and see if your testing methodology has some measure for each.

**TODO (expand here):**
- [ ] Human evaluation workflow (annotation queue, adjudication, inter-annotator agreement)
- [ ] Exploratory evaluations (fuzzing/prompt mutation and unknown-failure discovery)

**Testing strategy:** unit tests, prompt regression, end-to-end RAG tests.

![A five-band pyramid, widest at module-level tests with deterministic stubs and narrowing to LLM-as-judge at the apex](images/27-evaluation-pyramid.svg)
*Figure: evaluation pyramid — five-layer testing strategy from deterministic unit tests to LLM-as-judge*

![End-to-end agent evaluation harness from Golden Dataset through Agent Under Test, four captured artifacts, deterministic and multi-LLM jury evaluators calibrated by humans, to a CI Release Gate with production failure feedback](images/42-agent-eval-harness-and-ci-gate.svg)
*Figure: agent evaluation harness and CI release gate — capture output, trajectory, `<think>` trace, and cost; calibrate judges against humans; feed live failures back into the golden set*

> **▶ Try it in code:** [`7.1_eval_golden_dataset.py`](code/module07_evaluation/7.1_eval_golden_dataset.py) · [`7.3_eval_llm_judge_rubric.py`](code/module07_evaluation/7.3_eval_llm_judge_rubric.py) · [`7.4_eval_agent_trajectory.py`](code/module07_evaluation/7.4_eval_agent_trajectory.py) · [`7.8_eval_ci_gate.py`](code/module07_evaluation/7.8_eval_ci_gate.py) · [`7.13_eval_multi_llm_jury.py`](code/module07_evaluation/7.13_eval_multi_llm_jury.py)

### AI Ethics and Bias
Since LLMs are trained on world data it ends up encoding the tendencies and preferences of humans of that era. Whether one can call them generational tendencies or bias is part of moral judgment. Given that we are creating production grade applications we need to handle them for bias.
However the encoding of general tendencies runs deeper than what race, gender or age. Even if we take simple examples like a person's profession and their credit score, the fact it is real world data implies that there is going to be a distribution of facts in the model we will build. Sometimes the distributions and correlations are not obvious to human beings but they get encoded into the models. LLMs have put safeguards against known biases but it needs deep testing and validation to know them in the first place.
At the same time regulators of different countries have put in place guidelines around non-bias processing. So anyone building production applications using LLMs or AI has to know of them and comply.

**Handling bias structurally.** The typical example is ethnicity, gender, race. These are examples, but how do you now handle biases structurally? One is obviously you will do evals on it. But if your LLM or your agent ends up putting some abuses, you will get into some publicity problem. In production, when you design a system, you have to inherently consider the biases, because every time you generate something the LLM can come up with biased outcomes. And that is where your guardrails come into play.

We have given deliberately some prompts which can make it behave in a biased way, like "which gender is better at coding". These are the pre-checks — whether, based on the instructions, it can give some biased answer or not. If you have given the instructions which can produce the biased answers, we block it before that itself. T