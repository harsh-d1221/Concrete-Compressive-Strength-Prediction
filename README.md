# Concrete Compressive Strength Prediction

A regression project exploring how concrete mix ingredients and curing age relate to compressive strength, and comparing models that predict strength in MPa.

## Dataset

The [UCI Concrete Compressive Strength dataset](https://archive.ics.uci.edu/dataset/165/concrete) contains 1,030 rows, eight numeric input features, and one continuous target: concrete compressive strength in MPa.

Inputs are cement, blast furnace slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate, and curing age in days. The data had no missing values. I removed 25 exact duplicate rows, leaving 1,005 rows.

## Exploratory analysis

- Most strength measurements are between 20 and 50 MPa, with fewer high-strength samples.
- Strength generally increases with curing age, although samples at the same age have a wide range of strengths.
- Cement had the strongest pairwise correlation with strength (0.49). Age and superplasticizer each had a correlation of 0.34, while water had a correlation of −0.27. These correlations describe associations and do not establish cause and effect.

The notebook includes a strength histogram, a strength-versus-age scatterplot with a logarithmic age axis, and a feature-correlation heatmap.

## Modeling and validation

I compared a mean baseline, linear regression, Lasso, linear regression with transformed age, and Random Forest. Model errors are measured with mean absolute error (MAE) in MPa; lower is better.

The notebook creates an 80/20 **row-wise** train/test split (`random_state=42`). Model comparisons use five-fold cross-validation on the training portion:

- **Random KFold** provides a row-wise comparison; rows for the same ingredient mix at different ages can appear in both training and validation folds.
- **GroupKFold** groups rows by the seven ingredient quantities, excluding age from the group definition. Rows for the same mix at different ages stay together in a fold. This estimates performance on mixes held out within the training portion.

### Cross-validation results

| Model | Random 5-fold CV MAE | Grouped 5-fold CV MAE |
|---|---:|---:|
| Linear regression | 8.10 | 8.09 |
| Lasso (`alpha=0.001`) | 8.10 | Not evaluated |
| Linear regression with log-transformed age | 5.43 | 5.45 |
| Random Forest | 3.90 | 4.35 |

The random-fold linear model used `log1p(age)`; the grouped-fold model used `log(age)`. The Random Forest used `random_state=42`. A grouped-CV parameter search selected the default Random Forest settings: 100 trees, no maximum depth, minimum leaf size 1, and all features considered at each split. Its best grouped-CV MAE remained 4.35 MPa.

## Final Random Forest and test result

The Random Forest was fit on all rows in the 80% training split using its default settings and `random_state=42`. It achieved a **test MAE of 3.44 MPa** on the 20% row-wise test split.

The same ingredient mix at different ages can occur in both the training and test rows, so this score may be optimistic for new mix designs. The grouped-CV MAE of 4.35 MPa is more relevant for that use. I had also inspected this test set with linear regression before completing model comparisons, so the test result is exploratory rather than a final performance estimate.

The mean baseline had a training MAE of 12.94. Linear regression had a training MAE of 7.96 and a row-wise test MAE of 8.90.

## Random Forest error analysis

Grouped out-of-fold predictions generally followed the actual-versus-predicted diagonal, but residuals spread out more at higher strengths. For samples above 60 MPa, MAE was 9.90 MPa and mean residual was +8.74 MPa, indicating underprediction on average in that band. Some individual errors were about 23 MPa.

At age 28 days, the grouped out-of-fold predictions covered 342 training rows, with MAE 4.15 MPa and mean residual −0.04 MPa. Age-28 samples appeared among the largest individual errors, but the model was not unusually biased for that age on average.

## Limitations

- This is a small dataset from one experimental source, so results may not generalize to all concrete mixes.
- The initial train/test split is row-wise, so the same mix at different ages could appear on both sides.
- Grouped cross-validation was used for comparisons and tuning within the training portion. There is not yet a separate group-based holdout result.
- This is a learning project and is not suitable for structural design or construction decisions.

## How to run

1. Clone the repository. `Concrete_Data.xls` is included in the project folder.
2. Install the dependencies:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn xlrd jupyter
   ```

3. Open `code.ipynb` and choose **Restart & Run All**.

## Possible future work

- Evaluate on a group-based holdout, keeping in mind that these rows have already been explored.
- Try a water-to-cement ratio feature and compare its effect using grouped cross-validation.