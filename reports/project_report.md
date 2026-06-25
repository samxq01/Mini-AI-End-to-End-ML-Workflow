# Mini AI Project – End-to-End Machine Learning Workflow
## Titanic Survival Prediction

## 1. Problem Statement
The objective of this project is to build an end-to-end machine learning workflow to predict whether a passenger survived the Titanic disaster. The project demonstrates the full pipeline of a real-world AI/ML project, including data loading, preprocessing, exploratory data analysis, model building, evaluation, and insight generation.

## 2. Dataset
The Titanic dataset contains information about passengers such as age, sex, passenger class, fare, family size, and embarkation point. The target variable is **Survived**, which indicates whether a passenger survived the disaster.

## 3. Workflow

### 3.1 Data Loading
The Titanic dataset was loaded using Pandas and inspected for shape, columns, data types, and missing values.

### 3.2 Data Cleaning
The following preprocessing steps were performed:
- Missing values in **Age** were filled using the median.
- Missing values in **Embarked** were filled using the mode.
- The **Cabin** column was dropped because it contained many missing values.
- Unnecessary columns such as **PassengerId**, **Name**, and **Ticket** were removed.
- Categorical variables like **Sex** and **Embarked** were encoded numerically.

### 3.3 Exploratory Data Analysis
EDA was performed to understand data distribution and relationships:
- Survival count plot
- Age distribution plot
- Survival by gender analysis
- Correlation heatmap

### 3.4 Model Building
Two supervised learning models were trained:
- Logistic Regression
- Decision Tree Classifier

The dataset was split into training and testing sets using an 80/20 ratio.

### 3.5 Model Evaluation
The models were evaluated using:
- Accuracy Score
- Classification Report
- Confusion Matrix

## 4. Results
The models achieved reasonable classification performance on the Titanic dataset. Logistic Regression provided strong baseline results, while Decision Tree offered an interpretable tree-based alternative. Performance was compared based on accuracy and precision/recall metrics.

## 5. Key Insights
- Female passengers had a higher survival rate than male passengers.
- Passengers in higher classes were more likely to survive.
- Proper preprocessing significantly improved the usability of the dataset.
- The project demonstrates a complete end-to-end machine learning workflow from raw data to insights.

## 6. Conclusion
This mini AI project successfully implemented an end-to-end machine learning workflow on the Titanic dataset. It covered dataset selection, cleaning, EDA, model training, evaluation, and insight generation. The project highlights the importance of structured preprocessing and model comparison in building effective ML solutions.