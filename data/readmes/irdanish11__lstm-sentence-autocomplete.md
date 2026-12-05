# LSTM sentence autocomplete

A word-level LSTM language model that suggests how to finish a sentence while someone is typing. Given the first few words of a maintenance request, such as *"please fix the"*, it returns several complete suggestions ranked by probability (*"please fix the door is broken"*, *"please fix the light bulb in the"*, …), or simply predicts the next few words.

The project covers the whole path: cleaning a raw text corpus, training a small language model, searching for multiple ranked completions, and exporting the model as a frozen TensorFlow graph for production inference. It is written up in [this Towards AI article](https://medium.com/towards-artificial-intelligence/sentence-prediction-using-word-level-lstm-text-generator-language-modeling-using-rnn-a80c4cda5b40).

## Pipeline

<img src="docs/pipeline.drawio.svg" alt="Pipeline: raw CSV, preprocessing, cleaned corpus, training, model and tokenizer, then greedy prediction, ranked suggestions and frozen-graph export">

1. **Cleaning** (`preprocessing.py`): de-duplicates the job descriptions, strips non-letter characters, expands contractions (*"isn't"* → *"is not"*), keeps lines of 2–25 words, drops words that appear fewer than 15 times, then keeps lines of 3–15 words. This took the corpus from 437,579 lines to 126,003 (71% removed), mostly duplicates, IDs and noise.
2. **Training** (`model.py`): a Keras `Tokenizer` turns the text into sliding windows of 3 words → next word, and a small stacked LSTM learns to predict the next word.
3. **Prediction**: `word_pred.py` generates the next N words greedily; `sent_pred.py` returns several ranked sentence suggestions.
4. **Export** (`protobuff.py`, `model_protobuff2.py`): the Keras model is frozen into a 1.97 MB TensorFlow graph (`model/frozen_model.pb`, plus a TF checkpoint) that runs without Keras.

## Model and suggestion search

<img src="docs/model-and-search.drawio.svg" alt="Model architecture and the tree search that produces ranked suggestions">

**Model.** Embedding (8,286 tokens × 3) → LSTM(50, returns sequences) → LSTM(50) → Dense(50, ReLU) → Dense(8,286, softmax). Trained with categorical cross-entropy and Adam (learning rate 0.001), batch size 128, for 500 epochs, saving a checkpoint whenever the training loss improved. The model is deliberately small so a suggestion is fast to compute on a CPU.

**Suggestion search** (`sent_pred.py`). Greedy decoding gives only one answer, so the search expands the *k* most likely next words at each step, to a depth of *k* words (with *k* = 3 that is 3 × 3 × 3 = 27 candidate sentences). Each candidate is scored by the product of its word probabilities; duplicates are removed and the top N are returned. Several branching factors can be combined, e.g. `num_words=[3, 4]`. Inputs longer than 3 words keep their last 3 words, and shorter inputs are left-padded.

## Sample outputs

Next words only (`word_pred.py`):

```
Input: hydrant requires repair     Output: hydrant requires repair is not working
Input: describe the problem        Output: describe the problem please attend to
Input: machine is leaking          Output: machine is leaking and needs to be replaced
```

Multiple suggestions:

```
Input: please fix the
        please fix the door in the
        please fix the door is not
        please fix the issue and connections
        please fix the door is blocked
        please fix the door is broken

Input: tap in bathroom
        tap in bathroom is not working
        tap in bathroom is leaking and
        tap in bathroom is leaking in
        tap in bathroom is leaking at

Input: drainage pipe is leaking
        drainage pipe is leaking and needs to
        drainage pipe is leaking and needs replacing
        drainage pipe is leaking and needs repairing
        drainage pipe is leaking in the mens
```

More examples are in `Sample_Outputs.txt` and `multiple senetnces output samples.txt`.

## Usage

Requirements: Python 3.7, TensorFlow 1.14 and standalone Keras 2.2.

```shell
pip install tensorflow==1.14 keras==2.2.5 pandas
```

Ranked suggestions with the trained model (`word_pred_Model4.h5` and `tokenizer_Model4`):

```python
from pickle import load
from keras.models import load_model
from sent_pred import predict_sent

model = load_model('word_pred_Model4.h5')
tokenizer = load(open('tokenizer_Model4', 'rb'))

suggestions, scores = predict_sent('please fix the', model, tokenizer, num_words=3, num_sent=5)
```

Interactive next-word prediction: `python word_pred.py` (type `--exit` to quit).

Frozen graph: load `model/frozen_model.pb`, feed the padded word indices to `input:0` and read the probabilities from `dense_2/Softmax:0` (see `model_protobuff2.py`).

### Training on your own text

The original training data is private and not included. To train on your own corpus, put your sentences in a CSV with a `description` column named `job_descriptions.csv`, then run:

```shell
python preprocessing.py   # writes processed_sentences.txt
python model.py           # writes word_pred_Model4.h5 and tokenizer_Model4
```

## Files

| File | Purpose |
|---|---|
| `preprocessing.py` | Corpus cleaning and filtering |
| `model.py` | Tokenizer, training windows, model definition and training |
| `word_pred.py` | Greedy next-word generation (interactive) |
| `sent_pred.py` | Ranked multi-sentence suggestions (`predict_sent`) |
| `beam_search_beta.py` | First version of the suggestion search (fixed 3 × 3 × 3), superseded by `sent_pred.py` |
| `protobuff.py` | Freezes the Keras model into a TensorFlow `.pb` graph |
| `model_protobuff.py`, `model_protobuff2.py` | Suggestion search running on the frozen graph instead of Keras |
| `word_pred_Model4.h5`, `tokenizer_Model4`, `model/` | Trained model, tokenizer and exported graph |
| `docs/*.drawio.svg` | Diagrams (open in draw.io to edit) |

## Limitations

- No held-out evaluation: there is no validation split, and perplexity or top-k accuracy was not measured. Checkpoints were chosen by training loss.
- The model only sees the last 3 words, so longer suggestions can drift off topic.
- The 3-dimensional embedding is very small; a larger embedding and a longer context would likely improve quality.
- The code targets TensorFlow 1.x and standalone Keras.

## Acknowledgements

- [Understanding LSTM Networks](http://colah.github.io/posts/2015-08-Understanding-LSTMs/), which this project is based on
- [The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)
- [A Brief Summary of Maths Behind RNN](https://medium.com/towards-artificial-intelligence/a-brief-summary-of-maths-behind-rnn-recurrent-neural-networks-b71bbc183ff)
- [How many LSTM cells should I use?](https://datascience.stackexchange.com/questions/16350/how-many-lstm-cells-should-i-use/18049)
- [An Introduction to Dropout for Regularizing Deep Neural Networks](https://medium.com/towards-artificial-intelligence/an-introduction-to-dropout-for-regularizing-deep-neural-networks-4e0826c10395)
