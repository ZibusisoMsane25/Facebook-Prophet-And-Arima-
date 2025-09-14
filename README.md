# Facebook Prophet and ARIMA Modelling  

This repository contains a project on time series forecasting using two methods:  

- **Facebook Prophet**  
- **ARIMA (AutoRegressive Integrated Moving Average)**  

## 📂 Project Overview  

The goal of this project is to demonstrate how different forecasting models can be applied to time series data, compared, and evaluated. The work follows the data science lifecycle:  

1. Data Upload & Extraction  
2. Data Understanding  
3. Data Preparation & Cleaning  
4. Prophet Modelling  
5. ARIMA Modelling  
6. Evaluation (MAE, RMSE, MAPE)  
7. Comparison & Conclusion  

The dataset used is a **multivariate time series** with pollution data and environmental variables. The target variable selected for forecasting is **pollution levels**.  

## ⚙️ Methods  

- **Prophet** was used to capture overall trend and seasonal effects. It requires minimal tuning and provides interpretable plots (trend, seasonality).  
- **ARIMA** was applied as a classical statistical model, suitable for stationary time series. It was fitted with training data and used to forecast test data.  

## 📊 Evaluation  

Models were evaluated using:  
- **MAE (Mean Absolute Error)** → measures average error size.  
- **RMSE (Root Mean Squared Error)** → penalizes large errors.  
- **MAPE (Mean Absolute Percentage Error)** → shows error as a percentage.  

Both models were compared directly on the test dataset, and the better model was identified based on lower error values.  

## ✅ Conclusion  

The comparison shows how Prophet and ARIMA can complement each other. Prophet provides more interpretable insights into trend and seasonality, while ARIMA can perform strongly in short-term forecasting. Including both highlights the strengths and limitations of statistical vs machine-learning approaches in time series.  
