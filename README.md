# County-Level Income and Socioeconomic Regression Analysis

## Overview

This collaborative academic project examines the factors associated with median household income across 704 U.S. counties. The analysis uses county-level socioeconomic, housing, demographic, education, employment, and access variables to quantify relationships with income while controlling for potential confounders.

The full project report is included in this repository.

## Methodology

The project applies data cleaning and exploratory analysis, multiple linear regression, variance inflation factors, regression diagnostics, and Box-Cox, square-root, and log transformation checks. Candidate models were compared through AIC-based stepwise selection and 10-fold cross-validation. A quadratic unemployment term was tested and retained in the final model.

## Key Findings

The full quadratic model explained 86.27% of the variation in median household income, with an adjusted R-squared of 0.8603 and a cross-validation RMSE of $6,861.87. Median gross rent, home value, bachelor's degree attainment, homeownership, broadband access, and the under-18 population were positively associated with income. Uninsured and older-population rates were negatively associated with income. Associations should be interpreted as non-causal.

## Project Files

- [R analysis](County_Income_Analysis_Code.rmd)
- [County dataset](County_Data.csv)
- [Final project report](County_Income_Analysis_Report.pdf)

## How to Run

Open `County_Income_Analysis_Code.rmd` in RStudio and knit it to PDF. Ensure `County_Data.csv` remains in the project directory and install the required R packages: `car`, `lmtest`, `MASS`, and `leaps`. PDF output requires a working LaTeX installation.
