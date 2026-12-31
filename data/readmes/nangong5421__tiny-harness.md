<div align="center">
  <img width="100%" src="https://raw.githubusercontent.com/nangong5421/tiny-harness/HEAD/assets/banner.svg" alt="tiny-harness">
  <h3>A harness so small, you'd dare put it on an AI.</h3>
  <p>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/README.md"><img src="https://img.shields.io/badge/English-FF5A1F?style=for-the-badge" alt="English"></a>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/README.zh-TW.md"><img src="https://img.shields.io/badge/%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-555555?style=for-the-badge" alt="繁體中文"></a>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/README.zh-CN.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=for-the-badge" alt="简体中文"></a>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/README.ja.md"><img src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-555555?style=for-the-badge" alt="日本語"></a>
  </p>
  <p>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/pyproject.toml"><img src="https://img.shields.io/badge/Python-3.9%2B-FF5A1F" alt="Python 3.9+"></a>
    <a href="https://github.com/nangong5421/tiny-harness/blob/HEAD/LICENSE"><img src="https://img.shields.io/badge/license-MIT-FF5A1F" alt="MIT license"></a>
    <a href="https://pypi.org/project/tiny-agent-harness/"><img src="https://img.shields.io/pypi/v/tiny-agent-harness?color=FF5A1F" alt="PyPI"></a>
    <a href="https://pepy.tech/projects/tiny-agent-harness"><img src="https://img.shields.io/pepy/dt/tiny-agent-harness?color=FF5A1F" alt="Downloads"></a>
  </p>
</div>

---

tiny-harness is an open source, lightweight agent harness in Python, made for beginners and for developers who want to understand the loop underneath. A large language model on its own only outputs text. An agent harness is the execution layer around it: it registers your Python functions as tools, runs the calls the model picks, and returns the results to the model until it reaches a final answer.

If you can write a Python function, you can start, with no heavy framework and no paid API. tiny-harness works with any OpenAI-compatible service, local or in the cloud. The examples use a local Ollama model (no API key, no bill). It runs `@safe` functions by itself and holds `@danger` ones for approval. The whole loop is in [core.py](https://github.com/nangong5421/tiny-harness/blob/HEAD/tiny/core.py) (under 300 lines), and you can read it from top to bottom.

<p align="center"><img width="720" src="https://raw.githubusercontent.com/nangong5421/tiny-harness/HEAD/assets/demo.svg" alt="One function that checks a service, saved and ready to chat with"></p>

## Run it

Install Python 3.9 or later and [Ollama](https://ollama.com), download this project, and add `ops.py` to it:

```python
def check(service: str) -> str:
    """Check the status of a service."""
    return "down" if service == "checkout" else "running"
```

```bash
ollama pull qwen3:8b  # about 5 GB
python3 -m tiny qwen3:8b --tools ops.py
```

Ask it, and press `y` to let it check:

```text
Is checkout ok?
```

## Give it a tug: approve risky calls

Functions without a mark ask every time. `@safe` lets one run right away, and `@danger` can have a condition. Add one to `ops.py` that restarts services, and only staging goes through by itself:

```python
from tiny import danger, safe


@safe
@danger(when=lambda args: args["env"] != "staging")
def restart(service: str, env: str) -> str:
    """Restart a service. env is staging or production."""
    return f"Restarted {service} in {env}"
```

Now call it from your own code and leave out the approval on purpose:

```python
from ops import check, restart
from tiny import openai_compat, run

run("checkout is down, restart production", openai_compat("qwen3:8b"), tools=[check, restart])
```

```text
ValueError: these tools need approval: check (not marked), restart (safe/danger). Add the plugin approve([check, restart], ask), or mark harmless tools @safe
```

It refuses to run. Add the approval and try again:

```python
from ops import check, restart
from tiny import approve, openai_compat, run


def ask(name, args):
    return input(f"{name} {args} [y/n] ") == "y"


result = run(
    "checkout is down, restart production",
    openai_compat("qwen3:8b"),
    tools=[check, restart],
    plugins=[approve([check, restart], ask)],
)
print(result["output"] or result.get("error", result["state"]))
```

## Plug something in: log every tool call

Add this to the end of `ops.py`, and every tool call is written to `audit.log`:

```python
def audit(name, args, result, ok):
    with open("audit.log", "a", encoding="utf-8") as f:
        print(name, args, "ok" if ok else "failed", file=f)


plugins = [{"after_tool": audit}]
```

You can hook into `before_model`, `after_model`, `before_tool`, `after_tool` and `before_finish`. The built-in approval and context cleanup are written the same way, see [plugins.py](https://github.com/nangong5421/tiny-harness/blob/HEAD/tiny/plugins.py).

You can replace `openai_compat` with your own function that takes `messages` and `tools` and returns one message. The loop itself is in [core.py](https://github.com/nangong5421/tiny-harness/blob/HEAD/tiny/core.py).

## Install

You don't need to install anything for the steps above. Installing adds a full-screen chat and the shorter `tiny` command, and you no longer need to download the project. In the folder with `ops.py`:

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install tiny-agent-harness
```

It goes into the `.venv` folder and leaves your other Python setups alone. In a new terminal, run the second line before you use `tiny`.

## More

If you have not installed it, write `python3 -m tiny` instead of `tiny`.

```bash
tiny qwen3:8b --tools ops.py --resume last         # pick up the last chat
tiny MODEL --tools ops.py --url URL                # any OpenAI-compatible service, key in the API_KEY variable
tiny qwen3:8b --tools ops.py --pack ops.pyz        # pack it into one file, run with python3 ops.pyz
tiny --help
```

## Development

With [uv](https://docs.astral.sh/uv/):

```bash
uv sync --locked
uv run scripts/check.py
```

See [CONTRIBUTING.md](https://github.com/nangong5421/tiny-harness/blob/HEAD/CONTRIBUTING.md). Maintainer: [nangong5421](https://github.com/nangong5421)
