# Exercise 1: Battery Quality Classification from Formation Data

**Goal:** predict whether a lithium-ion cell will have a long (`good`) or short (`bad`) cycle life using only the measurements recorded during its formation process.

**Result:** a k-nearest-neighbours model on three features reaches about 80 % accuracy. It does not beat the simple rule "fast formation → good" (93–95 %), because the formation protocol almost determines the label in this dataset.

## Contents

| Path | Contents |
|---|---|
| [exercise1.ipynb](exercise1.ipynb) | Full analysis: exploration, labels, features, selection, model and evaluation |
| [intro/](intro/) | Exercise statement, [detailed project summary](intro/project_summary.md) and [step-by-step plan](intro/plan_by_steps.md) |
| [datasets/](datasets/) | Input data |
| [outputs/](outputs/) | Generated tables, with the figures in `outputs/figures/` |
| [presentation/](presentation/) | Final slides; `archive/` keeps an earlier version with older results |

## Data

| File | Contents |
|---|---|
| `Dataset.xlsx` | Formation time series of 40 cells (86,222 rows): time, current, voltage, charge and energy |
| `CycleOfLife.xlsx` | Cycle life of each cell, between 221 and 483 cycles |

The cells were formed with two different protocols. The dataset has no protocol column, so we infer it from the maximum current:

| | `baseline` | `fast` |
|---|---|---|
| Cells | 1–20 | 21–40 |
| Maximum current | 0.28 A (≈ C/10) | 2.8 A (≈ 1C) |
| Mean cycle life | 330 cycles | 415 cycles |

## Approach

1. **Labels.** The 45 % of cells with the shortest life are `bad` and the 45 % with the longest are `good`. The middle 10 % are excluded, which leaves 36 labelled cells.
2. **Features.** Each cell becomes one row of 49 features: capacity and efficiency, charge/discharge asymmetry, signal statistics, time in voltage windows, relaxation and differential capacity (dQ/dV). They come only from the first charge and the diagnostic cycle, the parts that can be compared between protocols.
3. **Removing protocol shortcuts.** 17 of the 18 `good` cells are `fast` and 17 of the 18 `bad` cells are `baseline`. A model could score well just by recognising the protocol, so the 14 features that reveal it most clearly are excluded.
4. **Feature selection.** We keep features related to cycle life *within* each protocol, with the same sign in both and without redundancy. Three remain:

   | Feature | Meaning |
   |---|---|
   | `diff_dis_shoulder_3.8V` | dQ/dV at 3.8 V in the slow diagnostic discharge |
   | `vtime_diagdis_3.8_4.0` | Time the diagnostic discharge spends between 4.0 and 3.8 V |
   | `cap_CE_form` | Formation efficiency: the missing part is lithium lost during formation |

5. **Model.** Standard scaling followed by k-nearest neighbours, the model used in the reference paper. Cross-validation on the training cells selects k = 11.
6. **Evaluation.** Repeated 5-fold cross-validation, a test set of 8 cells, and 500 random subsamples of 4 test cells. The rule "fast → good" is the reference to beat.

## Results

| Accuracy | Cross-validation | Test (8 cells) | Repeated subsampling |
|---|---|---|---|
| Rule "fast → good" | 93.3 % | 100 % | 94.8 % |
| **kNN, 3 features, k = 11** | 79.4 % | 100 % | 80.2 % |

- **The test set alone cannot separate the two.** It contains no cell that contradicts its protocol, so the repeated subsampling is the more reliable estimate.
- **There is signal beyond the protocol, but it is weak.** Cells that lose less lithium in formation and deliver more charge between 4.0 and 3.8 V tend to live longer.
- **The two exceptions are never recognised.** Cells 3 and 22 contradict their protocol, and both the model and the rule always misclassify them.

![Share of wrong predictions per cell in the repeated subsampling](outputs/figures/7_3_per_cell_errors.png)

## Limitations

- The dataset is small: 36 labelled cells from a single batch.
- The three features were selected using all 40 cells, so the model's accuracy is somewhat optimistic.
- The ageing temperature is unknown and could be mixed up with the protocol.

## How to run

Install the packages as described in the [main README](../README.md#getting-started), open `exercise1.ipynb` and run all cells. The results are written to `outputs/`.

## Reference

Zou et al. (2024). *Machine learning for battery quality classification and lifetime prediction using formation data.* The paper is not included in the repository for copyright reasons.
