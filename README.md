# 🏘️ Airbnb Stock Price Prediction

A machine learning project focused on predicting **Airbnb (ABNB)** stock prices using regression models, technical indicators, and historical market data.

---

## 📌 Project Overview

This project builds a complete workflow for stock price forecasting, including data preprocessing, exploratory analysis, feature engineering, model training, and evaluation.  
The goal is to understand market behavior and generate accurate price predictions.

---

## 🧰 Tech Stack

- **Language:** Python  
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn  
- **Environment:** Jupyter Notebook / Google Colab  

---

## 🔄 Workflow Summary

### 1. Data Collection
Historical Airbnb stock data imported from **Yahoo Finance** containing:

- Date  
- Open  
- High  
- Low  
- Close  
- Adj Close  
- Volume  

---

### 2. Exploratory Data Analysis (EDA)

- Price trends over time  
- Volatility and daily returns  
- Volume patterns  
- Correlation analysis  

---

### 3. Feature Engineering

- Moving Averages (MA7, MA14, MA30)  
- Lag features  
- Volatility metrics (rolling standard deviation)  
- Date-based features (day, month, quarter)  
- Normalization for machine learning compatibility  

---

### 4. Modeling

Models used:

- Linear Regression (baseline model)  
- Random Forest Regressor (best performance)  

---

### 5. Evaluation

**Metrics used:**

- RMSE  
- MAE  
- R²  

**Result:**  
Random Forest achieved the highest accuracy and provided more stable predictions.

---

### 6. Prediction

- Generated short-term price forecasts  
- Analyzed feature importance influencing stock price behavior  

---

## 📈 Key Findings

- Airbnb stock exhibits seasonal patterns and volatility cycles  
- Feature engineering significantly improves prediction accuracy  
- Random Forest outperforms linear models due to non-linear market behavior  

---

## 🚀 Future Improvements

- Implement deep learning models (LSTM / GRU)  
- Deploy the model using Flask or Streamlit  
- Integrate real-time stock market APIs  

---
