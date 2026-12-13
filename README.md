# Quantitative Data Analysis with R

### Exploratory Data Analysis of the Diamonds Dataset

An independent data analysis project completed using **R, RStudio, R Markdown, and ggplot2**, as part of my MSc Artificial Intelligence studies at Brunel University London.

## Project Overview

This project explores the `diamonds` dataset available in the `ggplot2` R package. The dataset contains approximately 54,000 diamond observations, including information about prices, carat weights, cut quality, colour, clarity, and physical dimensions.

The project focuses on applying foundational quantitative data analysis techniques to understand the dataset's structure, distributions, data quality, and relationships between variables.

## Weekly Lab Portfolio

This repository documents my practical learning and development in quantitative data analysis using R and RStudio as part of my MSc Artificial Intelligence programme at Brunel University London.

Each lab contains reproducible R Markdown analysis, statistical interpretations and an HTML report.

### Week 1 — Exploratory Data Analysis

**Dataset:** Diamonds (`ggplot2`)

**Topics:** Data exploration, descriptive statistics, data quality assessment and statistical visualisation.

- [View Week 1 Report](https://tokonikunoun.github.io/quantitative-data-analysis-r/)

- [View Week 1 R Markdown Source](https://github.com/tokonikunoun/quantitative-data-analysis-r/blob/main/independent-practice-1.Rmd)

### Week 2 — Confidence Intervals and Statistical Distributions

**Dataset:** Auto MPG (UCI Machine Learning Repository)

**Topics:** Statistical distributions, confidence intervals for means and proportions, confidence levels and statistical inference.

- [View Week 2 Report](https://tokonikunoun.github.io/quantitative-data-analysis-r/week-02/independent-practice-2.html)

- [View Week 2 Lab Files](https://github.com/tokonikunoun/quantitative-data-analysis-r/tree/main/week-02)

### Week 3 — Hypothesis Testing in R

**Dataset:** Wisconsin Breast Cancer dataset

**Topics:** Proportion tests, confidence intervals, Welch’s two-sample t-test and Q–Q plots.

- [View Week 3 Report](https://tokonikunoun.github.io/quantitative-data-analysis-r/week-03/independent-practice-3.html)
- [View Week 3 Lab Files](https://github.com/tokonikunoun/quantitative-data-analysis-r/tree/main/week-03)
---

*Additional weekly labs will be added as I progress through the module.*

## Objectives

The analysis is organised around five objectives:

1. **Data exploration:** Examine the dataset's structure, dimensions, variables, and data types.
2. **Data validation:** Compare observed values with documented ranges and investigate potential inconsistencies.
3. **Descriptive statistics:** Produce appropriate numerical summaries for categorical and continuous variables.
4. **Data visualisation:** Create informative plots to explore distributions and patterns.
5. **Exploring relationships:** Investigate associations between categorical and continuous variables.

## Tools and Technologies

- **R:** Statistical programming and data analysis
- **RStudio:** Integrated development environment
- **ggplot2:** Data visualisation and dataset access
- **R Markdown:** Reproducible analysis and reporting
- **Git and GitHub:** Version control and project documentation

## Dataset

**Dataset:** `diamonds`  
**Source:** ggplot2 R package  
**Observations:** Approximately 54,000  
**Variables:** 10

The dataset includes diamond price, carat, cut, colour, clarity, depth, table, and physical dimensions (`x`, `y`, `z`).

## Methodology

The project follows an exploratory data analysis workflow:

1. Load and inspect the dataset.
2. Verify variable definitions and investigate documented value ranges.
3. Calculate numerical summaries appropriate to each variable type.
4. Generate labelled statistical visualisations.
5. Explore relationships between variables.
6. Document observations and limitations.

## Reproducing the Analysis

Clone this repository and open the RStudio project.

Install the required package if necessary:

```r
install.packages("ggplot2")
```

Load the package and dataset:

```r
library(ggplot2)
data("diamonds")
```

Open the R Markdown analysis file and run its code chunks or knit the document to reproduce the report.

## Skills Demonstrated

- Exploratory data analysis
- Descriptive statistics
- Data quality assessment
- Categorical and numerical data handling
- Statistical visualisation
- R programming
- Reproducible analytical reporting

## Academic Context

**University:** Brunel University London  
**Programme:** MSc Artificial Intelligence  
**Module:** CS5701 — Quantitative Data Analysis  
**Project type:** Independent practical exercise

This repository documents my independent learning and practical application of quantitative data analysis techniques.

## Author

Tokoni Kunoun

MSc Artificial Intelligence  
Brunel University London
