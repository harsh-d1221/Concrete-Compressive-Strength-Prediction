# Concrete Compressive Strength Prediction

## Goal
Predict the compressive strength of concrete (MPa) from its mix ingredients and age.

## Data
[UCI Concrete Compressive Strength](https://archive.ics.uci.edu/dataset/165/concrete): 1030 rows, 8 inputs and 1 target.
I found no missing values and removed 25 duplicate rows (assumed to be repeated entries), leaving 1005.

## Method
- 80/20 random train/test split (`random_state=42`)
- Baseline: predict the mean training strength
- Models: linear regression, Lasso, linear regression with log-transformed age, and random forest (default settings)
- 5-fold cross-validation (CV) on the training data, with random folds and with folds grouped by ingredient mix

## Results (MAE in MPa; lower is better)

| Model | Random 5-fold CV | Grouped 5-fold CV |
|---|---:|---:|
| Linear regression | 8.10 | 8.09 |
| Lasso (`alpha=0.001`) | 8.10 | — |
| Linear regression + log age | 5.43 | 5.45 |
| Random forest | 3.90 | 4.35 |

The log-age model uses `log1p(age)` for random folds and `log(age)` for grouped folds.

Mean baseline training MAE: 12.94. Linear regression: training MAE 7.96, test MAE 8.90.

## Findings
- Log-transforming age reduced the linear model's error by about a third.
- Random forest had the lowest CV error.
- Random forest error rose from 3.90 to 4.35 on unseen mixes, so random folds are optimistic for new mix designs.
- Lasso did not improve on linear regression. Larger `alpha` values increased the error.

## Limitations
- This is a small dataset, so the results may not generalize to all concrete mixes.
- The train/test split is random, so the same mix at different ages may appear in both.
- I looked at the test score before finishing model comparisons, so treat it as exploratory. Only linear regression was evaluated on the test set.
- This project is for learning and is not suitable for structural design or construction decisions.

## How to run
1. Download `Concrete_Data.xls` from the link above (if it is not already in the folder).
2. Run `pip install pandas numpy scikit-learn xlrd jupyter`.
3. Open `code.ipynb` and run all cells.

## Next steps
- Plot feature distributions and correlations.
- Tune the random forest using grouped CV.
- Analyze errors by concrete age and strength range.
- Add a `requirements.txt` file.