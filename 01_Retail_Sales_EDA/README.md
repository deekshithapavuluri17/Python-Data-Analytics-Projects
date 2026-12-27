# Project 01: Exploratory Data Analysis (EDA) on Retail Sales Data

## Project Overview
This project analyzes 1,000 retail transactions across **Electronics**, **Clothing**, and **Beauty** to uncover revenue trends, customer purchasing patterns, and actionable business recommendations.

## Tools & Libraries Used
- **Python 3**
- **Pandas & NumPy** (Data cleaning, feature engineering, aggregations)
- **Matplotlib & Seaborn** (Time-series line plots, bar charts, heatmaps)

## Key Findings
- **Overall Performance:** Generated **$456,000** in total revenue across **1,000 orders** (**2,514 units sold**), with a mean order value of **$456.00** and a median order value of **$135.00**.
- **Category Leaders:** **Electronics** led total revenue (**$156,905**), **Clothing** led order volume (**351 orders**), and **Beauty** achieved the highest average order value (**$467.48**).
- **Time Trends:** In 2023, **May ($53,150)** and **October ($46,580)** were peak months, while **September ($23,620)** was the slowest. **Saturday** was the strongest shopping day (**$78,815**).
- **Customer Segments:** **46–55 (Mature)** shoppers contributed the highest total spend (**$100,690**), **26–35 (Young Adults)** dominated Clothing (**$39,975**), and **18–25 (Gen Z)** recorded the highest average order value (**$500.30**).

## Files in This Folder
- `01_retail_sales_eda.ipynb` — Complete Jupyter Notebook with code, statistical summaries, and visualizations
- `retail_sales_dataset.csv` — Raw dataset
- `cleaned_retail_sales.csv` — Processed dataset with parsed dates and age-group features
- `retail_sales_dashboard.png` — 4-panel Executive Summary Dashboard

![Retail Sales Dashboard](retail_sales_dashboard.png)