# 🚢 Titanic Dataset – Data Cleaning & Preprocessing

## 📌 Project Overview

This project focuses on cleaning and preprocessing the Titanic dataset as part of my AI & ML Internship – Task 1.

The main objective is to prepare raw data for machine learning by handling missing values, encoding categorical variables, normalizing and standardizing numerical features, and identifying and removing outliers.

## 🎯 Project Objectives

- Import and explore the Titanic dataset.
- Identify and handle missing values.
- Encode categorical variables.
- Normalize numerical features.
- Standardize numerical features.
- Visualize outliers using boxplots.
- Detect and remove outliers using the IQR method.

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Project Structure

```text
titanic-data-cleaning/
│
├── README.md
├── data_cleaning.ipynb
└── titanic.csv
```

## 📊 Dataset Information

- Dataset: Titanic
- Original rows: 891
- Original columns: 14
- Source: Seaborn built-in Titanic dataset

## ⚙️ Data Preprocessing Steps

### 1. Data Loading and Exploration
Loaded the Titanic dataset and explored its structure, columns, data types, and statistical information.

### 2. Handling Missing Values
Identified missing values and applied appropriate preprocessing techniques to handle them.

### 3. Encoding Categorical Variables
Converted categorical variables into numerical representations for machine learning compatibility.

### 4. Normalization
Applied normalization techniques to numerical features.

### 5. Standardization
Standardized numerical features to bring them to a common scale.

### 6. Outlier Detection
Used boxplots to visualize and identify potential outliers.

### 7. Outlier Removal
Applied the Interquartile Range (IQR) method to remove detected outliers.

## 📈 Project Results

| Processing Stage | Rows | Columns |
|---|---:|---:|
| Original dataset | 891 | 14 |
| After cleaning | 891 | 14 |
| After outlier removal | 577 | 14 |
| After encoding | 891 | 18 |

**Missing values after cleaning:** 0

Note: The outlier removal stage reduced the dataset by 314 rows. These removals should be reviewed to ensure valid observations are not unnecessarily discarded.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open `data_cleaning.ipynb` using Google Colab or Jupyter Notebook.
3. Install the required libraries if necessary:

```python
pip install pandas numpy matplotlib seaborn
```

4. Run the notebook cells step by step.
5. Explore the preprocessing results and visualizations.

## 📁 Repository Files

- `data_cleaning.ipynb` – Complete Python notebook containing the data cleaning and preprocessing workflow.
- `titanic.csv` – Titanic dataset used in the project.
- `README.md` – Project documentation.

## 🎓 Internship Information

**Internship Domain:** Artificial Intelligence & Machine Learning

**Task:** Task 1 – Data Cleaning & Preprocessing

**Project:** Titanic Dataset Preprocessing

## 👨‍💻 Author

**Aman Koushik Aavula**

GitHub: [aavulaamankoushik24-collab](https://github.com/aavulaamankoushik24-collab)

---

⭐ Thank you for visiting my project repository!
