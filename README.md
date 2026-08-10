# 🍷 Wine Quality Prediction using Support Vector Machine (SVM)

## 📌 Project Overview
This project applies **machine learning techniques** to predict wine quality using the **Wine Quality Dataset**.  
By analyzing physicochemical properties such as **acidity, sulphates, alcohol, and sugar**, the model classifies wine as **Good (1)** or **Poor (0)**.  

The project demonstrates the end-to-end workflow of:
- Data collection & preprocessing  
- Feature scaling & visualization  
- Model training & evaluation  
- Kernel comparison (Linear, RBF, Polynomial)  
- Feature importance analysis using permutation importance  

---<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e51fc508-776c-4f81-8375-b5d94ef22eca" />


## 🧾 Dataset
- **Source:** `winequality_red.csv`  
- **Target Variable:** Binary classification  
  - Good = Quality ≥ 7 → 1  
  - Poor = Quality < 7 → 0  
- **Features Used:**
  - Fixed acidity  
  - Volatile acidity  
  - Citric acid  
  - Residual sugar  
  - Chlorides  
  - Free sulphur dioxide  
  - Total sulphur dioxide  
  - Density  
  - pH  
  - Sulphates  
  - Alcohol  

---

## 🎯 Objectives
- Collect dataset from Kaggle  
- Perform **data cleaning** and handle missing values  
- Apply **feature scaling** and **encoding**  
- Visualize correlations and distributions  
- Train and test the SVM model  
- Compare kernels (Linear, RBF, Polynomial)  
- Evaluate model performance using classification metrics  

---

## 🛠️ Tools & Technologies
- **Scikit-learn** → Preprocessing, Model Training & Evaluation  
- **Jupyter Notebook** → Development Environment  
- **NumPy** → Numerical Computation  
- **Pandas** → Data Manipulation  
- **Matplotlib & Seaborn** → Data Visualization  

---

## 🔎 Data Preparation
### 1. Data Cleaning
- Checked dataset shape, columns, and statistical summary  
- Created binary target variable (`quality >= 7 → Good`)  
- Handled missing values  
- Removed irrelevant/unnecessary data  

### 2. Preprocessing
- **Feature Scaling** → Applied StandardScaler (SVM is distance-based)  
- **Correlation Analysis** → Visualized feature correlations using heatmaps  

---

## 📊 Model Training & Prediction
- **Train-Test Split:** 80% training, 20% testing  
- Trained SVM model using `sklearn.svm.SVC` with:  
  - Kernel = RBF  
  - C = 1.5  
  - Gamma = 'scale'  
- Compared kernels: Linear, RBF, Polynomial  
- Predicted wine quality on test set  
- Used `predict_proba` for probability estimates  

---

## 📈 Model Evaluation
- **Metrics Used:**
  - Accuracy Score → 85% (RBF kernel)  
  - Confusion Matrix → TN, TP, FP, FN breakdown  
  - Classification Report → Precision, Recall, F1-score, Support  
  - ROC-AUC Score → 81%  
  - Cross-validation (5-fold CV) → Generalization check  
  - Feature Importance → Permutation importance  

- **Results:**
  - Confusion Matrix showed:  
    - 237 True Negatives  
    - 33 True Positives  
    - 40 False Positives  
    - 10 False Negatives  
  - Kernel comparison plot showed RBF kernel performed best  

---

## ✅ Results & Conclusion
- Successfully built an SVM model for wine quality prediction  
- Achieved **85% accuracy** with RBF kernel  
- Learned the importance of **scaling, kernel selection, and feature importance**  
- Identified **acidity, sulphates, alcohol, and sugar** as key predictors of wine quality  

---

## 🔮 Future Scope
- Analyze **physicochemical properties** in more depth  
- Handle **class imbalance** with advanced techniques  
- Extend dataset with **white wine samples**  
- Optimize hyperparameters using **GridSearchCV**  
- Compare SVM with other models (ANN, Random Forest, etc.)  

---

## 📚 References
- Scikit-learn Documentation – SVM & Evaluation Metrics  
- Seaborn & Matplotlib Documentation – Visualization Tools  

---

## 👩‍💻 Author
**Lavanya B**   
Aspiring Data Analyst / Data Scientist
