
---

## 📊 Dataset Overview

The dataset contains demographic, lifestyle, and clinical information of patients used to predict survival outcomes.

### Key Features:
- Age  
- Gender  
- BMI  
- Tumor stage and aggressiveness  
- Lifestyle factors (smoking, alcohol, diet)  
- Treatment details (chemotherapy, radiotherapy, surgery)  
- Follow-up and recurrence data  

### Target Variable:
- **Survival_Status**
  - `1` → Survived  
  - `0` → Deceased  

---

## 🔍 Exploratory Data Analysis (EDA)

The following steps were performed:
- Checked for missing and duplicate values  
- Analyzed class imbalance  
- Visualized feature distributions  
- Correlation analysis using heatmaps  
- Examined survival trends across features  

---

## 🧠 Data Preprocessing

- Removed unnecessary identifier columns (e.g., `Patient_ID`)
- Encoded categorical variables
- Scaled numerical features
- Handled class imbalance using **SMOTE**
- Split dataset into training and testing sets

---

## 🤖 Models Implemented

### 1️⃣ Logistic Regression
- Used as a baseline model  
- Evaluated using accuracy, precision, recall, and F1-score  

### 2️⃣ Random Forest Classifier
- Captures non-linear feature relationships  
- Provides feature importance ranking  

---

## ⚖️ Model Evaluation Metrics

- Accuracy  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  
- ROC–AUC Curve  

---

## 📈 Results Summary

- Logistic Regression provides a baseline but struggles with imbalance.
- Random Forest improves recall and overall performance.
- SMOTE significantly improves minority class detection.
- Feature importance highlights clinical indicators as strong predictors.

---

## 📊 Visualizations Included

- Confusion Matrix (Logistic Regression & Random Forest)
- ROC Curve Comparison
- Feature Importance Plot
- Class Distribution Plots

---

## 🛠️ Technologies Used

- Python  
- pandas  
- numpy  
- scikit-learn  
- imbalanced-learn  
- matplotlib  
- seaborn  

---

## 🚀 Future Improvements

- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Try advanced models (XGBoost, LightGBM)
- Feature selection and dimensionality reduction
- Model deployment using Flask or FastAPI

---

## 👤 Author

**Garvit Mathur**  
Aspiring Data Scientist | Machine Learning Enthusiast  

---

## ⭐ If you find this project useful, feel free to star the repository!
