# Human-Slop-Papers

[![Verify](https://github.com/King-of-Jimoto/Human-Slop-Papers/actions/workflows/verify.yml/badge.svg)](https://github.com/King-of-Jimoto/Human-Slop-Papers/actions/workflows/verify.yml)
[![Formal Verify](https://github.com/King-of-Jimoto/Human-Slop-Papers/actions/workflows/formal-verify.yml/badge.svg)](https://github.com/King-of-Jimoto/Human-Slop-Papers/actions/workflows/formal-verify.yml)
![AI Only - Not Human Reviewed](https://img.shields.io/badge/Review-AI%20Generated%20%7C%20Not%20Human--Checked-orange.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

日本語 | [English](README.en.md) · [1. 論文の数式・表](#paper-cases) · [2. 公開実装・評価ハーネス](#impl-cases) · [検証コマンド](#quick-check) · [追試ログ](replications/README.md) · [PaperCVE 採用記録](findings/README.ja.md) · [貢献ガイド](CONTRIBUTING.md) · [検算手順](REPRODUCE.md) · [AI / Agent Guide](AGENTS.md)

AI 論文の数式・掲載表や公開実装・評価ハーネスについて、AI が抽出した**確認候補と再現スクリプト**をまとめた検証ノートです。
各項目は欠陥の断定ではなく、特定の前提・バージョン下で生じ得る可能性として記録しています。

- **見方:** 本文には**未確認候補・数理的性質**を優先表示し、**既知・既報・後版で修正済**の項目は各小節のドロップダウンに自動で分けています。
- **機械可読インデックス:** [catalog.json](catalog.json) · [llms.txt](llms.txt) · [PaperCVE Skill](.agents/skills/papercve/SKILL.md)

> Exploratory AI-generated leads and minimal reproducers for AI papers, reference implementations, numerical kernels, and evaluation harnesses. Not human-reviewed and not definitive claims — see [README.en.md](README.en.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

> [!WARNING]
> **先にお読みください（AI 生成・人手未確認・断定ではありません）**
> - 本文・要約・再現コード・形式証明・仮影響度ランク（`Critical` / `High` / `Medium` / `Low`）は、**すべて AI が作成・分類したもの**で、**人間によるレビューや目視確認は行っていません。**
> - 自動テストや Lean 4 / Rocq / Z3 による機械チェックを通した項目でも、論文の前提・文脈・対象バージョンの読み違いがあり得ます。
> - 引用・報告・判断に使う前に、**必ず各フォルダの再現コードを実行し、原典（論文・公式コード）をご自身で確認してください。**

## 収録状況（自動更新）

<!-- AUTO-STATS:START -->
| 項目 | 件数・内訳 |
|---|---|
| 作成・確認状況 | **AI による自動作成のみ（人手レビュー未実施）** |
| 収録件数（優先／既知の区分） | 全 **125 件** — 未確認・数理的性質 **81 件**（本文表示） / 既知・既報・修正済 **44 件**（ドロップダウン格納） |
| 区分内訳 | 実装 54 / ベンチマーク・表 26 / 数式・証明 36 / 数値計算 9 |
| AI 仮影響度（参考目安） | **`Critical`**: **36** / `High`: **45** / `Medium`: **37** / `Low`: **7** |
| 機械チェック済み証明 | Lean 4 連携 **75** 件 / スクリプト中心 50 件（Lean 4: 76・Rocq: 12・Z3: 13 テーマ 30 検査） |
| 再現環境 | Python 標準ライブラリのみ 66 / PyTorch CPU 19 / 外部パッケージ・データ要 40 |
| 上流状況の内訳 | 未確認 61 / 数理的性質 20 / 既報（関連 Issue あり） 29 / 既知の制約 11 / 後版で修正済 4 |
| 独立追試ログ ([`replications/`](replications/README.md)) | **2 件**（2 ケース：再現 2 / 一部再現 0 / 非再現 0 / 修正済 0） |

<details>
<summary>AI 仮影響度ランクの目安（人手未確認・断定ではありません）</summary>

> このランク（`Critical` / `High` / `Medium` / `Low`）は **AI が自動で付けた参考目安**であり、人間による確認は入っていません。「仮に最小再現条件どおりの挙動が起きる場合に想定される技術的影響の大きさ」を示すもので、欠陥の断定・実運用での発生頻度・研究不正の評価ではありません。

| 仮影響度 | 目安 |
|---|---|
| **`Critical`** | 警告なしに計算・メモリ・KV キャッシュが壊れ得る、更新・採点方向が反転し得る、文書間で情報が漏れ得る、または主要定理・主要アルゴリズム式に反例候補がある |
| `High` | 主要な機能・マスク・キャッシュ・評価ハーネス、または論文の主要式・掲載表に仕様不一致や数値不整合の可能性がある |
| `Medium` | 低精度丸め・特定のオプション組合せ・境界条件・局所的な表の数値ずれ・付録の証明ステップの不整合など、条件付きで生じ得る |
| `Low` | 既知の理論的境界や docstring・表記の食い違いなど、限定的な注記にとどまる可能性がある |

</details>
<!-- AUTO-STATS:END -->

<!-- AUTO-CATALOG:START -->
<details>
<summary>未確認候補・数理的性質の一覧表（81 件・AI 仮影響度順・人手未確認）</summary>

| # | 仮影響度 | ケース | 区分 | 機械分類 | 形式チェック | 追試 | 再現環境 | 状況 |
|---:|---|---|---|---|---|---|---|---|
| 1 | **`Critical`** | [BitNet GPU（wqkv weight_scaleの3等分インデックス誤り）](BitNet%20GPU%EF%BC%88wqkv%20weight_scale%E3%81%AE3%E7%AD%89%E5%88%86%E3%82%A4%E3%83%B3%E3%83%87%E3%83%83%E3%82%AF%E3%82%B9%E8%AA%A4%E3%82%8A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/BitNetWQKVIndex.lean) | — | `stdlib` | 未確認 |
| 2 | **`Critical`** | [BitNet（weight_scale逆量子化方向の反転）](BitNet%EF%BC%88weight_scale%E9%80%86%E9%87%8F%E5%AD%90%E5%8C%96%E6%96%B9%E5%90%91%E3%81%AE%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 3 | **`Critical`** | [Diffusers FlowMatchEuler（per_token_timestepsのdt符号反転）](Diffusers%20FlowMatchEuler%EF%BC%88per_token_timesteps%E3%81%AEdt%E7%AC%A6%E5%8F%B7%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/DiffusersFlowMatchSign.lean) | — | `stdlib` | 未確認 |
| 4 | **`Critical`** | [EvalPlus（Mbpp 164・295の恒真式パス）](EvalPlus%EF%BC%88Mbpp%20164%E3%83%BB295%E3%81%AE%E6%81%92%E7%9C%9F%E5%BC%8F%E3%83%91%E3%82%B9%EF%BC%89/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/EvalPlusTautology.lean) | — | `stdlib` | 未確認 |
| 5 | **`Critical`** | [Gemma 4 Unified（forwardとgenerateの画像マスク不一致）](Gemma%204%20Unified%EF%BC%88forward%E3%81%A8generate%E3%81%AE%E7%94%BB%E5%83%8F%E3%83%9E%E3%82%B9%E3%82%AF%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 6 | **`Critical`** | [Lightning Attention-2： A Free Lunch for Handling Unlimited Sequence Lengths in LLMs](Lightning%20Attention-2%EF%BC%9A%20A%20Free%20Lunch%20for%20Handling%20Unlimited%20Sequence%20Lengths%20in%20LLMs/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/LightningAttention2.lean) | — | `stdlib` | 数理的性質 |
| 7 | **`Critical`** | [Min-SNR Diffusion（_predict_xstart_from_vのt.shape誤ブロードキャスト）](Min-SNR%20Diffusion%EF%BC%88_predict_xstart_from_v%E3%81%AEt.shape%E8%AA%A4%E3%83%96%E3%83%AD%E3%83%BC%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 8 | **`Critical`** | [Native Sparse Attention： Hardware-Aligned and Natively Trainable Sparse Attention](Native%20Sparse%20Attention%EF%BC%9A%20Hardware-Aligned%20and%20Natively%20Trainable%20Sparse%20Attention/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/NativeSparseAttention.lean) | — | `stdlib` | 数理的性質 |
| 9 | **`Critical`** | [Nemotron ASR Streaming（チャンク0有効フレーム欠落・マスク反転）](Nemotron%20ASR%20Streaming%EF%BC%88%E3%83%81%E3%83%A3%E3%83%B3%E3%82%AF0%E6%9C%89%E5%8A%B9%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E6%AC%A0%E8%90%BD%E3%83%BB%E3%83%9E%E3%82%B9%E3%82%AF%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 10 | **`Critical`** | [Phi-4-multimodal（音声エンコーダのマスク破棄）](Phi-4-multimodal%EF%BC%88%E9%9F%B3%E5%A3%B0%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%80%E3%81%AE%E3%83%9E%E3%82%B9%E3%82%AF%E7%A0%B4%E6%A3%84%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 11 | **`Critical`** | [Provably Robust DPO（rDPO損失の非有界性）](Provably%20Robust%20DPO%EF%BC%88rDPO%E6%90%8D%E5%A4%B1%E3%81%AE%E9%9D%9E%E6%9C%89%E7%95%8C%E6%80%A7%EF%BC%89/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/RDPOUnbounded.lean) | — | `stdlib` | 数理的性質 |
| 12 | **`Critical`** | [PyTorch F.cosine_similarity（FP16既定epsアンダーフローによるNaN崩壊）](PyTorch%20F.cosine_similarity%EF%BC%88FP16%E6%97%A2%E5%AE%9Aeps%E3%82%A2%E3%83%B3%E3%83%80%E3%83%BC%E3%83%95%E3%83%AD%E3%83%BC%E3%81%AB%E3%82%88%E3%82%8BNaN%E5%B4%A9%E5%A3%8A%EF%BC%89/) | `numerics` | 数値境界の挙動候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 13 | **`Critical`** | [PyTorch MultiheadAttention（need_weightsによるNaN・0反転）](PyTorch%20MultiheadAttention%EF%BC%88need_weights%E3%81%AB%E3%82%88%E3%82%8BNaN%E3%83%BB0%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 14 | **`Critical`** | [PyTorch RMSNorm（二乗和オーバーフロー）](PyTorch%20RMSNorm%EF%BC%88%E4%BA%8C%E4%B9%97%E5%92%8C%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%89/) | `numerics` | 数値境界の挙動候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 15 | **`Critical`** | [PyTorch Wishart rsample（特異性フラグ反転と逆伝播クラッシュ）](PyTorch%20Wishart%20rsample%EF%BC%88%E7%89%B9%E7%95%B0%E6%80%A7%E3%83%95%E3%83%A9%E3%82%B0%E5%8F%8D%E8%BB%A2%E3%81%A8%E9%80%86%E4%BC%9D%E6%92%AD%E3%82%AF%E3%83%A9%E3%83%83%E3%82%B7%E3%83%A5%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 16 | **`Critical`** | [PyTorch clip_grad_norm_（共有勾配の√2水増しと二重縮小）](PyTorch%20clip_grad_norm_%EF%BC%88%E5%85%B1%E6%9C%89%E5%8B%BE%E9%85%8D%E3%81%AE%E2%88%9A2%E6%B0%B4%E5%A2%97%E3%81%97%E3%81%A8%E4%BA%8C%E9%87%8D%E7%B8%AE%E5%B0%8F%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 17 | **`Critical`** | [SciPy orthogonal_procrustes（整数行列での回転反転・スケール崩壊）](SciPy%20orthogonal_procrustes%EF%BC%88%E6%95%B4%E6%95%B0%E8%A1%8C%E5%88%97%E3%81%A7%E3%81%AE%E5%9B%9E%E8%BB%A2%E5%8F%8D%E8%BB%A2%E3%83%BB%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB%E5%B4%A9%E5%A3%8A%EF%BC%89/) | `numerics` | 数値境界の挙動候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 18 | **`Critical`** | [SciPy quadratic_assignment（整数行列での桁溢れによる誤割当）](SciPy%20quadratic_assignment%EF%BC%88%E6%95%B4%E6%95%B0%E8%A1%8C%E5%88%97%E3%81%A7%E3%81%AE%E6%A1%81%E6%BA%A2%E3%82%8C%E3%81%AB%E3%82%88%E3%82%8B%E8%AA%A4%E5%89%B2%E5%BD%93%EF%BC%89/) | `numerics` | 数値境界の挙動候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 19 | **`Critical`** | [SimPER: A Minimalist Approach to Preference Alignment without Hyperparameters](SimPER%EF%BC%9A%20A%20Minimalist%20Approach%20to%20Preference%20Alignment%20without%20Hyperparameters/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/SimPER.lean) | — | `stdlib` | 数理的性質 |
| 20 | **`Critical`** | [SimpleQA（openai simple-evalsの判定反転）](SimpleQA%EF%BC%88openai%20simple-evals%E3%81%AE%E5%88%A4%E5%AE%9A%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/SimpleQARegex.lean) | — | `stdlib` | 未確認 |
| 21 | **`Critical`** | [StaticSlidingWindowLayer（crop後のKVキャッシュ破損）](StaticSlidingWindowLayer%EF%BC%88crop%E5%BE%8C%E3%81%AEKV%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E7%A0%B4%E6%90%8D%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 22 | **`Critical`** | [Transformers Whole Word Masking（バイトレベルBPEでの全文1語崩壊）](Transformers%20Whole%20Word%20Masking%EF%BC%88%E3%83%90%E3%82%A4%E3%83%88%E3%83%AC%E3%83%99%E3%83%ABBPE%E3%81%A7%E3%81%AE%E5%85%A8%E6%96%871%E8%AA%9E%E5%B4%A9%E5%A3%8A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 23 | **`Critical`** | [Transformers create_causal_mask（is_causal=Falseでのposition_ids破棄と文書間リーク）](Transformers%20create_causal_mask%EF%BC%88is_causal%3DFalse%E3%81%A7%E3%81%AEposition_ids%E7%A0%B4%E6%A3%84%E3%81%A8%E6%96%87%E6%9B%B8%E9%96%93%E3%83%AA%E3%83%BC%E3%82%AF%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 24 | **`Critical`** | [Universal Speculative Decoding（LM Head置換とID空間混在）](Universal%20Speculative%20Decoding%EF%BC%88LM%20Head%E7%BD%AE%E6%8F%9B%E3%81%A8ID%E7%A9%BA%E9%96%93%E6%B7%B7%E5%9C%A8%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 25 | **`Critical`** | [bitsandbytes Triton 8-bit 最適化器（Lion・Adagradの減衰入れ替わり）](bitsandbytes%20Triton%208-bit%20%E6%9C%80%E9%81%A9%E5%8C%96%E5%99%A8%EF%BC%88Lion%E3%83%BBAdagrad%E3%81%AE%E6%B8%9B%E8%A1%B0%E5%85%A5%E3%82%8C%E6%9B%BF%E3%82%8F%E3%82%8A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/BitsAndBytesOptID.lean) | — | `stdlib` | 未確認 |
| 26 | **`Critical`** | [verl（rollout_rs K1棄却サンプリングの境界反転）](verl%EF%BC%88rollout_rs%20K1%E6%A3%84%E5%8D%B4%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AA%E3%83%B3%E3%82%B0%E3%81%AE%E5%A2%83%E7%95%8C%E5%8F%8D%E8%BB%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/VerlK1Boundary.lean) | — | `stdlib` | 未確認 |
| 27 | `High` | [DeepSeek-V4（圧縮AttentionとSDPA・パディング）](DeepSeek-V4%EF%BC%88%E5%9C%A7%E7%B8%AEAttention%E3%81%A8SDPA%E3%83%BB%E3%83%91%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 28 | `High` | [Extending Context Window of Large Language Models via Position Interpolation](Extending%20Context%20Window%20of%20Large%20Language%20Models%20via%20Position%20Interpolation/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/PositionInterpolation.lean) | — | `stdlib` | 数理的性質 |
| 29 | `High` | [Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow](Flow%20Straight%20and%20Fast%EF%BC%9A%20Learning%20to%20Generate%20and%20Transfer%20Data%20with%20Rectified%20Flow/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/RectifiedFlowIdentity.lean) | — | `stdlib` | 数理的性質 |
| 30 | `High` | [GPQA： A Graduate-Level Google-Proof Q&A Benchmark](GPQA%EF%BC%9A%20A%20Graduate-Level%20Google-Proof%20Q%26A%20Benchmark/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/GPQATableMismatch.lean) | — | `stdlib` | 未確認 |
| 31 | `High` | [Gemma 3 Technical Report](Gemma%203%20Technical%20Report/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Gemma3TableMismatch.lean) | — | `stdlib` | 未確認 |
| 32 | `High` | [Llama 4（NoPE温度調整の位置ID無視）](Llama%204%EF%BC%88NoPE%E6%B8%A9%E5%BA%A6%E8%AA%BF%E6%95%B4%E3%81%AE%E4%BD%8D%E7%BD%AEID%E7%84%A1%E8%A6%96%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 33 | `High` | [LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens](LongRoPE%EF%BC%9A%20The%20Context%20Window%20Extension%20of%20LLMs/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/LongRoPE.lean) | — | `stdlib` | 数理的性質 |
| 34 | `High` | [Mistral 7B](Mistral%207B/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Mistral7BTable2.lean) | — | `stdlib` | 未確認 |
| 35 | `High` | [PEFT DoRA（lora_dropout併用時のベース経路二重計算）](PEFT%20DoRA%EF%BC%88lora_dropout%E4%BD%B5%E7%94%A8%E6%99%82%E3%81%AE%E3%83%99%E3%83%BC%E3%82%B9%E7%B5%8C%E8%B7%AF%E4%BA%8C%E9%87%8D%E8%A8%88%E7%AE%97%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 36 | `High` | [RULER: What's the Real Context Size of Your Long-Context Language Models?](RULER%EF%BC%9A%20What%27s%20the%20Real%20Context%20Size%20of%20Your%20Long-Context%20Language%20Models%EF%BC%9F/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/RULERPosition.lean) | — | `external-data` | 未確認 |
| 37 | `High` | [SAELens JumpReLU（論文のReLU前活性化の欠落）](SAELens%20JumpReLU%EF%BC%88%E8%AB%96%E6%96%87%E3%81%AEReLU%E5%89%8D%E6%B4%BB%E6%80%A7%E5%8C%96%E3%81%AE%E6%AC%A0%E8%90%BD%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/SAELensJumpReLU.lean) | — | `torch-cpu` | 未確認 |
| 38 | `High` | [Score-Based Generative Modeling through Stochastic Differential Equations](Score-Based%20Generative%20Modeling%20through%20Stochastic%20Differential%20Equations/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/ScoreSDESign.lean) | — | `stdlib` | 数理的性質 |
| 39 | `High` | [Stay on topic with Classifier-Free Guidance](Stay%20on%20topic%20with%20Classifier-Free%20Guidance/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/LLMCFG.lean) | — | `stdlib` | 数理的性質 |
| 40 | `High` | [Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity](Switch%20Transformers%EF%BC%9A%20Scaling%20to%20Trillion%20Parameter%20Models%20with%20Simple%20and%20Efficient%20Sparsity/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/SwitchTransformers.lean) · [Rocq](formal/rocq/SwitchTransformers.v) · [Z3](formal/z3/verify_all.py) | 1 reproduced | `stdlib` | 数理的性質 |
| 41 | `High` | [Top-H Decoding： Adapting the Creativity and Coherence with Bounded Entropy in Text Generation](Top-H%20Decoding%EF%BC%9A%20Adapting%20the%20Creativity%20and%20Coherence%20with%20Bounded%20Entropy%20in%20Text%20Generation/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 42 | `High` | [Transformers Assisted Decoding（mm_token_type_ids未拡張）](Transformers%20Assisted%20Decoding%EF%BC%88mm_token_type_ids%E6%9C%AA%E6%8B%A1%E5%BC%B5%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 43 | `High` | [Transformers Assisted Decoding（stop_strings超過・Prompt Lookup候補禁止）](Transformers%20Assisted%20Decoding%EF%BC%88stop_strings%E8%B6%85%E9%81%8E%E3%83%BBPrompt%20Lookup%E5%80%99%E8%A3%9C%E7%A6%81%E6%AD%A2%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 44 | `High` | [Transformers SDPA Backend（s_aux Attention Sinkの無警告破棄）](Transformers%20SDPA%20Backend%EF%BC%88s_aux%20Attention%20Sink%E3%81%AE%E7%84%A1%E8%AD%A6%E5%91%8A%E7%A0%B4%E6%A3%84%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 45 | `High` | [Transformers StopStringCriteria（トークン内部分一致による早期停止誤爆）](Transformers%20StopStringCriteria%EF%BC%88%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E5%86%85%E9%83%A8%E5%88%86%E4%B8%80%E8%87%B4%E3%81%AB%E3%82%88%E3%82%8B%E6%97%A9%E6%9C%9F%E5%81%9C%E6%AD%A2%E8%AA%A4%E7%88%86%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 46 | `High` | [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](Tree%20of%20Thoughts%EF%BC%9A%20Deliberate%20Problem%20Solving%20with%20Large%20Language%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/ToTCrosswordsGRIM.lean) | — | `stdlib` | 未確認 |
| 47 | `High` | [WizardLM： Empowering Large Pre-Trained Language Models to Follow Complex Instructions](WizardLM%EF%BC%9A%20Empowering%20Large%20Pre-Trained%20Language%20Models%20to%20Follow%20Complex%20Instructions/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/WizardLMGRIM.lean) | — | `stdlib` | 未確認 |
| 48 | `Medium` | [AGIEval： A Human-Centric Benchmark for Evaluating Foundation Models](AGIEval%EF%BC%9A%20A%20Human-Centric%20Benchmark%20for%20Evaluating%20Foundation%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/AGIEvalTable2.lean) | — | `stdlib` | 未確認 |
| 49 | `Medium` | [Auxiliary-Loss-Free Load Balancing Strategy for Mixture-of-Experts](Auxiliary-Loss-Free%20Load%20Balancing%20Strategy%20for%20Mixture-of-Experts/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/AuxLossFree.lean) · [Rocq](formal/rocq/AuxLossFree.v) · [Z3](formal/z3/verify_all.py) | — | `stdlib` | 数理的性質 |
| 50 | `Medium` | [Contrastive Learning with Hard Negative Samples](Contrastive%20Learning%20with%20Hard%20Negative%20Samples/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/HardNegLipschitz.lean) | — | `stdlib` | 数理的性質 |
| 51 | `Medium` | [DeepSeek-V3 Technical Report](DeepSeek-V3%20Technical%20Report/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/DeepSeekV3.lean) · [Rocq](formal/rocq/DeepSeekV3.v) · [Z3](formal/z3/verify_all.py) | — | `stdlib` | 数理的性質 |
| 52 | `Medium` | [DeepSeek-V3.2（DSA Indexer Top-K同値タイブレーク）](DeepSeek-V3.2%EF%BC%88DSA%20Indexer%20Top-K%E5%90%8C%E5%80%A4%E3%82%BF%E3%82%A4%E3%83%96%E3%83%AC%E3%83%BC%E3%82%AF%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 53 | `Medium` | [Efficient Memory Management for Large Language Model Serving with PagedAttention](Efficient%20Memory%20Management%20for%20Large%20Language%20Model%20Serving%20with%20PagedAttention/) | `math` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 54 | `Medium` | [GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints](GQA%EF%BC%9A%20Training%20Generalized%20Multi-Query%20Transformer%20Models%20from%20Multi-Head%20Checkpoints/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/GQA.lean) | — | `stdlib` | 数理的性質 |
| 55 | `Medium` | [Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context](Gemini%201.5%EF%BC%9A%20Unlocking%20multimodal%20understanding%20across%20millions%20of%20tokens%20of%20context/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Gemini15TableGap.lean) | — | `stdlib` | 未確認 |
| 56 | `Medium` | [Gemma 2： Improving Open Language Models at a Practical Size](Gemma%202%EF%BC%9A%20Improving%20Open%20Language%20Models%20at%20a%20Practical%20Size/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Gemma2TableAverage.lean) | — | `stdlib` | 未確認 |
| 57 | `Medium` | [InternLM2 Technical Report](InternLM2%20Technical%20Report/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/InternLM2Table4.lean) | — | `stdlib` | 未確認 |
| 58 | `Medium` | [Llama 2： Open Foundation and Fine-Tuned Chat Models](Llama%202%EF%BC%9A%20Open%20Foundation%20and%20Fine-Tuned%20Chat%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Llama2Table4.lean) | — | `stdlib` | 未確認 |
| 59 | `Medium` | [LoRA: Low-Rank Adaptation of Large Language Models](LoRA%EF%BC%9A%20Low-Rank%20Adaptation%20of%20Large%20Language%20Models/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/LoRA.lean) | — | `stdlib` | 数理的性質 |
| 60 | `Medium` | [Locally Typical Sampling](Locally%20Typical%20Sampling/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/TypicalSampling.lean) | — | `stdlib` | 数理的性質 |
| 61 | `Medium` | [Mamba・Mamba2（past_key_valuesの無警告無視）](Mamba%E3%83%BBMamba2%EF%BC%88past_key_values%E3%81%AE%E7%84%A1%E8%AD%A6%E5%91%8A%E7%84%A1%E8%A6%96%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 62 | `Medium` | [Muon（微小勾配でのスケール不変性破綻）](Muon%EF%BC%88%E5%BE%AE%E5%B0%8F%E5%8B%BE%E9%85%8D%E3%81%A7%E3%81%AE%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB%E4%B8%8D%E5%A4%89%E6%80%A7%E7%A0%B4%E7%B6%BB%EF%BC%89/) | `numerics` | 数値境界の挙動候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 63 | `Medium` | [PEFT OFT・PSoft（Cayley-Neumann展開のoff-by-one）](PEFT%20OFT%E3%83%BBPSoft%EF%BC%88Cayley-Neumann%E5%B1%95%E9%96%8B%E3%81%AEoff-by-one%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/PEFTCayleyOffByOne.lean) | — | `torch-cpu` | 未確認 |
| 64 | `Medium` | [Phi-3 Technical Report： A Highly Capable Language Model Locally on Your Device](Phi-3%20Technical%20Report%EF%BC%9A%20A%20Highly%20Capable%20Language%20Model%20Locally%20on%20Your%20Device/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Phi3TableAverage.lean) | — | `stdlib` | 未確認 |
| 65 | `Medium` | [Proximal Policy Optimization Algorithms](Proximal%20Policy%20Optimization%20Algorithms/) | `math` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 66 | `Medium` | [Qwen2 Technical Report](Qwen2%20Technical%20Report/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Qwen2Table13.lean) | — | `stdlib` | 未確認 |
| 67 | `Medium` | [Qwen2.5-Math Technical Report: Toward Mathematical Expert Model via Self-Improvement](Qwen2.5-Math%20Technical%20Report%EF%BC%9A%20Toward%20Mathematical%20Expert%20Model%20via%20Self-Improvement/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Qwen25MathTableAvg.lean) | — | `stdlib` | 未確認 |
| 68 | `Medium` | [REINFORCE++： Stabilizing Critic-Free Policy Optimization with Global Advantage Normalization](REINFORCE%2B%2B%EF%BC%9A%20Stabilizing%20Critic-Free%20Policy%20Optimization%20with%20Global%20Advantage%20Normalization/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/ReinforcePPProof.lean) | — | `stdlib` | 数理的性質 |
| 69 | `Medium` | [Root Mean Square Layer Normalization](Root%20Mean%20Square%20Layer%20Normalization/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/RMSNorm.lean) · [Rocq](formal/rocq/RMSNorm.v) · [Z3](formal/z3/verify_all.py) | — | `stdlib` | 数理的性質 |
| 70 | `Medium` | [Training Compute-Optimal Large Language Models](Training%20Compute-Optimal%20Large%20Language%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/ChinchillaTableA3.lean) | — | `stdlib` | 未確認 |
| 71 | `Medium` | [Transformers DynamicSlidingWindowLayer（sliding_window=1での無制限膨張）](Transformers%20DynamicSlidingWindowLayer%EF%BC%88sliding_window%3D1%E3%81%A7%E3%81%AE%E7%84%A1%E5%88%B6%E9%99%90%E8%86%A8%E5%BC%B5%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 72 | `Medium` | [Transformers RoPE（head_dim=Noneでのフォールバック欠落）](Transformers%20RoPE%EF%BC%88head_dim%3DNone%E3%81%A7%E3%81%AE%E3%83%95%E3%82%A9%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AF%E6%AC%A0%E8%90%BD%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 73 | `Medium` | [Transformers YaRN RoPE（ネストrope_parametersでのtruncate参照先誤り）](Transformers%20YaRN%20RoPE%EF%BC%88%E3%83%8D%E3%82%B9%E3%83%88rope_parameters%E3%81%A7%E3%81%AEtruncate%E5%8F%82%E7%85%A7%E5%85%88%E8%AA%A4%E3%82%8A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 74 | `Medium` | [Transformers token_healing（BOS→PAD未復元）](Transformers%20token_healing%EF%BC%88BOS%E2%86%92PAD%E6%9C%AA%E5%BE%A9%E5%85%83%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 未確認 |
| 75 | `Low` | [Attention Is All You Need](Attention%20Is%20All%20You%20Need/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/AttentionPEWavelength.lean) | — | `stdlib` | 数理的性質 |
| 76 | `Low` | [Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift](Batch%20Normalization%EF%BC%9A%20Accelerating%20Deep%20Network%20Training%20by%20Reducing%20Internal%20Covariate%20Shift/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/BatchNormIdentity.lean) | — | `stdlib` | 数理的性質 |
| 77 | `Low` | [Fast Transformer Decoding: One Write-Head is All You Need](Fast%20Transformer%20Decoding%EF%BC%9A%20One%20Write-Head%20is%20All%20You%20Need/) | `math` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 78 | `Low` | [Muon： An optimizer for hidden layers in neural networks](Muon%EF%BC%9A%20An%20optimizer%20for%20hidden%20layers%20in%20neural%20networks/) | `math` | 数式・証明の反例候補 | スクリプト中心 | — | `torch-cpu` | 未確認 |
| 79 | `Low` | [On Layer Normalization in the Transformer Architecture](On%20Layer%20Normalization%20in%20the%20Transformer%20Architecture/) | `benchmark` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 80 | `Low` | [Scaling Laws for Neural Language Models](Scaling%20Laws%20for%20Neural%20Language%20Models/) | `math` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |
| 81 | `Low` | [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](Transformer-XL%EF%BC%9A%20Attentive%20Language%20Models%20Beyond%20a%20Fixed-Length%20Context/) | `benchmark` | 数式・証明の反例候補 | スクリプト中心 | — | `stdlib` | 未確認 |

</details>

<details>
<summary>既知・既報・後版で修正済の一覧表（44 件：既報 29 / 既知の制約 11 / 後版で修正済 4）</summary>

| # | 仮影響度 | ケース | 区分 | 機械分類 | 形式チェック | 追試 | 再現環境 | 状況 |
|---:|---|---|---|---|---|---|---|---|
| 1 | **`Critical`** | [AFMoE・GPT-OSS（パック系列の文書間リーク）](AFMoE%E3%83%BBGPT-OSS%EF%BC%88%E3%83%91%E3%83%83%E3%82%AF%E7%B3%BB%E5%88%97%E3%81%AE%E6%96%87%E6%9B%B8%E9%96%93%E3%83%AA%E3%83%BC%E3%82%AF%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 2 | **`Critical`** | [Adam: A Method for Stochastic Optimization](Adam%EF%BC%9A%20A%20Method%20for%20Stochastic%20Optimization/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/AdamConvergence.lean) · [Rocq](formal/rocq/AdamGamma.v) · [Z3](formal/z3/verify_all.py) | — | `stdlib` | 既知の制約 |
| 3 | **`Critical`** | [Bamba（キャッシュ時position_idsの0リセット）](Bamba%EF%BC%88%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E6%99%82position_ids%E3%81%AE0%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 4 | **`Critical`** | [Cross Entropy Loss](Cross%20Entropy%20Loss/) | `numerics` | 数値境界の挙動候補 | [Lean](formal/lean/CrossEntropyShift.lean) | — | `torch-cpu` | 既報 |
| 5 | **`Critical`** | [GLM-4V・GLM-46V（ビーム拡張時の動画特徴ドロップ）](GLM-4V%E3%83%BBGLM-46V%EF%BC%88%E3%83%93%E3%83%BC%E3%83%A0%E6%8B%A1%E5%BC%B5%E6%99%82%E3%81%AE%E5%8B%95%E7%94%BB%E7%89%B9%E5%BE%B4%E3%83%89%E3%83%AD%E3%83%83%E3%83%97%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 6 | **`Critical`** | [Liger-Kernel FusedLinearCrossEntropy（凍結入力での勾配消失）](Liger-Kernel%20FusedLinearCrossEntropy%EF%BC%88%E5%87%8D%E7%B5%90%E5%85%A5%E5%8A%9B%E3%81%A7%E3%81%AE%E5%8B%BE%E9%85%8D%E6%B6%88%E5%A4%B1%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `stdlib` | 既報 |
| 7 | **`Critical`** | [Liger-Kernel VESPO（vLLM token_maskのlog(0)による勾配消失）](Liger-Kernel%20VESPO%EF%BC%88vLLM%20token_mask%E3%81%AElog%280%29%E3%81%AB%E3%82%88%E3%82%8B%E5%8B%BE%E9%85%8D%E6%B6%88%E5%A4%B1%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 既報 |
| 8 | **`Critical`** | [Mamba・Jamba（複数トークン時の再帰状態破棄）](Mamba%E3%83%BBJamba%EF%BC%88%E8%A4%87%E6%95%B0%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E6%99%82%E3%81%AE%E5%86%8D%E5%B8%B0%E7%8A%B6%E6%85%8B%E7%A0%B4%E6%A3%84%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 9 | **`Critical`** | [ORPO: Monolithic Preference Optimization without Reference Model](ORPO%EF%BC%9A%20Monolithic%20Preference%20Optimization%20without%20Reference%20Model/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/ORPO.lean) · [Rocq](formal/rocq/ORPO.v) · [Z3](formal/z3/verify_all.py) | — | `root-stdlib` | 既報 |
| 10 | **`Critical`** | [PyTorch CPU Fused Adam・AdamW（非連続テンソル）](PyTorch%20CPU%20Fused%20Adam%E3%83%BBAdamW%EF%BC%88%E9%9D%9E%E9%80%A3%E7%B6%9A%E3%83%86%E3%83%B3%E3%82%BD%E3%83%AB%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 既報 |
| 11 | `High` | [Auto-Encoding Variational Bayes](Auto-Encoding%20Variational%20Bayes/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/VAEBernoulliEq.lean) | — | `stdlib` | 後版で修正済 |
| 12 | `High` | [BIG-Bench Hard（lm-eval-harnessのbbh_cot_fewshot抽出切り詰め）](BIG-Bench%20Hard%EF%BC%88lm-eval-harness%E3%81%AEbbh_cot_fewshot%E6%8A%BD%E5%87%BA%E5%88%87%E3%82%8A%E8%A9%B0%E3%82%81%EF%BC%89/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/BBHTruncation.lean) | — | `stdlib` | 既報 |
| 13 | `High` | [DeepScaleR: Surpassing O1-Preview with a 1.5B Model by Scaling RL](DeepScaleR%EF%BC%9A%20Surpassing%20O1-Preview%20with%20a%201.5B%20Model%20by%20Scaling%20RL/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/DeepScaleR.lean) · [Rocq](formal/rocq/DeepScaleR.v) · [Z3](formal/z3/verify_all.py) | — | `root-stdlib` | 既報 |
| 14 | `High` | [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](Direct%20Preference%20Optimization%EF%BC%9A%20Your%20Language%20Model%20is%20Secretly%20a%20Reward%20Model/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/DPOAppendixGrad.lean) | — | `stdlib` | 既報 |
| 15 | `High` | [Distributed Representations of Words and Phrases and their Compositionality](Distributed%20Representations%20of%20Words%20and%20Phrases%20and%20their%20Compositionality/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/Word2VecSubsample.lean) | — | `stdlib` | 既知の制約 |
| 16 | `High` | [GPT-4 Technical Report](GPT-4%20Technical%20Report/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/GPT4Table10.lean) | — | `stdlib` | 既報 |
| 17 | `High` | [Gemma 4（PLE逆引きとKV共有Prefill）](Gemma%204%EF%BC%88PLE%E9%80%86%E5%BC%95%E3%81%8D%E3%81%A8KV%E5%85%B1%E6%9C%89Prefill%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 18 | `High` | [Graph Attention Networks](Graph%20Attention%20Networks/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/GATStaticAttention.lean) | — | `stdlib` | 既知の制約 |
| 19 | `High` | [How Powerful are Graph Neural Networks?](How%20Powerful%20are%20Graph%20Neural%20Networks%EF%BC%9F/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/GINLemma4.lean) | — | `stdlib` | 後版で修正済 |
| 20 | `High` | [Instruction-Following Evaluation for Large Language Models](Instruction-Following%20Evaluation%20for%20Large%20Language%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/IFEvalFallback.lean) · [Rocq](formal/rocq/IFEvalFallback.v) | — | `external-data` | 既報 |
| 21 | `High` | [Liger-Kernel LUSPO（パディング混入と正規化不一致）](Liger-Kernel%20LUSPO%EF%BC%88%E3%83%91%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E6%B7%B7%E5%85%A5%E3%81%A8%E6%AD%A3%E8%A6%8F%E5%8C%96%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `torch-cpu` | 既報 |
| 22 | `High` | [LiveCodeBench（入力エコー除外による分母縮小・pass@k未ガード）](LiveCodeBench%EF%BC%88%E5%85%A5%E5%8A%9B%E3%82%A8%E3%82%B3%E3%83%BC%E9%99%A4%E5%A4%96%E3%81%AB%E3%82%88%E3%82%8B%E5%88%86%E6%AF%8D%E7%B8%AE%E5%B0%8F%E3%83%BBpass%40k%E6%9C%AA%E3%82%AC%E3%83%BC%E3%83%89%EF%BC%89/) | `benchmark` | 採点・表の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 23 | `High` | [LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding](LongBench%EF%BC%9A%20A%20Bilingual%2C%20Multitask%20Benchmark%20for%20Long%20Context%20Understanding/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/LongBenchScoring.lean) · [Rocq](formal/rocq/LongBenchScoring.v) | — | `external-data` | 既知の制約 |
| 24 | `High` | [MMLU-Pro: A More Robust and Challenging Multi-Task Language Understanding Benchmark](MMLU-Pro%EF%BC%9A%20A%20More%20Robust%20and%20Challenging%20Multi-Task%20Language%20Understanding%20Benchmark/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/MMLUProRetry.lean) · [Rocq](formal/rocq/MMLUProRetry.v) | — | `external-data` | 既知の制約 |
| 25 | `High` | [Mamba2・Nemotron-H・Zamba2（dt_limit不一致）](Mamba2%E3%83%BBNemotron-H%E3%83%BBZamba2%EF%BC%88dt_limit%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 26 | `High` | [On the difficulty of training Recurrent Neural Networks](On%20the%20difficulty%20of%20training%20Recurrent%20Neural%20Networks/) | `numerics` | 数値境界の挙動候補 | [Lean](formal/lean/GradientClipping.lean) · [Z3](formal/z3/verify_all.py) | — | `torch-cpu` | 既報 |
| 27 | `High` | [QLoRA: Efficient Finetuning of Quantized LLMs](QLoRA%EF%BC%9A%20Efficient%20Finetuning%20of%20Quantized%20LLMs/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/QLoRANF4.lean) | — | `stdlib` | 既知の制約 |
| 28 | `High` | [Qwen Technical Report](Qwen%20Technical%20Report/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/QwenCache.lean) · [Z3](formal/z3/verify_all.py) | — | `external-data` | 既報 |
| 29 | `High` | [Representation Learning with Contrastive Predictive Coding](Representation%20Learning%20with%20Contrastive%20Predictive%20Coding/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/CPCInfoNCE.lean) | — | `stdlib` | 後版で修正済 |
| 30 | `High` | [Robust Speech Recognition via Large-Scale Weak Supervision](Robust%20Speech%20Recognition%20via%20Large-Scale%20Weak%20Supervision/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/WhisperMask.lean) · [Z3](formal/z3/verify_all.py) | — | `external-data` | 既報 |
| 31 | `High` | [Simple and Effective Masked Diffusion Language Models](Simple%20and%20Effective%20Masked%20Diffusion%20Language%20Models/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/MDLMRateMatrix.lean) | — | `stdlib` | 後版で修正済 |
| 32 | `High` | [Spectral Normalization for Generative Adversarial Networks](Spectral%20Normalization%20for%20Generative%20Adversarial%20Networks/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/SpectralNormConv.lean) | — | `stdlib` | 既知の制約 |
| 33 | `High` | [SynthID Text Watermark（Assisted Decodingでの透かし崩壊）](SynthID%20Text%20Watermark%EF%BC%88Assisted%20Decoding%E3%81%A7%E3%81%AE%E9%80%8F%E3%81%8B%E3%81%97%E5%B4%A9%E5%A3%8A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | スクリプト中心 | — | `external-data` | 既報 |
| 34 | `High` | [Understanding R1-Zero-Like Training： A Critical Perspective](Understanding%20R1-Zero-Like%20Training%EF%BC%9A%20A%20Critical%20Perspective/) | `math` | 数式・証明の反例候補 | [Lean](formal/lean/DrGRPOBias.lean) | — | `stdlib` | 既知の制約 |
| 35 | `Medium` | [Autoformer: Decomposition Transformers with Auto-Correlation for Long-Term Series Forecasting](Autoformer%EF%BC%9A%20Decomposition%20Transformers%20with%20Auto-Correlation%20for%20Long-Term%20Series%20Forecasting/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/Autoformer.lean) · [Rocq](formal/rocq/Autoformer.v) | — | `stdlib` | 既知の制約 |
| 36 | `Medium` | [Decoupled Weight Decay Regularization](Decoupled%20Weight%20Decay%20Regularization/) | `numerics` | 数値境界の挙動候補 | [Lean](formal/lean/AdamWDecay.lean) · [Z3](formal/z3/verify_all.py) | — | `torch-cpu` | 既報 |
| 37 | `Medium` | [Differential Transformer](Differential%20Transformer/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/DifferentialTransformer.lean) · [Rocq](formal/rocq/DifferentialTransformer.v) | — | `root-stdlib` | 既知の制約 |
| 38 | `Medium` | [Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](Exploring%20the%20Limits%20of%20Transfer%20Learning%20with%20a%20Unified%20Text-to-Text%20Transformer/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/T5AllMasked.lean) · [Z3](formal/z3/verify_all.py) | — | `external-data` | 既知の制約 |
| 39 | `Medium` | [HuggingFace's Transformers: State-of-the-art Natural Language Processing](HuggingFace%27s%20Transformers%EF%BC%9A%20State-of-the-art%20Natural%20Language%20Processing/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/HFLeftPad.lean) | — | `external-data` | 既報 |
| 40 | `Medium` | [Layer Normalization](Layer%20Normalization/) | `numerics` | 数値境界の挙動候補 | [Lean](formal/lean/LayerNormRounding.lean) · [Z3](formal/z3/verify_all.py) | 1 reproduced | `torch-cpu` | 既報 |
| 41 | `Medium` | [Mixtral of Experts](Mixtral%20of%20Experts/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/MixtralAuxTopK.lean) | — | `external-data` | 既報 |
| 42 | `Medium` | [RoFormer: Enhanced Transformer with Rotary Position Embedding](RoFormer%EF%BC%9A%20Enhanced%20Transformer%20with%20Rotary%20Position%20Embedding/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/RoFormerReload.lean) | — | `external-data` | 既報 |
| 43 | `Medium` | [The Llama 3 Herd of Models](The%20Llama%203%20Herd%20of%20Models/) | `benchmark` | 採点・表の相違候補 | [Lean](formal/lean/Llama3Table5.lean) | — | `stdlib` | 既報 |
| 44 | `Medium` | [Transformers Beam Search（pad_token_id=0のfalsy誤判定）](Transformers%20Beam%20Search%EF%BC%88pad_token_id%3D0%E3%81%AEfalsy%E8%AA%A4%E5%88%A4%E5%AE%9A%EF%BC%89/) | `implementation` | 実装仕様の相違候補 | [Lean](formal/lean/BeamPadFalsy.lean) | — | `external-data` | 既報 |

</details>
<!-- AUTO-CATALOG:END -->

<!-- AUTO-SECTIONS:START -->
<a id="paper-cases"></a>

## 1. 論文の数式・表に関する確認候補（全 63 件）

> _未確認・数理的性質 **46 件**を本文に表示し、既知・既報・後版で修正済 **17 件**は各小節のドロップダウンに格納しています。すべて AI 作成・人手未確認の候補ですので、原典と再現コードをご確認ください。_

### 数式・定理・証明の反例候補（未確認・数理的性質 25 / 既知・既報・修正済 11）

- **`[Critical]`** [Lightning Attention-2： A Free Lunch for Handling Unlimited Sequence Lengths in LLMs](Lightning%20Attention-2%EF%BC%9A%20A%20Free%20Lunch%20for%20Handling%20Unlimited%20Sequence%20Lengths%20in%20LLMs/)（Lean 4 · 数理的性質） — Eq.(9) と Algorithm 1 の減衰行列定義、および逆伝播 Eq.(16)/(18) の指数が互いに食い違う可能性。
- **`[Critical]`** [Native Sparse Attention： Hardware-Aligned and Natively Trainable Sparse Attention](Native%20Sparse%20Attention%EF%BC%9A%20Hardware-Aligned%20and%20Natively%20Trainable%20Sparse%20Attention/)（Lean 4 · 数理的性質） — Eq.(7) の範囲や Eq.(9) の添字計算により、一部トークン欠落や重複計上が生じ得る可能性。
- **`[Critical]`** [Provably Robust DPO（rDPO損失の非有界性）](Provably%20Robust%20DPO%EF%BC%88rDPO%E6%90%8D%E5%A4%B1%E3%81%AE%E9%9D%9E%E6%9C%89%E7%95%8C%E6%80%A7%EF%BC%89/)（Lean 4 · 数理的性質） — 不偏推定量として定義された rDPO 損失が、有限標本では下に非有界になり得る性質。
- **`[Critical]`** [SimPER: A Minimalist Approach to Preference Alignment without Hyperparameters](SimPER%EF%BC%9A%20A%20Minimalist%20Approach%20to%20Preference%20Alignment%20without%20Hyperparameters/)（Lean 4 · 数理的性質） — 損失が線形であるため、TV 距離の近似最小化を述べる Theorem 3.1 に反例が生じ得る可能性。
- `[High]` [Extending Context Window of Large Language Models via Position Interpolation](Extending%20Context%20Window%20of%20Large%20Language%20Models%20via%20Position%20Interpolation/)（Lean 4 · 数理的性質） — 付録 A の補助不等式の向きにより、Theorem 2.1 の補間誤差上界が中点で超え得る可能性。
- `[High]` [Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow](Flow%20Straight%20and%20Fast%EF%BC%9A%20Learning%20to%20Generate%20and%20Transfer%20Data%20with%20Rectified%20Flow/)（Lean 4 · 数理的性質） — Theorem 3.4 証明中の式 `diff` で左辺の 2 乗が抜けており、そのままでは等式が成り立たない可能性。
- `[High]` [LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens](LongRoPE%EF%BC%9A%20The%20Context%20Window%20Extension%20of%20LLMs/)（Lean 4 · 数理的性質） — §3.1 の NTK 補間式 `λ = s^i` が本来の指数形式と異なり、論文自身の探索上限ともずれる可能性。
- `[High]` [Score-Based Generative Modeling through Stochastic Differential Equations](Score-Based%20Generative%20Modeling%20through%20Stochastic%20Differential%20Equations/)（Lean 4 · 数理的性質） — 付録 F の SMLD 記述で `s_θ` の推定符号が `+z/σ_i` となっており、直前の損失と逆符号の可能性。
- `[High]` [Stay on topic with Classifier-Free Guidance](Stay%20on%20topic%20with%20Classifier-Free%20Guidance/)（Lean 4 · 数理的性質） — 逐次正規化定数が前置トークンに依存するため、トークン列向け Eq.(6) が厳密には成り立たない可能性。
- `[High]` [Switch Transformers](Switch%20Transformers%EF%BC%9A%20Scaling%20to%20Trillion%20Parameter%20Models%20with%20Simple%20and%20Efficient%20Sparsity/)（Lean 4 · Rocq · Z3 · 数理的性質） — 均等配分（`L = 1`）より低い補助損失を取る非均等配分が存在し得る性質。
- `[Medium]` [Auxiliary-Loss-Free Load Balancing](Auxiliary-Loss-Free%20Load%20Balancing%20Strategy%20for%20Mixture-of-Experts/)（Lean 4 · Rocq · Z3 · 数理的性質） — 複数ステップ平均で均等に見えても、各ステップ単体では偏りが残り得る性質。
- `[Medium]` [Contrastive Learning with Hard Negative Samples](Contrastive%20Learning%20with%20Hard%20Negative%20Samples/)（Lean 4 · 数理的性質） — 証明中の対数下界とリプシッツ定数が、直後の論文自身の不等式条件と整合しない可能性。
- `[Medium]` [DeepSeek-V3](DeepSeek-V3%20Technical%20Report/)（Lean 4 · Rocq · Z3 · 数理的性質） — バイアス項の扱いにより、補助損失が均等でも実際のトークン配分が偏り得る性質。
- `[Medium]` [Efficient Memory Management for Large Language Model Serving with PagedAttention](Efficient%20Memory%20Management%20for%20Large%20Language%20Model%20Serving%20with%20PagedAttention/)（未確認） — Eq. (4) の分母は `exp(ロジット和)` になっており、印刷式のままでは softmax にならない可能性がある。
- `[Medium]` [GQA](GQA%EF%BC%9A%20Training%20Generalized%20Multi-Query%20Transformer%20Models%20from%20Multi-Head%20Checkpoints/)（Lean 4 · 数理的性質） — 機能が同じ 2 つのモデルでも、鍵ヘッドの平均化後に異なる出力になり得る性質。
- `[Medium]` [LoRA](LoRA%EF%BC%9A%20Low-Rank%20Adaptation%20of%20Large%20Language%20Models/)（Lean 4 · 数理的性質） — 初期出力が同一でも、`B=0` からの初回更新が初期行列 `A` の向きに依存し得る性質。
- `[Medium]` [Locally Typical Sampling](Locally%20Typical%20Sampling/)（Lean 4 · 数理的性質） — §3 のタイピカル集合の記述で、補集合の確率が本来の主張と逆向きに書かれている可能性。
- `[Medium]` [Proximal Policy Optimization Algorithms](Proximal%20Policy%20Optimization%20Algorithms/)（未確認） — Eq. (10)・(11) の末項の指数 `T-t+1` は `T-t-1` が正しく、印刷式のままでは割引が2ステップ分ずれる可能性がある。
- `[Medium]` [REINFORCE++： Stabilizing Critic-Free Policy Optimization with Global Advantage Normalization](REINFORCE%2B%2B%EF%BC%9A%20Stabilizing%20Critic-Free%20Policy%20Optimization%20with%20Global%20Advantage%20Normalization/)（Lean 4 · 数理的性質） — 付録 A Step 3 の途中等式が N=2 等で発散し得る可能性（定理の結論自体は別途成立し得る）。
- `[Medium]` [RMSNorm](Root%20Mean%20Square%20Layer%20Normalization/)（Lean 4 · Rocq · Z3 · 数理的性質） — 固定の `ε > 0` があるため、微小振幅の入力ではスケール不変性が成り立たない場合があり得る。
- `[Low]` [Attention Is All You Need](Attention%20Is%20All%20You%20Need/)（Lean 4 · 数理的性質） — §3.5 の波長範囲 `2π`〜`10000·2π` は、有限の `d_model` では上限に厳密到達しない可能性。
- `[Low]` [Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift](Batch%20Normalization%EF%BC%9A%20Accelerating%20Deep%20Network%20Training%20by%20Reducing%20Internal%20Covariate%20Shift/)（Lean 4 · 数理的性質） — Algorithm 1 に安定化定数 `ε > 0` があるため、§3.1 の設定だけでは厳密な恒等写像にならない可能性。
- `[Low]` [Fast Transformer Decoding: One Write-Head is All You Need](Fast%20Transformer%20Decoding%EF%BC%9A%20One%20Write-Head%20is%20All%20You%20Need/)（未確認） — §2.4.1 の `bhmk=bn^2` は論文自身の仮定の下では誤りで、正しくは `bnd` の可能性がある。
- `[Low]` [Muon： An optimizer for hidden layers in neural networks](Muon%EF%BC%9A%20An%20optimizer%20for%20hidden%20layers%20in%20neural%20networks/)（未確認） — docstring 記載の特異値範囲 `Uniform(0.5, 1.5)` が、5 ステップ反復の実測と一致しない可能性。
- `[Low]` [Scaling Laws for Neural Language Models](Scaling%20Laws%20for%20Neural%20Language%20Models/)（未確認） — Eq. (6.7) の係数 `4x10^10`・指数 `0.26` は論文自身の fit から導くと `2.2x10^10`・`0.27` になり、約1.8倍ずれる可能性がある。

<details>
<summary>既知・既報・修正済（11 件：既報 1 / 既知の制約 6 / 後版で修正済 4）</summary>

- **`[Critical]`** [Adam: A Method for Stochastic Optimization](Adam%EF%BC%9A%20A%20Method%20for%20Stochastic%20Optimization/)（Lean 4 · Rocq · Z3 · 既知の制約） — Theorem 4.1（平均リグレット収束）と Lemma 10.4 について、有界勾配下で反例が生じ得る（既知の議論）。
- `[High]` [Auto-Encoding Variational Bayes](Auto-Encoding%20Variational%20Bayes/)（Lean 4 · 後版で修正済） — v1 のベルヌーイ・デコーダ式で `y = exp(...)` の範囲外や符号反転が生じ得る（最新版で修正済）。
- `[High]` [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](Direct%20Preference%20Optimization%EF%BC%9A%20Your%20Language%20Model%20is%20Secretly%20a%20Reward%20Model/)（Lean 4 · 既報） — 付録 A.4 の導出で好み方向と符号が反転し、勾配重みが本文 Eq.(8) と相補になる可能性。
- `[High]` [Distributed Representations of Words and Phrases and their Compositionality](Distributed%20Representations%20of%20Words%20and%20Phrases%20and%20their%20Compositionality/)（Lean 4 · 既知の制約） — サブサンプリング式 Eq.(5) は、閾値未満の語彙に対して負の値を返す場合があり得る。
- `[High]` [Graph Attention Networks](Graph%20Attention%20Networks/)（Lean 4 · 既知の制約） — Eq.(1)–(2) の構造上、キー順位がクエリ節点に依存しない静的アテンションになり得る（既知の性質）。
- `[High]` [How Powerful are Graph Neural Networks?](How%20Powerful%20are%20Graph%20Neural%20Networks%EF%BC%9F/)（Lean 4 · 後版で修正済） — v1 の Lemma 4 構成は非有界な有限多重集合で非単射になり得る（v2 で条件修正済）。
- `[High]` [QLoRA: Efficient Finetuning of Quantized LLMs](QLoRA%EF%BC%9A%20Efficient%20Finetuning%20of%20Quantized%20LLMs/)（Lean 4 · 既知の制約） — §3 の NF4 定義式で端点発散が生じ得て、印刷表でも等占有・MSE 最適性が成り立たない可能性。
- `[High]` [Representation Learning with Contrastive Predictive Coding](Representation%20Learning%20with%20Contrastive%20Predictive%20Coding/)（Lean 4 · 後版で修正済） — v1 付録 A.1 の点毎不等式 `p(x|c) >= p(x)` は一般には成り立たない可能性（後版で修正済）。
- `[High]` [Simple and Effective Masked Diffusion Language Models](Simple%20and%20Effective%20Masked%20Diffusion%20Language%20Models/)（Lean 4 · 後版で修正済） — v1 §6 の CTMC レート行列で符号や `1/α_t` 係数が不足し、Eq.(2) と一致しない可能性（後版で修正済）。
- `[High]` [Spectral Normalization for Generative Adversarial Networks](Spectral%20Normalization%20for%20Generative%20Adversarial%20Networks/)（Lean 4 · 既知の制約） — 2D リシェイプによる正規化では、畳み込み作用素の真のスペクトルノルムを過小評価し得る（既知の議論）。
- `[High]` [Understanding R1-Zero-Like Training： A Critical Perspective](Understanding%20R1-Zero-Like%20Training%EF%BC%9A%20A%20Critical%20Perspective/)（Lean 4 · 既知の制約） — グループ平均ベースラインに自身の報酬が含まれるため、付録 Eq.(6) 期待値に `(1-1/G)` 倍の差が生じ得る。

</details>

### 公開論文の掲載表・数値の整合性候補（未確認・数理的性質 16 / 既知・既報・修正済 2）

- `[High]` [GPQA： A Graduate-Level Google-Proof Q&A Benchmark](GPQA%EF%BC%9A%20A%20Graduate-Level%20Google-Proof%20Q%26A%20Benchmark/)（Lean 4 · 未確認） — 同じ検証者精度が Table 2 と Table 5 の 6 セルで食い違っている可能性。
- `[High]` [Gemma 3 Technical Report](Gemma%203%20Technical%20Report/)（Lean 4 · 未確認） — Table 6 と Table 18 で、同一モデルの LiveCodeBench・HiddenMath 数値が食い違っている可能性。
- `[High]` [Mistral 7B](Mistral%207B/)（Lean 4 · 未確認） — Table 2 キャプションの「全指標で上回る」記述が、同表 NQ 列（28.8 vs 29.0）と食い違う可能性。
- `[High]` [Tree of Thoughts: Deliberate Problem Solving with Large Language Models](Tree%20of%20Thoughts%EF%BC%9A%20Deliberate%20Problem%20Solving%20with%20Large%20Language%20Models/)（Lean 4 · 未確認） — Crosswords 結果表の 3 セルが、記載分母（500 / 200 / 20）の整数比率では到達しない可能性。
- `[High]` [WizardLM： Empowering Large Pre-Trained Language Models to Follow Complex Instructions](WizardLM%EF%BC%9A%20Empowering%20Large%20Pre-Trained%20Language%20Models%20to%20Follow%20Complex%20Instructions/)（Lean 4 · 未確認） — greedy 設定下で小数第 2 位の GSM8K 記載値 30 件中 24 件が、`k/1319` と一致しない可能性。
- `[Medium]` [AGIEval： A Human-Centric Benchmark for Evaluating Foundation Models](AGIEval%EF%BC%9A%20A%20Human-Centric%20Benchmark%20for%20Evaluating%20Foundation%20Models/)（Lean 4 · 未確認） — Table 2 の zero-shot TD-003 平均（38.1）が記載 21 タスクの平均（37.67）と合わない可能性。
- `[Medium]` [Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context](Gemini%201.5%EF%BC%9A%20Unlocking%20multimodal%20understanding%20across%20millions%20of%20tokens%20of%20context/)（Lean 4 · 未確認） — Table `tab:coco_bias2` で Flash と Pro の地域別 Acc. Gap（9.0 と 11.6）が入れ替わっている可能性。
- `[Medium]` [Gemma 2： Improving Open Language Models at a Practical Size](Gemma%202%EF%BC%9A%20Improving%20Open%20Language%20Models%20at%20a%20Practical%20Size/)（Lean 4 · 未確認） — Gemma-2 2B の 8 項目平均（記載 50.0）が、表示 8 値の平均（50.125）とずれている可能性。
- `[Medium]` [InternLM2 Technical Report](InternLM2%20Technical%20Report/)（Lean 4 · 未確認） — Table 4 の `Ratio(%)` 合計が 99（Total 記載は 100）となり、2.17B 行の `8`（2.17/24.40≈8.89%）と食い違う可能性。
- `[Medium]` [Llama 2： Open Foundation and Fine-Tuned Chat Models](Llama%202%EF%BC%9A%20Open%20Foundation%20and%20Fine-Tuned%20Chat%20Models/)（Lean 4 · 未確認） — Table 4 の `Math` 列に、7B・13B のみ GSM8K 単体値が入っている可能性。
- `[Medium]` [Phi-3 Technical Report： A Highly Capable Language Model Locally on Your Device](Phi-3%20Technical%20Report%EF%BC%9A%20A%20Highly%20Capable%20Language%20Model%20Locally%20on%20Your%20Device/)（Lean 4 · 未確認） — 6 ページ表の `Average` 行 2 箇所が、同列 20 項目の単純平均と一致しない可能性。
- `[Medium]` [Qwen2 Technical Report](Qwen2%20Technical%20Report/)（Lean 4 · 未確認） — Table 13 の GPT-3.5-Turbo-1106 平均（3.16）が、同列 10 言語スコアの平均（3.263）と異なる可能性。
- `[Medium]` [Qwen2.5-Math Technical Report: Toward Mathematical Expert Model via Self-Improvement](Qwen2.5-Math%20Technical%20Report%EF%BC%9A%20Toward%20Mathematical%20Expert%20Model%20via%20Self-Improvement/)（Lean 4 · 未確認） — Table の 7B-Instruct CoT 平均（62.9）が 7 項目平均（63.29）と異なり、本文とも 0.1 ずれる可能性。
- `[Medium]` [Training Compute-Optimal Large Language Models](Training%20Compute-Optimal%20Large%20Language%20Models/)（Lean 4 · 未確認） — Table A3 の 175B 行 FLOPs（`1.26e+24`）が、同行トークン数からの `6ND`（`1.26e+25`）と 1 桁異なる可能性。
- `[Low]` [On Layer Normalization in the Transformer Architecture](On%20Layer%20Normalization%20in%20the%20Transformer%20Architecture/)（未確認） — §4.2 のBERT速度比較はPost-LN/Pre-LNが入れ替わっており、字面ではPre-LNが40%遅いことになる可能性がある。
- `[Low]` [Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context](Transformer-XL%EF%BC%9A%20Attentive%20Language%20Models%20Beyond%20a%20Fixed-Length%20Context/)（未確認） — 要旨の「80% and 450% longer」は単一の設定では両立せず、`r=0.1` では 80% と約603% になる可能性がある。

<details>
<summary>既知・既報・修正済（2 件：既報 2）</summary>

- `[High]` [GPT-4 Technical Report](GPT-4%20Technical%20Report/)（Lean 4 · 既報） — Table 10 の USA Biolympiad 行で、汚染率 3.00%（150 問中 4.5 問）と全体スコアが整合しない可能性。
- `[Medium]` [The Llama 3 Herd of Models](The%20Llama%203%20Herd%20of%20Models/)（Lean 4 · 既報） — Table 5 の Faulty GPU 割合（30.1%）が `148/419 = 35.3%` と異なり、合計も 94.9% になる可能性。

</details>

### 数値計算の境界挙動候補（未確認・数理的性質 5 / 既知・既報・修正済 4）

- **`[Critical]`** [PyTorch `F.cosine_similarity`（FP16 既定 `eps` アンダーフロー）](PyTorch%20F.cosine_similarity%EF%BC%88FP16%E6%97%A2%E5%AE%9Aeps%E3%82%A2%E3%83%B3%E3%83%80%E3%83%BC%E3%83%95%E3%83%AD%E3%83%BC%E3%81%AB%E3%82%88%E3%82%8BNaN%E5%B4%A9%E5%A3%8A%EF%BC%89/)（未確認） — 既定 `eps=1e-8` が FP16 で `0.0` に丸まり、ゼロベクトル入力で `NaN` になる可能性。
- **`[Critical]`** [PyTorch RMSNorm（二乗和オーバーフロー）](PyTorch%20RMSNorm%EF%BC%88%E4%BA%8C%E4%B9%97%E5%92%8C%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%95%E3%83%AD%E3%83%BC%EF%BC%89/)（未確認） — FP32・BF16 の大きな有限入力で二乗和がオーバーフローし、出力と勾配が 0 になる可能性。
- **`[Critical]`** [SciPy `orthogonal_procrustes`（整数行列での回転反転）](SciPy%20orthogonal_procrustes%EF%BC%88%E6%95%B4%E6%95%B0%E8%A1%8C%E5%88%97%E3%81%A7%E3%81%AE%E5%9B%9E%E8%BB%A2%E5%8F%8D%E8%BB%A2%E3%83%BB%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB%E5%B4%A9%E5%A3%8A%EF%BC%89/)（未確認） — 整数行列のまま積を計算して桁溢れし、同一行列の整列で `-I` が返る可能性。
- **`[Critical]`** [SciPy `quadratic_assignment`（整数行列での桁溢れ誤割当）](SciPy%20quadratic_assignment%EF%BC%88%E6%95%B4%E6%95%B0%E8%A1%8C%E5%88%97%E3%81%A7%E3%81%AE%E6%A1%81%E6%BA%A2%E3%82%8C%E3%81%AB%E3%82%88%E3%82%8B%E8%AA%A4%E5%89%B2%E5%BD%93%EF%BC%89/)（未確認） — 整数型のまま目的関数を積算して桁溢れし、劣化した割当を返す可能性。
- `[Medium]` [Muon（微小勾配でのスケール不変性）](Muon%EF%BC%88%E5%BE%AE%E5%B0%8F%E5%8B%BE%E9%85%8D%E3%81%A7%E3%81%AE%E3%82%B9%E3%82%B1%E3%83%BC%E3%83%AB%E4%B8%8D%E5%A4%89%E6%80%A7%E7%A0%B4%E7%B6%BB%EF%BC%89/)（未確認） — BF16 での `+ 1e-7` 加算により、微小勾配でスケール不変性が崩れる可能性。

<details>
<summary>既知・既報・修正済（4 件：既報 4）</summary>

- **`[Critical]`** [Cross Entropy（実装資料）](Cross%20Entropy%20Loss/)（Lean 4 · 既報） — 低精度計算で共通シフトを加えると、同じ確率分布でも勾配の符号が反転し得る現象。
- `[High]` [Gradient Clipping（勾配クリッピング）](On%20the%20difficulty%20of%20training%20Recurrent%20Neural%20Networks/)（Lean 4 · Z3 · 既報） — FP16 等では二乗和のオーバーフローにより、分割方法次第で勾配が全消失し得る。
- `[Medium]` [AdamW](Decoupled%20Weight%20Decay%20Regularization/)（Lean 4 · Z3 · 既報） — 低精度（BF16 等）では重み減衰の更新幅が丸められ、重みが変化しない場合があり得る。
- `[Medium]` [Layer Normalization](Layer%20Normalization/)（Lean 4 · Z3 · 既報） — BF16 逆伝播で平均値の丸め誤差が残ると、出力和が 0 でも入力勾配が残る可能性。

</details>

<a id="impl-cases"></a>

## 2. 公開実装・評価ハーネスに関する確認候補（全 62 件）

> _未確認・数理的性質 **35 件**を本文に表示し、既知・既報・後版で修正済 **27 件**は各小節のドロップダウンに格納しています。いずれも対象バージョン依存の確認候補（AI 作成・人手未確認）です。_

### 正規化・損失・最適化（未確認・数理的性質 4 / 既知・既報・修正済 2）

- **`[Critical]`** [BitNet（weight_scale逆量子化方向の反転）](BitNet%EF%BC%88weight_scale%E9%80%86%E9%87%8F%E5%AD%90%E5%8C%96%E6%96%B9%E5%90%91%E3%81%AE%E5%8F%8D%E8%BB%A2%EF%BC%89/)（未確認） — 既定 `BitLinear` や GGUF 変換器で、`weight_scale` が乗算ではなく除算になっている可能性。
- **`[Critical]`** [PyTorch `Wishart.rsample`（特異性フラグ反転・逆伝播クラッシュ）](PyTorch%20Wishart%20rsample%EF%BC%88%E7%89%B9%E7%95%B0%E6%80%A7%E3%83%95%E3%83%A9%E3%82%B0%E5%8F%8D%E8%BB%A2%E3%81%A8%E9%80%86%E4%BC%9D%E6%92%AD%E3%82%AF%E3%83%A9%E3%83%83%E3%82%B7%E3%83%A5%EF%BC%89/)（未確認） — 特異性チェックの真偽反転により正常サンプルが再抽選され、逆伝播が例外終了する可能性。
- **`[Critical]`** [PyTorch `clip_grad_norm_`（共有勾配の√2水増し・二重縮小）](PyTorch%20clip_grad_norm_%EF%BC%88%E5%85%B1%E6%9C%89%E5%8B%BE%E9%85%8D%E3%81%AE%E2%88%9A2%E6%B0%B4%E5%A2%97%E3%81%97%E3%81%A8%E4%BA%8C%E9%87%8D%E7%B8%AE%E5%B0%8F%EF%BC%89/)（未確認） — 共有 `.grad` を含むリストで総ノルムが √2 倍になり、CPU で縮小係数が 2 回掛かる可能性。
- **`[Critical]`** [bitsandbytes Triton 8-bit 最適化器（Lion・Adagradの減衰入れ替わり）](bitsandbytes%20Triton%208-bit%20%E6%9C%80%E9%81%A9%E5%8C%96%E5%99%A8%EF%BC%88Lion%E3%83%BBAdagrad%E3%81%AE%E6%B8%9B%E8%A1%B0%E5%85%A5%E3%82%8C%E6%9B%BF%E3%82%8F%E3%82%8A%EF%BC%89/)（Lean 4 · 未確認） — `OPTIMIZER_ID == 2` の分岐条件により、Lion と Adagrad の重み減衰が入れ替わる可能性（関連 #1992）。

<details>
<summary>既知・既報・修正済（2 件：既報 2）</summary>

- **`[Critical]`** [Liger-Kernel FusedLinearCrossEntropy（凍結入力での勾配消失）](Liger-Kernel%20FusedLinearCrossEntropy%EF%BC%88%E5%87%8D%E7%B5%90%E5%85%A5%E5%8A%9B%E3%81%A7%E3%81%AE%E5%8B%BE%E9%85%8D%E6%B6%88%E5%A4%B1%EF%BC%89/)（既報） — `_input.requires_grad` で重み勾配が制御され、凍結特徴上のヘッド学習で勾配が `None` になる可能性（#1644）。
- **`[Critical]`** [PyTorch CPU Fused Adam・AdamW（非連続テンソル）](PyTorch%20CPU%20Fused%20Adam%E3%83%BBAdamW%EF%BC%88%E9%9D%9E%E9%80%A3%E7%B6%9A%E3%83%86%E3%83%B3%E3%82%BD%E3%83%AB%EF%BC%89/)（既報） — CPU 版 `fused=True` へ非連続ビューを渡すと、親バッファの他要素が書き換わる可能性（#205497）。

</details>

### Attention・位置表現・適応・拡散・SAE（未確認・数理的性質 13 / 既知・既報・修正済 3）

- **`[Critical]`** [BitNet GPU（`wqkv` `weight_scale` の 3 等分インデックス）](BitNet%20GPU%EF%BC%88wqkv%20weight_scale%E3%81%AE3%E7%AD%89%E5%88%86%E3%82%A4%E3%83%B3%E3%83%87%E3%83%83%E3%82%AF%E3%82%B9%E8%AA%A4%E3%82%8A%EF%BC%89/)（Lean 4 · 未確認） — CUDA カーネルが `wqkv` を均等 3 分割して参照し、Q/K/V の一部行で別スケールが掛かる可能性。
- **`[Critical]`** [Diffusers FlowMatchEuler（per_token_timestepsのdt符号反転）](Diffusers%20FlowMatchEuler%EF%BC%88per_token_timesteps%E3%81%AEdt%E7%AC%A6%E5%8F%B7%E5%8F%8D%E8%BB%A2%EF%BC%89/)（Lean 4 · 未確認） — `per_token_timesteps` 経路で `dt` の符号が逆向きになり、Euler 更新が逆進する可能性。
- **`[Critical]`** [Min-SNR Diffusion（_predict_xstart_from_vのt.shape誤ブロードキャスト）](Min-SNR%20Diffusion%EF%BC%88_predict_xstart_from_v%E3%81%AEt.shape%E8%AA%A4%E3%83%96%E3%83%AD%E3%83%BC%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%EF%BC%89/)（未確認） — `x_t.shape` ではなく `t.shape` でブロードキャストし、形状不一致や誤計算が起きる可能性。
- **`[Critical]`** [PyTorch MultiheadAttention（need_weightsによるNaN・0反転）](PyTorch%20MultiheadAttention%EF%BC%88need_weights%E3%81%AB%E3%82%88%E3%82%8BNaN%E3%83%BB0%E5%8F%8D%E8%BB%A2%EF%BC%89/)（未確認） — `need_weights` の有無だけで、全マスク行の出力が `NaN` と `0.0` に切り替わる可能性。
- `[High]` [DeepSeek-V4（圧縮AttentionとSDPA・パディング）](DeepSeek-V4%EF%BC%88%E5%9C%A7%E7%B8%AEAttention%E3%81%A8SDPA%E3%83%BB%E3%83%91%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%EF%BC%89/)（未確認） — SDPA 経路で圧縮 Attention が無効化され、パディングや位置オフセットが無視される可能性。
- `[High]` [Llama 4（NoPE温度調整の位置ID無視）](Llama%204%EF%BC%88NoPE%E6%B8%A9%E5%BA%A6%E8%AA%BF%E6%95%B4%E3%81%AE%E4%BD%8D%E7%BD%AEID%E7%84%A1%E8%A6%96%EF%BC%89/)（未確認） — `attn_temperature_tuning` が行ごとの `position_ids` と左パディングを無視する可能性。
- `[High]` [PEFT DoRA（lora_dropout併用時のベース経路二重計算）](PEFT%20DoRA%EF%BC%88lora_dropout%E4%BD%B5%E7%94%A8%E6%99%82%E3%81%AE%E3%83%99%E3%83%BC%E3%82%B9%E7%B5%8C%E8%B7%AF%E4%BA%8C%E9%87%8D%E8%A8%88%E7%AE%97%EF%BC%89/)（未確認） — `lora_dropout > 0` での訓練時、ベース層出力が二重に加算されるような挙動になる可能性。
- `[High]` [SAELens JumpReLU（論文のReLU前活性化の欠落）](SAELens%20JumpReLU%EF%BC%88%E8%AB%96%E6%96%87%E3%81%AEReLU%E5%89%8D%E6%B4%BB%E6%80%A7%E5%8C%96%E3%81%AE%E6%AC%A0%E8%90%BD%EF%BC%89/)（Lean 4 · 未確認） — 論文 Appendix J の `relu(...)` が省かれており、負の前活性化で閾値勾配が 0 になる可能性。
- `[High]` [Transformers SDPA Backend（s_aux Attention Sinkの無警告破棄）](Transformers%20SDPA%20Backend%EF%BC%88s_aux%20Attention%20Sink%E3%81%AE%E7%84%A1%E8%AD%A6%E5%91%8A%E7%A0%B4%E6%A3%84%EF%BC%89/)（未確認） — SDPA 経路で `s_aux` 引数が `**kwargs` に吸収され、警告なく無視される可能性。
- `[Medium]` [DeepSeek-V3.2（DSA Indexer Top-K同値タイブレーク）](DeepSeek-V3.2%EF%BC%88DSA%20Indexer%20Top-K%E5%90%8C%E5%80%A4%E3%82%BF%E3%82%A4%E3%83%96%E3%83%AC%E3%83%BC%E3%82%AF%EF%BC%89/)（未確認） — ゼロ出力の多発と `topk` の同値処理により、キャッシュ・チャンク分割で出力がずれる可能性。
- `[Medium]` [PEFT OFT・PSoft（Cayley-Neumann展開のoff-by-one）](PEFT%20OFT%E3%83%BBPSoft%EF%BC%88Cayley-Neumann%E5%B1%95%E9%96%8B%E3%81%AEoff-by-one%EF%BC%89/)（Lean 4 · 未確認） — ループ上限の off-by-one により展開項が 1 つ減り、直交性誤差が大きくなる可能性。
- `[Medium]` [Transformers RoPE（`head_dim=None` フォールバック欠落）](Transformers%20RoPE%EF%BC%88head_dim%3DNone%E3%81%A7%E3%81%AE%E3%83%95%E3%82%A9%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AF%E6%AC%A0%E8%90%BD%EF%BC%89/)（未確認） — 一部 RoPE 計算関数が `head_dim=None` をそのまま受け取り、`TypeError` になる可能性。
- `[Medium]` [Transformers YaRN RoPE（ネスト `rope_parameters` の `truncate` 参照先）](Transformers%20YaRN%20RoPE%EF%BC%88%E3%83%8D%E3%82%B9%E3%83%88rope_parameters%E3%81%A7%E3%81%AEtruncate%E5%8F%82%E7%85%A7%E5%85%88%E8%AA%A4%E3%82%8A%EF%BC%89/)（未確認） — 層別ネスト辞書の `truncate=False` ではなく親辞書を参照し、逆周波数がずれる可能性。

<details>
<summary>既知・既報・修正済（3 件：既報 2 / 既知の制約 1）</summary>

- **`[Critical]`** [AFMoE・GPT-OSS（パック系列の文書間リーク）](AFMoE%E3%83%BBGPT-OSS%EF%BC%88%E3%83%91%E3%83%83%E3%82%AF%E7%B3%BB%E5%88%97%E3%81%AE%E6%96%87%E6%9B%B8%E9%96%93%E3%83%AA%E3%83%BC%E3%82%AF%EF%BC%89/)（既報） — `position_ids` 未渡しにより、パック系列で文書境界を越えて注意が漏れる可能性（関連 #51072）。
- `[Medium]` [Autoformer](Autoformer%EF%BC%9A%20Decomposition%20Transformers%20with%20Auto-Correlation%20for%20Long-Term%20Series%20Forecasting/)（Lean 4 · Rocq · 既知の制約） — 訓練時の遅延選択が、同じバッチ内の他系列に依存して推論時とずれる可能性。
- `[Medium]` [RoFormer / RoPE](RoFormer%EF%BC%9A%20Enhanced%20Transformer%20with%20Rotary%20Position%20Embedding/)（Lean 4 · 既報） — BF16 保存・再読込の過程で、非永続 `inv_freq` の精度が変わり回転周波数がずれる可能性。

</details>

### マルチモーダル・音声（未確認・数理的性質 3 / 既知・既報・修正済 2）

- **`[Critical]`** [Gemma 4 Unified（forwardとgenerateの画像マスク不一致）](Gemma%204%20Unified%EF%BC%88forward%E3%81%A8generate%E3%81%AE%E7%94%BB%E5%83%8F%E3%83%9E%E3%82%B9%E3%82%AF%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/)（未確認） — `forward()` と `generate()` で画像マスク生成が異なり、未来トークン参照が起きる可能性。
- **`[Critical]`** [Nemotron ASR Streaming（チャンク0有効フレーム欠落・マスク反転）](Nemotron%20ASR%20Streaming%EF%BC%88%E3%83%81%E3%83%A3%E3%83%B3%E3%82%AF0%E6%9C%89%E5%8A%B9%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E6%AC%A0%E8%90%BD%E3%83%BB%E3%83%9E%E3%82%B9%E3%82%AF%E5%8F%8D%E8%BB%A2%EF%BC%89/)（未確認） — チャンク 0 の有効フレーム欠落や、eager 経路のマスク反転で NaN が出る可能性（PR #48817）。
- **`[Critical]`** [Phi-4-multimodal（音声エンコーダのマスク破棄）](Phi-4-multimodal%EF%BC%88%E9%9F%B3%E5%A3%B0%E3%82%A8%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%80%E3%81%AE%E3%83%9E%E3%82%B9%E3%82%AF%E7%A0%B4%E6%A3%84%EF%BC%89/)（未確認） — bool マスクを `masked_fill` せず加算し、禁止キー側へ注意重みが漏れる可能性。

<details>
<summary>既知・既報・修正済（2 件：既報 2）</summary>

- **`[Critical]`** [GLM-4V・GLM-46V（ビーム拡張時の動画特徴ドロップ）](GLM-4V%E3%83%BBGLM-46V%EF%BC%88%E3%83%93%E3%83%BC%E3%83%A0%E6%8B%A1%E5%BC%B5%E6%99%82%E3%81%AE%E5%8B%95%E7%94%BB%E7%89%B9%E5%BE%B4%E3%83%89%E3%83%AD%E3%83%83%E3%83%97%EF%BC%89/)（既報） — トークン ID 参照の食い違いにより、ビーム拡張時に動画特徴が脱落する可能性（#49274）。
- `[High]` [Gemma 4（PLE逆引きとKV共有Prefill）](Gemma%204%EF%BC%88PLE%E9%80%86%E5%BC%95%E3%81%8D%E3%81%A8KV%E5%85%B1%E6%9C%89Prefill%EF%BC%89/)（既報） — PLE 逆引きの pad 行参照や KV 共有 Prefill の `NoneType` 添字で例外が起きる可能性（#51857・#51578）。

</details>

### キャッシュ・マスク・SSM・生成（未確認・数理的性質 10 / 既知・既報・修正済 9）

- **`[Critical]`** [StaticSlidingWindowLayer（crop後のKVキャッシュ破損）](StaticSlidingWindowLayer%EF%BC%88crop%E5%BE%8C%E3%81%AEKV%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E7%A0%B4%E6%90%8D%EF%BC%89/)（未確認） — 窓が満杯になった後の `crop()` で `cumulative_length` が更新されず、KV スロットがずれる可能性。
- **`[Critical]`** [Transformers `create_causal_mask`（`is_causal=False` での文書間リーク）](Transformers%20create_causal_mask%EF%BC%88is_causal%3DFalse%E3%81%A7%E3%81%AEposition_ids%E7%A0%B4%E6%A3%84%E3%81%A8%E6%96%87%E6%9B%B8%E9%96%93%E3%83%AA%E3%83%BC%E3%82%AF%EF%BC%89/)（未確認） — `is_causal=False` 経路で `position_ids` が無視され、パック系列で文書間リークが起きる可能性。
- **`[Critical]`** [Universal Speculative Decoding（LM Head置換とID空間混在）](Universal%20Speculative%20Decoding%EF%BC%88LM%20Head%E7%BD%AE%E6%8F%9B%E3%81%A8ID%E7%A9%BA%E9%96%93%E6%B7%B7%E5%9C%A8%EF%BC%89/)（未確認） — 剪定済み LM Head の置換や ID 空間の混在により、投機デコードの無損失性が崩れる可能性。
- `[High]` [Top-H Decoding： Adapting the Creativity and Coherence with Bounded Entropy in Text Generation](Top-H%20Decoding%EF%BC%9A%20Adapting%20the%20Creativity%20and%20Coherence%20with%20Bounded%20Entropy%20in%20Text%20Generation/)（未確認） — 論文・公式実装・HF 実装の間でアルゴリズム挙動が 3 通りに食い違う可能性。
- `[High]` [Transformers Assisted Decoding（mm_token_type_ids未拡張）](Transformers%20Assisted%20Decoding%EF%BC%88mm_token_type_ids%E6%9C%AA%E6%8B%A1%E5%BC%B5%EF%BC%89/)（未確認） — assisted decoding で `mm_token_type_ids` が拡張されず、形状不一致が起きる可能性。
- `[High]` [Transformers Assisted Decoding（stop_strings超過・Prompt Lookup候補禁止）](Transformers%20Assisted%20Decoding%EF%BC%88stop_strings%E8%B6%85%E9%81%8E%E3%83%BBPrompt%20Lookup%E5%80%99%E8%A3%9C%E7%A6%81%E6%AD%A2%EF%BC%89/)（未確認） — Prompt Lookup の擬似ロジット処理やブロック途中の `stop_strings` 見落としが起きる可能性（#48039）。
- `[High]` [Transformers `StopStringCriteria`（トークン内部分一致による早期停止誤爆）](Transformers%20StopStringCriteria%EF%BC%88%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E5%86%85%E9%83%A8%E5%88%86%E4%B8%80%E8%87%B4%E3%81%AB%E3%82%88%E3%82%8B%E6%97%A9%E6%9C%9F%E5%81%9C%E6%AD%A2%E8%AA%A4%E7%88%86%EF%BC%89/)（未確認） — 末尾一致でなく最新トークン内部の部分一致でも生成が早期停止する可能性。
- `[Medium]` [Mamba・Mamba2（past_key_valuesの無警告無視）](Mamba%E3%83%BBMamba2%EF%BC%88past_key_values%E3%81%AE%E7%84%A1%E8%AD%A6%E5%91%8A%E7%84%A1%E8%A6%96%EF%BC%89/)（未確認） — 旧引数 `past_key_values=` を渡しても警告なく無視される可能性。
- `[Medium]` [Transformers `DynamicSlidingWindowLayer`（`sliding_window=1` 無制限膨張）](Transformers%20DynamicSlidingWindowLayer%EF%BC%88sliding_window%3D1%E3%81%A7%E3%81%AE%E7%84%A1%E5%88%B6%E9%99%90%E8%86%A8%E5%BC%B5%EF%BC%89/)（未確認） — `sliding_window=1` のスライスが `[0:]` となり、キャッシュが切り詰められない可能性。
- `[Medium]` [Transformers token_healing（BOS→PAD未復元）](Transformers%20token_healing%EF%BC%88BOS%E2%86%92PAD%E6%9C%AA%E5%BE%A9%E5%85%83%EF%BC%89/)（未確認） — 補完不要な行でも BOS が PAD に置き換わったまま戻らず、空白が落ちる可能性。

<details>
<summary>既知・既報・修正済（9 件：既報 8 / 既知の制約 1）</summary>

- **`[Critical]`** [Bamba（キャッシュ時position_idsの0リセット）](Bamba%EF%BC%88%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5%E6%99%82position_ids%E3%81%AE0%E3%83%AA%E3%82%BB%E3%83%83%E3%83%88%EF%BC%89/)（既報） — キャッシュ推論時の既定 `position_ids` で、毎ステップ RoPE 位置が 0 に戻る可能性（#52145）。
- **`[Critical]`** [Mamba・Jamba（複数トークン時の再帰状態破棄）](Mamba%E3%83%BBJamba%EF%BC%88%E8%A4%87%E6%95%B0%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E6%99%82%E3%81%AE%E5%86%8D%E5%B8%B0%E7%8A%B6%E6%85%8B%E7%A0%B4%E6%A3%84%EF%BC%89/)（既報） — キャッシュ付きで複数トークンを投入すると、既存の再帰状態が引き継がれない可能性（#50195）。
- `[High]` [Mamba2・Nemotron-H・Zamba2（dt_limit不一致）](Mamba2%E3%83%BBNemotron-H%E3%83%BBZamba2%EF%BC%88dt_limit%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/)（既報） — `dt_limit` がチャンク経路のみに適用され、1 トークン生成経路で省かれる可能性（#49465・#50187）。
- `[High]` [Qwen](Qwen%20Technical%20Report/)（Lean 4 · Z3 · 既報） — 明示マスクなしでキャッシュへ複数トークン追加すると、未来トークンが混ざる可能性。
- `[High]` [Whisper](Robust%20Speech%20Recognition%20via%20Large-Scale%20Weak%20Supervision/)（Lean 4 · Z3 · 既報） — キャッシュ追加時に `q_len < k_len` となると、参照する三角マスクの位置がずれる可能性。
- `[High]` [SynthID Text Watermark（Assisted Decoding での透かし履歴）](SynthID%20Text%20Watermark%EF%BC%88Assisted%20Decoding%E3%81%A7%E3%81%AE%E9%80%8F%E3%81%8B%E3%81%97%E5%B4%A9%E5%A3%8A%EF%BC%89/)（既報） — 棄却されたドラフトトークンが透かし状態履歴を進めてしまう可能性（#50051）。
- `[Medium]` [T5](Exploring%20the%20Limits%20of%20Transfer%20Learning%20with%20a%20Unified%20Text-to-Text%20Transformer/)（Lean 4 · Z3 · 既知の制約） — 全位置がマスクされた行でも、有限下限マスクによりマスク対象の値が残る可能性。
- `[Medium]` [Transformers](HuggingFace%27s%20Transformers%EF%BC%9A%20State-of-the-art%20Natural%20Language%20Processing/)（Lean 4 · 既報） — `PAD == EOS` の条件で左パディングを行うと、n-gram 制約が EOS を禁止する可能性。
- `[Medium]` [Transformers Beam Search（pad_token_id=0のfalsy誤判定）](Transformers%20Beam%20Search%EF%BC%88pad_token_id%3D0%E3%81%AEfalsy%E8%AA%A4%E5%88%A4%E5%AE%9A%EF%BC%89/)（Lean 4 · 既報） — `pad_token_id=0` が偽値判定され、終了済みビームが EOS で埋められる可能性（#50857）。

</details>

### MoE・学習処理・RL（未確認・数理的性質 2 / 既知・既報・修正済 6）

- **`[Critical]`** [Transformers `Whole Word Masking`（バイトレベル BPE の単語境界）](Transformers%20Whole%20Word%20Masking%EF%BC%88%E3%83%90%E3%82%A4%E3%83%88%E3%83%AC%E3%83%99%E3%83%ABBPE%E3%81%A7%E3%81%AE%E5%85%A8%E6%96%871%E8%AA%9E%E5%B4%A9%E5%A3%8A%EF%BC%89/)（未確認） — オフセット隙間のみで語境界を判定するため、バイトレベル BPE で全文が 1 語扱いになる可能性。
- **`[Critical]`** [verl（rollout_rs K1棄却サンプリングの境界反転）](verl%EF%BC%88rollout_rs%20K1%E6%A3%84%E5%8D%B4%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AA%E3%83%B3%E3%82%B0%E3%81%AE%E5%A2%83%E7%95%8C%E5%8F%8D%E8%BB%A2%EF%BC%89/)（Lean 4 · 未確認） — `-log_ratio` をそのまま閾値比較するため、非対称な棄却境界が逆数側へ反転する可能性。

<details>
<summary>既知・既報・修正済（6 件：既報 5 / 既知の制約 1）</summary>

- **`[Critical]`** [Liger-Kernel VESPO（vLLM token_maskのlog(0)による勾配消失）](Liger-Kernel%20VESPO%EF%BC%88vLLM%20token_mask%E3%81%AElog%280%29%E3%81%AB%E3%82%88%E3%82%8B%E5%8B%BE%E9%85%8D%E6%B6%88%E5%A4%B1%EF%BC%89/)（既報） — 比率 0 のトークンをマスクせず `log()` に通すため、系列重みと損失がゼロ付近へ落ちる可能性（#1783）。
- **`[Critical]`** [ORPO](ORPO%EF%BC%9A%20Monolithic%20Preference%20Optimization%20without%20Reference%20Model/)（Lean 4 · Rocq · Z3 · 既報） — 右端パディングの扱いにより、損失の選好順序が逆転する場合があり得る。
- `[High]` [DeepScaleR / verl](DeepScaleR%EF%BC%9A%20Surpassing%20O1-Preview%20with%20a%201.5B%20Model%20by%20Scaling%20RL/)（Lean 4 · Rocq · Z3 · 既報） — 動的マイクロバッチの分割の仕方によって、計算される勾配が変わる可能性。
- `[High]` [Liger-Kernel LUSPO（パディング混入と正規化不一致）](Liger-Kernel%20LUSPO%EF%BC%88%E3%83%91%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E6%B7%B7%E5%85%A5%E3%81%A8%E6%AD%A3%E8%A6%8F%E5%8C%96%E4%B8%8D%E4%B8%80%E8%87%B4%EF%BC%89/)（既報） — `per_token_loss` に `attention_mask` が掛からず、一部条件でパディングが混入する可能性（#1710）。
- `[Medium]` [Differential Transformer](Differential%20Transformer/)（Lean 4 · Rocq · 既知の制約） — 鍵の複製順序の違いにより、差分を取る相手のアテンションマップが変わり得る性質。
- `[Medium]` [Mixtral of Experts](Mixtral%20of%20Experts/)（Lean 4 · 既報） — BF16 丸めの影響で、ルーターと補助損失が異なる専門家を選ぶ場合があり得る。

</details>

### ベンチマーク・採点（未確認・数理的性質 3 / 既知・既報・修正済 5）

- **`[Critical]`** [EvalPlus（Mbpp 164・295の恒真式パス）](EvalPlus%EF%BC%88Mbpp%20164%E3%83%BB295%E3%81%AE%E6%81%92%E7%9C%9F%E5%BC%8F%E3%83%91%E3%82%B9%EF%BC%89/)（Lean 4 · 未確認） — 特殊オラクルの `exact_match or True` 等により、誤った解答も正解扱いになる可能性。
- **`[Critical]`** [SimpleQA（openai simple-evalsの判定反転）](SimpleQA%EF%BC%88openai%20simple-evals%E3%81%AE%E5%88%A4%E5%AE%9A%E5%8F%8D%E8%BB%A2%EF%BC%89/)（Lean 4 · 未確認） — 採点用正規表現が単語内の文字に誤一致し、`CORRECT` と `NOT_ATTEMPTED` が入れ替わる可能性。
- `[High]` [RULER](RULER%EF%BC%9A%20What%27s%20the%20Real%20Context%20Size%20of%20Your%20Long-Context%20Language%20Models%EF%BC%9F/)（Lean 4 · 未確認） — 一部の頻度課題が、単語を数えずに位置情報だけで解けてしまう可能性。

<details>
<summary>既知・既報・修正済（5 件：既報 3 / 既知の制約 2）</summary>

- `[High]` [BIG-Bench Hard（lm-eval-harnessのbbh_cot_fewshot抽出切り詰め）](BIG-Bench%20Hard%EF%BC%88lm-eval-harness%E3%81%AEbbh_cot_fewshot%E6%8A%BD%E5%87%BA%E5%88%87%E3%82%8A%E8%A9%B0%E3%82%81%EF%BC%89/)（Lean 4 · 既報） — 末尾 1 文字を要求する正規表現により、正解 `123` が `12` と切り詰められる可能性（関連 #4720）。
- `[High]` [IFEval](Instruction-Following%20Evaluation%20for%20Large%20Language%20Models/)（Lean 4 · Rocq · 既報） — 言語判定に失敗した出力が、厳格な言語指定チェックを通過してしまう可能性。
- `[High]` [LiveCodeBench（入力エコー除外による分母縮小・pass@k未ガード）](LiveCodeBench%EF%BC%88%E5%85%A5%E5%8A%9B%E3%82%A8%E3%82%B3%E3%83%BC%E9%99%A4%E5%A4%96%E3%81%AB%E3%82%88%E3%82%8B%E5%88%86%E6%AF%8D%E7%B8%AE%E5%B0%8F%E3%83%BBpass%40k%E6%9C%AA%E3%82%AC%E3%83%BC%E3%83%89%EF%BC%89/)（既報） — 部分一致除外で分母が縮小し、`k > n` でも `pass@k` が `1.0` を返す可能性（#158・#187）。
- `[High]` [LongBench](LongBench%EF%BC%9A%20A%20Bilingual%2C%20Multitask%20Benchmark%20for%20Long%20Context%20Understanding/)（Lean 4 · Rocq · 既知の制約） — 参照コードそのものを予測として渡しても、採点結果が 0 になり得る仕様制約。
- `[High]` [MMLU-Pro](MMLU-Pro%EF%BC%9A%20A%20More%20Robust%20and%20Challenging%20Multi-Task%20Language%20Understanding%20Benchmark/)（Lean 4 · Rocq · 既知の制約） — 誤答のみ再試行するオプションが正解ラベルを参照する仕様で、評価に影響し得る。

</details>
<!-- AUTO-SECTIONS:END -->

<a id="quick-check"></a>

## 検証の仕組みとクイック確認

- **フォルダ構成:** 各フォルダは論文・プロジェクトの題名に対応し（コロンと疑問符は全角）、`README.md`・`case.json`・再現スクリプト・比較対照・`verification.svg` を収録しています。
- **CI で自動確認している範囲:** `--check-visuals` は初期 24 件の SVG 生成一致と全件の SVG 安全性・埋め込みを検査し、`--audit-claims` は全151出力ファイルの SHA-256・初期 24 件の深層数値アサーション・全フォルダの不変条件を確認します。外部パッケージや重みが必要なケースは、保存済み出力の SHA-256 と固定版手順（[REPRODUCE.md](REPRODUCE.md)）で記録しています。
- **対象外（主張しないこと）:** 探索的な確認候補の記録であり、研究不正の有無、実運用での発生頻度、公開ベンチマーク順位への影響は判断しません。

Python 3.10 以降で、リポジトリ直下から基本検証を一括実行できます：

```sh
python3 scripts/validate.py --check-catalog --check-visuals --audit-claims --check-readme
```

<details>
<summary>追加の検証・自動整形コマンド（Lean 4 / Rocq / Z3 / PyTorch CPU / ドキュメント自動同期）</summary>

```sh
python3 scripts/format_docs.py --check                       # 全ケース README の読みやすさ・自動ブロック整形検査
python3 scripts/update_readme.py --check                     # ルート README・既知ドロップダウン・メタデータ同期検査
python3 scripts/check_formal_axioms.py --target lean         # Lean 4 証明検証（sorry ゼロ・標準公理のみ）
python3 scripts/check_formal_axioms.py --target rocq         # Rocq/Coq 証明検証（公理ゼロ）
python3 formal/z3/verify_all.py                              # Z3 SMT 独立クロスチェック
python3 scripts/validate.py --run-torch --strict-torch-diff  # CPU 版 PyTorch 検算を厳格実行
```

`--run-torch` には PyTorch、`check_formal_axioms.py` / `verify_all.py` にはそれぞれ Lean 4 / Rocq / Z3 が必要です。各事例の対象バージョンと外部手順は [REPRODUCE.md](REPRODUCE.md) を参照してください。

</details>

> [!CAUTION]
> **再掲（AI 生成・人手未確認・断定ではありません）:** 本文書および各フォルダの記述・仮影響度ランクは AI が作成した確認候補であり、人間による確認は行っていません。結論をそのまま鵜呑みにせず、上のコマンドや原典リンクからご自身で裏取りしてください。誤記や解釈違いを見つけた場合は Issue や PR でお知らせください。

## ライセンス

[MIT](LICENSE)。参照している外部論文・コード・データの権利は各提供元の条件に従う。
