# Diabetes Prediction System

This repository contains a complete machine learning pipeline and interactive web application to predict whether a patient has diabetes based on specific medical parameters. 

## Table of Contents
* [Overview](#overview)
* [Dataset](#dataset)
* [Project Workflow](#project-workflow)
* [Model Performance](#model-performance)
* [Installation & Setup](#installation--setup)
* [Running the Gradio App](#running-the-gradio-app)

---

## Overview
The goal of this project is to build a predictive model that can accurately classify if a person has diabetes. The project includes a Jupyter Notebook (`Diabetes_Classification (2).ipynb`) for data exploration, preprocessing, and model training, alongside a Gradio-based web interface for easy, real-time predictions.

## Dataset
The project utilizes the **Diabetes dataset** sourced from Kaggle. 
* **Link:** [https://www.kaggle.com/johndasilva/diabetes](https://www.kaggle.com/johndasilva/diabetes)
* **Shape:** 2,000 rows and 9 columns.
* **Features:** Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction (DPF), and Age. 

## Project Workflow
The notebook follows a standard data science lifecycle:
1. **Exploratory Data Analysis (EDA):** Checking data types, analyzing the distribution of outcomes, and spotting invalid entries (e.g., physiological metrics recorded as zero).
2. **Data Cleaning:** 
   * Renaming `DiabetesPedigreeFunction` to `DPF` for simplicity.
   * Replacing invalid `0` values with `NaN` in specific columns (Glucose, Blood Pressure, Skin Thickness, Insulin, BMI).
   * Imputing missing values using the mean (Glucose, Blood Pressure) or median (Skin Thickness, Insulin, BMI).
3. **Model Selection:** Using `GridSearchCV` to test multiple algorithms, including Logistic Regression, Decision Trees, Random Forest, and Support Vector Machines (SVM). 
4. **Feature Scaling:** Applying `StandardScaler` to normalize the input data.

## Model Performance
After hyperparameter tuning, the **Random Forest Classifier** outperformed the other models. 
* **Cross-Validation Accuracy:** ~95%
* **Test Set Accuracy:** 98.75%
* The model achieved excellent precision, recall, and f1-scores across both classes.

## Installation & Setup
To run the notebook and the web application locally, ensure you have Python installed, then install the required dependencies.

```bash
pip install pandas numpy scikit-learn matplotlib seaborn gradio
```

## Running the Gradio App
The project includes a Gradio user interface that allows users to input medical metrics and instantly get a diabetes prediction.

1. Ensure the `diabetes.csv` dataset is in the same directory as your Python script.
2. Save the provided Gradio code into a file (e.g., `app.py`) or run it directly inside a Jupyter Notebook cell.
3. If running as a script, execute:
   ```bash
   python app.py
   ```
4. A local link (e.g., `http://127.0.0.1:7860`) and a public `gradio.live` link will be generated. Open either link in your browser to access the prediction interface.
