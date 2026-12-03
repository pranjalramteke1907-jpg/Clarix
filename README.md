# Clarix – Explainable AI-Driven Financial Fraud Detection
<p align="center">
  <strong>An Intelligent Financial Transaction Monitoring System</strong>
  <br>
  Detect suspicious transactions in real time with Machine Learning and Explainable AI.
  <br><br>
  <a href="https://clarix-frontend.onrender.com">
    🚀 Live Demo
  </a>
</p>

## 📌 Overview

Clarix is an AI-powered financial fraud detection application designed to identify suspicious and anomalous financial transactions using Machine Learning and rule-based validation.

The system uses a pre-trained **Stacking Ensemble Model** combining Isolation Forest, XGBoost, and LightGBM with a calibrated meta-model to evaluate transaction risk.

What makes Clarix different is its integration of **Explainable AI (SHAP)**, which provides insights into why a transaction is flagged as potentially fraudulent, making predictions more transparent and understandable.

## ✨ Key Features

- **Real-Time Fraud Detection:** Identifies suspicious financial transactions.
- **Hybrid Detection System:** Combines machine learning predictions with rule-based validation.
- **Ensemble Learning:** Integrates Isolation Forest, XGBoost, and LightGBM.
- **Explainable AI:** Uses SHAP to identify factors influencing fraud predictions.
- **Risk Assessment:** Generates transaction risk scores and fraud classifications.
- **Single Transaction Analysis:** Analyze individual transactions.
- **Bulk Transaction Analysis:** Upload CSV files to analyze multiple transactions.
- **Interactive Dashboard:** Displays fraud status, risk scores, and explanations.

## 🛠️ Tech Stack

| Category         | Technologies                    |
| ---------------- | ------------------------------- |
| Language         | Python                          |
| Backend          | FastAPI                         |
| Frontend         | Streamlit                       |
| Machine Learning | Scikit-learn, XGBoost, LightGBM |
| Explainable AI   | SHAP                            |
| Data Processing  | Pandas, NumPy                   |
| Dataset          | PaySim                          |

## 🏗️ System Architecture

1. User enters transaction details or uploads a CSV file.
2. Backend processes the transaction and engineers features.
3. Rule-based validation checks transaction conditions.
4. Pre-trained ensemble models generate predictions.
5. SHAP explains the key factors influencing the prediction.
6. Results are displayed on the dashboard with fraud status and risk assessment.

## 🤖 Machine Learning Approach

Clarix uses a pre-trained stacking ensemble consisting of:

- **Isolation Forest:** Identifies unusual transaction patterns.
- **XGBoost:** Captures complex relationships in transaction data.
- **LightGBM:** Provides efficient gradient-boosted classification.
- **Calibrated Meta-Model:** Combines base model predictions into a calibrated fraud probability.

The application loads eight pre-trained model artifacts and serves predictions without performing model training at runtime.

## 📂 Project Structure

```text
Clarix/
├── backend/
│   └── app.py
├── frontend/
│   └── app.py
├── models/
│   ├── scaler.pkl
│   ├── isolation_forest.pkl
│   ├── xgboost_model.pkl
│   ├── lightgbm_model.pkl
│   ├── meta_model.pkl
│   ├── calibrated_model.pkl
│   ├── feature_cols.pkl
│   └── threshold.pkl
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Clarix
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the FastAPI backend**

```bash
cd backend
uvicorn app:app --reload --port 8000
```

**4. Run the Streamlit frontend**

Open another terminal:

```bash
cd frontend
streamlit run app.py
```

The application will open in your browser.

## 🧪 Try the Application

Explore Clarix using the built-in examples:

- **Fraud Example:** Analyze a suspicious transaction and view its fraud prediction and SHAP explanations.
- **Normal Example:** Analyze a legitimate transaction for comparison.
- **Bulk Upload:** Upload a PaySim CSV file to analyze multiple transactions.

## 🎯 Project Objective

To make financial fraud detection more intelligent, transparent, and interpretable by combining machine learning, rule-based validation, and Explainable AI.

---

**Developed as a Final Year Project**

*Clarix – Explainable AI-Driven Financial Anomaly Detection System*
