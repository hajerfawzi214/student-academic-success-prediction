Student Academic Success Prediction
1. Project Overview
This project uses Data Science and Machine Learning techniques to predict student academic outcomes.
The main goal is to classify students into three categories:
Dropout
Enrolled
Graduate
This project aims to help educational institutions identify students who may be at risk of dropping out and support better academic decisions.
2. Dataset Information
Dataset Name: Predict Students' Dropout and Academic Success
Source: UCI Machine Learning Repository
Dataset Link: https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success
Number of Records: 4,424
Number of Features: 37
3. Project Objectives
Analyze student academic and personal information.
Identify factors related to student academic outcomes.
Predict whether students will drop out, remain enrolled, or graduate.
Compare different Machine Learning models.
4. Data Science Lifecycle
The project includes the following stages:
Problem Definition
Data Collection and Data Dictionary
Data Understanding
Data Cleaning and Preprocessing
Exploratory Data Analysis (EDA)
Data Visualization
Statistical Analysis
Feature Engineering and Data Preparation
Machine Learning Modeling and Evaluation
Conclusions, Limitations, and Ethics
5. Machine Learning Models
Two classification models were trained and compared:
Logistic Regression
Random Forest
6. Model Evaluation Results
Model Accuracy Precision Recall F1-score
Logistic Regression 0.697 0.662 0.663 0.656
Random Forest 0.737 0.680 0.675 0.677
Random Forest achieved better overall testing performance with an accuracy of approximately 73.7%.
Its training accuracy was 100%, indicating possible overfitting.
7. Tools and Libraries
Python
Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
SciPy
Scikit-learn
8. Conclusion
This project demonstrates how Machine Learning can be used to predict student academic outcomes.
The results show that Random Forest performed better than Logistic Regression on the test data.
The project can help educational institutions identify students who may need additional academic support.
9. How to Run the Project
Install Python and Jupyter Notebook.
Install the required libraries.
Download the dataset from the UCI Machine Learning Repository.
Open the Student_dropout.ipynb notebook.
Run all cells in order to reproduce the analysis and results.
