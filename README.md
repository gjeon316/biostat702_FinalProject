# BIOSTAT 702 - Final Project: Scriptural Literalism and Climate Change Concern
Author: Gaeun Jeon
Date: December 9, 2026

## Purpose
This project analyzes the association between scriptural literalism ($X$) and concern about climate change ($Y$), while evaluating how education level ($Z$) modifies this relationship among U.S. adults.

## Data Source
* Data were obtained from the Pew Research Center’s American Trends Panel (ATP) Wave 106 dataset (`ATP W106.sav`). 
* After filtering out refused responses (`99`), the final analytic sample consists of $N = 9,941$ respondents.

## File Structure
* `GJeon_Final_Code.Rmd`: main R Markdown source file containing all data cleaning, statistical tests (Chi-square, logistic regression, CMH, Breslow-Day), and subgroup odds ratio calculations
* `GJeon_Final_Code.html`: knitted code file
* `Analytic_Report.pdf`: final narrative report presenting the study introduction, methods, results, and discussion
* `README.md`: project documentation

## How to Reproduce
1. Ensure R and RStudio are installed.
2. Download the ATP Wave 106 dataset from Pew Research Center (`W106_Aprl22`).
3. Install the required R packages by running:
   ```r
   install.packages(c("tidyverse", "haven", "epitools", "DescTools"))