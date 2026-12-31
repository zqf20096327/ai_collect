# h-link

**你在一個網頁上看圖、寫註記，AI Agent 就會自動醒來修改。**
製作影片和遊戲都適用，最常用到的就是一個「註記」按鈕。

[English README](README.en.md)

![h-link：在畫面上留下一個註記，AI Agent 就醒來工作](docs/h-link-cover.jpg)

## h-link 和 XSheet Studio 有什麼不同

這個 repo 包含兩個工具，兩者可以分開使用：

- **h-link** 是用來審稿與溝通的網頁。AI Agent 把作品放上來後，你在畫面上寫註記，它讀完就會動手修改。
- **XSheet Studio** 是用來製作動畫的編輯器。你可以把 AI 生成的靜態圖放進去，自行調整或請 Agent 調整角色、光線、走位和對嘴，再匯出成 MP4。

| | h-link | XSheet Studio |
|---|---|---|
| 誰動手修改 | AI Agent 依照你的註記修改 | 你在編輯器裡直接調整，也可以請 Agent 調整 |
| 處理什麼內容 | 圖片、提示詞、影片、遊戲畫面，不論用什麼工具製作都可以 | 用靜態圖組成的賽璐珞動畫 |
| 最後得到什麼 | 每一段都經過你確認的作品和審核紀錄 | 一支 MP4 動畫 |
| 需要安裝 | Python 3.9 以上 | Python 3.9 以上、ffmpeg 和 `requirements.txt` 裡的套件 |

**什麼情況用哪一個**

| 你的情況 | 建議工具 |
|---|---|
| 請 AI Agent 做影片，想逐段確認分鏡、提示詞和成品 | h-link 影片版 |
| 請 AI Agent 做遊戲，想對照視覺草稿和實際的遊戲畫面 | h-link 遊戲版 |
| 手上有角色和背景的靜態圖，想讓它們動起來、說話 | XSheet Studio |
| 想改天氣、走位或台詞，但是不想重新生成影片 | XSheet Studio |
| 用 XSheet Studio 做動畫，同時想逐段審稿 | 兩個一起用：在 XSheet Studio 製作，再把匯出的影片放到 h-link 註記 |

![h-link 遊戲版的實際畫面：對照遊戲畫面和視覺草稿，直接在第 1 關寫下要修改的 UI](docs/h-link-board.jpg)

*h-link 遊戲版的實際使用畫面。綠色「Game」是實際的遊戲畫面，黃色「視覺」是視覺草稿，畫面中央正在撰寫一則註記。*

## 一句話就能開始

[下載並放好](#選一個版本下載)以後，直接對你的 AI Agent 說：

| 你想做什麼 | 對 Agent 說 |
|---|---|
| 做影片 | 「使用 h-link 來完成這部影片，主題是＿＿。」 |
| 做遊戲 | 「使用 h-link 來完成這個遊戲，玩法是＿＿。」 |
| 做 2D 動畫 | 「使用 XSheet 來完成這部 2D 動畫，內容是＿＿。」 |

把＿＿換成你的想法就可以，缺少的資料 Agent 會再問你。如果 Agent 沒有認出 h-link，請它先讀 h-link 資料夾裡的 `SKILL.md`；如果沒有認出 XSheet，請它先讀 XSheet Studio 資料夾裡的 `AGENTS.md`。

## h-link 解決什麼問題

跟 AI Agent 一起製作影片或遊戲時，你通常要在 VS Code、終端機、資料夾和播放器之間反覆切換，還要用文字描述「第三張圖左邊那隻手」。

h-link 把這些流程整合進一個網頁：

| 平常的做法 | 使用 h-link |
|---|---|
| 圖片、提示詞、影片散落在不同資料夾 | 每一段的圖片、提示詞、影片和定稿都在同一頁 |
| 用文字描述哪裡要改 | 直接點擊畫面註記，圖片和影片都能拖曳框選 |
| 改十個地方，就要來回溝通十次 | 一次寫完註記，Agent 就會一次全部修改 |
| 必須回到終端機打字，Agent 才會繼續 | 按下「結束註記」，Agent 就會自動醒來 |
| 容易忘記哪一版已經確認過 | 按下「通過」留下紀錄，只要內容改過就自動變回待審核 |

你只要開一個終端機或 VS Code，讓 Agent 在裡面工作就好。你負責檢視和決定。

## 怎麼運作

![在圖片上框選外套，寫下要改的地方](docs/h-link-note.jpg)

1. **Agent 把作品放上網頁**，接著開始等你。網頁右上角會顯示「Agent 等你註記」。
2. **你按下「註記」**，點擊圖片、影片或文字，寫下要修改的內容；沒有問題的地方就按「通過」。
3. **你按下「結束註記」**，Agent 大約一秒內就會醒來，並讀取每一則註記對應的段落、檔案、秒數和框選範圍。
4. **Agent 修改完成後回覆每一則註記**，網頁會顯示「有新版」，你再檢視一次。

等待期間，Agent 只是讓一個小程式監看本機檔案，不會消耗 token。只能在前景等待的 Agent，每次逾時後重新等待會用到少量 token。

![按下「結束註記」後，網頁顯示已送出，Agent 開始讀取](docs/h-link-sent.jpg)

## 選一個版本下載

| 套件 | 適用情境 | 下載連結 |
|---|---|---|
| **h-link 影片版** | 短片、動畫、Vlog、廣告、教學影片。步驟：分鏡 → 提示詞 → 影片 → 定稿 | [下載 ZIP](https://github.com/lovemage/xsheet-studio/releases/latest/download/h-link-film.zip) |
| **h-link 遊戲版** | 網頁遊戲、小遊戲、原型。步驟：計畫 → 畫面 → 製作 → 定稿 | [下載 ZIP](https://github.com/lovemage/xsheet-studio/releases/latest/download/h-link-game.zip) |
| **賽璐珞動畫編輯器（XSheet Studio）** | 用 AI 靜態圖製作可精細調整的動畫 | [下載 ZIP](https://github.com/lovemage/xsheet-studio/releases/latest/download/cel-editor.zip) |
| **三合一** | 同時需要這三個工具 | [下載 ZIP](https://github.com/lovemage/xsheet-studio/releases/latest/download/all-in-one.zip) |

兩個版本的 h-link 都只需要 Python 3.9 以上，不需要安裝其他套件。影片版和遊戲版的網頁介面相同，差別在於流程步驟與提供給 Agent 的說明。

### 使用 git clone

影片版和遊戲版請在你的專案資料夾裡執行。賽璐珞動畫編輯器和三合一是獨立的專案，請在你想存放它們的位置執行。選擇需要的那一行指令就好：

```bash
# 影片版
git clone -b h-link-film --single-branch --depth 1 https://github.com/lovemage/xsheet-studio.git .claude/skills/h-link-film

# 遊戲版
git clone -b h-link-game --single-branch --depth 1 https://github.com/lovemage/xsheet-studio.git .claude/skills/h-link-game

# 賽璐珞動畫編輯器
git clone -b cel-editor --single-branch --depth 1 https://github.com/lovemage/xsheet-studio.git xsheet-cel-editor

# 三合一
git clone --depth 1 https://github.com/lovemage/xsheet-studio.git
```

## 三分鐘開始

**1. 把 skill 交給你的 Agent**

- Claude Code：影片版和遊戲版放在專案的 `.claude/skills/` 裡（上面的 `git clone` 指令已經放好），Claude Code 會自動讀取。如果你是下載 ZIP，解壓縮後會得到 `h-link-film` 或 `h-link-game` 資料夾，請把整個資料夾放進去。
- 三合一：skill 已經在 `xsheet-studio/.claude/skills/` 裡，請直接在 `xsheet-studio` 資料夾中開啟 Agent（ZIP 解壓縮後的資料夾名稱是 `all-in-one`）。
- Codex、Cursor、Antigravity 等其他 Agent：請讓 Agent 先讀取 h-link 資料夾裡的 `SKILL.md`。

**2. 對 Agent 說**

簡單說一句就可以。如果想把審核方式和費用也交代清楚，可以這樣說：

> 影片：「用 h-link-film 幫我做一支 60 秒的短片，主題是＿＿。每一步都放到網頁讓我註記，我通過以後才做下一步。需要花錢的先問我。」

> 遊戲：「用 h-link-game 幫我做一個小遊戲：＿＿。先寫計畫，再出畫面，我通過以後才開始寫程式。」

> 2D 動畫：「用 XSheet 幫我做一支 30 秒的 2D 動畫：＿＿。先告訴我需要哪些圖片和配音，做好以後打開編輯器給我看，我確認以後再匯出 MP4。需要花錢的先問我。」

**3. 看網頁、寫註記、按「結束註記」**

使用 h-link 時，Agent 會啟動網頁，並把網址給你。如果你想先看看實際畫面，可以自己執行範例，瀏覽器會自動開啟：

```bash
python .claude/skills/h-link-film/scripts/board.py serve .claude/skills/h-link-film/example
```

三合一版本請改用 `python -m xsheet board serve examples/h-link-film`（遊戲版範例是 `examples/h-link-game`）。

## Agent 怎麼接上這個網頁

完整說明寫在 [影片版 SKILL.md](.claude/skills/h-link-film/SKILL.md) 和 [遊戲版 SKILL.md](.claude/skills/h-link-game/SKILL.md)，Agent 讀完就會操作。重點只有下面這個指令，其中 `my-board` 是存放這次作品的資料夾：

```bash
python board.py wait my-board     # 一直等到你按「結束註記」，再把你說的全部印出來
```

| 你的 Agent 類型 | 串接方式 |
|---|---|
| 可以在背景執行指令，且指令結束時會自動喚醒（例如 Claude Code） | 在背景執行 `wait`。你按下「結束註記」，Agent 就會醒來。 |
| 只能在前景執行指令 | 執行 `wait --timeout 540`。如果逾時還沒有收到回應，就再執行一次。 |
| 不支援上述等待方式 | 你在對話裡說「註記好了」，再由 Agent 執行 `status`。 |

- Agent 正在忙碌時，你一樣可以繼續寫註記；它下次進入等待狀態時會馬上讀到。
- 如果沒有 Agent 在等待，網頁會直接告訴你，提醒你回對話裡說一聲。
- 如果你只按「通過」而沒有寫註記，網頁會在你停止操作 45 秒後自動通知 Agent。

Agent 讀到的內容格式如下：

```text
NOTE 1 [A2 s02 prompt media/base.jpg area x0.34 y0.55 w0.34 h0.42] 外套換成深藍色
APPROVED s01/storyboard
WAITING  s01/video, s02/prompt
```

## h-link 功能

- **段落編號**：每一段都有例如 A1、A2、B1 的短編號，只要你說「B1 要改」，Agent 就知道是指哪一段。
- **一眼看出進度**：琥珀色眼睛圖示代表等待你審核，綠色打勾圖示代表已通過。
- **放大看圖**：點擊圖片就能放大並左右切換，再點一次可檢視原始尺寸。
- **改過就要重看**：只要檔案或文字有變動，原本的「通過」紀錄就會自動失效。
- **三種語言**：介面支援繁體中文、簡體中文與 English。
- **網頁只在本機執行**：網頁只開在 `127.0.0.1`，本身不會上傳任何內容。你的 AI Agent 讀取註記和圖片時，仍會依照它自己的服務方式處理。

![遊戲版：計畫、畫面、製作、定稿](docs/h-link-game.jpg)

## 賽璐珞動畫編輯器（XSheet Studio）

同一個 repo 裡也包含 **XSheet Studio**，讓你用 AI 生成的靜態圖製作賽璐珞動畫。角色、光線、天氣、走位和對嘴都能在編輯器裡精細調整，修改幾次都不用重新生成影片。你也可以請 Agent 操作，說明寫在 [AGENTS.md](AGENTS.md)。

![賽璐珞動畫編輯器](docs/editor.jpg)

請先安裝 [ffmpeg](https://ffmpeg.org/)，再到編輯器的資料夾裡執行：

```bash
pip install -r requirements.txt
python -m xsheet serve examples/milk-tea
```

完整教學：[docs/cel-editor.md](docs/cel-editor.md)

## 授權

程式碼採用 MIT License（見 [LICENSE](LICENSE)）。

## 給我們一顆星

如果 h-link 或 XSheet Studio 對你製作影片或遊戲有幫助，請不吝到 [專案頁面](https://github.com/lovemage/xsheet-studio) 右上角點一顆 ⭐ Star，給我們一個小小的鼓勵。
