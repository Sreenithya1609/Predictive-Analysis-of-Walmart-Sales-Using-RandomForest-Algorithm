# Walmart Sales Forecasting Using RandomForest Algorithm

## Project Overview
This project focuses on forecasting Walmart sales using machine learning techniques. Historical sales data and related features are analyzed to identify patterns and build a predictive model. The project follows an end-to-end machine learning workflow including data preprocessing, feature engineering, model training, and evaluation.

---

## Objectives
- Preprocess and analyze Walmart sales data
- Apply feature engineering techniques to improve model performance
- Build a machine learning model for sales forecasting
- Evaluate the model using standard performance metrics
- Interpret the model using feature importance and tree visualization

---

## Dataset
Dataset Name: Walmart Sales Forecast

The dataset contains historical sales data along with influencing factors such as:
- Store and department information
- Temperature
- Fuel price
- Consumer Price Index (CPI)
- Unemployment rate
- Date-related features

Dataset file used in this project:
Walmart Sales data.csv

---

## Technologies Used
- Python
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

---

## Feature Engineering
The following feature engineering steps were performed:
- Handling missing values
- Removing irrelevant or redundant columns
- Creating derived features
- Feature scaling where required
- Feature selection using feature importance

---

## Machine Learning Model
Algorithm: Random Forest  
Learning Type: Supervised Learning  
Task: Sales Forecasting  

Random Forest was chosen because it handles non-linear relationships effectively, reduces overfitting, and provides feature importance for model interpretation.

---

## Model Evaluation
The model performance was evaluated using:
- Accuracy score
- Confusion matrix
- Classification report
- Feature importance analysis

---

## Model Interpretation and Visualization
- A single decision tree was extracted from the Random Forest model to visualize the tree structure
- Feature importance plots were used to identify the most influential features affecting sales

---

## How to Run the Project

1. Clone the repository:
2. Navigate to the project directory:
3. Install the required dependencies:
4. Run the model script:

   $  git clone https://github.com/Sreenithya1609/Predictive-Analysis-of-Walmart-Sales-Using-RandomForest-Algorithm.git && cd walmart-sales-forecast-ml && pip install -r requirements.txt && python model.py




