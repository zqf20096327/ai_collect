\# VietTrans



\### Deep Learning-based Machine Translation for Black Tai – Vietnamese



VietTrans is a machine translation project aiming to translate Black Tai (Tai Dam) into Vietnamese using Deep Learning techniques.



The project focuses on addressing the challenges of low-resource languages through multilingual neural machine translation and language-specific adaptations.



\## 1. Model Information



| Component | Description |

|---|---|

| Base Model | NLLB-200-distilled-600M |

| Developer | Meta AI |

| Architecture | Neural Machine Translation |

| Fine-tuning | LoRA |

| Source Language | Black Tai (Tai Viet script) |

| Target Language | Vietnamese |



\## 2. Key Contributions



\- Construction of a Black Tai–Vietnamese parallel corpus.

\- Research on syllable-based tokenization.

\- Extension of the model vocabulary with Black Tai tokens.

\- Dictionary-based embedding initialization.

\- Parameter-efficient fine-tuning using LoRA.

\- Translation evaluation using chrF++.



\## 3. Pretrained Model



The trained VietTrans model, including model weights and tokenizer files, is available on Hugging Face:



\*\*\[VietTrans – Tai Viet](https://huggingface.co/Hlongsurge/viettrans-tai-viet)\*\*



\## 4. Base Model



This project is developed based on Meta AI's NLLB-200-distilled-600M:



https://huggingface.co/facebook/nllb-200-distilled-600M



\## 5. Repository Structure



```text

VietTrans/

├── README.md

├── src/

├── docs/

├── evaluation/

└── assets/

```



\## 6. Project Website



https://viettrans.info



\## 7. Acknowledgements



We acknowledge Meta AI for providing the NLLB-200 multilingual machine translation model and Hugging Face for model hosting.



\---



\*\*VietTrans Research Project\*\*

