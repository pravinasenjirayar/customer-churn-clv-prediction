# Customer Churn and Customer Lifetime Value (CLV) Prediction

## Project Overview

This project uses Machine Learning to predict customer churn and estimate Customer Lifetime Value (CLV). The objective is to identify customers who are likely to leave the company and estimate their long-term value, helping businesses improve customer retention and maximize revenue.

---

## Dataset

**Dataset Used:** Telco Customer Churn Dataset

- Total Records: 7032
- Total Features: 21

Target Variables:
- Churn (Classification)
- CLV (Regression)

> Note: Since the dataset does not contain a CLV column, an estimated CLV was created using:
>
> **CLV = MonthlyCharges × Tenure**
>
> This was done for educational and demonstration purposes.

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Churn Prediction using Logistic Regression
7. Churn Prediction using Random Forest
8. Feature Importance Analysis
9. CLV Prediction using Random Forest Regressor
10. Model Evaluation
11. Business Insights

---

## Machine Learning Models

### Classification
- Logistic Regression
- Random Forest Classifier

### Regression
- Random Forest Regressor

---

## Model Performance

### Customer Churn Prediction

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 78.75% |
| Random Forest | 78.54% |

### Customer Lifetime Value Prediction

| Metric | Value |
|--------|-------|
| MAE | 43.89 |
| RMSE | 65.85 |
| R² Score | 0.9992 |

---

## Data Visualizations

The project includes:

- Customer Churn Distribution
- Gender Distribution
- Contract Type Distribution
- Monthly Charges Distribution
- Customer Tenure Distribution
- Feature Importance
- Confusion Matrix
- ROC Curve
- Actual vs Predicted CLV

---

## Business Insights

- Customers with longer tenure are less likely to churn.
- Higher TotalCharges generally indicate higher Customer Lifetime Value.
- Customers using Fiber Optic Internet have a higher churn rate.
- Electronic Check payment method is associated with higher churn.
- Customers with Online Security and Tech Support are more likely to stay.
- Two-year contract customers have the lowest churn rate.

---

## Business Recommendations

- Provide loyalty rewards for long-term customers.
- Offer personalized retention campaigns for customers at high risk of churn.
- Encourage customers to switch to long-term contracts.
- Improve service quality for Fiber Optic users.
- Promote Online Security and Tech Support services.
- Focus marketing efforts on high-value customers.

---

## Project Structure

```
customer-churn-clv-prediction/
│
├── Customer_CLV_Churn_Project.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── requirements.txt
├── README.md
└── images/
```

---

## Author

**Name:** Your Name

**Department:** Artificial Intelligence and Data Science

---

## License

This project was developed for educational and internship purposes.
