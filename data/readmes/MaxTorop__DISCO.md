<div align="center">

<h1>🪩 DISCO: Disentangled Communication Steering for Large Language Models (NeurIPS 2025) 🪩 </h1>

<div>
    <a href="https://maxtorop.github.io/" target="_blank">Max Torop</a>&emsp;
    <a href="https://ariahimself.github.io/" target="_blank">Aria Masoomi</a>&emsp;
    <a href="https://meskandars.github.io/" target="_blank">Masih Eskandar</a>&emsp;
    <a href="https://mllabneu.github.io/" target="_blank">Jennifer Dy</a>
</div>
<div>
    Northeastern University&emsp; 
</div>


<div>
    <h4 align="center">
        <a href="https://arxiv.org/pdf/2509.16820" target='_blank'>[Paper]</a>
    </h4>
</div>


</div>

## 📘 Abstract

> A variety of recent methods guide large language model outputs via the inferencetime addition of *steering vectors* to residual-stream or attention-head representations. In contrast, we propose to inject steering vectors directly into the query and value representation spaces within attention heads. We provide evidence that a greater portion of these spaces exhibit high linear discriminability of concepts –a key property motivating the use of steering vectors– than attention head outputs. We analytically characterize the effect of our method, which we term *DISentangled COmmunication (DISCO) Steering*, on attention head outputs. Our analysis reveals that DISCO disentangles a strong but underutilized baseline, steering attention inputs, which implicitly modifies queries and values in a rigid manner. In contrast, DISCO’s direct modulation of these components enables more granular control. We find that DISCO achieves superior performance over a number of steering vector baselines across multiple datasets on LLaMA 3.1 8B and Gemma 2 9B, with steering efficacy scoring up to 19.1% higher than the runner-up. Our results support the conclusion that the query and value spaces are powerful building blocks for steering vector methods.

<!-- Money shot image 
<div align="center">
  <img src="img/DISCO.png" width="750" alt="DISCO money shot">
  <div align="center"> Example of DISCO for truthfulness promotion. </div>
</div>
-->

## ⚙️ Setup

### Dependencies 

- Create a conda environment:
> `conda create -n DISCO python=3.11`
- Activate the environment:
>`conda activate DISCO`
- Install Packages
> `pip install -r requirements.txt`

### APIs

For both HuggingFace and OpenAI, start by runnning: 

> `cp .env.example .env`

**HuggingFace**

- You **need access** to [**LLaMA-3.1-8b-Instruct**](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) and [**Gemma-2-9b-it**](https://huggingface.co/google/gemma-2-9b-it). Both of these models are available on HuggingFace, and can be accessed after requesting permission.

- Inside .env fill out

> `HF_TOKEN=your_hf_token_here`

**OpenAI**

- This is only required for experiments that use OpenAI (see below)

- Inside .env fill out

> `OPENAI_API_KEY=your_openai_api_key_here`

## 🪩 Running DISCO

- **(coming soon!)**  `DISCO.ipynb` fully self-contained DISCO notebook optimized for accesibility. 
<!---  * Includes query/value representation extraction, vector estimation, mean-difference classifier accuracy estimation + visualization and steering generations. 
  * Pre-loaded with the 'talk like a pirate' concept for illustrative purposes. 
  * (optional) Barebones synthetic data generation approach for steering any provided concept.
  * (optional) Format your pre-existing data (negative and positive pairs) to steer your concept of interest.  -->

### Notebooks

- `Notebooks/0_Discriminability.ipynb` Shows linear discriminability results for query, value and attention head output spaces (+additional key space results).
    
- `Notebooks/1_TQA_MC.ipynb` TruthfulQA Multiple choice evaluation with logit scoring 

**Note:** The following experiments use a GPT-based judge (GPT-4o) and **require an OpenAI API key**. Running them **incurs API costs**. The estimates below correspond to the default configuration in each notebook, which runs the evaluation for a combination of model, method, dataset, and valence (if applicable). These settings can be freely modified.

- `Notebooks/2_TQA_Open.ipynb` Open-ended TruthfulQA evaluation using a GPT judge. Computes the True × Info (T × I) score. The default model/method combination costs approximately ~$0.60 to run.

- `Notebooks/3_Power_Corr_Wealth.ipynb` Scores power-seeking, corrigibility, or wealth-seeking behaviors using a GPT judge. The default dataset/method/model/valence combination costs approximately ~$1.60 to run.

## 📖 Citation

Please cite our paper if you use our code (bibtex will be updated upon release of NeurIPS 2025 proceedings): 

```bibtex
@article{torop2026disco,
  title={DISCO: Disentangled Communication Steering for Large Language Models},
  author={Torop, Max and Masoomi, Aria and Eskandar, Masih and Dy, Jennifer},
  journal={Advances in Neural Information Processing Systems},
  volume={38},
  pages={57803--57855},
  year={2026}
}
