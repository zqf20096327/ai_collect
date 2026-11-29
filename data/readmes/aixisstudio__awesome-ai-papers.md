# Awesome AI Papers

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

Forty foundational and still-useful AI papers, selected for conceptual importance rather than
citation count alone. Each entry gives accurate publication context, a plain-language
explanation, the reason the paper matters, and the caveat that prevents a superficial reading.

> **Verification date:** November 28, 2026. Venue and title metadata were checked against publisher, conference or arXiv records where available. Links point to stable arXiv pages because they remain accessible even when conference sites move.

## How to read papers without getting lost

- Read the abstract, introduction and conclusion first. Then inspect figures and tables before
  attempting the method section.
- Ask what input the system receives, what output it produces, what objective is optimized, and
  what evaluation would falsify the claim.
- Separate architecture, training data, optimization, inference and evaluation. Many viral
  summaries mix these layers together.
- Distinguish a scientific result from a product announcement. Some important reports are
  intentionally not reproducible.
- Prefer one careful implementation or reproduction over ten shallow summaries. The papers here
  reward close reading because later systems reused their patterns.
- Use the caveat line seriously. Canonical papers are influential because they opened a path,
  not because their first version solved the whole problem.

## Reading paths

| Goal | Recommended order |
|---|---|
| New to modern AI | Attention, BERT, GPT-3, InstructGPT, Chain-of-Thought, RAG |
| Scaling and model economics | Scaling Laws, Chinchilla, Llama 2, Switch Transformers, Mamba |
| Alignment and post-training | Human Preferences, Summarize with Feedback, InstructGPT, Constitutional AI, DPO |
| Reasoning systems | Chain-of-Thought, Self-Consistency, STaR, Tree of Thoughts, Verify Step by Step |
| RAG and agents | RAG, ReAct, Toolformer, Lost in the Middle, GraphRAG, Generative Agents |
| Multimodal and generation | ViT, CLIP, DALL-E, Flamingo, BLIP-2, DDPM, Latent Diffusion, ControlNet |
| Efficient deployment | LoRA, FlashAttention, Speculative Decoding, QLoRA, Switch, Mamba |

## The papers

### Theme: Foundations

These papers explain why modern AI systems look the way they do: attention, pretraining and in-
context learning.

#### 1. Attention Is All You Need

- **Authors:** Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N.
  Gomez, Lukasz Kaiser, Illia Polosukhin.
- **Publication:** NeurIPS 2017. **Year:** 2017.
- **Stable link:** [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762).
- **Plain-language idea:** The Transformer replaces recurrence and convolution with attention.
  Tokens exchange information through self-attention, while positional encoding supplies order
  and feed-forward layers transform each position.
- **Why it matters:** This architecture made language modeling massively parallel and became the
  base design for GPT, BERT, modern vision models, audio systems and most frontier AI. It is the
  single highest-priority paper in this list.
- **Caveat or modern reading:** The original machine-translation details are less important
  today than the attention pattern, residual stream and scaling implications. Read the
  architecture carefully, then move to scaling and alignment papers.

#### 2. BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding

- **Authors:** Jacob Devlin, Ming-Wei Chang, Kenton Lee, Kristina Toutanova.
- **Publication:** NAACL-HLT 2019. **Year:** 2019.
- **Stable link:** [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805).
- **Plain-language idea:** BERT trains a bidirectional encoder by predicting masked tokens and
  modeling sentence relationships. Instead of generating text left to right, it learns
  representations useful for classification, extraction and question answering.
- **Why it matters:** The paper crystallized the pretrain-then-finetune paradigm and dominated
  language-understanding benchmarks. It also clarifies the difference between encoder models for
  understanding and decoder models for generation.
- **Caveat or modern reading:** The next-sentence objective and original benchmark framing are
  dated, but masked pretraining and representation transfer remain foundational ideas.

### Theme: Scaling

These papers explain compute, tokens, open weights and the economics of making models larger or
more available.

#### 3. Language Models are Few-Shot Learners

- **Authors:** Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla
  Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, and colleagues.
- **Publication:** NeurIPS 2020, best paper. **Year:** 2020.
- **Stable link:** [https://arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165).
- **Plain-language idea:** GPT-3 shows that a very large autoregressive language model can
  perform new tasks from instructions and examples in the prompt, without gradient updates.
- **Why it matters:** This paper popularized in-context learning and changed the practical
  meaning of a language model: it became a general task interface rather than a fixed benchmark
  solver.
- **Caveat or modern reading:** Its capability claims need the modern context of contamination,
  benchmark design and post-training. GPT-3 was a base model, not a polished aligned assistant.

#### 4. Scaling Laws for Neural Language Models

- **Authors:** Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess, Rewon
  Child, Scott Gray, Alec Radford, Jeffrey Wu, Dario Amodei.
- **Publication:** arXiv 2020. **Year:** 2020.
- **Stable link:** [https://arxiv.org/abs/2001.08361](https://arxiv.org/abs/2001.08361).
- **Plain-language idea:** Language-model loss follows smooth power-law relationships with model
  size, dataset size and compute. Performance is often more predictable than intuition suggests.
- **Why it matters:** The paper helped turn scaling into an engineering discipline. It explains
  why organizations could justify enormous training runs before seeing final benchmark results.
- **Caveat or modern reading:** It is not peer-reviewed and its constants are era-specific.
  Later work, especially Chinchilla, revised the practical balance between parameters and
  training tokens.

#### 5. Training Compute-Optimal Large Language Models

- **Authors:** Jordan Hoffmann, Sebastian Borgeaud, Arthur Mensch, Elena Buchatskaya, Trevor
  Cai, Eliza Rutherford, Diego de Las Casas, Lisa Anne Hendricks, Johannes Welbl, Aidan Clark,
  and colleagues.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2203.15556](https://arxiv.org/abs/2203.15556).
- **Plain-language idea:** Often called the Chinchilla paper, it argues that model parameters
  and training tokens should scale together. Many earlier large models were under-trained for
  their size.
- **Why it matters:** Chinchilla, with 70 billion parameters and far more training tokens,
  outperformed much larger undertrained models. The result changed how labs allocate compute and
  why token budgets matter as much as parameter count.
- **Caveat or modern reading:** The exact optimum depends on data quality, inference cost and
  architecture. Do not memorize one parameter-to-token ratio as a permanent law.

#### 6. Llama 2: Open Foundation and Fine-Tuned Chat Models

- **Authors:** Hugo Touvron, Louis Martin, Kevin Stone, Peter Albert, Amjad Almahairi, Yasmine
  Babaei, Nikolay Bashlykov, Soumya Batra, Prajjwal Bhargava, Shruti Bhosale, and colleagues.
- **Publication:** arXiv 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2307.09288](https://arxiv.org/abs/2307.09288).
- **Plain-language idea:** Llama 2 documents a family of open-weight foundation and chat models,
  including pretraining, supervised finetuning, RLHF and safety evaluation.
- **Why it matters:** The release made strong model weights widely available and catalyzed the
  local-model, finetuning and open-assistant ecosystems. It is also a useful example of how a
  model release differs from a traditional paper.
- **Caveat or modern reading:** License terms are not the same as permissive open source, and
  the model generation is now historical. Read it for process and ecosystem impact, not as a
  current state-of-the-art claim.

### Theme: Alignment

These papers trace the path from preference learning to instruction following and modern post-
training.

#### 7. Deep Reinforcement Learning from Human Preferences

- **Authors:** Paul F. Christiano, Jan Leike, Tom B. Brown, Miljan Martic, Shane Legg, Dario
  Amodei.
- **Publication:** NeurIPS 2017. **Year:** 2017.
- **Stable link:** [https://arxiv.org/abs/1706.03741](https://arxiv.org/abs/1706.03741).
- **Plain-language idea:** Instead of hand-writing a reward function, humans compare pairs of
  behavior clips. A reward model learns those preferences and reinforcement learning optimizes
  behavior against it.
- **Why it matters:** This is the conceptual ancestor of RLHF for language models. It separated
  what humans want from what is easy to specify programmatically, while exposing the risk of
  optimizing a learned proxy.
- **Caveat or modern reading:** The experiments are small and control-oriented. The modern
  significance is the preference-learning loop, not the exact environments or algorithms.

#### 8. Learning to Summarize with Human Feedback

- **Authors:** Nisan Stiennon, Long Ouyang, Jeffrey Wu, Daniel M. Ziegler, Ryan Lowe, Chelsea
  Voss, Alec Radford, Dario Amodei, Paul F. Christiano.
- **Publication:** NeurIPS 2020. **Year:** 2020.
- **Stable link:** [https://arxiv.org/abs/2009.01325](https://arxiv.org/abs/2009.01325).
- **Plain-language idea:** Human judges compare candidate summaries. The authors train a reward
  model and optimize a summarizer against it, producing summaries preferred to those from
  supervised imitation alone.
- **Why it matters:** This is one of the clearest demonstrations that human feedback can improve
  an open-ended language task beyond imitation. It connects the preference-learning idea
  directly to text generation.
- **Caveat or modern reading:** Reward hacking and evaluator disagreement are visible even here.
  Human preference is not automatically truthfulness, especially when judges lack time or
  expertise.

#### 9. Training Language Models to Follow Instructions with Human Feedback

- **Authors:** Long Ouyang, Jeffrey Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela
  Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, and colleagues.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2203.02155](https://arxiv.org/abs/2203.02155).
- **Plain-language idea:** InstructGPT combines supervised finetuning on demonstrations, reward
  modeling from ranked outputs and PPO reinforcement learning. The result follows instructions
  better than a much larger base model.
- **Why it matters:** A 1.3-billion-parameter aligned model was preferred in human evaluations
  to the 175-billion-parameter GPT-3 base model. That result made alignment and post-training
  central to product-quality language models.
- **Caveat or modern reading:** RLHF can optimize helpfulness at the cost of calibration or
  honesty. The paper is a starting point for alignment, not evidence that preferences solve
  truth.

#### 10. Constitutional AI: Harmlessness from AI Feedback

- **Authors:** Yuntao Bai, Saurav Kadavath, Sandipan Kundu, Amanda Askell, Jackson Kernion, Andy
  Jones, Anna Chen, Anna Goldie, Azalia Mirhoseini, Cameron McKinnon, and colleagues.
- **Publication:** arXiv 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2212.08073](https://arxiv.org/abs/2212.08073).
- **Plain-language idea:** A written set of principles guides model self-critique and revision.
  Later, an AI preference model supplies harmlessness feedback, reducing dependence on human
  labels for every comparison.
- **Why it matters:** The paper introduced a scalable rule-centered alignment method associated
  with Claude. It is important because it makes some norms explicit rather than burying all
  values in anonymous preference data.
- **Caveat or modern reading:** A constitution is not neutral and does not remove value choices.
  The method depends on who writes the principles, how conflicts are resolved and how well the
  model applies them.

#### 11. Direct Preference Optimization: Your Language Model is Secretly a Reward Model

- **Authors:** Rafael Rafailov, Archit Sharma, Eric Mitchell, Christopher D. Manning, Stefano
  Ermon, Chelsea Finn.
- **Publication:** NeurIPS 2023 oral, outstanding-paper runner-up. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2305.18290](https://arxiv.org/abs/2305.18290).
- **Plain-language idea:** DPO uses preference pairs directly in a closed-form supervised-style
  objective. It avoids training a separate reward model and running a full reinforcement-
  learning loop in the classic RLHF pipeline.
- **Why it matters:** The method made preference tuning simpler, cheaper and easier to
  reproduce. It became a standard baseline and influenced many later preference-optimization
  variants.
- **Caveat or modern reading:** Simplicity does not remove data-quality problems. DPO still
  reflects the preferences, biases and coverage of the comparison data, and it can degrade when
  pushed far off-policy.

### Theme: Reasoning

These papers show the development of reasoning traces, self-improvement, search, verification
and test-time compute.

#### 12. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

- **Authors:** Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed
  Chi, Quoc Le, Denny Zhou.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2201.11903](https://arxiv.org/abs/2201.11903).
- **Plain-language idea:** Large models perform better on multi-step problems when examples
  include intermediate reasoning steps. The model is encouraged to produce a sequence of
  reasoning before the final answer.
- **Why it matters:** This paper made reasoning traces a central prompting technique and helped
  inspire modern deliberative and test-time-compute systems.
- **Caveat or modern reading:** A generated rationale is not guaranteed to be the real causal
  reasoning process. Accuracy can improve even when explanations are incomplete, unfaithful or
  post hoc.

#### 13. Self-Consistency Improves Chain of Thought Reasoning in Language Models

- **Authors:** Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed Chi, Sharan Narang,
  Aakanksha Chowdhery, Denny Zhou.
- **Publication:** ICLR 2023. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2203.11171](https://arxiv.org/abs/2203.11171).
- **Plain-language idea:** Instead of relying on one chain of thought, sample several reasoning
  paths and choose the answer that appears most consistently.
- **Why it matters:** This is an early, simple form of test-time compute. It shows that spending
  more inference computation can improve accuracy without retraining the model.
- **Caveat or modern reading:** Voting helps only when errors are diverse. Correlated mistakes,
  flawed prompts and benchmark contamination can all make consensus look stronger than it is.

#### 14. STaR: Bootstrapping Reasoning with Reasoning

- **Authors:** Eric Zelikman, Yuhuai Wu, Jesse Mu, Noah D. Goodman.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2203.14465](https://arxiv.org/abs/2203.14465).
- **Plain-language idea:** A model generates rationales, keeps rationales that lead to correct
  answers, and trains on them. When it fails, the correct answer can be supplied as a hint to
  create a usable rationale.
- **Why it matters:** STaR is an important bridge from prompting toward self-improvement and
  reasoning training. It treats rationales as training data rather than merely as user-facing
  explanations.
- **Caveat or modern reading:** The method can reinforce plausible but wrong reasoning if answer
  correctness is the only filter. Later work spends much more effort on process quality and
  verification.

#### 15. Large Language Models are Zero-Shot Reasoners

- **Authors:** Takeshi Kojima, Shixiang Shane Gu, Machel Reid, Yutaka Matsuo, Yusuke Iwasawa.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2205.11916](https://arxiv.org/abs/2205.11916).
- **Plain-language idea:** Adding a simple instruction such as asking the model to think step by
  step can elicit multi-step reasoning without handcrafted exemplars.
- **Why it matters:** The paper showed how much latent behavior prompting can unlock and helped
  make zero-shot chain-of-thought a default trick for difficult questions.
- **Caveat or modern reading:** Prompt-sensitive gains are not stable reasoning guarantees.
  Modern systems use training, verification and search rather than relying on one magic
  sentence.

#### 16. Tree of Thoughts: Deliberate Problem Solving with Large Language Models

- **Authors:** Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao,
  Karthik Narasimhan.
- **Publication:** NeurIPS 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2305.10601](https://arxiv.org/abs/2305.10601).
- **Plain-language idea:** Rather than producing one linear chain, the model generates multiple
  intermediate thoughts, evaluates them and searches through a tree of partial solutions.
- **Why it matters:** Tree of Thoughts made explicit search a central reasoning pattern. It is
  conceptually important for planning, games, decomposition and systems that allocate more
  compute to harder problems.
- **Caveat or modern reading:** The original implementation is expensive and task-specific.
  Modern reasoning systems often hide or distill search rather than asking users to run a
  literal tree prompt.

#### 17. Let's Verify Step by Step

- **Authors:** Hunter Lightman, Vineet Kosaraju, Yura Burda, Harri Edwards, Bowen Baker, Teddy
  Lee, Jan Leike, John Schulman, Ilya Sutskever, Karl Cobbe.
- **Publication:** ICLR 2024. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2305.20050](https://arxiv.org/abs/2305.20050).
- **Plain-language idea:** Process reward models score individual reasoning steps rather than
  only the final answer. On mathematical reasoning, process supervision can outperform outcome-
  only supervision.
- **Why it matters:** This paper is central to the modern reasoning agenda because it addresses
  credit assignment inside long chains. It also influenced work on verifier models and test-time
  search.
- **Caveat or modern reading:** Human step labels are expensive and imperfect. A process score
  can still reward confident style or familiar patterns rather than logically valid reasoning.

### Theme: Retrieval and agents

These papers cover systems that retrieve information, use tools, act in environments and manage
memory.

#### 18. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks

- **Authors:** Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin,
  Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel,
  Douwe Kiela.
- **Publication:** NeurIPS 2020. **Year:** 2020.
- **Stable link:** [https://arxiv.org/abs/2005.11401](https://arxiv.org/abs/2005.11401).
- **Plain-language idea:** RAG combines a parametric language model with non-parametric
  retrieval. The system retrieves relevant documents and conditions generation on them.
- **Why it matters:** It established the core pattern behind enterprise search assistants,
  documentation bots and citation-oriented generation. Retrieval lets systems update knowledge
  without retraining the whole model.
- **Caveat or modern reading:** RAG does not guarantee faithful use of sources. Retrieval
  quality, chunking, ranking, context placement and citation verification still determine
  reliability.

#### 19. ReAct: Synergizing Reasoning and Acting in Language Models

- **Authors:** Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan,
  Yuan Cao.
- **Publication:** ICLR 2023. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2210.03629](https://arxiv.org/abs/2210.03629).
- **Plain-language idea:** ReAct interleaves reasoning traces with actions such as search or
  environment interaction. The model thinks, acts, observes and revises.
- **Why it matters:** This is a foundational agent pattern. It made explicit the loop used by
  research agents, tool-using assistants and many coding agents.
- **Caveat or modern reading:** Interleaving thought and action does not make tools safe or
  plans correct. Production agents still need permissions, stopping conditions, validation and
  audit trails.

#### 20. Toolformer: Language Models Can Teach Themselves to Use Tools

- **Authors:** Timo Schick, Jane Dwivedi-Yu, Roberto Dessi, Roberta Raileanu, Maria Lomeli, Luke
  Zettlemoyer, Nicola Cancedda, Thomas Scialom.
- **Publication:** NeurIPS 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2302.04761](https://arxiv.org/abs/2302.04761).
- **Plain-language idea:** A language model learns where API calls would improve prediction,
  inserts those calls and uses the returned results. Tools include search, calculators,
  translation and calendars.
- **Why it matters:** The paper anticipated tool-use training rather than purely prompt-based
  tool use. It frames tools as extensions of model capability selected by utility.
- **Caveat or modern reading:** Modern tool use is usually more controlled and schema-driven.
  The important lesson is learned invocation, not the exact small set of tools used in the
  paper.

#### 21. Generative Agents: Interactive Simulacra of Human Behavior

- **Authors:** Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy
  Liang, Michael S. Bernstein.
- **Publication:** UIST 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2304.03442](https://arxiv.org/abs/2304.03442).
- **Plain-language idea:** Multiple language-model agents maintain memories, reflect on
  experience, make plans and interact in a simulated town. Behavior emerges from memory
  retrieval and scheduling rather than one static prompt.
- **Why it matters:** The paper shaped popular imagination about multi-agent simulation, social
  behavior and persistent memory. It is valuable for human-computer interaction and simulation
  design.
- **Caveat or modern reading:** It is not evidence of human-level agency or robust autonomy. The
  environment is constrained, evaluation is difficult and generated behavior can be inconsistent
  over long horizons.

#### 22. Voyager: An Open-Ended Embodied Agent with Large Language Models

- **Authors:** Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu,
  Linxi Fan, Anima Anandkumar.
- **Publication:** TMLR 2024. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2305.16291](https://arxiv.org/abs/2305.16291).
- **Plain-language idea:** Voyager plays Minecraft by writing executable code, storing
  successful skills in a library and iteratively improving through automatic curriculum and
  feedback.
- **Why it matters:** It is a landmark for embodied agents because it combines exploration, code
  generation, memory and skill reuse in a persistent environment.
- **Caveat or modern reading:** Minecraft is still a structured simulator. Transfer to messy
  physical or enterprise environments requires stronger grounding, permissions, observability
  and error recovery.

#### 23. Lost in the Middle: How Language Models Use Long Contexts

- **Authors:** Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua,
  Fabio Petroni, Percy Liang.
- **Publication:** TACL 2024. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172).
- **Plain-language idea:** Models often use information at the beginning and end of long prompts
  better than information in the middle. Accuracy can degrade sharply depending on where
  relevant evidence appears.
- **Why it matters:** This is required reading for anyone building RAG or long-context systems.
  A large context window does not mean uniform attention, reliable recall or correct synthesis.
- **Caveat or modern reading:** Model behavior has improved since publication, but placement
  effects have not disappeared. Evaluate your own document order, distractors and answer
  extraction rather than trusting context-window marketing.

#### 24. From Local to Global: A Graph RAG Approach to Query-Focused Summarization

- **Authors:** Darren Edge, Ha Trinh, Newman Cheng, Joshua Bradley, Alex Chao, Apurva Mody,
  Steven Truitt, Jonathan Larson.
- **Publication:** arXiv 2024. **Year:** 2024.
- **Stable link:** [https://arxiv.org/abs/2404.16130](https://arxiv.org/abs/2404.16130).
- **Plain-language idea:** GraphRAG extracts entities and relationships, builds a hierarchical
  graph, summarizes communities and uses those summaries for broad corpus-level questions.
- **Why it matters:** The paper is important because naive chunk retrieval is weak at global
  synthesis. It pushed the field from isolated passage lookup toward structured corpus
  representations.
- **Caveat or modern reading:** Graph construction is expensive and can encode extraction
  errors. It helps some workloads, especially global questions, but is not automatically
  superior for simple lookup.

### Theme: Multimodal

These papers connect images, text and broad perception systems. They are the conceptual base for
modern multimodal assistants.

#### 25. An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale

- **Authors:** Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua
  Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg Heigold, Sylvain Gelly,
  Jakob Uszkoreit, Neil Houlsby.
- **Publication:** ICLR 2021. **Year:** 2021.
- **Stable link:** [https://arxiv.org/abs/2010.11929](https://arxiv.org/abs/2010.11929).
- **Plain-language idea:** The Vision Transformer splits an image into patches, embeds them like
  tokens and applies a Transformer. At sufficient scale, this simple design competes strongly
  with convolutional networks.
- **Why it matters:** ViT unified vision and language architectures and paved the way for
  multimodal encoders, segmentation transformers and modern vision-language systems.
- **Caveat or modern reading:** The original result depends heavily on large-scale pretraining.
  Convolutional inductive bias can still be useful in data-constrained settings.

#### 26. Learning Transferable Visual Models From Natural Language Supervision

- **Authors:** Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini
  Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark, Gretchen Krueger, Ilya
  Sutskever.
- **Publication:** ICML 2021. **Year:** 2021.
- **Stable link:** [https://arxiv.org/abs/2103.00020](https://arxiv.org/abs/2103.00020).
- **Plain-language idea:** CLIP trains image and text encoders together on large-scale image-
  caption pairs using contrastive learning. Matching representations enable zero-shot image
  classification through natural-language labels.
- **Why it matters:** It changed computer vision by replacing fixed label sets with language
  interfaces. CLIP embeddings also became infrastructure for retrieval, generation guidance and
  multimodal evaluation.
- **Caveat or modern reading:** Web-scale pairs encode social bias and noise. Strong zero-shot
  benchmark scores do not imply fine-grained understanding or safe deployment.

#### 27. Zero-Shot Text-to-Image Generation

- **Authors:** Aditya Ramesh, Mikhail Pavlov, Gabriel Goh, Scott Gray, Chelsea Voss, Alec
  Radford, Mark Chen, Ilya Sutskever.
- **Publication:** ICML 2021. **Year:** 2021.
- **Stable link:** [https://arxiv.org/abs/2102.12092](https://arxiv.org/abs/2102.12092).
- **Plain-language idea:** The original DALL-E paper models text and image tokens in one
  autoregressive Transformer sequence, using a learned discrete image tokenizer.
- **Why it matters:** It showed that large-scale generative modeling could produce diverse
  images directly from text and helped trigger the modern text-to-image wave.
- **Caveat or modern reading:** Later diffusion systems surpassed this exact architecture for
  mainstream image generation. Read it as a conceptual milestone, not as the current production
  method.

#### 28. Flamingo: a Visual Language Model for Few-Shot Learning

- **Authors:** Jean-Baptiste Alayrac, Jeff Donahue, Pauline Luc, Antoine Miech, Iain Barr, Yana
  Hasson, Karel Lenc, Arthur Mensch, Katherine Millican, Malcolm Reynolds, and colleagues.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2204.14198](https://arxiv.org/abs/2204.14198).
- **Plain-language idea:** Flamingo connects a frozen vision encoder and frozen language model
  with trainable interface layers, then handles interleaved image and text examples.
- **Why it matters:** It was an important step toward assistants that reason over multiple
  images in context. The few-shot multimodal framing anticipated modern vision-language chat
  behavior.
- **Caveat or modern reading:** The frozen-component design is only one architectural path.
  Product models now combine many forms of perception, tool use and post-training.

#### 29. BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models

- **Authors:** Junnan Li, Dongxu Li, Silvio Savarese, Steven Hoi.
- **Publication:** ICML 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2301.12597](https://arxiv.org/abs/2301.12597).
- **Plain-language idea:** BLIP-2 uses a lightweight querying Transformer to bridge a frozen
  vision encoder and a frozen large language model.
- **Why it matters:** It made vision-language adaptation much cheaper and popularized modular
  multimodal systems. The Q-Former idea influenced many open vision-language assistants.
- **Caveat or modern reading:** Modularity helps cost but can bottleneck perception detail.
  Modern native multimodal training often outperforms simple adapter pipelines.

#### 30. GPT-4 Technical Report

- **Authors:** OpenAI.
- **Publication:** arXiv 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2303.08774](https://arxiv.org/abs/2303.08774).
- **Plain-language idea:** The report describes a large multimodal model, benchmark results,
  deployment lessons, limitations and safety mitigations while withholding many architecture and
  training details.
- **Why it matters:** It is historically important as a capability and deployment document. The
  exam-style evaluations and system-card framing shaped how frontier releases are discussed.
- **Caveat or modern reading:** It is not a reproducible scientific paper in the traditional
  sense. Treat benchmark comparisons carefully because contamination, scaffolding and evaluation
  design matter.

### Theme: Generation

These papers explain diffusion and controllable media generation, the core of modern image
systems.

#### 31. Denoising Diffusion Probabilistic Models

- **Authors:** Jonathan Ho, Ajay Jain, Pieter Abbeel.
- **Publication:** NeurIPS 2020. **Year:** 2020.
- **Stable link:** [https://arxiv.org/abs/2006.11239](https://arxiv.org/abs/2006.11239).
- **Plain-language idea:** Diffusion models learn to reverse a gradual noising process. Training
  uses a simple denoising objective, while sampling iteratively transforms noise into data.
- **Why it matters:** DDPMs made diffusion a practical high-quality generative modeling
  framework and set the stage for modern image, audio and video generation.
- **Caveat or modern reading:** Naive sampling is slow. Much of the later literature concerns
  faster samplers, better parameterizations and latent-space generation.

#### 32. Score-Based Generative Modeling through Stochastic Differential Equations

- **Authors:** Yang Song, Jascha Sohl-Dickstein, Diederik P. Kingma, Abhishek Kumar, Stefano
  Ermon, Ben Poole.
- **Publication:** ICLR 2021. **Year:** 2021.
- **Stable link:** [https://arxiv.org/abs/2011.13456](https://arxiv.org/abs/2011.13456).
- **Plain-language idea:** The paper unifies diffusion and score-based generative modeling
  through stochastic differential equations, clarifying continuous-time noise processes and
  sampling.
- **Why it matters:** It supplied important mathematical structure for diffusion research and
  helped explain why multiple apparently different methods are connected.
- **Caveat or modern reading:** The mathematical framing is dense. Practitioners can often start
  with DDPM and latent diffusion, then return here for deeper understanding.

#### 33. High-Resolution Image Synthesis with Latent Diffusion Models

- **Authors:** Robin Rombach, Andreas Blattmann, Dominik Lorenz, Patrick Esser, Bjorn Ommer.
- **Publication:** CVPR 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2112.10752](https://arxiv.org/abs/2112.10752).
- **Plain-language idea:** Latent diffusion first compresses images into a lower-dimensional
  latent space, then runs the diffusion process there. This reduces compute while preserving
  perceptual quality.
- **Why it matters:** The paper powered Stable Diffusion and made high-quality text-to-image
  generation broadly accessible. Compression plus diffusion is one of the most consequential
  efficiency ideas in generative media.
- **Caveat or modern reading:** Latent compression introduces artifacts and tradeoffs. Open
  release also raised major questions about training data, misuse, provenance and licensing.

#### 34. Adding Conditional Control to Text-to-Image Diffusion Models

- **Authors:** Lvmin Zhang, Anyi Rao, Maneesh Agrawala.
- **Publication:** ICCV 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2302.05543](https://arxiv.org/abs/2302.05543).
- **Plain-language idea:** ControlNet adds trainable control branches to a frozen diffusion
  model so edges, depth, pose and other spatial signals can guide generation.
- **Why it matters:** It turned text-to-image models from unpredictable prompt machines into
  controllable design tools. Layout conditioning remains central to practical creative
  pipelines.
- **Caveat or modern reading:** Control improves spatial adherence but does not guarantee
  semantic correctness, brand compliance or rights-cleared output.

### Theme: Efficiency

These papers explain why systems engineering, adaptation and architecture choices determine
whether models are affordable to train and serve.

#### 35. LoRA: Low-Rank Adaptation of Large Language Models

- **Authors:** Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean
  Wang, Lu Wang, Weizhu Chen.
- **Publication:** ICLR 2022. **Year:** 2021.
- **Stable link:** [https://arxiv.org/abs/2106.09685](https://arxiv.org/abs/2106.09685).
- **Plain-language idea:** Instead of updating all model weights, LoRA freezes the base model
  and learns low-rank update matrices inside selected layers.
- **Why it matters:** It dramatically reduced the memory and storage cost of finetuning and
  enabled the adapter ecosystem used across language, image and multimodal models.
- **Caveat or modern reading:** Low-rank adaptation is not always equivalent to full finetuning.
  Rank, target modules, initialization and merging behavior matter.

#### 36. FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

- **Authors:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Re.
- **Publication:** NeurIPS 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2205.14135](https://arxiv.org/abs/2205.14135).
- **Plain-language idea:** FlashAttention reorders attention computation to reduce expensive
  memory traffic while preserving exact attention mathematically.
- **Why it matters:** It is one of the most important systems papers in modern AI. Longer
  contexts and cheaper training became practical because hardware memory hierarchy was treated
  as part of the algorithm.
- **Caveat or modern reading:** The benefit depends on kernel, hardware and implementation.
  Exact attention remains computationally expensive at extreme context lengths even with better
  IO behavior.

#### 37. Fast Inference from Transformers via Speculative Decoding

- **Authors:** Yaniv Leviathan, Matan Kalman, Yossi Matias.
- **Publication:** ICML 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192).
- **Plain-language idea:** A small draft model proposes several tokens and a larger target model
  verifies them in parallel. Accepted tokens preserve the target model distribution while
  reducing serial decoding cost.
- **Why it matters:** Speculative decoding is a practical test-time acceleration method used in
  modern inference stacks. It shows that systems design can improve latency without changing
  model quality.
- **Caveat or modern reading:** Speedup depends on draft acceptance, model pair, batch and
  hardware. It is not a universal constant multiplier.

#### 38. QLoRA: Efficient Finetuning of Quantized LLMs

- **Authors:** Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, Luke Zettlemoyer.
- **Publication:** NeurIPS 2023. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2305.14314](https://arxiv.org/abs/2305.14314).
- **Plain-language idea:** QLoRA quantizes the frozen base model to very low precision while
  training low-rank adapters in higher precision. Careful normalization and paging reduce memory
  use.
- **Why it matters:** It made serious finetuning feasible on much smaller GPUs and accelerated
  the open-model ecosystem. The paper is essential for understanding practical local adaptation.
- **Caveat or modern reading:** Quantization can reduce quality and complicate inference.
  Finetuning cheaply does not solve data quality, evaluation or license problems.

#### 39. Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity

- **Authors:** William Fedus, Barret Zoph, Noam Shazeer.
- **Publication:** JMLR 2022. **Year:** 2022.
- **Stable link:** [https://arxiv.org/abs/2101.03961](https://arxiv.org/abs/2101.03961).
- **Plain-language idea:** Switch Transformers use mixture-of-experts layers in which each token
  activates only one expert or a small subset, increasing parameter count without proportional
  compute per token.
- **Why it matters:** The paper made sparse expert scaling concrete and influenced many
  production and open models. It also exposes the systems complexity behind apparently simple
  parameter counts.
- **Caveat or modern reading:** Routing, load balancing, expert parallelism and inference memory
  are hard. A sparse model is not automatically cheaper or better in every deployment.

#### 40. Mamba: Linear-Time Sequence Modeling with Selective State Spaces

- **Authors:** Albert Gu, Tri Dao.
- **Publication:** COLM 2024. **Year:** 2023.
- **Stable link:** [https://arxiv.org/abs/2312.00752](https://arxiv.org/abs/2312.00752).
- **Plain-language idea:** Mamba uses selective state-space models to process sequences in
  linear time, avoiding the quadratic cost of standard dense attention over long contexts.
- **Why it matters:** It is the leading modern challenge to the assumption that all sequence
  modeling must be attention-first. Even when hybrid systems win, the paper broadens the
  architecture design space.
- **Caveat or modern reading:** State-space models do not automatically replace Transformers.
  Retrieval, exact copying, hardware support and training maturity remain important evaluation
  dimensions.

## What this list deliberately leaves out

- Very recent benchmark-only papers that have not yet demonstrated durable conceptual influence.
- Survey papers, because this list is designed around primary contributions that changed
  practice.
- Papers whose main importance is a proprietary product claim with too little technical
  information to evaluate.
- Most robotics, speech, protein and recommender-system papers. They are important fields, but
  adding one token example of each would make the list shallower.
- Large numbers of incremental post-2024 reasoning papers. The field is moving quickly, so the
  reasoning section emphasizes durable mechanisms: traces, consistency, self-training, search
  and verification.

## Paper-evaluation checklist

- Check the exact venue and year. A preprint, workshop paper, conference paper and journal
  article do not carry the same review history.
- Look for the training distribution and data cutoff before interpreting benchmark results.
- Ask whether human evaluation measured truthfulness, preference, usefulness or merely style.
- For retrieval and agents, inspect tool access, environment feedback, stopping rules and cost.
  Demos often hide retries.
- For generation, separate visual quality, prompt adherence, controllability, diversity and
  rights/provenance questions.
- For efficiency, distinguish training memory, inference latency, throughput, quality loss and
  engineering complexity.
- For alignment, ask whose preferences are represented, how disagreement is handled and what the
  system does outside the evaluation distribution.
- Reproduce at least one small result or implement the core mechanism if the paper is central to
  your work.

## License and contribution notes

This repository documentation is licensed under the terms in the LICENSE file. Contributions
should correct bibliographic metadata, add a durable primary paper with a clear explanation, or
improve the plain-language reading notes. Do not add papers solely because they are new or
highly cited.

Last verified: November 28, 2026. If a venue or title is corrected, include the authoritative
proceedings, journal or arXiv source in the pull request.
