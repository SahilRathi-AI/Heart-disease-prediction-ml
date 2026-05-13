# Cardiovascular Heart Disease Prediction 💓
**Predictive Analytics for Early Medical Diagnosis**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![HealthTech](https://img.shields.io/badge/Industry-Healthcare-blue)

## 📌 Project Overview
Early detection of cardiovascular disease is vital for patient survival rates. This project utilizes clinical data (age, cholesterol, blood pressure, etc.) to build a robust classification model capable of predicting heart disease risk with high sensitivity.

## 🚀 Technical Highlights
- **Exploratory Data Analysis (EDA):** Visualized feature importance to identify key health markers like 'Thal' and 'Max Heart Rate'.
- **Class Balancing:** Addressed data distribution to ensure the model doesn't overlook positive heart disease cases.
- **Metric Optimization:** Focused on **Recall (Sensitivity)** because in a medical context, missing a sick patient (False Negative) is more dangerous than a False Positive.

## 📊 Model Performance
| Model | Accuracy | Recall (Sensitivity) | F1-Score |
| :--- | :--- | :--- | :--- |
| **K-Nearest Neighbors (KNN)** | **88%** | **0.91** | **0.89** |
| Logistic Regression | 85% | 0.84 | 0.84 |
| Random Forest | 87% | 0.86 | 0.86 |

> **Medical Insight:** The KNN model was selected for final deployment due to its 91% recall rate, ensuring that the majority of at-risk patients are correctly identified for further clinical screening.

## 🛠️ Tech Stack
- **Languages:** Python
- **Libraries:** Scikit-Learn, Pandas, Seaborn, NumPy
- **Algorithms:** KNN, Logistic Regression, Random Forest

## 📂 Repository Contents
* `Heart_Disease_Prediction_Model.html`: Complete diagnostic analysis, model training, and performance evaluation.

---
**Author:** Sahil Rathi | MSc Data Science & AI @ GISMA
