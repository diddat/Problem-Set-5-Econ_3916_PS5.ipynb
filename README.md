# Problem-Set-5-Econ_3916_PS5.ipynb

# Problem Set 5 — Credit Default Model Review (ECON 3916)

**Notebook:** `Econ_3916_PS5.ipynb`

## Summary
Simulated 6,000 loan applications (~7% default rate) with five real risk features and four pure-noise features, then evaluated a vendor-style "93% accurate" claim.

- **Null baseline:** predicting "no default" for everyone scores 93.1% accuracy, so the vendor's number proves nothing on its own.
- **Models:** logistic, LASSO, Ridge and a random forest. LASSO zeroed 3 of 4 noise features and kept all 5 real ones. The random forest did not beat the penalised logistic model (McNemar exact test, p ≈ 0.38).
- **Metrics:** ROC AUC 0.78 and PR AUC 0.24 (vs 0.07 by chance) for the LASSO model.
- **Cost-optimal threshold:** about 0.13 instead of 0.5, assuming a default loses 60% of principal and a wrongful decline costs 8% of principal + $500. This cuts expected loss from about $985 to $747 per application.
- **Calibration:** the model is well calibrated (Brier ≈ 0.058); Platt scaling leaves the threshold unchanged, so it is valid.

## Recommendation to the Head of Risk
Do not sign on the vendor's accuracy claim. Use a decline threshold of about 0.13, set by the rule threshold = cost of wrongful decline ÷ (cost of wrongful decline + cost of default). Require any vendor to report PR AUC, a calibration plot, and expected cost at our threshold on our own holdout data. The answer would change if loss-given-default is much lower (e.g. 20%), which pushes the optimal threshold to about 0.3.
