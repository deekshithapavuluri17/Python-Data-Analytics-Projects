# Project 03: House Price Prediction with Linear Regression

## Overview
End-to-end supervised machine learning pipeline using **Multiple Linear Regression** (`Scikit-Learn`) to predict residential property prices from **545 housing records** across **13 structural and amenity features**.

## Methodology
* **Data Cleaning & Outlier Removal:** Applied Interquartile Range (IQR) filtering on `price` and `area` to remove extreme outliers.
* **Feature Encoding & Scaling:** Mapped binary categorical amenities (`yes`/`no` $\rightarrow$ `1`/`0`), applied one-hot encoding (`drop_first=True`) to `furnishingstatus`, split data **70% Train / 30% Test** (`random_state=100`), and normalized numeric features using `MinMaxScaler` fitted strictly on the training set.

## Model Performance & Key Price Drivers
* **Train $R^2$ Score:** `0.6517`
* **Test $R^2$ Score:** `0.6589`
* **Test RMSE:** `0.1360` (normalized scale)
* **Test MAE:** `0.0997` (normalized scale)
* **Top Positive Price Drivers:** Property `area` (`+0.324`), number of `stories` (`+0.205`), `bathrooms` (`+0.176`), `airconditioning` (`+0.091`), `prefarea` (`+0.088`), and `parking` (`+0.081`), while `unfurnished` properties carry a negative price impact (`-0.056`).

## Model Evaluation Dashboard
![House Price Prediction Dashboard](house_price_dashboard.png)

## Files in This Folder
* `03_house_price_prediction.ipynb` — Complete Jupyter Notebook with preprocessing, modeling, metrics, and diagnostic plots
* `Housing.csv` — Raw housing dataset
* `house_price_dashboard.png` — 4-panel Model Evaluation & Residual Diagnostic Dashboard