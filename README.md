# AI-Based Fraud Detection System

## Project Overview
This project is an end-to-end **Machine Learning-based Fraud Detection System** designed to identify fraudulent financial transactions using historical transaction data. The system leverages **Apache Spark**, **Python**, and multiple classification algorithms to detect anomalies and fraudulent behavior patterns.

The project focuses on scalable data processing, feature engineering, and model evaluation using real-world imbalanced datasets.

---

## Problem Statement
Fraudulent transactions represent a very small percentage of total transactions, making detection difficult. Traditional methods fail to accurately detect fraud due to class imbalance and evolving fraud patterns.

This project aims to:
- Detect fraudulent transactions accurately
- Handle highly imbalanced datasets
- Improve recall for fraud detection
- Compare multiple machine learning models

---

## Project Workflow

The system follows a structured ML pipeline:

### 1. Data Loading
- Load dataset (`fraud_data.csv`)
- Use Apache Spark for scalable processing

### 2. Data Preprocessing
- Handle missing values
- Remove duplicates
- Encode categorical variables
- Normalize numerical features
- Handle class imbalance using:
  - Oversampling
  - Undersampling

### 3. Feature Engineering
Key features created:
- Transaction frequency per user
- Average transaction amount per user
- Time-based transaction behavior
- Risk-based behavioral indicators

### 4. Exploratory Data Analysis (EDA)
- Fraud vs non-fraud distribution
- Correlation analysis
- Transaction pattern analysis
- Outlier detection

### 5. Model Development
Machine learning models used:
- Logistic Regression (baseline model)
- Random Forest Classifier
- Gradient Boosting Classifier

### 6. Model Evaluation
Models are evaluated using:
- Precision
- Recall
- F1-Score
- ROC-AUC Score

---

## Key Insights
- Random Forest and Gradient Boosting outperform Logistic Regression in fraud detection.
- Feature engineering significantly improves model performance.
- Handling class imbalance increases recall and detection accuracy.
- Behavioral features (frequency, time patterns) are strong fraud indicators.

---

## Tech Stack

- Python
- Apache Spark
- Databricks
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Project Structure

```bash
AI_Fraud_Detection/
│
├── data/
│   └── fraud_data.csv
│
├── data_preprocessing.py
├── load_dataset.py
├── feature_engineering.py
├── EDA.py
├── Fraud_detect_model.py
├── model_evaluation.py
├── main.py
│
├── visualizations/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   ├── fraud_distribution.png
│
├── requirements.txt
└── README.md
```

---

## How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/AI_Fraud_Detection.git
cd AI_Fraud_Detection
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Project
```bash
python main.py
```

---

## Model Performance (Example)

| Model | Precision | Recall | F1-Score | ROC-AUC |
|------|----------|--------|----------|---------|
| Logistic Regression | 0.91 | 0.76 | 0.83 | 0.89 |
| Random Forest | 0.95 | 0.88 | 0.91 | 0.96 |
| Gradient Boosting | 0.94 | 0.90 | 0.92 | 0.97 |


---

## Skills Demonstrated
- Machine Learning
- Big Data Processing (Spark)
- Data Preprocessing
- Feature Engineering
- Imbalanced Classification
- Model Evaluation
- Data Visualization
- End-to-End ML Pipeline Design

---
