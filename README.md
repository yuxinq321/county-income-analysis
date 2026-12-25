# county-income-analysis

An R analysis of the relationship between median household income and socioeconomic and demographic characteristics across 704 U.S. counties.

## Project files

- `Final_Project_code.Rmd` — data cleaning, exploratory analysis, multiple linear regression, model diagnostics, model selection, and 10-fold cross-validation.
- `County_Data.csv` — county-level source data used by the analysis.
- `STAT425_Final_Project_Report.pdf` — final project report with results and interpretation.

The R Markdown file applies the documented corrections for Richmond County, NY; Benton County, MO; Cass County, IN; and Neosho County, KS before fitting the models.

## Run the analysis

Open `Final_Project_code.Rmd` in RStudio and select **Knit**. The R Markdown document reads `County_Data.csv` from the project directory. It uses the R packages `car`, `lmtest`, `MASS`, and `leaps`; PDF rendering also requires a LaTeX installation.

## Summary

The final model includes all 11 predictors and a quadratic unemployment-rate term. It explains about 86.27% of the observed variation in county median household income. The analysis is observational, so the reported relationships are associations and do not establish causation. Remaining heteroscedasticity and non-normal residuals mean conventional inference should be interpreted cautiously.
