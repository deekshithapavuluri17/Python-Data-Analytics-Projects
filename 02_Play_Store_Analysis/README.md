# Project 02: Unveiling the Android App Market (Google Play Store Analysis)

## Overview
End-to-end data cleaning, exploratory data analysis (EDA), and user sentiment analysis across **9,659 Android applications** (33 categories) and **64,295 user reviews** (**37,427** valid text reviews) from the Google Play Store.

## Key Findings
* **Market Composition:** **92.17%** of apps (**8,903**) are Free, while **7.83%** (**756**) are Paid.
* **Supply vs. Demand:** **FAMILY** has the highest app supply (**1,832** apps), followed by **GAME** (**959**) and **TOOLS** (**827**). However, **GAME** (**13.88B** installs) and **COMMUNICATION** (**11.04B** installs) lead total user downloads.
* **Paid App Quality & Sentiment:** Paid apps achieve higher ratings (**4.26** mean / **4.40** median vs. **4.17** mean / **4.30** median for Free apps) and significantly higher positive review sentiment (**78.1%** Positive vs. **64.1%** Positive for Free apps).
* **Pricing Skew:** Paid app prices have a median of **$2.99** (IQR: **$1.49 – $4.99**), while novelty apps priced at **$399.99 – $400.00** pull the mean price up to **$14.05**.

## Executive Dashboard
![Google Play Store Dashboard](playstore_dashboard.png)

## Files in This Folder
* `02_play_store_analysis.ipynb` — Complete Jupyter Notebook with data cleaning, merging, EDA, and visualization code
* `apps.csv` & `user_reviews.csv` — Raw Google Play Store datasets
* `cleaned_apps.csv` & `cleaned_user_reviews.csv` — Processed datasets ready for modeling/BI
* `playstore_dashboard.png` — 4-panel Executive Summary Dashboard