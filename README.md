# Consumer Lending Risk Insights

[![Portfolio overview showing 307,511 applicants, 24,825 payment-difficulty cases, and an 8.07% observed rate](visualizations/readme/portfolio.gif)](visualizations/readme/portfolio.png)

[Open the static portfolio overview](visualizations/readme/portfolio.png) · [Explore all 30 animation styles](visualizations/readme/animation-gallery.html)

This capstone uses current applications and matched historical loan records to study repayment difficulty. The portfolio contains **307,511 applicants**, including **24,825 with payment difficulty** (`TARGET = 1`) and **282,686 in the other target class**. The notebooks use *default rate* as shorthand for the share with `TARGET = 1`. The findings and charts below use saved notebook outputs, cross-checked against the accompanying slide decks and technical guide.

[Cleaning](#1-data-cleaning-and-validation) · [Applicant EDA](#2-applicant-file-exploratory-analysis) · [Historical loan EDA](#3-historical-loan-file-exploratory-analysis) · [Integration](#4-before-and-after-integration) · [Charts and correlations](#5-visual-findings) · [Hypothesis tests](#6-hypothesis-tests-and-statistical-results) · [Final findings](#7-final-findings-and-recommendations)

## What the analysis found

| Stage | Result |
| --- | --- |
| Data quality | The initial audit found zero duplicate rows and zero repeated primary IDs. Of **1,670,214** historical applications, **1,413,701** matched current applicants and **256,513** did not. All 11 final validation checks reported zero errors. [Notebook 01](notebooks/01_Data_cleaning.ipynb) |
| Applicant profile | Median income was **147,150**, below the mean of **168,797.92** in a strongly right-skewed distribution. The observed rate was **8.62%** in the low-income group (91,591 applicants) and **5.80%** in the very-high-income group (8,063 applicants). [Notebook 02](notebooks/02_Credit_List.ipynb) |
| Historical loans | **62.68%** of matched applications were approved and **17.36%** were refused. Across all outcomes within each product, consumer loans had an **85.93%** approval rate and revolving loans had a **25.72%** refusal rate. [Notebook 03](notebooks/03_Previous_Loan_Analysis.ipynb) |
| Data integration | The join preserved **307,511 unique applicants**. **291,057 (94.65%)** had recorded history and **16,454** had none. Among applicants with history, any prior refusal was associated with **10.32%** payment difficulty versus **7.07%** with no prior refusal, a **3.25 percentage-point** gap. [Notebook 04](notebooks/04_Data_Integration.ipynb) |
| Multivariate analysis | The low-income, medium-credit quartile segment recorded **10.13%** (2,759 of 27,241). The 18–29 cleaning-staff segment recorded **19.56%** (44 of 225). Among low-score applicants, the rented-apartment segment recorded **28.45%** (138 of 485) and the house/apartment segment recorded **26.11%** (3,883 of 14,873). [Notebook 05](notebooks/05_Multivariate_Correlation.ipynb) |
| Correlations | Mean external score had the strongest measured association with the target (Pearson **−0.2221**, Spearman **−0.2043**). Income had a weak marginal Pearson correlation (**−0.0040**). Age in years and days of birth were perfectly inversely correlated because one is derived from the other. [Correlation results](results/correlation_results/Correlation_Analysis_Results.pptx) |
| Hypothesis tests | Four of five tests rejected their null hypotheses at the 5% level. The Welch test provided insufficient evidence of lower mean income among applicants with payment difficulty (**p = 0.2325**). [Notebook 06](notebooks/06_Hypothesis_testing.ipynb) |
| Portfolio insights | Observed payment difficulty ranged from **11.45%** for ages 18–29 to **4.92%** for ages 60+. The final notebook reports **10.32%** for applicants with a prior refusal and **6.98%** for those with no recorded refusal across the full portfolio. [Notebook 07](notebooks/07_Final_Insights_and_Recommendations.ipynb) |

## 1. Data cleaning and validation

Notebook 01 used the 160-row metadata dictionary to interpret fields, checked duplicates and identifiers, profiled missingness, flagged anomalies, and verified that historical applications could be linked to current customers. `SK_ID_CURR` identifies a customer and `SK_ID_PREV` identifies a historical application. [Cleaning notebook](notebooks/01_Data_cleaning.ipynb)

[![Original notebook chart ranking applicant columns by missing-value percentage](visualizations/readme/applicant-missing-values.gif)](visualizations/readme/applicant-missing-values.png)

| Check | Before cleaning | Treatment and saved result |
| --- | --- | --- |
| Applicant dimensions | 307,511 rows × 122 columns | 307,511 × 132 after adding derived features and indicators. |
| Historical dimensions | 1,670,214 rows × 37 columns | 1,670,214 × 44 in the full cleaned file. The matched analysis file has 1,413,701 × 42. |
| Duplicate rows and primary IDs | Zero duplicate rows and zero repeated primary IDs in both inputs | Both full datasets retained every row. The final ID validation checks returned zero errors. |
| Employment days | 55,374 instances of the placeholder `365243` | Replaced the placeholder with missing values and retained 55,374 anomaly flags. Derived employment years and age from the day fields. Zero employment placeholders remained. |
| Historical dates | The five date fields contained 934,444, 40,645, 93,864, 211,221, and 225,913 placeholders, respectively | Flagged and replaced placeholders in first drawing, first due, last due (first version), last due, and termination dates. Zero remained. |
| Missing applicant fields | External sources 1, 2, and 3 were missing for 56.38%, 0.21%, and 19.83% of applicants, respectively | Preserved missing scores and added a flag for each source. Filled missing occupations with `Unknown`. |
| Negative down payments | Two negative amounts and two negative rates | Preserved anomaly flags, set the invalid values to missing, and verified zero negatives remained. |
| Financial extremes | IQR checks flagged 14,035 incomes, 6,562 credit amounts, 7,504 annuities, and 14,728 goods prices | Kept the values and added outlier flags for inspection. |
| Sparse historical rates | Both interest-rate fields were 99.64% missing | Excluded those two columns from the matched analysis file. |
| Customer matching | 256,513 historical applications had no corresponding customer in the current applicant file | Kept them in the full cleaned history and restricted customer-linked analysis to the 1,413,701 matched applications. |

All 11 saved final validation checks returned zero errors. The missingness analysis still matters because several fields intentionally retain missing values. [Cleaning and validation outputs](notebooks/01_Data_cleaning.ipynb)

## 2. Applicant file exploratory analysis

### Univariate analysis

The starting point was one column at a time. Notebook 02 used histograms and box plots for numeric fields, IQR rules to flag extremes, and frequency tables for education. The left income chart uses the original monetary scale. The right chart applies `log1p` to positive income for visualization, revealing structure compressed by the long upper tail. The income values used in monetary summaries retain their original units. [Applicant EDA notebook](notebooks/02_Credit_List.ipynb)

[![Before and after income visualization. The original-scale histogram is compressed by extreme values. The log-transformed histogram reveals the main distribution.](visualizations/readme/income-before-after.gif)](visualizations/readme/income-before-after.png)

| Field | Result |
| --- | --- |
| Annual income | Median 147,150, mean 168,797.92, maximum 117,000,000. The mean and extreme upper tail make the median important for describing a typical applicant. |
| Credit amount | Median 513,531, mean 599,026, range 45,000–4,050,000. |
| Age | Median 43.12 years, mean 43.91 years, range 20.50–69.07. |
| Annuity | Median 24,903, mean 27,108.57. Twelve values were missing. |
| Education | Secondary or secondary special was the largest category, with 218,391 applicants (71.02%). |

### Bivariate analysis

The analysis moved from overall distributions to grouping one feature against `TARGET`. Each rate uses the applicant count in its own group as the denominator. The **8.07%** portfolio rate provides context for the group comparisons. [Applicant EDA notebook](notebooks/02_Credit_List.ipynb) · [Final portfolio summaries](notebooks/07_Final_Insights_and_Recommendations.ipynb)

| Comparison | Observed results |
| --- | --- |
| Credit bands | Below 100K **5.51%**, 100K–300K **7.63%**, 300K–600K **10.06%**, 600K–1M **7.79%**, and 1M+ **5.87%**. The 300K–600K band had 9,317 cases among 92,608 applicants. |
| Income bands | Very low **8.20%**, low **8.62%**, medium **8.15%**, high **6.55%**, and very high **5.80%**. These five bands differ from the four quartile-based groups used in the multivariate analysis. |
| Housing | Renters recorded **12.31%** (601 of 4,881), while house/apartment applicants recorded **7.80%** (21,272 of 272,868). The latter group contributed more cases because it was much larger. |
| Occupation | Low-skill laborers had the highest recorded rate (**17.15%**, 359 of 2,093). Unknown occupation had the most cases (**6,278**), followed by laborers (**5,838**). |
| Education | Lower secondary recorded **10.93%** (417 of 3,816), secondary or secondary special **8.94%**, incomplete higher **8.48%**, higher education **5.36%**, and academic degree **1.83%** (3 of 164). |
| External scores | The payment-difficulty group had lower mean scores for all three sources. Coverage varies substantially by source, as documented in the cleaning table. |

## 3. Historical loan file exploratory analysis

The historical EDA uses **one row per matched historical application**. Univariate analysis counted statuses and contract types and profiled approved amounts. Cash and consumer loans made up **44.33%** and **44.23%** of matched records, respectively. Approved applications had a median requested amount of **90,000** and median recorded credit of **101,153.25**. These are separate summaries for approved records. [Historical loan notebook](notebooks/03_Previous_Loan_Analysis.ipynb)

Bivariate analysis cross-tabulated product and status, compared approved credit by product, and plotted requested amounts by status. Each percentage below uses all matched applications of that product as its denominator. Across products, the approval rate was **62.68%** over all outcomes and **78.31%** when the denominator included only approvals and refusals. [Historical loan notebook](notebooks/03_Previous_Loan_Analysis.ipynb)

[![Stacked bars comparing historical loan outcomes within each contract type](visualizations/readme/loan-type-outcomes.gif)](visualizations/readme/loan-type-outcomes.png)

| Product | Matched applications | Approved | Refused | Median credit among approved |
| --- | ---: | ---: | ---: | ---: |
| Cash | 626,764 | 42.50% | 22.27% | 279,000 |
| Consumer | 625,256 | 85.93% | 10.28% | 65,169 |
| Revolving | 161,368 | 51.07% | 25.72% | 157,500 |
| XNA | 313 | 0.00% | 9.27% | — |

## 4. Before and after integration

| Stage | Unit of analysis | Rows | What changed |
| --- | --- | ---: | --- |
| Current applicant input | One row per current applicant | 307,511 | Target and current application attributes. |
| Matched historical input | One row per previous application | 1,413,701 | Each customer can have multiple records. |
| Aggregated history | One row per customer with matched history | 291,057 | Added application counts, outcome counts and rates, last decision recency, and approved credit summaries. |
| Integrated output | One row per current applicant | 307,511 | Left-joined on `SK_ID_CURR`, preserved the 24,825 cases, and found zero duplicate customer IDs. Set missing history counts to zero and kept unavailable historical amounts and rates missing. |

Applicants with recorded history had an **8.19%** observed rate, compared with **5.96%** among the 16,454 without recorded history. Within the recorded-history cohort, any prior refusal was associated with **1.46×** the observed rate for applicants with no prior refusal. [Historical aggregation](notebooks/03_Previous_Loan_Analysis.ipynb) · [Integration notebook](notebooks/04_Data_Integration.ipynb)

## 5. Visual findings

Open the image files directly from the [visual gallery folder](visualizations/readme), or use **Markdown: Open Preview** in VS Code to see the charts inline. Select any animated chart to open its static image.

In the bar charts, each bar reaches its full value before the next one starts. The completed chart stays visible before the animation repeats.

Open [Animation Gallery](visualizations/readme/animation-gallery.html) in a browser to replay the 30 effects, including a bar chart race across income groups, a count-up of the portfolio, and hover and scroll interactions. The gallery works from local files.

### Applicant age

[![Payment difficulty by age band: 11.45%, 9.59%, 7.64%, 6.12%, and 4.92% from youngest to oldest](visualizations/readme/applicant-age.gif)](visualizations/readme/applicant-age.png)

[![Cases by age band: 5,166 for ages 18–29, 7,902 for ages 30–39, 5,852 for ages 40–49, 4,167 for ages 50–59, and 1,738 for ages 60 and older](visualizations/readme/payment-difficulty-volume.gif)](visualizations/readme/payment-difficulty-volume.png)

Ages 18–29 had the highest observed rate (**11.45%**). Ages 30–39 accounted for the most cases (**7,902**, or **31.8%** of all cases) because their applicant group was larger. Rate comparisons describe how common payment difficulty is within a group, while case counts show where the portfolio's cases are concentrated. [Notebook 07](notebooks/07_Final_Insights_and_Recommendations.ipynb)

### Historical application outcomes

[![Matched applications by status: approved 62.68%, canceled 18.35%, refused 17.36%, unused offer 1.61%](visualizations/readme/historical-outcomes.gif)](visualizations/readme/historical-outcomes.png)

### Prior refusal frequency

[![Payment difficulty by refusal frequency among applicants with recorded history: 7.07% for none, 8.83% for one, 10.65% for two to three, and 13.34% for four or more](visualizations/readme/refusal-history.gif)](visualizations/readme/refusal-history.png)

Notebook 06 compares applicants with recorded history. Notebook 07 includes **16,454** applicants without recorded history in its no-recorded-refusal group, which lowers that group's rate from **7.07%** to **6.98%**. [Hypothesis testing notebook](notebooks/06_Hypothesis_testing.ipynb) · [Final insights notebook](notebooks/07_Final_Insights_and_Recommendations.ipynb)

### Income and credit size

[![Income-by-credit heatmap with applicant counts and payment-difficulty rates for all 16 combinations. Rates range from 5.37% to 10.13%.](visualizations/readme/income-credit-heatmap.gif)](visualizations/readme/income-credit-heatmap.png)

The **very-high-credit group had the lowest observed rate in every income band**. Within the low-income band, the medium-credit group reached **10.13%**, falling to **7.10%** in the very-high-credit group. These are unadjusted comparisons across applicants, so the pattern alone cannot show how changing an applicant's credit amount would affect repayment. [Notebook 05](notebooks/05_Multivariate_Correlation.ipynb)

### Multivariate segment comparisons

Notebook 05 crosses age bands with occupations and housing types with mean external-score bands. The displayed housing heatmap includes segments with at least 100 applicants. It uses the mean of available external scores and four score bands with cut points at 0.25, 0.50, and 0.75. [Multivariate notebook](notebooks/05_Multivariate_Correlation.ipynb)

[![Heatmap of payment-difficulty rates by housing type and external score band for segments with at least 100 applicants](visualizations/readme/housing-score-rates.gif)](visualizations/readme/housing-score-rates.png)

Among applicants with low external scores, the rate was **28.45%** for renters (138 of 485) and **26.11%** for house/apartment residents (3,883 of 14,873). Among low-skill laborers, the rate was **19.06%** at ages 18–29 (85 of 446), **18.44%** at ages 30–39 (139 of 754), and **17.42%** at ages 40–49 (96 of 551). The group sizes vary considerably, and these comparisons are descriptive. [Multivariate results](results/multivariate_results/Multivariate_Analysis_Results.pptx)

### Correlations with payment difficulty

[![Pearson correlations: mean external score −0.2221, external scores 3, 2, and 1 at −0.1789, −0.1605, and −0.1553, and prior refusal rate +0.0777](visualizations/readme/target-correlations.gif)](visualizations/readme/target-correlations.png)

[![Mean external scores by outcome. The payment-difficulty group averaged 0.387, 0.411, and 0.391 for sources 1–3, compared with 0.511, 0.523, and 0.521 in the other target class.](visualizations/readme/external-score-comparison.gif)](visualizations/readme/external-score-comparison.png)

All three external scores averaged lower in the payment-difficulty group. Source 3 showed the largest gap (**0.130 score points**) and the strongest correlation with the target among the individual sources (**−0.1789**). The chart shows group averages. It does not measure how accurately a score classifies individual applicants. [Notebook 05](notebooks/05_Multivariate_Correlation.ipynb) · [Notebook 07](notebooks/07_Final_Insights_and_Recommendations.ipynb)

Pearson measures linear association. Spearman compares ranks. Both methods show the same direction for the selected features below. Credit amount and goods price also correlate strongly with each other (**Pearson +0.9870**), indicating overlap between those inputs. [Correlation results](results/correlation_results/Correlation_Analysis_Results.pptx)

| Feature vs. target | Pearson | Spearman |
| --- | ---: | ---: |
| Mean external score | −0.2221 | −0.2043 |
| External source 3 | −0.1789 | −0.1663 |
| Age in years | −0.0782 | −0.0783 |
| Previous refusal rate | +0.0777 | +0.0675 |
| Previous approval rate | −0.0635 | −0.0585 |
| Credit amount | −0.0304 | −0.0175 |
| Total income | −0.0040 | −0.0181 |

## 6. Hypothesis tests and statistical results

| Question | Test | Saved result | p-value | Decision at 5% |
| --- | --- | --- | --- | --- |
| Is mean income lower in the payment-difficulty group? | One-sided Welch t-test | 165,611.76 vs. 169,077.72, t = −0.731 | 0.2325 | Fail to reject |
| Do rates differ by recorded gender? | Two-sided proportion z-test | 10.14% male vs. 7.00% female, z = 30.339, four records excluded | 3.55 × 10⁻²⁰² | Reject |
| Is education associated with the outcome? | Chi-square test of independence | χ² = 1,019.21, df = 4 | 2.45 × 10⁻²¹⁹ | Reject |
| Is the rate higher after a previous refusal? | One-sided two-proportion z-test | 10.32% vs. 7.07% among applicants with recorded history, z = 30.369 | 7.10 × 10⁻²⁰³ | Reject |
| Does the portfolio rate exceed 7%? | One-sided proportion z-test | 8.07% vs. the project's hypothetical 7% benchmark, z = 23.318 | 1.46 × 10⁻¹²⁰ | Reject |

The final notebook's hypothesis summary shows unavailable values in its saved output. The figures above come from the dedicated testing notebook and its results deck. [Notebook 06](notebooks/06_Hypothesis_testing.ipynb) · [Hypothesis testing results](results/hypothesis_testing_results/Hypothesis_Testing_Results.pptx)

The income distributions were strongly right-skewed in both target groups. The Welch test allows unequal variances and answers a question about **mean income**, while the income-band chart reports **observed payment-difficulty rates** by group. The two analyses answer different questions. The 7% test uses the notebook's hypothetical reference, and the observed rate exceeded it by **1.07 percentage points**. [Hypothesis testing notebook](notebooks/06_Hypothesis_testing.ipynb)

## 7. Final findings and recommendations

Assess repayment capacity alongside loan obligations, external scores, and prior application outcomes. Use further verification when several indicators suggest elevated risk, and use demographic comparisons for portfolio and fairness monitoring. Read segment rates alongside their sample sizes. The grouped results and correlations describe observational associations and cannot establish causation. [Final insights and recommendations](notebooks/07_Final_Insights_and_Recommendations.ipynb)

## Notebooks and supporting material

| Stage | Notebook | Complete presentation | Figure walkthrough |
| --- | --- | --- | --- |
| 1 | [Data cleaning](notebooks/01_Data_cleaning.ipynb) | [Slides](presentation/01_Data_cleaning_Complete.pptx) | [Figures](visualizations/01_Data_cleaning_Visual_Analysis.pptx) |
| 2 | [Applicant exploration](notebooks/02_Credit_List.ipynb) | [Slides](presentation/02_Credit_List_Complete.pptx) | [Figures](visualizations/02_Credit_List_Visual_Analysis.pptx) |
| 3 | [Historical loans](notebooks/03_Previous_Loan_Analysis.ipynb) | [Slides](presentation/03_Previous_Loan_Analysis_Complete.pptx) | [Figures](visualizations/03_Previous_Loan_Analysis_Visual_Analysis.pptx) |
| 4 | [Integration](notebooks/04_Data_Integration.ipynb) | [Slides](presentation/04_Data_Integration_Complete.pptx) | [Figures](visualizations/04_Data_Integration_Visual_Analysis.pptx) |
| 5 | [Multivariate analysis](notebooks/05_Multivariate_Correlation.ipynb) | [Slides](presentation/05_Multivariate_Correlation_Complete.pptx) | [Figures](visualizations/05_Multivariate_Correlation_Visual_Analysis.pptx) |
| 6 | [Hypothesis tests](notebooks/06_Hypothesis_testing.ipynb) | [Slides](presentation/06_Hypothesis_testing_Complete.pptx) | [Figures](visualizations/06_Hypothesis_testing_Visual_Analysis.pptx) |
| 7 | [Final insights](notebooks/07_Final_Insights_and_Recommendations.ipynb) | [Slides](presentation/07_Final_Insights_and_Recommendations_Complete.pptx) | [Module overview](visualizations/07_Final_Insights_and_Recommendations_Visual_Analysis.pptx) |

[Technical notebook guide](documentation/credit_risk_exact_notebook_guide.docx) · [Multivariate results](results/multivariate_results/Multivariate_Analysis_Results.pptx) · [Correlation results](results/correlation_results/Correlation_Analysis_Results.pptx) · [Hypothesis testing results](results/hypothesis_testing_results/Hypothesis_Testing_Results.pptx)

## Reproduce the analysis

This checkout includes saved notebook outputs and supporting documents. A fresh run requires `credit_risk_applicants.csv`, `credit_risk_previous_loans.csv`, and `credit_risk_metadata.csv`. Place them in `raw/` and update the reads in Notebook 01 to point there. Preserve the metadata read's Windows-1252 encoding. Point downstream notebooks' local paths to your `cleaned_data/` directory and create any required output folders before running the notebooks in order. Notebook 05 exports its segment and correlation tables under `cleaned_data/analysis_results/`.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```
