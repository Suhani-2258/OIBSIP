# Level 1 - Task 3: Cleaning Data
Data cleaning project covering missing values, duplicates, standardization, outliers, and before/after quality summary.
# Level 1 - Task 3: Cleaning Data

## 📌 Project Overview
This project focuses on **systematic data cleaning and data-quality assessment** as part of the **Oasis Infobyte Data Analytics Internship (OIBSIP)**. Using the Titanic dataset (`train.csv`), the goal is to identify and fix missing values, duplicate records, inconsistent text formatting, incorrect data types, and numeric outliers—while preserving the raw file and documenting every cleaning decision.

## 📂 Files in This Folder
- `Data_Cleaning_Titanic.ipynb` – Jupyter Notebook documenting the end-to-end data cleaning workflow and quality checks.
- `train.csv` – Original raw Titanic dataset (kept untouched).
- `cleaned_titanic.csv` – Final cleaned, analysis-ready dataset.
- `README.md` – Project documentation, methodology, and before/after quality summary.

## 📊 Dataset Details
- **Source:** Kaggle – **Titanic Dataset** (`train.csv`)
- **Rows & Columns:** 891 rows × 12 columns

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas & NumPy
- Google Colab / Jupyter Notebook

## 🔍 Cleaning Steps Performed
1. **Initial Data-Quality Report:** Inspected dataset shape, data types, missing values per column, duplicate rows, and summary statistics.
2. **Missing Value Treatment:**
   - `Age`: Imputed with the **median** (robust to outliers/skewness).
   - `Embarked`: Imputed with the **mode** (most frequent category).
   - `Cabin`: Converted into a binary `HasCabin` feature (`1` if present, `0` if missing) before dropping the original column due to high missingness.
3. **Duplicate Removal:** Checked for and removed any exact duplicate rows (0 duplicates found).
4. **Standardization & Data Type Fixes:**
   - Standardized whitespace and casing for `Sex` (lowercase) and `Embarked` (uppercase).
   - Cast `PassengerId` to string and `Fare` to float.
5. **Outlier Handling (IQR Method):** Detected extreme `Fare` outliers using the Interquartile Range (`IQR`) bounds and capped (Winsorized) them to preserve valid passenger records while reducing skew.
6. **Export:** Saved the final dataset as `cleaned_titanic.csv` without overwriting the raw `train.csv`.

## 📈 Before vs. After Quality Summary
| Metric | Before Cleaning | After Cleaning |
| :--- | :---: | :---: |
| **Row Count** | 891 | 891 |
| **Column Count** | 12 | 12 |
| **Total Missing Values** | 866 | 0 |
| **Duplicate Rows** | 0 | 0 |

## ▶️ How to Run
1. Download `Data_Cleaning_Titanic.ipynb` and `train.csv` from this folder.
2. Open the notebook in **Google Colab** or **Jupyter Notebook**.
3. Ensure `train.csv` is in the same directory (or uploaded to Colab session storage).
4. Run all cells from top to bottom to reproduce `cleaned_titanic.csv` and the quality summary.

---
**Submitted by:** Suhani Kumari  
**Internship:** Oasis Infobyte – Data Analytics (December 2026)  
**Repository:** `OIBSIP`
```[cite: 1, 4, 22]

