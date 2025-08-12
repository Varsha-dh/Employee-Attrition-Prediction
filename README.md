**Employee Attrition Prediction**

**Overview**

This notebook builds a machine learning pipeline to predict employee attrition (whether an employee will leave the company) based on HR and demographic data.
It uses multiple models, hyperparameter tuning, and class imbalance handling to improve prediction performance.

**Dataset**

**Target variable**: Attrition (0 = stays, 1 = leaves)

**Features**: Numeric and categorical HR metrics (e.g., Age, MonthlyIncome, YearsAtCompany)

Source: Assumed to be an HR dataset in CSV/Excel format loaded into a pandas DataFrame.

Steps in the Notebook
**1. Data Preprocessing**
 Label Encoding: Converts categorical features to numeric values.

 Scaling: Uses MinMaxScaler or StandardScaler for numeric features.

 Correlation Analysis: Plots heatmaps to identify feature relationships.

**2. Feature Selection**
 SelectKBest for univariate feature selection.

 Recursive Feature Elimination (RFE) with Logistic Regression.

**3. Train/Test Split**
 train_test_split with stratification to preserve class ratio.

**4. Handling Class Imbalance**
 SMOTE (Synthetic Minority Oversampling) and SMOTEENN applied to training data only.

**5. Models Implemented**
 Logistic Regression (baseline)

 Random Forest

 XGBoost

 LightGBM

**6. Hyperparameter Tuning**
 RandomizedSearchCV for Random Forest

 GridSearchCV for LightGBM with F1-score optimization

**7. Evaluation Metrics**
 Accuracy

 ROC AUC

 Precision-Recall AUC

Confusion Matrix

Classification Report

**8. Visualization**
 ROC curves

 Precision-Recall curves for all models

**Requirements**

pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost lightgbm
Usage
Load your dataset into a pandas DataFrame.

Run preprocessing cells to encode and scale features.

Apply SMOTE/SMOTEENN to balance the training set.

Train models sequentially or run all for comparison.

Evaluate using ROC AUC and Precision-Recall curves.

Use grid.best_params_ to retrieve best-tuned hyperparameters.

Example: Getting Best Parameters

print("Best parameters found:", grid.best_params_)
print("Best CV score (F1):", grid.best_score_)

Author
Created for HR analytics and attrition prediction experimentation.

