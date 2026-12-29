# TRAJ_Social_SocialImplicit

**PAI-SG Phase 11 `Social-Implicit` - S-verification FAILED - challengers welcome**

> Trained and tested on KITTI labels (CC BY-NC-SA 3.0): **non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| Social-Implicit | `prediction.trajectory_forecast` | supervised | from_scratch, S budget | fail(not_converging) | 0.130 | 0 / 5 |

## Method

Speed zones with small local/global cells trained by implicit maximum likelihood; the mean of 20 samples is scored. Reference: constant velocity. The loss in the table is the training ADE in metres.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Mohamed et al., Social-Implicit: Rethinking trajectory prediction evaluation and the effectiveness of implicit maximum likelihood estimation, ECCV 2022

## Results

Data: KITTI tracking training labels (label_02 + oxts), world frame, 5 Hz, observe 1.4 s, predict 2.4 s; split by sequence (test 0001 0006 0008 0010 0013 0016 0018); scored agents moved >= 0.5 m while observed.

Value: skill = 1 - ADE / ADE of constant velocity (one prediction per agent; higher is better, 0 = no gain).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `tr_socialimplicit` | 0.130 | 0.000 | 0.000 | 0.718 -> 0.580 | fail(not_converging) |
| 778 | `tr_socialimplicit_s778` | 0.117 | 0.000 | 0.000 | 0.703 -> 0.585 | fail(not_converging) |
| 779 | `tr_socialimplicit_s779` | 0.142 | 0.000 | 0.000 | 0.720 -> 0.581 | fail(not_converging) |
| 780 | `tr_socialimplicit_s780` | 0.122 | 0.000 | 0.000 | 0.711 -> 0.585 | fail(not_converging) |
| 781 | `tr_socialimplicit_s781` | 0.090 | 0.000 | 0.000 | 0.700 -> 0.599 | fail(not_converging) |

All 5 finished seeds: mean 0.120, range 0.090 - 0.142 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| windows_train | 842 |
| windows_test | 331 |
| agents_test | 933 |
| ade_constant_velocity | 0.6354 |
| ade_standing | 7.8572 |
| fde_constant_velocity | 1.4456 |
| params | 43744 |
| ade | 0.5527 |
| fde | 1.2496 |
| train_min | 0.5 |
| peak_vram_gb | 0.13 |

</details>

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`tr_socialimplicit`): fail(not_converging) - last10/first10=0.808 > 0.8
- seed 778 (`tr_socialimplicit_s778`): fail(not_converging) - last10/first10=0.833 > 0.8
- seed 779 (`tr_socialimplicit_s779`): fail(not_converging) - last10/first10=0.806 > 0.8
- seed 780 (`tr_socialimplicit_s780`): fail(not_converging) - last10/first10=0.823 > 0.8
- seed 781 (`tr_socialimplicit_s781`): fail(not_converging) - last10/first10=0.856 > 0.8

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `tr_socialimplicit_model.pth` (0.2 MB), SHA-256 `e3ad15e01daf6cd35ee699a2e19c39396ea8075de334a3a96b646bedbd761d55`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_traj.py --model socialimplicit --name tr_socialimplicit
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
