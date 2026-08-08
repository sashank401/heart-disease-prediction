# Heart Disease Prediction using Machine Learning

## Project Overview
  #EDA

This project focuses on predicting the presence of heart disease using machine learning classification algorithms. The dataset contains various medical and lifestyle-related attributes such as age, blood pressure, cholesterol, glucose level, smoking habits, alcohol consumption, physical activity, height, and weight.

The objective is to analyze the data, preprocess it, train multiple machine learning models, evaluate their performance, and identify the factors that contribute most to heart disease prediction.

---

## Objectives

- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess the dataset
- Handle missing and invalid values
- Train multiple classification models
- Compare model performance
- Evaluate models using standard classification metrics
- Draw insights from the data

---

## Dataset Features

The dataset contains the following features:

- Date
- Country
- ID
- Active
- Age
- Alcohol Consumption (alco)
- Systolic Blood Pressure (ap_hi)
- Diastolic Blood Pressure (ap_lo)
- Cholesterol
- Gender
- Glucose Level
- Height
- Occupation
- Smoking Status
- Weight
- Disease (Target Variable)

---

## Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset overview
- Data type inspection
- Statistical summary
- Missing value analysis
- Duplicate record detection
- Distribution of numerical features
- Distribution of categorical features
- Correlation analysis
- Outlier detection using boxplots
- Relationship between features and heart disease

Visualizations include:

- Histograms
- Count Plots
- Pie Charts
- Box Plots
- Correlation Heatmap

#phase 2
## Data Preprocessing

The following preprocessing steps were performed before model training:

- Converted the date column into a proper date format
- Converted age from days into years
- Removed unrealistic blood pressure values
- Created a new BMI feature using height and weight
- Created Pulse Pressure from systolic and diastolic blood pressure
- Removed unnecessary columns
- Encoded categorical variables
- Scaled numerical features where required

The dataset was then divided into input features (X) and the target variable (y).

---

## Feature Engineering

Additional features were created to improve the representation of the medical data:

- **BMI (Body Mass Index)** was calculated using height and weight.
- **Pulse Pressure** was calculated as the difference between systolic and diastolic blood pressure.

These features were used along with the existing medical attributes for model training.

---

## Model Building

Multiple machine learning classification algorithms were trained and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Linear SVM
- Naive Bayes

The models were trained using the preprocessed dataset and evaluated on the test data.

---

## Model Evaluation

The models were compared based on their classification accuracy.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 72.95% |
| Linear SVM | 72.80% |
| Naive Bayes | 71.69% |
| Random Forest | 71.40% |
| KNN | 70.16% |
| Decision Tree | 63.56% |

### Best Performing Model

**Logistic Regression** achieved the highest accuracy of **72.95%** among the tested models.

Therefore, Logistic Regression was selected as the final model for heart disease prediction.

---

## Confusion Matrix

A confusion matrix was used to analyze the predictions of the Logistic Regression model.

The model produced the following results:

- True Negatives: 5481
- False Positives: 1510
- False Negatives: 2209
- True Positives: 4548

The confusion matrix provides a detailed view of the model's correct and incorrect predictions for both classes.

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Machine Learning Workflow

```text
Data Collection
      ↓
Data Exploration
      ↓
Data Cleaning
      ↓
Feature Engineering
      ↓
Data Preprocessing
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
Model Training
      ↓
Model Comparison
      ↓
Model Evaluation
      ↓
Final Prediction
