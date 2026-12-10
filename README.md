# Beyond the Ratings
### Video Game Sales Analysis and Prediction

## Project Overview

This project was developed as part of ISE 291 – Introduction to Data Science. It explores the relationship between video game characteristics, review information, and global sales.

## Objectives

- Identify factors associated with global video game sales.
- Investigate whether critic and user reviews can help predict sales.
- Develop and compare regression models to estimate global sales.

## Dataset

The dataset was obtained from Kaggle and contains information about video game sales, platforms, genres, publishers, and review scores.

After data cleaning, 6,212 records were retained for analysis.

[Video Game Sales with Ratings – Kaggle](https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings)

## Methodology

- Data cleaning and missing value treatment.
- Outlier detection and removal.
- Feature engineering.
- Exploratory Data Analysis (EDA).
- Categorical encoding and numerical scaling.
- 80/20 train-test split.
- Regression modeling and 10-Fold Cross-Validation for regularization parameter selection.

## Model Comparison

| Model | MSE | RMSE |
|---|---:|---:|
| OLS | 0.112800 | 0.335857 |
| Ridge | 0.112849 | 0.335930 |
| Lasso | 0.114747 | 0.338743 |

OLS was selected as the final model because it achieved the lowest prediction error among the three models.

## Key Findings

- Critic count and critic score showed the strongest numerical correlations with global sales.
- Multi-platform games achieved higher average sales per record than single-platform games.
- Average sales varied across publishers, genres, and platforms.
- Regularization did not improve prediction accuracy in this experiment.

## Limitations and Future Improvements

Prediction accuracy remains limited. Future work could explore alternative missing value and outlier treatments, additional predictors, and nonlinear regression models.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
