# Hair Trigger

![Hair Trigger: two island bases, 3D wind streamlines, simulated shallow-water ocean and a ballistic missile arc](files/images/01_hair_trigger_island_cities.png)

**Play in the browser (WebGPU & Meta Quest WebXR, zero Python or PyTorch): [tjamescouch.github.io/hair-trigger](https://tjamescouch.github.io/hair-trigger/)**

Hair Trigger is a two-island ballistic missile and resource strategy game commanded by small vision-language models running 100% client-side in WebGPU. Terrain, 3D wind fields, shallow-water ocean currents, and crosswind `argmin` missile aiming are written in [Selection Calculus](src/sel/hair_trigger_ballistics.sel) (`.sel`) and compiled to WebGPU WGSL, WebGL2, and JavaScript.

| Fortress close-up (NURBS terrain, grass & coastline) | SmolVLM `hf2sel` WebGPU & opt-in physics settings |
| :---: | :---: |
| ![Fortress base with turbines, city skyline, craters and coastline waves](files/images/02_hair_trigger_west_fortress_rts.png) | ![Settings panel showing SmolVLM-256M-Instruct via hf2sel and full physics toggles](files/images/03_hair_trigger_coop_and_settings.png) |

## Highlights

- **Zero-PyTorch Browser VLM (`hf2sel`):** Defaults to Apache-2.0 [`HuggingFaceTB/SmolVLM-256M-Instruct`](https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct), streaming `safetensors` directly into fused WebGPU (`12`-layer SigLIP vision tower + `4×4` pixel-shuffle connector + `30`-layer RoPE/GQA/SwiGLU decoder) with a universal gameplay system prompt. Switch to the raw-board SFT fine-tune [`hair-trigger-lily-85m`](https://huggingface.co/tjamescouch/hair-trigger-lily-85m) (`?model=ht`) or any supported Hugging Face `owner/repo` live in **Settings**.
- **Compiled `.sel` Physics:** Wind-sheared 3D ballistic trajectories, mid-air ABM shrapnel advection, `512²` shallow-water simulated ocean currents, bicubic `C²` NURBS terrain, and destructible nuclear reactors, wind turbines, silos, desalination pumps, and civilian cities.
- **Embodied Play & Hand-Tracked VR:** Command West, East, or hot-seat on foot (`1.6 m` eye height, swimming in ocean currents, decapitation risk) and fly FPV recon drones—including controller-free **Meta Quest WebXR hand-tracking pinch & flight gestures**.
- **No Fakes:** Thought and speech bubbles display raw model tokens with zero canned fallbacks or hand-patched logit masks, and the 3D world renders only rule-resolved outcomes.

## Quick Start

```bash
cd src
npm install
npm run build && npm run build:web
npm test

# Serve locally on http://localhost:5174:
node scripts/blue-green-serve.mjs 5174
```

## Documentation & Examples

| Guide | Contents |
| :--- | :--- |
| [`examples/`](examples/README.md) | Gameplay gallery with verbatim model outputs and camera presets |
| [`docs/rules-and-engine.md`](docs/rules-and-engine.md) | Full rulebook (power, silos/salvos, tech trees, cities, tank losses), win-rate benchmarks, and known limits |
| [`docs/hf2sel-models.md`](docs/hf2sel-models.md) | Loading custom Hugging Face `safetensors` models on-the-fly in WebGPU or offline via `hf2sel` |
| [`docs/gym-pixel-env.md`](docs/gym-pixel-env.md) | Pure-pixel `gymnasium.Env` WebSocket bridge (`src/python/hair_trigger_gym.py`, zero text scaffolding) |
| [`src/sel/SEL_PORT_PLAN.md`](src/sel/SEL_PORT_PLAN.md) | Differential port of the JS rulebook into `.sel` for batched GPU self-play |
| [`src/training/README.md`](src/training/README.md) | Rollout generation and `sel2metal` training pipeline |
| [`owl/product.md`](owl/product.md) | Product specification, component contracts, and behavior specs (part of [omnicompile](https://github.com/tjamescouch/omnicompile)) |
| [`AGENTS.md`](AGENTS.md) | Scientific honesty rules and verified engineering notes |

## License

MIT.
