<p align="center">
  <picture>
    <source srcset="./docs/assets/banner.webp">
    <img src="https://raw.githubusercontent.com/AstrBotDevs/astrbot-plugin-sdk/main/docs/assets/banner.webp" alt="astrbot-plugin-sdk" width="100%">
  </picture>
</p>

<p align="center">
  <strong>Take <a href="https://github.com/AstrBotDevs/AstrBot">AstrBot</a> beyond chat with Python.</strong>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="https://astrbotdevs.github.io/astrbot-plugin-sdk/">Documentation</a> &nbsp;·&nbsp;
  <a href="https://github.com/AstrBotDevs/astrbot-plugin-sdk/tree/main/examples/hello">Hello example</a> &nbsp;·&nbsp;
  <a href="https://astrbotdevs.github.io/astrbot-plugin-sdk/ref/">API reference</a> &nbsp;·&nbsp;
  <a href="https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#从旧版迁移">Migration guide</a> &nbsp;·&nbsp;
  <a href="https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/README_zh.md">简体中文</a>
</p>

> [!NOTE]
> The AstrBot Plugin SDK is in technical preview. We’re working hard to make it more stable.
>
> We’re planning a unified `astr` CLI to speed up plugin development. You’ll be able to generate
> starter code from templates and use `develop` mode to run and test plugins without starting AstrBot Core.

## Quick start

You’ll need **Python 3.12+** and an
[AstrBot build with the SDK Bridge][setup]. The same plugin runs locally or remotely.

Create `data/plugins/astrbot_plugin_hello/` in your AstrBot installation and add two files.

**`main.py`** registers a command that greets the sender.

```python
from astrbot_plugin import MessageEvent, Star, on


class HelloPlugin(Star):
    @on.command("hello")
    async def hello(self, event: MessageEvent):
        yield event.plain_result(f"Hello, {event.message.sender.name}!")
```

**`metadata.yaml`** tells AstrBot to load `HelloPlugin` from `main.py`.

```yaml
schema_version: 2
name: astrbot_plugin_hello
desc: Greet the sender
author: AstrBot
version: 1.0.0
runtime:
  api: sdk
  entrypoint: main:HelloPlugin
```

Reload plugins in the AstrBot WebUI or restart AstrBot. Send `/hello` in WebChat.
If your display name is Moon, the plugin replies with `Hello, Moon!`

Want to change the greeting from the WebUI? The [Hello example][hello] adds a
[configuration schema][config] and reads the value from `self.config`.

## Add features

A command can `return` or `yield` a reply without extra permissions. Sending a
message immediately with `await event.reply(...)` requires `message.send`.
Declare any additional [capabilities][caps] in [`metadata.yaml`][metadata].

In the examples below, `ctx` stands for `self.context`.

| What you want to do | Python API | Capability |
| --- | --- | --- |
| [Match ordinary messages][messages] | `@on.message(regex=...)` | `message.receive` |
| [Wait for a follow-up][sessions] | `ctx.sessions.wait()` | `message.wait` |
| [Save plugin data][storage] | `ctx.storage.get()`, `ctx.storage.set()` | `storage.kv` (default) |
| [Generate or stream a reply][chat] | `ctx.models.chat()` | `models.chat` |
| [Give the agent a tool][tools] | `@on.tool(...)` | `llm.tool.register` |
| [Inspect model requests][hooks] | `@hooks.llm_request()` | `llm.observe` |
| [Run a turn or create an agent][agents] | `ctx.agent.run_turn()`, `ctx.agent.create()` | `agent.run` |

## Develop and run your plugin

**Editor setup** · Run `python -m pip install -e .` from the root of this SDK
repository in a virtual environment. Select that interpreter in your editor for
code completion. See the [typed examples][types] for handler signatures and the
[service protocols][contracts] for [testing without AstrBot][fake].

**Local plugins** · AstrBot creates a virtual environment for each local Runner
and installs the same version of `astrbot-plugin-sdk` that Core uses by default.
[List your plugin’s dependencies][deps] in the `project.dependencies` array in
`pyproject.toml`. AstrBot reads `requirements.txt` only if that array is missing or empty.

**Shared Runners** · [Compatible plugins][groups] can share a process, Python
environment, and event loop. Each plugin keeps its own grants. Run only trusted
plugins and test yours on its own to catch missing dependencies.

**Remote plugins** · Run the [WebSocket Runner][ws] in an environment you manage.
The plugin code stays the same. During Technical Preview, upgrade the Host and
Runner together. The [RPC v1][rpc] wire format can change between builds.

## SDK development

<details>
<summary>Run the SDK checks</summary>

Run `uv run --locked pre-commit install` once per clone. On each commit, Ruff
fixes lint issues and formats staged Python files. Review and stage any changes
before retrying the commit. To run the hooks on all tracked files, use
`uv run --locked pre-commit run --all-files`.

Pyright checks the SDK and examples in standard mode and `tests/typing` in
strict mode. Run the same checks as CI from the repository root.

```sh
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked pyright
uv run --locked pyright --verifytypes astrbot_plugin
uv run --locked --extra test pytest -q
```

</details>

<details>
<summary>Build the documentation</summary>

MkDocs renders the guides in `docs/` and generates the API reference from
the SDK signatures and docstrings selected in `docs/ref/`. Edit examples in
the Python docstrings, then preview the site or run the same build as CI.

```sh
uv run --locked --only-group docs mkdocs serve
uv run --locked --only-group docs mkdocs build --strict
```

Pull requests check the build. Each push to `main` publishes the generated
`site/` directory to [GitHub Pages](https://astrbotdevs.github.io/astrbot-plugin-sdk/).

</details>

<details>
<summary>Publishing a release</summary>

Maintainers must configure the `PYPI_TOKEN` Actions secret for
`astrbot-plugin-sdk` before the first release. For custom release notes, include
`changelogs/vX.Y.Z.md` in the commit to release.

Push a new stable version tag on the intended commit. For example, to release
`0.12.3` from the current commit, run

```sh
git tag v0.12.3
git push origin v0.12.3
```

The [release workflow][release] sets both the package and
Runner versions from the tag in the build checkout, without committing changes.
It runs the tests, verifies the installed wheel, attaches the wheel and source
distribution to the GitHub Release, then uploads the same files to PyPI.
If an upload fails, rerun the failed job to reuse the original build.

</details>

<sub>The banner’s Seio characters are based on [AstrBot Seio Stickers](https://github.com/AstrBotDevs/astrbot-seio-stickers) by 失效药片.</sub>

[setup]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/testing-guide.md
[hello]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/tree/main/examples/hello
[config]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#插件配置
[caps]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/capabilities-v1.md
[metadata]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/metadata-v2.md#capabilities
[messages]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#message-handler
[sessions]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/capabilities-v1.md#消息-1
[storage]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#插件-kv-存储
[chat]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/capabilities-v1.md#模型调用
[tools]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#tool-handler
[hooks]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#读取和修改-llm-请求
[agents]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-api-v1.md#独立-agent
[types]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/tests/typing/plugin.py
[contracts]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/src/astrbot_plugin/services/contracts.py
[fake]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/capabilities-v1.md#在本地测试服务调用
[deps]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/metadata-v2.md#选择-sdk-包版本
[groups]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/plugin-runtime-model.md#本地-runner-分组
[ws]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/transport-websocket.md#runner-cli
[rpc]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/docs/protocol-v1.md#版本兼容性
[release]: https://github.com/AstrBotDevs/astrbot-plugin-sdk/blob/main/.github/workflows/release.yml
