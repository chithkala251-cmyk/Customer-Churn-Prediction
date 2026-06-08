# 📉 Customer Churn Prediction

A machine learning project to predict whether a telecom customer is likely to churn (leave the service), using the IBM Telco Customer Churn dataset. Built as part of the Codec Technologies Data Science Internship.

---

## 🎯 Objective

Identify customers at risk of churning so that telecom companies can take proactive retention actions — reducing revenue loss and improving customer satisfaction.

---

## 📁 Dataset

- **Source:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Size:** 7,043 rows × 21 columns
- **Features:** Customer demographics, account information, subscribed services, monthly/total charges, tenure, contract type, payment method
- **Target:** `Churn` (Yes / No)

---

## 🔧 Project Pipeline

| Stage | Description |
|-------|-------------|
| **Stage 1** | Data Loading & Overview |
| **Stage 2** | Exploratory Data Analysis (EDA) |
| **Stage 3** | Data Preprocessing & Encoding |
| **Stage 4** | Handling Class Imbalance with SMOTE |
| **Stage 5** | Model Building & Training |
| **Stage 6** | Model Evaluation |
| **Stage 7** | Feature Importance & Conclusion |

---

## 🛠️ Technologies Used

- **Language:** Python 3
- **Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn, imbalanced-learn, xgboost
- **Environment:** Jupyter Notebook

---

## 🤖 Models Trained

- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

All models trained on SMOTE-balanced, StandardScaler-normalized data.

---

## 📊 Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| **Random Forest** | **0.7740** | **0.5711** | 0.6016 | **0.5859** | **0.8113** |
| Logistic Regression | 0.7484 | 0.5213 | **0.6551** | 0.5806 | 0.8006 |
| XGBoost | 0.7584 | 0.5421 | 0.5856 | 0.5630 | 0.8016 |

### 🏆 Best Model: Random Forest
Random Forest achieved the highest **F1-Score (0.5859)** and **ROC-AUC (0.8113)**. In churn prediction, Recall is critical — missing a churner costs more than a false alarm — and Random Forest balanced this best across all three models.

---

## 🔍 Key EDA Findings

- Customers on **month-to-month contracts** showed significantly higher churn rates
- Customers with **shorter tenure** were more likely to leave
- **Higher monthly charges** were associated with increased churn probability
- Certain **payment methods** showed notably higher churn behavior

---

## ⚙️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/customer-churn-prediction.git
   cd customer-churn-prediction
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
   ```

3. Place the dataset file `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the project folder

4. Open and run the notebook:
   ```bash
   jupyter notebook customer_churn_prediction.ipynb
   ```

---

## 📌 Business Impact

This model helps telecom companies:
- Proactively identify and retain at-risk customers
- Reduce customer acquisition costs by improving retention
- Design targeted offers for high-risk customer segments
- Improve long-term revenue and customer satisfaction
