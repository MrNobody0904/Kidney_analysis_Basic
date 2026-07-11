#Chronic Kidney Disease (CKD) - Exploratory Data Analysis

##Project Overview

This project performs an in-depth Exploratory Data Analysis (EDA) on the Chronic Kidney Disease (CKD) dataset to understand the data, identify missing values, detect patterns, and prepare the dataset for machine learning.

The primary objective is to analyze the dataset before applying preprocessing techniques and predictive models.

---

## 📂 Dataset

The dataset contains patient medical records with various clinical attributes such as:

- Age
- Blood Pressure
- Specific Gravity
- Albumin
- Sugar
- Blood Glucose Random
- Blood Urea
- Serum Creatinine
- Sodium
- Potassium
- Hemoglobin
- Packed Cell Volume
- White Blood Cell Count
- Red Blood Cell Count
- Hypertension
- Diabetes Mellitus
- Coronary Artery Disease
- Appetite
- Pedal Edema
- Anemia
- Classification (CKD / Not CKD)

---

## 📊 Exploratory Data Analysis

The notebook includes:

- Data Loading
- Data Inspection
- Column Renaming
- Missing Value Analysis
- Unique Value Analysis
- Feature Distribution Visualization
- Class Distribution Analysis
- Correlation Heatmap
- Positive Correlation Analysis
- Important Observations
- Summary of Findings

---

## 🔍 Key Findings

- Several features contain missing values and require preprocessing.
- The dataset consists of both numerical and categorical variables.
- Some numerical features are slightly skewed.
- There is class imbalance between CKD and Non-CKD patients.
- Hemoglobin and RBC Count show a strong relationship with CKD classification.
- Correlation analysis helps identify the most influential medical attributes.

---

## 📈 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🚀 Future Work

- Feature Encoding
- Feature Scaling
- Outlier Detection
- Feature Selection
- Machine Learning Model Training
- Model Evaluation
- Hyperparameter Tuning

---

## 📌 Conclusion

This notebook establishes a solid understanding of the CKD dataset through exploratory data analysis. The insights obtained will guide preprocessing and improve the performance of future machine learning models for Chronic Kidney Disease prediction.

--

## Learning

1.Performed data cleaning and renamed inconsistent column names.
2.Explored dataset structure, data types, and feature distributions.
3.Identified and analyzed missing values before preprocessing.
4.Used descriptive statistics to understand the dataset.
5.Checked for duplicate records and unique values.
6.Visualized numerical and categorical features using Matplotlib and Seaborn.
7.Detected class imbalance in the target variable.
8.Performed correlation analysis to identify relationships between features.
9.Extracted meaningful insights from visualizations instead of just creating plots.
10.Understood how medical features such as Hemoglobin, RBC Count, Specific Gravity, and Albumin relate to Chronic Kidney Disease (CKD).
11.Improved my ability to communicate findings through clear observations and summaries.
12.Learned the importance of EDA before moving to feature engineering and machine learning.
