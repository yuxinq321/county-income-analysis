# A Multiple Linear Regression Analysis of Median Household Income Across U.S. Counties

## Overview

This collaborative academic project examines factors associated with median household income across 704 U.S. counties using socioeconomic, housing, demographic, education, employment, transportation, and access variables.

## Methodology

Implemented in R, the analysis includes data cleaning, exploratory analysis, multiple linear regression, variance inflation factor checks, regression diagnostics, and response transformation evaluation. AIC-based selection and 10-fold cross-validation compare candidate models, including a quadratic unemployment term.

## Key Findings

- The full quadratic model explained **R² = 86.27%** of the variation in median household income, with **adjusted R² = 0.8603**.
- 10-fold cross-validation RMSE was **$6,861.87**.
- Including a quadratic unemployment term captured the nonlinear association with income and improved both AIC and 10-fold cross-validation RMSE compared with the corresponding linear model.
- Median rent, home value, bachelor's degree attainment, homeownership, broadband access, and the under-18 share were positively associated with income.
- Uninsured and 65-and-older population rates were negatively associated with income.
- These findings identify county-level associations and do not establish causality.

## Project Files

- [R analysis](County_Income_Analysis_Code.rmd)
- [County dataset](County_Data.csv)
- [Final project report](County_Income_Analysis_Report.pdf)

## How to Run

Open `County_Income_Analysis_Code.rmd` in RStudio and knit to PDF. Keep `County_Data.csv` in the project directory, install `car`, `lmtest`, `MASS`, and `leaps`, and ensure LaTeX is available.
