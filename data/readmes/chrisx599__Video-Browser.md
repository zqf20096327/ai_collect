# Video-Browser: Towards Agentic Open-web Video Browsing

VideoBrowser is an autonomous AI agent designed to research, watch, and analyze video content to answer complex user queries. It implements the **Pyramidal Perception** for efficient video understanding.

<p align="center">
    <a href="https://liang-zhengyang.github.io/video-browsecomp/" target="_blank">
        <img src="https://img.shields.io/badge/🏠-Project_Page-orange.svg" alt="Project Page">
    </a>
    <a href="https://arxiv.org/abs/2512.23044" target="_blank">
        <img src="https://img.shields.io/badge/📄-Paper-brightgreen.svg" alt="Paper">
    </a>
    <a href="https://huggingface.co/datasets/chr1ce/Video-Browsecomp" target="_blank">
        <img src="https://img.shields.io/badge/📊-Benchmark-yellow.svg" alt="Benchmark">
    </a>
</p>

<p align="center">
  <img src="assets/cover.jpeg" align="center" width="90%">
</p>

## Video-BrowseComp benchmark

The [Online and Offline tracks](https://huggingface.co/datasets/chr1ce/Video-Browsecomp) are available on Hugging Face. You can run the reference BM25 search using only the video metadata and fetch individual MP4s by ID.

| Resource | Records | Hugging Face config / split |
| --- | ---: | --- |
| [Online questions](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/resolve/main/online/questions.jsonl) and [reference images](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/tree/main/online) | 210 | `online` / `train` |
| [Offline questions, answers and evidence](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/resolve/main/offline/questions.jsonl) | 450 | `offline` / `test` |
| [Video metadata and transcripts](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/resolve/main/offline/videos.jsonl) | 12,189 | `offline_videos` / `corpus` |
| [Video IDs, TAR offsets and checksums](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/resolve/main/offline/video_index.jsonl) | 12,189 | `video_index` / `corpus` |
| [Hard-negative mappings](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/resolve/main/offline/hard_negatives.jsonl) | 310 questions | `hard_negatives` / `test` |

The original `data.jsonl` moved to `online/questions.jsonl` unchanged. The online track remains the default and keeps the `train` split name for compatibility.

### Try offline retrieval and download one video

Run these commands in a fresh Python 3.10–3.13 environment. The first download fetches the scripts and metadata. The last command fetches one 8.2 MB sample.

```bash
uv pip install "huggingface_hub>=1.0,<3"
hf download chr1ce/Video-Browsecomp --repo-type dataset --local-dir vbc \
  --include "scripts/*" --include "offline/*.jsonl" --include "offline/SHA256SUMS"
uv pip install -r vbc/scripts/requirements.txt
python vbc/scripts/bm25.py "Stanford CS230 adversarial robustness" --top-k 3
python vbc/scripts/download_videos.py --video-id=-5XusYbqSwI
```

The [video collection](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/tree/main/offline/videos) spans 146 uncompressed TAR shards (about 689 GB). See the [download guide](https://huggingface.co/datasets/chr1ce/Video-Browsecomp#access-offline-videos) for individual videos, selected shards and full downloads. For agent integration, use the [Python and local HTTP APIs](https://huggingface.co/datasets/chr1ce/Video-Browsecomp#quick-start-for-offline-retrieval).

### Comparing results with the paper

The paper used 12,455 videos. For the public release, we recovered missing metadata for 93 videos and excluded 266 cached videos with no searchable metadata. All 821 distinct videos referenced by the 450 offline questions and all 522 additional hard negatives remain in the pool. Join `video_index.jsonl` to `videos.jsonl` using `video_id` and `id`, respectively. The manifest flags 116 truncated files with `is_truncated`.

Report the [dataset revision](https://huggingface.co/datasets/chr1ce/Video-Browsecomp/commit/ca2a4551f6baadd95d9f2db73e5479d467dff948) when comparing results. Reference BM25 uses only the title, description, channel and tags. Keep video roles, provenance labels, question-to-video links and hard-negative mappings out of agent inputs during evaluation.

## 🚀 Quick Start

### 1. Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/Video-Browser.git
cd Video-Browser

# Recommended: Create a virtual environment
conda create -n videobrowser python=3.10
conda activate videobrowser

pip install -r requirements.txt
pip install -e .
```

### 3. Environment Setup

Create a `.env` file in the project root to store your API keys:
cp .env.example .env

```ini
# .env file

# Required: Core LLM Logic
OPENAI_API_KEY=sk-your_openai_api_key_here

# Optional: Enhanced Search & Transcripts
# OXYLABS_USERNAME=your_username (For robust YouTube scraping)
# OXYLABS_PASSWORD=your_password
# TAVILY_API_KEY=tvly-... (For web text search)
```

### 4. Configuration (`config.yaml`)

Control the agent's behavior by editing `config.yaml`. The defaults are optimized for general use.

**Key Settings:**

```yaml
llm:
  default:
    provider: "openai"
    model: "gpt-4o"  # Recommended model

watcher:
  num_frames: 16             # How many frames to "skim" initially
  video_downloader: "pytubefix" # Options: "pytubefix" (faster) or "ytdlp" (more robust)

selector:
  top_k: 3                   # Max videos to process per search round

transcript:
  provider: "whisper"        # Options: "whisper" (OpenAI API), "ytdlp" (subtitles), "oxylabs"
```

### 5. Running the Agent

You can run the agent using the graph builder script:

```bash
python run_cli.py
```

*Note: By default, this runs a demo query defined in the script. Open `run_cli.py` and modify the `inputs` dictionary to change the question.*

### 6. Running the Web UI

To use the interactive Chat UI (powered by Chainlit):

```bash
chainlit run app.py
```
This will start a local server at `http://localhost:8000`. You can interact with the agent just like a chat application.



## 📚 Citation

If you use the videobrowser in your research, please cite:

```bibtex
@misc{liang2026videobrowseragenticopenwebvideo,
      title={Video-Browser: Towards Agentic Open-web Video Browsing}, 
      author={Zhengyang Liang and Yan Shu and Xiangrui Liu and Minghao Qin and Kaixin Liang and Nicu Sebe and Zheng Liu and Lizi Liao},
      year={2026},
      eprint={2512.23044},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2512.23044}, 
}
```

## 📄 License

[MIT License](LICENSE)

## Star History
[![Star History Chart](https://api.star-history.com/svg?repos=chrisx599/Video-Browser&type=Date)](https://star-history.com/#chrisx599/Video-Browser&Date)
