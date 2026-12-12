
# 🫀 CardioSense AI – Explainable Cardiovascular Disease Risk Prediction

An AI-powered cardiovascular disease risk prediction system that combines Machine Learning with Explainable AI (XAI) to estimate individual cardiovascular risk and provide insights into the factors influencing predictions.

---

## 📌 About the Project

CardioSense AI is an academic machine learning project designed to support early cardiovascular disease risk assessment using clinical and metabolic health indicators.

The system uses a hybrid ensemble-based prediction approach to estimate cardiovascular disease risk. Along with generating predictions, it focuses on model transparency by explaining the factors contributing to individual predictions.

The application provides an interactive interface through which users can enter health-related parameters and explore prediction results.

## ✨ Key Features

- **Cardiovascular Risk Prediction:** Estimates cardiovascular disease risk using trained machine learning models.
- **Ensemble Learning:** Uses a five-model ensemble prediction approach.
- **Explainable AI:** Integrates SHAP (SHapley Additive exPlanations) to explain individual predictions.
- **Feature Importance:** Identifies important health indicators influencing model predictions.
- **Risk Visualization:** Displays prediction probabilities and model-level results through interactive visualizations.
- **Interactive Dashboard:** Provides a user-friendly interface built using Streamlit.
- **Methodology:** Includes dedicated sections explaining the models, prediction process, and methodology.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Interface | Streamlit |
| Machine Learning | LightGBM, XGBoost, Ensemble Learning |
| Explainable AI | SHAP |
| Data Processing | Pandas, NumPy |
| Machine Learning Utilities | Scikit-learn |
| Development Environment | Google Colab, Python |

## ⚙️ System Workflow

1. **Data Collection:** Uses cardiovascular health-related clinical and metabolic features.
2. **Data Preprocessing:** Handles missing values, scaling, and feature preparation.
3. **Model Development:** Trains and uses machine learning models for cardiovascular risk prediction.
4. **Ensemble Prediction:** Combines model predictions to estimate individual risk.
5. **Explainability:** Uses SHAP to identify the contribution of individual features.
6. **Visualization:** Presents prediction results and explanations through the Streamlit application.

## 🧠 Explainable AI (XAI)

One of the main objectives of CardioSense AI is to make machine learning predictions more understandable.

The project integrates SHAP to provide:

- **Global Feature Importance:** Understands the overall influence of different features.
- **Individual Prediction Explanations:** Identifies which factors contribute to a particular prediction.
- **Visual Explanations:** Improves the interpretability of model outputs.

## 📊 Application Modules

| Module | Description |
|---|---|
| Dashboard | Provides an overview of the application. |
| AI Models | Presents information about the machine learning models. |
| Risk Calculator | Generates cardiovascular risk predictions. |
| Explainability | Displays feature importance and individual prediction explanations. |
| Methodology | Explains the overall workflow and implementation approach. |

## 🚀 Installation and Execution

### Prerequisites

- Python 3.10 or compatible environment
- pip package manager

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Navigate to the Project Directory

```bash
cd CardioSense-AI
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

### Step 5: Open the Application

Open the local URL displayed in your terminal to access the application.

**Note:** The project uses scikit-learn 1.6.1 for compatibility with its saved preprocessing objects.

## 🎯 Project Objective

The primary objective of CardioSense AI is to explore how Machine Learning and Explainable Artificial Intelligence can be combined to support cardiovascular disease risk assessment.

By providing both predictions and explanations, the project aims to improve the transparency and interpretability of AI-based healthcare applications.

## ⚠️ Disclaimer

CardioSense AI is developed for academic and educational purposes only. Its predictions are not a substitute for professional medical advice, clinical diagnosis, or treatment.

---

### 👨‍💻 Developed as an Academic Machine Learning Project

**CardioSense AI – Making Cardiovascular Risk Prediction More Explainable.**
