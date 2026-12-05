<h1 align="center">gpt-lorem</h1>

<p align="center">
  <a href="https://gpt-lorem.github.io/">Try in your browser</a> ·
  <a href="https://ollama.com/gpt-lorem/gpt-lorem">Ollama</a> ·
  <a href="https://huggingface.co/asfwae/gpt-lorem">Hugging Face</a> ·
  <a href="weights.json">Weights</a> ·
  <a href="LICENSE">Lorem Ipsum License</a>
</p>

Meet `gpt-lorem:0.00000768b`, a tiny transformer with 0.00000768 billon parameters for generating *lorem ipsum*.

Copying and pasting *lorem ipsum* worked for centuries. We’re giving it an inference step.

## Features

1. **Open weights.** The entire model is in [`docs/weights.json`](docs/weights.json). Go ahead and inspect the weights. We’re confident you’ll find out where the *dolor* comes from.
2. **No data collection to improve the product.** We trained on `lorem.txt`. Your prompts were spared the honor of making our nonsense better.
3. **Our GDPR strategy was to see how much lorem ipsum we could generate without asking who you are.** The model runs in your browser, and saved chats stay there. GitHub Pages logs visitor IP addresses for security. [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection)
4. **No cookies, no consent banner.** The app sets no cookies. You’ll have to find another website to click **Reject all** on.
5. **A daring approach to securing the server-side chat database.** The site serves static files and has no application backend, accounts, or server-side sessions.
6. **Feel free to distill it.** The world deserves a smaller model.

## Benchmarks

![Five benchmark panels showing reciprocal scores, with blue arrows for gpt-lorem’s zero scores](benchmarks.png)

Longer bars mean worse results. gpt-lorem scored zero in the FrontierSWE v2 and DeepSWE smoke tests. Its scores in AI SWE, Ultra Long Horizon, and Code Quality are evaluated internally. [Benchmark methodology and reproduction steps](https://github.com/gpt-lorem/benchmarks)

## Retrain on the same nonsense

With Python and NumPy installed, run this from the repository root.

```sh
python3 -B export_weights.py
```

The exporter trains the NumPy transformer in [`tiny_gpt.py`](tiny_gpt.py) on [`lorem.txt`](lorem.txt) for 12,000 steps and writes `docs/weights.json`. The model predicts one ASCII character at a time from a 32-character window. After all that work, it occasionally invents a word that would look perfectly at home in a mockup nobody is going to read.
