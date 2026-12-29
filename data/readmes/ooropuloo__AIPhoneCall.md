**繁體中文** | [English](README.en.md)

# AIPhoneCall — 讓 AI 幫你打電話、接電話

把一台小裝置當成手機的藍牙免持裝置（HFP），通話聲音即時接到雲端語音 AI，讓 AI：

- **代打電話**：你說「幫我打給 XXX 問明天幾點開門」，AI 撥號、對話、掛斷，整理結果給你。
- **漏接代接**：來電響 N 秒你沒接，AI 接起來幫你問事由、留言。可依號碼設定不同的開場白與口氣。
- **網頁設定**：區網 `http://<pi>:8791/` 編輯號碼表、知識庫、看通話紀錄。
- **語音助理當總管（建議）**：搭配 Muse gadget 或任何能執行指令的 agent，撥號、查結果、改號碼表與知識庫都用說的，不用自己開設定頁。

![怎麼運作](docs/img/overview_how.jpg)

![用說的完成設定](docs/img/overview_setup.jpg)

<sub>示意圖由 AI 生成插圖、文字另外排版，不代表實際硬體外觀。</sub>

## 影片介紹

| 影片 | Facebook | YouTube |
|---|---|---|
| 用 AI 打電話（完整教學） | [觀看](https://www.facebook.com/reel/1481852697403808) | [觀看](https://youtu.be/NLdgxuJdbPs) |
| AI 用我的手機打電話訂位 | [觀看](https://www.facebook.com/reel/1154149787212103) | [觀看](https://youtube.com/shorts/vPo3Fql3XyE) |
| 我沒接電話，AI 幫我接了 | [觀看](https://www.facebook.com/reel/2755002134972299) | [觀看](https://youtube.com/shorts/T87evBKlBg8) |

> [!CAUTION]
> 本專案依「現狀」提供。**任何人如何使用本 repo 及其後果，一概由使用者自行負責，與作者及 MF AI 開搞無關。** 請遵守當地法律。

## 支援平台

| 平台 | 狀態 | 位置 |
|---|---|---|
| **Raspberry Pi**（Zero 2 W 實測） | ✅ 可用，作者每天在用 | `phonebridge/`、`install.sh`（本頁以下的安裝說明都是這一版） |
| **ESP32**（原版 ESP32，需傳統藍牙） | 🙋 徵求實作：作者手邊沒有板子，歡迎用 skill 讓 Claude Code 或 Codex 實作後提 PR | [`esp32/`](esp32/README.md) |

不同平台共用同一套設計：撥號白名單、號碼表、知識庫、AI 提示詞、agent 改設定的 API。

📐 **架構圖與流程圖**：[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)　📖 **成功案例（我們怎麼用 Muse 當總管）**：[docs/CASE_STUDY.md](docs/CASE_STUDY.md)

```mermaid
flowchart LR
  user(["👤 你：用說的"]) --> agent["🤖 Muse／其他 agent"]
  agent -- "phone.call／phone.result" --> pi["Pi Zero 2 W<br/>phonebridge"]
  agent -- "pbadmin.sh 改設定" --> pi
  pi <-- "藍牙 HFP mSBC" --> iphone["📱 iPhone"] <-- "電話／LINE" --> other(["☎️ 對方"])
  pi <-- "WebSocket 即時語音" --> ai["☁️ 雲端語音 AI"]
```

實測（2026-12）：AI 回應延遲約 0.65～0.97 秒；LINE 來電也能代接（號碼會顯示為隱藏）。

> ⚠ **任務需求、知識庫（RAG）這一端沒有特別實作。** 目前只有一份純文字 FAQ（`inbound_faq.md`）和號碼表（`inbound_contacts.json`）直接塞進提示詞。要接資料庫、行事曆、向量檢索，請自行實作（入口在 `phonecall.py` 的 `build_inbound_instructions()` 與撥出任務的 `--task`）。

## 硬體與系統（Raspberry Pi 版）

| 項目 | 實測版本 |
|---|---|
| Raspberry Pi Zero 2 W | Raspberry Pi OS 11（bullseye）armhf、Python 3.9 |
| 藍牙堆疊 | BlueZ 5.55、oFono 1.31 |
| 音訊 | PipeWire 0.3.65＋WirePlumber（bullseye-backports），HFP 走 oFono 後端、mSBC |
| 手機 | iPhone（Android 理論上可，未測） |
| AI | 雲端即時語音 AI（自備 API key；選哪一家、怎麼設定交給 agent，見 skill） |

## 用你的 Claude Code 安裝（最快）

把 `skill/ai-phone-call/` 複製到 `~/.claude/skills/`，然後跟 Claude Code 說「幫我把 AIPhoneCall 裝到我的樹莓派」。skill 會帶它一步步安裝、驗證，也能幫你日常設定、說明用法；手上有 ESP32 的話，也能帶它實作 ESP32 版並提 PR。

## 手動安裝（Raspberry Pi 版）

```bash
git clone https://github.com/ooropuloo/AIPhoneCall.git && cd AIPhoneCall
bash audio_switch/switch_to_pipewire.sh   # 一次性：PulseAudio → PipeWire＋mSBC（先自行備份）
bash install.sh                            # 加 --with-muse 會一併裝 Muse 指令
```

接著：

1. **選語音 AI、填金鑰**：交給你的 agent，照 [skill](skill/ai-phone-call/SKILL.md) A-4 做。金鑰由你自己輸入、只存在裝置上，不經過 AI。
2. **設定網頁密碼**：`~/.config/phonebridge/admin_password`。
3. **iPhone 配對**：`bluetoothctl` 配對後，把 iPhone 的藍牙 MAC 填進 `~/.config/phonebridge/config.json` 的 `iphone_mac`；`default_caller` 填你的稱呼（AI 會說「我是 OOO 的 AI 助理」）。
4. **撥號白名單**：`~/.config/phonebridge/allow.txt`，一行一個號碼。**檔案不存在就一律拒絕撥號。**
5. **漏接代接**：`config.json` 的 `inbound.enabled` 改 `true`，`unknown`／`hidden` 決定陌生號碼與隱藏號碼要不要接（LINE 來電屬於隱藏號碼）。每次輪詢都會重讀設定，不用重啟。

## 讓 agent 幫你設定（建議）

```bash
~/phonebridge/tools/pbadmin.sh get                                   # 讀號碼表、知識庫、代接開關、最近來電
echo '{"enabled":true,"ring_sec":12,"unknown":true,"hidden":false}' | ~/phonebridge/tools/pbadmin.sh set inbound -
```

Muse 用內建的 `system.run` 執行它；其他 agent 透過 ssh 執行即可。密碼由腳本從檔案讀，不會交給 AI。細節見 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) 第 2 節與 skill 的 B 節。

## 指令列使用

```bash
cd ~/phonebridge
python3 phonecall.py call --number 0900000000 --task "詢問明天營業時間" --caller 王先生
python3 phonecall.py call --sim calls/<某通>/in.wav     # 不撥號，用錄音模擬
python3 phonecall.py call --sim x.wav --inbound         # 模擬來電代接
python3 test_pwroute.py                                 # 不撥號自測整條音訊鏈
```

每通電話的紀錄在 `~/phonebridge/calls/<id>/`（`call.json` 逐字稿、`run.log`、`in.wav`／`out.wav` 錄音）。

## 踩過的坑（BlueZ 5.55＋iOS）

- **iPhone 不接受 Pi 主動回連 HFP**（Connection refused）。Pi 重開機後，請在 iPhone「設定 → 藍牙」點一下 Pi。
- **PipeWire 要先起來，iPhone 才連**，mSBC 才會在連線時協商；順序反了會掉回 CVSD 8 kHz。
- 手機當 AG 時，SCO 節點是 `Stream/Output/Audio`／`Stream/Input/Audio`，`pactl list sources/sinks` 看不到；程式會建 null-sink 把兩條串流接過去。
- **開機後 user service 呼叫 oFono 被 AccessDenied**：oFono 預設只允許 root 與 console 使用者。`install.sh` 會裝 `/etc/dbus-1/system.d/phonebridge-ofono.conf` 放行目前帳號。
- `sudo -n hcitool` 用來設 SCO 路由，執行帳號需要免密碼 sudo 這一條指令。
- **不要用 `btmgmt unpair`**：可能把整個裝置資料夾（含 HFP LinkKey）刪掉，得重新配對。

## 免責聲明

本軟體依「現狀」（AS IS）提供，不做任何保證（見 [Apache-2.0](LICENSE) 第 7、8 條）。**使用方式與一切後果由使用者自行負責，與作者及 MF AI 開搞無關**；AI 在通話中說的任何內容也不代表作者。作者不會用 AI 打電話向你推銷或索取資料。

## 安全建議

- AI 撥號只撥白名單，且建議每通都由人確認任務內容。
- AI 提示詞已要求不承諾價格合約、不要求也不提供付款資料、帳號、驗證碼、密碼；實測有人套問 Gmail 密碼與 IP，AI 均拒絕。但請依你的用途自行再測。
- **通話會錄音**。錄音與告知義務各地法規不同，請自行確認；建議開場白讓對方知道是 AI 助理。
- 設定網頁只建議在區網使用，不要直接對外開放。

## Muse gadget（選配）

`muse/` 是給 Muse gadget SDK 的指令定義（`phone.call`、`phone.result`）。SDK 不包含在本 repo，請依 Muse 官方說明安裝後執行 `bash install.sh --with-muse`。

## 需要幫忙安裝？

不想自己折騰藍牙、音訊和金鑰？**MF AI 開搞提供付費的安裝與設定服務**：

- 遠端或到場安裝到你的樹莓派，配好 iPhone、AI 金鑰與代接規則
- 依你的行業寫好知識庫與開場白，接上 Muse 或你現有的 agent
- **提示詞調校與實測**：依你的用途調整 AI 的說話規則，並實際打電話做攻防測試（套話、要個資、要求 AI 改指令），確認它不會被騙
- 客製功能：接行事曆、客戶資料（RAG）、多支電話、LINE 官方帳號流程等

聯絡方式：

- 📝 填表登記：<https://docs.google.com/forms/d/e/1FAIpQLSd6itwsGu2fmOihcIRnjeHVGWdS93Bda6WOnyp62FvCvR2IWA/viewform>（我們會主動聯絡你）

## 追蹤 MF AI 開搞

我們持續分享 AI 實作（AI 打電話、硬體、影片自動化…），歡迎追蹤：

- Facebook：<https://www.facebook.com/61594628407625>
- YouTube：<https://www.youtube.com/@MFAIKaigao>

## 授權

[Apache License 2.0](LICENSE)：個人、公司、商用都可以自由使用、修改、散布，請保留著作權與授權聲明。
想省下安裝與調校的時間，或需要客製功能，歡迎[填表找我們](https://docs.google.com/forms/d/e/1FAIpQLSd6itwsGu2fmOihcIRnjeHVGWdS93Bda6WOnyp62FvCvR2IWA/viewform)。

Copyright 2026 MF AI 開搞
