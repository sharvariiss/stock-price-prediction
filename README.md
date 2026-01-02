# Stock Price Time-Series Analysis & LSTM Forecasting

## Overview
This project explores **time-series analysis** and **deep learning forecasting (LSTM)** on historical stock price data.
The focus is on building an end-to-end workflow:
data collection → preprocessing → visualization → model training → evaluation.

This project is designed as a learning + portfolio demonstration of how financial time series behave,
and how neural networks (LSTM) perform on noisy, non-stationary market data.

---

## Key Notebooks
- `Tata_Motors.ipynb`  
  End-to-end pipeline using **Yahoo Finance (yfinance)** data, scaling, sequence creation, and an **LSTM model**.

- `Netflix.ipynb`  
  Stock data exploration and analysis workflow applied to Netflix.

- `Bajaj_Auto.ipynb`  
  Similar analysis workflow applied to Bajaj Auto.

- `libraries.ipynb`  
  Supporting library checks / exploratory setup.

---

## Data Source
Stock price data is pulled using:
- **yfinance** (Yahoo Finance API wrapper)

Typical fields used:
- Open, High, Low, Close, Volume

---

## Methodology (High-Level)
1. **Data Collection**
   - Fetch historical daily data using `yfinance`
   - Save to CSV for reproducibility

2. **Preprocessing**
   - Use closing price series for modeling
   - Normalize using **MinMaxScaler**
   - Create sliding windows (sequences) for LSTM input

3. **Modeling**
   - Train an **LSTM-based neural network** (Tata Motors notebook)
   - Compare predicted vs actual series visually
   - Use common error metrics (MAE/RMSE where applicable)

4. **Visualization**
   - Price trend plots
   - Prediction vs actual plots

---

## Important Notes (What this project demonstrates)
- Financial time series are **highly noisy** and **non-stationary**
- Model performance can change dramatically across different time periods (“market regimes”)
- LSTM can learn short-term temporal patterns, but long-term forecasting is difficult without external signals

> This project is for educational/research demonstration and is **not** financial advice.

---

## How to Run

### 1) Create & activate a virtual environment
**Windows (PowerShell):**
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1

### 2) Install Dependecies
pip install -r requirements.txt

### 3) Launch Notebook
jupyter notebook



