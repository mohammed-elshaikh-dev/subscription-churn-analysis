# Subscription Churn Analysis
## Interpretive Statistical Report
**Reporting date:** 24 December 2026

## Executive summary

The dataset contains **2,400 subscription records**. There are **223 cancellations (9.29%)** and **2,177 continuing subscriptions (90.71%)**. This report presents a descriptive and inferential analysis of cancellation patterns. It is not a churn-prediction system, and the reported associations do not establish causal effects.

In the full adjusted logistic model, monthly billing was associated with higher odds of cancellation than annual billing (OR 1.528; 95% CI 1.123–2.080). Business and Advanced plans had lower adjusted odds than the Basic plan (OR 0.671 and 0.628, respectively). Not attending onboarding was associated with higher odds (OR 1.670), but the timing of the onboarding field is undocumented; this must not be interpreted as proof that onboarding attendance prevents cancellation.

A broad sensitivity model excludes four variables with undocumented measurement timing: support tickets, monthly sessions, discount, and onboarding. The estimates for billing cycle and plan remain directionally similar and statistically distinguishable from an odds ratio of 1 in that model. This supports some robustness, but does not resolve all timing or data-provenance uncertainty.

**Recommended next step:** run a limited prospective test of an improved onboarding programme with a suitable comparison group. This is a testable operational hypothesis, not a causal conclusion from the current data.

## 1. Data and scope

The raw dataset contains 2,400 rows and 12 columns. The analysis frame adds a binary outcome and a diagnostic flag, producing 2,400 × 14 fields in memory. The processed CSV contains 2,400 rows and 13 columns.

The outcome is the recorded cancellation field, recoded as 1 for cancellation and 0 for continuation. The observed class distribution was retained rather than artificially rebalanced because the purpose is explanatory analysis.

The project follows the six-stage workflow: Ask, Prepare, Process, Analyze, Share, and Act. It uses descriptive comparisons, chi-square and Mann–Whitney tests, effect sizes, Holm adjustment, multivariable logistic regression, likelihood-ratio tests, and stratified bootstrap resampling.

### Preparation and modelling decisions

- The raw file is preserved; processing writes a separate processed dataset.
- Identifiers and subscription dates are not used as explanatory predictors.
- Months of tenure are excluded from the primary model because the field definition and measurement reference are unclear.
- Monthly price is not entered alongside plan because the two fields map perfectly to one another in this dataset.
- The diagnostic field `tenure_exceeds_elapsed_as_of_2025_11_28` is based on an assumed reference date. It is a diagnostic flag, not proof that a record is erroneous, and it is excluded from modelling.
- The data source, collection process, extraction date, and several field definitions are not fully documented. The report therefore does not classify the data as real or synthetic.

## 2. Descriptive findings

| Dimension | Category | Records | Cancelled | Cancellation rate |
|---|---:|---:|---:|---:|
| Plan | Basic | 738 | 87 | 11.79% |
| Plan | Business | 770 | 63 | 8.18% |
| Plan | Advanced | 892 | 73 | 8.18% |
| Billing | Annual | 907 | 67 | 7.39% |
| Billing | Monthly | 1,493 | 156 | 10.45% |
| Onboarding | No | 1,086 | 125 | 11.51% |
| Onboarding | Yes | 1,314 | 98 | 7.46% |
| Payment | Card | 821 | 78 | 9.50% |
| Payment | Transfer | 793 | 66 | 8.32% |
| Payment | Wallet | 786 | 79 | 10.05% |

These are unadjusted descriptive comparisons, not causal effects.

### Bivariate tests

| Variable | Test | Effect size | Raw p | Holm-adjusted p |
|---|---|---:|---:|---:|
| Support tickets | Mann–Whitney U | Rank-biserial 0.201 | <0.001 | <0.001 |
| Onboarding | Chi-square | Cramér's V 0.068 | 0.00086 | 0.00516 |
| Monthly sessions | Mann–Whitney U | Rank-biserial −0.113 | 0.00535 | 0.02676 |
| Billing cycle | Chi-square | Cramér's V 0.050 | 0.01499 | 0.05996 |
| Plan | Chi-square | Cramér's V 0.057 | 0.01941 | 0.05996 |
| Payment method | Chi-square | Cramér's V 0.025 | 0.48113 | 0.96226 |
| Discount | Chi-square | Cramér's V 0.016 | 0.95972 | 0.96226 |

After Holm adjustment, support tickets, onboarding, and monthly sessions remained statistically significant in the bivariate tests. Their effect sizes are not large, and statistical significance alone does not establish operational importance.

A quadratic term improved the single-predictor model for monthly sessions (LRT = 25.429, p = 4.59 × 10⁻⁷), suggesting a non-linear relationship. The observed session bands are descriptive intervals, not validated business thresholds.

## 3. Adjusted regression results

The full logistic model includes plan, billing cycle, payment method, discount, onboarding, support tickets, and a quadratic representation of monthly sessions. Reference categories are Basic plan, annual billing, card payment, and onboarding attendance.

| Contrast / predictor | Adjusted OR | 95% CI | p-value |
|---|---:|---:|---:|
| Business vs Basic plan | 0.671 | 0.473–0.952 | 0.0255 |
| Advanced vs Basic plan | 0.628 | 0.448–0.880 | 0.0068 |
| Monthly vs Annual billing | 1.528 | 1.123–2.080 | 0.0070 |
| No onboarding vs Yes | 1.670 | 1.256–2.220 | 0.0004 |
| Support tickets (per unit) | 1.138 | 1.094–1.183 | <0.001 |
| Monthly sessions: linear term | 0.987 | 0.980–0.995 | 0.0011 |
| Monthly sessions: quadratic term | 1.0015 | 1.0010–1.0021 | <0.001 |

An OR of 1.528 means 52.8% higher odds relative to the reference category, conditional on the other included terms. It does not mean a 52.8 percentage-point increase in cancellation probability.

The model-based average marginal effects estimate approximately 3.39 percentage points for monthly versus annual billing and 4.11 percentage points for no onboarding versus onboarding attendance. These are adjusted model contrasts, not causal effects.

## 4. Sensitivity analysis

Three model specifications were compared: the full model; a model excluding support tickets and monthly sessions; and a broad model additionally excluding discount and onboarding.

| Predictor | Full model OR | Excluding usage/support OR | Broad sensitivity OR |
|---|---:|---:|---:|
| Monthly vs Annual billing | 1.5280 | 1.4512 | 1.4406 |
| Business vs Basic plan | 0.6708 | 0.6742 | 0.6765 |
| Advanced vs Basic plan | 0.6276 | 0.6778 | 0.6703 |
| Transfer vs Card | 0.8255 | 0.8595 | 0.8556 |
| Wallet vs Card | 1.1052 | 1.0602 | 1.0537 |

In the broad sensitivity model:
- Monthly billing: OR 1.4406 (95% CI 1.0673–1.9444; p = 0.0170).
- Business plan: OR 0.6765 (95% CI 0.4805–0.9524; p = 0.0251).
- Advanced plan: OR 0.6703 (95% CI 0.4827–0.9308; p = 0.0170).
- Payment-method contrasts were not statistically significant.

Billing and plan estimates remain directionally stable across the three specifications. This is reassuring about their dependence on the four excluded fields, but it does not prove that the remaining predictors were measured before cancellation or eliminate unmeasured confounding.

## 5. Robustness and limitations

The notebook's stratified bootstrap reported **500 successful, converged resamples out of 500**. On 24 December 2026, the exact Arabic and English Prepare, Process, and Analyze notebooks from the GitHub `main` branch were downloaded to an isolated temporary directory and executed end-to-end using Python 3.14.7; all six notebooks completed without cell errors, and all three logistic-model specifications converged. This local verification is separate from GitHub Actions and used a runtime different from the repository's recorded Python 3.13.5 environment.

The recorded execution environment included Python 3.13.5, pandas 2.2.3, NumPy 2.3.5, SciPy 1.17.0, statsmodels 0.14.6, and Matplotlib 3.10.8. The repository pins pandas; not all other dependency versions were pinned.

| Limitation | Implication |
|---|---|
| Incomplete data provenance | Source, collection process, extraction date, and sampling frame are not fully documented. |
| Unclear measurement timing | Support, sessions, discount, and onboarding may have been measured after or in response to cancellation risk. |
| Remaining field uncertainty | The timing of plan, billing cycle, and payment method is not confirmed by source documentation. |
| Imbalanced outcome | Cancellations represent 9.29% of records; the actual distribution was retained. |
| Observational design | No causal identification; unobserved confounding and selection mechanisms may remain. |
| No financial variables | No defensible revenue-loss, intervention-cost, or ROI estimate can be made. |

## 6. Recommended action

Run a limited test of an improved onboarding programme with:
1. a defined eligibility rule and documented start date;
2. a suitable comparison group, with random assignment where feasible;
3. onboarding attendance and engagement recorded before the cancellation outcome window;
4. a predefined retention outcome and follow-up period; and
5. an effect estimate with confidence intervals.

The current data provide a reason to investigate onboarding, not proof that onboarding reduces churn. A prospective test would provide stronger evidence and improve the quality of measurement timing for future analyses.

## Conclusion

The supplied records show a 9.29% cancellation rate. Monthly billing and plan category exhibit adjusted associations that remain directionally consistent in the broad sensitivity model. Support and usage variables also show statistical associations in the full model, but their measurement timing is unknown and they should not be treated as confirmed early-warning signals. The most defensible next step is a prospective, measured test of an improved onboarding process, without a causal claim until experimental evidence is available.

---
*Prepared from the project notebooks, data dictionary, processed dataset, and recorded execution results available on 24 December 2026. Regenerate this report if the data or analysis specification changes.*
