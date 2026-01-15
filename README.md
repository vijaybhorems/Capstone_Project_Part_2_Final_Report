# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using advanced machine learning techniques. Leveraging a real-world dataset from Kaggle, the goal is to build accurate and reliable classification models that can effectively distinguish fraudulent transactions from legitimate ones — helping improve financial security and reduce economic losses.

---

## 🎯 Objectives

- Develop and evaluate multiple machine learning models for fraud detection
- Address challenges posed by highly imbalanced transactional data
- Optimize models for both performance and practical deployment
- Identify the most effective algorithms for real-world fraud detection systems

---

## ❓ Research Question

> Can the application of Logistic Regression and advanced machine learning models significantly improve the detection of fraudulent credit card transactions?

---

## 📂 Dataset

**Source:** Kaggle — *Credit Card Fraud Detection*  
**Link:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud  

**Description:**
- 284,807 transactions made by European cardholders (September 2013)
- 30 anonymized features (PCA-transformed)
- Additional features: `Time`, `Amount`
- Target variable: `Class` (0 = Legitimate, 1 = Fraud)
- Highly imbalanced dataset (~0.17% fraud cases)

---

## 🧠 Models Implemented

- Logistic Regression
- AdaBoost
- Random Forest
- XGBoost
- LightGBM
- CatBoost

Each model was evaluated in both **base** and **optimized** configurations.

---

## 🔬 Methodology

1. **Data Exploration**
   - Initial inspection of dataset structure and distributions

2. **Preprocessing**
   - Checked for missing values and outliers
   - No resampling applied despite class imbalance

3. **Exploratory Data Analysis (EDA)**
   - Analyzed transaction amounts and temporal behavior
   - Correlation analysis among features

4. **Model Development**
   - Trained baseline models
   - Performed hyperparameter tuning for performance improvement

5. **Evaluation Metrics**
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Precision–Recall AUC (PR AUC)

---

## 🏆 Key Results

| Model        | PR AUC (Optimized) | Strengths |
|-------------|------------------|-----------|
| **CatBoost** | **0.8931** | Best balance of precision & recall |
| **Random Forest**     | **0.8724** | Excellent detection capability |
| LightGBM         | 0.8699 | Major improvement after tuning |
| XGBoost (Base)   | — | Fastest training (0.4263 sec) |

**Key Insight:**  
While most models achieved high accuracy, **PR AUC and recall** proved to be the most critical metrics due to the high cost of false negatives in fraud detection. Optimized ensemble models consistently delivered the best performance.

---

## 🚀 Next Steps

- Further hyperparameter optimization and ensemble stacking
- Advanced feature engineering
- Integration into real-time transaction processing systems
- Testing scalability across global transaction environments

## To Run

Please create a directory named data under project root directory (at the same level as images) and place the downloaded creditcard.zip file under data folder.
