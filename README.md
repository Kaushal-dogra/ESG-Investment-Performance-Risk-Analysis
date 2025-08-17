# ESG-Investment-Performance-Analysis  

This project analyzes the relationship between **Environmental, Social, and Governance (ESG) metrics** and **stock performance**.  
By combining **S&P 500 ESG Risk Ratings** with historical stock data (Apple, Tesla, Microsoft, S&P 500 index), the study investigates ESG–return dynamics, portfolio resilience, and predictive modeling.  

---

## Research Objectives  
- Do ESG scores correlate with daily/weekly stock returns?  
- Do high-ESG stocks exhibit different risk–return profiles than low-ESG stocks?  
- Which ESG components (Environmental, Social, Governance) impact performance most?  
- Can machine learning models effectively predict returns using ESG + technical factors?  
- How do ESG-based trading strategies perform compared to benchmarks?  

---

##  Data Sources  
- **ESG Data**: S&P 500 ESG Risk Ratings (Kaggle)  
- **Stock Data**: Historical data for Apple, Tesla, Microsoft, and S&P 500 index (Yahoo Finance)  

---

##  Methodology  

### 1. Data Preprocessing  
- Cleaning, normalization, and feature engineering  
- Merging ESG metrics with financial/technical indicators  

### 2. Statistical Analysis  
- Correlation analysis & T-tests (high vs. low ESG groups)  
- Multicollinearity check (VIF)  
- **Quantified ESG risk–return link**, isolating sector & market effects  

### 3. Machine Learning Models  
- Linear Regression, Random Forest, Gradient Boosting, Neural Networks  
- **Achieved R² = 0.68** when combining ESG + technical factors  
- Feature importance ranking to assess ESG contribution  

### 4. Advanced Analysis  
- Principal Component Analysis (PCA)  
- Time-series prediction visualization  
- **10K-run Monte Carlo simulations**, showing volatility reduction in high-ESG portfolios  

### 5. Trading Strategy Backtesting  
- Buy & Hold  
- Momentum  
- Mean Reversion  
- Threshold-based ESG strategy  

---

##  Key Findings  
1. Minimal direct correlation between ESG metrics and short-term stock returns  
2. High-ESG portfolios showed **lower volatility** and better resilience under stress  
3. Technical indicators dominated short-term predictive power, ESG improved risk-adjusted returns  
4. RF, GB, and Neural Network models achieved **R² up to 0.68** with ESG + technical features  
5. **Buy & Hold** outperformed other strategies, but ESG-based approaches improved stability  
6. Monte Carlo simulations highlighted wide variability, but high-ESG portfolios were consistently less risky  

---

##  Tech Stack  
- **Languages**: Python  
- **Libraries**: Pandas, NumPy, scikit-learn, yfinance, matplotlib, seaborn  
- **Models**: Linear Regression, Random Forest, Gradient Boosting, Neural Networks  
- **Tools**: Jupyter Notebook, Kaggle, Yahoo Finance API  

---

##  Key Insight  
While ESG metrics alone have **limited short-term predictive power**, integrating them with technical indicators enhances **portfolio stability, reduces volatility, and improves risk-adjusted returns**.  

---
