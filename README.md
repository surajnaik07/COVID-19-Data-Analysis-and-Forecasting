# COVID-19 Data Analysis and Forecasting

## Project Overview
This project analyzes worldwide and India-specific COVID-19 trends using Python. It explores confirmed cases, deaths, recoveries, and active cases and uses time-series forecasting to predict confirmed cases for the next seven days.

## Project Objectives
- Analyze COVID-19 data using Python and Pandas.
- Explore worldwide and India-specific COVID-19 trends.
- Create interactive visualizations using Plotly.
- Build a time-series forecasting model using Facebook Prophet.
- Predict worldwide confirmed COVID-19 cases for the next seven days.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Facebook Prophet
- Google Colab

## Project Structure
```text
COVID-19-Data-Analysis-and-Forecasting/
├── data/
│   ├── covid_19_clean_complete.csv
│   ├── india_covid_data.csv
│   └── other_countries_covid_data.csv
├── notebooks/
│   └── COVID_19_Analysis.ipynb
├── outputs/
├── README.md
└── requirements.txt
```

## Analysis Performed
1. Dataset loading and exploration.
2. Data cleaning and preprocessing.
3. Worldwide COVID-19 trend analysis.
4. India-specific COVID-19 analysis.
5. Daily new cases, deaths, and recoveries analysis.
6. Recovery and death rate analysis.
7. Interactive Plotly visualizations.
8. Seven-day forecasting using Facebook Prophet.

## Forecasting
Facebook Prophet was used to forecast worldwide confirmed COVID-19 cases for seven days beyond the final date in the dataset.

## Dataset Information
The dataset contains historical COVID-19 information, including confirmed cases, deaths, recoveries, and active cases across countries and regions.

The analysis uses data from January 22, 2020, to July 27, 2020.

The India and other-country CSV files were created by splitting the original consolidated dataset to demonstrate multiple-file processing with Pandas.

## Conclusion
This project demonstrates how Python libraries can be used for exploratory data analysis, interactive visualization, and time-series forecasting of historical COVID-19 trends.

## Author
Suraj Naik


## Project Visualizations

### 1. Worldwide COVID-19 Trends
![Worldwide Trends](outputs/worldwide_covid_trends.png)

### 2. COVID-19 Trends in India
![India Trends](outputs/india_covid_trends.png)

### 3. Top 10 Countries
![Top 10 Countries](outputs/top_10_countries.png)

### 4. Seven-Day Forecast
![COVID-19 Forecast](outputs/covid_7_day_forecast.png)
