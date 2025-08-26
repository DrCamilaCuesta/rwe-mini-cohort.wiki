# Methodology — Cohort & Logistic Regression

## Study Design (Simulated)
We simulate a cross-sectional cohort with:
- **Exposure**: binary drug exposure (exposed vs not exposed).
- **Outcome**: binary clinical event (e.g., hospitalization).
- **Covariates**: age (continuous), comorbidity (binary), and an **interaction** term (exposed × comorbidity).

## Model
We fit a **logistic regression**:
```
logit(P(outcome=1)) = β0 + β1*exposed + β2*age + β3*comorbidity + β4*(exposed×comorbidity)
```
We report **Odds Ratios (OR = exp(β))** with **95% Confidence Intervals** from **statsmodels**.

## Discrimination
We compute **ROC AUC** using scikit-learn to assess model predictive performance.

## Interpretation
- **OR > 1** suggests higher odds of the outcome as the predictor increases (holding others fixed).
- The **interaction** captures effect modification by comorbidity on exposure.

## Caveats
- No time-to-event or censoring (not a survival analysis).
- No propensity scores / matching / weighting (kept simple for clarity).
- Synthetic data only — illustrative, not inferential.
