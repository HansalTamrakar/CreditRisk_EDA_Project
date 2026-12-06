# Consumer Lending Risk Insights

This capstone uses exploratory data analysis and hypothesis testing to study repayment difficulty in consumer lending. It examines current loan applications alongside past loan activity to identify patterns that can inform affordability checks, credit-history reviews, and portfolio monitoring.

The current applicant data contains **307,511 applicants**, with **24,825 reporting payment difficulty** (`TARGET = 1`) and **282,686 in the other target class** (`TARGET = 0`). The observed payment-difficulty rate is **8.07%**. The notebooks and exported tables use *default rate* as shorthand for the share of applicants with `TARGET = 1`.

## Notebook workflow

| Step | Notebook | Work completed |
| --- | --- | --- |
| 1 | [01_Data_cleaning.ipynb] | Loads the three raw CSVs, audits missing values, duplicates and identifiers, cleans the applicant and historical records, engineers applicant features such as age and employment years, matches historical records to current applicants, and exports cleaned data and validation counts. |
| 2 | [02_Credit_List.ipynb]| Profiles income, credit amount, age, annuity and education. Compares observed payment-difficulty rates across credit and income groups, housing, occupation, and external scores. |
| 3 | [03_Previous_Loan_Analysis.ipynb](03_Previous_Loan_Analysis.ipynb) | Studies historical loan statuses, contract types, requested and approved amounts, rejection reasons, and loan purposes. Aggregates historical applications into customer-level features such as loan counts, outcomes, and credit amounts. |
| 4 | [04_Data_Integration.ipynb](04_Data_Integration.ipynb) | Joins historical aggregates to current applicants by `SK_ID_CURR`, retaining one row per current applicant for downstream analysis. |
| 5 | [05_Multivariate_Correlation.ipynb](05_Multivariate_Correlation.ipynb) | Examines income with credit amount, age with occupation, and housing type with external scores. Compares Pearson and Spearman correlations, ranks features by correlation with the target, and exports seven analysis tables. |
| 6 | [06_Hypothesis_testing.ipynb](06_Hypothesis_testing.ipynb) | Runs five tests at a 5% significance level using cleaned applicant and matched loan data. |
| 7 | [07_Final_Insights_and_Recommendations.ipynb](07_Final_Insights_and_Recommendations.ipynb) | Summarizes the portfolio, applicant characteristics, financial indicators, historical loan outcomes, and hypothesis tests. Proposes lending and portfolio-monitoring actions. |

The five statistical questions cover income (Welch's t-test), gender (two-proportion z-test), education (chi-square test of independence), previous loan rejection (one-sided two-proportion z-test), and whether the observed rate exceeds the 7% benchmark used in the project (one-proportion z-test).

## Data files

### `raw/`

| File | Contents |
| --- | --- |
| [credit_risk_applicants.csv](raw/credit_risk_applicants.csv) | Current application records with applicant attributes, loan details, external scores, and the outcome label. |
| [credit_risk_previous_loans.csv](raw/credit_risk_previous_loans.csv) | Historical application records keyed by `SK_ID_PREV`, with `SK_ID_CURR` linking them to customers. A customer can have multiple historical applications. |
| [credit_risk_metadata.csv](raw/credit_risk_metadata.csv) | Data dictionary with table names, fields, descriptions, and special notes. The cleaning notebook reads it with Windows-1252 encoding. |

### `cleaned_data/`

| File | Contents |
| --- | --- |
| [applicants_cleaned.csv](cleaned_data/applicants_cleaned.csv) | Cleaned current applicant records and engineered features. |
| [previous_loans_cleaned.csv](cleaned_data/previous_loans_cleaned.csv) | Cleaned historical application records. |
| [previous_loans_matched.csv](cleaned_data/previous_loans_matched.csv) | Historical applications linked to customers in the current applicant data. |
| [previous_loans_aggregated.csv](cleaned_data/previous_loans_aggregated.csv) | One row per customer with historical application counts, outcomes, and amount summaries. |
| [final_integrated_data.csv](cleaned_data/final_integrated_data.csv) | Current applicant records joined to customer-level historical features. |
| [final_validation.csv](cleaned_data/final_validation.csv) | Error counts from the cleaning notebook's validation checks. |

### `cleaned_data/analysis_results/`

| File | Contents |
| --- | --- |
| [income_credit_analysis.csv](cleaned_data/analysis_results/income_credit_analysis.csv) | Applicant counts, cases, and rates by income and credit group. |
| [age_occupation_analysis.csv](cleaned_data/analysis_results/age_occupation_analysis.csv) | Applicant counts, cases, and rates by age group and occupation. |
| [housing_score_analysis.csv](cleaned_data/analysis_results/housing_score_analysis.csv) | Applicant counts, cases, and rates by housing type and external-score group. |
| [risk_summary.csv](cleaned_data/analysis_results/risk_summary.csv) | Combined segment summaries from the three multivariate analyses. |
| [target_correlation.csv](cleaned_data/analysis_results/target_correlation.csv) | Feature correlations with `TARGET`, including the absolute correlation used for ranking. |
| [correlation_comparison.csv](cleaned_data/analysis_results/correlation_comparison.csv) | Pearson and Spearman coefficients and their differences. |
| [high_correlation_pairs.csv](cleaned_data/analysis_results/high_correlation_pairs.csv) | Highly correlated feature pairs that may contain overlapping information. |

## Findings and recommendations

- The target is imbalanced. About 8 in 100 applicants fall into the payment-difficulty class.
- The mean external score has a correlation of approximately **−0.22** with `TARGET` in the exported table. Higher scores are associated with fewer cases of payment difficulty.
- The final notebook recommends assessing income and repayment capacity together with loan obligations, external scores, and prior application outcomes. It recommends further verification when several indicators suggest risk, and using demographic comparisons for portfolio and fairness monitoring.
- Segment rates should be read alongside applicant counts. The analysis is observational, so the reported relationships establish associations only.

## Supporting materials

| File | Purpose |
| --- | --- |
| [Problem Statement.docx](Problem%20Statement.docx) | Project background and lending problem. |
| [credit_risk_workflow.png](credit_risk_workflow.png) | Diagram of the analysis workflow. |
| [credit_risk_viva.pptx](credit_risk_viva.pptx) | Viva presentation covering the project workflow, statistical tests, and recommendations. |
| [credit_risk_viva_documentation.docx](credit_risk_viva_documentation.docx) | Technical documentation and viva guide. |
| [credit_risk_exact_notebook_guide.docx](credit_risk_exact_notebook_guide.docx) | Notebook guide. |

## Run the notebooks

From the project folder, install the Python dependencies and launch JupyterLab.

```bash
python -m pip install jupyterlab pandas numpy matplotlib seaborn scipy statsmodels
python -m jupyterlab
```

Open the notebooks in the order listed above. Before rerunning, update the three CSV reads in `project.ipynb` to use `raw/`, for example `raw/credit_risk_applicants.csv`. Keep the metadata read's encoding argument. Several downstream notebooks contain absolute Windows paths. Point their path variables or CSV reads to this project's `cleaned_data/` folder, using native path separators if running outside Windows. The processed CSVs are already included, so you can review the saved outputs and analysis tables directly.
