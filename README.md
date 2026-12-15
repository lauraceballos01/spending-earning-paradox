# Payday Splurge or Budget Purge? An Empirical Self-Study of the Spending-Earning Paradox

**Author:** Laura Ceballos Maíllo  
**Course:** Massive Data Mining — Pet Project (Universitat Pompeu Fabra)  

---

## Overview

Personal financial tracking is often recommended as the first step toward disciplined saving and investing, raising a practical behavioral question: **Do I spend more simply because I earn more?**

This project investigates the **Spending-Earning Paradox**—whether receiving income triggers immediate or short-term increases in personal expenditure—using an 89-day manually logged daily financial dataset recorded from **September 1 to November 28, 2026** ($N = 89$ days, $17$ income events).

---

## Methods used

Those are the three methods used to test the hypothesis:

1. **7-Day Moving Average Smoothing ($k = 7$):**  
   
2. **Z-Score Extreme Value & Supervised Outlier Analysis:**  

3. **Lagged Cross-Correlation & OLS Regression ($L = 0 \dots 7$ days):**  


---

## Key Findings

All three time-series methods refute the hypothesis that receiving income drives short-term spending increases:

1. **7-Day Moving Average Smoothing ($k = 7$):**  
   Smoothed daily expenditure drops by more than half inside post-payday weeks (**4.36€/day**, median **3.15€**) compared to baseline days outside post-payday weeks (**9.23€/day**, median **8.28€**).
2. **Z-Score Extreme Value & Supervised Outlier Analysis:**  
   Across upper-tail spike thresholds $t \in \{1.0, 1.5, 2.0\}$, extreme single-day spending spikes occur predominantly *outside* 7-day post-payday windows ($\text{FPR} > \text{TPR}$).
3. **Lagged Cross-Correlation & OLS Regression ($L = 0 \dots 7$ days):**  
   Incoming funds exhibit virtually no predictive power over expenditure on the payday itself ($L = 0$: $r = 0.0576$, $R^2 = 0.0033$) or across the following seven days ($L = 1 \dots 7$: $r \in [-0.1607, -0.1046]$, $R^2 < 0.026$).

---

## Repository Structure

```text
spending-earning-paradox/
├── data/
│   └── transactions.csv          # Cleaned daily/transaction financial records (Sept–Nov 2026)
├── notebooks/
│   └── spending_earning_analysis.ipynb  # Data preprocessing, statistical tests & figure generation
├── figures/
│   ├── fig1_ma.png               # 7-day moving average & cumulative net cash flow
│   ├── fig2_zscore.png           # Standardized daily Z-scores & TPR vs. FPR comparison
│   └── fig3_lags.png             # Lagged Pearson correlation (r) & regression fit (R^2)
├── paper/
│   ├── main.tex                  # 3-page IEEE conference paper source
│   └── main.pdf                  # Compiled IEEE report
└── README.md