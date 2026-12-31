# LoRA Manager Plus for ComfyUI

在 ComfyUI 裡管理 LoRA 與其他模型：看得到封面、找得到檔案、從 CivitAI 下載時連範例圖一起存好，再一鍵加入工作流。

[English](#english)

## 畫面

![模型庫：封面卡片牆與資料夾](docs/library-zh.webp)

| 範例圖與生成資料 | 瀏覽 CivitAI |
|---|---|
| ![模型視窗：範例圖、提示詞與參數](docs/model-zh.webp) | ![瀏覽 CivitAI：搜尋並下載模型](docs/browse-zh.webp) |

| ComfyUI 裡的節點 | 在節點上搜尋並加入 LoRA |
|---|---|
| ![LoRA Loader Plus 節點：開關、強度與排序](docs/node-zh.webp) | ![從可搜尋的清單加入 LoRA](docs/node-add-zh.webp) |

<sub>畫面裡的模型是示範資料，圖片是為了示範另外生成的。</sub>

## 功能

- **模型庫**：封面卡片牆、搜尋、收藏、標籤、備註、基礎模型篩選；改名、移動、刪除、設為封面、找重複檔案、檢查更新。左側可以切換成按資料夾、作者或類型（style、character、concept…）瀏覽。支援 LoRA、Checkpoint、Diffusion model、Text encoder、VAE、Embedding、ControlNet、放大模型、CLIP Vision、Hypernetwork。
- **瀏覽 CivitAI**：用名稱、作者或標籤搜尋，按一下就下載，自動放進 `基礎模型/類型` 資料夾，例如 `SDXL 1.0/style`。中斷的下載會從斷點接續，完成後核對檔案內容。
- **範例圖一起存**：下載模型時，模型頁上的範例圖（最多 20 張）和生成資料也會存到本機；想連作者的其他圖一起存，可以在設定打開。之後沒有網路，或模型從 CivitAI 下架，都還看得到。
- **重新整理就補齊**：自己下載後放進資料夾的模型，按一下「重新整理」就會出現，並找回 CivitAI 的名稱、觸發詞、封面與範例圖。已經齊全的會跳過。
- **接手舊的 LoRA Manager**：以前用 ComfyUI-Lora-Manager 管理的模型，按「檢查更新」就會自動補齊，連你改過的觸發詞和收藏一起帶過來。
- **節點「LoRA Loader Plus」**：一個節點載入多個 LoRA，直接在節點上搜尋、開關、調強度、排序。
- **從管理頁送到工作流**：LoRA 會加進節點的清單；範例圖的提示詞與參數可以直接套用到工作流。

## 安裝

1. 打開 ComfyUI Manager 的自訂節點清單，搜尋 `LoRA Manager Plus`，按安裝
2. 重新啟動 ComfyUI

清單裡找不到時，先更新 Manager 的清單，或改用指令安裝：在 `ComfyUI/custom_nodes` 資料夾執行 `git clone https://github.com/acer1204/ComfyUI-CivitAI-Manager-Plus`，再重新啟動 ComfyUI。

如果之前是手動複製或解壓縮安裝的，請先刪除 `custom_nodes` 裡的舊資料夾，不要讓兩份同時存在。設定與收藏放在別的地方，不會消失。

用 Manager 安裝時，需要的套件會自動裝好；用指令安裝時，Windows 不需要另外安裝套件，Linux 與 macOS 請在 ComfyUI 的 Python 環境執行 `pip install -r requirements.txt`，刪除的檔案才能移到垃圾桶。

## 管理頁

按 ComfyUI 上方工具列的「LoRA 管理」，管理頁會開在新分頁；已經開著時會直接切過去。網址是 `http://127.0.0.1:8188/loras-plus`（埠號依你的 ComfyUI 設定）。

右上角的「EN／中文」可以切換語言，每台裝置各自記住。第一次打開時依瀏覽器的語言決定；節點的文字則跟著 ComfyUI 的語言設定。

自己把模型放進資料夾之後，按模型庫右上方的「重新整理」。它會找出新的檔案，用檔案內容到 CivitAI 比對，補上缺少的資料、封面與範例圖；已經齊全的會跳過，所以隨時可以按。超過 20 個模型要補時，會先告訴你大約要下載多少。進度在「下載」分頁。

- 每次處理的是目前選的模型類型。
- CivitAI 上找不到的檔案，7 天內不會重複查詢。
- 你刪掉的範例圖，按「重新整理」會重新抓回來；作者的其他圖要打開「也下載作者的其他圖」才會。

## 節點

節點在分類 `LoRA Manager Plus` 裡，名稱是 `LoRA Loader Plus`。

| 輸入 | |
|---|---|
| `model` | 必接 |
| `clip` | 選接；不接時只套用模型的部分 |

| 輸出 | |
|---|---|
| `MODEL`、`CLIP` | 套用全部 LoRA 之後的結果 |
| `trigger_words` | 啟用中的 LoRA 的觸發詞，用逗號分隔 |
| `loaded_loras` | 實際套用的 LoRA，格式是 `<lora:名稱:強度>` |

- **加入 LoRA**：打開可搜尋的清單，先列出最近使用和收藏。
- **強度**：在數字上左右拖曳，或點一下直接輸入；按住 Shift 可微調。按「CLIP」可分開設定 CLIP 強度。
- **排序**：拖曳左邊的握把，或選取握把後按上下鍵。
- **文字**：直接編輯內容。每個 LoRA 寫成 `<lora:名稱:強度>` 或 `<lora:名稱:模型強度:CLIP 強度>`，行首加 `//` 表示停用。

從管理頁按「加入工作流」時：

- 工作流裡有節點就加進它的清單。有好幾個時，加進已經接好線的那一個；接好的不只一個時，會請你在管理頁點選。先選取節點，就會用選取的那一個。
- 還沒有節點時，會自動接在最後一個 LoRA 載入器或模型載入器後面。看不出該接在哪裡時，只新增節點，由你自己接線。
- 所有變更都能在 ComfyUI 按一次 Ctrl+Z 復原。

套用範例圖的提示詞時，會填進目前工作流的正向與負向提示詞框；分成兩段生成（例如 base 與 refiner）時，兩段會一起填好。看不出該填哪一個時，會請你點選。

## 設定

按管理頁右上角的「設定」：

| 設定 | 預設 |
|---|---|
| CivitAI 金鑰 | 空白；不少模型要有金鑰才能下載，也可以改用環境變數 `CIVITAI_API_TOKEN` |
| 成人內容 | 隱藏；可改為模糊或直接顯示 |
| 手機與外部網址 | 沒有密碼；見「從其他裝置使用」 |
| 儲存空間 | 顯示範例圖佔用的空間，並可清理已經沒有對應模型的範例圖 |

「進階」裡還有：

| 設定 | 預設 |
|---|---|
| 下載資料夾規則 | 基礎模型／類型；可改為基礎模型／作者、不分資料夾或自訂。類型是 CivitAI 的分類標籤，沒有的話就省略這一層 |
| 同時下載數 | 2 |
| 範例圖資料夾 | `models/lmp_examples` |
| 也下載作者的其他圖 | 關；只下載模型頁上的範例圖，最多 20 張。打開後，作者替同一個版本發的其他圖也會下載，已經有的模型按「重新整理」就會補上。關掉時，已經存好的圖不會刪除 |
| 檢查更新時一起補齊 | 開；只處理舊的 LoRA Manager 管理過的模型 |
| 每頁數量 | 100 |
| Proxy | 空白 |

## 資料存放位置

- **模型資料**：放在模型旁邊的 `<檔名>.json`，和 CivitAI-Manager-Plus 共用同一種格式。也會讀取 `.metadata.json`、`.civitai.info` 和 A1111 的 `.json`，看不懂的欄位會原樣保留。
- **封面**：放在模型旁邊的 `<檔名>.preview.*`。
- **範例圖**：`models/lmp_examples/<模型編號>/<版本編號>/`。原圖保留生成資料，可以拖進 ComfyUI；裡面的 LoRA 可能要重新選擇。改選的資料夾裡如果已經有別的檔案，圖片會放進其中的 `lmp_examples` 子資料夾。
- **設定、收藏、索引**：`user/__lora_manager_plus/`。

## 從其他裝置使用

沒有設定密碼時，只有執行 ComfyUI 的這台電腦能修改；其他裝置只能瀏覽和加入工作流。在設定的「手機與外部網址」按「設定密碼」之後，每台裝置登入一次就能使用全部功能。

放在反向代理後面時，請設定密碼，並讓代理送出 `X-Forwarded-For`。這個標頭能讓程式分辨來自外面的連線；兩者都沒有的話，外面的連線可能被當成本機。

密碼只保護管理頁。**ComfyUI 本身沒有登入功能**，請不要直接把它的連接埠開放到網際網路。

## 從舊的 LoRA Manager 換過來

以前用 [ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) 的話，模型留在原來的資料夾就好，不用搬。在模型庫按「更多 → 檢查更新」，查完新版後會在背景自動補齊；按「重新整理」也會。每次處理的是目前選的模型類型，Checkpoint 等其他類型要切換過去再按一次。

會補上：

- 範例圖與生成資料。優先從 CivitAI 下載原圖；CivitAI 上已經沒有的，改用舊管理器存在本機的圖。
- 你在舊管理器裡自己加的範例圖。
- 觸發詞、標籤、基礎模型。你自己加的觸發詞和標籤會保留，並和 CivitAI 的合併。
- 收藏、備註、建議強度。

檢查更新時，每個模型只會補一次，之後你刪掉的圖不會因此又跑回來；按「重新整理」才會重新抓。中途取消或關掉 ComfyUI 也沒關係，下次會接著補。

舊管理器的檔案只會讀取，不會更改。它的範例圖資料夾是從舊管理器的設定檔找到的；如果放在沒接上的磁碟，接上後再檢查一次更新就會補上。

刪掉舊的範例圖資料夾之前請注意，這些圖不會複製過來：

- CivitAI 上從來沒有的模型（例如自己訓練的），你加的圖只會拿一張來當封面。
- 舊管理器的清單裡已經沒有列出的圖。

## 和 CivitAI-Manager-Plus 的關係

[CivitAI-Manager-Plus](https://github.com/acer1204/CivitAI-Manager-Plus) 是同一位作者為 Stable Diffusion WebUI 寫的擴充功能。這個專案是 ComfyUI 版，兩邊可以共用同一個模型資料夾。

## 授權

[MIT](LICENSE)

---

<a id="english"></a>

# English

Manage LoRAs and other models inside ComfyUI: see covers, find files, download from CivitAI together with the example images, and add the result to your workflow with one click.

## Screenshots

![Library with cover cards and folders](docs/library-en.webp)

| Example images with their generation data | CivitAI browser |
|---|---|
| ![Model window with example images, prompt and parameters](docs/model-en.webp) | ![CivitAI browser](docs/browse-en.webp) |

| The node in ComfyUI | Search and add LoRAs on the node |
|---|---|
| ![LoRA Loader Plus node with switches, strengths and order](docs/node-en.webp) | ![Adding a LoRA from the searchable list](docs/node-add-en.webp) |

<sub>The models shown are made up, and the pictures were generated for this demo.</sub>

## Features

- **Library**: a wall of cover cards with search, favorites, tags, notes and base model filters; rename, move, delete, choose a cover, find duplicate files, check for updates. The column on the left shows folders, authors or types (style, character, concept…). Works for LoRA, checkpoint, diffusion model, text encoder, VAE, embedding, ControlNet, upscale model, CLIP vision and hypernetwork files.
- **CivitAI browser**: search by name, author or tag and download with one click into `base model/type` folders such as `SDXL 1.0/style`. Interrupted downloads continue where they stopped, and the finished file is checked.
- **Example images included**: a download also saves the example images on the page of the model (up to 20) with their generation data. A setting adds the other images of the author. They stay available offline and after a model was removed from CivitAI.
- **Refresh completes everything**: put a model file into the folder yourself and press “Refresh”. It shows up and gets its CivitAI name, trigger words, cover and example images. Complete models are skipped.
- **Takes over from the older LoRA Manager**: models that you managed with ComfyUI-Lora-Manager are completed when you check for updates, including your own trigger words and favorites.
- **Node “LoRA Loader Plus”**: one node for any number of LoRAs. Search, switch, sort and set strengths on the node itself.
- **Send to the workflow**: the manager page adds LoRAs to the list of the node, and applies the prompt and parameters of an example image to your workflow.

## Installation

1. Open the list of custom nodes in ComfyUI Manager, search for `LoRA Manager Plus` and install it
2. Restart ComfyUI

If the list does not have it, update the list in the Manager first, or install it by command: run `git clone https://github.com/acer1204/ComfyUI-CivitAI-Manager-Plus` in `ComfyUI/custom_nodes`, then restart ComfyUI.

If you installed it by copying the folder or unpacking a ZIP, first delete the old folder in `custom_nodes`, so that there are never two of them. Settings and favorites are kept elsewhere and stay.

The Manager installs the packages it needs by itself. When you install by command, Windows needs no extra packages; on Linux and macOS run `pip install -r requirements.txt` in the Python environment of ComfyUI, so that deleted files can go to the trash.

## Manager page

Press “LoRA Manager” in the top bar of ComfyUI. The page opens in a new tab, or comes to the front when it is already open. Its address is `http://127.0.0.1:8188/loras-plus` (with the port of your ComfyUI).

The button “中文 / EN” at the top right switches the language; each device remembers its own. On the first visit the language of the browser is used. The node follows the language setting of ComfyUI.

After you have put models into the folder yourself, press “Refresh” at the top right of the library. It finds the new files, compares their content with CivitAI and adds missing data, covers and example images. Complete models are skipped, so you can press it at any time. For more than 20 models it tells you first how much there is to download. The progress is on the “Downloads” tab.

- Each time this covers the model type you are looking at.
- Files that CivitAI does not know are not asked about again for 7 days.
- Example images that you have deleted are fetched again when you press “Refresh”; the author's other images only while “Also download the author's other images” is on.

## Node

The node is called `LoRA Loader Plus`, in the category `LoRA Manager Plus`.

| Input | |
|---|---|
| `model` | required |
| `clip` | optional; without it only the model part is applied |

| Output | |
|---|---|
| `MODEL`, `CLIP` | the result with all LoRAs applied |
| `trigger_words` | trigger words of the LoRAs that are switched on, separated by commas |
| `loaded_loras` | the LoRAs that were applied, as `<lora:name:strength>` |

- **Add LoRA** opens a searchable list that starts with recently used LoRAs and favorites.
- **Strength**: drag a number sideways, or click it and type. Hold Shift for fine steps. “CLIP” sets the CLIP strength separately.
- **Order**: drag the grip on the left, or focus it and press the up and down keys.
- **Text** edits the content directly. A LoRA is written as `<lora:name:strength>` or `<lora:name:model strength:CLIP strength>`; `//` at the start of a line switches it off.

When you press “Add to workflow” on the manager page:

- An existing node gets it in its list. With several nodes, the one that is connected is used; when more than one is connected, you choose on the manager page. A node that you selected comes first.
- Without a node, a new one is connected behind the last LoRA loader or the model loader. If the right place is not clear, the node is only added and you connect it yourself.
- One Ctrl+Z in ComfyUI undoes every change.

The prompt of an example image goes into the positive and negative prompt boxes of your workflow. When the image is made in two stages (such as base and refiner), both are filled in. If the right box is not clear, you choose it.

## Settings

Press “Settings” at the top right of the manager page:

| Setting | Default |
|---|---|
| CivitAI key | empty; many models can only be downloaded with a key. The environment variable `CIVITAI_API_TOKEN` works too |
| Adult content | Hide; can be Blur or Show |
| Phones and external addresses | no password; see “Use from other devices” |
| Storage | shows the space used by example images, and can clean up those without a model |

“Advanced” has the rest:

| Setting | Default |
|---|---|
| Download folder rule | Base model / type; can be Base model / author, No sub-folders or Custom. The type is the category tag of CivitAI; without one this level is left out |
| Downloads at a time | 2 |
| Example image folder | `models/lmp_examples` |
| Also download the author's other images | Off; only the images on the page of the model are downloaded, up to 20. “On” adds the other images that the author posted for the same version; for models that you already have, press “Refresh”. Images that are saved already stay when you turn it off |
| Complete while checking for updates | On; only for models that the older LoRA Manager has managed |
| Models per page | 100 |
| Proxy | empty |

## Where data is stored

- **Model data**: `<file name>.json` beside the model, in the format of CivitAI-Manager-Plus. `.metadata.json`, `.civitai.info` and the `.json` of A1111 are read too, and unknown fields are kept.
- **Covers**: `<file name>.preview.*` beside the model.
- **Example images**: `models/lmp_examples/<model id>/<version id>/`. The original files keep their generation data and can be dragged into ComfyUI; LoRAs in them may have to be selected again. If you choose a folder that already contains other files, the images go into a subfolder `lmp_examples` of it.
- **Settings, favorites, index**: `user/__lora_manager_plus/`.

## Use from other devices

Without a password only the computer that runs ComfyUI can make changes. Other devices can browse and send to the workflow. After you press “Set password” under “Phones and external addresses” in the settings, each device logs in once and can do everything.

Behind a reverse proxy, set a password and let the proxy send `X-Forwarded-For`. This header tells connections from outside apart; without the header and without a password they may count as this computer.

The password protects the manager page only. **ComfyUI itself has no login**: do not open its port to the internet.

## Coming from the older LoRA Manager

If you have used [ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager), leave your models where they are. Choose “More → Check for updates” in the library: after the check, the models are completed in the background. “Refresh” does it too. Each time this covers the model type you are looking at; switch to checkpoints and the others and do the same there.

Your models get:

- Example images with their generation data. The originals from CivitAI come first; where CivitAI no longer has them, the copies that the older manager has saved are used.
- The example images that you added in the older manager.
- Trigger words, tags and base model. Trigger words and tags of your own stay and are merged with those from CivitAI.
- Favorites, notes and suggested strengths.

A check for updates does this once per model, so images that you delete later do not come back with it, only with “Refresh”. You can cancel or close ComfyUI in between: the next time continues.

The files of the older manager are only read, never changed. Its folder of example images is found through its settings file. If that folder is on a drive that is not connected, connect it and check for updates again.

Before you delete the old folder, note which pictures are not copied:

- Your pictures of models that were never on CivitAI, such as those you trained yourself. One of them becomes the cover.
- Pictures that the older manager no longer lists.

## Relation to CivitAI-Manager-Plus

[CivitAI-Manager-Plus](https://github.com/acer1204/CivitAI-Manager-Plus) is an extension for Stable Diffusion WebUI by the same author. This project is the ComfyUI version. Both can share one model folder.

## Licence

[MIT](LICENSE)
