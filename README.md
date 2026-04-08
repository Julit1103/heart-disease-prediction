\# Heart Disease Prediction using Machine Learning



\## Overview

This project explores the problem of predicting heart disease using machine learning classification models.



Given a patient’s clinical and health-related features, the goal is to predict whether the patient has heart disease (`target = 1`) or not (`target = 0`).



This notebook is designed as an end-to-end machine learning project covering data exploration, model building, evaluation, and interpretation.



\---



\## Problem Statement

Given clinical parameters about a patient, can we predict whether or not they have heart disease?



This is a binary classification problem:

\- `1` = heart disease

\- `0` = no heart disease



\---



\## Dataset

The dataset is based on the Cleveland Heart Disease dataset from the UCI Machine Learning Repository, downloaded in formatted form from Kaggle.



It contains 14 attributes, including:

\- age

\- sex

\- chest pain type (`cp`)

\- resting blood pressure (`trestbps`)

\- cholesterol (`chol`)

\- maximum heart rate (`thalach`)

\- exercise induced angina (`exang`)

\- oldpeak

\- slope

\- thal

\- target



\---



\## Tools and Libraries Used

\- Python

\- Jupyter Notebook

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn



\---



\## Project Workflow

The project follows a machine learning workflow including:



1\. Problem definition  

2\. Data loading  

3\. Exploratory Data Analysis (EDA)  

4\. Feature/target split  

5\. Train-test split  

6\. Model training  

7\. Model comparison  

8\. Hyperparameter tuning  

9\. Model evaluation  

10\. Feature importance analysis  



\---



\## Models Used

The following models were trained and compared:



\- Logistic Regression

\- K-Nearest Neighbors (KNN)

\- Random Forest Classifier



\---



\## Model Evaluation

The best-performing model was Logistic Regression.



Evaluation techniques used:

\- Accuracy

\- Confusion Matrix

\- Classification Report

\- ROC Curve and AUC

\- Cross-validation

\- Precision

\- Recall

\- F1-score



\---



\## Results

Some key results from the project:



\- Logistic Regression achieved approximately \*\*88.5% accuracy\*\*

\- Cross-validated accuracy was approximately \*\*84.8%\*\*

\- Cross-validated precision: \*\*82.2%\*\*

\- Cross-validated recall: \*\*92.7%\*\*

\- Cross-validated F1-score: \*\*87.1%\*\*



Although the project did not reach the initial target of \*\*95% accuracy\*\*, it produced a solid proof of concept and highlighted important predictive features.



\---



\## Key Insights

\- Logistic Regression performed better than KNN and Random Forest on this dataset.

\- Features such as \*\*sex, chest pain type, slope, ca, thal, and exang\*\* showed strong influence on prediction.

\- Cross-validation helped confirm that performance was reasonably stable across different data splits.



\---



\## Files in this Repository

\- `Heart\_disease.ipynb` — main notebook

\- `heart-disease (1).csv` — dataset

\- `environment.yml` — project environment dependencies

\- `.gitignore` — ignored files/folders for Git



\---



\## How to Run

1\. Clone this repository:

&#x20;  ```bash

&#x20;  git clone https://github.com/Julit1103/heart-disease-prediction.git

