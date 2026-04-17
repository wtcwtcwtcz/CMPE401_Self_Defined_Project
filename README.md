# CMPE401_Self_Defined_Project

## Overview
This project explores time-series modeling using deep learning for financial data. The main task is to build an LSTM-based model to predict short-term stock trends using historical market data and technical indicators.

The objective is to analyze how deep learning can be applied to real-world problems and evaluate model performance under different configurations.

---

## Dataset

### Stock Market Dataset (Yahoo Finance)
- Real-world stock data (e.g., AAPL)  
- Includes Open, High, Low, Close, and Volume  
- Extended with technical indicators:
  - Moving Averages (MA5, MA15, MA30, etc.)
  - MACD
  - RSI  

### Task
- Time-series forecasting  
- Predict next-day return and trading volume  

---

## Model

### LSTM (Forecasting)
- Bi-directional LSTM  
- 2 stacked LSTM layers  
- Hidden size = 64  
- Layer normalization  
- Dual prediction heads:
  - Return prediction  
  - Volume prediction  

The model learns patterns from sequential financial data to generate future predictions.

---

## Results

### Model Performance
- Validation MAE (return): ≈ 0.0229  
- Validation MAE (log volume): ≈ 0.2503  
- Directional Accuracy: ≈ 0.55  

### Backtest Results
- MAE: ≈ 0.0313  
- RMSE: ≈ 0.0437  
- Directional Accuracy: ≈ 0.45  

---

## Improvements

1. Bi-directional LSTM  
   → Better temporal feature learning  

2. Increased model complexity (hidden size, layers)  
   → Limited improvement, risk of overfitting  

3. Learning rate scheduling + gradient clipping  
   → More stable training  

4. Feature engineering (technical indicators)  
   → Improved input representation  

---

## Key Findings

- LSTM works well for sequential financial data  
- Feature engineering is very important  
- Bigger models do not always perform better  
- Hyperparameter tuning has strong impact  
- Stock prediction is noisy and difficult  

---

## How to Run

1. Install dependencies:   pip install yfinance torch pandas numpy matplotlib scikit-learn
2. Run the program:  python main.py 
3. Input stock code and forecast horizon  

---

## Conclusion

This project shows how LSTM can be applied to real-world stock prediction. The model can capture trends but still faces challenges due to market uncertainty.

Future improvements may include:
- Transformer-based models  
- Multi-market data  
- Better generalization    
