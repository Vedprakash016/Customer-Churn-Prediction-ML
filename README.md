# 📊 Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer churn prediction helps telecom companies identify customers who are likely to discontinue their services. Early identification allows businesses to take proactive retention measures, reducing customer loss and improving customer satisfaction.

This project demonstrates an end-to-end Machine Learning workflow, including:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Model Training
- Model Evaluation
- Feature Importance Analysis
- Business Insights

---

## 📂 Dataset

- **Dataset:** Telco Customer Churn Dataset
- **Source:** Kaggle
- **Records:** 7043
- **Features:** 21
- **Target Variable:** Churn

---

## 🛠️ Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🤖 Machine Learning Models

- Decision Tree Classifier
- Random Forest Classifier

---

## 🔄 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Feature Importance
10. Business Insights

---

## 📈 Model Performance

| Model           | Accuracy |
|-----------------|----------|
| Decision Tree   | **72.49%** |
| Random Forest   | **79.25%** |

### Key Findings

- ✅ Random Forest outperformed Decision Tree.
- ✅ AUC Score: **0.81**
- ✅ Contract, Tenure, Monthly Charges, and Total Charges were the most important features.


---

## 📸 Project Screenshots

### Customer Churn Distribution

![Customer Churn Distribution](images/churn_distribution.png)

---

### Contract Type vs Customer Churn

![Contract Type](images/contract_vs_churn.png)

---

### Tenure vs Customer Churn

![Tenure](images/tenure_vs_churn.png)

---

### Feature Importance

![Feature Importance](images/feature_importance.png)

---

### ROC Curve

![ROC Curve](images/roc_curve.png)



---

## 📂 Project Structure

```
Customer-Churn-Prediction-ML/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebook/
│   └── Customer_Churn_Prediction.ipynb
│
├── images/
│   ├── churn_distribution.png
│   ├── contract_vs_churn.png
│   ├── tenure_vs_churn.png
│   ├── feature_importance.png
│   └── roc_curve.png
│
├── README.md
└── requirements.txt
```


---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/Vedprakash016/Customer-Churn-Prediction-ML.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

4. Run all cells to reproduce the analysis and results.


---

## 🚀 Future Scope

- Improve model performance using Hyperparameter Tuning.
- Handle class imbalance using SMOTE.
- Train advanced models such as XGBoost and LightGBM.
- Deploy the model using Streamlit or Flask.
- Build an interactive dashboard for churn prediction.


---

## 👨‍💻 Author

**Ved Prakash**

🎓 B.Tech Computer Science (Data Science & AI)

📧 GitHub: https://github.com/Vedprakash016

💼 LinkedIn: www.linkedin.com/in/ved-prakash016

⭐ If you found this project useful, consider giving it a star!