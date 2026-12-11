<p align="center">
  <img src="assets/header.png" alt="Hone" width="760" />
</p>

<h3 align="center">Агентная среда программирования на вашем компьютере</h3>

<p align="center">
  Читает код, правит файлы, запускает команды и делит большие задачи<br />
  между параллельными субагентами. Модели выбираете вы.
</p>

<p align="center">
  <a href="https://github.com/frostabuz/hone/releases/latest"><img alt="Последний релиз" src="https://img.shields.io/github/v/release/frostabuz/hone?style=flat-square&color=7c5cff&labelColor=15151c" /></a>
  <img alt="Windows 10 и 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-7c5cff?style=flat-square&labelColor=15151c" />
  <img alt="Node.js 20.11 или новее" src="https://img.shields.io/badge/Node.js-20.11%2B-7c5cff?style=flat-square&labelColor=15151c" />
</p>

<p align="center">
  <a href="https://github.com/frostabuz/hone/releases/latest/download/Hone-Setup.exe"><b>Скачать для Windows</b></a>
  &nbsp;·&nbsp; <a href="#установка">Установка</a>
  &nbsp;·&nbsp; <a href="#возможности">Возможности</a>
  &nbsp;·&nbsp; <a href="#скриншоты">Скриншоты</a>
  &nbsp;·&nbsp; <a href="#свои-агенты">Агенты</a>
  &nbsp;·&nbsp; <a href="#разработка">Разработка</a>
</p>

<p align="center">
  <img src="docs/screenshots/subagents.png" alt="Hone за работой" width="900" />
</p>

## Возможности

<table>
  <tr>
    <td valign="top" width="50%">
      <b>Параллельные субагенты</b><br />
      Главный агент поручает независимые части работы субагентам: изучить код, проверить изменение, внести точечную правку. Все работают одновременно, видны в диалоге, и любого можно открыть, чтобы посмотреть, что он сделал.
    </td>
    <td valign="top" width="50%">
      <b>Любая модель, любой провайдер</b><br />
      Anthropic, OpenAI, Google, OpenRouter и Ollama подключаются в один клик. <b>Add Custom Provider</b> добавляет любой сервер, совместимый с OpenAI или Anthropic: vLLM, LM Studio, LiteLLM, корпоративные шлюзы.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b>Мышление на виду</b><br />
      Рассуждения модели появляются по мере генерации. Для поддерживаемых моделей усилие мышления (Low, Medium, High) выбирается для каждого сообщения.
    </td>
    <td valign="top">
      <b>Многоуровневый системный промпт</b><br />
      Базовые инструкции Hone, активный агент, ваши инструкции, <code>AGENTS.md</code> проекта и сведения об окружении складываются в каждый запрос. Любой слой можно посмотреть в <b>Settings → System prompt</b>.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b>Разрешения без лишнего шума</b><br />
      Чтение разрешено, а правки и команды спрашивают подтверждение: diff или точная команда видны прямо в диалоге. Файлы вне проекта Hone без вопроса не трогает.
    </td>
    <td valign="top">
      <b>Собственные агенты</b><br />
      Главных агентов и субагентов можно создавать в приложении. Они хранятся в Markdown-файлах, которые удобно коммитить и передавать команде.
    </td>
  </tr>
</table>

## Установка

### Windows

<table>
  <tr>
    <td valign="top" width="24%"><b>Установщик</b><br />рекомендуется</td>
    <td valign="top"><a href="https://github.com/frostabuz/hone/releases/latest/download/Hone-Setup.exe"><code>Hone-Setup.exe</code></a> ставит Hone для текущего пользователя без прав администратора. Добавляет ярлык в меню «Пуск» и, по желанию, на рабочий стол, а также пункт <b>Open with Hone</b> в контекстном меню папок. Для удаления есть в <b>Параметры → Приложения</b>; настройки и диалоги остаются в <code>%USERPROFILE%\.hone</code>.</td>
  </tr>
  <tr>
    <td valign="top"><b>Портативная версия</b></td>
    <td valign="top"><code>Hone-portable.zip</code> на <a href="https://github.com/frostabuz/hone/releases/latest">странице релизов</a>. Распакуйте куда угодно и запустите <code>Hone.exe</code>.</td>
  </tr>
</table>

Hone открывается в собственном окне на базе Microsoft Edge, который входит в Windows 10 и 11 (если Edge нет, используются Chrome или Brave). При первом запуске приложение спросит папку проекта; сменить проект можно в любой момент кнопкой с папкой в левом нижнем углу. Когда вы закрываете окно, Hone завершается сам. Если установлен Git for Windows, команды выполняются в Git Bash, иначе в командной строке.

Файлы пока не подписаны цифровой подписью, поэтому при первом запуске Windows SmartScreen может показать **Windows защитила ваш компьютер**. Нажмите **Подробнее → Выполнить в любом случае**.

### Из исходников

Нужны [Node.js](https://nodejs.org) 20.11 или новее, Git (необязательно, для сведений о ветке) и [ripgrep](https://github.com/BurntSushi/ripgrep) (необязательно, ускоряет поиск). В командной строке Windows:

```bat
npm install
npm run build
npm start -- --dir "C:\Projects\my-app"
```

Hone откроется в браузере по адресу `http://localhost:4663`. Откройте **Settings → Models** (значок с ползунками в левом нижнем углу), подключите провайдера и начинайте работу.

Чтобы запускать Hone из любой папки, один раз выполните:

```bat
npm link
cd /d C:\Projects\my-app
hone
```

| Параметр | По умолчанию | Описание |
| --- | --- | --- |
| `--dir <путь>` | текущая папка | Проект, в котором работает Hone |
| `--port <n>` | `4663` | Порт; если он занят, берётся следующий свободный |
| `--no-open` | | Не открывать браузер |
| `--dev` | | Раздавать интерфейс из исходников с горячей перезагрузкой |

Переменная окружения `HONE_HOME` меняет место хранения настроек и сессий (по умолчанию `%USERPROFILE%\.hone`). Ключи `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY` и `OPENROUTER_API_KEY` подключают соответствующих провайдеров автоматически, а запущенный Ollama определяется сам. Пример для текущего окна командной строки:

```bat
set ANTHROPIC_API_KEY=ваш-ключ
```

## Попробовать без API-ключа

В репозитории есть скриптовая демо-модель, которая показывает мышление, параллельных субагентов и запросы разрешений.

```bat
npx tsx test\demo-llm.ts
```

Затем в Hone откройте **Settings → Models → Add Custom Provider** и укажите:

- Base URL: `http://127.0.0.1:4700/v1`
- Authentication: None

Нажмите **Test connection**, отметьте `hone-demo-pro` как модель с рассуждениями и добавьте провайдера. Попросите Hone добавить ограничение частоты запросов в API и наблюдайте за работой.

## Свои агенты

Агенты, созданные в приложении, сохраняются в `%USERPROFILE%\.hone\agents\<имя>.md`. Их также можно положить в `.hone\agents\` внутри проекта, чтобы поделиться с командой:

```markdown
---
title: Security reviewer
description: Use after changes to authentication or payments. Read-only.
mode: subagent
icon: shield-check
permissions:
  edit: deny
  command: ask
---

You review changes for security problems. Check input validation, authorization and secret handling, and report findings by severity with a concrete fix for each.
```

## Разработка

```bat
npm run dev
npm test
npm run typecheck
npm run build:windows
```

`npm run build:windows` собирает `dist\windows\Hone.exe` и `dist\windows\Hone-Setup-<версия>.exe`. Для установщика нужен [NSIS](https://nsis.sourceforge.io) (`makensis` в PATH). Сборка скачивает официальную среду Node.js для Windows, сверяет её с опубликованной контрольной суммой, встраивает в неё приложение и интерфейс и применяет значок и сведения о версии Hone.

| Папка | Содержимое |
| --- | --- |
| `server\` | Локальный HTTP-сервер, хост проекта, клиенты провайдеров, цикл агента, инструменты, разрешения и хранение сессий |
| `web\` | Интерфейс на React |
| `shared\` | Типы, общие для сервера и интерфейса |
| `desktop\` | Лаунчер для Windows, на котором работает `Hone.exe` |
| `packaging\windows\` | Значок приложения и сценарий установщика |
| `scripts\` | Скрипт сборки приложения для Windows |
| `test\` | Тесты и скриптовая демо-модель |
| `assets\`, `docs\` | Картинки для README |

## Безопасность

Hone слушает только `127.0.0.1`. Он принимает запросы, адресованные `localhost`, отклоняет запросы с других источников и требует специальный заголовок для любого изменения. API-ключи, введённые в приложении, хранятся в `%USERPROFILE%\.hone\config.json` с правами, ограниченными вашим пользователем; ключи из переменных окружения на диск не записываются.

## Скриншоты

<details>
<summary>Показать все скриншоты</summary>
<br />

<table>
  <tr>
    <td><img src="docs/screenshots/welcome.png" alt="Главный экран" /></td>
    <td><img src="docs/screenshots/thinking.png" alt="Мышление" /></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/permission.png" alt="Запрос разрешения" /></td>
    <td><img src="docs/screenshots/answer.png" alt="Готовый ответ" /></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/settings-menu.png" alt="Меню настроек" /></td>
    <td><img src="docs/screenshots/add-custom-provider.png" alt="Add Custom Provider" /></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/agents.png" alt="Агенты" /></td>
    <td><img src="docs/screenshots/system-prompt.png" alt="Системный промпт" /></td>
  </tr>
</table>

</details>
