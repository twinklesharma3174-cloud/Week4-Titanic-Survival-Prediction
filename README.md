# Titanic Survival Prediction – Machine Learning

## Project Overview

This project focuses on predicting whether a passenger survived the Titanic disaster using machine learning techniques.

The objective is to build and evaluate classification models, improve their performance through hyperparameter tuning, and explore feature engineering to understand which factors influenced passenger survival.

## Objectives

- Explore and understand the Titanic dataset.
- Perform data cleaning and preprocessing.
- Handle missing values.
- Build baseline machine learning models.
- Improve model performance using GridSearchCV.
- Apply feature engineering.
- Compare model performance using evaluation metrics.
- Identify important features influencing predictions.

## Dataset

The project uses the Titanic training dataset (`train.csv`).

**Dataset details:**
- 891 passenger records
- 12 original columns
- Target variable: `Survived`
  - `0` – Did not survive
  - `1` – Survived

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Exploration
- Examined dataset structure and statistical information.
- Identified missing values.
- Analyzed the target variable distribution.

### 2. Data Preprocessing
- Selected relevant features.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using most-frequent imputation.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.

### 3. Baseline Model Building

Implemented and evaluated two classification algorithms:

- Logistic Regression
- Random Forest Classifier

### 4. Hyperparameter Tuning

Used GridSearchCV with 5-fold cross-validation to optimize the Random Forest model.

**Best Parameters:**
- `n_estimators`: 300
- `max_depth`: None
- `min_samples_split`: 2
- `min_samples_leaf`: 2

**Best Cross-Validation F1 Score:** 0.7548

### 5. Feature Engineering

Created two additional features:

- `FamilySize`: Total number of family members aboard, including the passenger.
- `IsAlone`: Indicates whether a passenger was travelling alone.

### 6. Model Evaluation

Compared model performance using:

- Accuracy
- Precision
- Recall
- F1-Score

Feature importance analysis was also performed to identify influential variables.

## Repository Structure

```text
Titanic-Survival-Prediction/
│
├── Week_4_Titanic_Model_Improvement.ipynb
├── Week_4_Titanic_Model_Improvement_Report.docx
├── README.md
└── train.csv  (if included)
```

## Key Learnings

- Data preprocessing and missing-value handling.
- Building machine learning pipelines.
- Training classification models.
- Hyperparameter optimization using GridSearchCV.
- Feature engineering and feature importance analysis.
- Evaluating models using multiple performance metrics.

## Future Improvements

- Evaluate additional classification algorithms.
- Apply advanced feature engineering techniques.
- Perform further model optimization.
- Test the final model on unseen passenger data.

## Author

**Twinkle Sharma**

B.Tech – Computer Science and Engineering

Aspiring Software Engineer | AI & Machine Learning Enthusiast

---

*This project was developed as part of a practical machine learning learning journey.*
