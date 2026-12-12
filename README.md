# Concrete Compressive Strength Prediction

## Goal
Predict the compressive strength of concrete (MPa) from its mix ingredients and age.

## Data
[UCI Concrete Compressive Strength](https://archive.ics.uci.edu/dataset/165/concrete): 1030 rows, 8 inputs and 1 target.
I found no missing values and removed 25 duplicate rows (assumed to be repeated entries), leaving 1005.
To run the notebook, download `Concrete_Data.xls` and place it in the same folder.

## Method
- 80/20 random train/test split (`random_state=42`)
- Baseline: predict the mean training strength
- Linear regression, with 5-fold cross-validation on the training data (features scaled inside a pipeline)

## Results (MAE in MPa; lower is better)

| Model | Training MAE | 5-fold CV MAE | Test MAE |
|---|---:|---:|---:|
| Mean baseline | 12.94 | — | — |
| Linear regression | 7.96 | 8.10 | 8.90 |
| Lasso (`alpha=0.001`) | — | 8.10 | — |

Lasso was evaluated with 5-fold cross-validation on the training data using standardized features. The tested alpha values produced these mean CV MAEs:

| Lasso alpha | 5-fold CV MAE |
|---:|---:|
| 0.001 | 8.101 |
| 0.01 | 8.109 |
| 0.1 | 8.148 |
| 1.0 | 8.729 |

| Linear regression with `log1p(age)` | — | 5.43 | — |

The best Lasso result is effectively tied with linear regression in cross-validation, so it has not shown a clear improvement. Lasso was not evaluated on the test set.

## Limitations

- This is a small dataset from one experimental source, so the results may not generalize to all concrete mixes.
- Samples with the same ingredient mix at different ages may appear in both the training and test sets. This can make the test score optimistic when predicting strength for a completely new mix design.
- I inspected the test score before finishing model comparisons. Treat the reported test MAE as exploratory; a fresh holdout should be used for a final performance estimate.
- This project is for learning and is not suitable for structural design or construction decisions.

## Next steps

- Add plots for feature distributions, relationships with strength, and feature correlations.
- Compare a log-transformed age feature and tree-based regression models using cross-validation.
- Use a group-based split by ingredient mix to evaluate performance on unseen mix designs.
- Analyze prediction errors by concrete age and strength range.
- Add a `requirements.txt` file and clear instructions for running the notebook.