
# Employee Attrition Prediction Using Ensemble Techniques

The Manhattan Project — Data Science Masterclass

**Author:** Sohely Das

## Problem Statement

This project analyzes employee attrition using ensemble
machine learning techniques to understand patterns associated
with employee turnover.

## Dataset

- Original records: 1,470
- Cleaned records: 1,470
- Attrition rate: 16.12%
- Target variable: Attrition (Yes/No)

## Algorithms Implemented

- Gradient Boosting Classifier
- Random Forest Classifier
- AdaBoost Classifier
- XGBoost Classifier

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn,
Scikit-learn, XGBoost, Imbalanced-learn, Google Colab.

## Methodology

1. Dataset inspection and data cleaning.
2. Exploratory data analysis.
3. Feature engineering and selection.
4. Categorical encoding and numerical preprocessing.
5. Class imbalance analysis.
6. Ensemble model training.
7. Hyperparameter optimization using RandomizedSearchCV.
8. Five-fold stratified cross-validation.
9. Model evaluation and performance comparison.
10. Feature importance and subgroup analysis.

## Final Results

| Metric | Result |
|---|---:|
| Best Model | Gradient Boosting |
| Version | Optimized |
| Accuracy | 86.39% |
| Precision | 0.7692 |
| Recall | 0.2128 |
| F1 Score | 0.3333 |
| ROC-AUC | 0.8084 |
| Average Precision | 0.5322 |


## Key Findings

- Original employee records: 1,470
- Cleaned employee records: 1,470
- Overall attrition rate: 16.12%
- Training records: 1,176
- Testing records: 294

## Best Model

- Selected algorithm: Gradient Boosting
- Model version: Optimized
- Accuracy: 86.39%
- Precision: 0.7692
- Recall: 0.2128
- F1 Score: 0.3333
- ROC-AUC: 0.8084
- Average Precision: 0.5322

## Most Important Predictive Attributes

OverTime, StockOptionLevel, BusinessTravel, EnvironmentSatisfaction, JobSatisfaction

## Interpretation

Four ensemble classification algorithms were compared using
stratified cross-validation and unseen test data.

The selected model was determined using cross-validation
Average Precision.

Feature importance provides insights into predictive
associations, but does not establish causal relationships.


## Business Recommendations

- Improve employee engagement and satisfaction.
- Investigate aggregate workload and career development patterns.
- Evaluate organizational retention programs.
- Monitor potential demographic performance differences.

## Limitations

Predictive associations do not establish causation.
The model is intended for educational and aggregate workforce
analytics, not automated individual employment decisions.

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Install the required libraries.
3. Upload the original employee attrition dataset.
4. Execute all cells sequentially.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology, Kolkata

GitHub: https://github.com/SohelyDas
