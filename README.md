# 🏠 House Price Prediction (Machine Learning)

🚀 Machine Learning project to predict house prices using regression models and feature importance analysis.

---

## 📌 Overview  
This project performs predictive analysis on a housing dataset to estimate property prices based on various features like size, quality, and construction details.  

This project demonstrates end-to-end Machine Learning workflow including data cleaning, model building, evaluation, and interpretation.

---

## 🛠 Tools Used  
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 📂 Project Structure  

- house_price_prediction.ipynb → Complete ML workflow (data → model → evaluation)  
- feature_importance.png → Visualization of top features  
- README.md → Project documentation  

---

## 🔍 Key Analysis Performed  

### 📊 Data Cleaning  
Handled missing values and removed irrelevant columns.  

### 🎯 Feature Selection  
Selected numerical features for initial model building.  

### 🤖 Model Training  
Trained models using:  
- Linear Regression  
- Random Forest Regressor  

### 📉 Model Evaluation  
Evaluated performance using RMSE (Root Mean Squared Error).  

### 📈 Feature Importance  
Identified which features impact house prices the most.  

---

## 📈 Model Performance  

- Linear Regression RMSE: ~36,872  
- Random Forest RMSE: ~29,354  

👉 Random Forest significantly improved prediction accuracy.  

---

## 🧠 Key Insights  

- House quality (OverallQual) has the highest impact on price  
- Living area size (GrLivArea) strongly influences pricing  
- Basement size, garage capacity, and construction year also affect prices  

---

## 📁 Dataset  

This project uses the Kaggle House Prices dataset, containing detailed information about residential homes.  

### 📊 Important Features  
- LotArea → Property size  
- OverallQual → Overall quality rating  
- YearBuilt → Construction year  
- GrLivArea → Living area size  
- TotalBsmtSF → Basement area  
- SalePrice → Target variable  

### 🔗 Source  
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques  

---

## 🚀 Conclusion  
This project demonstrates how Machine Learning models can be applied to real-world datasets to predict outcomes and generate meaningful insights.  

---

## 📸 Feature Importance  

![Feature Importance](feature_importance.png)

---

## 💼 Author  
Aniket Khakre  
Aspiring Data Analyst 🚀
