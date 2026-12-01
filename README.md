# Task 2: Unemployment Analysis with Python

This project explores monthly unemployment-rate data for India, with a focus on changes around the first COVID-19 lockdown period in 2020.

## Included files

- `Task2_Unemployment_Analysis.ipynb` — Colab/Jupyter notebook
- `Unemployment_in_India.csv` — regional observations by rural/urban area
- `Unemployment_Rate_upto_11_2020.csv` — state-level observations through November 2020
- `requirements.txt` — Python packages used

## Run in Google Colab

Upload the notebook and both CSV files to Colab, then choose **Runtime → Run all**. Keep both CSV files in the Colab working directory. If a file cannot be found, the notebook will prompt you to upload it.

## Analysis

The notebook standardizes column names and dates, checks missing values and duplicates, plots monthly unemployment-rate trends, compares January–February 2020 with April–May 2020, and identifies states with the largest average increase in that comparison.

The reported monthly values are simple averages of the available observations. They are descriptive summaries, not population-weighted national unemployment estimates and do not establish that COVID-19 alone caused the observed changes.
