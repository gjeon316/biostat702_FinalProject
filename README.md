# BIOSTAT 702 - Final Project: Scriptural Literalism and Climate Change Concern
Author: Gaeun Jeon
Date: December 14, 2026

## Purpose
This project analyzes the association between scriptural literalism ($X$) and concern about climate change ($Y$), while evaluating how education level ($Z$) modifies this relationship among U.S. adults.

## Data Source
* Data were obtained from the Pew Research Center’s American Trends Panel (ATP) Wave 106 dataset (`ATP W106.sav`).
* Starting from 10,156 respondents and filtering out refused responses (`99`, excluding 215 respondents), the final analytic sample consists of $N = 9,941$ respondents.

## File Structure
* `GJeon_Final_Code.Rmd`: main R Markdown source file containing data cleaning, descriptive statistics, statistical tests (Chi-square, unadjusted logistic regression, Cochran–Mantel–Haenszel, and Breslow–Day tests), subgroup-specific odds ratios, and `gt` table generation
* `GJeon_Final_Code.html`: knitted HTML output of the analysis code
* `GJeon_Final_Report.Rmd`: R Markdown source file for the final narrative report
* `GJeon_Final_Report.docx`: final formatted narrative report presenting the study introduction, statistical methods, results, discussion, references, and AI disclosure
* `README.md`: project documentation

## How to Reproduce
1. Ensure R, RStudio, and Pandoc are installed.
2. Get the Pew Research Center American Trends Panel Wave 106 dataset `ATP W106.sav` in `W106_Aprl22`.
3. Install the required R packages by running:
   ```r
   install.packages(c("tidyverse", "haven", "gt", "tableone", "epitools", "DescTools", "rmarkdown", "knitr"))