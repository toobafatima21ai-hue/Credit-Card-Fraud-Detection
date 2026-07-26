# 💳 Credit Card Fraud Detection Using Machine Learning

A comprehensive Machine Learning project that detects fraudulent credit card transactions by comparing multiple classification algorithms using real-world financial data.

The project covers data preprocessing, exploratory data analysis, model development, hyperparameter tuning, model comparison, and performance evaluation, providing a complete end-to-end machine learning workflow.

---

# 📌 Project Overview

Credit card fraud has become one of the most significant challenges in the financial sector. This project aims to build and compare multiple machine learning models capable of accurately identifying fraudulent transactions from a highly imbalanced dataset.

The workflow follows a standard machine learning pipeline, including data preprocessing, feature scaling, model training, evaluation, comparison, and hyperparameter tuning using Scikit-learn.

---

# 🎯 Objectives

* Load and preprocess the Credit Card Fraud Detection dataset.
* Explore and analyze transaction data.
* Handle duplicate records.
* Scale numerical features.
* Train multiple machine learning models.
* Evaluate model performance using classification metrics.
* Compare models to determine the best-performing algorithm.
* Optimize model performance using GridSearchCV.

---

# 📂 Dataset Information

**Dataset Name:** Credit Card Fraud Detection

**Source:** Kaggle

**Domain:** Financial Technology (FinTech)

**Records:** 284,807

**Features:** 31

**Target Variable:**

* **0** → Legitimate Transaction
* **1** → Fraudulent Transaction

### Dataset Features

* Time
* V1 – V28 (PCA-transformed features)
* Amount
* Class (Target Variable)

---

# 🛠 Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Development Environment

* Jupyter Notebook
* Visual Studio Code

---

# 📋 Project Workflow

## 1. Data Preprocessing

* Import required libraries
* Load dataset
* Explore dataset
* Handle missing values
* Remove duplicate records
* Scale numerical features
* Split data into training and testing sets

---

## 2. Exploratory Data Analysis

Performed statistical analysis including:

* Mean
* Median
* Standard Deviation
* Correlation Matrix

Generated multiple visualizations to understand transaction patterns and class distribution.

---

## 3. Machine Learning Models

The following classification algorithms were implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)

---

## 4. Model Evaluation

Each model was evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report
* ROC Curve
* AUC Score

---

## 5. Hyperparameter Tuning

GridSearchCV was applied to optimize the Random Forest model by tuning key hyperparameters such as:

* Number of Estimators
* Maximum Tree Depth

---

# 📊 Visualizations

The project includes several visualizations, including:

* Fraud vs Legitimate Transaction Distribution
* Transaction Amount Distribution
* Transaction Time Distribution
* Correlation Heatmap
* Box Plot
* Confusion Matrices
* ROC Curve Comparison
* Accuracy Comparison
* Model Performance Comparison
* Feature Importance (Random Forest)

---

# 📈 Machine Learning Workflow

```text
Dataset
   │
   ▼
Data Preprocessing
   │
   ▼
Feature Scaling
   │
   ▼
Train-Test Split
   │
   ▼
Model Training
   │
   ▼
Model Evaluation
   │
   ▼
Model Comparison
   │
   ▼
Hyperparameter Tuning
   │
   ▼
Best Model Selection
```

---

# 📁 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Credit_Card_Fraud_Detection.ipynb
├── app.py
├── creditcard.csv
├── fraud_model.pkl
├── requirements.txt
├── README.md
├── Credit_Card_Fraud_Detection_Report.docx
│
├── plots/
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   ├── accuracy_comparison.png
│   ├── feature_importance.png
│   └── ...
│
└── images/
```

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Credit-Card-Fraud-Detection.git
```

Navigate to the project directory:

```bash
cd Credit-Card-Fraud-Detection
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Project

Launch the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Credit_Card_Fraud_Detection.ipynb
```

---

# 🌐 Run the Streamlit Dashboard

```bash
streamlit run app.py
```

---

# 📊 Key Results

* Successfully trained and compared five machine learning classification models.
* Evaluated each model using multiple performance metrics.
* Identified the best-performing model through comparative analysis.
* Applied hyperparameter tuning to improve predictive performance.
* Demonstrated the importance of preprocessing and feature scaling in fraud detection.

---

# 🔍 Key Observations

* The dataset is highly imbalanced, with legitimate transactions greatly outnumbering fraudulent ones.
* Feature scaling significantly improved the performance of KNN and SVM.
* Random Forest produced strong predictive performance due to its ensemble learning approach.
* Precision, Recall, and F1-score are more informative than Accuracy for fraud detection.
* Hyperparameter tuning further enhanced model performance.

---

# 📚 Learning Outcomes

This project strengthened practical skills in:

* Data Preprocessing
* Exploratory Data Analysis
* Feature Scaling
* Classification Algorithms
* Model Evaluation
* Hyperparameter Tuning
* Model Comparison
* Financial Fraud Detection
* Machine Learning with Scikit-learn

---

# 🔮 Future Improvements

* Implement XGBoost and LightGBM for advanced model comparison.
* Address class imbalance using SMOTE or other resampling techniques.
* Deploy the model using Streamlit for real-time predictions.
* Integrate SHAP or LIME for model explainability.
* Develop a REST API for production deployment.

---

# 👩‍💻 Author

**Tooba Fatima**

AI/ML Engineer | Artificial Intelligence Student | Machine Learning | Data Science | Python | Scikit-learn | Streamlit | Generative AI | NLP | Computer Vision

---

## ⭐ If you found this project useful, consider giving it a star on GitHub!
