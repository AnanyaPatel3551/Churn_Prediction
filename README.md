<p align="center">
  <h1 align="center">📊 Customer Churn Prediction</h1>
  <h3 align="center">Turning Data into Retention Strategy</h3>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Model-Logistic%20Regression-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Recall%20Optimized-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

<p align="center">
  <b>End-to-end ML pipeline to predict customer churn and enable proactive retention strategies.</b>
</p>

---

<p align="center">
  <strong>Accuracy:</strong> 0.81 &nbsp;&nbsp;|&nbsp;&nbsp;
  <strong>Recall (Churn):</strong> 0.56 &nbsp;&nbsp;|&nbsp;&nbsp;
  <strong>Model Selected:</strong> Logistic Regression
</p>

---

## 🧠 The Business Problem

Customer churn is one of the biggest challenges for subscription-based companies.

Every churned customer represents:
- Lost revenue  
- Higher acquisition cost  
- Reduced lifetime value  

The question is not just:

> “Can we predict churn?”

But rather:

> “Can we identify at-risk customers early enough to act?”

This project answers that question using machine learning.

---

## 🎯 Project Objective

✔ Predict whether a customer will churn  
✔ Rank customers by churn probability  
✔ Identify high-risk segments  
✔ Recommend business actions to reduce churn  

This is a **supervised binary classification problem**.

---

## 🏗️ Project Architecture

Raw Data
↓
Data Cleaning
↓
Exploratory Data Analysis
↓
Feature Engineering
↓
Model Training (Logistic Regression & Random Forest)
↓
Model Evaluation (Precision, Recall, F1)
↓
Threshold Tuning
↓
Business Insights


---

## 📂 Dataset Snapshot

- 📌 7,043 customer records
- 📌 20+ features (demographics, services, billing)
- 📌 Imbalanced target variable (more non-churn than churn)

Key features:
- Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Payment Method

---

## 📊 Exploratory Insights

From EDA, we discovered:

🔹 Customers with short tenure churn more  
🔹 Month-to-month contracts have the highest churn rate  
🔹 Higher monthly charges increase churn likelihood  
🔹 Fiber optic users show elevated churn risk  

These insights guided feature engineering and model selection.

---

## 🤖 Model Comparison

| Metric | Logistic Regression | Random Forest |
|--------|--------------------|---------------|
| Accuracy | 0.81 | 0.79 |
| Precision | 0.66 | 0.64 |
| Recall | **0.56** | 0.49 |
| F1-score | **0.61** | 0.56 |
| Missed Churners | **164** | 190 |

### 🏆 Final Model: Logistic Regression

Although Random Forest is more complex, Logistic Regression:

- Achieved higher recall
- Missed fewer churn customers
- Was more interpretable
- Allowed better threshold tuning

Model selection was based on **business impact**, not model complexity.

---

## 📈 Why Recall > Accuracy

In churn prediction:

- ❌ Missing a churner = Lost customer
- ⚠️ False alarm = Minor incentive cost

Therefore:

> The cost of false negatives is higher than false positives.

Recall was prioritized to maximize business value.

---

## 🎯 Threshold Strategy

Instead of using a fixed 0.5 cutoff:

- Customers with churn probability > 0.7 were flagged as **high-risk**
- This creates a focused retention list
- Enables prioritization based on risk confidence

Machine learning output → Business action.

---

## 💼 Business Impact

With this model, a company can:

✔ Identify high-risk customers before churn  
✔ Offer targeted retention incentives  
✔ Promote long-term contracts  
✔ Improve onboarding for new users  
✔ Allocate retention budget more effectively  

Even a small reduction in churn can significantly increase annual revenue.

---

## 🛠️ Tech Stack

- Python  
- Pandas & NumPy  
- Matplotlib & Seaborn  
- Scikit-learn  
- Git & GitHub  

---

## 📌 Future Enhancements

- Hyperparameter tuning
- ROC-AUC optimization
- Cost-sensitive learning
- Streamlit deployment
- Real-time churn monitoring dashboard

---

## 👩‍💻 Author

Built as part of a structured machine learning journey focused on:

- Strong fundamentals  
- Business-aligned modeling  
- Clear technical communication  
- End-to-end project ownership  

If you’re reviewing this project, thank you for your time.

Feedback is always welcome.

