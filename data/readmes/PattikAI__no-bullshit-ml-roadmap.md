# No Bullshit ML Roadmap

**A first-principles, self-taught machine learning, deep learning, PyTorch, and AI research engineering roadmap from linear algebra to from-scratch I-JEPA and V-JEPA.**

Curated and maintained by **Pattik** (`https://github.com/PattikAI/no-bullshit-ml-roadmap`)

Most machine learning roadmaps on GitHub are bookmark graveyards. Someone scrapes twenty Coursera links, wraps them in a neat diagram, tells you to `import sklearn` on day one, and calls it a curriculum. Nobody who actually trains models, debugs distributed runs, or gets hired at a frontier AI lab learned that way. They just look good as LinkedIn posts.

Here is the blunt truth: no single free course gives you everything you need, and access to information stopped being the bottleneck a decade ago. Half of MIT, Stanford, and Harvard is sitting on YouTube for free right now. Almost nobody who opens those playlists finishes anything worth reading. The failure mode is almost never intelligence or resource access. It is passive consumption, shallow math, zero debugging discipline, and picking crowded toy projects nobody cares about.

This guide is opinionated on purpose. It is written from the perspective of someone who has survived real university problem sets at 2 AM and has zero patience for tutorial purgatory. Every resource, study protocol, and exit gate below is here because it forces four things you cannot fake: first-principles math, from-scratch implementation in Python and PyTorch, experimental rigor, and verifiable research output.

If you run this end to end, you will not finish with a pile of completion certificates. You will own the linear algebra and probability underneath modern neural networks, write architectures and training loops without hiding behind high-level wrappers, profile and debug real PyTorch code, and ship a from-scratch JEPA implementation backed by a clean ablation study and technical postmortem.

## How Serious People Actually Think (The Operating System)

Before you touch Phase 1, you need to fix how you select problems, test your own understanding, and react when an experiment blows up. The frameworks below are not motivational quotes; they are concrete habits stolen from mathematicians, Turing Award winners, quant engineers, founders, and competitive programmers who consistently outperform everyone else in the room.

### Terence Tao: You Do Not Skip Rigor to Get Intuition

On his [career advice blog](https://terrytao.wordpress.com/career-advice/theres-more-to-mathematics-than-rigour-and-proofs/), Fields Medalist Terence Tao breaks mathematical maturity into three stages: the **pre-rigorous stage** (informal, hand-wavy, relying on analogies), the **rigorous stage** (formal, slow, checking every assumption), and the **post-rigorous stage** (fast, clean intuition backed by the ability to make any step airtight on demand).

Almost every self-taught ML learner gets trapped in the pre-rigorous stage forever. They watch a 15-minute video on transformers, absorb the vibes, and wonder why they cannot debug a shape mismatch or read a new paper without waiting for a YouTube explainer. You cannot jump from pre-rigorous straight to post-rigorous. You have to eat the glass of the rigorous stage at least once, deriving the gradients and proving the convergence yourself, so your intuition later is actually grounded in reality.

Three other rules from Tao's writing apply directly to ML research: ask yourself dumb questions until the fundamentals are bedrock, learn and relearn your field as your tools improve, and stay aggressively skeptical of your own work ("don't be afraid to use the wastebasket"). If an idea or architecture you spent a week building does not survive a clean ablation, throw it out without nostalgia.

### Turing Award Winners: Problem Selection, Scale, and Restraint

Three short pieces by Turing Award winners should sit permanently in the back of your head:

* **Richard Hamming (*You and Your Research*, Bell Labs):** Hamming spent decades watching brilliant colleagues do forgettable work and boiled the difference down to one uncomfortable accusation: "If you don't work on an important problem, it's unlikely you'll do important work." He also noticed that scientists who worked with their office doors closed got slightly more done this week, while the ones who kept their doors open stayed plugged into the real problems of the field and did the work that mattered ten years later. Stop spending 80% of your week polishing toy benchmarks nobody will ever care about.
* **Richard Sutton (*The Bitter Lesson*, 2019; 2024 Turing Award):** Seventy years of AI history compress into one brutal takeaway: general methods that leverage search and learning scale with compute and eventually crush hand-crafted human domain heuristics. Researchers keep forgetting this because hand-crafted hacks feel clever in the short term. Read those two pages before you sink three months into brittle feature engineering.
* **Edsger Dijkstra (*The Humble Programmer*, 1972 Turing Award):** Good engineers respect the small size of the human skull. If your training script requires holding six global states and four implicit tensor reshapes in your head at once, you are not being clever; you are guaranteeing silent bugs. Clean abstractions and small, legible modules win.

### Peter Thiel: Stop Competing in Tourist Traps

The core lesson of *Zero to One* applies just as ruthlessly to technical careers as it does to startups: competition is for losers. If your portfolio is another MNIST classifier, a Titanic survival notebook, or a generic RAG wrapper over an API, you are competing with fifty thousand identical GitHub repos. Nobody is impressed by a slightly cleaner version of a solved tutorial.

Pick an under-explored, genuinely difficult niche where real depth creates a vertical separation from the crowd. Self-supervised latent-space world models (like JEPA), custom GPU kernels, mechanistic evaluation harnesses, or clean reproductions of recent papers with honest negative results immediately put you in a pool of dozens instead of tens of thousands.

### Jane Street Engineering and Quant Culture: Invariants and Calibration

Two ideas from Jane Street's technical culture will immediately put your engineering habits ahead of most graduate students:

1. **Make illegal states unrepresentable.** In [Effective ML Revisited](https://blog.janestreet.com/effective-ml-revisited/), Jane Street's Yaron Minsky argues that you should design types and interfaces so invalid states cannot even be constructed, rather than sprinkling defensive `if` checks everywhere after the fact. In ML Python, where types are loose and silent tensor broadcasting is a constant landmine, you enforce this with strict dataclasses/enums for configs, explicit shape assertions (`assert x.shape == (B, T, D)`), and `jaxtyping` annotations. Make broken assumptions crash loudly on line one instead of quietly training garbage for six hours.
2. **Calibrate your beliefs and price your hypotheses.** Quant traders are trained to quote 90% confidence intervals and make markets on uncertain quantities, updating immediately when new evidence arrives. Bring that habit to experiments. Before you launch a training run, write down an explicit prediction: "Switching the EMA decay from 0.996 to 0.999 has a 70% chance of raising linear-probe accuracy by at least 1.5 points, and a 20% chance of slowing early convergence." When reality disagrees, you learn immediately instead of rationalizing after the fact. Getting defensive when you are wrong is a career-limiting bug.

### Competitive Programmers: Upsolving and Brute-Force Stress Testing

Top ICPC, IOI, and USACO contestants do not get fast by grinding problems they already know how to solve. They rely on two mechanisms that map straight onto ML research:

* **Upsolving:** Sit just above your current ceiling. Struggle honestly without peeking. Only after a real attempt do you read the editorial, and then you close it and implement the clean solution from scratch anyway. Watching a solution and saying "oh yeah, that makes sense" builds zero skill.
* **Brute-force stress testing:** In contests, when a fast $O(N \log N)$ algorithm fails a hidden case, you write a dead-simple $O(N^2)$ brute-force oracle and fuzz-test them against each other on thousands of random small inputs until you find the smallest counterexample. In ML, this means verifying every custom backward pass against numerical finite differences (`torch.autograd.gradcheck`) and checking every vectorized attention or masking function against an ugly, obviously correct Python loop on a `(2, 4, 8)` tensor before you ever touch real data.

## Phase 1: Math from the Ground Up

You cannot read a modern ML paper honestly if linear algebra and probability feel like magic tricks. That said, do not lock yourself in a room for six months trying to finish pure math before touching Python. Run these courses in parallel with code so every eigenvalue, gradient, and distribution maps to numbers you have actually computed.

| Resource | What It Gives You | Where |
| :--- | :--- | :--- |
| MIT 18.06 Linear Algebra (Gilbert Strang) | 36 hours; the standard masterclass in mathematical thinking that shaped a generation of ML practitioners | YouTube, free |
| 3Blue1Brown: Essence of Linear Algebra and Essence of Calculus | Visual intuition for the exact same material; makes the geometry click before the algebra gets dense | YouTube, free |
| Harvard Stat 110 (Joseph Blitzstein) | 34 lectures; random variables, distributions, conditioning, and Markov chains, covering the probabilistic backbone most ML courses skip | YouTube, free |
| Imperial College London: Mathematics for Machine Learning | 3-course specialization (linear algebra, multivariate calculus, PCA) built directly around ML use cases | Coursera, free to audit |

**What actually matters inside these courses (and where people waste time):**

* In **MIT 18.06**, do not obsess over tedious hand calculations of $4 \times 4$ determinants. Lock in the four fundamental subspaces, projections, orthogonality, the spectral theorem, positive semidefinite matrices, and Singular Value Decomposition (SVD). Those six ideas show up in PCA, low-rank adaptation (LoRA), representation collapse analysis, and Hessian curvature.
* In **Harvard Stat 110**, pay maximum attention to conditional expectation as a random variable (Adam's Law and Eve's Law), Bayes' theorem, Jensen's inequality, transformations of random variables, and Markov chains. Those are the exact primitives behind variational inference, ELBOs, diffusion models, and reinforcement learning.
* **High-leverage companions:** Read **The Matrix Calculus You Need For Deep Learning** (Terence Parr and Jeremy Howard, free at `explained.ai`) right before you write your first autograd engine; it bridges multivariable calculus to backpropagation in an afternoon. Keep Stephen Boyd and Lieven Vandenberghe's **Convex Optimization** (free PDF from Stanford) on your desk as a reference for when optimization papers throw duals, KKT conditions, or saddle-point geometry at you.

**Phase 1 Exit Gate (do not move on until you pass this closed-book):**

1. On blank paper, derive PCA from variance maximization and show why the principal directions are eigenvectors of the covariance matrix (and how they relate to the SVD of the centered data matrix).
2. Derive the exact analytical gradients for a 2-layer neural network with cross-entropy loss by hand, implement both the forward and backward passes in pure NumPy, and verify your gradients against central finite differences to within $10^{-6}$.
3. Code a discrete-time Markov chain simulator in Python and confirm empirically that the long-run state visitation frequencies converge to the left eigenvector with eigenvalue 1.

## Phase 2: ML Core (Derive, Do Not Memorize)

Calling `model.fit(X, y)` teaches you an API, not machine learning. Phase 2 exists to strip away the library crutch. You derive the objective function, take the gradient by hand, prove why the update moves toward a minimum, and write the algorithm in plain Python and NumPy.

| Resource | Why It Belongs Here | Where |
| :--- | :--- | :--- |
| MIT 6.036 Introduction to Machine Learning (Leslie Kaelbling) | The closest single course to a true first-principles standard. You derive every algorithm from scratch, build the intuition, and implement it in Python without a library. Autograded in-browser exercises, 100+ hours, no account required. | MIT OCW and YouTube |
| Stanford CS229 (Tengyu Ma / Christopher Re) | The deepest free classical ML course available. Full mathematical treatment of supervised and unsupervised learning, kernel methods, EM, and PCA. | YouTube, free |
| Andrew Ng's Machine Learning Specialization | A gentler, more structured companion to CS229 with graded Python labs available on GitHub. Useful for patching weak spots quickly. | Coursera (audit free) and YouTube |

**Why MIT 6.036 is the centerpiece:** It refuses to let you hide behind `scikit-learn`. You write gradient descent yourself, verify convergence, and code the SVM from scratch. That friction is the entire point.

**Why classical ML still matters in the LLM era:** People love claiming classical ML is obsolete. That is a tell that they do not understand deep learning. Showing that L2 weight decay is equivalent to MAP estimation under a Gaussian prior, deriving the Expectation-Maximization (EM) lower bound (the direct ancestor of VAEs and diffusion objectives), and understanding bias-variance decomposition will save you from treating modern architectures like alchemy.

**High-leverage companions:**

* **The Elements of Statistical Learning** (Hastie, Tibshirani, and Friedman, free PDF from Stanford): Keep it as a reference book when you want the real statistical treatment of regularization, boosting, or generalization.
* **Algorithmic hygiene ([USACO Guide](https://usaco.guide/) and `cp-algorithms`):** If you still write sloppy Python loops, struggle with indexing, or take an hour to implement a clean data structure, spend 30 minutes a day upsolving problems from the CSES problemset or USACO Silver/Gold. Fast, bug-free implementation turns a 3-day research iteration into a 3-hour one.

**Phase 2 Exit Gate:**

1. Implement linear regression, logistic regression, k-means, a decision tree, and a linear SVM from scratch in NumPy without external ML libraries.
2. Build a clean, reusable evaluation harness with strict train/validation/test splits, fixed random seeds, and a dumb baseline comparison (predicting the mean or majority class). Verify zero data leakage (for example, fitting your scaler on training data only, never on the full dataset).

## Phase 3: Deep Learning, LLMs, and Research-Grade Systems

Once you own the math and classical algorithms, move directly into modern deep learning architectures, training dynamics, and hardware reality.

| Resource | What It Does | Where |
| :--- | :--- | :--- |
| MIT 6.S191 Introduction to Deep Learning | Updated every year; the 2026 edition covers LLMs, agentic AI, diffusion, and RL. Hands-on labs run in Colab. | YouTube and Colab, free |
| Andrej Karpathy: Neural Networks: Zero to Hero | Builds `micrograd`, `makemore`, and GPT from scratch in code. Strips away what frameworks hide. The single best resource for understanding LLMs deeply. | YouTube, free |
| fast.ai Practical Deep Learning for Coders | Top-down and project-first. You train and ship working models before every equation is unpacked, which forces execution early. | `course.fast.ai`, free |
| I-JEPA Paper (Assran et al., 2023) + `keon/jepa` | The exact bridge into research code: I-JEPA in roughly 165 lines of annotated PyTorch. Read the paper carefully, then re-implement it yourself. | arXiv `2301.08243` and GitHub |

**The systems layer most self-taught learners miss:** Frontier labs do not just hire people who know what a Transformer block looks like on a whiteboard; they hire people who understand why a training job is slow or out of memory. After Karpathy's series, read `nanoGPT` and `llm.c`, and get comfortable with four concrete systems concepts:

* **Compute-bound vs. memory-bandwidth-bound ops:** Matrix multiplications (GEMMs) are usually compute-bound; elementwise ops, layer norms, and naive attention are often bottlenecked moving bytes from HBM to SRAM. That single fact explains why FlashAttention exists.
* **Silent CPU-GPU sync stalls:** Calling `.item()`, `print(loss)`, or `.cpu()` inside an inner training step forces the GPU to stall and wait on Python. Profile your loop with `torch.profiler` and watch the dead gaps disappear when you fix it.
* **Mixed precision (`bf16` vs. `fp16`):** Understand why `bf16` keeps the exponent range of `fp32` (avoiding gradient underflow and `GradScaler` headaches) while cutting memory bandwidth in half.
* **Memory math and parallelism:** Be able to estimate activation memory, optimizer state memory (AdamW stores two `fp32` moments per parameter), gradient accumulation, activation checkpointing, and the core difference between DDP (replicated weights) and FSDP (sharded weights, gradients, and optimizer states).

**Core deep learning techniques you must know cold (not just import):**

* **Initialization and variance preservation:** Understand Kaiming/He and Xavier/Glorot initialization so activations and gradients neither explode nor vanish at step 0, plus residual branch scaling ($1/\sqrt{2L}$) in deep networks.
* **Normalization and placement:** Know the exact difference between BatchNorm (batch-dependent statistics, breaks at tiny batch sizes), LayerNorm (per-token statistics), and RMSNorm (drops mean-centering for speed), and why Pre-Norm replaced Post-Norm to stabilize deep Transformer gradients.
* **Optimization and learning rate schedules:** Know why AdamW decouples weight decay from adaptive gradient scaling, why linear warmup prevents early variance spikes in Adam's second moment, why cosine decay outperforms step drops in most pretraining runs, and when to apply gradient norm clipping.
* **Regularization and generalization:** Understand when to reach for dropout, label smoothing, stochastic depth (DropPath in ViTs), Mixup/CutMix, EMA weight averaging, and domain-respecting data augmentations rather than throwing all of them at a model blindly.
* **Modern architecture primitives:** Know how Rotary Position Embeddings (RoPE), SwiGLU feed-forward blocks, FlashAttention (IO-aware tiled attention), and QK-Norm (preventing attention logit explosion at scale) actually work under the hood.

**Phase 3 Exit Gate:**

1. Train a small GPT from scratch without copy-pasting from a tutorial, and verify that your multi-head causal attention matches `torch.nn.functional.scaled_dot_product_attention` to within floating-point tolerance.
2. Profile a real training loop with `torch.profiler`, identify the single largest bottleneck (data loader, host-to-device copy, or kernel time), fix it, and document the before-and-after throughput in tokens/sec or images/sec.

## Phase 4: The JEPA Deep Dive (Turning Knowledge Into Research)

Joint-Embedding Predictive Architectures (JEPA) are an unusually strong research target for an independent builder. The core mechanism fits in under 200 lines of PyTorch and runs on a laptop, yet it sits right at the frontier of self-supervised learning and world models.

1. **Read the primary papers:** Start with I-JEPA (Assran et al., 2023, arXiv `2301.08243`) and follow it with V-JEPA. Do not skim the motivation section. Ask yourself why predicting in latent space is fundamentally different from masked autoencoders (MAE) that reconstruct raw pixels.
2. **Study The Annotated JEPA (`elonlit.com`):** Walk through the architecture line by line alongside the equations until every tensor shape, patch index, and masking operation is completely obvious.
3. **Implement from scratch:** Use `keon/jepa` as a reference (\~165 lines on CIFAR-10, runnable on a laptop). Then close the reference repo and write the entire model, masking pipeline, and training loop from memory.
4. **Build the full conceptual chain:** Work through the SNU Deep Learning Lab repo (`romainlng/SNU-Internship`), which implements SimCLR, ViT, I-JEPA, and V-JEPA from scratch in PyTorch. Coding contrastive learning right next to JEPA makes the design tradeoffs impossible to miss.
5. **Push into real research:** Move the architecture to a custom domain or dataset, ablate the exponential moving average (EMA) decay schedule, test alternative predictor depths and widths, and publish what broke right alongside what worked.

### The Mechanics You Must Actually Understand

The core structure of JEPA is deceptively simple: **two encoders** (a context encoder and an EMA target encoder), **a predictor**, and an **L2 loss computed in latent space** rather than pixel space.

Why does pixel reconstruction waste capacity? Because raw pixels contain massive amounts of unpredictable, low-level noise (the exact texture of leaves blowing in the wind, sensor grain, minor lighting shifts). A generative pixel model has to spend parameters predicting every detail. A latent-space predictor can throw away unpredictable noise and focus on semantic structure.

That creates an immediate trap: **representation collapse**. If you train two encoders to minimize the L2 distance between their outputs, the easiest way to get a loss of `0.0000` is to ignore the input completely and output the same constant vector for every image. Contrastive methods like SimCLR fight collapse using negative pairs (pushing different images apart), which requires huge batch sizes or memory banks. JEPA avoids negative pairs entirely through architectural asymmetry: the target encoder is **never** updated by gradient descent (there is a strict stop-gradient on the target branch). Instead, its weights are a slow-moving exponential moving average of the context encoder. Combine that asymmetry with multi-block masking (predicting large semantic target blocks from a context block), and the model stays non-collapsed while learning strong representations.

### Phase 4 Exit Gate (How to Prove You Did Science)

A downward loss curve in self-supervised learning proves nothing; a collapsed model has a gorgeous loss curve. To prove you actually built something real:

1. **Probe frozen features:** Freeze your trained context encoder and evaluate it with both a linear probe and a k-NN classifier.
2. **Measure collapse directly:** Log the per-dimension standard deviation of your embeddings and compute the singular value spectrum (effective rank via `torch.linalg.svdvals`) across epochs. If a few singular values eat all the variance, your representations are collapsing even if training loss looks smooth.
3. **Publish a real ablation study:** Ship a reproducible GitHub repo with a one-command run script, fixed seeds, a clean ablation table (including at least one negative result or collapse schedule you intentionally triggered and diagnosed), and a 1,500-word technical postmortem.

## The Experimental Debugging Playbook

Most roadmaps stop at "train the model." In practice, 80% of real ML engineering is figuring out why a training run is quietly broken. Run this checklist in order before you ever touch a hyperparameter sweep:

1. **Overfit one single batch first.** Freeze your dataloader to a single batch of 8 to 32 examples and train until loss drives toward zero. If your model cannot memorize one batch, you have a bug in your loss, gradients, data pipeline, or masking. Never tune learning rates on broken code.
2. **Check the exact loss at initialization.** Before step 1, print the raw loss. For $C$-class classification with balanced classes, random-init cross-entropy should sit right around $\ln(C)$ (for CIFAR-10, $\ln(10) \approx 2.3026$). If you see `4.8` or `0.6`, your logits are mis-scaled, you applied softmax twice, or your targets are shifted.
3. **Inspect raw inputs right before the forward pass.** Save or plot a batch of tensors right before they enter `model(x)`. You would be amazed how many people spend days debugging an optimizer only to discover their normalization inverted the image or their attention mask was transposed.
4. **Assert tensor shapes explicitly.** Silent broadcasting in PyTorch (such as `(B, 1) + (B,)` quietly expanding to `(B, B)`) has killed more runs than bad architectures. Put shape assertions at module boundaries so illegal shapes crash immediately.
5. **Track gradient norms and update ratios.** Log global gradient norm and the ratio of parameter update size to parameter magnitude (a healthy ballpark is roughly $10^{-3}$). Spikes, zeros, or NaNs tell you where the math broke long before validation accuracy stalls.
6. **Change one variable at a time.** If you change the learning rate, batch size, warmup, and weight decay in the same run, you learned nothing whether accuracy went up or down.

## How to Actually Learn: Russian and Israeli Pedagogy

Default Western self-study is painfully passive: watch a video at 1.5x speed, highlight a PDF, feel smart for an hour, forget almost all of it by next Thursday. Two battle-tested traditions run in the exact opposite direction and map straight onto how serious researchers train.

### The Russian Method: Listochki, Oral Defense, and Depth Over Coverage

Elite Soviet and post-Soviet math schools (like Moscow School 57 and the programs built around Andrey Kolmogorov, Israel Gelfand, and Nikolai Konstantinov) treated mathematics as an apprenticeship in problem-solving rather than passive textbook reading.

* **Listochki (curated problem sheets):** Under Konstantinov's system, students rarely read standard textbook chapters. They received a sheet of hard, carefully sequenced theorems and problems with minimal instruction and were expected to derive the proofs themselves.
* **Kruzhok and oral cross-examination:** Students defended their proofs one-on-one in front of older students and mathematicians. There was no partial credit for plugging numbers into a formula; if there was a logical gap, the grader poked it until you fixed it.
* **Depth over coverage:** Spending two weeks tearing apart one concept (like SVD or backpropagation) from three angles beats skimming ten topics in the same window.

**How to run a solo *listochka* in ML:** Before you watch a lecture solution or open a reference repo, write down three to five escalating derivations or coding tasks on a blank sheet (for example: derive attention scaling by $\sqrt{d_k}$ from variance calculation; derive the Jacobian of softmax; implement causal masking without `torch.triu` bugs; prove why pre-norm stabilizes deep gradients better than post-norm). Work them completely cold. When you finish, explain your solution out loud to an empty room without notes. Every time you pause or say "and then it basically just works," you found a hole you have not actually closed.

### The Israeli Method: Havruta, Tachkir, and Rosh Gadol

Israeli technical and intellectual culture combines two habits that compound insanely fast: structured dialectical friction with peers and ruthless, ego-free post-mortems.

* **Havruta (paired dialectical study):** Studying alone makes it too easy to fool yourself. In *havruta*, two partners sit over the exact same primary text and actively challenge each other's interpretations, searching for evidence both to support and to break an argument. It turns reading into a three-way conversation between two minds and the source material.
* **Tachkir (structured briefing and debriefing):** Built into the Israeli Air Force and studied widely in organizational learning research, every operation starts with a pre-brief (clear goals and assumptions) and ends with a status-free, blameless debrief. The focus is double-loop learning: not just asking what broke, but whether your underlying assumptions were flawed from the start.
* **Rosh Gadol ("big head"):** Taking ownership beyond the narrow spec you were handed. Instead of blindly copying a paper's hyperparameters or accepting boilerplate, you question defaults and trace edge cases on your own initiative.

**How to run this in ML:** Find one serious peer and hold a weekly 45-minute *havruta* session on a paper or codebase where your explicit job is to attack each other's mental model. After every failed training run or finished phase, spend 10 minutes filling out a *tachkir* entry in your repo's `experiments.md`:

```markdown
### Tachkir: [Run ID / Date]
- Pre-brief hypothesis (with confidence):
- What actually happened (metrics + collapse/profiler checks):
- Which assumption was wrong (double-loop check):
- Single variable to change next:
```

## Accountability, Self-Incentivization, and Weekly Cadence

None of these courses will email you when you fall behind. Willpower is a terrible primary engine, especially if you are balancing university classes, contract work, or independent research. Build an external structure that makes skipping more annoying than sitting down to work.

### Built-In Course Friction

* **MIT 6.036** uses autograded problem sets, so you cannot bluff your way past an exercise.
* **Karpathy's series** is built explicitly as code-alongs; watching without typing leaves you with almost zero retention.
* **fast.ai** forces a working project in week one, killing the urge to hide in theory forever.
* **Self-imposed shipping gate:** At the end of every phase, publish a technical write-up explaining what you built, what failed, and why your fix worked. Writing exposes fuzzy thinking immediately and builds the exact portfolio signal frontier labs read.

### Proven Behavioral Tools

* **Financial commitment contracts (loss aversion):** Behavioral economics research (Kahneman and Tversky's roughly 2.25x loss aversion asymmetry, plus randomized trials on deposit contracts) shows that losing money stings far more than an equivalent reward feels good. Use [Beeminder](https://www.google.com/search?q=https%3A%2F%2Fwww.beeminder.com%2F) if you want a quantified graph that charges an escalating pledge whenever you derail on weekly commits or study hours, or [stickK](https://www.stickk.com/) (created by Yale behavioral economists) if you want a referee and an anti-charity penalty. You do not need to bet rent money; \$5 to \$25 per miss is enough to put you in the chair on a tired Tuesday.
* **WOOP and Implementation Intentions:** Research by Gabriele Oettingen (WOOP: Wish, Outcome, Obstacle, Plan) and Peter Gollwitzer shows that vague intentions ("I'll study ML more") collapse under fatigue, while explicit "If \[specific obstacle\], then I will \[concrete action\]" rules sharply increase follow-through. Write two or three if-then rules every Sunday night (for example: "If I finish dinner tired and reach for my phone, then I will open my terminal and run one 25-minute coding block before scrolling").
* **Public proof of work:** Tie your weekly target to a visible artifact: a GitHub commit graph, a Friday *tachkir* log pushed to this repo, or a short technical note. Quiet reputational stakes carry you through the weeks when internal motivation is zero.
* **Pacing and Modified Pomodoro:** Classic 25/5 Pomodoro is useful as an ignition switch when you are stalling, because anyone can commit to 25 minutes. However, cutting yourself off at 25 minutes right when you finally hold a proof or PyTorch computation graph in working memory destroys deep work. Use 25/5 only to break initial inertia, then shift into 50/10 or 90/20 focused blocks for derivations and debugging, with a hard stop when cognitive quality drops so you do not fry your nervous system by Thursday.
* **Active Recall, Flashcards, and Interleaving:** Passive rereading creates an illusion of competence. Use three concrete recall mechanics instead:
  * *Atomic flashcards (Anki):* Strictly for definitions, matrix identities, probability laws, and architectural mechanisms you keep forgetting. Keep every card atomic and written in your own words (bad card: "Explain everything about I-JEPA"; good card: "Why does I-JEPA update its target encoder via EMA instead of gradient descent?"). Use cloze deletions and "what breaks if we remove X?" prompts.
  * *Blank-sheet free recall:* Close the paper or lecture, write down the entire derivation or architecture diagram from memory on a blank page, then grade it in a different color against the source.
  * *Interleaving:* Mix problem types in review sessions (linear algebra, probability, and PyTorch debugging together) instead of doing 20 identical exercises in a row. Blocked practice trains muscle memory; interleaving trains your brain to pick the right tool from scratch.
* **Intervals, Long-Horizon Recall, and Returning to Old Work (Human Reinforcement Learning):** Real mastery is a spiral, not a one-pass conveyor belt. Schedule explicit return intervals (Day 1, Day 3, Day 7, Day 21, Day 60) to revisit core derivations and old repos. Coming back to your Phase 1 NumPy backprop or Phase 2 SVM *after* you have built a Transformer or JEPA in Phase 3 and 4 is massive leverage: you immediately spot sloppy assumptions you missed the first time, refactor old code cleanly, and compress the concepts into permanent intuition. Each return pass reinforces what works and prunes weak mental models, functioning as real reinforcement learning over your own knowledge base.
* **Environment friction design:** Leave your repo, editor, and current paper open the night before, and leave your phone in another room during deep work blocks. Make the right behavior the lowest-friction path in the room.

### A Repeatable 15 to 20 Hour Weekly Cadence

* **3 days (2 to 3 hours each): Math and Derivation Blocks.** Watch or read primary material, close it, and work the problem sheet or derivation by hand before touching code.
* **2 days (3 hours each): Implementation and Upsolving Blocks.** Code the phase target from scratch in NumPy or PyTorch, run gradient and shape checks, and debug cleanly.
* **1 session (45 minutes): Havruta Paper or Codebase Teardown.** Meet one serious peer (or record a spoken walkthrough if solo) and try to break every claim in one paper or module.
* **Friday (30 minutes): Public Commit and Tachkir Log.** Push your week's code, write your 10-minute blameless debrief, and set next week's if-then rules.

## What Frontier Labs (Like Anthropic) Actually Hire For

Read Anthropic's own job postings and careers guidance instead of listening to LinkedIn folklore:

* **What they actually require:** Strong Python, PyTorch or JAX fluency, distributed systems intuition, LLM training and evaluation experience, and RL fundamentals.
* **What is explicitly not required:** Formal credentials, a long publication list, or a PhD ("Strong candidates need not have...").
* **What carries the most weight:** "If you've done interesting independent research, written a thoughtful blog post, or contributed to open source, put that at the top of your resume."

Roughly half of Anthropic's technical staff had no prior ML experience before joining. What separates hired candidates from everyone else is demonstrated ability to think clearly through hard problems, debug messy systems, and ship verifiable work, not a polished transcript.

**What actually gets a technical post read by an engineer vs. closed in 10 seconds:** Skip the "In today's rapidly evolving AI landscape" intro. Open with the exact problem you tried to solve, the baseline you beat (or failed to beat), the code link, the ablation table, and the weirdest bug you hit along the way. Engineers can smell genuine contact with reality in the first two paragraphs.

## Reading List

### Books From the Pattik Shelf That Are Actually Worth Your Time

Raw technical skill without clear thinking, memory, communication, and time discipline hits a hard ceiling. These are books we have read and vetted at Pattik that serious students and builders will get real mileage out of.

* **Gödel, Escher, Bach: An Eternal Golden Braid** (Douglas Hofstadter): A deep dive into formal systems, recursion, self-reference, and how meaning emerges from meaningless symbols. If you want to think seriously about intelligence and computation, this rewires your head in the best way.
* **Zero to One: Notes on Startups, or How to Build the Future** (Peter Thiel, with Blake Masters): Sharp contrarian thinking on why copying existing consensus rarely creates real value. Directly useful for choosing research problems and projects that are actually interesting rather than crowded.
* **Writing on Both Sides of the Brain: Breakthrough Techniques for People Who Write** (Henriette Anne Klauser): Separates the generative writer from the internal editor so you stop stalling over blank pages. Practical leverage when writing technical blog posts, research notes, and paper breakdowns.
* **Super Memory - Super Student: How to Raise Your Grades in 30 Days** (Harry Lorayne): Concrete, no-nonsense mnemonic systems for locking in dense facts, terminology, and structures faster instead of rereading notes five times.
* **Miracle Math: How to Develop a Calculator in Your Head** (Harry Lorayne): Builds fast mental arithmetic fluency and number sense, which pays off constantly when sanity-checking orders of magnitude, parameter counts, and GPU memory budgets on the fly.
* **Speak to Win: How to Present With Power in Any Situation** (Brian Tracy): Straightforward playbook for structuring talks, holding an audience, and defending ideas clearly. Directly applicable to oral defenses, lab meetings, and technical interviews.
* **The Power of Charm: How to Win Anyone Over in Any Situation** (Brian Tracy and Ron Arden): Grounded breakdown of presence, listening, and persuasion. Strong technical work still needs human trust to get funded, adopted, or hired.
* **Time Power: A Proven System for Getting More Done in Less Time Than You Ever Thought Possible** (Brian Tracy): Concrete prioritization and time-blocking discipline for managing heavy workloads without burning weeks on low-leverage busywork.

### Essential Short Essays (Read Each in One Sitting)

* **You and Your Research** (Richard Hamming, Bell Labs): The clearest field guide ever written on problem selection and scientific ambition.
* **The Bitter Lesson** (Richard Sutton): Two pages that will save you months of building clever hacks that do not scale.
* **There's More to Mathematics Than Rigour and Proofs** (Terence Tao): The three-stage roadmap for turning formal math into real intuition.
* **Effective ML Revisited** (Yaron Minsky, Jane Street): Why designing invariants into your code beats debugging at runtime.
* **The Humble Programmer** (Edsger Dijkstra): On intellectual restraint, clean structure, and why simplicity is a prerequisite for reliability.

## The One-Sentence Summary

**MIT 18.06 + Harvard Stat 110 + MIT 6.036 + Stanford CS229 + Karpathy Zero to Hero + implement I-JEPA from scratch + pass every exit gate + run Russian, Israeli, and quant-calibrated feedback loops + write honestly about what broke** gives you a completely free path that is deeper than most CS degrees, forces real engineering at every stage, and produces the exact portfolio frontier labs say they want to see.

---

Maintained by **Pattik** (`https://github.com/PattikAI/no-bs-ml-roadmap`). If this saved you months of noise, star the repo, open a PR with a verifiable improvement, and ship your work.
