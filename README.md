# MATH-60231A-HW4

# MATH 60231 – Homework 4: Code

## Files

| File | Contents |
| --- | --- |
| `Problem 1.ipynb` | Problem 1 (a)–(c): data download, descriptive statistics and graphs, two-pass asset pricing model and J-test |
| `Problem 2.ipynb` | Problem 2 (a)–(d): Student-t log-likelihood, likelihood ratio test, profile likelihood and interpretation checks |
| `factors.csv` | The six monthly factors (January 1980 – December 2021), saved by `Problem 1.ipynb` and read by `Problem 2.ipynb` |
| `portfolios.csv`| The 17 industry excess returns (January 1980 – December 2021), saved by `Problem 1.ipynb` as a snapshot for exact reproduction |

## Requirements

- Python 3 (we ran the notebooks with Python 3.14.2)
- Packages: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`
- Internet access for `Problem 1.ipynb`, which downloads the data from Prof. Ken French's Data Library. `Problem 2.ipynb` needs no internet: it reads the submitted `factors.csv`.

## How to run

1. Keep all files in the same folder.
2. Open `Problem 1.ipynb` and run all cells (Kernel → Restart & Run All). It downloads the Fama–French five factors, the momentum factor and the 17 industry portfolios, and saves the factors to `factors.csv` and the industry returns to `portfolios.csv`.
3. Open `Problem 2.ipynb` and run all cells. It reads `factors.csv`, so Problem 2 uses exactly the same data as Problem 1.

**Note on data revisions.** Prof. French occasionally revises historical data. Re-running `Problem 1.ipynb` downloads the current files and overwrites `factors.csv` and `portfolios.csv`, so keep a copy of the submitted files before re-running. If the data have been revised since our run in November 2026, results may differ slightly from the write-up. Running `Problem 2.ipynb` on the submitted `factors.csv`, without re-running Problem 1, reproduces our Problem 2 results exactly. The submitted `portfolios.csv` is a snapshot of the industry returns used in our run, so Problem 1 results can be checked exactly against it.

## Where each question is answered

| Question | Code | Notebook section |
| --- | --- | --- |
| 1(a) | `Q1_KenFrenchData()`, first rows and descriptive statistics | `Problem 1.ipynb`, (a) |
| 1(b) | Time-series plots, correlation heatmap, VIF table; beta collinearity table | `Problem 1.ipynb`, (b) and "(b) continued" |
| 1(c) | `Q1_AssetPricingModel(Factors, Assets, Traded)`, called with `Traded=True` and `Traded=False`, followed by validation checks | `Problem 1.ipynb`, (c) |
| 1(d) | Interpretation of the outputs from 1(c) | Write-up |
| 2(a) | `Q2_OLSStudentT(df, dof)` (helper `Q2_OLS`), residual diagnostics | `Problem 2.ipynb`, (a) |
| 2(b) | `Q2_LRTest(df, dof)`, OLS coefficients, LR decomposition | `Problem 2.ipynb`, (b) |
| 2(c) | `Q2_ProfileLikelihood(df)` and its plot | `Problem 2.ipynb`, (c) |
| 2(d) | MLE of the degrees of freedom and its indicative 95% confidence set, candidate comparison, robustness to the σ̂ divisor, normality and Ljung–Box tests | `Problem 2.ipynb`, (d) |
| 3 | No code required | Write-up (report) |

## Implementation notes

- **`Q1_AssetPricingModel()`** returns the six objects in the order the assignment specifies. Its heteroskedasticity-robust standard errors for the risk premia account for the first-pass estimation of the betas. The J-test has N degrees of freedom when `Traded=True` and N − K when `Traded=False`.
- **`Q2_OLSStudentT()`** estimates σ̂ with divisor T (the Gaussian maximum likelihood estimator, not the unbiased T − k). The log-likelihood includes the −T·log σ̂ term from the change of variables, so models with different residual variances can be compared in the LR test.
- **`Q2_ProfileLikelihood()`** evaluates the log-likelihood at dof = e^(j/12) for j = 0, …, 50 and returns the 51 × 2 array of (dof, llf).

## External resources

We used Claude (Opus 5.5, Anthropic), an AI assistant, between 26 and 29 November 2026 to help write and test the Python code for the problems, and to draft and edit the interpretation in the write-up.