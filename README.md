# Loan Approval Predictor

A Machine Learning project that predicts whether a loan application will be **Approved** or **Rejected** based on applicant information.

## 📌 Project Overview

This project uses supervised machine learning algorithms to analyze loan application data and predict loan approval status. Multiple classification models are trained and compared to identify the best-performing model.

---

## Features

- Data preprocessing and cleaning
- Label Encoding of categorical features
- Feature Scaling
- Train-Test Split
- Multiple Machine Learning models
- Model performance comparison
- Confusion Matrix
- Classification Report
- ROC-AUC Score
- Loan Approval Prediction using custom user input
- Model Saving using Joblib

---

## Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 92.27% |
| Decision Tree | 97.19% |
| Random Forest | 98.13% |

**Best Performing Model:** Random Forest Classifier

---

## Dataset

This project uses the **Loan Approval Prediction Dataset**.

If the dataset is not available in this repository, download it from the original source and place it in the project directory before running the notebook.

Dataset Filename:

```text
loan_approval_dataset.csv
```

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone <repository-link>
```

2. Install required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

3. Place the dataset inside the project folder.

4. Open

```text
Loan_Approval_Predictor.ipynb
```

5. Run all notebook cells.

---

## 📁 Project Structure

```text
Loan-Approval-Predictor/
│
├── Loan_Approval_Predictor.ipynb
├── README.md
└── loan_approval_dataset.csv
```

---

## 📈 Workflow

- Import Dataset
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Label Encoding
- Feature Scaling
- Model Training
- Model Evaluation
- Prediction
- Model Saving

---

## 🎯 Future Improvements

- Hyperparameter Tuning
- Cross Validation
- Flask/Streamlit Web Application
- Model Deployment
- Real-time Loan Prediction API

---

Intern ID:CITS5074
