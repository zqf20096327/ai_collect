# Local RAG Lab

Local CLI RAG system using LM Studio API (`http://127.0.0.1:1234/v1`), per-source diverse retrieval, `index.json` signature cache, and refusal threshold.

## v1 vs. v2 Architecture & Benchmark

為了提升本機 RAG 的檢索多樣性、執行效率與安全性，v2 版本進行了三項核心改進：

| 指標 / 項目 | v1 (Baseline) | v2 (Current) | 改進說明 |
| :--- | :--- | :--- | :--- |
| **索引快取 (Caching)** | 每次啟動重新計算 Embeddings | `index.json` 簽章快取 | 僅在文件內容變動時重建索引，大幅縮短啟動時間 |
| **檢索配額 (Diversity)** | 單純 Top-K | `TOP_K=6`、`PER_SOURCE_QUOTA=1` | 避免單一文件佔滿結果，強制跨檔案比較 |
| **拒答機制 (Refusal)** | 無硬性門檻 | `MIN_SCORE_THRESHOLD=0.08` | 相似度低於門檻時直接拒答，降低幻覺風險 |
| **冷啟動 / 快取載入** | `約 X.Xs` | `約 X.Xs` | *(可填入本機實測數據)* |

### 驗證情境
- **跨檔比較**：提問涉及多份 `docs/benchmark-report*.md` 時，v2 能穩定從不同報告各抓出 1 個最佳片段。
- **快取命中**：未修改文件直接重跑 `rag.py` 時，會跳過 Embedding API 呼叫並直接載入 `index.json`。
- **低分拒答**：輸入與文件完全無關的問題時，因最高分數低於 `0.08`，系統會拒絕回答。
