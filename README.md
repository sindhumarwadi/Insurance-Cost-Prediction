# Insurance Cost Prediction

## Project Overview
Insurance Cost Prediction is a Machine Learning project that predicts medical insurance charges based on customer information such as age, sex, BMI, number of children, smoking status, and region.

## Project Objective
The main objective is to build a Machine Learning model that can predict insurance charges and identify the factors that influence medical insurance costs.

## Dataset Description
- Total Records: 1338
- Features: 6 input features
- Target Variable: charges
- Duplicate records: 1 duplicate removed
- Final Dataset: 1337 rows and 7 columns
- Missing Values: No missing values found

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Data Preprocessing
- Removed duplicate records.
- Separated input features and target variable.
- Performed an 80:20 train-test split.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used ColumnTransformer and Pipeline for preprocessing.

## Exploratory Data Analysis
- Analyzed age, BMI, and insurance charge distributions.
- Studied smoker status against insurance charges.
- Examined relationships between age, BMI, and charges.
- Performed correlation and outlier analysis.

## Machine Learning Algorithms
The following regression algorithms were implemented:
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. K-Nearest Neighbors (KNN)
5. Support Vector Regressor (SVR)

## Model Optimization
GridSearchCV with 5-fold cross-validation was used to tune the Random Forest model.

Best Parameters:
- max_depth: 10
- min_samples_split: 5
- n_estimators: 200

## Final Model Performance

**Best Model: Tuned Random Forest**

| Evaluation Metric | Result |
|---|---:|
| MAE | 2546.91 |
| RMSE | 4516.13 |
| R² Score | 0.8890 |

## Feature Importance
The most influential features identified by the tuned Random Forest model were:
- Smoker status
- BMI
- Age

## Conclusion
The Tuned Random Forest model achieved an R² score of 0.8890 on the test dataset. The project demonstrates the complete Machine Learning workflow, including data cleaning, exploratory data analysis, preprocessing, model building, evaluation, and hyperparameter tuning.

## Project File
`Project2_Final2_Insurance_Cost.ipynb`