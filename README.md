# Subscription Churn Analysis

An exploratory and explanatory analysis of subscription cancellations for a subscription-based service (case study: **Meras**).

The project investigates how subscriber characteristics and usage patterns differ between customers who cancelled and those who remained subscribed. The objective is to identify the strongest **associations** with cancellation and quantify their magnitude—not to claim causal effects.

> **Project status:** Data preparation (Prepare) is complete. The project is moving into the analysis (Analyze) stage.

## Project objectives

- Understand the structure, quality, and limitations of the available dataset.
- Compare cancelled and retained subscribers across relevant variables.
- Identify the three factors most strongly associated with cancellation.
- Estimate the magnitude and uncertainty of those associations.
- Develop one evidence-based, actionable recommendation for reducing cancellations.

## Repository structure

```text
subscription-churn-analysis/
├── data/
│   └── subscriptions-churn.csv
├── 01_data_preparation_revised.ipynb
└── README.md
```

## Dataset overview

The dataset contains **2,400 subscriber records** and **12 columns**. The target variable is `ألغى الاشتراك` (subscription cancelled).

| Variable | Description |
|---|---|
| `معرف المشترك` | Subscriber identifier |
| `تاريخ الاشتراك` | Subscription start date |
| `الباقة` | Subscription plan |
| `السعر الشهري` | Monthly price |
| `دورة الفوترة` | Billing cycle |
| `أشهر البقاء` | Recorded months of subscription |
| `وسيلة الدفع` | Payment method |
| `تذاكر الدعم` | Number of support tickets |
| `متوسط الجلسات الشهرية` | Average monthly sessions |
| `نسبة الخصم` | Discount percentage |
| `حضر التهيئة` | Whether the subscriber attended onboarding |
| `ألغى الاشتراك` | Whether the subscriber cancelled |

The dataset's provenance, collection process, precise observation date, and business definitions have not yet been provided. Findings must therefore be interpreted within these limitations.

## Work completed: Prepare

The preparation notebook documents the checks completed so far:

- Loaded the dataset and converted the subscription date to a date-time type.
- Inspected the dataset dimensions, column types, and missing values.
- Checked subscriber identifiers for duplicates and sequence gaps.
- Reviewed categorical values for unexpected labels and whitespace.
- Examined numerical distributions and summary statistics.
- Investigated relationships between selected fields to identify redundancy and potential modeling issues.
- Documented data-quality concerns that may affect later interpretation.

### Initial data-quality results

- **2,400 records** and **12 columns**.
- No missing values were detected in the inspected columns.
- No duplicate subscriber identifiers were found.
- The cancellation target is imbalanced:

| Subscription status | Subscribers | Share |
|---|---:|---:|
| Retained (`لا`) | 2,177 | 90.71% |
| Cancelled (`نعم`) | 223 | 9.29% |

A classifier that predicts “retained” for every subscriber would achieve approximately **90.71% accuracy** while failing to identify any cancellations. Accuracy alone will therefore be insufficient if predictive evaluation is undertaken.

### Important observations and limitations

1. **Plan and price are redundant in this dataset.** Each subscription plan maps to exactly one monthly price. Including both in the same regression model would create perfect multicollinearity. The plan variable is intended to represent this information in the primary analysis.
2. **Subscription tenure requires caution.** The recorded `أشهر البقاء` values appear inconsistent with subscription dates for many records if the latest subscription date is treated as the observation date. However, the actual data-extraction date and the definition of this field are unknown. This is a documented uncertainty, not proof that the values are erroneous. The planned analysis will compare results with and without this variable.
3. **Calendar effects cannot yet be separated reliably.** The observed month-year pattern does not support a clean comparison of the same calendar months across the two years.
4. **Association is not causation.** Differences between cancelled and retained subscribers cannot, by themselves, establish why cancellations occurred.
5. **Support-ticket counts are not a direct measure of satisfaction.** They will be interpreted only as recorded support activity.

## Next stage: Analyze

The next stage will examine cancellation in relation to the available subscriber variables. The planned approach includes:

- Comparing cancelled and retained subscribers using appropriate descriptive statistics and visualizations.
- Selecting statistical measures suited to the variable types and the relatively small cancellation group.
- Estimating associations with uncertainty intervals.
- Using an interpretable logistic regression model as the main explanatory model, subject to checks such as multicollinearity and data leakage.
- Comparing the stability of the main findings, including analyses with and without the tenure variable.
- Avoiding resampling methods that would alter the observed class distribution.
- Distinguishing exploratory findings from conclusions that the data can actually support.

Any model evaluation will account for class imbalance and will not rely on accuracy alone. The final report is expected to present the methodology, key findings and uncertainty, limitations, one practical recommendation, and links to the analysis code.

## Running the notebook

The project uses Python and Jupyter Notebook. The preparation notebook uses **pandas**.

1. Clone or download this repository.
2. Open the project in Jupyter.
3. Install pandas if it is not already available:
   ```bash
   python -m pip install pandas
   ```
4. The CSV file is stored in `data/subscriptions-churn.csv`.

**Current path note:** The notebook's data-loading cell currently refers to `subscriptions-churn.csv` in the notebook's own directory. With the repository structure shown above, update that line to:

```python
df = pd.read_csv("data/subscriptions-churn.csv")
```

Then run the notebook cells in order.

## Tools

- Python
- Jupyter Notebook
- pandas

Additional libraries and tools may be introduced in later stages when the analysis requires them.

## Scope

This is an ongoing learning and portfolio project. The current repository documents the data-preparation stage; no final ranking of cancellation factors or business recommendation has been established yet.
