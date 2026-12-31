# Prismation Lens

**Русский** · [English](#english)

**Бесплатный экранный переводчик для игр на Windows: учите английский, не выходя из игры.**

*Free screen translator for PC games: learn English while you play. [Read in English](#english)*

Застряли на незнакомом слове посреди игры? Нажмите клавишу, и игра замрёт. Щёлкните по слову, нажмите Enter, и рядом появится перевод, который подходит именно к этой сцене. Нажмите ещё раз и играйте дальше с того же места.

> **Программа бесплатная и всегда такой останется.** Она для того и сделана, чтобы люди по всему миру могли учить английский, ничего за это не платя.
>
> Скачивайте её только здесь: [github.com/404diavol-dotcom/prismation-lens](https://github.com/404diavol-dotcom/prismation-lens). Если вы за неё заплатили — вас обманули.

![Как это выглядит в игре / How it looks in a game](images/demo.webp)
*Thief: игра замирает, выбор слов в рукописной записке, перевод, ещё одно слово, и игра идёт дальше. Запись показана целиком, без ускорения. / The game freezes, you pick words in a handwritten note, get an answer, add one more word, and the game goes on. The recording is complete and not sped up.*

![Перевод сразу нескольких слов / Several words translated at once](images/many-words.webp)
*Можно спросить сразу несколько слов: у слова и его перевода один номер и цвет. Рукописные записки тоже читаются. / Ask about several words at once: a word and its translation share a number and a colour. Handwritten notes work too.*

![Слово и его перевод выделены / A word and its translation stand out](images/point.webp)
*Наведите мышь на слово, и выделится его перевод. / Point at a word, and its translation stands out.*

![Выбор слов на застывшем кадре / Selecting words on the frozen frame](images/select.webp)
*Выбор слов на застывшем кадре. / Picking words on the frozen frame.*

![Японская вывеска, выделенная рамкой / Japanese sign selected with a frame](images/any-language.webp)
*Японская вывеска в Yakuza 0, обведённая рамкой. Снято в прошлой версии, теперь вместо линии номера и цвета. / A Japanese sign in Yakuza 0, selected with a frame. Taken in an earlier version: numbers and colours have replaced the line.*

## Русский

### Зачем это
Мне надоело, что для изучения языка по играм необходимо покупать утилиты для перевода, поэтому был создан Prismation Lens.

Я хотела создать универсальную и дешёвую программу, чтобы каждый мог учить английский в своих играх. Сама программа бесплатная, но для её работы необходим Gemini. Отвечает ваш собственный чат, ключ API не нужен.

### Кто это сделал
Проект спроектирован, собран и протестирован автором с использованием ИИ-инструментов (Claude, ChatGPT). Я реальный QA-инженер и постоянно работаю с ПО.

### Что понадобится
- Windows 11, 64-разрядная. На Windows 10 я программу не проверяла. Для стекла нужна видеокарта с поддержкой Direct3D 11 (уровень 11_0).
- Microsoft WebView2. В Windows 11 он уже есть, отдельный браузер ставить не нужно. Если его вдруг нет, возьмите [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) на сайте Microsoft.
- Аккаунт Google с доступом к [Gemini](https://gemini.google.com/).
- Английский язык в Windows, без него программа не увидит слова на экране. Добавить его можно здесь: Параметры → Время и язык → Язык и регион.

### Как установить
1. Скачайте архив из раздела [Releases](https://github.com/404diavol-dotcom/prismation-lens/releases/latest) и распакуйте в любую папку, куда можно записывать, например `C:\Games\Prismation`.
2. Запустите `Prismation.exe`. Если появится синее окно «Система Windows защитила ваш компьютер», нажмите «Подробнее», затем «Выполнить в любом случае». Прочитайте условия и согласитесь с ними. Откроются настройки, а возле часов появится значок с призмой.
3. Нажмите «Открыть чат», войдите в Google и создайте новый чат. Отправьте в него текст, который открывает кнопка «Промпт».
4. Скопируйте адрес этого чата в поле ссылки в настройках и сохраните.

Чат открывается в собственном окне программы, расширения браузера в нём не работают. Если пароль хранится в менеджере паролей, скопируйте его оттуда. Войти нужно один раз.

Свой чат заводить не обязательно. Без него всё тоже работает, просто вопросы будут попадать в новые чаты.

Чтобы программа запускалась вместе с Windows, включите это в настройках: «Запускать вместе с Windows». Если потом перенесёте папку с программой, включите ещё раз.

Хотите собрать программу из кода сами? Хватит одной команды, компилятор уже есть в Windows:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

Код лежит в `src`, каждая папка отвечает за своё: `Game` замораживает игру, `Recognition` находит слова, `Overlay` рисует карточку, `Look` отвечает за стекло, `Gemini` работает с чатом, `Forms` за окна настроек, `Windows` за вызовы системы, `App` соединяет всё вместе.

### Сколько памяти нужно
С открытой карточкой программа занимает около 600 МБ вместе с чатом Gemini. До первого перевода ей хватает 16 МБ, а между переводами около 6. Это замеры версии 1.7.1 на моём компьютере, у вас числа могут немного отличаться.

**Старая версия на Firefox** устарела и больше не поддерживается. Если она вам всё-таки нужна, последняя такая сборка, [1.2.3](https://github.com/404diavol-dotcom/prismation-lens/releases/tag/v1.2.3), лежит в старых релизах. Переходите с неё на новую? Распакуйте новую поверх и один раз войдите в Google заново. Папку `firefox-profile` после этого можно удалить.

### Как пользоваться
| Что сделать | Как |
|---|---|
| Заморозить игру | `` ` `` (слева от 1) |
| Перевести без паузы, в любой программе | ``Alt+` `` |
| Выбрать слово или убрать его | щёлкнуть по нему, любой кнопкой мыши |
| Выбрать фразу или любой текст, хоть японский | зажать кнопку мыши и обвести рамкой |
| Перевести выбранное | Enter |
| Отправить вопрос | Enter, ждать загрузки снимка не нужно |
| Вернуться в игру | `` ` ``, Esc или ✕ |

Слова и рамки можно сочетать в одном вопросе. Уже переведённое второй раз не спрашивается: просто выберите ещё слова и нажмите Enter.

### Новый интерфейс
С версии 1.7.0 от слов к переводам больше не тянутся линии. На странице, где много текста, они путались и закрывали его.

- **Номер и цвет.** У слова на экране и его перевода в карточке они одинаковые. Одному слову номер не нужен, хватает цвета.
- **Наведение.** Наведите мышь на слово, и выделится его перевод. Работает и наоборот: наведите на перевод, и выделится слово.
- **Ещё слова.** Выберите их, пока карточка открыта: старые переводы останутся, а номера продолжатся.
- **Рукописные записки.** Каждое слово можно выбрать щелчком, даже если Windows не понимает почерк. Прочитает его Gemini.
- **Карточка** встаёт рядом со словами и старается не закрывать текст. Её можно перетащить мышью или растянуть за правый нижний угол.

**HDR.** Если в Windows включён HDR, застывший кадр остаётся таким же ярким, как в игре. Но если сама игра захватывает экран целиком и выводит обычную картинку, монитор на мгновение переключит режим. Это заметно как короткий тёмный экран, и убрать его программа не может: помогает режим окна без рамки в настройках игры.

**Другие языки и необычные шрифты.** Сама программа распознаёт только английский. Но любой другой текст, хоть японскую вывеску, можно обвести рамкой, и нейросеть прочитает его по картинке.

**Не только игры.** ``Alt+` `` работает в браузере, видеоплеере, документе, где угодно. Ничего не замирает: программа делает снимок экрана, и слова выбираются на нём.

**Игры в окне.** Они замораживаются так же, как полноэкранные. Если хотите, чтобы Gemini знал, что перед ним именно игра, впишите имя её exe в `settings.txt`: `windowed_games=yakuza0.exe, mygame.exe`. Имя видно в Диспетчере задач на вкладке «Подробности». После этого закройте программу (правая кнопка по значку призмы → «Выход») и запустите снова. Файл лежит в `%LOCALAPPDATA%\Prismation` или рядом с программой, если вы храните его там.

### Настройки
Щёлкните левой кнопкой по призме возле часов. Здесь меняются язык, клавиши, ссылка на чат, размер текста, плотность стекла и запуск вместе с Windows. Там же можно решить, когда загружать Gemini:
- **Каждый раз.** Памяти уходит меньше всего, но чат при каждом переводе загружается заново. У меня это занимает около половины секунды, при медленном интернете выйдет дольше.
- **При первом.** До первого перевода память свободна, потом всё быстро.
- **Заранее.** Быстро с самого начала, но чат загружается ещё до первого перевода.

<img src="images/settings.png" width="420" alt="Окно настроек Prismation Lens">

Ответы приходят на языке интерфейса: на русском это перевод, на английском объяснение простыми английскими словами. Сменили язык — начните новый чат с новым промптом.

### В каких играх проверено
Протестировано в этих играх при разных условиях:

| Игра | При каких условиях |
|---|---|
| Yakuza 0 Director's Cut | полный экран, много диалогов, японские вывески |
| Bloodborne | порт на ПК на основе эмулятора, с ReShade |
| Red Dead Redemption 2 | субтитры на пёстром фоне |
| Demon's Souls | версия для PS5 на эмуляторе |
| MOUSE: P.I. For Hire | HDR через ReShade |
| Thief: The Dark Project Remastered | рукописные записки, полный экран, HDR через ReShade |

Какие трудности были в каждой и как они решились, написано в [GAMES.md](GAMES.md).

В других играх и программах тоже в теории всё должно работать. Если нет, прошу вас прислать отчёт об ошибке: в настройках есть кнопка «Сообщить об ошибке».

### Важно знать
- **Только одиночные игры.** Программа останавливает процесс игры. В сетевой игре из-за этого может оборваться соединение, а античит может выдать бан. Сетевые игры лучше сразу вписать в строку `no_freeze` в `settings.txt`.
- **Правила Google.** Программа вставляет вопрос на страницу Gemini и читает ответ, а отправляете его вы сами. Условия Google ограничивают автоматический доступ к сервисам, поэтому решайте сами, подходит ли вам такой способ.
- **Вход в Google.** Он хранится в папке `webview2-profile` в `%LOCALAPPDATA%\Prismation` или рядом с программой, если там лежит `settings.txt`. Никому не передавайте эту папку.
- **Предупреждение Windows.** У программы нет платного сертификата издателя, поэтому при первом запуске SmartScreen может предупредить вас. Что нажать, написано в разделе «Как установить», а как проверить файл, ниже.
- **Игра запущена от имени администратора?** Тогда и программу нужно запустить так же.

### Приватность
Программа работает полностью локально, на вашем компьютере. Она не собирает телеметрию и не передаёт никаких данных автору, у проекта даже нет своего сервера.

Наружу уходит только ваш вопрос: снимок экрана, название окна и выбранные слова отправляются в ваш собственный чат Gemini. Там действуют правила конфиденциальности Google.

Снимки последних переводов в играх хранятся только у вас, в папке `bug-report`, чтобы их можно было приложить к отчёту об ошибке. Они занимают не больше 50 МБ, старые удаляются сами. Из других программ снимки не сохраняются. Отключить это можно строкой `screenshots_mb=0` в `settings.txt`.

### Отказ от ответственности
Программа предоставляется «как есть» (AS IS), без каких-либо гарантий. Вы используете её на свой страх и риск. Автор не несёт ответственности за блокировки аккаунтов, баны в играх, потерю данных и любые иные последствия. Проект не связан с Google, Mozilla, Microsoft и издателями игр.

### Как убедиться, что файл настоящий
Релизы собирает [GitHub Actions](.github/workflows/release.yml) прямо из кода этого репозитория, и GitHub подписывает запись о том, откуда взялся файл. Проверить свою копию можно через [GitHub CLI](https://cli.github.com/):

```powershell
gh attestation verify Prismation.exe --repo 404diavol-dotcom/prismation-lens
```

### Если что-то не так
- **Игра сворачивается при переводе.** Так делают игры на SDL, например порт Bloodborne. Помогает переменная среды `SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0`. После этого перезапустите игру и её лаунчер.
- **Игра зависает на паузе.** Поставьте в `settings.txt` значение `freeze_delay_ms=800`.
- **Gemini не открывается.** Проверьте вход: правая кнопка по призме → «Открыть чат Gemini».
- **Нашли ошибку?** Нажмите в настройках «Сообщить об ошибке». Откроются форма на GitHub (для неё нужен аккаунт) и папка со снимками последних переводов и журналом `log.txt`. Перетащите в форму журнал и подходящий снимок. Сама программа ничего не отправляет. Отчёт увидят все, поэтому сначала проверьте, нет ли на снимке личного.

---

## English

**A free screen translator for PC games on Windows that helps you learn English while you play.**

Stuck on a word in the middle of a game? Press a key and the game freezes. Click the word, and an explanation that fits this very scene appears next to it. Press the key again and keep playing from the same moment.

> **The program is free and always will be.** That is the whole point: people all over the world should be able to learn English without paying for it.
>
> Download it only here: [github.com/404diavol-dotcom/prismation-lens](https://github.com/404diavol-dotcom/prismation-lens). If you paid for it, you were scammed.

### Why
I was tired of having to buy translation tools just to learn a language through games, so Prismation Lens was created.

I wanted to create a universal and cheap program so that everyone can learn English in their own games. The program itself is free, but it needs Gemini to work. The answers come from your own chat, no API key needed.

### Who made it
The project was designed, built and tested by the author using AI tools (Claude, ChatGPT). I am a real QA engineer and work with software all the time.

### What you need
- 64-bit Windows 11. I have not tested Windows 10. Glass requires a GPU with Direct3D 11 feature level 11_0.
- Microsoft WebView2. Windows 11 already has it, so no separate browser is needed. If it is missing, get the [Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) from Microsoft.
- A Google account with access to [Gemini](https://gemini.google.com/).
- English added in Windows, otherwise the program cannot find words on the screen: Settings → Time & language → Language & region.

### Setup
1. Download the archive from [Releases](https://github.com/404diavol-dotcom/prismation-lens/releases/latest) and unpack it to any folder you can write to, such as `C:\Games\Prismation`.
2. Start `Prismation.exe`. If a blue "Windows protected your PC" window appears, click "More info", then "Run anyway". Read the terms and accept them. The settings open, and a prism icon appears near the clock.
3. Click "Open chat", sign in to Google and create a new chat. Send it the text that the "Prompt" button opens.
4. Copy the address of that chat into the link field in the settings and save.

The chat opens in the program's own window, and browser extensions do not work there. If your password is in a password manager, copy it from there. You only sign in once.

You don't have to set up a chat of your own. Everything works without it, the questions just go to new chats.

To start the program with Windows, turn on "Start with Windows" in the settings. If you move the program folder later, turn it on again.

To build the program from the code yourself, one command is enough, since the compiler comes with Windows:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

The code is in `src`, one folder for each job: `Game` freezes the game, `Recognition` finds the words, `Overlay` draws the card, `Look` makes the glass, `Gemini` works with the chat, `Forms` holds the settings windows, `Windows` talks to the system, and `App` ties it all together.

### How much memory it needs
With the card open, the program takes about 600 MB together with the Gemini chat. Before the first translation it needs only 16 MB, and between translations about 6. I measured version 1.7.1 on my own computer, so your numbers may differ a little.

**The old Firefox version** is outdated and no longer supported. If you still need it, the last such build, [1.2.3](https://github.com/404diavol-dotcom/prismation-lens/releases/tag/v1.2.3), is in the old releases. Moving from it to the new one? Unpack the new version over it and sign in to Google once more. After that you can delete the `firefox-profile` folder.

### How to use it
| What to do | How |
|---|---|
| Freeze the game | `` ` `` (left of 1) |
| Look up a word in any program, without a pause | ``Alt+` `` |
| Pick a word, or drop it | click it, with either mouse button |
| Pick a phrase or any text, even Japanese | hold a mouse button and draw a frame |
| Ask about your choice | Enter |
| Send the question | Enter, no need to wait for the screenshot to upload |
| Return to the game | `` ` ``, Esc or ✕ |

You can mix words and frames in one question. Nothing is asked twice: just pick more words and press Enter.

### The new interface
Since version 1.7.0 there are no more lines between words and translations. On a page full of text they got tangled and covered it.

- **A number and a colour.** A word on the screen and its translation on the card share them. A single word needs no number, the colour is enough.
- **Pointing.** Point at a word, and its translation stands out. It works the other way round too: point at a translation, and the word stands out.
- **More words.** Pick them while the card is open: the earlier translations stay and the numbers go on.
- **Handwritten notes.** You can click any word, even if Windows cannot make out the handwriting. Gemini will read it.
- **The card** opens next to the words and tries not to cover the text. You can drag it with the mouse or stretch it by its lower right corner.

**HDR.** If HDR is on in Windows, the frozen frame stays as bright as the game itself. But if the game takes over the whole screen and shows an ordinary picture, the display switches modes for a moment. You see it as a short dark screen, and the program cannot remove it: borderless window mode in the game settings helps.

**Other languages and unusual fonts.** The program itself reads only English. But you can draw a frame around any other text, even a Japanese sign, and the AI will read it from the picture.

**Not only games.** ``Alt+` `` works in a browser, a video player, a document, anywhere. Nothing freezes: the program takes a picture of the screen, and you pick words on it.

**Games in a window.** They freeze just like fullscreen ones. If you want Gemini to know it is looking at a game, add its exe name to `settings.txt`: `windowed_games=yakuza0.exe, mygame.exe`. You can find the name in Task Manager, on the Details tab. Then close the program (right-click the prism → "Exit") and start it again. The file is in `%LOCALAPPDATA%\Prismation`, or next to the program if you keep it there.

### Settings
Left-click the prism near the clock. Here you change the language, the keys, the chat link, the text size, the glass density and whether the program starts with Windows. You also decide when Gemini loads:
- **Every time.** Uses the least memory, but the chat loads again for each translation. For me that takes about half a second, and longer on a slow connection.
- **On first use.** No memory is used until the first question, then everything is fast.
- **In advance.** Fast from the start, but the chat is loaded before you need it.

Answers follow the interface language: in English you get an explanation in simple English, in Russian you get a translation. If you switch the language, start a new chat with the new prompt.

### Tested games
Tested in these games under different conditions:

| Game | Under what conditions |
|---|---|
| Yakuza 0 Director's Cut | fullscreen, lots of dialogue, Japanese signs |
| Bloodborne | PC port based on an emulator, with ReShade |
| Red Dead Redemption 2 | subtitles over a busy background |
| Demon's Souls | the PS5 version on an emulator |
| MOUSE: P.I. For Hire | HDR through ReShade |
| Thief: The Dark Project Remastered | handwritten notes, fullscreen, HDR through ReShade |

[GAMES.md](GAMES.md) tells what was tricky in each of them and how it was solved.

In theory, everything should work in other games and programs too. If it does not, please send a bug report: there is a "Report a bug" button in the settings.

### Good to know
- **Single-player games only.** The program stops the game's process. In an online game this can drop your connection, and an anti-cheat can ban you. It is best to list online games in the `no_freeze` line of `settings.txt` right away.
- **Google's terms.** The program pastes the question into the Gemini page and reads the answer; you send it yourself. Google's terms restrict automated access, so decide for yourself whether this suits you.
- **Your Google sign-in.** It is kept in the `webview2-profile` folder in `%LOCALAPPDATA%\Prismation`, or next to the program if `settings.txt` is there. Never share that folder.
- **Windows warning.** The program has no paid publisher certificate, so SmartScreen may warn you on first start. "Setup" says what to click, and you can check the file as described below.
- **Is the game running as administrator?** Then start the program the same way.

### Privacy
The program runs entirely on your own computer. It collects no telemetry and sends no data to the author; the project does not even have a server.

The only thing that leaves your computer is your question: the screenshot, the window title and the selected words go to your own Gemini chat, where Google's privacy policy applies.

Pictures of your latest translations in games are kept only on your computer, in the `bug-report` folder, so that you can add them to a bug report. They take up to 50 MB, and the oldest are deleted automatically. Nothing is kept from other programs. To turn this off, set `screenshots_mb=0` in `settings.txt`.

### Disclaimer
The program is provided "AS IS", without warranty of any kind, and you use it at your own risk. The author is not liable for account suspensions, bans in games, loss of data or any other consequences. The project is not affiliated with Google, Mozilla, Microsoft or any game publisher.

### Is this file genuine?
Releases are built by [GitHub Actions](.github/workflows/release.yml) straight from the code in this repository, and GitHub signs a record of where the file came from. You can check your copy with [GitHub CLI](https://cli.github.com/):

```powershell
gh attestation verify Prismation.exe --repo 404diavol-dotcom/prismation-lens
```

### If something goes wrong
- **The game minimizes itself.** SDL games do this, the Bloodborne port for example. Set the environment variable `SDL_VIDEO_MINIMIZE_ON_FOCUS_LOSS=0`, then restart the game and its launcher.
- **The game hangs when paused.** Set `freeze_delay_ms=800` in `settings.txt`.
- **Gemini does not open.** Check that you are signed in: right-click the prism → "Open Gemini chat".
- **Found a bug?** Press "Report a bug" in the settings. It opens a form on GitHub (you need an account there) and a folder with pictures of your latest translations and `log.txt`. Drag the log and the right picture into the form. The program sends nothing by itself. Reports are public, so check the picture for anything personal first.

---

## Лицензия / License
[PolyForm Noncommercial 1.0.0](LICENSE). Программу можно использовать, изменять и передавать другим в некоммерческих целях. Продавать её нельзя. Исходный код открыт для всех.

[PolyForm Noncommercial 1.0.0](LICENSE). You may use, change and share the program for noncommercial purposes. You may not sell it. The source code is open for everyone to read.

[Сторонние материалы / Third-party notices](THIRD-PARTY.txt) · [Журнал изменений / Changelog](CHANGELOG.md)

Copyright (c) 2026 404diavol-dotcom

## Нумерация версий / Versioning

| Часть / Part | Когда меняется | When to increment |
| --- | --- | --- |
| X.0.0 | Масштабная переработка и оптимизация программы с проверкой совместной работы функций | Major redesign and optimization across the application, including integration checks |
| 1.X.0 | Новая функция или значительное изменение одной части программы, например новый движок стекла | New feature or substantial change within one subsystem, such as a new glass renderer |
| 1.4.X | Исправление ошибки без новых функций | Bug fixes and hotfixes without new features |
