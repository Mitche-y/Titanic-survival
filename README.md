# Titanic Survival Prediction

## Project Overview

The Titanic Survival Prediction project is a data analysis and machine learning project focused on examining passenger information from the RMS Titanic disaster and developing a predictive model to determine whether a passenger survived or not.

The project explores the relationship between passenger characteristics and survival outcomes, using data analysis, visualisation and Logistic Regression.

The primary objective is to understand the factors associated with passenger survival and demonstrate how machine learning can be applied to a real-world classification problem.

## Project Objectives

The project focuses on the following objectives:

- Explore and understand the Titanic passenger dataset.
- Identify patterns and relationships between passenger characteristics and survival.
- Examine missing values and inconsistencies in the dataset.
- Perform data cleaning and preprocessing.
- Convert categorical variables into numerical representations.
- Build a Logistic Regression classification model.
- Evaluate model performance using appropriate classification metrics.

## Dataset Description

The project uses the Titanic dataset containing information about 891 passengers.

The dataset contains 15 columns, including:

| Feature | Description |
|---|---|
| survived | Whether the passenger survived (0 = No, 1 = Yes) |
| pclass | Passenger ticket class |
| sex | Passenger's sex |
| age | Passenger's age |
| sibsp | Number of siblings or spouses aboard |
| parch | Number of parents or children aboard |
| fare | Passenger ticket fare |
| embarked | Port of embarkation |
| class | Passenger class description |
| who | Passenger category |
| adult_male | Whether the passenger was an adult male |
| deck | Cabin deck information |
| embark_town | Town of embarkation |
| alive | Survival status in text format |
| alone | Whether the passenger travelled alone |

## Technologies and Libraries

The project uses Python and the following libraries:

- **Pandas:** Data loading, manipulation and cleaning.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical visualisation.
- **Scikit-learn:** Machine learning and model evaluation.
- **Jupyter Notebook:** Development environment.

## Project Workflow

### 1. Data Loading and Inspection

The dataset is imported using Pandas.

Initial inspection involves:
- Examining the first few rows.
- Checking dataset dimensions.
- Understanding column types.
- Identifying missing values.
- Examining passenger records.

The original dataset contains 891 passenger records and 15 columns.

### 2. Exploratory Data Analysis (EDA)

Exploratory analysis is performed to understand passenger survival patterns.

Visualisations include:
- Overall passenger survival distribution.
- Survival comparison by sex.
- Survival comparison by passenger class.
- Passenger age distribution.
- Passenger fare distribution.
- Number of siblings and spouses aboard.
- Missing-value distribution.
- Age distribution across passenger classes.

### 3. Data Cleaning and Preprocessing

The dataset is examined for missing values.

The preprocessing steps implemented include:

- Removing the deck column because of its substantial number of missing entries.
- Removing remaining records containing missing values.
- Converting categorical variables into numerical representations using Pandas One-Hot Encoding.
- Preparing the dataset for machine learning.

### 4. Model Development

Logistic Regression is used to develop a binary classification model.

The target variable is:

`survived`

Where:
- 0 represents passengers who did not survive.
- 1 represents passengers who survived.

The dataset is divided into training and testing sets using `train_test_split`.

The model is configured with a maximum of 1,000 iterations.

### 5. Model Evaluation

The model is evaluated using:

- Classification Report
- Confusion Matrix
- Accuracy Score

The recorded notebook output shows an accuracy score of approximately 77.57%.

This represents the proportion of correctly classified observations in the test set.

Further model validation and feature refinement are necessary before treating this as a reliable predictive result.

## Project Structure

```text
TITANIC-SURVIVAL/
│
├── Data/
│
├── Visualisations/
│   ├── survival_distribution.png
│   ├── survival_by_sex.png
│   ├── survival_by_class.png
│   ├── age_distribution.png
│   ├── fare_distribution.png
│   ├── family_members_aboard.png
│   ├── missing_values_heatmap.png
│   └── age_by_passenger_class.png
│
├── TITANIC SURVIVAL.ipynb
├── titanic.csv
├── requirements.txt
└── README.md
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd TITANIC-SURVIVAL
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `TITANIC SURVIVAL.ipynb` and execute the cells sequentially.

Ensure that `titanic.csv` is accessible from the notebook's working directory.

## Key Learning Outcomes

This project demonstrates practical experience with:

- Python programming for data analysis.
- DataFrame manipulation using Pandas.
- Statistical data visualisation.
- Identifying and handling missing data.
- Feature encoding and preprocessing.
- Supervised machine learning.
- Binary classification using Logistic Regression.
- Model evaluation and interpretation.

## Future Improvements

Potential improvements include:

- Testing additional classification algorithms.
- Improving feature selection.
- Comparing model performance across different algorithms.
- Performing cross-validation.
- Improving the treatment of missing values.
- Investigating feature importance and passenger survival patterns.

## Conclusion

The Titanic Survival Prediction project demonstrates the application of data analysis and supervised machine learning to a historical passenger dataset.

It provides a practical foundation for understanding how raw data can be transformed, explored and used to develop predictive models.

The project also serves as an ongoing learning exercise in Python, data preprocessing, statistical visualisation and machine learning.
