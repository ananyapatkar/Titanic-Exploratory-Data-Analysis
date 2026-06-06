# Titanic Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the famous **Titanic dataset** using **Python, Pandas, Matplotlib, and Seaborn**. The objective is to understand the dataset, identify patterns and relationships, detect missing values and outliers, and derive meaningful insights through statistical summaries and visualizations.

---

## 🎯 Objective

* Perform statistical analysis using Pandas.
* Visualize data using Matplotlib and Seaborn.
* Identify patterns, trends, and anomalies.
* Study factors affecting passenger survival.
* Generate meaningful observations from the dataset.

---

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📂 Dataset

The project uses the **Titanic dataset**, which includes:

* `train.csv`
* `test.csv`
* `gender_submission.csv`

The analysis is primarily performed on **train.csv**, as it contains the target variable (`Survived`).

---

## 📊 Exploratory Data Analysis Performed

* Dataset overview (`head()`, `info()`, `describe()`)
* Missing value analysis
* Duplicate value check
* Frequency analysis using `value_counts()`
* Age distribution histogram
* Fare boxplot (outlier detection)
* Survival distribution
* Gender vs Survival analysis
* Passenger Class vs Survival analysis
* Age vs Fare scatter plot
* Pairplot visualization
* Correlation heatmap
* Additional relationship analysis

---

## 🔍 Key Findings

* The dataset contains **891 passenger records**.
* Missing values are present in the **Age**, **Cabin**, and **Embarked** columns.
* Most passengers belonged to **Third Class (Pclass = 3)**.
* Around **62% of passengers did not survive**.
* Female passengers had a significantly higher survival rate than male passengers.
* First-class passengers had better survival chances compared to second and third-class passengers.
* Ticket Fare contains several outliers and exhibits a right-skewed distribution.
* Fare and Passenger Class show a noticeable relationship with survival.

---


## 🚀 How to Run

1. Clone the repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries:

   ```
   pip install pandas numpy matplotlib seaborn
   ```
4. Run all cells sequentially to reproduce the analysis and visualizations.

---

## 📈 Outcome

This project demonstrates the use of Exploratory Data Analysis (EDA) techniques to uncover meaningful insights from the Titanic dataset and serves as a foundation for future machine learning classification models.


