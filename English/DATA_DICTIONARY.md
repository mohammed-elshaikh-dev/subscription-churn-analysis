# Subscription Churn Analysis — Data Dictionary

This document describes the fields based on their names and the notebook checks. It is not a substitute for a source-issued data dictionary. Where an authoritative definition is unavailable, that uncertainty is stated rather than guessed.

## Original columns

| Column | Type / values | Description | Interpretive notes |
|---|---|---|---|
| Subscriber ID | Text | Unique identifier per record, following the pattern `SUB-10000` to `SUB-12399`. | Sequential identifiers do not establish subscription order or data-collection order. |
| Subscription date | Date | Recorded subscription date. | Observed range: 2024-02-03 to 2025-11-28. The data extraction date is unknown. |
| Plan | Categorical: Basic, Advanced, Business | Recorded subscription plan. | Each plan maps perfectly to one monthly-price value in this file. |
| Monthly price | Numeric | Recorded monthly price. | Currency and pricing unit are not documented. It is not entered alongside plan in the model because of perfect correspondence. |
| Billing cycle | Categorical: Monthly, Annual | Recorded billing cycle. | No documentation confirms whether this is the current value or the value at subscription start. |
| Tenure months | Integer | Number of months recorded in this field. | Its precise definition, reference point, and measurement date are unknown; it is retained but excluded from the primary analysis. |
| Payment method | Categorical: Card, Transfer, Wallet | Recorded payment method. | There is no documentation confirming when this value was recorded or whether it may have changed. |
| Support tickets | Integer | Recorded number of support tickets. | The counting window and measurement date are undocumented; interpretation may be affected by different observation windows across subscribers. |
| Average monthly sessions | Integer | Numeric value representing average sessions, according to the field name. | The averaging method and time window are undocumented. |
| Discount rate | Integer: 0, 5, 10, 15, 25 | Recorded discount value. | It is unknown when the discount was granted or whether it was offered in response to cancellation risk. |
| Attended onboarding | Yes / No | Indicates whether onboarding attendance is recorded. | The attendance-recording time and the definition of onboarding are undocumented. |
| Cancelled subscription | Yes / No | Outcome variable used in the analysis. “Yes” indicates cancellation according to this field. | No additional operational definition of when a subscription is considered cancelled is available. |

## Derived columns

| Column | Where it appears | Definition |
|---|---|---|
| `tenure_exceeds_elapsed_as_of_2025_11_28` | Processed file | Diagnostic flag comparing tenure months with completed elapsed months from the subscription date through 2025-11-28. It reflects an assumed reference date; it does not prove that a record is erroneous and is not used as a model predictor. |
| `churn` | Created in the Analyze notebook | Binary encoding derived from “Cancelled subscription”: 1 for “Yes” and 0 for “No”. It is not added to the processed CSV. |

## Data-knowledge limitations

The repository does not fully document the data source, collection process, extraction date, or measurement windows for several variables. Accordingly, this dictionary does not classify the data as real or synthetic, nor infer its origin from the shape or regularity of its values. The provider of the source file would need to confirm these definitions.

## Data files

- Raw: `../data/subscriptions-churn.csv` — 2,400 records and 12 columns.
- Processed: `../data/subscriptions_churn_processed.csv` — 2,400 records and 13 columns; only the diagnostic flag was added, and the date type was converted during processing.
