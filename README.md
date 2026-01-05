# Zimbabwe Mobile Money Customer Churn Prediction

[![Python Version](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/) 
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub Repo Size](https://img.shields.io/github/repo-size/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn)](https://github.com/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn)
[![Last Commit](https://img.shields.io/github/last-commit/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn)](https://github.com/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn/commits/main)

Predicting customer churn for **EcoCash**, **OneMoney**, and **TeleCash** using machine learning.

---

## Description

This project predicts which mobile money customers in Zimbabwe are likely to churn.  
It leverages machine learning techniques to help providers **retain customers**, **reduce churn costs**, and **understand key churn drivers**.  

The system is designed to be **scalable**, **interpretable**, and **easy to integrate** with existing mobile money platforms.

---

## How It Works

### System Overview

```text
Data Collection --> Data Preprocessing --> Feature Engineering --> Model Training (XGBoost) 
        --> Prediction & SHAP Explanation --> Customer Segmentation --> Retention Dashboard
Data Collection – Historical transaction and customer data from mobile money platforms.

Data Preprocessing – Cleaning, handling missing values, and balancing classes using SMOTE.

Feature Engineering – Generating features that capture customer behavior and engagement.

Model Training – Using XGBoost to predict churn likelihood.

Prediction & Explanation – Each prediction is accompanied by a SHAP explanation to highlight top churn risk factors.

Customer Segmentation – Classifies customers into risk groups for targeted retention strategies.

Retention Dashboard – Interactive frontend built with React to visualize churn predictions and insights.

Visuals
Backend Dashboard (API responses)


Frontend Dashboard


Replace these with your actual screenshots stored in docs/.

Features
Predict churn using XGBoost – accurate machine learning classification.

Handles class imbalance with SMOTE – ensures minority churn cases are detected.

Provides top churn risk factors per customer with SHAP – transparent model explanations.

Segments customers for targeted retention campaigns – actionable insights for marketing.

Interactive Dashboard – visualizes customer churn risk and insights.

Tech Stack
Python – scikit-learn, XGBoost, SHAP

FastAPI – backend API

PostgreSQL – database

React – frontend dashboard

Getting Started
Clone the repository
bash
Copy code
git clone https://github.com/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn.git
cd ZimbabweMobileMoneyPredictionChurn
Install Python dependencies
bash
Copy code
pip install -r requirements.txt
Run the backend
bash
Copy code
cd Backend
uvicorn api.main:app --reload
Run the frontend
bash
Copy code
cd Frontend
npm install
npm start
License
This project is licensed under the MIT License – see the LICENSE file for details.

