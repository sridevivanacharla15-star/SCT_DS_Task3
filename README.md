
# 🧠 Bank Marketing Decision Tree Classifier

This project builds a **Decision Tree Classifier** to predict whether a customer will purchase a product (a term deposit) based on demographic and behavioral data.  
The dataset used is the **Bank Marketing Dataset** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing).

---

## 📊 Dataset Overview

The **Bank Marketing dataset** contains data collected from a Portuguese banking institution.  
The goal is to predict if a client will subscribe to a term deposit (`y = "yes"` or `"no"`).

### Key Files
- `bank-additional-full.csv` — main dataset with 41,188 rows and 20 input features.
- `decision_tree_model.pkl` — trained Decision Tree model.
- `feature_importances.csv` — top feature importance scores.

### Input Features (examples)
| Feature | Description |
|----------|--------------|
| age | Age of the client |
| job | Type of job (admin, technician, etc.) |
| marital | Marital status |
| education | Education level |
| default | Has credit in default? |
| housing | Has housing loan? |
| loan | Has personal loan? |
| contact | Communication type (cellular, telephone) |
| month | Last contact month |
| duration | Duration of last contact (seconds) |
| campaign | Number of contacts during this campaign |
| previous | Number of contacts before this campaign |
| poutcome | Outcome of previous campaign |
| y | Target variable (`yes` = 1, `no` = 0) |


## 📌 Project Overview
This project focuses on analyzing a bank marketing dataset to understand and predict customer behavior regarding term deposit subscriptions. The dataset is commonly used for classification tasks in machine learning.

## 📂 Dataset Details
- The dataset includes various client-related features such as age, job, marital status, education, etc.
- It also includes campaign-related details like contact type, number of contacts made, and previous campaign outcomes.
- The target variable is whether the client subscribed to a term deposit (`yes/no`).

## 🧠 Objectives
1. Perform exploratory data analysis (EDA)
2. Preprocess and clean the dataset
3. Build and evaluate machine learning models
4. Improve predictive performance using hyperparameter tuning

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## 📊 Machine Learning Models
- Logistic Regression
- Decision Trees
- Random Forest
- Support Vector Machines (SVM)
- Gradient Boosting (optional)

## ✅ Expected Outcomes
- Identify key features influencing customer decisions
- Build a classification model to predict deposit subscription
- Evaluate model accuracy, precision, recall, and F1-score

## 🚀 How to Run the Project
1. Clone the repository
2. Install dependencies using `pip install -r requirements.txt`
3. Open the Jupyter notebook
4. Run the cells sequentially

## 📈 Future Enhancements
- Deploying model using Streamlit/Flask
- Adding hyperparameter tuning with GridSearchCV
- Feature engineering for improved accuracy

## 🧩 Author
Developed as part of a machine learning project on bank marketing dataset.





