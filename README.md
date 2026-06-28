# 🛡️ Project 3 – Risk Alert Classifier

## 📌 Project Overview

The **Risk Alert Classifier** is a Machine Learning classification project developed to identify **High Risk** and **Low Risk** customers for a digital banking platform.

The main objective of this project is to build an early warning system that predicts customers who are more likely to default on payments or show risky financial behaviour. The project also focuses on handling **imbalanced datasets**, evaluating different classification models, and improving performance through **hyperparameter tuning**.

---

# 🎯 Project Objectives

* Build a machine learning model to classify customer risk.
* Perform data preprocessing and exploratory data analysis (EDA).
* Handle missing values using KNN Imputer.
* Handle class imbalance using different sampling techniques.
* Train and compare multiple classification models.
* Improve model performance using Hyperparameter Tuning.
* Evaluate models using appropriate classification metrics.
* Select the best performing model for business use.

---

# 📂 Project Structure

```
PROJECT - 3 RISK ALERT CLASSIFIER
│
├── Dataset
│   └── Risk_Alert_Classifier_Dataset.csv
│
├── Notebook
│   └── Risk_Alert_Classifier.ipynb
│
└── Reports
    ├── Part_A_Conceptual_Understanding.pdf
    └── Part_H_Final_Analysis_Reporting.pdf
```

---

# 📊 Exploratory Data Analysis (EDA)

The following EDA techniques were performed to better understand the dataset:

* Dataset Shape
* Column Information
* Data Types
* Statistical Summary
* Missing Value Analysis
* Duplicate Value Check
* Target Variable Distribution
* Histograms
* Boxplots
* Correlation Heatmap

---

# ⚙️ Data Preprocessing

The following preprocessing steps were performed before model building:

* Removed unnecessary columns
* Handled missing values using **KNN Imputer**
* Converted categorical variables into numerical values
* Performed Train-Test Split
* Applied Feature Scaling where required

---

# 🤖 Machine Learning Models

The following classification models were implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

---

# ⚖️ Handling Imbalanced Data

To improve prediction of High Risk customers, the following sampling techniques were used:

* Under Sampling
* Over Sampling
* SMOTE
* ADASYN

The performance of each technique was compared using Recall, F1-Score and AUC-ROC.

---

# 🔧 Hyperparameter Tuning

Model performance was improved using:

* Randomized Search CV
* Grid Search CV

The tuned model was compared with the default model to identify the best performing classifier.

---

# 📈 Model Evaluation

The models were evaluated using:

* Accuracy
* Confusion Matrix
* Precision
* Recall
* F1-Score
* ROC Curve
* AUC-ROC Score

These metrics helped in selecting the most suitable model for identifying High Risk customers.

---

# 🏆 Final Result

After comparing all classification models, the **Random Forest Classifier** was selected as the final model because it provided excellent overall performance with high Accuracy, Precision, Recall, F1-Score and AUC-ROC Score. Hyperparameter tuning further confirmed its consistent performance.

---

# 💻 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn
* Jupyter Notebook

---

# 📚 Learning Outcomes

This project helped in understanding:

* Classification Algorithms
* Data Preprocessing
* Exploratory Data Analysis
* Handling Imbalanced Data
* Feature Scaling
* Performance Evaluation Metrics
* Hyperparameter Tuning
* Model Comparison and Selection

---

# ✅ Conclusion

This project demonstrates a complete Machine Learning classification pipeline, starting from data preprocessing and exploratory analysis to model training, evaluation, imbalance handling, hyperparameter tuning, and final model selection. The developed Risk Alert Classifier can assist banking organizations in identifying High Risk customers more effectively, supporting better decision-making and risk management.

---

## 👨‍💻 Developed By

**Gopi Gadara**

Aspiring Data Scientist | Machine Learning Enthusiast
