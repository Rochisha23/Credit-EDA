# Credit-EDA
An Exploratory Data Analysis project on the Home Credit Default Risk dataset, analyzing customer credit history, loan applications, and repayment patterns to identify trends and insights related to credit risk using Python.
# Credit EDA (Exploratory Data Analysis)

## Overview
This project performs an in-depth Exploratory Data Analysis (EDA) on the **Home Credit Application Dataset** (`application_train.csv`). Many applicants struggle to secure loans due to insufficient or non-existent credit histories. The goal of this analysis is to examine customer demographics, financial attributes, and data quality issues to uncover patterns that influence loan repayment and default risk.

---

## Dataset Summary
* **Source File:** `archive/application_train.csv`
* **Dimensions:** 246,009 rows × 123 columns
* **Feature Breakdown:** 107 numerical features (`float64`, `int64`) and 16 categorical features (`object`/`str`)
* **Duplicate Records:** 0 duplicate rows found

---

## Key Findings & Observations

1. **Severe Target Class Imbalance:**
   * **Non-Defaulters (`TARGET = 0`):** ~91.92%
   * **Defaulters (`TARGET = 1`):** ~8.08%
   * *Takeaway:* Any downstream machine learning model will require class-imbalance handling techniques (e.g., SMOTE, class weights, or stratified sampling).

2. **Missing Data Patterns:**
   * Numerous building and property-related features (`COMMONAREA_MEDI`, `NONLIVINGAPARTMENTS_AVG`, `FONDKAPREMONT_MODE`, `LIVINGAPARTMENTS_MODE`, etc.) have **65% to 70% missing values**.
   * `OWN_CAR_AGE` is missing in roughly **65.9%** of records, likely corresponding to applicants who do not own a car.

3. **Applicant Demographics & Financial Profile:**
   * **Gender:** Female applicants significantly outnumber male applicants in the dataset.
   * **Income Type:** The majority of applicants fall under the *Working* category, followed by *Commercial associate*, *Pensioner*, and *State servant*.
   * **Education Level:** Most applicants hold a *Secondary / secondary special* degree, followed by *Higher education*.

---

## Technologies Used
* **Language:** Python 3
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Environment:** Jupyter Notebook / Google Colab

---

## Getting Started

### Prerequisites
Install the required Python libraries:
```bash
pip install pandas numpy matplotlib seaborn jupyter