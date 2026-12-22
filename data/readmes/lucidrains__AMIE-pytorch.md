<img src="./amie.png" width="450px"></img>

## AMIE & ResidencyRL - Pytorch

Implementation of <a href="https://www.nature.com/articles/d41586-024-00099-4">AMIE</a> (<a href="https://arxiv.org/abs/2401.05654">Towards Conversational Diagnostic AI</a>) and its follow-up <a href="https://arxiv.org/abs/2608.07418">ResidencyRL: Reinforcement Learning in Simulated Clinical Environments</a>, out of Google DeepMind and Google Research.

Includes:
- **AMIE**: multi-agent self-play (`ClinicalVignetteGenerator`, `PatientAgent`, `DoctorAgent`, `Moderator`, `Critic`), inner/outer self-play loops (`InnerSelfPlay`, `OuterSelfPlay` with SFT and optional DPO preference updates), and 3-step Chain-of-Reasoning online inference.
- **ResidencyRL**: 4-stage clinical scenario generation pipeline (US demographics, Big Five traits, 81 presenting complaints across 5 clinical categories, complexity levels 1–5, targeted history-taking & 9-category adversarial safety extensions, LLM-as-judge verification, and character-trigram TF-IDF deduplication), multi-turn telehealth environment (up to 60 turns + 8 `DocumentationAPI` tool calls with strict patient information isolation), partitioned 6-axis / 26-sub-axis + critical safety flag `ClinicalAutorater` ($\mathcal{R} = \mathcal{R}_{\text{primary}} - \mathcal{R}_{\text{penalty}} \in [-3, 3]$), and online multi-turn `GRPOLoss` / `ResidencyRL` optimization.

## Usage

```python
import torch
from AMIE_pytorch import AMIE, DialogueTurn

# wrap any causal LM + tokenizer; patient / judge / proposer accept any pydantic-ai model string
# ('google:...', 'openai:...', 'openai-chat:...', 'anthropic:...', 'gemini-cli:...'),
# pydantic-ai Agent, PyTorch Module, or Python callable
amie = AMIE(
    model = policy_lm,
    tokenizer = tokenizer,
    patient_llm = 'google:gemini-3.8-flash',  # or 'openai:gpt-4.1-mini'
    judge_llm = 'google:gemini-4-neon',       # or 'openai:gpt-4.1'
    proposer_llm = 'google:gemini-4-neon',
    max_turns = 60,
    max_tool_calls = 8,
    group_size = 4
)

# 1. synthesize, verify, and deduplicate clinical scenarios (telehealth / history-taking / adversarial)
scenarios = amie.vignette_generator(num_scenarios = 4, seed = 42)

# 2. ResidencyRL: online multi-turn GRPO update
optimizer = torch.optim.AdamW(policy_lm.parameters(), lr = 1e-5)
metrics = amie.residency_rl_step(scenarios, optimizer = optimizer)

# 3. AMIE: inner/outer self-play (SFT or DPO)
sp_metrics = amie.self_play_step(scenarios, optimizer = optimizer, use_dpo = False)

# 4. AMIE: 3-step Chain-of-Reasoning online inference
reply, steps = amie.infer([
    DialogueTurn(role = 'patient', content = 'My lips suddenly swelled up last night.')
])
```

## End-to-End Training (Gemini, OpenAI, or any Pydantic AI provider)

Run ResidencyRL (or AMIE self-play) end-to-end with [Pydantic AI](https://ai.pydantic.dev/) powering the patient simulator, scenario proposer/verifier, and clinical autorater against a local LoRA policy model:

```bash
# Gemini API (default: google:gemini-3.8-flash + google:gemini-4-neon)
GEMINI_API_KEY=... uv run train_residency.py --steps 10 --group_size 4

# OpenAI (or any OpenAI-compatible server via OPENAI_BASE_URL + openai-chat:*)
OPENAI_API_KEY=... uv run train_residency.py \
    --patient_model openai:gpt-4.1-mini \
    --judge_model openai:gpt-4.1 \
    --steps 10 --group_size 4

# Gemini CLI (Google AI Ultra OAuth)
GOOGLE_CLOUD_PROJECT=... uv run train_residency.py \
    --patient_model gemini-cli:gemini-3.8-flash \
    --judge_model gemini-cli:gemini-4-neon
```

Pass `--mode amie` (and optionally `--use_dpo`) to run AMIE self-play instead of ResidencyRL.

## Citations

```bibtex
@inproceedings{Tu2024TowardsCD,
    title   = {Towards Conversational Diagnostic AI},
    author  = {Tao Tu and Anil Palepu and Mike Schaekermann and Khaled Saab and Jan Freyberg and Ryutaro Tanno and Amy Wang and Brenna Li and Mohamed Amin and Nenad Toma{\vs}ev and Shekoofeh Azizi and Karan Singhal and Yong Cheng and Le Hou and Albert Webson and Kavita Kulkarni and S Sara Mahdavi and Christopher Semturs and Juraj Gottweis and Joelle Barral and Katherine Chou and Greg S. Corrado and Yossi Matias and Alan Karthikesalingam and Vivek Natarajan},
    year    = {2024},
    eprint  = {2401.05654},
    archivePrefix = {arXiv},
    primaryClass = {cs.AI},
    url     = {https://arxiv.org/abs/2401.05654}
}
```

```bibtex
@misc{lievin2026residencyrl,
    title   = {ResidencyRL: Reinforcement Learning in Simulated Clinical Environments},
    author  = {Valentin Li{\'e}vin and Samuel Schmidgall and Tim Strother and Alex Bijamov and Akshay Goel and Anil Palepu and Chunjong Park and Vahid Balazadeh and Min Woo Sun and Marius Guerard and Justin Chen and Dave Steiner and Vikram Dhillon and Ibrahim Azar and Akhil Mehta and Nicholas Spetsieris and Shilpan Shah and Maen Abdelrahim and Amit Dahiya and Yun Liu and Katherine Chou and Yossi Matias and Avinatan Hassidim and Dale R. Webster and Quoc V. Le and Raia Hadsell and Joelle Barral and Carey Radebaugh and Aleksandra Faust and Shekoofeh Azizi and Mike Schaekermann and Po-Hsuan Cameron Chen and Tao Tu and David Racz and Lin Yang},
    year    = {2026},
    eprint  = {2608.07418},
    archivePrefix = {arXiv},
    primaryClass = {cs.AI},
    url     = {https://arxiv.org/abs/2608.07418}
}
```
