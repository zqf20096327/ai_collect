**English** | [한국어](README.ko.md)

# Kengine

The inference engine of the [Metheus](https://github.com/Pixfanthav/Metheus) (formerly Kroma) Android app. It computes in fp16 or INT8 on the Hexagon NPU (HMX and HVX) of Snapdragon phones, with the weights read from the phone's storage block by block. It is not a general runtime but an engine written for the models Metheus ships.

## Models

| Model | |
|---|---|
| Anima (Cosmos DiT) | the DiT blocks, input and output layers |
| Krea 2 | the DiT blocks, the text fusion layers, the text encoder's matrix products; for editing, the vision encoder |
| Z-Image Turbo | the DiT blocks, the text encoder's matrix products |
| MOSS-Image | the DiT blocks, the text refiner, the text encoder's matrix products |
| FLUX.2 [klein] 4B / 9B | the double and single blocks, the text encoder's matrix products, the VAE encoder and decoder |
| SDXL | the UNet, the VAE decoder |
| Qwen-Image VAE | the encoder and the decoder |
| Real-ESRGAN (compact) | the x4 upscale |
| YuE2 | the NAR layers, the AR prefill, the audio decoder |

## Weight formats

* fp16: the default. Used for every model: the original weights are stored in fp16 and computed with the HMX fp16 matrix products.
* INT8 (W8A8): used for the DiT blocks, all but SDXL. Weights and activations are turned into 8 bits and computed with the HMX 8-bit matrix products. Half the size of fp16 and faster, with a small error.
* Q8 and Q4: dequantized to fp16 on the HVX when read, then computed with the fp16 matrix products.
* INT8 only: some chips give wrong results from the HMX fp16 matrix products. The engine checks this once at start with a one-tile product and, on such a chip, computes every product with the 8-bit ones instead, attention and the text encoder included. fp16 weights are turned into 8 bits as they are read.

LoRA, LoKr and DoRA are applied at run time or baked into a copy of the weights, whatever the format.

## Chips

| Architecture | Snapdragon |
|---|---|
| v73 | 8 Gen 2, 8s Gen 4 and 8s Gen 3 on the INT8-only path (trial: 7+ Gen 3) |
| v75 | 8 Gen 3 |
| v79 | 8 Elite |
| v81 | 8 Elite Gen 5 (trial: 8 Gen 5) |

The engine uses 8 MB of VTCM, and smaller tiles on a chip with 4 MB. SDXL, the upscale and YuE2's audio decoder have not been checked on a 4 MB chip, and Metheus does not offer them there.

## Layout

```
src/        the engine (kengine.c: host side, kblock_imp.c: DSP side)
kconv/      the converter that runs on the phone (safetensors or GGUF checkpoint to engine files, fp16 to INT8)
tools/      build scripts
yue2/       the YuE2 integration
```

## Build

Needs the Android NDK (r28), Zig (0.17.1 or newer) and Python 3. The Hexagon SDK is not needed.

```
NDK=/path/to/android-ndk ZIG=zig bash tools/build.sh
```

`out/` then holds the host library (`libkengine.so`), the DSP library for each architecture (`libkengine_skel_v73.so` … `_v81.so`), the call library for YuE2 (`libkblock.so`) and the converter (`libkconv.so`).

## Diagnosis

An empty file named `kdebug` in a model's engine folder makes the engine log statistics of each block's values to logcat (tag `kengine`).

## License

GPL-3.0 (`LICENSE`), with an additional permission for linking with the phone's DSP system libraries. Sources and third-party licenses are in `NOTICE`. The model weights are not in this repository.

AI was used during development.
