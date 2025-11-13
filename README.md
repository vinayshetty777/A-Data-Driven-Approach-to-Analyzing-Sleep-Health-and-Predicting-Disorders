Sleep Disorder Prediction Using Machine Learning
Overview

This project analyzes lifestyle and health-related data to predict potential sleep disorders using machine learning. The goal is to identify key contributing factors and build a reliable model that supports early screening and awareness of sleep health risks.

Features

End-to-end data science workflow

Data cleaning and preprocessing

Exploratory data analysis

Feature engineering

Model training and comparison

Evaluation using accuracy, confusion matrix, and classification report

Insight into top predictive factors

Technologies Used

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Dataset

The dataset includes demographic, physiological, and behavioral variables such as age, gender, BMI category, sleep duration, heart rate, stress level, daily steps, and occupation.
(Replace this line with your dataset reference if needed.)

Models Implemented

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Random Forest achieved the best performance and provided clear feature importance insights.

Key Results

High model accuracy using Random Forest

Stress level, BMI, and sleep duration are major predictors

Strong interpretability through feature importance rankings

How to Run

Install required libraries:

pip install pandas numpy scikit-learn matplotlib


Place the dataset in your working directory.

Run the main notebook or Python script to preprocess data, train models, and view results.

Project Structure
/data         → Dataset  
/notebooks    → Analysis and modeling  
/src          → Processing and model scripts  
/output       → Generated results and reports  
