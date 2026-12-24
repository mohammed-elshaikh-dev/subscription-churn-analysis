# Subscription Churn Analysis

An explanatory analysis of subscription records, comparing subscribers who cancelled with those who continued. The project estimates statistical associations and their uncertainty; it is not a churn-prediction system. Association does not establish causation.

## Language-specific materials

- [English analytical report](reports/subscription-churn-analysis-report.md)
- [Arabic analytical report](../Arabic/reports/subscription-churn-analysis-report.md)
- [English data dictionary](DATA_DICTIONARY.md)
- [English Ask notebook](00_ask.ipynb)
- [English Prepare notebook](01_data_preparation.ipynb)
- [English Process notebook](02_data_processing.ipynb)
- [English Analyze notebook](03_data_analysis.ipynb)
- [Arabic project notebooks and documentation](../Arabic/README.md)
- [Arabic data dictionary](../Arabic/DATA_DICTIONARY.md)

The English folder contains a complete four-stage notebook sequence (Ask, Prepare, Process, and Analyze), an English data dictionary, and the English analytical report. The Arabic folder contains the equivalent Arabic notebooks, documentation, and analytical report. Both reports present the same analysis, findings, limitations, and recommendations in their respective languages. Both workflows use the same raw source file and produce separate processed datasets so their column names and labels remain consistent.

## Project summary

The raw dataset contains 2,400 records and 12 original columns: 223 cancellations (9.29%) and 2,177 continuing subscriptions (90.71%). The project follows the six stages of the Google Data Analytics process: Ask, Prepare, Process, Analyze, Share, and Act.

The analysis combines descriptive comparisons, statistical tests, effect sizes, Holm adjustment, multivariable logistic regression, sensitivity analysis, and bootstrap resampling. The source, collection process, extraction date, and measurement timing of several fields are not fully documented, so findings are interpreted cautiously.

## Repository layout

```text
subscription-churn-analysis/
├── Arabic/
│   ├── 00_ask.ipynb
│   ├── 01_data_preparation.ipynb
│   ├── 02_data_processing.ipynb
│   ├── 03_data_analysis.ipynb
│   ├── DATA_DICTIONARY.md
│   ├── README.md
│   └── reports/
│       └── subscription-churn-analysis-report.md
├── English/
│   ├── 00_ask.ipynb
│   ├── 01_data_preparation.ipynb
│   ├── 02_data_processing.ipynb
│   ├── 03_data_analysis.ipynb
│   ├── DATA_DICTIONARY.md
│   ├── README.md
│   └── reports/
│       └── subscription-churn-analysis-report.md
├── data/
│   ├── subscriptions-churn.csv
│   └── subscriptions_churn_processed.csv
├── .github/
├── .gitignore
├── .python-version
└── requirements.txt
```

## Run the analysis

The English notebooks are stored in `English/`. Start Jupyter from that directory so they can access the shared raw dataset in `../data/`.

```bash
cd English
python -m venv ../.venv
# Windows PowerShell:
..\\.venv\\Scripts\\Activate.ps1
# macOS/Linux:
source ../.venv/bin/activate
python -m pip install -r ../requirements.txt
jupyter notebook
```

Run the English notebooks in order: Ask, Prepare, Process, then Analyze. The English Process notebook creates `../data/subscriptions_churn_processed_en.csv`, which is read by the English Analyze notebook. The Arabic workflow remains independent and uses `../data/subscriptions_churn_processed.csv`.

## Important analytical boundaries

- The raw dataset is preserved; processing writes a separate processed file.
- No records are deleted and no missing values are imputed.
- Monthly price is not entered alongside plan because the two fields map perfectly to one another in this dataset.
- Tenure is excluded from the primary analysis because its definition and measurement reference are unclear.
- Variables with undocumented measurement timing are interpreted cautiously.
- The observed outcome distribution is retained; accuracy is not treated as a sufficient headline metric.
- Findings are reported as statistical associations, not established causes.
