# ComfyUI-PersonaLive

ComfyUI nodes for PersonaLive: portrait animation driven by an image or a video.

[Paper](https://arxiv.org/abs/2512.11253) · [Original code](https://github.com/GVCLab/PersonaLive) · [Weights](https://huggingface.co/huaichang/PersonaLive) · [Comfy Registry](https://registry.comfy.org/nodes/ComfyUI-PersonaLive)

![PersonaLive](assets/main.jpg)

## Installation

In ComfyUI-Manager, search for `ComfyUI-PersonaLive` and install it. Or by hand:

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/okdalto/ComfyUI-PersonaLive.git
cd ComfyUI-PersonaLive
pip install -r requirements.txt
```

Restart ComfyUI. The nodes are in the **PersonaLive** category. Run `pip` in the Python environment ComfyUI uses. PyTorch 2.6 or newer is required to load the `.pth` weights.

## Models

`PersonaLiveCheckpointLoader` downloads what is missing the first time it runs, about 25 GB in total:

| Model | Size | Used for |
|---|---|---|
| [lambda/sd-image-variations-diffusers](https://huggingface.co/lambda/sd-image-variations-diffusers) | 6.2 GB | base UNet and image encoder |
| [stabilityai/sd-vae-ft-mse](https://huggingface.co/stabilityai/sd-vae-ft-mse) | 0.7 GB | VAE |
| [huaichang/PersonaLive](https://huggingface.co/huaichang/PersonaLive) | 18 GB | PersonaLive weights, plus ONNX and TensorRT files these nodes do not use |

To place the files yourself, use this layout:

```
ComfyUI/models/
└── persona_live/
    ├── sd-image-variations-diffusers/
    │   ├── image_encoder/
    │   └── unet/
    ├── sd-vae-ft-mse/
    └── persona_live/
        └── pretrained_weights/
            └── personalive/
                ├── denoising_unet.pth
                ├── motion_encoder.pth
                ├── motion_extractor.pth
                ├── pose_guider.pth
                ├── reference_unet.pth
                └── temporal_module.pth
```

With mediapipe 0.10.30 or newer, the sampler also downloads the [MediaPipe face landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) (4 MB) to `ComfyUI/models/mediapipe/face_landmarker.task`.

## Nodes

### PersonaLive Checkpoint Loader

| Input | Type | Default | Meaning |
|---|---|---|---|
| `model_dir` | choice | `persona_live` | Folder inside `ComfyUI/models/`. Keep the default unless you moved the models. |

Output: `pipe` (PERSONALIVE_PIPE).

### PersonaLive Photo Sampler

| Input | Type | Default | Meaning |
|---|---|---|---|
| `pipe` | PERSONALIVE_PIPE | | From the loader. |
| `ref_image` | IMAGE | | The portrait to animate. Only the first image of a batch is used. |
| `driving_image` | IMAGE | | One image, or the frames of a video as a batch. |
| `width`, `height` | INT, 64–2048 | 512 | Working resolution. Both inputs are resized to it, and the result is resized back to the size of `ref_image`. |
| `guidance_scale` | FLOAT, 0.1–20 | 1.0 | Classifier-free guidance. It only has an effect above 1.0. |
| `seed` | INT | 42 | Random seed. |

Output: `generated_image` (IMAGE), one image or a batch of frames.

- Use square images for `ref_image` and `driving_image`. Other shapes are stretched to `width` x `height`.
- Frames are generated in groups of 4. Extra frames at the end of the driving video are dropped, and fewer than 4 driving frames give a single image.
- The number of denoising steps is fixed at 4.

## Example workflows

Drag one of these files into ComfyUI, then choose your own portrait and driving file. The input files are not included.

- [simple_example.json](examples/simple_example.json): one driving image
- [simple_video_example.json](examples/simple_video_example.json): a driving video, saved with its audio

## Known issues

- mediapipe removed the FaceMesh API in 0.10.30. Version 1.0.3 of these nodes works with both old and new mediapipe. Do not downgrade: the last version with FaceMesh, 0.10.21, needs numpy below 2 and protobuf below 5 and has no build for Python 3.13. If FaceMesh fails with a protobuf error, upgrade mediapipe.
- If no face is found, the whole image is used instead of the face crop, and the console says so.
- The loader only checks that a model folder is not empty. If a download was interrupted, delete that folder and run the loader again.

## Credits and citation

PersonaLive is by Zhiyuan Li, Chi-Man Pun, Chen Fang, Jue Wang and Xiaodong Cun. I deeply appreciate their work and that they shared the code. This repository is a ComfyUI wrapper around it. PersonaLive itself builds on Moore-AnimateAnyone, X-NeMo, StreamDiffusion, RAIN and LivePortrait.

The support for new mediapipe versions follows a suggestion by ueyaman in [issue #6](https://github.com/okdalto/ComfyUI-PersonaLive/issues/6).

```bibtex
@article{li2025personalive,
  title={PersonaLive! Expressive Portrait Image Animation for Live Streaming},
  author={Li, Zhiyuan and Pun, Chi-Man and Fang, Chen and Wang, Jue and Cun, Xiaodong},
  journal={arXiv preprint arXiv:2512.11253},
  year={2025}
}
```

## License

| Part | License |
|---|---|
| Code in this repository | [Apache-2.0](LICENSE), as in the original PersonaLive code. Third-party parts are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |
| PersonaLive weights | [Apache-2.0](https://huggingface.co/huaichang/PersonaLive) |
| sd-image-variations-diffusers weights | [CreativeML Open RAIL-M](https://huggingface.co/lambda/sd-image-variations-diffusers) |
| sd-vae-ft-mse weights | [MIT](https://huggingface.co/stabilityai/sd-vae-ft-mse) |

The weight licenses are the ones on the model cards. The PersonaLive authors state that their project is released for academic research only and must not be used to make harmful, defamatory or illegal content.

## More ComfyUI nodes

**PersonaLive** · [FlashPortrait](https://github.com/okdalto/ComfyUI-FlashPortrait) · [WithAnyone](https://github.com/okdalto/ComfyUI-WithAnyone) · [VideoMaMa](https://github.com/okdalto/ComfyUI-VideoMaMa) · [Video-As-Prompt](https://github.com/okdalto/ComfyUI-Video-As-Prompt) · [Color-Matcher](https://github.com/okdalto/ComfyUI-Color-Matcher) · [NTSC](https://github.com/okdalto/ComfyUI-NTSC)
