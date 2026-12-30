# Czech ASR Ensemble with an LLM Referee

**Self-hosted Czech speech-to-text service and benchmark. Two open-weight ASR models transcribe the audio, a language model picks the better transcript and corrects obvious errors.**

![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![Language: Czech](https://img.shields.io/badge/speech-Czech-d7141a)
![GPU: 16 GB VRAM](https://img.shields.io/badge/GPU-16%20GB%20VRAM-6f42c1)

No single ASR model gets Czech right everywhere: one is best on read speech, another on phone calls, and they make *different* mistakes. This project runs both on the same speech segments and lets a language model pick the more plausible transcript, segment by segment, and fix obvious errors. Everything can run on your own hardware, so recordings do not have to leave your network.

| | Result |
| --- | --- |
| **Common Voice 17**, Czech test split (9,067 recordings) | **4.43% WER**, the lowest of all 28 tested systems and **29% fewer errors** than the best standalone model |
| **Real phone calls** (183 calls, 8 kHz) | **25.93% WER**, the best of all 28 self-hosted systems, ahead of OpenAI and on par with ElevenLabs Scribe v2, behind Google Chirp 3 and the newer Scribe v3 |
| **Hardware** | one worker peaks at **10.7 GiB VRAM** with diarization, measured on a GeForce RTX 5060 Ti 16 GB (the LLM runs on a separate server) |
| **Speed** | one hour of phone calls in **about 15 minutes** per worker |

*WER (word error rate) is the share of words that are wrong, missing or added compared with a human-checked reference. Lower is better.*

The repository contains two main projects:

- **[`my_asr`](#my_asr-the-transcription-service)**: an asynchronous REST service with a job queue, GPU workers, LLM refinement and optional speaker diarization.
- **[`asr_eval`](#asr_eval-the-benchmark)**: a benchmark framework that evaluates local models, inference engines and cloud services on the same data.

It started as the practical part of a master's thesis at the University of Ostrava. This is an anonymized public copy of a private research repository, see [Data and privacy](#data-and-privacy).

> [!NOTE]
> **This is a living project.** The `main` branch keeps changing as [development continues](#discussion-and-next-steps) and new models are tested. The exact state that belongs to the thesis is preserved in the [`thesis-submission`](https://github.com/cizekmilan/czech-asr-llm-pipeline/tree/thesis-submission) tag.

**Contents:** [How it works](#how-it-works) · [What made the difference](#what-made-the-difference) · [Results](#results) · [my_asr](#my_asr-the-transcription-service) · [asr_eval](#asr_eval-the-benchmark) · [API keys and models](#api-keys-and-models) · [Experiments](#additional-experiments) · [Fine-tuning](#fine-tuning-whisper-for-czech) · [Next steps](#discussion-and-next-steps) · [Other languages](#adapting-to-another-language) · [Limitations](#limitations) · [Repository layout](#repository-layout) · [Citation](#citation)

## How it works

A recording passes through a chain of independent blocks. The key idea is that several ASR models transcribe the same pieces of speech, and a language model then decides between their versions. Diarization is optional and does not affect the recognized text. In ASR terms, this is a hypothesis-level ensemble (system combination), similar in spirit to ROVER, with an LLM instead of voting.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/asr_pipeline_dark.svg">
  <img src="docs/figures/asr_pipeline.svg" alt="Pipeline: preprocessing, VAD segmentation, several ASR models in parallel, LLM post-processing and optional speaker assignment">
</picture>

1. **Preprocessing.** FFmpeg converts any common audio format to 16 kHz mono.
2. **Segmentation.** Silero VAD finds speech and the service merges it into chunks that fit one Whisper window.
3. **Two ASR models.** [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (running in [NVIDIA NeMo](https://github.com/NVIDIA/NeMo)) and [Whisper large-v3](https://huggingface.co/openai/whisper-large-v3) (running in [Faster Whisper](https://github.com/SYSTRAN/faster-whisper)) transcribe the *same* chunks, so their outputs can be compared one to one.
4. **LLM referee.** A language model, [gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b), selects the more plausible variant for each chunk and makes only minimal corrections. If all variants already agree, the LLM is skipped.
5. **Speakers (optional).** Diarization with [pyannote](https://huggingface.co/pyannote/speaker-diarization-community-1) runs independently of recognition, and its speaker labels are aligned to the final text.

ASR models, the LLM and the diarization tool are replaceable: a new model needs one adapter, and the LLM only has to offer an OpenAI-compatible API.

### The LLM as a referee, not an editor

These are real examples from Common Voice 17, with errors in bold:

| Reference | Parakeet | Whisper | Pipeline |
| --- | --- | --- | --- |
| Po maturitě nemohl ze sociálních důvodů pokračovat ve studiích. | … ze sociálních **důchodů** … | … ze sociálních důvodů … | … ze sociálních důvodů … ✅ |
| Sonda dlouhodobě předávala na Zem požadované údaje. | Sonda **dlhodobě** předávala na zem … | **Sonta dlhodobě** předávala na **sem** … | Sonda dlouhodobě předávala na zem … ✅ |
| Rtíky se pohnuly k úsměvu. | Rtíky se **pohnul** k úsměvu. | Rtíky se **pohnuli** k úsměvu. | **Rytíři** se **pohnuli** k úsměvu. ❌ |

In the first row Parakeet heard "for social *pensions*" instead of "for social *reasons*", and the LLM took Whisper's version. In the second row both models were wrong and the LLM recovered the right sentence. The last row shows the price: "little lips" became "knights".

Across the whole test split, compared with separate runs of both models, the pipeline produced an error-free transcript for **365 recordings that both models got wrong** and picked the only correct variant in 1,970 cases. In 647 cases it did worse than the better of the two variants.

## What made the difference

The pipeline uses the same open-weight models that the benchmark tests on their own. Three decisions turned them into a better system, and there is one place where the approach does not help.

### 1. Two models that fail in different places

Parakeet is the best standalone model on read speech, Whisper large-v3 on phone calls, and they often fail in different places. If someone always picked the better of the two transcripts for each Common Voice sentence, WER would drop from 6.27% (Parakeet alone) to 4.08%. That gap is what the language model works with, and it closes most of it: the pipeline reaches 4.43%.

### 2. Short segments are the enemy

Even on clean read speech, WER is 26 to 37% for one-word recordings but only 4 to 9% from seven words up. Part of this is arithmetic, because a single error can spoil the whole sentence. The models also have very little context to work with.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/cv17_wer_by_length_dark.svg">
  <img src="docs/figures/cv17_wer_by_length.svg" alt="Grouped bar chart of word error rate by sentence length on Common Voice 17. One-word recordings have 26 to 37% WER, recordings of seven or more words 4 to 9%. The pipeline is the lowest in every group">
</picture>

This is read speech, so it only hints at what happens on phone calls. There, speech detection cuts the recording into short pieces with a median of 3.3 s, and the effect was measured directly. Changing only the segmentation improved the pipeline step by step:

| Segmentation of phone calls | WER | RTFx |
| --- | ---: | ---: |
| Each model segments on its own, variants paired by word timestamps | 29.56% | 2.39 |
| Shared VAD regions for both models, not merged | 27.74% | 2.60 |
| Shared regions merged into chunks of up to 29 s | **25.93%** | **3.99** |

Very short regions made Parakeet detect the wrong language in about 14% of cases and made Whisper hallucinate subtitle credits in 53 segments. Merging reduced this to 3.2% and 4 segments. The current version also attaches chunks shorter than 5 s to a neighbor, because 34 of the 43 remaining wrong-language outputs came from them. WER stays practically the same (25.92%).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/segment_merging_dark.svg">
  <img src="docs/figures/segment_merging.svg" alt="Speech regions found by VAD are merged into chunks of up to 29 seconds and chunks shorter than 5 seconds are attached to a neighbor">
</picture>

### 3. A conservative prompt beats a clever one

Asking the LLM to select or merge the variants and also fix ASR and grammar errors gave 18.36% WER on the 500 tuning samples. Telling it to choose between the existing variants and touch as little as possible gave 7.44% (the full prompt is in [`llm_refiner.py`](my_asr/llm_refiner.py)). An English translation of the audio, added as a hint about the meaning, made things worse.

### Where the LLM does not help

On read speech the LLM step removes 29% of the errors. On phone calls the improvement comes from segmentation: the final result is 0.6 points *worse* than Whisper's variant alone. When in doubt, the prompt prefers Parakeet, which drops the filler words that the verbatim references keep. For search or summarization that hardly matters, for WER it does.

## Results

All systems receive the same recordings and references, and the same text normalization (Whisper's `BasicTextNormalizer`) is applied before scoring. Lower is better.

**WER and CER are corpus-level**: the errors of all recordings are added up and divided by the total number of reference words or characters. Averaging the WER of individual recordings gives higher numbers, because a one-word sentence then counts as much as a long one. On Common Voice 17 it would be 5.0% instead of 4.43% for the pipeline and 7.0% instead of 6.27% for Parakeet, so check the method before comparing with other results.

The charts and tables show the current state of the benchmark. Three systems marked with an asterisk (\*) were tested in November 2026, after the thesis benchmark was closed: NVIDIA Nemotron-3.5-Transcribe, Qwen3-ASR-CS and ElevenLabs Scribe v3. The thesis itself does not include them, its results are preserved in the [`thesis-submission`](https://github.com/cizekmilan/czech-asr-llm-pipeline/tree/thesis-submission) tag.

### Common Voice 17: read speech

[Common Voice 17](https://huggingface.co/datasets/fixie-ai/common_voice_17_0) is a public dataset of short sentences read aloud by volunteers. The Czech test split has 9,067 recordings (11.6 hours) from 532 speakers. Because the data is public, this is the part of the benchmark that anyone can repeat.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/cv17_wer_dark.svg">
  <img src="docs/figures/cv17_wer.svg" alt="Bar chart of word error rate on Common Voice 17. The my_asr pipeline has 4.43%, followed by Parakeet TDT 0.6B v3 with 6.27%, Nemotron-3.5-Transcribe with 6.65% and Canary 1B v2 with 7.72%">
</picture>

| | WER | CER | SemDist |
| --- | ---: | ---: | ---: |
| **`my_asr` pipeline** | **4.43%** | **1.23%** | **0.016** |
| Parakeet TDT 0.6B v3 (best standalone model) | 6.27% | 1.66% | 0.023 |
| Whisper large-v3 (Faster Whisper) | 9.39% | 2.54% | 0.034 |
| *Oracle: always picking the better of the two variants* | *4.08%* | *0.95%* | |

- **Close to the ceiling.** A perfect selector would reach 4.08%, so the LLM captures most of what there is to gain from these two models.
- **Statistically solid.** The gain over Parakeet is 1.8 percentage points (paired bootstrap, 95% CI 1.64 to 2.06).
- **Not just prompt tuning.** The prompt was tuned on the first 500 test samples. On the remaining 8,567 the pipeline reaches 4.37% against 6.20% for Parakeet, which is 30% fewer errors.
- **Consistent.** The pipeline has the lowest WER in every sentence-length group, from single words to 11 and more ([chart](#2-short-segments-are-the-enemy)).

### Real phone calls: spontaneous speech

The second dataset consists of 183 real customer-support calls (8.6 hours) recorded at 8 kHz, with overlapping speech, slang and unfinished sentences. The references are verbatim, including filler words, which most ASR systems drop on purpose. Absolute WER is therefore much higher here for everyone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/calls_wer_dark.svg">
  <img src="docs/figures/calls_wer.svg" alt="Bar chart of word error rate on phone calls. ElevenLabs Scribe v3 has 22.05%, Google Chirp 3 22.52%, the my_asr pipeline 25.93%, ElevenLabs Scribe v2 26.65%, OpenAI GPT Transcribe 29.74% and the best standalone local model, Whisper large-v3 in Faster Whisper, 32.16%">
</picture>

- **Competitive with commercial services, without sending audio anywhere.** The pipeline is significantly better than OpenAI GPT Transcribe (−3.8 points). The differences from ElevenLabs Scribe v2 (−0.7) and Google Chirp 3 (+3.4) are not statistically significant on this dataset. The newer Scribe v3 is significantly better, by 3.9 points (95% CI 2.8 to 4.9).
- **Best self-hosted result, 19% fewer errors than the best standalone self-hosted model.** Here the gain comes mainly from segmentation, not from the LLM, see [What made the difference](#what-made-the-difference).

### Accuracy vs. speed

Accuracy is only half of the picture when thousands of calls are waiting. The chart shows WER against RTFx, which says how many times faster than real time a system runs. The best place to be is the bottom right corner.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/calls_wer_speed_dark.svg">
  <img src="docs/figures/calls_wer_speed.svg" alt="Scatter plot of word error rate against processing speed on phone calls. The pipeline is close to the cloud services at about four times real time, standalone local models are faster but less accurate">
</picture>

The comparison is only indicative. Standalone models ran on an RTX PRO 6000, while the pipeline ran on a consumer RTX 5060 Ti and its time includes two ASR models, the LLM and the API overhead. Cloud times include the network.

### Full results

The tables below list every tested system, sorted by WER. RTFx is speed relative to real time, SemDist is the semantic distance between the transcript and the reference. MER and WIL are error rates related to WER (lower is better), WIP is the share of preserved word information (higher is better). The tables scroll sideways. CPU, RAM and VRAM are peak values of the benchmark process, so they are not available for cloud services.

† For `my_asr` they cover only the API client, not the server. One worker needs at most 10.7 GiB of VRAM on the server.

<details>
<summary><b>Common Voice 17: all 28 systems</b></summary>

| Engine | Model | WER | CER | MER | WIL | WIP | SemDist | RTFx | Inference [s] | Peak CPU [%] | Peak RAM [GiB] | Peak VRAM [GiB] |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **my_asr (REST API)** | **Parakeet + Whisper + gpt-oss-120b** | **0.044** | **0.012** | **0.044** | **0.079** | **0.921** | **0.016** | **2.1** | 19,903 | 49.5† | 1.5† | – |
| parakeet_tdt | nvidia/parakeet-tdt-0.6b-v3 | 0.063 | 0.017 | 0.062 | 0.112 | 0.888 | 0.023 | 59.0 | 707 | 345.3 | 3.4 | 5.4 |
| nemotron_transcribe | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B \* | 0.066 | 0.022 | 0.066 | 0.116 | 0.884 | 0.030 | 4.8 | 8,644 | 240.2 | 3.1 | 62.6 |
| canary | nvidia/canary-1b-v2 | 0.077 | 0.021 | 0.077 | 0.136 | 0.864 | 0.029 | 18.1 | 2,305 | 282.9 | 5.0 | 10.3 |
| whisper_cpp | whisper.cpp-large-v3 | 0.091 | 0.025 | 0.090 | 0.159 | 0.841 | 0.033 | 2.7 | 15,666 | 70.3 | 1.9 | 4.5 |
| faster_whisper | large-v3-ct2 | 0.094 | 0.025 | 0.093 | 0.164 | 0.836 | 0.034 | 17.6 | 2,371 | 1816.8 | 2.3 | 4.2 |
| voxtral_local | mistralai/Voxtral-Small-24B-2507 | 0.097 | 0.036 | 0.097 | 0.172 | 0.828 | 0.034 | 4.0 | 10,557 | 243.1 | 2.9 | 46.7 |
| openai_whisper | large-v3 | 0.099 | 0.028 | 0.098 | 0.173 | 0.827 | 0.036 | 4.6 | 9,050 | 242.9 | 4.4 | 10.0 |
| faster_whisper | large-v3-turbo-ct2 | 0.106 | 0.029 | 0.105 | 0.186 | 0.814 | 0.040 | 39.5 | 1,056 | 2506.7 | 2.0 | 2.6 |
| whisper_cpp | whisper.cpp-large-v3-turbo | 0.106 | 0.028 | 0.105 | 0.185 | 0.815 | 0.041 | 3.7 | 11,308 | 53.9 | 1.9 | 2.4 |
| qwen3_asr_transformers | inferRouter/qwen3-asr-cs-1.7b \* | 0.107 | 0.038 | 0.106 | 0.183 | 0.817 | 0.048 | 6.0 | 6,942 | 231.1 | 2.9 | 4.7 |
| openai_whisper | large-v3-turbo | 0.112 | 0.031 | 0.111 | 0.195 | 0.805 | 0.042 | 23.4 | 1,784 | 408.8 | 3.1 | 5.6 |
| voxtral_local | mistralai/Voxtral-Mini-3B-2507 | 0.150 | 0.055 | 0.149 | 0.259 | 0.741 | 0.048 | 7.2 | 5,816 | 245.5 | 2.9 | 9.9 |
| faster_whisper | medium-ct2 | 0.189 | 0.051 | 0.186 | 0.316 | 0.684 | 0.069 | 21.7 | 1,925 | 1780.3 | 3.2 | 2.6 |
| whisper_cpp | whisper.cpp-medium | 0.191 | 0.051 | 0.188 | 0.320 | 0.680 | 0.070 | 3.6 | 11,448 | 64.5 | 1.9 | 2.7 |
| openai_whisper | medium | 0.193 | 0.052 | 0.190 | 0.324 | 0.676 | 0.070 | 6.1 | 6,855 | 291.5 | 3.3 | 5.1 |
| qwen3_asr | Qwen/Qwen3-ASR-1.7B | 0.217 | 0.068 | 0.214 | 0.358 | 0.642 | 0.084 | 6.8 | 6,097 | 291.1 | 3.0 | 5.1 |
| faster_whisper | small-ct2 | 0.351 | 0.096 | 0.337 | 0.529 | 0.471 | 0.129 | 34.4 | 1,212 | 2364.3 | 2.0 | 1.2 |
| openai_whisper | small | 0.351 | 0.096 | 0.339 | 0.533 | 0.467 | 0.130 | 11.3 | 3,706 | 419.4 | 2.6 | 2.2 |
| whisper_cpp | whisper.cpp-small | 0.353 | 0.095 | 0.341 | 0.536 | 0.464 | 0.131 | 5.0 | 8,330 | 54.2 | 1.9 | 1.4 |
| qwen3_asr | Qwen/Qwen3-ASR-0.6B | 0.438 | 0.149 | 0.426 | 0.644 | 0.356 | 0.184 | 7.1 | 5,910 | 307.9 | 3.0 | 2.4 |
| openai_whisper | base | 0.638 | 0.194 | 0.601 | 0.821 | 0.179 | 0.264 | 19.1 | 2,185 | 465.4 | 2.6 | 1.1 |
| whisper_cpp | whisper.cpp-base | 0.643 | 0.196 | 0.606 | 0.825 | 0.175 | 0.266 | 5.5 | 7,651 | 56.0 | 2.0 | 0.9 |
| faster_whisper | base-ct2 | 0.647 | 0.201 | 0.604 | 0.822 | 0.178 | 0.265 | 46.0 | 908 | 2622.3 | 1.9 | 0.8 |
| openai_whisper | tiny | 0.793 | 0.263 | 0.724 | 0.911 | 0.089 | 0.344 | 25.0 | 1,671 | 494.0 | 2.6 | 0.9 |
| whisper_cpp | whisper.cpp-tiny | 0.809 | 0.272 | 0.736 | 0.919 | 0.081 | 0.351 | 6.0 | 6,921 | 49.8 | 1.9 | 0.8 |
| faster_whisper | tiny-ct2 | 0.843 | 0.290 | 0.736 | 0.916 | 0.084 | 0.345 | 52.2 | 800 | 2647.7 | 1.9 | 0.7 |
| parakeet_rnnt | nvidia/parakeet-rnnt-1.1b | 1.023 | 0.505 | 0.969 | 0.999 | 0.001 | 0.569 | 39.9 | 1,045 | 292.8 | 4.7 | 8.7 |

</details>

<details>
<summary><b>Phone calls: all 35 systems</b></summary>

| Engine | Model | WER | CER | MER | WIL | WIP | SemDist | RTFx | Inference [s] | Peak CPU [%] | Peak RAM [GiB] | Peak VRAM [GiB] |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| cloud_elevenlabs | scribe_v3 \* | 0.221 | 0.139 | 0.215 | 0.332 | 0.668 | 0.081 | 4.6 | 6,818 | – | – | – |
| cloud_google | chirp_3 | 0.225 | 0.140 | 0.218 | 0.304 | 0.696 | 0.068 | 5.1 | 6,137 | – | – | – |
| **my_asr (REST API)** | **Parakeet + Whisper + gpt-oss-120b** | **0.259** | **0.160** | **0.256** | **0.360** | **0.640** | **0.089** | **4.0** | 7,794 | 30.5† | 0.9† | – |
| cloud_elevenlabs | scribe_v2 | 0.266 | 0.156 | 0.254 | 0.391 | 0.609 | 0.097 | 4.2 | 7,376 | – | – | – |
| cloud_openai | gpt-transcribe | 0.297 | 0.196 | 0.294 | 0.410 | 0.590 | 0.102 | 4.9 | 6,410 | – | – | – |
| cloud_uwebasr | uwebasr_lindat_malach_cs | 0.317 | 0.196 | 0.310 | 0.442 | 0.558 | 0.112 | 1.4 | 22,923 | – | – | – |
| faster_whisper | large-v3-ct2 | 0.322 | 0.226 | 0.318 | 0.414 | 0.586 | 0.110 | 26.9 | 1,155 | 790.5 | 1.9 | 4.5 |
| faster_whisper | large-v3-turbo-ct2 | 0.343 | 0.182 | 0.325 | 0.473 | 0.527 | 0.108 | 77.3 | 403 | 490.0 | 1.6 | 2.7 |
| canary | nvidia/canary-1b-v2 | 0.367 | 0.242 | 0.353 | 0.476 | 0.524 | 0.111 | 219.1 | 142 | 304.3 | 5.0 | 12.9 |
| faster_whisper | medium-ct2 | 0.369 | 0.223 | 0.356 | 0.502 | 0.498 | 0.118 | 36.4 | 854 | 321.4 | 2.5 | 2.6 |
| parakeet_tdt | nvidia/parakeet-tdt-0.6b-v3 | 0.409 | 0.262 | 0.405 | 0.543 | 0.457 | 0.145 | 666.8 | 47 | 453.0 | 4.6 | 16.9 |
| openai_whisper | large-v3-turbo | 0.417 | 0.277 | 0.402 | 0.540 | 0.460 | 0.121 | 52.7 | 590 | 371.2 | 2.8 | 5.6 |
| whisper_cpp | whisper.cpp-large-v3 | 0.419 | 0.336 | 0.415 | 0.497 | 0.503 | 0.134 | 21.7 | 1,432 | 64.8 | 1.6 | 4.5 |
| whisper_cpp | whisper.cpp-large-v3-turbo | 0.443 | 0.287 | 0.419 | 0.564 | 0.436 | 0.122 | 52.3 | 595 | 61.6 | 1.6 | 2.4 |
| cloud_openai | gpt-4o-transcribe | 0.512 | 0.402 | 0.509 | 0.623 | 0.377 | 0.137 | 5.4 | 5,773 | – | – | – |
| faster_whisper | small-ct2 | 0.514 | 0.296 | 0.489 | 0.676 | 0.324 | 0.164 | 63.1 | 493 | 405.4 | 1.6 | 1.3 |
| openai_whisper | large-v3 | 0.533 | 0.465 | 0.530 | 0.592 | 0.408 | 0.159 | 20.2 | 1,536 | 400.9 | 4.1 | 10.0 |
| whisper_cpp | whisper.cpp-medium | 0.564 | 0.461 | 0.557 | 0.662 | 0.338 | 0.178 | 30.3 | 1,027 | 50.9 | 1.6 | 2.7 |
| openai_whisper | medium | 0.600 | 0.513 | 0.595 | 0.681 | 0.319 | 0.182 | 28.9 | 1,078 | 397.4 | 3.0 | 5.1 |
| cloud_mistral | voxtral-mini-2602 | 0.658 | 0.455 | 0.640 | 0.844 | 0.156 | 0.181 | 9.2 | 3,383 | – | – | – |
| whisper_cpp | whisper.cpp-small | 0.663 | 0.517 | 0.649 | 0.777 | 0.223 | 0.219 | 52.6 | 591 | 50.8 | 1.5 | 1.4 |
| openai_whisper | small | 0.687 | 0.553 | 0.676 | 0.796 | 0.204 | 0.222 | 49.2 | 632 | 545.3 | 2.4 | 2.2 |
| nemotron_transcribe | nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B \* | 0.759 | 0.529 | 0.554 | 0.707 | 0.293 | 0.123 | 3.2 | 9,722 | 734.3 | 3.0 | 69.4 |
| faster_whisper | base-ct2 | 0.778 | 0.459 | 0.726 | 0.906 | 0.094 | 0.289 | 86.6 | 359 | 564.3 | 1.8 | 0.8 |
| openai_whisper | base | 0.804 | 0.585 | 0.789 | 0.923 | 0.077 | 0.315 | 65.2 | 477 | 367.2 | 2.2 | 1.1 |
| whisper_cpp | whisper.cpp-base | 0.831 | 0.604 | 0.809 | 0.937 | 0.063 | 0.317 | 63.9 | 487 | 49.7 | 1.5 | 1.0 |
| qwen3_asr_transformers | inferRouter/qwen3-asr-cs-1.7b \* | 0.871 | 0.738 | 0.683 | 0.818 | 0.182 | 0.215 | 3.8 | 8,260 | 571.4 | 2.6 | 23.0 |
| qwen3_asr | Qwen/Qwen3-ASR-1.7B | 0.877 | 0.645 | 0.757 | 0.904 | 0.096 | 0.253 | 3.3 | 9,456 | 563.8 | 3.0 | 25.8 |
| openai_whisper | tiny | 0.885 | 0.626 | 0.860 | 0.970 | 0.030 | 0.379 | 72.9 | 427 | 364.9 | 2.2 | 0.9 |
| whisper_cpp | whisper.cpp-tiny | 0.901 | 0.654 | 0.879 | 0.975 | 0.025 | 0.389 | 73.7 | 422 | 50.3 | 1.6 | 0.9 |
| faster_whisper | tiny-ct2 | 0.922 | 0.566 | 0.835 | 0.965 | 0.035 | 0.363 | 103.7 | 300 | 608.3 | 1.6 | 0.7 |
| parakeet_rnnt | nvidia/parakeet-rnnt-1.1b | 0.998 | 0.982 | 0.998 | 1.000 | 0.000 | 0.527 | 131.5 | 237 | 391.7 | 4.7 | 17.8 |
| qwen3_asr | Qwen/Qwen3-ASR-0.6B | 1.076 | 0.875 | 0.885 | 0.972 | 0.028 | 0.381 | 2.9 | 10,612 | 551.3 | 2.9 | 25.0 |
| voxtral_local | mistralai/Voxtral-Small-24B-2507 | 2.107 | 1.817 | 0.897 | 0.974 | 0.026 | 0.187 | 1.4 | 21,711 | 476.1 | 3.2 | 79.3 |
| voxtral_local | mistralai/Voxtral-Mini-3B-2507 | 2.479 | 2.190 | 0.911 | 0.978 | 0.022 | 0.214 | 1.9 | 16,360 | 450.9 | 3.2 | 69.4 |

WER can exceed 100% when a model inserts more words than the reference contains, typically by repeating text in long recordings. The table also includes gpt-4o-transcribe, which the chart leaves out.

</details>

\* Tested after the thesis. The local models among them received whole phone calls without segmentation, like the other standalone local models, and their WER there is high.

All 23 columns of the original report are in [summary.md](benchmarks/asr_eval/output/summary.md), [summary.tsv](benchmarks/asr_eval/output/summary.tsv) and the [Excel workbook](docs/vysledky_benchmarku.xlsx). The workbook includes two detailed benchmark sheets and a summary sheet.

## `my_asr`: the transcription service

The `my_asr` project turns the pipeline into a service that other applications can call. Transcribing a long call takes minutes, so the API does not keep the client waiting: it accepts the recording, returns a job ID and leaves the work to separate GPU workers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/asr_pipeline_architecture_dark.svg">
  <img src="docs/figures/asr_pipeline_architecture.svg" alt="Service architecture: client, REST API, job queue with two priorities, worker processes, job store and external LLM server">
</picture>

- **Asynchronous REST API** (FastAPI) with OpenAPI docs at `/docs`, bearer-token authentication, `/health` and `/stats`.
- **Two-priority queue** (Redis). It holds only job IDs and is rebuilt from the job store (SQLite) after an outage.
- **Workers** load the models once and process jobs independently. Start more of them, on more GPUs, to raise throughput.
- **Checked LLM output.** Every target segment has to come back exactly once. Incomplete or invalid answers are retried and a failed job is reported as failed, never silently replaced.
- **Privacy by default.** Old jobs and their recordings are deleted automatically (after 30 days by default) and pyannote telemetry is off.
- **Optional result cache** keyed by the SHA-256 of the audio, plus unit tests and [scripts for installing it as a systemd service](#installing-as-a-system-service).

### Long recordings

Long transcripts go to the LLM in windows of 180 seconds with 60 seconds of context on each side. The model sees the context but must not change or return it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/sliding_window_context_dark.svg">
  <img src="docs/figures/sliding_window_context.svg" alt="Sliding windows over the transcript, each with a target part of 180 seconds and 60 seconds of context on both sides">
</picture>

### Using the API

Transcription is asynchronous. The client uploads a recording, gets a job ID right away and then asks for the status until the transcript is ready. A job that is still waiting in the queue can be canceled.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/api_sequence_dark.svg">
  <img src="docs/figures/api_sequence.svg" alt="Sequence diagram: the client posts audio to the REST API and receives a job ID, the worker processes the job asynchronously, the client polls the job until it is completed, failed or canceled, and can optionally cancel a queued job">
</picture>

```bash
# submit a recording
curl -X POST http://localhost:4001/jobs \
  -H "Authorization: Bearer $APP_API_KEY" \
  -F "file=@call.wav" \
  -F "diarization=true" \
  -F "num_speakers=2"

# poll with the returned job_id until the status is "completed"
curl http://localhost:4001/jobs/<job_id> -H "Authorization: Bearer $APP_API_KEY"
```

The finished job contains the plain transcript and structured speaker turns (illustrative, shortened):

```json
{
  "status": "completed",
  "transcription_text": "[SPEAKER_00] Dobrý den, jak vám mohu pomoci?\n[SPEAKER_01] Dobrý den, nejde mi internet.",
  "speaker_turns": [
    {"speaker": "SPEAKER_00", "start": 0.4, "end": 2.1, "text": "Dobrý den, jak vám mohu pomoci?"},
    {"speaker": "SPEAKER_01", "start": 2.6, "end": 4.3, "text": "Dobrý den, nejde mi internet."}
  ],
  "processing_seconds": 3.2
}
```

| Endpoint | Purpose |
| --- | --- |
| `POST /jobs` | upload a recording; optional `priority`, `diarization` and `num_speakers` |
| `GET /jobs/{job_id}` | status, estimated time and the finished transcript |
| `POST /jobs/{job_id}/cancel` | cancel a queued job |
| `GET /jobs` | list jobs, optionally filtered by status and priority |
| `GET /stats` | queue lengths, job counts, processing speed, failure rate, cache hits |
| `GET /health` | state of Redis and the workers, for monitoring |
| `GET /version` | version of the running service |

**Full specification:** [`openapi.json`](my_asr/docs/openapi.json) describes every parameter, response and error code and can be imported into Postman or a client generator. A running service offers the same as interactive documentation at `/docs` (Swagger UI) and `/redoc`. The generated HTML page [`my_asr/docs/index.html`](my_asr/docs/index.html) works without the service, download it and open it in a browser. Endpoint descriptions are in Czech.

### Running it

You need Linux with an NVIDIA GPU (16 GB VRAM is enough), Python 3.12, FFmpeg, Redis, a Hugging Face token with access to the gated pyannote model, and any OpenAI-compatible LLM endpoint such as vLLM.

The 16 GB cover the ASR part only. The model used here, gpt-oss-120b, needs a much larger GPU server of its own. Any other model behind an OpenAI-compatible API will work technically, but only gpt-oss-120b has been evaluated. Keep in mind that with a hosted LLM the transcripts leave your network.

```bash
git clone https://github.com/cizekmilan/czech-asr-llm-pipeline.git
cd czech-asr-llm-pipeline/my_asr

# 1. fill in .env: APP_API_KEY, HF_TOKEN, MODELS_DIR, UPLOAD_DIR,
#    LLM_API_BASE_URL, LLM_API_KEY, LLM_MODEL
# 2. install system packages and models (Debian/Ubuntu, needs root)
./_install.sh
# 3. start the API and a worker in two terminals
./_run_manual_api.sh
./_test_worker.sh

# the worker uses GPU 0 by default; for another card:
CUDA_VISIBLE_DEVICES=1 ./_test_worker.sh
```

This is the quickest way to try the service. For permanent use, install it as a system service as described below. Configuration and segmentation parameters are covered in the [service guide](my_asr/README.md).

### Installing as a system service

The [`my_asr/deploy/`](my_asr/deploy) folder contains everything needed to install the service on a Linux server with systemd, and to remove it again. The API and the workers then run under their own user, start after a reboot and restart after a crash.

```bash
cd my_asr/deploy
# 1. fill in .env-prod, it becomes /opt/whisper/.env
# 2. set the number of workers in _deploy.sh (WORKER_COUNT, 1 by default)
sudo ./_deploy.sh
```

| Script | What it does |
| --- | --- |
| `_deploy.sh` | creates the `whisper` user, copies the code, configuration and models to `/opt/whisper`, builds the Python environment, sets up log rotation, then installs and starts the services |
| `_restart.sh` | restarts the API and all workers, for example after a change in `/opt/whisper/.env` |
| `_undeploy.sh` | removes the services, logs, the user and the whole `/opt/whisper` folder, **including the recordings and transcripts stored there**, without asking for confirmation |

Run `_deploy.sh` again to update an existing installation. It keeps the stored jobs, but replaces the configuration, clears the logs and sets the number of workers back to `WORKER_COUNT`.

The first start downloads the Parakeet and pyannote models, so check the worker log before sending the first recording:

```bash
systemctl status whisper-api 'whisper-worker@*'
tail -f /var/log/whisper/worker-1.log
```

All workers use GPU 0 by default. To move the second one to another card, run `sudo systemctl edit whisper-worker@2`, add `Environment=CUDA_VISIBLE_DEVICES=1` under `[Service]` and restart it.

**Before you start:**

- Install Python 3.12 with the `venv` module, Redis, FFmpeg, `rsync` and `logrotate`.
- Put the Whisper model in `my_asr/models`, which must be a real folder or a symbolic link, see [Models](#models). The script copies everything in it, so check the size if you share the folder with the benchmark.
- `.env-prod` is tracked by Git. Do not commit it with your keys.
- The scripts were developed on Ubuntu. They do not use a package manager, so they should also work on other distributions with systemd 240 or newer, but this has not been tested. The service files expect Redis to run as `redis.service`. Change the name there if your distribution uses another one or ships Valkey instead.

### Scripts and tests

The [`my_asr/scripts/`](my_asr/scripts) folder contains small shell tools for trying out and operating the service. They read the connection settings from `my_asr/.env`, so run them from the `scripts` folder:

| Script | What it does |
| --- | --- |
| `submit_and_wait.sh` | complete demo client: uploads a random recording from `demo_data/` and polls until the job is done |
| `get_jobs.sh` | lists all jobs, with commented examples of status and priority filters |
| `get_stats.sh` | prints the service statistics |
| `cancel_job.sh <job_id>` | cancels a queued job and shows its state |
| `redis_queues.sh` | shows the job IDs waiting in both queues |
| `sqlite3_show.sh` | prints the job table directly from the database |
| `clean_data.sh` | development reset: **deletes the job database and both queues without asking** |

The ten demo recordings come from Common Voice. To run the pipeline on one of them without the API, queue or LLM, use `_test_asr_pipeline.sh` in `my_asr/`. It prints the output of each ASR model.

The [`my_asr/tests/`](my_asr/tests) folder holds 32 unit tests for the parts where mistakes are easy to miss: merging of speech regions, pairing of variants, speaker assignment, storage of speaker turns, skipping the LLM and retrying incomplete answers. They need the Python dependencies, but no GPU, Redis or LLM server:

```bash
cd my_asr
python -m unittest discover -s tests
```

## `asr_eval`: the benchmark

The `asr_eval` framework answers a simple question: which system transcribes *your* recordings best, and at what cost? One YAML file describes one experiment. A *runner* hides the differences between a Python library, a local binary and a remote API, so every system is measured the same way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/benchmark_framework_dark.svg">
  <img src="docs/figures/benchmark_framework.svg" alt="Benchmark framework: YAML configuration, dataset loader, segmenter, ASR runners, text normalization and metrics, and a final report">
</picture>

- **Runners** for OpenAI Whisper, Faster Whisper, whisper.cpp, Hugging Face Whisper, Parakeet, Canary, Nemotron, Voxtral, Qwen3-ASR, Google, OpenAI, ElevenLabs, Mistral, UWebASR and `my_asr`.
- **Datasets** from Common Voice on Hugging Face or a local folder of WAV files with reference transcripts.
- **Metrics:** WER, CER, MER, WIL, WIP, semantic distance (SemDist), RTF/RTFx and peak CPU, RAM and VRAM.
- **Traceable runs.** Each run stores its configuration, transcripts, metrics and resource usage. Cloud responses are cached, so you do not pay twice.

```bash
cd benchmarks/asr_eval
./run.sh --run configs/cv17_parakeet_tdt_0_6b_v3.yaml
```

The `run.sh` script skips a configuration that already has results in `output/`. To repeat an archived run, remove its output folder first. Cloud services need an API key and some configurations a local model file, see [API keys and models](#api-keys-and-models). To test your own model, add a config, and a runner if the engine is new. Details are in the [benchmark guide](benchmarks/asr_eval/README.md).

The [pipeline analysis](benchmarks/pipeline_analysis/README.md) scripts reproduce the bootstrap tests, the oracle and the error categories from the archived runs without any new inference.

## API keys and models

The benchmark and the fine-tuning scripts need API keys and model files. Neither belongs in Git, so both live next to the repository, one level above its root:

```text
workspace/
├── api_keys.sh                  ← your keys, loaded by the scripts
├── service-account.json         ← only for Google Cloud
├── models/                      ← shared model files
└── czech-asr-llm-pipeline/      ← this repository
```

### API keys

The launch scripts (`benchmarks/asr_eval/run.sh`, `benchmarks/diarization_check/*.sh` and `whisper-fine/_run_*.sh`) load `api_keys.sh` automatically. Fill in only the services you want to use:

```bash
# cloud ASR services, only for benchmarking them in asr_eval
export OPENAI_API_KEY="..."
export ELEVENLABS_API_KEY="..."
export MISTRAL_API_KEY="..."
export GOOGLE_APPLICATION_CREDENTIALS="../../../service-account.json"

# Hugging Face, for downloading models and datasets; required by whisper-fine
export HF_TOKEN="hf_..."

# your my_asr service, the same value as APP_API_KEY in my_asr/.env
export STARNET_ASR_API_KEY="..."
```

The file is a shell script with your secrets, so make it readable only for you with `chmod 600 api_keys.sh`. The relative path to the Google key is resolved from `benchmarks/asr_eval/`, which is why it goes three levels up.

If you prefer environment variables, leave the file out. The scripts print a notice and use whatever is set in your shell. The `my_asr` service does not read this file, it has its own configuration in `my_asr/.env`.

### Models

For local runs, replace the small `models` path files in `my_asr`, `benchmarks/asr_eval` and `whisper-fine` with symbolic links to the shared `models/` folder one level above the repository, so each model is stored only once. Some benchmark configurations load a model by its Hugging Face name, others expect a local copy, for example `models/ct2/openai/whisper-large-v3`. Check `model_path` in the configuration before the first run. The paths to whisper.cpp depend on where you built it and always need to be adjusted.

## Additional experiments

Some questions came up along the way and got their own controlled experiments. The scripts and results are part of the repository.

### What does a phone line cost?

Phone calls carry only a narrow band of frequencies. To measure the effect separately from everything else, the same Common Voice recordings were degraded in three ways and transcribed again with Whisper large-v3:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/figures/phone_bandwidth_dark.svg">
  <img src="docs/figures/phone_bandwidth.svg" alt="Bar chart of Whisper large-v3 word error rate on Common Voice 17. Original 16 kHz audio 9.60%, downsampled to 8 kHz and back 11.26%, low-pass at 4 kHz 11.74%, telephone band 300 to 3400 Hz 13.61%">
</picture>

The telephone band alone adds 4 points, which is 42% more errors on otherwise clean speech. Upsampling an 8 kHz recording to 16 kHz satisfies the model input but does not bring the lost information back. If you control the recording, keep the full bandwidth. Script and data: [sampling rate experiment](benchmarks/sampling_rate_experiment), values from [this archived run](benchmarks/sampling_rate_experiment/normalizer_comparison/wer_experiment_archive/wer_experiment_260620_2312_BasicTextNormalizer/sampling_rate_wer_summary.md).

### Does cleaning the audio help?

Quiet agents and background noise are common in call recordings, so loudness normalization and noise reduction sound like an obvious improvement. They are not. Each variant ran three times through the whole pipeline, 18 runs in total:

| FFmpeg filters | Common Voice 17 (1,000 samples) | Phone calls (183) |
| --- | ---: | ---: |
| none, format conversion only | 5.67% ± 0.19 | **25.85% ± 0.11** |
| `loudnorm` | 5.45% ± 0.04 | 26.43% ± 0.10 |
| `afftdn` + `loudnorm` | 5.68% ± 0.06 | 26.58% ± 0.16 |

WER, mean ± standard deviation. On read speech no difference is statistically significant. On phone calls both variants are significantly worse, so the service only converts the format. Details: [preprocessing experiment](benchmarks/preprocessing_experiment/README.md).

### Is the same model the same in every engine?

On short clips it is, on long recordings it is not. These are identical Whisper weights in three inference engines:

| WER | Faster Whisper | whisper.cpp | OpenAI Whisper |
| --- | ---: | ---: | ---: |
| large-v3, Common Voice 17 | 9.39% | 9.07% | 9.90% |
| large-v3, phone calls | **32.16%** | 41.91% | 53.26% |
| medium, Common Voice 17 | 18.91% | 19.09% | 19.29% |
| medium, phone calls | **36.88%** | 56.41% | 60.01% |

Most of the difference is skipped speech. The likely reason is how the 30-second window moves: in the benchmark, whisper.cpp and OpenAI Whisper decoded without timestamps, so the window always jumps by the full 30 seconds, even if the model stopped transcribing early. Faster Whisper continues from the last recognized segment.

### Smaller findings

A few more results that shaped the pipeline or the benchmark:

- **Beam size 9 instead of 5** makes no measurable difference in the pipeline, neither in WER (26.03% and 26.08%) nor in speed ([results](benchmarks/beam_size_experiment/results.md)).
- **Skipping the LLM when both variants agree** applied to 44% of the 500 tuning samples. It raised the mean speed from 2.1× to 3.1× real time and left WER almost unchanged (7.44% and 7.52%).
- **Smaller LLM batches do not guarantee complete answers.** On two difficult inputs the model left out a segment in 4 of 10 attempts with 20 segments per call, in none with 15 and again in 4 of 10 with 10. That is why the service checks every answer and asks again ([report](experiments/llm_target_count/llm-target-count-20261024.md)).
- **Extended text normalization does not change the ranking.** Writing numbers as words and ignoring fillers would lower the pipeline's WER on phone calls from 25.92% to 24.29%, but the other systems improve as well ([simulation](benchmarks/pipeline_analysis/results_normalization.md)).
- **Library versions matter.** The same Whisper model wrote "čtyři" with one major version of Transformers and "4" with another, which is enough to shift WER. Pin your dependencies when you compare models ([notes](benchmarks/sampling_rate_experiment/notes/wer_difference_transformers_4vs5.txt)).

## Fine-tuning Whisper for Czech

The [`whisper-fine/`](whisper-fine) folder contains LoRA and full fine-tuning workflows, training logs and evaluations. Comparable before/after results on complete splits:

| Model and method | Training data | Evaluated on | Before | After |
| --- | --- | --- | ---: | ---: |
| large-v3, LoRA | ParCzech4Speech, 20,000 samples | ParCzech4Speech validation | 8.75% | **4.60%** |
| small, full fine-tuning | ParCzech4Speech, 50,000 samples | Common Voice 17 test | 39.70% | **27.44%** |
| large-v3, LoRA | Common Voice 17, 20,144 samples | Common Voice 17 test | 9.61% | 9.63% |

- LoRA nearly halved the errors on parliamentary speech. This is a validation result from the training domain, not an independent test.
- Adaptation is not automatic. The Common Voice run brought nothing on the test split, while a repeated run reached 8.17%.
- Training Whisper small **from scratch** on about 2,000 hours of Czech stopped at 56.54% WER, behind the original pre-trained model (51.99%).

The fine-tuned models are not used in the pipeline, because their effect on real phone calls has not been verified.

## Discussion and next steps

The project is a working research prototype and its development continues after the thesis. This section explains one design decision that people often ask about and outlines where the work is heading.

### Why an LLM and not confidence scores?

Choosing between two transcripts by the models' own confidence (log-probabilities) would be the natural solution: cheaper, faster and without a large language model. It was also the original plan. It did not work out, for several reasons:

- **The scores are not comparable.** Parakeet and Whisper differ in architecture, decoding and tokenizer, so their probabilities refer to differently sized pieces of words. The same number means a different level of certainty in each model.
- **Whisper's score depends on its own previous text.** The probability of a token is conditioned on everything generated before it, not only on the audio.
- **The scores are not calibrated.** A model can be very confident and wrong, typically when it hallucinates. Calibration would need separate reference data for each model and domain.

The LLM avoids the problem because it compares what the variants *say*, not how sure the models are. The price is a large model that never hears the audio. It can only judge which text is more plausible, which is why it sometimes prefers a common word over the correct rare one.

### A learned selector

A promising follow-up is to train a small model for this decision. It could take both transcripts, their word-level confidence and possibly the audio itself, and predict which variant is right. Training labels are easy to get: transcribe the training part of any dataset that has references with both models and see which variant has fewer errors. Such a selector could replace the LLM, or handle the clear cases and leave only the uncertain ones to it. Calibrated confidence would also help to mark passages for manual review. This is an idea, not a tested result.

### Planned and possible improvements

- **A better Whisper.** The next experiment replaces Whisper large-v3 with a more accurate fine-tuned Czech variant. It will be evaluated on the same data and reported separately from the thesis results.
- **A third model.** Always picking the best of Parakeet, Whisper and Canary 1B v2 would lower WER on Common Voice 17 to about 3.1%, compared with 4.08% for two models. The cost is more VRAM and time.
- **A prompt for spontaneous speech,** tuned on validation data, so that the LLM keeps the filler words and colloquial forms that Whisper gets right on phone calls.
- **Two-channel recordings.** With each side of the call in its own channel, speakers would be known without diarization and overlapping speech would be easier to transcribe.

Ideas, questions and results from your own data are welcome in [Issues](https://github.com/cizekmilan/czech-asr-llm-pipeline/issues).

## Adapting to another language

The pipeline was built and evaluated for Czech, but only a few places depend on the language. Trying it with another one, for example Slovak or English, should take little more than a configuration change:

- **Transcription language.** The service uses the default `language="cs"` of `run_asr_pipeline()` in [`asr_pipeline.py`](my_asr/asr_pipeline.py). The value is passed to Whisper and to the LLM.
- **LLM prompt.** The prompts in [`llm_refiner.py`](my_asr/llm_refiner.py) are written in English and are not specific to Czech. The LLM takes the output language from the `language` field of its input, so the prompt does not need to change.
- **Models.** Parakeet TDT 0.6B v3 covers 25 European languages and detects the language on its own, Whisper large-v3 covers about 100. VAD, diarization and preprocessing do not depend on the language. For a language that Parakeet does not support, replace it with another model and update the prompt rules that mention Parakeet.
- **Evaluation.** To measure the result, change `data_dir: cs` in a Common Voice configuration such as [`cv17_starnet_asr_api.yaml`](benchmarks/asr_eval/configs/cv17_starnet_asr_api.yaml) to another language code, and `language: cs` in the configurations of standalone Whisper runs.

The segmentation parameters and the prompt rules, such as the default preference for Parakeet, come from Czech results. Check them with the benchmark before relying on them in another language.

## Limitations

Keep these points in mind when you compare the numbers with other work or plan to use the pipeline on your own data:

- The phone calls come from a single company, so the numbers may not transfer to other domains. Segmentation was developed on the same calls.
- ElevenLabs may be slightly favored on the calls: the references are manually corrected ElevenLabs transcripts.
- Both NVIDIA models list an older Common Voice release among their training data, which may help them on Common Voice 17.
- Not every development decision was made on separate data. The prompt was tuned on the first 500 samples of the Common Voice test split, and the English hint was dropped after a comparison on the whole split. The result on the remaining 8,567 samples is reported above for this reason.
- The service checks that the LLM returns every segment, but not that the text is complete. On the phone calls the LLM noticeably shortened about 0.5% of segments (0.1% of words).
- LLM output is not fully deterministic. Repeated runs over all calls differ by about 0.1 points of WER, individual calls can differ more.
- Diarization was checked for consistency, but its accuracy was not measured because no reference speaker labels exist.

## Data and privacy

The phone calls contain personal data, so neither the audio nor the transcripts are published. Archived runs keep their scores, while transcript text is redacted and call identifiers are replaced. The Common Voice 17 part of the benchmark is fully public and can be repeated. The [transcription rules](docs/pravidla_prepisu.pdf) used for the references are available in Czech.

## Repository layout

The service and the benchmark are independent, each with its own environment and guide. The other folders contain the experiments behind the thesis.

| Path | Content |
| --- | --- |
| [`my_asr/`](my_asr) | REST API, queue, workers, VAD, ASR models, LLM refinement, diarization, tests, deployment |
| [`benchmarks/asr_eval/`](benchmarks/asr_eval) | benchmark framework, configurations and archived results |
| [`benchmarks/`](benchmarks) | focused experiments: pipeline analysis, preprocessing, beam size, sampling rate, diarization check |
| [`whisper-fine/`](whisper-fine) | fine-tuning workflows, logs and evaluations |
| [`experiments/`](experiments), [`prototypes/`](prototypes) | supporting experiments and early prototypes |
| [`docs/`](docs) | results workbook, transcription rules and figures; `docs/figures/generate_charts.py` rebuilds the charts |

Code comments, script output and the generated result reports are in Czech. Model weights and API credentials are not included, see [API keys and models](#api-keys-and-models).

## Citation

If this project helps your research, please cite the thesis:

```bibtex
@mastersthesis{cizek2026czechasr,
  author = {Čížek, Milan},
  title  = {Experimental Evaluation of Automatic Speech Transcription Using {ASR} and {LLM} Models in a Corporate Environment},
  school = {University of Ostrava, Faculty of Science},
  year   = {2026},
  note   = {In Czech},
  url    = {https://github.com/cizekmilan/czech-asr-llm-pipeline}
}
```

## License

The code is released under the [MIT License](LICENSE). Models and datasets are subject to their own licenses.
