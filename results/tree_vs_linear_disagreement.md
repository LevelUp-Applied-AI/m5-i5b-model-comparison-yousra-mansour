# Tree vs. Linear Disagreement Analysis

## Sample Details

- **Test-set index:** 4060
- **True label:** 0
- **RF predicted P(churn=1):** 0.5998
- **LR predicted P(churn=1):** 0.1700
- **Probability difference:** 0.4299

## Feature Values

- **tenure:** 36.0
- **monthly_charges:** 20.0
- **total_charges:** 1077.33
- **num_support_calls:** 2.0
- **senior_citizen:** 0.0
- **has_partner:** 0.0
- **has_dependents:** 0.0
- **contract_months:** 1.0

## Structural Explanation

This customer is on a month-to-month contract (`contract_months=1`) with no partner, no dependents, low monthly charges ($20), and 2 support calls — a combination the random forest learned to treat as elevated churn risk through joint split conditions (e.g., `contract_months=1 AND num_support_calls > 0 AND has_partner=0`). The logistic regression assigns a strong negative weight to low `monthly_charges` (low cost → satisfied customer) and combines all feature weights additively, producing P=0.17 because the low-spend signal dominates. The tree captures the non-monotonic interaction where low spending combined with a flexible contract and social isolation indicates churn risk rather than loyalty — a pattern invisible to a linear model's per-feature coefficient structure.
