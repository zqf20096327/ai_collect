# Clear Head

---

Atomic, evidence-based psychological techniques for Python.

[![PyPI](https://img.shields.io/pypi/v/clear-head)](https://pypi.org/project/clear-head/)
[![Python](https://img.shields.io/pypi/pyversions/clear-head)](https://pypi.org/project/clear-head/)
[![CI](https://img.shields.io/github/actions/workflow/status/snakerzr/clear-head/ci.yml?branch=main&label=CI)](https://github.com/snakerzr/clear-head/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/snakerzr/clear-head)](https://github.com/snakerzr/clear-head)
[![Pydantic v2](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/pydantic/pydantic/main/docs/badge/v2.json)](https://pydantic.dev)

**Clear Head** (`clear-head`) is a lightweight library: a collection of psychological techniques with one contract — **text in, validated Pydantic model out**.

Each technique ships with its prompt, output schema, and an evidence card you can read and change.

## Why Clear Head?

LLM-assisted psychological work is scattered across one-off papers and closed chatbots. Clear Head collects psychological techniques in one open library.

- **Easy to use:** runtime dependencies are `openai` and `pydantic`. Call a technique from your own app using a cloud or local LLM.
- **Easy to contribute:** a new technique is a schema, `prompt.toml`, `card.md`, and smoke cases.
- **Evidence-tracked:** cards say what is supported and explicitly what is not yet verified.
- **Easy to adapt:** keep the technique, adjust the prompt and schema wording for your setting.

## Install

Requires Python 3.12–3.14.

```bash
uv add clear-head
```

Or with `pip`:

```bash
pip install clear-head
```

## Quickstart

Set `OPENAI_API_KEY`. The model name below is an example. For OpenRouter, Ollama, or a custom client, see [docs/integrating.md](docs/integrating.md).

### Thought Record (`clear_head.cbt.thought_record`)

Extracts observable situation, automatic thought, and emotion without inventing missing fields.

```python
import asyncio

from openai import AsyncOpenAI

from clear_head.cbt.thought_record import Technique as ThoughtRecordTechnique
from clear_head.llm.openai import OpenAILLMClient


async def main() -> None:
    async with AsyncOpenAI() as client:
        llm = OpenAILLMClient(client=client, model="gpt-6-luna")
        technique = ThoughtRecordTechnique(llm)
        record = await technique(
            "My manager did not reply for two hours. I think I am getting fired. I feel anxious."
        )
        print(record.model_dump_json(indent=2))


asyncio.run(main())
```

Example output:

```json
{
  "situation": "manager did not reply for two hours",
  "thought": "I am getting fired",
  "emotion": "anxious"
}
```

## Safety & scope

Clear Head is not a medical device. It produces **draft analyses, not clinical diagnoses, therapy, or crisis assessments**. Strong clinical literature behind a technique does not make an LLM implementation clinically valid. If you surface outputs to end users, add your own crisis and safety screening and clear disclaimers. See each technique's `card.md` for known failure modes.

## Techniques

- **[Thought Record](src/clear_head/cbt/thought_record/card.md)** (`clear_head.cbt.thought_record` → `ThoughtRecordResult`) — situation, thought, and emotion from a short text.
- **[Evidence for and against](src/clear_head/cbt/evidence/card.md)** (`clear_head.cbt.evidence` → `EvidenceResult`) — points that support or soften a hot thought.
- **[Diagnosis of Thought](src/clear_head/cbt/dot/card.md)** (`clear_head.cbt.dot` → `DoTResult`) — distortion codes with structured reasoning.
- **[Cognitive Reframing](src/clear_head/cbt/reframe/card.md)** (`clear_head.cbt.reframe` → `ReframeResult`) — a more hopeful, realistic alternative to a negative thought.

## Datasets

Every technique includes synthetic examples for smoke tests. Some techniques can also download parsed external datasets; see the corresponding technique cards.

```python
from clear_head.cbt.dot import Dataset

smoke_cases = Dataset.load("synthetic")
external_cases = Dataset.load("thinking-traps")
```

## Contributing

To add a technique or run the local checks, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Examples

See [`examples/README.md`](examples/README.md) for interactive notebooks: basics, adapting Thought Record to a narrow task, and assembling an application flow. To run one technique over several texts, use `run_batch` as shown in [docs/integrating.md](docs/integrating.md).


## References

- Chen, Z., Lu, Y., & Wang, W. Y. (2023). Empowering Psychotherapy with Large Language Models: Cognitive Distortion Detection through Diagnosis of Thought Prompting. *Findings of EMNLP 2023*. [ACL Anthology](https://aclanthology.org/2023.findings-emnlp.284/)
- Sharma, A., Rushton, K., Lin, I. W., Wadden, D., Lucas, K. G., Miner, A. S., Nguyen, T., & Althoff, T. (2023). Cognitive Reframing of Negative Thoughts through Human-Language Model Interaction. *ACL 2023*. [ACL Anthology](https://aclanthology.org/2023.acl-long.555/)
- Sage, A., Keppens, J., & Yannakoudakis, H. (2025). A Survey of Cognitive Distortion Detection and Classification in NLP. *Findings of EMNLP 2025*. [ACL Anthology](https://aclanthology.org/2025.findings-emnlp.804/)

Clinical worksheets and further dataset papers are cited on each technique card.

## License

[MIT](LICENSE)
