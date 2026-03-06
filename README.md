# Skin Cancer Classification

## Overview

This project builds machine learning models to classify skin lesions as **benign or malignant** using demographic, behavioral, environmental, and lesion-related predictors. The dataset comes from a Kaggle skin cancer classification competition and contains **50,000 training observations and 49 predictors**. The goal was to explore several statistical learning approaches and identify the model with the best predictive performance.

---

## Data

The dataset includes a mixture of numerical and categorical variables such as age, skin tone, UV exposure, sunscreen use, outdoor occupation, lifestyle behaviors, and lesion characteristics. Missing values were handled using **median imputation for numeric variables and mode imputation for categorical variables**. Some numerical variables that represented categories were treated as categorical features during modeling.

---

## Models Tested

Several machine learning models were explored and compared.

**Random Forest** was used to capture nonlinear relationships and interactions across predictors. Both a full model with all predictors and a reduced model using top variables from feature importance were evaluated.

**Gradient Boosting Machines (GBM)** were implemented to sequentially improve prediction errors through boosting. Hyperparameters such as tree depth, number of trees, and learning rate were tuned using cross validation.

**Logistic Regression** served as a strong baseline model. Several variations were tested including full models, subset selection, and regularization methods.

---

## Final Model

The final model selected was a **ridge regularized logistic regression model**. Feature engineering was used to create additional predictors capturing UV exposure, protective behaviors, and interaction effects between risk factors. After tuning the regularization parameter using cross validation, the final model achieved **60.65% accuracy on the Kaggle leaderboard**, ranking **10th place** in the competition.

---

## Key Skills Demonstrated

- Data preprocessing and missing data handling  
- Feature engineering  
- Model comparison and evaluation  
- Regularization techniques  
- Classification modeling in R  

---

## Tools

- R  
- glmnet  
- randomForest  
- gbm  
- caret  
- tidyverse  

---
