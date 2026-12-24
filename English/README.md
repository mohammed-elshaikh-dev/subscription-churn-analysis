# Subscription Churn Analysis

An explanatory analysis of subscription records, comparing subscribers who cancelled with those who continued. The project estimates statistical associations and their uncertainty; it is not a churn-prediction system. Association does not establish causation.

## Language-specific materials

- [English analytical report](reports/subscription-churn-analysis-report.md)
- [English data dictionary](DATA_DICTIONARY.md)
- [Arabic project notebooks and documentation](../Arabic/README.md)
- [Arabic data dictionary](../Arabic/DATA_DICTIONARY.md)

The four reproducible Jupyter notebooks are currently documented in Arabic. The English folder contains the English report and its supporting documentation.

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
│   └── README.md
├── English/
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

The notebooks are stored in `Arabic/`. Start Jupyter from that directory so the notebooks can access the shared data folder through the relative path `../data/`.

```bash
cd Arabic
python -m venv ../.venv
# Windows PowerShell:
..\.venv\Scripts\Activate.ps1
# macOS/Linux:
source ../.venv/bin/activate
python -m pip install -r ../requirements.txt
jupyter notebook
```

Run the notebooks in order: Ask, Prepare, Process, then Analyze. The Process notebook creates the processed CSV in the shared `data/` directory, which is read by the Analyze notebook.

## Important analytical boundaries

- The raw dataset is preserved; processing writes a separate processed file.
- No records are deleted and no missing values are imputed.
- Monthly price is not entered alongside plan because the two fields map perfectly to one another in this dataset.
- Tenure is excluded from the primary analysis because its definition and measurement reference are unclear.
- Variables with undocumented measurement timing are interpreted cautiously.
- The observed outcome distribution is retained; accuracy is not treated as a sufficient headline metric.
- Findings are reported as statistical associations, not established causes.
