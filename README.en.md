# Price Forecasting Competition Using Data & AI

**2024 Agricultural Product Price Forecasting Challenge**

> **Excellence Award** — *President of KSAI (Korean Society of Artificial Intelligence)*
> **Prize:** KRW 5,000,000

---

## 📌 Overview

* **Organized by:** Digital Platform Government Committee, Ministry of Agriculture
* **Hosted by:** aT (Korea Agro-Fisheries & Food Trade Corp.), NIA
* **Sponsored by:** KSAI
* **Period:** Oct 1, 2024 – Nov 14, 2024
* **Participation:** Solo (Individual)

### 🎯 Objective

Predict daily prices of **10 key agricultural commodities**
(Cabbage, Radish, Onion, Apple, Pear, Dried Red Pepper, Peeled Garlic, Potato, Green Onion, Lettuce)
using data-driven and AI-based modeling.

---

## 🛠 Round 1 — Baseline Modeling

### Approach

* **Tree-based models without scaling** to preserve raw-price characteristics
* **Two model designs**:

  * **Single-output:** item-wise independent prediction
  * **Multi-output:** multi-target regression capturing cross-item correlations
* **Time-series learning** with combined single/multi-output models to improve robustness

### Result

* Advanced to **Round 2** based on model simplicity and predictive stability

---

## 🛠 Round 2 — Volatility-Aware Forecasting

### Key Improvements

1. **Volatility Analysis**

   * Identified extreme fluctuations in agricultural prices and limits of mean-based predictions.

2. **Three-Level Forecast Structure**

   * Generated **Upper / Middle / Lower** bounds per prediction
   * Captured upside risk, baseline trend, and downside risk

3. **Feature Engineering Using Predictions**

   * Fed three forecasts into the next time step as features
   * Added **momentum (rate of change)** to reflect trend direction

4. **Momentum-Weighted Averaging Model**

   * Applied **dynamic weights** to upper/mid/lower forecasts based on momentum
   * Produced more stable and trend-aligned predictions

5. **Interpretability Enhancement**

   * Multi-bound outputs improved scenario-based decision-making

### Result

* Advanced to **Final Round** with improved accuracy and model reliability

---

## 🛠 Final Round

* Submitted a full technical report
* Presented model logic and application potential at the **2024 Government Fair**

---

## 📈 Key Achievements

* **Excellence Award** (KSAI President’s Award)
* **KRW 5,000,000** prize
* Recognized for **practicality, originality, and high interpretability**
* Selected for presentation at a national government event

---
![img](./README_ASSETS/데이터-AI를_활용한_물가_예측_경진대회.png)