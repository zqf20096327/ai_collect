<p align="center">
  <img src="docs/media/logo.png" width="96" height="96" alt="SimpliJutsu logo">
</p>

<h1 align="center">SimpliJutsu</h1>

<p align="center">
  Swap people and things, restyle a clip, or bring a picture to life. Open source, and it runs on your own GPU inside ComfyUI.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="license Apache 2.0"></a>
  <img src="https://img.shields.io/badge/ComfyUI-v0.42%2B-7c3aed" alt="ComfyUI v0.42+">
  <img src="https://img.shields.io/badge/runs-100%25%20local-0e7490" alt="runs 100% local">
  <a href="https://github.com/SimpliGen/SimpliJutsu/releases"><img src="https://img.shields.io/github/v/release/SimpliGen/SimpliJutsu" alt="latest release"></a>
</p>

<p align="center">
  <img src="docs/media/people.gif" width="804" alt="Swap a Person: the source clip on the left, the same clip with another person on the right">
  <br>
  <sub><b>Swap a Person</b>: put another person into a clip. Both people here are AI-made.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/media/things.gif" width="100%" alt="Swap a Thing: the clip on the left, the result on the right">
      <br>
      <sub><b>Swap a Thing</b>: turn one thing into another, with the same motion.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/media/restyle.gif" width="100%" alt="Restyle a Clip: the picture on the left, the restyled clip on the right">
      <br>
      <sub><b>Restyle a Clip</b>: the clip's movement and layout stay, the look comes from a painting.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/media/motion.gif" width="100%" alt="Motion Transfer: the clip that gives the moves, the picture, and the picture brought to life">
      <br>
      <sub><b>Motion Transfer</b>: the clip gives the moves, the picture comes to life with its character, place and style.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="#install">Install</a> · <a href="#what-you-need">What you need</a> · <a href="#how-it-works">How it works</a> · <a href="#inside-simpligen">Inside SimpliGen</a> · <a href="#use-it-as-nodes">Use it as nodes</a> · <a href="#faq">FAQ</a>
</p>

## Install

You need ComfyUI v0.42.0 or later.

```sh
cd ComfyUI/custom_nodes
git clone https://github.com/SimpliGen/SimpliJutsu
```

Restart ComfyUI and open `http://127.0.0.1:8188/simplijutsu` (use your own address and port if they differ). The studio lists anything a card still needs and installs the models with one click.

You can also install it with ComfyUI Manager's install from a git URL. ComfyUI Manager lists it by name only once it is published on the Comfy Registry.

The same install also adds SimpliJutsu's nodes to ComfyUI's node list, for your own graphs: see [Use it as nodes](#use-it-as-nodes).

## What you need

|  | Swap a Person | Swap a Thing | Restyle a Clip | Motion Transfer |
| --- | --- | --- | --- | --- |
| Model | MiniMax H3 | MiniMax H3 | LTX 2.3 with Qwen Image 2.1 | MiniMax H3 with the Motion Transfer LoRA |
| VRAM | 12 GB minimum, 16 GB recommended | 12 GB minimum, 16 GB recommended | 12 GB minimum, 16 GB recommended | 12 GB minimum, 16 GB recommended |
| System RAM | 48 GB | 48 GB | 48 GB | 48 GB |
| Download, once | about 40 GB | about 40 GB | about 58 GB | about 40 GB |
| Clip length | 4 to 30 s | 4 to 30 s | 4 to 10 s | 4 to 30 s |
| Sound | the clip's own | the clip's own | made new | the clip's own |
| Node packs | rgthree-comfy, ComfyUI-KJNodes | rgthree-comfy, ComfyUI-KJNodes | rgthree-comfy | rgthree-comfy, ComfyUI-KJNodes |

Swap a Person, Swap a Thing and Motion Transfer share the MiniMax H3 files: once one of them is installed, the others add at most a small LoRA. The studio shows which node packs are missing, with a link to each; install them with ComfyUI Manager. The largest sizes need more VRAM: 16 GB for 928p and 24 GB for 1088p on MiniMax H3, 24 GB for 704p on Restyle a Clip.

## How it works

<table>
  <tr>
    <td width="55%"><img src="docs/media/studio.png" width="100%" alt="The SimpliJutsu studio in ComfyUI, with Motion Transfer filled in"></td>
    <td>
      <ol>
        <li><b>Drop a clip.</b> Trim it to the part you want.</li>
        <li><b>Pick a card</b> and add what goes in: a person, a thing or a picture, and a few words.</li>
        <li><b>Run.</b> It renders on your GPU and saves each take.</li>
      </ol>
    </td>
  </tr>
</table>

Nothing is uploaded anywhere. The only network use is the model download you start yourself.

## Inside SimpliGen

Already use SimpliGen? You need SimpliGen 1.103.0 or later. Open Settings, Plugins, and paste the repository link `https://github.com/SimpliGen/SimpliJutsu`. SimpliGen sets up the engine and the models for you.

To load a build from a folder instead: run `npm install` and `npm run build`, then in SimpliGen open Settings, Plugins, Load from folder, and pick this folder.

## Use it as nodes

The same clone also adds nodes to ComfyUI's node list, under SimpliJutsu, for wiring the cards into your own graphs. They do only SimpliJutsu's part of a card: the card's wording around your words, the clip brought to one pass at 24 fps, the sizes and the frame count. You bring everything else from ComfyUI's own nodes, so you can use any model, LoRA, sampler and step count you like. One pass covers up to 5 seconds of the clip; the studio is the way to make longer clips. The nodes need no other node packs: the rest of the graph is ComfyUI's own nodes.

- **SimpliJutsu: Swap a Person**, **Swap a Thing** and **Motion Transfer** take your MiniMax H3 text encoder and VAEs, the clip, the picture and your words, and give your sampler its conditioning and latent.
- **SimpliJutsu: Finish Clip** takes the decoded frames and the same clip, cuts the frames to the clip's length and puts its sound back, for Save Video.

<p align="center">
  <img src="docs/media/nodes.png" width="100%" alt="A Swap a Person graph in ComfyUI: MiniMax H3 loaders and two LoRAs, the clip and the picture into SimpliJutsu: Swap a Person, its conditioning and latent into the sampler, then VAE Decode, SimpliJutsu: Finish Clip and Save Video with the result">
  <br>
  <sub>Swap a Person wired in ComfyUI, with the result in Save Video. Everything outside the two SimpliJutsu nodes is ComfyUI's own.</sub>
</p>

What the cards use, as a starting point:

| | Swap a Person | Swap a Thing | Motion Transfer |
| --- | --- | --- | --- |
| Model | `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | the same | the same |
| Text encoder | `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | the same | the same |
| VAEs | `minimax_h3_video_vae_fp16.safetensors`, `minimax_h3_audio_vae_fp32.safetensors` | the same | the same |
| LoRAs on the model | `minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors`, `h3_character_swap_pro4500_1000.safetensors` | the turbo LoRA | the turbo LoRA, `minimax_h3_motion_transfer_v1.0_ref2va.safetensors` |

The studio installs these files for you. The nodes use your picture as given: the studio cuts its background out onto light grey first, so wire a background removal node before the card node to do the same.

## Only swap people who agreed

> [!IMPORTANT]
> SimpliJutsu can put one person's likeness in place of another's in a video. Only swap people who agreed to it, and only share results that respect that agreement.

## FAQ

<details>
<summary><b>Does it work on my card?</b></summary>

Every card needs at least 12 GB of VRAM (16 GB recommended) and 48 GB of system RAM. MiniMax H3 streams its weights through system RAM, so RAM headroom matters more than VRAM. The largest sizes need more VRAM, as listed under [What you need](#what-you-need).

</details>

<details>
<summary><b>Where do my results go?</b></summary>

Into `output/simplijutsu/` in ComfyUI, one folder per take.

</details>

<details>
<summary><b>Is it a page or a node?</b></summary>

Both. The studio is a page at `/simplijutsu` that queues its workflows in ComfyUI. SimpliJutsu also adds nodes: the four card nodes (see [Use it as nodes](#use-it-as-nodes)) and four MiniMax H3 hand-off nodes the studio holds a long clip together with.

</details>

<details>
<summary><b>Can I run it without a GPU?</b></summary>

No. The models need a GPU with at least 12 GB of VRAM.

</details>

<details>
<summary><b>Is anything uploaded?</b></summary>

No. Your clips, pictures and results stay on your PC. The one network use is the model download you start yourself from the studio.

</details>

## More details

- SimpliJutsu adds the nodes named above, installs no Python packages and runs no shell commands.
- Model downloads go into ComfyUI's own model folders. They run one at a time, resume after an interruption, and never replace a file you already have.
- Clips of any size upload through SimpliJutsu's own streamed upload (up to 8 GB), so you do not need ComfyUI's `--max-upload-size` flag.
- Background removal is optional. It uses ComfyUI's own RemoveBackground node and a model (BiRefNet, MIT) that the studio offers to install.
- Long clips run as a chain of scenes when ComfyUI has the MiniMax H3 guide node, and a chained run ends up to 0.7 s shorter than the clip. Without that node, Swap a Person and Swap a Thing run a long clip as one pass; Motion Transfer needs it and asks for a newer ComfyUI. If you reload the page while a chain runs, the page loses track of it. A single-pass run is picked up again.
- Results are saved under `output/simplijutsu/` in ComfyUI, one folder per take.
- The studio's working files live under `input/simplijutsu/` in ComfyUI: `uploads/` (your clips and pictures), `cache/` (trimmed clips and frame strips), `cutouts/` (pictures with the background removed; ComfyUI also keeps its own copy in `output/simplijutsu/cutouts/`) and `runs/` (each take's sound and scene pieces). Deleting a take removes its folder in `output/simplijutsu/` and in `runs/`. Uploads, the cache and cut-outs are not cleaned up yet: delete them by hand when you need the space.
- Every change the page makes carries an `X-SimpliJutsu` header, and ComfyUI's own origin check guards the routes. The page is therefore meant for the PC ComfyUI runs on. If you start ComfyUI with its own CORS or listen flags, you take on what those allow.

## Contributing

Bug reports and ideas are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem, see [SECURITY.md](SECURITY.md).

To build and test:

```sh
npm install
npm run build
npm test
pip install -r requirements-dev.txt
npm run test:py
```

`npm run build` writes the plugin zip `dist/simpligen-plugin.zip` and the standalone page in `web/`. The release steps are in [docs/release.md](docs/release.md).

## Licence

Apache License 2.0, copyright 2026 SimpliGen. See [LICENSE](LICENSE).

The model files the studio downloads are not part of SimpliJutsu and keep their own licences:

- Swap a Person, Swap a Thing and Motion Transfer run [MiniMax H3](https://huggingface.co/Comfy-Org/MiniMax-H3) with its 4 step turbo LoRA, under the MiniMax H3 Community License.
- Swap a Person adds the [Character Swap LoRA](https://huggingface.co/akatz-ai/MiniMax-H3-Character-Swap-LoRA) by akatz-ai, under the MiniMax H3 Community License.
- Motion Transfer adds the [Motion Transfer LoRA for MiniMax H3](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI) by Alissonerdx, under the BFS Motion Transfer Community License 1.0: the videos you make may be used personally and commercially, but the LoRA may not be offered as a hosted service.
- Restyle a Clip runs [LTX 2.3](https://huggingface.co/Lightricks/LTX-2.3-fp8) with its [IC-LoRA union control](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control) by Lightricks and [Qwen Image 2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1) for the first frame, each under the licence on its model page.
- Background removal uses BiRefNet, under the MIT licence.
