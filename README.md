# Concrete Compressive Strength Prediction

A regression project exploring how to predict concrete compressive strength (MPa) from the mix ingredients and curing age.

## Dataset

The [UCI Concrete Compressive Strength dataset](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength) contains 1,030 samples, eight numerical input features, and one continuous target:

- Cement, blast furnace slag, fly ash, water
- Superplasticizer, coarse aggregate, fine aggregate
- Age in days
- Target: concrete compressive strength in MPa

The data had no missing values. I found and removed 25 exact duplicate rows, leaving 1,005 rows. I treated those exact duplicates as repeated records.

## Methods

- Inspected the data types, missing values, duplicate rows, and feature distributions.
- Compared a mean baseline, linear regression, and Lasso regression.
- Tested replacing `age` with its natural log, `ln(age)`.
- Compared linear regression and a Random Forest using five-fold `GroupKFold` cross-validation. Rows were grouped by ingredient amounts, excluding age, so the same mix at different ages stayed in one fold.

## Results

**MAE is in MPa; lower is better.**

### Earlier row-wise experiments — exploratory

| Model | Training MAE | Shuffled 5-fold CV MAE | Initial test MAE |
|---|---:|---:|---:|
| Mean baseline | 12.94 | — | — |
| Linear regression | 7.96 | 8.10 | 8.90 |
| Lasso, `alpha=0.001` | — | 8.10 | — |
| Lasso, `alpha=0.01` | — | 8.11 | — |
| Lasso, `alpha=0.1` | — | 8.15 | — |
| Lasso, `alpha=1.0` | — | 8.73 | — |

I inspected the initial test result while still comparing models, so I treat it as exploratory rather than a final performance estimate.

### Grouped five-fold cross-validation

| Model | Age feature | Mean group CV MAE |
|---|---|---:|
| Linear regression | Original age | 8.086 |
| Linear regression | `ln(age)` | 5.448 |
| Random Forest | Original age | 4.348 |

These grouped CV scores were calculated on the training partition. The folds kept rows with the same ingredient mix together. They are not final group-held-out test scores and should not be compared directly with the earlier shuffled-fold scores.

## Limitations

- This dataset comes from one experimental source, so results may not generalize to all concrete mixes.
- The initial random train/test split could place the same ingredient mix on both sides.
- A final evaluation on a separate group-held-out test set has not been reported.
- This is an educational project, not a tool for structural design or construction decisions.

## Next steps

- Create a group-based train/test split from the full cleaned dataset.
- Compare models with grouped cross-validation on the training portion.
- Evaluate the selected model once on the held-out group test set.
- Add plots and prediction-error analysis.

## Running the notebook

The repository includes `code.ipynb` and `Concrete_Data.xls`. Install the required packages, then open the notebook in Jupyter:

```bash
pip install pandas numpy scikit-learn xlrd jupyter
jupyter notebook code.ipynb
```