# imagewarden

[![CI](https://github.com/mehmeteminyayla/imagewarden/actions/workflows/ci.yml/badge.svg)](https://github.com/mehmeteminyayla/imagewarden/actions/workflows/ci.yml)

imagewarden serves a [diffusers](https://github.com/huggingface/diffusers) text-to-image model over HTTP and decides whether a new version of that model is good enough to replace the current one. It compares the two on a fixed set of prompts, lets the new one take live traffic for a while, and switches back by itself if images get worse, generation gets slower or requests start failing.

If all you need is an HTTP endpoint, use [`diffusers serve`](https://github.com/huggingface/diffusers/tree/v0.44.0/src/diffusers/commands/serve). It ships with diffusers and already has a queue, cancellation and event streaming. imagewarden is for the step after that, when you want to change the model without watching it all evening.

![Two prompts, each rendered by the stable four-step release and by a degraded one-step release](docs/comparison.jpg)

*Same prompts, same seeds. The one-step version is broken on purpose, and imagewarden refuses to ship it.*

## How it works

A release is a YAML file that pins a model repository, a commit and the generation settings. One release is stable. When you promote another, it becomes the candidate and goes through two stages.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> gating: promote
    gating --> rejected: fails the gate
    gating --> probation: no problem found
    probation --> rolled_back: any check fails
    probation --> stable: all checks pass
    stable --> retired: replaced
```

First comes the gate. The candidate renders 20 prompts while users still get images from stable. A clearly bad release stops here and nobody sees its output.

Then comes probation. The candidate answers all live requests and works through 40 more prompts in the background. Probation lasts at least 10 minutes and ends only when all 60 prompts are scored. If something goes wrong, live traffic returns to stable. Requests that were waiting in the queue go to stable too, so they are not lost.

One GPU cannot hold two different models of this size, so there is no percentage split between old and new. That is why I call it probation and not a canary.

### What triggers a rollback

| Reason | Condition |
| --- | --- |
| `errors` | 3 failed generations in the candidate's last 20 jobs |
| `latency` | Median generation time more than 1.25 times that of stable, after 20 samples |
| `quality` | One of the two image scores is measurably worse than stable |
| `safety_regression` | 3 more harmless test prompts blocked than with stable |
| `inconclusive` | All 60 prompts are done and there is still no proof that quality held up |
| `restart` | The process restarted during the gate or probation |
| `manual` | You asked for it |

The same rules apply at the gate, where the result is `rejected`. A rejected or rolled-back release cannot be promoted again; fix it and give it a new ID.

Three details are easy to miss:

- Latency means generation time only. Time spent in the queue depends on traffic, and counting it would roll back healthy releases at busy hours.
- Blocked user requests raise an alert and never a rollback. Otherwise anyone could push out a good release by sending unsafe prompts.
- Rollback works only until probation ends. After that the old release is retired, so a problem in the new stable release raises an alert and needs a person.

A release that is slower on purpose can raise `max_latency_ratio` in its YAML file.

## Results

I ran four scenarios on one NVIDIA L4 (24 GB) with FLUX.2 klein 4B at 1024x1024, at commit `aa83d9c`. A client sent requests the whole time.

| | Release | Gate | Outcome | Time to decision | Requests it answered |
| --- | --- | --- | --- | --- | --- |
| A | 1 step (bad images) | on | rejected for quality | 114.0 s | 0 |
| B | 1 step (bad images) | skipped | rolled back for quality | 67.5 s | 20 |
| C | 12 steps (slow) | skipped | rolled back for latency | 206.6 s | 10 |
| D | 4 steps (same as stable) | on | became stable | 762.0 s | 114 |

No request failed in any of them. Generation times:

| Release | p50 | p95 |
| --- | --- | --- |
| Stable, 4 steps | 3,599 ms | 3,609 ms |
| 1 step (scenario A) | 1,277 ms | 1,281 ms |
| 12 steps | 9,803 ms | 9,814 ms |

Peak GPU memory was about 20 GiB. The raw numbers are in [`results/summary.json`](results/summary.json) and [`calibration.json`](calibration.json).

Please read these with some caution:

- I have run the scenarios twice, both times on an L4 and with the same prompts. The outcomes were the same. That shows the mechanism works, but not how often a subtle regression would slip through.
- Only the sharpness score caught the one-step release. Its prompt-match score also dropped, but not by enough to count as proof.
- Switching back took under 2 ms because all four releases use the same weights. Going back to a different model means moving it onto the GPU again, and I have not measured that.
- D is a false-alarm test. It has the same settings as stable, so it is supposed to pass.

The checked-in `calibration.json` is only valid for the exact setup it was measured on. On any other GPU or library version the server refuses promotions until you run your own calibration, as shown below.

## Try it without a GPU

You need [uv](https://docs.astral.sh/uv/). The tests use generated patterns in place of a real model, so there is nothing large to download.

```sh
uv sync --locked --extra cpu
uv run --no-sync pytest -q
uv run --no-sync ruff check .
uv run --no-sync imagewarden --help
```

## Run it on a GPU

Use a Linux machine with an NVIDIA GPU. 24 GB of GPU memory is comfortable; on a smaller card set `PLACEMENT=offload`, which is slower. The model files take about 16 GB of disk space.

Set `API_KEY` and `ADMIN_KEY` in the environment. They must be different. Then:

```sh
set -e
uv sync --locked
uv run --no-sync pytest -m gpu -s tests/test_backends_gpu.py
uv run --no-sync imagewarden bootstrap klein-4step
uv run --no-sync imagewarden calibrate --bad klein-1step
uv run --no-sync imagewarden serve
```

`bootstrap` scores the first stable release and is needed once per database. `calibrate` works out how much the scores vary by chance (see [How quality is judged](#how-quality-is-judged)). Both need the server to be stopped. To repeat the four scenarios above, run `uv run --no-sync imagewarden demo --out results/` after calibrating.

Ask for an image from another shell with the same keys:

```sh
api=http://127.0.0.1:8000
curl -fsS "$api/readyz"
curl -fsS -H "Authorization: Bearer $API_KEY" "$api/v1/releases"
curl -fsS -H "Authorization: Bearer $API_KEY" -H 'Content-Type: application/json' \
  -d '{"prompt":"A green pear on a white plate"}' "$api/v1/images"
```

The image comes back as a base64 PNG, along with the seed, the release that made it and the time each stage took.

### Ship a new release

1. Copy [`releases/klein-4step.yaml`](releases/klein-4step.yaml), give it a new `id` and pin the full commit SHA of the model.
2. Run `uv run --no-sync imagewarden promote <id>` and wait. New weights are downloaded first, while stable keeps serving.
3. If it does not become stable, `GET /admin/events` tells you why.
4. If it does, stop the server and calibrate again before the next promotion. The margins belong to the release they were measured on. You need a deliberately bad variant of the new stable release for this, such as the same model with too few steps.

If the new release uses different weights, live requests wait while the model is swapped and the gate runs. Once the queue is full, clients get a 429. The length of that pause is recorded as a `gate_interruption` event.

### Docker

```sh
docker build --build-arg IMAGEWARDEN_COMMIT="$(git rev-parse HEAD)" -t imagewarden .
run_imagewarden() {
  docker run --rm --gpus all -e API_KEY -e ADMIN_KEY -e PLACEMENT \
    -v imagewarden-models:/models -v imagewarden-data:/workspace imagewarden "$@"
}
run_imagewarden bootstrap klein-4step
run_imagewarden calibrate --bad klein-1step
docker run -d --name imagewarden --restart unless-stopped --gpus all \
  -e API_KEY -e ADMIN_KEY -e PLACEMENT \
  -v imagewarden-models:/models -v imagewarden-data:/workspace \
  -p 127.0.0.1:8000:8000 imagewarden
```

The container runs as a non-root user. Weights go to one volume; the database and calibration go to the other. Keep the restart policy: on an error it cannot recover from, such as a full disk, the server sends an alert and exits so that something can start it again.

## API

| Route | Key | |
| --- | --- | --- |
| `POST /v1/images` | `API_KEY` | Takes `prompt` (up to 1000 characters) and an optional `seed` |
| `GET /v1/releases` | `API_KEY` | All releases and the one serving now |
| `POST /admin/releases/{id}/promote` | `ADMIN_KEY` | Body `{"skip_gate": false}` |
| `POST /admin/rollback` | `ADMIN_KEY` | Drops the current candidate |
| `GET /admin/events` | `ADMIN_KEY` | Last 100 events |
| `GET /healthz`, `/readyz`, `/metrics` | none | Liveness, readiness, Prometheus |

Image size and step count belong to the release, so clients cannot set them. That keeps latency comparable between releases.

| Status | `code` | Meaning |
| --- | --- | --- |
| 401 | `unauthorized` | Missing or wrong key |
| 409 | `conflict` | Promotion or rollback is not possible right now; `reason` says why |
| 422 | `output_blocked` | The safety filter blocked the image |
| 429 | `queue_full` | Try again after `Retry-After` seconds |
| 500 | `generation_failed` | Generation error, out of memory or a blank image |
| 503 | `safety_unavailable` | The safety filter failed, so no image is returned |
| 504 | `timeout` | Generation took longer than `TIMEOUT_S` |

An invalid request body also returns 422, with FastAPI's usual error details.

## Settings

All settings are environment variables.

| Variable | Default | |
| --- | --- | --- |
| `API_KEY`, `ADMIN_KEY` | required | Must differ |
| `PLACEMENT` | `gpu` | `offload` saves GPU memory and costs time |
| `DB_PATH` | `imagewarden.db` | SQLite file |
| `QUEUE_SIZE` | `8` | Waiting requests before a 429 |
| `TIMEOUT_S` | `60` | Limit for one generation |
| `MIN_PROBATION_S` | `600` | Shortest probation |
| `NSFW_THRESHOLD` | `0.5` | Block at or above this probability |
| `ALERT_WEBHOOK_URL` | unset | Receives alerts as `{"text": "..."}` |

## How quality is judged

Stable and candidate render the same [60 prompts](golden/prompts.jsonl) with the same seeds, and every image gets two scores. The first is how well it matches its prompt, measured with SigLIP 2. The second is sharpness, measured as the log variance of the Laplacian. Comparing prompt by prompt removes most of the noise that comes from some prompts being harder than others.

A bootstrap over those 60 differences gives a range for the average change. If the whole range is below the allowed margin, the release is worse. If the whole range is above it, quality held up. Anything else is inconclusive, and at the end of probation that counts as a failure.

The margin comes from calibration. Stable is rendered twice with different seeds, and the margin is 3.3 standard errors of the difference between the two runs. At that size, a release that is really no different should pass each score about 95% of the time. Calibration then checks that it can recognise a release you know is bad. If it cannot, it exits with an error. In that case look at the scores in `calibration.json`, and leave the margins alone.

Neither score notices a sixth finger. Sharpness can also be fooled by noise. And with only 20 prompts the gate catches large drops, which is the reason probation exists.

Scores are compared only if they were measured under the same conditions: GPU model, placement, library versions, scoring models and prompt set. Upgrade torch, diffusers or transformers and you have to calibrate again. Stable is also scored again at every start and once a day. The same weights and seeds should give nearly the same images, so a drop there points to a driver, library or hardware change.

## Safety

Every image goes through an [NSFW classifier](https://huggingface.co/Falconsai/nsfw_image_detection) before it leaves the server. If the classifier says no, or crashes, the client gets no image. Blocked images are never saved, and the log keeps a hash of the prompt instead of its text.

None of the 60 harmless test prompts was blocked during calibration. I have not measured how much unsafe content gets through.

The classifier only answers one question: is this NSFW? It was not built to catch violence, hate, impersonation of real people or child sexual abuse material, and imagewarden does not check prompts at all. **Do not expose this service to the public as it is.** The [FLUX.2 klein model card](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) recommends filtering both inputs and outputs and lists uses that are out of scope.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| Rolled back for `errors` | Read the exception in the log. If it is out of memory, try `PLACEMENT=offload` or a smaller image size in a new release. |
| Rolled back for `latency` | Check whether something else is using the GPU. If the release is meant to be slower, raise `max_latency_ratio` in a new release. |
| Rolled back for `quality` | Compare the images for the prompts that lost the most. |
| Promotion returns 409 | Another candidate is active, or calibration is missing or out of date. |
| `worker_stopped` alert | Look for a traceback in the log, then check the disk and the database file. |
| `stable_regression` alert | Find out what changed on the machine. If the change was intended, calibrate again. |
| Many `safety_unavailable` errors | The classifier is failing. Alerts arrive for the first failure and then for every twentieth. |

## Limits

- One process, one GPU. A second worker would load the model a second time and keep its own queue.
- The queue is in memory, so waiting requests are lost when the process restarts.
- Switching between different models needs enough RAM to keep the old one ready.
- I have not run the Docker image on a GPU yet. `PLACEMENT=offload` passes the GPU test, but the scenarios above all used `gpu`.
- There is no web UI, image-to-image, LoRA, multi-GPU support or Kubernetes setup.

## Licence

The code is [Apache-2.0](LICENSE), and so are [FLUX.2 klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B), [the NSFW classifier](https://huggingface.co/Falconsai/nsfw_image_detection) and [SigLIP 2](https://huggingface.co/google/siglip2-base-patch16-224) according to their model cards. The test prompts are [CC0](golden/LICENSE.md).
