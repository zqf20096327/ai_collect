# Imowledge
<div align="center">

<img src="https://github.com/user-attachments/assets/83ff9a6a-80c8-4f95-aee5-25f1dd3e1be4" alt="Imowledge: turn images into a searchable knowledge graph" width="85%">


[![PyPI](https://img.shields.io/pypi/v/imowledge)](https://pypi.org/project/imowledge/)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue)](https://pypi.org/project/imowledge/)
[![CI](https://github.com/pooyaphoenix/imowledge/actions/workflows/ci.yml/badge.svg)](https://github.com/pooyaphoenix/imowledge/actions)
[![License](https://img.shields.io/badge/license-Apache--2.0-green)](https://github.com/pooyaphoenix/imowledge/blob/main/LICENSE)

**[Quick start](#quick-start)** · **[Models](#choose-a-model)** · **[Commands](#commands)** · **[Python API](#python-api)** · **[فارسی](https://github.com/pooyaphoenix/imowledge/blob/main/README.fa.md)** · **[PyPI](https://pypi.org/project/imowledge/)**

</div>

---

**Image → knowledge.** Point it at diagrams, slides, tables, documents or photos and get a
searchable knowledge graph. Every result links back to the original image.

- Works with local Ollama models or any OpenAI-compatible API
- Keyword search (Persian aware) and optional semantic search
- 2D / 3D dashboard that works offline, with upload, edit, delete and reports
- One node per entity across images, so related images are connected
- Progress bar and detailed log; export to JSON, JSONL, CSV, Markdown, GraphML, Cypher, HTML
- Your own Pydantic schemas, and corrections that survive re-processing
- One folder of storage (SQLite + image copies), no database server

## Quick start

Needs Python 3.11+ and a vision model. With [Ollama](https://ollama.com):

```bash
ollama pull gemma4
pip install "imowledge[server]"      
export IMOWLEDGE_MODEL=ollama:gemma4

imowledge add ./my_images
imowledge search "authentication"
imowledge ask "Which services use Redis?"
imowledge serve              # open http://localhost:8000
```

### Docker

Put images in `./images`, then:

```bash
docker compose --profile ollama up -d --build
docker compose exec ollama ollama pull gemma4
docker compose exec imowledge imowledge add /images
```

Open http://localhost:8000. To use Ollama already running on your machine, leave out the
profile and set `OLLAMA_HOST=http://host.docker.internal:11434` (on Linux, Ollama must also
listen on an address the container can reach).

## Choose a model

Set `IMOWLEDGE_MODEL` or `--model` as `<provider>:<model>`. The model must accept images.
Global options go **before** the command. `imowledge providers` lists the variables.

| Value | Runs locally? | Rough hardware | Set first |
|---|---|---|---|
| `ollama:<model>` | ✅ Yes | 4B: 8 GB RAM · 12B: 16 GB (GPU advised) | `OLLAMA_HOST` (optional) |
| `lmstudio:<model>` | ✅ Yes | 4B: 8 GB RAM · 12B: 16 GB (GPU advised) | `LMSTUDIO_BASE_URL` (optional) |
| `vllm:<model>` | ✅ Yes | NVIDIA GPU, 16 GB+ VRAM for ~12B | `VLLM_BASE_URL` (optional) |
| `openai:<model>` | ❌ Cloud | Any computer | `OPENAI_API_KEY` |
| `anthropic:<model>` | ❌ Cloud | Any computer | `ANTHROPIC_API_KEY` |
| `gemini:<model>` | ❌ Cloud | Any computer | `GEMINI_API_KEY` |
| `openrouter:<model>` | ❌ Cloud | Any computer | `OPENROUTER_API_KEY` |
| `groq:<model>` | ❌ Cloud | Any computer | `GROQ_API_KEY` |
| `mistral:<model>` | ❌ Cloud | Any computer | `MISTRAL_API_KEY` |

Hardware figures are estimates for quantized models; they vary with model and image size.
Ollama also offers cloud-hosted models, which are not local. With any cloud model your images
and the known entity names are sent to that service (`add --no-link` keeps names out).
`vllm` uses port 8000 by default, so run `imowledge serve --port 8080` beside it.
Semantic search: `--embed-model ollama:bge-m3` (not available with `anthropic` or `groq`).

## Commands

```bash
imowledge add ./images --verify      # progress bar, live log, second accuracy pass
imowledge list
imowledge show <id>
imowledge edit <id> --title "New title"
imowledge edit <id> --from-file fix.json   # {"entities": [...], "relations": [...]}
imowledge remove <id>
imowledge entities redis --json
imowledge entity rename "Redis" "Redis Cache"
imowledge entity merge "Postgres" "PostgreSQL"
imowledge entity delete "Logo"
imowledge entity restore "Logo"      # undo rename / merge / delete
imowledge duplicates                 # merge suggestions
imowledge related <id>               # images sharing entities
imowledge search "login" --json
imowledge ask "Which services use Redis?"
imowledge report --out report.md
imowledge export data.json           # .jsonl .md .graphml .cypher .html .zip (CSV)
imowledge -v add ./images            # debug log on screen
imowledge --help                     # and: imowledge <command> --help
```

The full log is in `imowledge_data/imowledge.log`.

## Report metrics

Per model: processed and failed images, success rate, average / median / p95 seconds,
images per hour, valid-on-first-try rate, entities and relations per image, token use and
speed, and share of records you had to correct. These measure speed and reliability.
**They are not accuracy**: that needs hand-labelled images.

## Python

```python
from imowledge import Imowledge

kb = Imowledge("./knowledge", model="ollama:gemma4")
kb.add("./images")

for hit in kb.search("login"):
    print(hit.record.data["title"], hit.record.source, hit.record.image_path)

kb.entities("redis")                              # graph nodes with source images
kb.query(source="service", relationship="connects to", target="Redis")
kb.correct("<image id>", {"title": "Better title"})
kb.remove("<image id>")
kb.merge_entities("Postgres", "PostgreSQL")        # also rename_entity
kb.delete_entity("Logo"); kb.restore_entity("Logo")
kb.duplicates(); kb.related("<image id>"); kb.report()

from imowledge.export import export
export(kb.images(), "graph.html")                 # also .json, .graphml
```

## Your own schema

```python
from imowledge import Extraction

class Invoice(Extraction):
    vendor: str = ""
    total: float | None = None

kb = Imowledge(model="ollama:gemma4", schema=Invoice, instructions="Amounts are in euros.")
```

CLI: `imowledge --schema examples.invoice_schema:Invoice add ./invoices`

## How information is linked

- Each distinct image is stored once (by content hash).
- Named things (`identifiable`) become one node across images, ignoring case, spaces,
  hyphens and Persian/Arabic letter variants. Generic objects ("laptop") stay separate.
- A repeated relation is one edge that lists all its source images.
- New images are read with the known names as a hint, so spelling stays consistent.
- Renames, merges and deletions are reversible rules: extracted data is not destroyed.
  They apply by name, to every entity with that name.

## Limitations

- Accuracy depends on the model. Check numbers and arrow directions.
- Different names for one thing are only suggested (`duplicates`), not merged.
- Semantic search and graph building are in memory: meant for thousands of images, not millions.
- Images already stored are skipped; use `--force` after changing model or schema.
- Multi-page TIFF: first page only.
- The web service has **no authentication**. Keep it on localhost. Set
  `IMOWLEDGE_ALLOWED_HOSTS` if you serve it under another host name.

## Development

```bash
git clone https://github.com/pooyaphoenix/imowledge.git && cd imowledge
pip install -e ".[dev]"
ruff check . && pytest
```

## Contributing

Bug reports, ideas and pull requests are welcome in [Issues](https://github.com/pooyaphoenix/imowledge/issues).

## Contact

**Pooya Chavoshi** · [pooyachavoshi@gmail.com](mailto:pooyachavoshi@gmail.com) · [GitHub](https://github.com/pooyaphoenix)

## License

[Apache-2.0](https://github.com/pooyaphoenix/imowledge/blob/main/LICENSE). The bundled `force-graph` and `3d-force-graph` are MIT licensed.

