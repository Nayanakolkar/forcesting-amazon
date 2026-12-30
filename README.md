# 📈 Amazon Stock Price Forecasting Using Machine Learning

## 📌 Project Overview

This project focuses on analyzing historical Amazon (AMZN) stock market data and forecasting future stock closing prices using Machine Learning and Time Series Forecasting techniques.

The objective is to identify historical stock price trends, understand market movements, and predict future closing prices using Linear Regression and ARIMA models.

## 🎯 Project Objectives

- Analyze historical Amazon stock market data.
- Understand stock price movements and trading volume.
- Identify trends using moving averages.
- Build machine learning models to forecast stock prices.
- Predict Amazon stock closing prices for the next 90 days.
- Visualize historical and predicted stock price trends.

## 📂 Dataset Information

**Dataset:** Amazon (AMZN) Stock Market Dataset

**Source:** Yahoo Finance (via Kaggle dataset)

Dataset: [Amazon Stocks 2025](https://www.kaggle.com/datasets/meharshanali/amazon-stocks-2025)

### Dataset Features

| Column | Description |
|---|---|
| Date | Stock trading date |
| Open | Opening stock price |
| High | Highest stock price |
| Low | Lowest stock price |
| Close | Closing stock price |
| Volume | Number of shares traded |
| Dividends | Dividend amount per share |
| Stock Splits | Stock split information |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Collection
Imported historical Amazon stock market data using the Kaggle dataset.

### 2. Data Preprocessing
- Loaded the CSV dataset.
- Converted the Date column into datetime format.
- Created a Days feature based on the first trading date.
- Prepared closing prices for forecasting.

### 3. Exploratory Data Analysis (EDA)
- Analyzed opening, highest, lowest, and closing prices.
- Visualized trading volume over time.
- Calculated 50-day and 200-day moving averages.
- Examined historical stock price trends.

### 4. Machine Learning Models

**Linear Regression**
- Used Days as the independent variable.
- Used Close Price as the target variable.
- Split the dataset into training and testing sets.
- Trained the regression model.
- Generated predictions for the next 90 days.
- Evaluated performance using MSE and R² Score.

**ARIMA (AutoRegressive Integrated Moving Average)**
- Implemented an ARIMA time-series forecasting model.
- Used ARIMA parameters (5, 1, 0).
- Generated a 90-step forecast.
- Visualized forecasted closing prices against historical prices.

## 📊 Key Visualizations

- Amazon Historical Stock Prices
- Trading Volume Analysis
- 50-Day and 200-Day Moving Averages
- Linear Regression Forecast
- ARIMA Stock Price Forecast

## 🚀 Installation & Execution

Clone the repository:

```bash
git clone https://github.com/nayanakolkar/amazon-sales-forecasting.git
```

Navigate to the project directory:

```bash
cd amazon-sales-forecasting
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn statsmodels jupyter
```

Run the Jupyter Notebook:

```bash
jupyter notebook Forecasting_Amazon.ipynb
```

Download the dataset from Kaggle and configure its CSV path before running the notebook.

## 📈 Forecasting Period

**Prediction Horizon:** 90 days (approximately 3 months)

Two forecasting approaches are implemented:
1. Linear Regression
2. ARIMA Time Series Forecasting

## ⚠️ Disclaimer

This project is developed for educational and analytical purposes only. Stock price forecasts are estimates based on historical data and should not be considered financial or investment advice.

## 👨‍💻 Author

**Nayana Kolkar**

GitHub: [nayanakolkar](https://github.com/nayanakolkar)

---

⭐ If you find this project useful, consider giving the repository a star!
