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

## Results (MAE in MPa, lower is better)
| Model | Training | 5-fold CV | Test |
|---|---|---|---|
| Mean baseline | 12.9 | - | - |
| Linear regression | 7.9 | 8.1 | 8.9 |

## Limitations
- The same mix at different ages can appear in both train and test, so scores may be optimistic.
- I checked the test score early, before comparing other models.
- One dataset only; not suitable for real structural design.

## Next steps
EDA plots, `log(age)` feature, lasso and tree-based models, group-based split and error analysis.