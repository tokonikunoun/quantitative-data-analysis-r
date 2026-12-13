# Week 3 — Hypothesis Testing in R

This independent practice uses the Wisconsin Breast Cancer dataset to estimate the proportion of benign tumours and compare mean tumour radius between benign and malignant samples.

[View the knitted HTML report](independent-practice-3.html) · [View the R Markdown source](independent-practice-3.Rmd) · [View the dataset](BreastCancer_Wisconsin.csv)

## Findings

- **Benign tumour proportion.** Of 569 tumours, 357 (62.74%) were classified as benign. The 95% confidence interval was 58.61% to 66.70%. The sample provided insufficient evidence that the population proportion differed from 60% (\(p = 0.1963\)).
- **Mean radius by diagnosis.** The malignant group had a higher sample mean radius than the benign group (17.46 versus 12.15). A Welch two-sample t-test found evidence of a difference in population means (\(p < 2.2 \times 10^{-16}\)).

## Methods

The analysis uses descriptive summaries, a diagnosis bar chart, a grouped boxplot and normal Q–Q plots. It applies a one-sample proportion test and a Welch two-sample t-test.

## Reproduce the report

Keep the CSV in the same folder as `independent-practice-3.Rmd`. Open the R Markdown file in RStudio and select **Knit** to generate the HTML report.