# Advance-scarring-of-liver
Liver Cirrhosis Prediction Using Machine Learning
Project Overview

This project focuses on predicting liver cirrhosis patient status using Machine Learning techniques on a structured medical dataset. The main objective was to analyze clinical health parameters, preprocess the dataset, build predictive models, evaluate their performance, and identify the most important medical features influencing patient outcomes.

The project demonstrates a complete end-to-end Machine Learning workflow including:

Exploratory Data Analysis (EDA)
Data Cleaning
Feature Engineering
Data Preprocessing
Machine Learning Model Building
Model Evaluation
Feature Importance Analysis
Dataset Description

The dataset contains medical records of liver cirrhosis patients with multiple clinical attributes such as:

Age
Bilirubin
Albumin
Cholesterol
Copper
Platelets
SGOT
Triglycerides
Prothrombin
Drug Type
Ascites
Edema
Hepatomegaly
Target Variable
Status
Indicates patient condition/classification.
Exploratory Data Analysis (EDA)

EDA was performed to understand the structure and quality of the dataset.

Key Findings from EDA
1. Missing Values

Several medical attributes contained missing values, especially:

Cholesterol
Copper
Triglycerides
Platelets

Median and mode imputation techniques were applied to handle missing data.

2. Data Distribution

Histograms revealed:

Many clinical variables were right-skewed.
Certain biomarkers showed large variability among patients.
3. Correlation Analysis

Correlation heatmaps identified relationships between:

Bilirubin and disease severity
Albumin and patient survival
Prothrombin and liver dysfunction

These relationships indicate strong medical significance.

4. Outlier Detection

Boxplots showed the presence of outliers in:

Bilirubin
Copper
SGOT
Cholesterol

These outliers are medically meaningful and were retained.

Data Preprocessing

The following preprocessing techniques were applied:

Steps Performed
Handling Missing Values
Numerical columns → Median Imputation
Categorical columns → Most Frequent Imputation
Encoding

Categorical variables were converted using:

Label Encoding
Feature Scaling
StandardScaler was applied to normalize feature ranges.
Train-Test Split

Dataset split:

80% Training
20% Testing
Machine Learning Models Used

Three classification models were trained and evaluated.

1. Logistic Regression

A baseline linear classification model.

Advantages
Simple and interpretable
Fast training
2. Random Forest Classifier

An ensemble learning method using multiple decision trees.

Advantages
Handles non-linear relationships
Robust against overfitting
Provides feature importance
3. Support Vector Machine (SVM)

A powerful classifier for high-dimensional datasets.

Advantages
Effective for complex boundaries
Strong classification performance
Model Evaluation

The following evaluation metrics were used:

Accuracy Score
Classification Report
Precision
Recall
F1-Score
Confusion Matrix
Best Performing Model

The Random Forest Classifier achieved the best overall performance due to its ability to capture complex medical relationships within the dataset.

Why Random Forest Performed Better
Handles missing patterns effectively
Works well with mixed clinical features
Reduces overfitting through ensemble learning
Feature Importance Analysis

The most influential medical features included:

Bilirubin
Albumin
Prothrombin
Copper
Platelets

These biomarkers are clinically associated with liver disease progression.

Conclusion

This project successfully demonstrated how Machine Learning can assist in predicting liver cirrhosis outcomes using structured healthcare data.

Final Outcomes
Built multiple ML classification models
Performed complete EDA and preprocessing
Identified medically significant predictors
Achieved reliable prediction performance
Compared model effectiveness

The project highlights the importance of data-driven healthcare solutions and how predictive analytics can support medical decision-making.

Future Improvements

Potential enhancements include:

Hyperparameter Tuning
Cross Validation
XGBoost / LightGBM Models
Deep Learning Approaches
Deployment using Flask or Streamlit
Real-time prediction dashboard
Technologies Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook
GitHub README Short Version
Liver Cirrhosis Prediction Using Machine Learning

This project predicts liver cirrhosis patient status using Machine Learning models such as Logistic Regression, Random Forest, and SVM.

Features
Complete EDA
Data preprocessing
Missing value handling
Feature scaling
Model training & evaluation
Feature importance analysis
Best Model

Random Forest Classifier

Technologies

Python, Pandas, NumPy, Matplotlib, Scikit-learn

Results

The project achieved strong classification performance and identified key clinical indicators affecting liver cirrhosis progression.
