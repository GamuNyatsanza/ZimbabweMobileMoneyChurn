Zimbabwe Mobile Money Customer Churn Prediction

Predicting customer churn for EcoCash, OneMoney, and TeleCash using machine learning

Description

This project predicts which mobile money customers in Zimbabwe are likely to churn. It uses machine learning to help providers retain customers and reduce churn costs.

Features

Predict churn using XGBoost

Handles class imbalance with SMOTE

Provides top churn risk factors per customer with SHAP

Segments customers for targeted retention campaigns

Tech Stack

Python (scikit-learn, XGBoost, SHAP)

FastAPI (backend API)

PostgreSQL (database)

React (frontend dashboard)

Getting Started

Clone the repo:

git clone https://github.com/GamuNyatsanza/ZimbabweMobileMoneyPredictionChurn.git
cd zim-mobile-churn


Install Python dependencies:

pip install -r requirements.txt


Run backend:

cd backend
uvicorn api.main:app --reload


Run frontend:

cd frontend
npm install
npm start

License

MIT License – see LICENSE
