# Asset Pricing via Machine Learning

An implementation of machine learning methods for predicting cross-sectional stock returns, inspired by **Gu, Kelly & Xiu (2020)** *"Empirical Asset Pricing via Machine Learning"*.

## 📌 Project Overview

This project applies two machine learning approaches-**AdaBoost (Gradient Boosted Trees)** and a **two-layer Neural Network (NN2)**-to predict monthly stock returns using 12 firm characteristics. The models are trained and validated on US stock data from 1957–2004 and tested out-of-sample on 2005–2020 data.

Key questions addressed:
* How well can ML models predict individual stock returns?
* Do these predictions translate into economically significant portfolio returns?
* How do the models compare on out-of-sample R², Sharpe ratio, and CAPM alpha?

## 🛠️ Tech Stack

* **Language:** Python
* **Machine Learning:** scikit-learn (HistGradientBoostingRegressor), PyTorch
* **Data:** WRDS (CRSP), Gu-Kelly-Xiu characteristics dataset, Fama-French factors
* **Analysis:** pandas, NumPy, statsmodels

## 📂 Repository Structure

* `APviaML-Final.ipynb` - Main notebook with data processing, model training, and evaluation
* `AP in ML - Data Processing and Results Report.pdf` - Detailed methodology and results report
* `data/` - Data folder
    * `ff3f.csv` - Fama-French 3 factors for CAPM alpha calculation
    * `datashare.zip` - Gu, Kelly & Xiu dataset zipped (can also download it yourself from the link below)

## 🚀 How to Run

1. **Requirements:**
   * WRDS credentials (for CRSP returns data)
   * Gu, Kelly & Xiu dataset from [https://dachxiu.chicagobooth.edu](https://dachxiu.chicagobooth.edu/download/datashare.zip) (can also unzip the uploaded file)

2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn torch statsmodels wrds keyring
   ```

3. Update WRDS credentials in the notebook and run all cells.

## 📊 Key Findings

* Despite low out-of-sample R² (~0.2%), both models generate **economically significant** long-short portfolio returns
* AdaBoost achieves a higher Sharpe ratio; NN2 shows slightly higher raw alpha
* Both models produce statistically significant CAPM alphas, confirming predictive value beyond market exposure

See the PDF report for full methodology and results.
