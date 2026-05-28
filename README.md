#  Diabetes Prediction using Machine Learning

### Decision Tree | Random Forest | K-Nearest Neighbors

---

##  Project Overview

This project presents a **high-level analytical framework** for diabetes prediction using supervised machine learning algorithms. The study integrates **data preprocessing, model implementation, and performance evaluation** within a unified pipeline, emphasizing a **data-centric approach** to improve predictive reliability.

Unlike traditional implementations, this work critically investigates how preprocessing techniques influence model behavior, particularly in **healthcare analytics**, where data quality directly impacts decision-making.

---

##  Objectives

* Develop predictive models for diabetes classification
* Evaluate Decision Tree, Random Forest, and KNN performance
* Analyze the impact of preprocessing techniques (SMOTE, scaling)
* Provide a comparative study supported by visual and statistical analysis

---

##  Dataset

The dataset consists of medical attributes relevant to diabetes diagnosis:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age
* Outcome (Target Variable)

✔ All features are numerical
✔ Suitable for direct ML application

---

##  Data Preprocessing Pipeline

A structured preprocessing workflow was applied:

* 🔹 Feature Scaling using **StandardScaler**
* 🔹 Class imbalance handling using **SMOTE**
* 🔹 Exploratory Data Analysis (EDA)
* 🔹 Distribution and correlation analysis

###  Visualizations Included:

* Correlation Heatmap
* Feature Distributions (Glucose, BMI, Age)
* Before vs After SMOTE
* Class Distribution Analysis

---

##  Models Implemented

###  Decision Tree (DT)

* Rule-based classification
* Tree visualization
* Feature importance analysis

### Random Forest (RF)

* Ensemble learning
* Improved generalization
* Robust to overfitting

###  K-Nearest Neighbors (KNN)

* Distance-based classification
* Optimal K selection using **F1-score**
* Sensitive to feature scaling

---

##  Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score

###  Additional Analysis:

* Confusion Matrices
* ROC Curve Comparison (DT vs RF vs KNN)
* Side-by-side model comparison
* Performance bar charts

---

##  Key Findings

* **Random Forest achieved the highest predictive performance**
* **Decision Tree provided strong interpretability**
* **KNN performance significantly improved after preprocessing**

 The results confirm that:

> Data preprocessing is a **critical determinant** of model success, not just algorithm selection.

---

##  Analytical Contribution

This project demonstrates:

* The importance of **data-centric machine learning**
* The impact of **class imbalance handling (SMOTE)**
* The trade-off between **interpretability and performance**
* The necessity of **evaluation beyond accuracy**

---

## Repository Structure

```
MIS-Diabetes_Prediction_DT_KNN/
│
├── Diabetes_Prediction_DT_KNN.ipynb
├── diabetes_prediction_dt_knn.py
├── diabetes.csv
├── README.md
```

---

## How to Run

1. Open the notebook:

   ```
   Diabetes_Prediction_DT_KNN.ipynb
   ```
2. Run all cells
3. Required libraries:

   * pandas
   * numpy
   * scikit-learn
   * imbalanced-learn
   * matplotlib
   * seaborn

---

##  GitHub Repository

https://github.com/tasnim-al/MIS-Diabetes_Prediction_DT_KNN.git 
---

##  Academic Context

This project was developed as part of an academic assignment focusing on:

* Machine Learning Implementation
* Data Preprocessing Techniques
* Model Evaluation & Comparison
* IEEE Research Standards

---

##  Conclusion

The study highlights that achieving reliable machine learning performance requires a **holistic approach**, integrating preprocessing, model selection, and evaluation. The findings emphasize that in healthcare applications, **data quality is as important as the model itself**.

---

## Author

Tasnim Al Fori

---
