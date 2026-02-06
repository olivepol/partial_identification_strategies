# Partial Identification with Manski (1990) and Yadlowsky et al. (2022)

## Overview

This project implements a **reproducible computational tutorial** on *partial identification* of the Average Treatment Effect (ATE) under unobserved confounding. We demonstrate:

1. **Manski (1990)**: Worst-case nonparametric bounds (assumption-light, typically wide)
2. **AIPW Double-Robust Estimator (Γ=1)**: Standard baseline assuming no hidden confounding
3. **Yadlowsky et al. (2022)**: **Γ-selection bias** model → tighter, sensitivity-parameterized bounds with cross-fitted augmented/orthogonal scores

## Key Features

✅ **Cross-Fitted Nuisance Models**: 5-fold cross-fitting prevents overfitting/leakage
✅ **Closed-Form Solutions**: For Bernoulli outcomes, θ(·) and ν(·) have analytic forms
✅ **Augmented Scores**: Implements the orthogonal score with normalization term ν(·)
✅ **Sensitivity Analysis**: Visualizes how bounds change with confounding strength Γ
✅ **Tipping Point Analysis**: Identifies the Γ value where conclusions would reverse
✅ **Reproducible Results**: Fixed random seeds (RANDOM_SEED=7)

## What We Compute

### Manski Bounds (Assumption-Free)
Worst-case bounds using only the support of the outcome Y ∈ [0,1]

### Yadlowsky Bounds (Γ-Sensitivity)
For each Γ ≥ 1:
- **Plug-in estimators**: Direct application of identification formulas
- **Augmented estimators**: Neyman-orthogonal scores with ν(·) normalization
- Uses pessimistic (θ with Γ) and optimistic (θ with Γ⁻¹) regressions

## Important Notes

### On the Γ-Selection Bias Model
- Γ = 1: No hidden confounding (standard AIPW)
- Γ > 1: Allows for Γ-fold odds ratio confounding
- Lower bound τ⁻(Γ) **decreases** as Γ increases (more pessimistic)
- Upper bound τ⁺(Γ) **increases** as Γ increases (more optimistic)

### On the Augmented Score
- Includes the **normalization term** ν(·) from Yadlowsky et al. (2022)
- For Bernoulli Y: ν(x) = Γ - (Γ - 1)p(x)
- Provides √n-consistent estimation under regularity conditions
- Neyman-orthogonal with respect to nuisance parameters

## Running the Analysis

```bash
# Install dependencies
pip install -r requirements.txt

# Open and run the Jupyter notebook
jupyter notebook sensitivity_analysis_notebook.ipynb
```

## Project Structure

```
project-oliver/
├── sensitivity_analysis_notebook.ipynb  # Main tutorial notebook
├── requirements.txt                     # Package dependencies
├── README.md                            # This file
└── figures/                             # Output plots
```
## Notebook Contents

1. **Data Simulation**: Generate binary outcomes with hidden confounder U
2. **Manski Bounds**: Compute assumption-free worst-case bounds
3. **Cross-Fitted Nuisance Models**: Estimate propensity scores and outcome regressions
4. **AIPW Baseline**: Standard doubly-robust estimator (Γ=1 reference)
5. **Yadlowsky Bounds**: Implement identification formulas and augmented scores
6. **Sensitivity Curve**: Plot bounds across Γ ∈ [1, 5] and identify tipping point
7. **Technical Notes**: Discussion of orthogonality, asymptotic properties, and extensions

## References

- **Manski, C. F. (1990)**. "Nonparametric Bounds on Treatment Effects." *American Economic Review*, 80(2), 319-323.
- **Yadlowsky, S., Namkoong, H., Basu, S., Duchi, J., & Tian, L. (2022)**. "Bounds on the conditional and average treatment effect with unobserved confounding factors." *Annals of Statistics*, 50(5), 2587-2615.
- **Chernozhukov, V., Chetverikov, D., Demirer, M., Duflo, E., Hansen, C., Newey, W., & Robins, J. (2018)**. "Double/debiased machine learning for treatment and structural parameters." *The Econometrics Journal*, 21(1), C1-C68.