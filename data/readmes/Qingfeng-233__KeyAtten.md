# KeyAtten

[简体中文](README.zh-CN.md) · [Evaluation report](EVALUATION-PUBLIC.md) · [DOI](https://doi.org/10.5281/zenodo.19451584) · [MIT](LICENSE)

KeyAtten extracts keywords and phrases from English and Chinese text. By default, it ranks words by the Transformer attention they receive. No labeled data or fine-tuning is required.

## Quick start

Requires Python 3.10 or later.

```bash
pip install "keyatten[inference,en]"
```

```python
from keyatten import KeyAttenExtractor

ext = KeyAttenExtractor(model="sentence-transformers/all-MiniLM-L6-v2", language="en")
text = "Researchers use deep learning to detect wildfires in satellite images."
print(ext.extract_keywords(text, top_k=3))
# ['wildfires', 'deep', 'deep learning']
```

For Chinese, run `pip install "keyatten[inference,zh]"` and set `model="thenlper/gte-small-zh"` and `language="zh"`. Both languages support local model paths.

## Batch extraction

Fit inverse document frequency (IDF) on your collection to downweight common words.

```python
docs = [text, "Researchers use drone images to assess flood damage."]
ext.fit_idf(docs)
print(ext.extract_keywords_batch(docs, method="fusion_attn_idf", top_k=3))
```

Use `ext.update_idf(new_docs)` to add documents. For the default `received_attn` method, call `ext.extract_keywords_batch(docs)` directly without fitting IDF.

## Other uses

| Task | How |
|---|---|
| Get word weights in text order | `ext.extract_word_weights(text)` |
| Add Chinese terms | Pass `user_dict=["遥感影像", "森林火灾"]` to the constructor |
| Run on CPU with ONNX Runtime | Install `keyatten[en,lightweight]` and use `backend="onnx"` with an [exported attention model](benchmark/tools/gte_onnx_probe.py) |
| Rerank Chinese phrases with Qwen | [CandidateSegmentAttentionExtractor](src/extractors/candidate_segment.py) requires a BIO checkpoint. Loading a LoRA adapter also requires `peft`. |

[Extractor options](src/extractors/attention.py) · [Training](train/README.md) · [Benchmarks](benchmark/README.md) · [SAMRank paper](https://doi.org/10.18653/v1/2023.emnlp-main.630)
