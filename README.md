# Water Quality Prediction - Water Safety Classification

## 📌 Project Overview

Water Quality Prediction is a Machine Learning project developed to predict whether a given water sample is **SAFE or NOT SAFE for drinking** based on different water quality parameters.

The project uses a **Random Forest Classifier** to classify water samples based on parameters such as Ammonium, BOD5, Suspended Solids, Dissolved Oxygen, Nitrate, Nitrite, Sulphate, Phosphate, and Chloride.

The main objective of this project is to provide a quick and efficient way to assess water safety using Machine Learning.

---

## 🎯 Objectives

- Analyze water quality parameters.
- Handle missing values in the dataset.
- Create water safety labels based on defined quality thresholds.
- Train a Machine Learning classification model.
- Predict whether water is safe or not safe for drinking.
- Evaluate the model using classification metrics.

---

## 👥 Team Details

- **Team Size:** 3
- **My Role:** Developer

### My Responsibilities

- Data preprocessing and cleaning
- Handling missing values
- Preparing features for Machine Learning
- Implementing the Random Forest Classifier
- Training and testing the model
- Evaluating model performance
- Developing the prediction functionality

---

## 🛠️ Technologies & Skills

### Programming Language
- **Python**

### Machine Learning
- **Random Forest Classifier**
- **Supervised Learning**
- **Binary Classification**
- **Feature Importance**
- **Model Evaluation**

### Data Processing
- **Pandas**
- **NumPy**
- **Scikit-learn**

### Preprocessing
- **SimpleImputer**
- **StandardScaler**
- **Train-Test Split**

### Evaluation
- Accuracy
- ROC-AUC Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Model Saving
- **Joblib**

### User Interface
- **Streamlit**

---

## 💧 Water Quality Parameters

The model uses the following parameters:

- NH4 — Ammonium
- BSK5 — BOD5
- Suspended — Suspended Solids
- O2 — Dissolved Oxygen
- NO3 — Nitrate
- NO2 — Nitrite
- SO4 — Sulphate
- PO4 — Phosphate
- CL — Chloride

---

## 🤖 Machine Learning Approach

The project uses a **Random Forest Classifier** for binary classification.

### Workflow

```text
Water Quality Dataset
        ↓
Data Preprocessing
        ↓
Handle Missing Values
        ↓
Create Safety Labels
        ↓
Train-Test Split
        ↓
Feature Scaling
        ↓
Random Forest Classifier
        ↓
Model Evaluation
        ↓
Water Safety Prediction
