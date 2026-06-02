# Ridge Regression (L2 Regularization)

L2-regularized linear regression on the concrete compressive strength dataset, using the same 8-feature setup as the linear regression project.

## Why Ridge

The concrete dataset has correlated features — cement, blast_furnace_slag, and fly_ash all relate to strength through overlapping chemical mechanisms. When predictors are correlated, OLS coefficient estimates can become large and unstable: small changes in the data cause large swings in the coefficients. Ridge regression adds a penalty term (α × sum of squared coefficients) to the loss function, which shrinks coefficients toward zero and reduces this instability.

The key hyperparameter is α. At α = 0 you get plain OLS. As α increases, the coefficients shrink progressively, and at very high α the model becomes too constrained to fit the data well (underfitting). The optimal α sits somewhere in between.

## Results

| Model | MSE | R² |
|-------|-----|----|
| OLS (α = 0) | 95.97 | 0.628 |
| Ridge (α = 1, best) | 95.97 | 0.628 |
| Ridge (α = 1000) | 148.04 | 0.425 |

At α = 1, Ridge barely differs from OLS on this dataset — which tells you multicollinearity isn't severe enough here to cause real instability. The more telling result is at α = 1000: cement's coefficient drops from 12.79 to 3.39, and fly_ash flips sign entirely. That's over-regularization distorting the model, not improving it.

![Performance vs alpha](output/RidgeRegression_ridge_performance_vs_alpha.png)

The curve is flat at low α then degrades. The optimal point is early, consistent with the low multicollinearity finding.

![1D PCA projection comparing OLS and Ridge fits](output/RidgeRegression_pca_1d_regression_comparison.png)
