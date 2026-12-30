# FEAT_Dense_PDCNet

**PAI-SG Phase 11 `PDC-Net` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| PDC-Net | `representation.local_feature_matching` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.996 | 5 / 5 |

## Method

GLU-Net layout with a two-component Laplace mixture as probabilistic flow. The loss in the table is the end-point error in pixels. Reference: assuming no motion; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Truong et al., Learning accurate dense correspondences and when to trust them, CVPR 2021

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: share of co-visible points with a flow error of at most 3 px.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_pdcnet` | 0.996 | 0.044 | 0.244 | 7.816 -> 0.537 | pass |
| 778 | `fm_pdcnet_s778` | 0.995 | 0.044 | 0.244 | 8.133 -> 0.550 | pass |
| 779 | `fm_pdcnet_s779` | 0.993 | 0.044 | 0.244 | 8.063 -> 0.729 | pass |
| 780 | `fm_pdcnet_s780` | 0.996 | 0.044 | 0.244 | 7.387 -> 0.523 | pass |
| 781 | `fm_pdcnet_s781` | 0.994 | 0.044 | 0.244 | 8.009 -> 0.603 | pass |

All 5 finished seeds: mean 0.995, range 0.993 - 0.996 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1458185 |
| bs | 8 |
| simple_reference | 0.0438 |
| train_min | 7.8 |
| peak_vram_gb | 1.32 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_pdcnet_model.pth` (5.9 MB), SHA-256 `815db037a749d368261b6b3408e51ec18391df15828922bc62794cec91532e55`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model pdcnet --name fm_pdcnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
