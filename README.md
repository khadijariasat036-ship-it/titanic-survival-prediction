 Titanic Survival Prediction

A beginner machine learning project using the Kaggle "Titanic - Machine Learning from Disaster" competition.

## What I did
- Cleaned the data: filled missing Age with the median and Embarked with the most common port, dropped Cabin (about 77% missing).
- Explored survival patterns: 74% of women survived vs 19% of men; 63% of Class 1 vs 24% of Class 3.
- Trained a Logistic Regression model with scikit-learn.

## Result
- Kaggle public score: 0.76555 (Sex + Pclass model).
- Adding Age and Fare did not give a clear improvement.

## Tools
Python, pandas, scikit-learn, Kaggle Notebooks

## Files
- `notebook.ipynb`: full analysis and modelnic-survival-prediction
