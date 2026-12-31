# Промпт-компрессор (Prompt Compressor)

<!-- skills.sh -->
[![skills.sh](https://skills.sh/Stason1985/prompt-compressor)](https://skills.sh/Stason1985/prompt-compressor) · [каталог skills.sh](https://skills.sh/Stason1985/prompt-compressor) · [prompt-compressor-spru на npm](https://www.npmjs.com/package/prompt-compressor-spru)

## Установка в ИИ-агента (skills.sh)

```bash
npx skills add Stason1985/prompt-compressor
```

Сжимает размытый и длинный промпт в короткую полную задачу, не теряя факты, цифры и запреты. Установка скилла бесплатная.

Тот же скилл как npm-пакет (npx, без установки в проект):

```bash
npx prompt-compressor-spru --help
```


MCP-сервер и клиент, которые сжимают размытую формулировку задачи в короткую
команду — **не теряя** числа, имена, файлы, ссылки, ограничения и запреты.

- 🌐 Публичный MCP-эндпоинт: `https://optimizator-mcp.spru.run/mcp`
  (SSE: `https://optimizator-mcp.spru.run/sse`)
- 🔌 HTTP API: `https://optimizator-api.spru.run/` (заголовок `X-License-Key`)
- 🔑 Лицензия: ключ `PC-XXXX-XXXX-XXXX` из Telegram-бота, подставляется автоматически
- 🤖 Telegram-бот: [@szhmi_zadachu_bot](https://t.me/szhmi_zadachu_bot)
- 📄 Лендинг: <https://optimizator.spru.site/>

Реальный замер: 24 задачи, средняя экономия **20–22 %** токенов, ни одна задача
не стала длиннее. Примеры «до и после» — в [`examples/01-before-after.md`](examples/01-before-after.md).

## Что внутри

Репозиторий содержит только тонкий клиент: он поднимает stdio-транспорт и
перенаправляет вызовы инструментов на публичный MCP-эндпоинт. Ни API-ключей,
ни корпуса, ни моделей здесь нет.

| Файл | Что это |
|---|---|
| `mcp_server.py` | stdio-MCP-сервер: тонкий прокси на публичный эндпоинт |
| `server.json` | манифест сервера для официального MCP Registry |
| `configs/` | готовые конфиги для Claude Desktop, Cursor и VS Code |
| `examples/` | реальные примеры «до и после» |
| `requirements.txt` | зависимости (`mcp>=2`, `httpx`) |
| `.env.example` | пример переменных окружения (без ключей) |

## Инструменты

| Инструмент | Что делает |
|---|---|
| `spru_prepare` | Главный вход: сжатая версия задачи + факты + ограничения + уточняющие вопросы |
| `spru_squeeze` | Только сжатие: короткая команда + проверка сохранности фактов |
| `spru_coach` | Подсказки «как писать задачу»: что убрать, что добавить |
| `spru_decompose` | Разбор длинного опуса: центральная мысль, подзадачи, критерии готовности |

У `spru_prepare` и `spru_squeeze` есть параметр `level`: `none`, `low`,
`medium` (по умолчанию), `high`.

## Установка

### Вариант 0. Одна команда (без GitHub)

```sh
curl -fsSL https://optimizator-demo.spru.run/install.sh | sh
```

Скрипт скачивает архив, раскладывает файлы в `~/.prompt-compressor/`, печатает
готовый MCP-конфиг и проверяет связь с публичным MCP через `spru_squeeze` —
печатается реальный сжатый текст, процент экономии и список потерянных фактов.

Полезные флаги:

- `--check` — только проверка связи, ничего не устанавливается;
- `--client claude-code|claude-desktop|cursor|vscode|windsurf|continue` —
  дописать конфиг в конфигурацию клиента (с бэкапом `*.bak`);
- `--dir PATH` — другой каталог установки;
- `--no-config` — файлы разложить, конфиги клиентов не трогать.

Файлы отдельно:
`https://optimizator-demo.spru.run/prompt-compressor.zip` и
`https://optimizator-demo.spru.run/install.sh`.

Требуется только Python 3 (стандартная библиотека). Установка бесплатная —
платится использование (см. раздел «Лицензия и оплата»).

### Вариант 0.5. Через skills.sh или репозиторий GitHub

Репозиторий публичный: https://github.com/Stason1985/prompt-compressor

```sh
npx skills add Stason1985/prompt-compressor     # установка скилла в клиент
git clone https://github.com/Stason1985/prompt-compressor.git
```

Скилл лежит в `skills/prompt-compressor/SKILL.md`, скрипт сжатия — в
`skills/prompt-compressor/scripts/compress.py`. Устанавливается бесплатно,
сжатие идёт через MCP `https://optimizator-mcp.spru.run/mcp`. Лицензионный
ключ подхватывается автоматически (переменная окружения или файл), см. раздел
«Лицензия и оплата».

### Вариант 1. Удалённый эндпоинт (ничего ставить не нужно)

Скопируйте готовый конфиг и укажите свой путь к нему.

**Claude Desktop** (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "prompt-compressor": {
      "type": "http",
      "url": "https://optimizator-mcp.spru.run/mcp"
    }
  }
}
```

**Cursor** (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "prompt-compressor": {
      "url": "https://optimizator-mcp.spru.run/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "prompt-compressor": {
      "type": "http",
      "url": "https://optimizator-mcp.spru.run/mcp"
    }
  }
}
```

Готовые файлы лежат в `configs/`.

### Вариант 2. Локальный прокси (если клиент требует stdio)

```bash
pip install -r requirements.txt
python mcp_server.py
```

В конфиге клиента:

```json
{
  "mcpServers": {
    "prompt-compressor": {
      "command": "python",
      "args": ["/путь/к/репозиторию/mcp_server.py"],
      "env": {
        "SPRU_OPTIMIZER_MCP_URL": "https://optimizator-mcp.spru.run/mcp"
      }
    }
  }
}
```

Переменные окружения:

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `SPRU_OPTIMIZER_MCP_URL` | адрес публичного MCP-эндпоинта | `https://optimizator-mcp.spru.run/mcp` |
| `SPRU_OPTIMIZER_MCP_TOKEN` | необязательный токен, если сервер требует авторизацию | пусто |
| `SPRU_OPTIMIZER_LICENSE` | ключ лицензии (приоритет над файлом) | пусто |
| `SPRU_OPTIMIZER_LICENSE_FILE` | путь к файлу с ключом | `~/.prompt-compressor/license.json` |

## Использование через HTTP API

```bash
curl -sS https://optimizator-api.spru.run/squeeze \
  -H 'Content-Type: application/json' \
  -H 'X-API-Key: ВАШ_КЛЮЧ' \
  -d '{"task":"Сделай хук ... и красиво, получше, и уточни если что","level":"high"}'
```

Ключ лицензии выдаёт Telegram-бот, в репозитории ключей нет и быть не должно.
HTTP API принимает ключ и как `X-License-Key`, и как `X-API-Key`.

Ответ содержит `command`, `body`, `level`, `saving_pct`, `input_tokens`,
`output_tokens`, `entities`, `constraints`, `questions` и `safety`.

## Ограничения и честность

- Сжатие детерминированное, на правилах и локальных словарях — внешние LLM
  внутри не используются.
- Приоритет запретов и фактов: числа, имена, сроки, ссылки, файлы, телефоны,
  домены и формулировки «не публиковать» сохраняются на любом уровне сжатия.
  Если без потери факта сжать нельзя — сжатия не будет, а в ответе будет пометка.
- Публичный MCP-эндпоинт анонимный, лимит 60 запросов в минуту с одного IP.
- На коротких вводах (10–20 токенов) сжимать нечего; на плотных фактических
  задачах экономия меньше — 6–20 %. Сначала делайте замер на своих задачах.

Манифесты сервера опубликованы:

- `https://optimizator-mcp.spru.run/.well-known/mcp/server-card.json` — server card;
- `https://optimizator-mcp.spru.run/.well-known/ai-catalog.json` — каталог для
  агрегаторов (PulseMCP и подобных);
- `server.json` в этом репозитории — манифест для официального MCP Registry.

## Установка через npm и PyPI

Пакеты `prompt-compressor-spru` (CLI) и `prompt-compressor-spru-mcp` (stdio-прокси)
опубликованы в npm; `--check` — реальный вызов `spru_squeeze` через публичный MCP.

```sh
npx prompt-compressor-spru --check          # npm, CLI
npx -y prompt-compressor-spru-mcp           # stdio-прокси MCP
pipx install prompt-compressor-spru         # PyPI
prompt-compressor --client claude-code
```

Флаги: `--check`, `--client <claude-code|claude-desktop|cursor|vscode|windsurf|continue>`,
`--compress`, `--license <KEY>`, `--license-status`, `--license clear`, `--version`, `--help`.
Зависимостей нет.

## Лицензия и оплата

Установка бесплатная — платится использование. Ключ покупается в Telegram-боте
[@szhmi_zadachu_bot](https://t.me/szhmi_zadachu_bot) (команда `/buy`) и выдаётся
в формате `PC-XXXX-XXXX-XXXX`.

| Тариф | Цена | Что даёт |
|---|---|---|
| Пробный период | 0 ₽ | 3 дня, 20 сжатий в сутки |
| Пакет 100 | 100 ₽ | 100 сжатий, 7 дней |
| Пакет 300 | 300 ₽ | 300 сжатий, 30 дней |

Способ оплаты — Telegram Stars прямо в боте (работает в любой стране); для России —
ручной СБП по реквизитам, которые бот присылает по запросу. Годовых и корпоративных
тарифов нет.

Ключ подхватывается автоматически, передавать его руками в каждый запрос не нужно:

```bash
# переменная окружения (приоритет)
export SPRU_OPTIMIZER_LICENSE=PC-XXXX-XXXX-XXXX

# или файл: ~/.prompt-compressor/license.json  (ключ "license_key")
# путь файла меняется через SPRU_OPTIMIZER_LICENSE_FILE
```

Клиент сам подставляет заголовок `X-License-Key` при каждом обращении к API и MCP
(для SSE-MCP ключ идёт в `?license_key=`). Если доступ закончился, выводится
человеческое сообщение: что закончилось и где купить.

Ключ можно сохранить и посмотреть из CLI:

```bash
npx prompt-compressor-spru --license PC-XXXX-XXXX-XXXX   # сохранить (файл, права 0600)
npx prompt-compressor-spru --license-status                # план, остаток, срок
npx prompt-compressor-spru --license clear                 # удалить ключ
```

Примеры конфигов:

```json
// Claude Code — ~/.mcp.json
{
  "mcpServers": {
    "prompt-compressor": {
      "type": "http",
      "url": "https://optimizator-mcp.spru.run/mcp",
      "headers": { "X-License-Key": "${SPRU_OPTIMIZER_LICENSE}" }
    }
  }
}
```

```json
// Cursor — ~/.cursor/mcp.json
{
  "mcpServers": {
    "prompt-compressor": {
      "url": "https://optimizator-mcp.spru.run/mcp",
      "headers": { "X-License-Key": "${SPRU_OPTIMIZER_LICENSE}" }
    }
  }
}
```

```json
// VS Code — ~/.vscode/mcp.json
{
  "servers": {
    "prompt-compressor": {
      "type": "http",
      "url": "https://optimizator-mcp.spru.run/mcp",
      "headers": { "X-License-Key": "${SPRU_OPTIMIZER_LICENSE}" }
    }
  }
}
```

Подробности — на лендинге <https://optimizator.spru.site/>.

## Лицензия кода

Код клиента — MIT (см. [LICENSE](LICENSE)). Сам сервис — платный продукт,
его условия: <https://optimizator.spru.site/>.

© 2026 ИП Шакун Станислав Аркадьевич · ИНН 910308853108 · ОГРНИП 318910200037575 · Ялта
