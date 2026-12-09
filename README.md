# 💳 Credit Card Fraud Detection System

## 📌 Project Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning and data analysis techniques.

The main objective is to identify suspicious transactions and distinguish fraudulent transactions from legitimate ones. Since fraudulent transactions are significantly fewer than legitimate transactions, the project also focuses on handling class imbalance and evaluating model performance effectively.

## 🎯 Objectives

- Analyze credit card transaction data.
- Identify patterns in fraudulent and legitimate transactions.
- Perform data preprocessing and exploratory data analysis.
- Build a machine learning-based fraud detection system.
- Handle class imbalance in the dataset.
- Evaluate model performance using appropriate classification metrics.

## 📊 Dataset Information

The project uses a credit card transaction dataset containing:

| Description | Value |
|---|---:|
| Total Transactions | 284,807 |
| Total Features | 31 |
| Non-Fraud Transactions | 284,315 |
| Fraud Transactions | 492 |

**Target Variable:**
- `0` – Legitimate transaction
- `1` – Fraudulent transaction

The dataset is highly imbalanced because fraudulent transactions represent a very small proportion of all transactions.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## ⚙️ Project Workflow

1. **Data Loading:** Imported the credit card transaction dataset using Pandas.
2. **Exploratory Data Analysis:** Examined dataset dimensions, features, class distribution, and missing values.
3. **Data Preprocessing:** Prepared the dataset for machine learning.
4. **Handling Class Imbalance:** Addressed the imbalance between fraudulent and legitimate transactions.
5. **Model Development:** Applied machine learning techniques for binary classification.
6. **Model Evaluation:** Evaluated the classification performance with a focus on identifying fraudulent transactions.

## 📈 Evaluation Metrics

The following metrics are important for evaluating fraud detection models:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

In fraud detection, recall and precision are particularly important because incorrectly classifying a fraudulent transaction as legitimate can be costly.

## 💡 Key Challenges

- Highly imbalanced transaction data.
- Identifying a small number of fraudulent transactions.
- Balancing fraud detection (recall) with false alarms (precision).
- Evaluating model performance beyond accuracy alone.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Open `CreditCardFraud.ipynb` in Google Colab or Jupyter Notebook.
3. Upload the credit card transaction dataset.
4. Update the dataset path in the notebook if required.
5. Run the notebook cells sequentially.

## 📁 Repository Structure

```text
Credit-Card-Fraud-Detection/
│
├── CreditCardFraud.ipynb
├── README.md
└── .gitignore
```

## 👩‍💻 Author

**Vanshika Sharma**

Integrated M.Tech – Computer Science and Engineering  
Computational and Data Science

[GitHub Profile](https://github.com/vanshikasharma2504)

---

*This project was developed as part of my learning and practical application of Machine Learning and Data Science concepts.*
