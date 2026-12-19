# Exercise 2: Battery Cycle Life Prediction from the First Cycles

**Goal:** predict how many cycles a lithium-ion cell will last using only its first 100 cycles, and find out whether fewer are enough.

**Result:** a linear model with a single voltage feature predicts cycle life with about 13 % error, against 41 % for always predicting the average. Non-linear models reach about 11–12 %, and 60 cycles work as well as 100.

## Contents

| Path | Contents |
|---|---|
| [exercise2.ipynb](exercise2.ipynb) | Full analysis: cleaning, features, models, early prediction and figures |
| [intro/](intro/) | Project documentation (no files added yet) |
| [datasets/](datasets/) | Input data (not included, see below) |
| [outputs/](outputs/) | Generated tables, with the figures in `outputs/figures/` |
| [presentation/](presentation/) | Final slides |

## Data

The notebook needs two course files, which are not in the repository. Place them in `datasets/`:

| File | Contents |
|---|---|
| `Dataset.xlsx` | One row per cell and cycle: capacity (`Qd`, `Qc`), energy (`Ed`, `Ec`), resistance (`R_dc`) and temperature (`T_min`, `T_avg`, `T_max`) |
| `Targets.xlsx` | Cycle life of each cell |

They describe 139 LFP/graphite cells tested at 30 °C with different fast-charging policies. Cycle life ranges from 158 to 2,237 cycles.

## Approach

1. **Cleaning.** Only cycles 1 to N are kept (N = 100 for the main results). Cycle 0 is dropped because it is not a normal cycle. Zero resistance readings and isolated spikes are repaired. The data are cut at N before any other cleaning, so later cycles cannot influence the result.
2. **Features.** Each cell becomes one row of 45 features: capacity (11), voltage (15), efficiency (6), resistance (6) and temperature (7). There are no voltage curves in the data, so the mean voltage is calculated as energy / capacity.
3. **Target.** The models predict log10(cycle life), because the distribution is very skewed. Errors are reported in cycles and in percent.
4. **Splits by group.** Cells that share the number in their ID have similar lifetimes. Whole groups go either to train or to test; otherwise the model could recognise relatives of its training cells. A random split is run only for comparison.
5. **Models.** A baseline that predicts the average, a one-feature linear regression, three elastic nets with growing feature sets, and four non-linear models: random forest, gradient boosting, support vector regression and a small neural network.
6. **Evaluation.** Every model is tested on 20 repeated splits. Scaling, feature choice and tuning use the training cells only.
7. **Early prediction.** The whole pipeline is repeated with cut-offs from 10 to 100 cycles on the same splits.

## Results

Mean and standard deviation over 20 group-aware splits, using cycles 1 to 100:

| Model | Mean percentage error | RMSE (cycles) |
|---|---|---|
| Baseline: average life | 41.1 ± 5.7 % | 322 |
| Capacity only | 23.3 ± 5.6 % | 236 |
| Single best feature | 13.2 ± 2.7 % | 148 |
| Capacity + voltage + efficiency | 13.1 ± 2.5 % | 160 |
| Full elastic net (45 features) | 13.7 ± 3.1 % | 162 |
| Random forest | 11.8 ± 2.7 % | 148 |
| **Gradient boosting** | **11.1 ± 2.1 %** | 146 |
| SVR | 11.8 ± 3.6 % | 137 |
| Neural network | 11.4 ± 3.3 % | 140 |

- **Voltage drift carries the signal.** Most cells have lost no capacity by cycle 100, but cells whose charge voltage rises early die sooner.
- **Non-linear models add about 2 points.** The gain is consistent but small compared with the spread between splits.
- **60 cycles are enough.** The capacity + voltage + efficiency model reaches 12.7 % error with 60 cycles and 15.4 % with 30.

![Test error against the number of cycles used](outputs/figures/fig5_early_prediction.png)

![Linear against non-linear models](outputs/figures/fig6_nonlinear_models.png)

## Limitations

- Results depend on the split: the RMSE varies by about 80 cycles between splits.
- Very short-lived and very long-lived cells are rare.
- The data cover one cell chemistry and one test temperature, so the models may not transfer to other cells.
- Grouping cells by their ID is our assumption.
- The charging policy is not a column in the data, so its effect remains an open question.

## How to run

1. Install the packages as described in the [main README](../README.md#getting-started).
2. Place the two data files in `datasets/`.
3. Open `exercise2.ipynb` and run all cells. The results are written to `outputs/`.

With the default settings, the early-prediction study takes about 30 minutes and the non-linear models about 15. Set `RUN_EARLY_PREDICTION` or `RUN_NONLINEAR` to `False` in the setup cell to skip them and use the stored tables.

The notebook is stored without cell outputs. `outputs/` currently holds only the summary tables and figures of the early-prediction and non-linear studies; a full run creates the rest.

## References

- Severson et al. (2019). *Data-driven prediction of battery cycle life before capacity degradation.* Nature Energy.
- Attia et al. (2020). *Closed-loop optimization of fast-charging protocols for batteries with machine learning.* Nature.
