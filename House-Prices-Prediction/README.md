# 🏠 House Prices Prediction | Advanced Regression Pipeline

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ElasticNet-orange?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-Ames%20Housing-blueviolet?style=for-the-badge&logo=kaggle&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📌 Overview

This repository contains an end-to-end Machine Learning regression pipeline designed to predict residential property prices using the famous [**House Prices Dataset**](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) from Kaggle. 

By applying robust exploratory data analysis (EDA), log-transformation preprocessing, and **ElasticNet regression with hyperparameter tuning**, this project yields competitive performance on unseen test data.

---

## 📂 Repository Structure

```text
House-Prices-Prediction/
├── data/
│   ├── train.csv                 # Raw training dataset
│   ├── test.csv                  # Raw testing dataset
│   ├── submission.csv            # Formatted predictions for Kaggle
│   └── data_description.txt     # Detailed feature specifications
├── model/
│   └── house-prices-prediction.joblib   # Trained ElasticNet model artifact
├── notebooks/
│   └── house-prices-prediction.ipynb    # End-to-end analysis & modeling
├── requirements.txt              # Project dependencies
└── README.md                     # Project documentation
```

---

## ⚙️ Key Technical Highlights

* **Data Preprocessing:** Handled missing continuous and categorical values using domain-specific imputations.
* **Feature Transformation:** Applied logarithmic transformation (np.log1p) to the target variable (SalePrice) to handle right-skewness and stabilize variance.
* **Model Selection:** Utilized ElasticNet Regression to combine both $L_1$ (Lasso) and $L_2$ (Ridge) regularization penalties.
* **Hyperparameter Tuning:** Optimized alpha and l1_ratio hyperparameters via Cross-Validation to prevent overfitting and ensure optimal generalization.
* **Model Serialization:** Exported the fully tuned pipeline into a .joblib artifact for seamless reuse.

---

## 🛠️ Tech Stack
* Language: Python
* Data Manipulation: Pandas, NumPy
* Machine Learning: Scikit-Learn (ElasticNet, GridSearchCV)
* Serialization: Joblib
* Environment: Jupyter Notebooks / Kaggle Engine

---

## 🚀 Quickstart Guide

### 1. Model Artifact
* **Hugging Face Model:** [maazali04-hf/house-prices-predictor](https://huggingface.co/maazali04-hf/house-prices-predictor)

### 2. Clone the Repository
  ```bash
  git clone [https://github.com/maazali04/House-Prices-Prediction.git](https://github.com/maazali04/House-Prices-Prediction.git)
  cd House-Prices-Prediction
  ```
  
  Clone the Repository
  ```bash
  git clone [https://github.com/maazali04/House-Prices-Prediction.git](https://github.com/maazali04/House-Prices-Prediction.git)
  cd House-Prices-Prediction
  ```

  Install Dependencies
  ```bash
  pip install -r requirements.txt
  ```

  Load the Trained Model in Python
  ```python
  import joblib
  
  # Load the saved ElasticNet model artifact
  model = joblib.load('model/house-prices-prediction.joblib')
  
  # Ready to make predictions on preprocessed tabular data
  predictions = model.predict(X_test)
  ```



---
## 👤 Author

| 👤 Author | 🐙 GitHub | 🌐 Kaggle | 🤗 Hugging Face |
| :--- | :--- | :--- | :--- |
| **Maaz Ali** | [@maazali04](https://github.com/maazali04) | [maazali04](https://www.kaggle.com/maazali04) | [maazali04-hf](https://huggingface.co/maazali04-hf) |

---

*If you find this project helpful, feel free to drop a ⭐️ on the repository!*

