# Weight Averaging Improves Knowledge Distillation under Domain Shift

Implementation of [Weight Averaging Improves Knowledge Distillation under Domain Shift](https://arxiv.org/abs/2309.11446) (ICCV 2023 OOD-CV Workshop).

Valeriy Berezovskiy and Nikita Morozov

[Workshop](https://www.ood-cv.org/2023/paper.html) · [Workshop paper (PDF)](https://github.com/eccv22-ood-workshop/eccv22-ood-workshop.github.io/blob/new/camera_ready/CameraReady%2054.pdf) · [arXiv](https://arxiv.org/abs/2309.11446) · [Experiment logs](https://wandb.ai/gegelyanec/dist-gen)

## Setup

Run the following commands from the repository root. The training script imports Transformers for DeiT support.

```bash
conda create -n dist python=3.10 pip -y
conda activate dist
python -m pip install -r requirements.txt transformers==4.31.0
```

For GPU training, check that the [PyTorch build](https://pytorch.org/get-started/locally/) supports your CUDA version.

## Data

Download the datasets you plan to use. The scripts require `curl` and `unzip`.

| Dataset | Download | Test domains |
| --- | --- | --- |
| PACS | `bash src/scripts/load_pacs.sh` | `art_painting`, `cartoon`, `photo`, `sketch` |
| Office-Home | `bash src/scripts/load_officehome.sh` | `Art`, `Clipart`, `Product`, `Real_World` |

## Training

The example below holds out the PACS photo domain. Set `wandb_entity` and `wandb_project` in the [configuration files](src/configs/pacs/swad/) to your Weights & Biases workspace, or run `export WANDB_MODE=offline` to log locally.

### Train the teacher

```bash
python src/scripts/train.py --device 0 --test photo \
  --config src/configs/pacs/swad/teacher_baseline_1.yaml
```

### Distill the teacher into the student

Use the same test domain for both runs. The student's `run_id_teacher` must match the teacher's `run_id` so the trainer can find the checkpoint in `saved/`.

```bash
python src/scripts/train.py --device 0 --test photo --dist \
  --config src/configs/pacs/swad/distillation_baseline_1.yaml
```

For the hard-label baseline, run the first command with [the student configuration](src/configs/pacs/swad/student_baseline_1.yaml). To evaluate multiple held-out domains in separate runs, pass them together, for example `--test photo cartoon`.

## Citation

```bibtex
@article{berezovskiy2023weight,
  title   = {Weight Averaging Improves Knowledge Distillation under Domain Shift},
  author  = {Berezovskiy, Valeriy and Morozov, Nikita},
  journal = {arXiv preprint arXiv:2309.11446},
  year    = {2023}
}
```

## Contact

[Valeriy Berezovskiy](mailto:vsberezovskiy@edu.hse.ru) · [Nikita Morozov](mailto:nvmorozov@hse.ru)
