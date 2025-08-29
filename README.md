# Customer Lifetime Value (CLV) Prediction and Segmentation

## 📌 Project Overview
This project focuses on predicting **Customer Lifetime Value (CLV)** and segmenting customers into groups such as **High Value, Medium Value, and Low Value**. By identifying the most valuable customers, businesses can optimize **marketing campaigns, retention strategies, and personalized offers**.

---

## 📂 Dataset
The dataset contained **customer purchase history** and transaction-level details.  
Key columns after preprocessing:
- `customer_id` → Unique identifier for each customer  
- `order_date` → Date of purchase  
- `order_value` → Value of each transaction  
- `frequency` → Total number of orders by the customer  
- `recency_days` → Days since the last purchase  
- `aov` → Average Order Value  
- `total_spend` → Total spend of the customer  
- `tenure_days` → Days since first purchase  
- `mean_interpurchase_days` → Average time between purchases  
- `pred_ltv_180` → Predicted CLV for 180 days  
- `segment` → Segmentation label (High, Medium, Low)  

---

## ⚙️ Preprocessing & Feature Engineering
1. **Data Cleaning** → Removed missing values, merged customer IDs with transactions.  
2. **Feature Engineering**:
   - **Frequency** = Number of transactions  
   - **Recency** = Days since last purchase  
   - **AOV (Average Order Value)** = `total_spend / frequency`  
   - **Tenure** = Days since first purchase  
   - **Mean Interpurchase Days** = Avg time gap between purchases  

---

## 🤖 Models Used
1. **Linear Regression**
   - Baseline regression model to predict CLV.  
   - Metrics:
     - MAE  
     - RMSE  
     - R² Score  

2. **XGBoost Regressor**
   - Advanced gradient boosting model.  
   - Parameters: `n_estimators=100, learning_rate=0.1, max_depth=5`  
   - Delivered **better accuracy** compared to Linear Regression.  

---

## 📊 Model Evaluation
Example results (may vary depending on data split):
- **Linear Regression**
MAE: 8.553137978568757e-13
RMSE: 1.6727767361085146e-12
R2 Score: 1.0

- **XGBoost**
  MAE: 0.6467049328500396
RMSE: 1.0366982173879538
R2 Score: 0.9999889696668327
*(XGBoost outperformed Linear Regression in terms of accuracy and stability.)*

---

## 🏷️ Customer Segmentation
We segmented customers based on **predicted LTV**:

- **High Value Customers** → Top 33%  
- **Medium Value Customers** → Middle 33%  
- **Low Value Customers** → Bottom 33%  

### Example Segment Distribution:
| Segment       | % of Customers | Avg. Predicted LTV |
|---------------|----------------|--------------------|
| High Value    | ~20%           | High spenders      |
| Medium Value  | ~40%           | Consistent buyers  |
| Low Value     | ~40%           | Price sensitive / low activity |

---

## 🎯 Business Insights
- **Loyal Customers**: Customers with **high predicted LTV & high frequency**.  
- From our dataset, approx **28.50% of customers were classified as loyal (High Value Segment)**.  
- These customers drive the majority of revenue and should be prioritized in retention campaigns.  
- **Medium Value customers** have potential to move up with targeted offers.  
- **Low Value customers** might be churn risks but can be reactivated with discounts or personalized engagement.  

---

## 🛠️ Tools & Libraries Used
- **Python**  
- **Pandas, NumPy** → Data preprocessing & feature engineering  
- **Scikit-learn** → Linear Regression, train-test split, evaluation metrics  
- **XGBoost** → Advanced regression modeling  
- **Matplotlib / Seaborn** → Data visualization  
- **Jupyter Notebook** → Development & experimentation  

---

## ✅ Achievements
- Built an **end-to-end CLV prediction model**.  
- Compared **Linear Regression vs XGBoost** for predictive accuracy.  
- Created **customer segmentation framework** based on predicted LTV.  
- Identified **loyal customers (28.5% of base)** to focus marketing strategy

---
