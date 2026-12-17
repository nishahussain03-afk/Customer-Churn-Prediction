# Customer Churn Prediction Using Machine Learning

## 1. Project Overview

Customer Churn Prediction is a Machine Learning project that predicts
whether a customer will leave a company or continue using its services.

This project uses Logistic Regression to classify telecom customers into
two categories: Churn (Yes) and No Churn (No).

The main objective is to help companies identify customers who are
likely to leave and improve customer retention.

## 2. Objectives

-   To understand customer behaviour using Machine Learning.
-   To analyze customer information and service details.
-   To preprocess and clean the dataset.
-   To train a Logistic Regression classification model.
-   To predict customer churn.
-   To evaluate model performance using accuracy and other
    classification metrics.

## 3. Dataset Information

**Dataset Name:** Telco Customer Churn Dataset

**File Name:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

**Dataset Source:** IBM Telco Customer Churn Dataset

**Total Records:** 7,043 customers

**Total Columns:** 21

**Target Variable:** `Churn`

The dataset contains customer information such as:

-   Customer ID
-   Gender
-   Senior Citizen
-   Partner
-   Dependents
-   Tenure
-   Phone Service
-   Internet Service
-   Contract
-   Monthly Charges
-   Total Charges
-   Churn Status

The target column contains two categories:

-   **Yes** -- Customer leaves the company.
-   **No** -- Customer continues using the service.

## 4. Algorithm Used

### Logistic Regression

Logistic Regression is a supervised Machine Learning classification
algorithm used to predict the probability of an outcome.

In this project, it predicts whether a telecom customer will leave the
company or continue using its services.

## 5. Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Joblib
-   Visual Studio Code

## 6. Project Structure

``` text
Tel-customer-churn/
│
├── Customer_Churn_Prediction.py
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── customer_churn_model.pkl
└── README.md
```

## 7. Installation

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

Check the Python version:

``` powershell
python --version
```

### Step 2: Install Required Libraries

Open the VS Code terminal and execute:

``` powershell
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

If the `python` command does not work, use:

``` powershell
py -m pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

**Note:** Use `python -m pip` instead of `pip` if Windows blocks the pip
executable.

## 8. How to Execute the Project

### Step 1: Open the Project Folder

Open the `Tel-customer-churn` folder in Visual Studio Code.

### Step 2: Check the Files

Make sure the following files are available in the same folder:

-   `Customer_Churn_Prediction.py`
-   `WA_Fn-UseC_-Telco-Customer-Churn.csv`

### Step 3: Open Terminal

In Visual Studio Code:

1.  Click **Terminal**.
2.  Select **New Terminal**.
3.  Make sure the terminal is opened inside the project folder.

### Step 4: Install Libraries

``` powershell
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

### Step 5: Run the Python Program

Execute:

``` powershell
python Customer_Churn_Prediction.py
```

Alternatively:

``` powershell
py Customer_Churn_Prediction.py
```

### Step 6: View the Output

The program displays:

-   First five rows of the dataset.
-   Dataset shape.
-   Dataset information.
-   Missing values.
-   Training and testing data.
-   Model accuracy.
-   Confusion matrix.
-   Classification report.
-   Customer churn prediction.

Two visualization graphs are also generated.

## 9. Working Process

1.  Import the required Python libraries.
2.  Load the Telco Customer Churn dataset.
3.  Display and understand the dataset.
4.  Convert `TotalCharges` into numeric values.
5.  Remove the unnecessary `customerID` column.
6.  Convert the `Churn` target variable into numerical values.
7.  Separate input features and target variables.
8.  Identify numerical and categorical columns.
9.  Handle missing values using `SimpleImputer`.
10. Apply `StandardScaler` for numerical features.
11. Apply `OneHotEncoder` for categorical features.
12. Split the dataset into training and testing data.
13. Train the Logistic Regression model.
14. Predict customer churn.
15. Evaluate the model using accuracy, confusion matrix and
    classification report.
16. Generate visualization graphs.
17. Save the trained model using Joblib.

## 10. Model Evaluation

The model is evaluated using the following metrics:

-   **Accuracy:** Measures the percentage of correctly predicted
    results.
-   **Confusion Matrix:** Displays correct and incorrect classification
    results.
-   **Precision:** Measures how many predicted churn customers actually
    churned.
-   **Recall:** Measures how many actual churn customers were correctly
    identified.
-   **F1-Score:** Represents the balance between precision and recall.

## 11. Expected Output

``` text
First Five Rows:
[Displays first five customer records]

Dataset Shape:
(7043, 21)

Training Data:
(5634, 20)

Testing Data:
(1409, 20)

Model Accuracy:
[Actual accuracy] %

Confusion Matrix:
[Displays confusion matrix values]

Classification Report:
[Displays precision, recall and f1-score]

Model Saved Successfully!

Prediction:
Customer Will Stay (No Churn)
```

**Note:** Accuracy and prediction values depend on the actual execution
of the program. The prediction shown above is an example, not a
guaranteed result.

## 12. Visualizations

The project generates two graphs:

### 1. Customer Churn Confusion Matrix

Displays the actual and predicted customer churn classifications using a
heatmap.

### 2. Customer Churn Distribution

Displays the distribution of customers who leave and continue using the
company's services.

## 13. Model Saving

The trained model is saved using Joblib.

**Generated File:** `customer_churn_model.pkl`

This file contains the complete trained Machine Learning pipeline,
including preprocessing and Logistic Regression. It can be loaded later
to make predictions without retraining the model.

## 14. Applications

-   Telecom companies.
-   Customer relationship management.
-   Customer retention strategies.
-   Business analytics.
-   Customer behaviour analysis.
-   Predictive business decision-making.

## 15. Advantages

-   Helps identify customers who may leave.
-   Supports better business decisions.
-   Automates customer churn prediction.
-   Helps improve customer retention.
-   Processes numerical and categorical customer information.

## 16. Conclusion

Customer Churn Prediction is a Machine Learning project that uses
Logistic Regression to identify customers who are likely to leave a
telecom company. It helps businesses understand customer behaviour,
analyze churn patterns and improve customer retention strategies.

## 17. Author

**Afreen Nisha M.**

B.Sc Computer Science with Artificial Intelligence

## 18. GitHub Repository

Project Reference:

https://github.com/manishadharani1305-glitch/Customer-Churn-Prediction
