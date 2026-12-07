# Bike Rental Demand Prediction Using Machine Learning and Power BI
**Domain:** Data Analytics and Machine Learning
<img width="1353" height="760" alt="Screenshot 2026-12-07 113500" src="https://github.com/user-attachments/assets/5f3e3afd-de27-4e9b-8ac8-0c3e4a4f01aa" />

## Project Overview

This project focuses on analyzing historical bike rental data, identifying demand patterns, building predictive machine learning models, and forecasting future bike rental demand.

The project uses Python for data analysis and machine learning, while Power BI is used to develop an interactive dashboard for visualizing historical trends, model performance, and future predictions.

**Project:** Thrainex – Week 3 Predictive Analytics Using Historical Data

## Objectives

- Analyze historical bike rental demand.
- Identify hourly, monthly, seasonal, and weather-related patterns.
- Understand the impact of working days on rental demand.
- Develop machine learning models to predict bike rental demand.
- Compare model performance using evaluation metrics.
- Generate a 7-day hourly demand forecast.
- Build an interactive Power BI dashboard.

## Dataset

**Dataset:** UCI Bike Sharing Dataset

**Primary file:** `hour.csv`

- Total records: 17,379
- Total columns: 17
- Time period: January 2011 – December 2012
- Target variable: `cnt`

The target variable represents the total number of bike rentals.

### Important Features

| Feature | Description |
|---|---|
| season | Season category |
| yr | Year |
| mnth | Month |
| hr | Hour |
| holiday | Holiday indicator |
| weekday | Day of the week |
| workingday | Working-day indicator |
| weathersit | Weather category |
| temp | Normalized temperature |
| atemp | Feeling temperature |
| hum | Humidity |
| windspeed | Wind speed |
| cnt | Total bike rentals |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Power BI

## Project Workflow

1. Dataset loading and inspection.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Feature selection.
5. Chronological train-test splitting.
6. Machine learning model development.
7. Model evaluation and comparison.
8. Future demand forecasting.
9. CSV export.
10. Power BI dashboard development.

## Exploratory Data Analysis

The following analyses were performed:

- Overall bike rental demand distribution.
- Hourly rental demand.
- Monthly rental demand.
- Seasonal rental demand.
- Weather impact on rentals.
- Working-day vs. non-working-day comparison.
- Temperature vs. rental demand.
- Humidity vs. rental demand.
- Windspeed vs. rental demand.
- Feature correlation analysis.

## Machine Learning Models

Two regression models were developed:

1. Linear Regression
2. Random Forest Regression

The dataset was divided chronologically to preserve the time order and avoid random shuffling.

**Training period:** January 1, 2011 – August 6, 2012

**Testing period:** August 7, 2012 – December 31, 2012

### Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 98.87 | 133.84 | 0.6316 |
| Random Forest | 44.82 | 69.57 | 0.9005 |

### Selected Model

**Random Forest Regression**

Random Forest achieved lower MAE and RMSE values and a higher R² score than Linear Regression on the test dataset.

Therefore, Random Forest was selected for future demand forecasting.

## Future Demand Forecasting

A 7-day hourly bike rental demand forecast was generated using the trained Random Forest model.

**Forecast period:** January 1 – January 7, 2013

**Forecast records:** 168 hourly predictions

### Forecast Summary

| Metric | Value |
|---|---:|
| Forecast duration | 7 days |
| Total predictions | 168 |
| Average predicted hourly rentals | 123.95 |
| Total predicted rentals | 20,823 |

**Forecast assumption:** Future weather conditions were estimated using historical January weather patterns for each hour. Calendar features were generated for the forecast period. The year feature was set to the dataset's 2012 category because the training dataset contains only 2011 and 2012.

These values are model-generated estimates, not actual recorded rentals.

## Power BI Dashboard

An interactive Power BI dashboard was developed to present the project results.

### Dashboard Components

**KPI Cards**
- Total Rentals
- Average Rentals
- Registered Rentals
- Casual Rentals

**Historical Analysis**
- Historical Rental Demand Trend
- Hourly Rental Demand
- Monthly Rental Demand
- Seasonal Rental Demand
- Weather Impact on Rentals
- Working Day vs. Non-Working Day

**Predictive Analysis**
- Actual vs. Predicted Rentals
- 7-Day Bike Rental Demand Forecast

**Model Evaluation**
- MAE Comparison
- RMSE Comparison
- Random Forest MAE
- Random Forest RMSE
- Random Forest R² Score

**Interactive Filters**
- Historical Date Range
- Season
- Weather
- Working Day

## Project Files

The main files used in this project include:

| File | Description |
|---|---|
| `hour.csv` | Historical hourly bike rental dataset |
| `bike_rental_predictions.csv` | Future hourly demand predictions |
| `bike_rental_test_predictions.csv` | Actual and predicted test-period values |
| `bike_rental_model_metrics.csv` | Model evaluation results |
| `bike_rental_random_forest.pkl` | Saved Random Forest model |
| `Sales_Revenue_Analysis.pbix` | Example only – replace with your actual dashboard filename |

Add your actual Power BI `.pbix` file and screenshots to the repository before publishing. Include the model file if you intend to share it.

## Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Feature engineering and selection.
- Regression model development.
- Machine learning model evaluation.
- Time-based train-test splitting.
- Future demand forecasting.
- Power BI dashboard creation.
- Data storytelling and visualization.

## Conclusion

This project demonstrates how historical bike rental data can be analyzed using Python and machine learning to identify demand patterns and estimate future rental demand.

The Random Forest model achieved an R² score of 0.9005 on the held-out test dataset, outperforming the Linear Regression baseline.

The Power BI dashboard brings together historical analysis, prediction results, model evaluation, and future forecasts in one interactive report.

---

## Author

**NAGA RAJU GEDELA**

B.Tech – Computer Science and Engineering (AI & ML)

**Project:** Thrainex Week 3 – Predictive Analytics Using Historical Data



