# 📸 PhotoSearch — AI-Powered Local Photo Search

> Search your entire photo library using **natural language**, **reference images**, or **faces** — all running privately on your own machine.

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Runs-100%25%20Locally-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/No%20Cloud-Private%20%26%20Offline-purple?style=for-the-badge" />
</p>

![App Screenshot](assets/image.png)

---

## ✨ What It Does

Most photo apps make you scroll endlessly or remember exact filenames. PhotoSearch lets you just *describe* what you're looking for:

- 🔍 **"sunset at the beach"** → finds all your beach sunset photos
- 🖼️ **Upload a reference photo** → finds visually similar ones
- 👤 **Upload a face** → finds every photo that person appears in
- ❤️ **Favorites** → save and revisit your best shots
- 📅 **Time filters** → narrow results to a specific period

Everything runs **100% locally** — no cloud, no subscriptions, no photos leaving your machine.

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Qdrant-FF4B4B?style=for-the-badge&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" />
</p>

| Layer | Technology |
|---|---|
| Desktop UI | Electron 30 + vanilla HTML/CSS/JS |
| API Server | Python · FastAPI · Uvicorn |
| Image Search | CLIP ViT-B/32 (SentenceTransformers) |
| Face Search | InsightFace · buffalo_l model |
| Vector DB | Qdrant (local) |

---

## ⚙️ Requirements

| Requirement | Version |
|---|---|
| Python | 3.10 or 3.11 |
| Node.js | 18+ |
| RAM | 8 GB minimum (16 GB recommended) |
| OS | Windows 10/11 · macOS · Linux |

> **GPU optional** — works on CPU. GPU (NVIDIA CUDA) makes indexing significantly faster.

---

## 🚀 Setup Guide

### Step 1 — Clone the repository

```bash
git clone https://github.com/yourusername/photo-search.git
cd photo-search
```

### Step 2 — CLIP model

The CLIP model (~350MB) downloads automatically on first launch from HuggingFace.
No manual setup needed.

### Step 3 — Create a Python virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### Step 4 — Install Python dependencies

```bash
pip install -r requirements.txt
```

> If you have an NVIDIA GPU, replace `onnxruntime` with `onnxruntime-gpu` in `requirements.txt` for faster indexing.

### Step 5 — Install Electron dependencies

```bash
cd electron
npm install
```

### Step 6 — Start the app

```bash
npm start
```

That's it. Electron will automatically start the Python backend and open the app window.

---

## 📖 First Time Use

### ⚠️ First Launch Warning — Model Downloads

On the very first run, the app will automatically download the required AI models.
This happens once and is cached forever after.

| Model | Purpose | Size |
|---|---|---|
| `clip-ViT-B-32` | Text & image search | ~350 MB |
| `buffalo_l` (InsightFace) | Face detection & recognition | ~500 MB |

**Total first download: ~850 MB**

> Downloads happen silently in the background when you first click
> "Rebuild Index". The terminal will show download progress.
> Subsequent launches are instant — models are cached at:
> - `~/.cache/huggingface/` (CLIP)
> - `~/.insightface/models/` (InsightFace)

---

### After models are downloaded:

1. **Click "Browse Folder"** in the sidebar and select your photos folder
2. **Click "Rebuild Index"** — this may take a few minutes the first time depending on how many photos you have
3. **Start searching** — type anything in the search box and hit Enter

> After the first index, rebuilding is fast — only new photos are processed.

---

## 🔍 Search Modes

| Mode | How to use |
|---|---|
| **Text** | Type a description — *"family dinner"*, *"snow mountains"*, *"birthday cake"* |
| **Image** | Click the image icon, upload a photo, click Search |
| **Face** | Click the image icon, upload a photo of a person's face, click Search |

---

## 📁 Project Structure

```
photo-search/
│
├── main.py                  # FastAPI server — connects Electron to Python
├── requirements.txt         # Python dependencies
│
├── services/
│   ├── searcher.py          # Text & image search logic
│   └── face_search.py       # Face identification logic
│
├── indexers/
│   ├── indexer.py           # CLIP photo indexer (incremental)
│   └── face_indexer.py      # Face indexer (incremental)
│
├── storage/
│   └── favorites.json       # Saved favorites
│
└── electron/
    ├── main.js              # Electron entry — spawns Python, creates window
    ├── preload.js           # Secure IPC bridge
    ├── package.json         # Node dependencies
    └── renderer/
        ├── index.html       # UI layout
        ├── style.css        # Dark theme styling
        └── app.js           # All UI logic
```

---

## 📦 Dependency Files

| File | Manages | Install command |
|---|---|---|
| `requirements.txt` | Python packages | `pip install -r requirements.txt` |
| `electron/package.json` | Electron + Node packages | `cd electron && npm install` |

### `electron/package.json` contents
```json
{
  "name": "photo-search",
  "version": "1.0.0",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "dev": "electron . --dev"
  },
  "devDependencies": {
    "electron": "^30.0.0"
  }
}
```

> **Note for Windows users:** If Electron fails to download automatically, download the binary from [npmmirror](https://npmmirror.com/mirrors/electron/30.0.0/electron-v30.0.0-win32-x64.zip) and extract it into `electron/node_modules/electron/dist/`

---

## 🐛 Troubleshooting

**"Failed to fetch" on first launch**
> The AI models are still loading. Wait 10 seconds and try again.

**Indexing takes too long**
> Normal for the first run. Subsequent rebuilds only process new photos and finish in seconds.

**App window is blank**
> Open `electron/` in terminal and run `npm run dev` to see error details in DevTools.

**"No module named fastapi"**
> Make sure your virtual environment is activated before running `npm start`. Or set the full Python path in `electron/main.js`.

**Port 8000 already in use**
> Change the port in `main.js`, `app.js`, and `main.py` to `8001`.

**Photos not loading / black cards**
> Some image formats (PNG screenshots, RGBA images) may need a restart. If the issue persists, check the DevTools console for the exact file path failing.

---

## 🤝 Contributing

Pull requests are welcome. For major changes please open an issue first.

---

## 📄 License

MIT — do whatever you want with it.

---

<p align="center">Built with Python · FastAPI · Electron · CLIP · InsightFace · Qdrant</p>