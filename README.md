# Multiple Linear Regression Diagnostics

What do you do when a regression model looks significant but breaks its own assumptions? This project fits a multiple linear regression on 260 observations, checks the classical assumptions, and uses the results of those checks to build a better model.

It was completed as a course project for a university Regression course.

## Dataset

`project_regression_diagnostics_data.csv` has 260 rows.

| Column | Description |
|---|---|
| `time` | Observation index |
| `y` | Response variable |
| `x1`–`x5` | Numeric predictors |

## What the notebook covers

1. **Exploratory analysis** of the response and the predictors
2. **Baseline model:** `y ~ x1 + x2 + x3 + x4 + x5`
3. **ANOVA** for the contribution of each predictor
4. **Linear contrasts:** three hypotheses about combinations of coefficients
5. **Diagnostics:** independence, normality, multicollinearity, constant variance, outliers and influential points
6. **Improved model:** 10 influential points (Cook's D > 4/n) removed and the interaction `x3:x5` added
7. **Model selection:** forward, backward and stepwise, at the 5% level

## Results

The first row uses all the data. The other three use the same 250 observations, so only those three can be compared by AIC and BIC.

| Model | n | R² | Adj. R² | AIC | BIC | RMSE |
|---|---|---|---|---|---|---|
| Baseline, all data | 260 | 0.348 | 0.335 | 1151.8 | 1173.2 | 2.166 |
| Baseline, filtered data | 250 | 0.485 | 0.474 | 953.2 | 974.3 | 1.589 |
| Improved (with `x3:x5`) | 250 | 0.633 | 0.624 | 870.7 | 895.4 | 1.342 |
| Selected (without `x4`) | 250 | 0.632 | 0.625 | 868.9 | 890.0 | 1.343 |

- **The interaction matters.** On the same observations, adding `x3:x5` lowers the RMSE by about 16%.
- **`x4` is not needed.** It is not significant in either model (p = 0.70 and p = 0.72), and all three selection methods leave it out.
- **Final model:** `y ~ x1 + x2 + x3 + x5 + x3:x5`

## Limitations

- The 10 influential points were removed because of their Cook's distance, not because of a known measurement error. The main conclusions are the same when they are kept: with all 260 observations, `x3:x5` is still highly significant (0.862 vs. 0.830) and `x4` is still not significant (p = 0.595).
- The residuals are still autocorrelated in the improved model (Durbin–Watson = 1.355, Breusch–Godfrey p < 0.001). The conclusions stay the same with Newey–West standard errors, but a time series error structure would be a better fit.
- `x1` and `x2` are correlated with each other (VIF ≈ 7.3), so their separate effects are estimated less precisely.
- The terms were selected and tested on the same data, so the final p-values should be read with some caution.

## Files

| File | Content |
|---|---|
| `regression_diagnostics.ipynb` | Full analysis with code, plots and comments |
| `project_regression_diagnostics_data.csv` | Dataset |
| `outputs/` | Result tables as CSV files (ANOVA, contrasts, VIF, flagged points, model comparison and selection) |
| `report_en.pdf` | Written report |

## How to run

```bash
pip install numpy pandas matplotlib scipy statsmodels notebook
jupyter notebook regression_diagnostics.ipynb
```

Keep the CSV file in the same folder as the notebook, then choose **Run All**. The tables in `outputs/` are written again on each run.
