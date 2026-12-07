# Portuguese Bank Marketing – Term Deposit Prediction

## Project Overview

This project focuses on analysing a Portuguese bank's direct marketing campaign data and developing a machine learning model to predict whether a customer is likely to subscribe to a term deposit.

The objective is to help the bank's marketing team identify potential customers, improve campaign effectiveness and make data-driven decisions.

## Dataset

- **Dataset:** Portuguese Bank Marketing – `bank-additional-full.csv`
- **Domain:** Finance / Banking
- **Campaign Period:** May 2008 – November 2010
- **Original Records:** 41,188
- **Records after duplicate removal:** 41,176
- **Input Features:** 20
- **Target Variable:** `y` (yes/no)

The dataset contains customer demographic information, contact details, previous campaign history and social and economic indicators.

## Project Objectives

1. Perform exploratory data analysis to understand customer and campaign behaviour.
2. Clean and preprocess the dataset.
3. Identify patterns associated with term deposit subscriptions.
4. Build and compare multiple machine learning classification models.
5. Recommend marketing strategies based on analytical findings.
6. Develop a reusable prediction pipeline.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Inspected dataset structure and data quality.
- Identified and removed 12 duplicate records.
- Analysed explicit `unknown` categorical values.
- Handled the special `pdays = 999` value.
- Created a `previously_contacted` feature.
- Excluded `duration` to prevent information leakage because it is only known after a call.
- Applied numerical scaling and categorical one-hot encoding.

### 2. Exploratory Data Analysis (EDA)

Analysed customer demographics, education, occupation, contact methods, campaign history and economic indicators.

Some key observations:

- Only 11.27% of customers subscribed to a term deposit.
- Students and retired customers showed higher subscription rates.
- Cellular contacts had a higher subscription rate than telephone contacts.
- Customers with a successful previous campaign showed a 65.11% subscription rate.
- Repeated campaign contacts showed diminishing subscription rates.

### 3. Machine Learning Models

The following classification algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

A stratified train-validation-test approach was used. Model comparison, cross-validation and threshold selection were performed to account for the imbalanced target variable.

### 4. Final Model – Gradient Boosting

Gradient Boosting was selected as the final model, with a classification threshold of 0.25.

**Final Test Results**

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 87.88% |
| Precision | 46.63% |
| Recall | 52.16% |
| F1-Score | 49.24% |
| ROC-AUC | 0.7944 |
| PR-AUC | 0.4637 |

The top-scored 10% of customers achieved a 49.51% subscription rate, approximately 4.39 times the overall subscription rate.

## Business Recommendations

- Prioritise customers with higher predicted subscription probabilities.
- Consider customer segments with higher historical conversion rates.
- Give attention to customers with successful previous campaign outcomes.
- Evaluate contact frequency to avoid unnecessary repeated calls.
- Consider contact channel and campaign timing when planning marketing activities.
- Monitor model performance as economic conditions and customer behaviour change.

## Limitations

- The dataset contains historical campaign records from 2008–2010.
- The random test split does not fully measure performance on future campaigns.
- Economic indicators contribute substantially to model feature importance.
- The model predicts likelihood; it does not guarantee customer subscription.
- Further validation using recent campaign data and business-specific cost analysis is needed before production deployment.

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/portuguese-bank-marketing-prediction.git
   ```

2. Navigate to the project directory:

   ```bash
   cd portuguese-bank-marketing-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
   ```

4. Place `bank-additional-full.csv` in the expected dataset location used by the notebook.

5. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open and run the project notebook.

## Conclusion

This project demonstrates how exploratory data analysis and machine learning can support banking marketing decisions. The Gradient Boosting model provides a way to rank potential customers by their likelihood of subscribing to a term deposit, helping marketing teams prioritise their outreach.

The project highlights the importance of data preprocessing, appropriate evaluation metrics, business interpretation and responsible model deployment.

---

**Project:** PRCP-1000 – Portuguese Bank Marketing  
**Domain:** Finance / Banking  
**Focus:** Exploratory Data Analysis | Machine Learning | Classification | Business Insights
