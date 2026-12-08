
# Student Placement Prediction Using Machine Learning

## Project Overview

This project focuses on predicting whether a student is likely to get placed or not using Machine Learning classification algorithms.

Colleges often face challenges in identifying students who may need additional support before campus recruitment drives. This project aims to help placement departments identify placement outcomes based on students' academic performance, skills, internship experience, and project experience.

## Business Problem

The main objective is to develop a machine learning classification model that predicts student placement outcomes.

By analyzing student-related factors, colleges can identify students who may require additional training, skill development, and placement guidance.

## Dataset Information

- Total Records: 10,000
- Total Features: 10
- Target Variable: Placement
- Problem Type: Binary Classification

### Features Used

| Feature | Description |
|---|---|
| IQ | Student IQ score |
| Prev_Sem_Result | Previous semester result |
| CGPA | Cumulative Grade Point Average |
| Academic_Performance | Academic performance score |
| Internship_Experience | Internship experience (Yes/No) |
| Extra_Curricular_Score | Extracurricular activity score |
| Communication_Skills | Communication skills score |
| Projects_Completed | Number of completed projects |

**Target Variable:** Placement (Yes/No)

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Project Workflow

1. Importing required libraries
2. Loading the dataset
3. Exploratory Data Analysis (EDA)
4. Checking missing values and duplicate records
5. Data visualization
6. Feature selection and preprocessing
7. Encoding categorical variables
8. Splitting data into training and testing sets
9. Feature scaling using StandardScaler
10. Building classification models
11. Hyperparameter tuning using GridSearchCV
12. Cross-validation
13. Model evaluation and comparison
14. Feature importance analysis

## Machine Learning Algorithms Implemented

The following classification algorithms were implemented and evaluated:

1. K-Nearest Neighbors (KNN)
2. Support Vector Machine (SVM)
3. Logistic Regression
4. Decision Tree Classifier
5. Random Forest Classifier
6. AdaBoost Classifier
7. Gradient Boosting Classifier
8. XGBoost Classifier

## Model Evaluation Metrics

The models were evaluated using:

- Training Accuracy
- Testing Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score
- 5-Fold Cross-Validation

Hyperparameter tuning was performed using GridSearchCV to identify suitable model parameters.

## Cross-Validation Results

The following are the average 5-fold cross-validation accuracy scores obtained in the notebook:

| Algorithm | Average Accuracy |
|---|---:|
| KNN | 94.53% |
| SVM | 95.21% |
| Logistic Regression | 90.14% |
| Decision Tree | 99.97% |
| Random Forest | 99.99% |
| AdaBoost | 100% |
| Gradient Boosting | 100% |
| XGBoost | 99.94% |

Note: These results are based on the dataset and experimental setup used in this project. The unusually high scores from some tree-based models should be investigated further using independent test data before considering real-world deployment.

## Key Learnings

- Performed Exploratory Data Analysis using Pandas and visualization libraries.
- Applied data preprocessing and categorical encoding.
- Implemented multiple classification algorithms.
- Understood the importance of feature scaling.
- Performed hyperparameter tuning using GridSearchCV.
- Evaluated models using different classification metrics.
- Compared multiple models using cross-validation.
- Explored feature importance and model optimization.

## Conclusion

This project demonstrates how machine learning classification algorithms can be used to predict student placement outcomes based on academic and skill-related attributes.

It provides practical experience in the complete machine learning workflow, from data preprocessing and model building to evaluation and comparison.

## Future Improvements

- Test the models on an independent real-world placement dataset.
- Improve model generalization and reliability.
- Explore additional student-related features.
- Develop an interactive placement prediction application.

