# PLAN_Driving_VAD

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI tracking sequences, one front camera |
| Verdict | **pass** - converged, better than the mean trajectory |
| Metric | val way point error in m, 0.5-2 s ahead (lower is better) = **0.749** (reference: chance / trivial baseline = 6.0349) |
| Training loss, first 10 % → last 10 % | 3.17678 → 0.84888 |
| Compute | 0.056 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

VAD (Jiang et al. 2023): vectorised agents with motion, an ego query that attends to the agents and the bird's-eye view, collision constraint. Workshop: no vectorised map; per step [0.179, 0.479, 0.899, 1.439], reference [2.417, 4.833, 7.244, 9.645]; with the images of other frames 0.7468; continuing the last 0.5 s 0.583 m (uses the measured speed); 4905 train / 813 val windows, 10000 steps, batch 6; peak VRAM 2.1 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/drive4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/drive4.py --model vad
python - <<'EOF'
import json; print(json.load(open("runs/drv4_vad/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
