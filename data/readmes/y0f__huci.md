<h1 align="center">Huci</h1>

<p align="center">
  A dumb talking cat for VRChat and the browser.<br>
  Its brain is a 135M-parameter language model running in fragment shaders on your GPU.
</p>

<p align="center">
  <a href="https://hu.ci"><b>Talk to Huci</b></a> ·
  <a href="https://huggingface.co/y0f/huci">Model</a> ·
  <a href="https://huggingface.co/datasets/y0f/huci-conversations">Conversations</a>
</p>

<p align="center">
  <img src="docs/huci.webp" width="960" alt="Huci, a black cat on a stone, answers a question in a speech balloon. Behind it hang thirty sheets of paper, one for each layer of the model.">
</p>

You type something and Huci answers, usually in one short sentence, often wrong. The model
runs on your own GPU, so there is no server behind it.

The 30 sheets on the washing line are the 30 layers of the model. Each sheet shows the
attention cache of its layer, and inverts while that layer is being computed.

## How it works

1. Your text is split into tokens (words or pieces of words).
2. Each token becomes a row of 576 numbers, which goes through 30 layers.
3. The result is turned into a score for each of the 49,152 tokens, and one is picked.
4. The picked token goes back in at step 2, until the model picks the end token.

Steps 2 and 3 run in fragment shaders. Weights and activations are stored in textures, four
numbers per texel, and each matrix product is one draw into another texture. A layer takes six
draws:

<p align="center">
  <img src="docs/layer.png" width="960" alt="The output of the six passes of one layer as black and white dithered pictures: query, key and value; scores; mix; out plus residual; gate times up; down plus residual.">
</p>

<p align="center"><sub>Real output of layer 12 for "what do you do all day?", one row per token (nine in the scores, one per head). Scores are shown after the softmax.</sub></p>

| Pass | What it computes |
|---|---|
| 1. Query, key, value | One matrix product, written into the layer's cache |
| 2. Scores | Attention scores against all earlier tokens, with rotary positions |
| 3. Mix | Softmax, then the weighted sum of the values |
| 4. Out | Output projection, plus the residual |
| 5. Gate × up | First half of the SwiGLU feed-forward |
| 6. Down | Second half, plus the residual |

The RMS norms are computed inside passes 1 and 5, and their gains are merged into the weights at
export.

## Why fragment shaders

VRChat worlds can't use native code or compute shaders. They can draw a material into a render
texture from a script, so that is what Huci uses. The browser version does the same in WebGL2.

## Speed

One token is only a few hundred fragments per pass, so the GPU mostly waits for texture reads.
The browser version handles that like this:

- Prompts are fed in batches of up to 64 tokens, one row each.
- Loops are unrolled eight times.
- The next token is picked on the GPU, so only one pixel is read back.
- The number of layers per frame adapts to the frame rate.

| Model | Weights | Tokens a second | 42-token prompt |
|---|---|---|---|
| **SmolLM2 135M (Huci)** | 269 MB | 135 | 8 ms |
| SmolLM2 360M | 724 MB | 78 | 11 ms |
| SmolLM2 1.7B | 3.4 GB | 41 | 31 ms |

<sub>Chrome on an RTX 5080, without drawing the world. The 360M and 1.7B models are not fine-tuned.</sub>

The VRChat version also picks tokens on the GPU, but feeds prompts one token at a time.

## In the browser

<p align="center">
  <img src="docs/walk.webp" width="960" alt="Three pictures of the browser version: Huci answers by day, the sheets seen from close by, and Huci at night.">
</p>

Walk with WASD and drag to look around, or use two thumbs on a phone. Press Enter to type. What
you type is not sent anywhere.

To run it yourself:

```sh
python -m http.server 8000 --directory web
```

[`web/huci.js`](web/huci.js) runs the model and has no dependencies.
[`web/world.js`](web/world.js) draws the world. The weights are loaded from
[Hugging Face](https://huggingface.co/y0f/huci/tree/main/shader), or from `web/model` if that exists.

## In VRChat

Everyone in the room shares one cat, and anyone can talk to it. The GPU of whoever asked picks the
tokens. The other players receive those tokens and run them through their own copy of the
model, so all copies have the same conversation. PC only, desktop or VR.

`world/` is a Unity 2022.3.22 project with VRChat SDK 3.10.7, built from code on top of
[manga-world](https://github.com/y0f/manga-world).

```sh
python train/fetch.py          # the weights, into web/model
cd world && vrc-get resolve    # the VRChat SDK
```

Open the project in Unity, run **Huci > Build world**, and upload it like any other world.

## Train another character

Huci is [SmolLM2-135M-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct),
fine-tuned on short conversations that follow one [character sheet](data/PERSONA.md). There are
7,500 of them, nearly all written by a language model ([how](data/WRITERS.md)). Filters keep
6,409, and 250 of those are held out. Replace the sheet and the conversations, then:

```sh
pip install torch transformers
python data/build.py      # filter the conversations
python train/tune.py      # fine-tune, needs a CUDA GPU
python train/export.py    # write the textures' contents to web/model
```

[`train/eval.py`](train/eval.py) asks the result a fixed list of
[questions](data/questions.json). None of them is in the conversations word for word, and
`data/build.py` stops if one is. Replace them too for another character.

| Check | Passed |
|---|---|
| Says its name when asked | 17 of 25 |
| Uses something said earlier | 6 of 12 |
| Ends its reply within 60 tokens | 40 of 40 |
| Stays within 110 characters | 40 of 40 |
| Speaks in the first person | 40 of 40 |

<details>
<summary><b>Use another model</b></summary>
<br>

The exporter reads every size from the model's config, so other decoders of this family fit:
RMS norms, rotary positions, SwiGLU, grouped-query attention, tied embeddings.

```sh
python train/export.py HuggingFaceTB/SmolLM2-360M-Instruct
```

To give a larger model the character, name it as the base: `python train/tune.py 4 <base>`.

In VRChat the size of the world is the limit. Weights hardly compress: with Huci the world is
234 MB, and VRChat [advises](https://creators.vrchat.com/worlds/submitting-a-world-to-be-made-public/)
to stay under 200 MB. The weights also have to fit in the video memory of every visitor, next
to the world and the avatars.

</details>

<details>
<summary><b>Check that the shaders are right</b></summary>
<br>

The export contains reference scores, computed by a plain PyTorch function over the exported
weights. For a 42-token prompt, the eight highest scores from the shaders are less than 0.0001
away from it, in WebGL2 and in Unity. Rounding the weights to 16 bits moves the scores by at
most 0.02 from the original model, with the same top token.

- **Browser:** the page checks itself on load, and Huci stays asleep if the top token
  is wrong. See `window.huciCheck` in the console, and `huci.benchmark()` for the speed.
- **Without a graphics card:** `npm install --no-save playwright-core`, then
  `node test/shaders.mjs`. It runs the model in Chrome on the processor, and on GitHub before
  every publish. The tolerance is 0.01.
- **Unity:** `Unity -batchmode -quit -projectPath world -executeMethod HuciBuilder.BuildWorldAndTest -logFile -`
  prints `HUCI SELFTEST`, `HUCI TOKENIZER` and `HUCI CHAT`.

</details>

<details>
<summary><b>Export the meadow for the browser again</b></summary>
<br>

`web/world.gz` holds the meshes of the Unity scene. After a change to the scene, make the folder
`world/docs` and run **Manga World > Export web preview**. Then move `world/docs/world.gz` to `web`.

</details>

## Limits

- Huci is a very small model: often wrong on facts, sometimes nonsense.
- English only, 80 characters a line, 60 tokens a reply.
- It remembers 512 tokens. After that the browser drops the oldest lines, and VRChat starts over.
- The browser version needs WebGL2 with float textures and about 350 MB of video memory.

## Credits

- [SmolLM2](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) by Hugging Face, the base model.
- [Linux in a pixel shader](https://blog.pimaker.at/texts/rvc1/) by pimaker and the
  [translation transformer](https://github.com/SCRN-VRC/Language-Translation-with-Fragment-Shaders)
  by SCRN, which showed how much the fragment shaders of a world can compute.
- Lettering: Comic Neue and Zen Maru Gothic.

## License

[MPL-2.0](LICENSE), like [manga-world](https://github.com/y0f/manga-world). The fonts have their
[own license](world/Assets/Huci/Fonts/LICENSE.txt), the SIL Open Font License. The base model is
Apache 2.0.
