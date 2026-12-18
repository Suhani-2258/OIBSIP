# Level 2 - Task 1: Predicting House Prices with Linear Regression
Regression model to predict house prices with EDA, encoding, evaluation metrics, residual analysis, and coefficient interpretation.
# Level 2 - Task 1: Predicting House Prices with Linear Regression

## 📌 Project Overview
This project builds regression models to predict residential house sale prices (`SalePrice`) as part of the **Oasis Infobyte Data Analytics Internship (OIBSIP)**. Using the **Ames Housing (`train.csv`)** dataset from Kaggle, the workflow covers exploratory data analysis, missing value imputation, categorical encoding, Linear Regression (along with Ridge and Lasso comparisons), residual diagnostics, and feature coefficient interpretation.

## 📂 Files in This Folder
- `House_Price_Prediction.ipynb` – Jupyter Notebook containing EDA, preprocessing, model training, evaluation metrics, residual plots, and feature importance visualization.
- `train.csv` – Dataset used for training and testing the regression models (sourced from Kaggle).
- `README.md` – Project documentation, methodology, and usage instructions.

## 📊 Dataset Details
- **Source:** Kaggle – **House Prices: Advanced Regression Techniques** (`train.csv`)
- **Target Variable:** `SalePrice`
- **Selected Key Features:** `OverallQual`, `GrLivArea`, `GarageCars`, `GarageArea`, `TotalBsmtSF`, `1stFlrSF`, `FullBath`, `TotRmsAbvGrd`, `YearBuilt`, `YearRemodAdd`, `Neighborhood`, `KitchenQual`, `ExterQual`

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas & NumPy
- Scikit-learn (`LinearRegression`, `Ridge`, `Lasso`, `train_test_split`, `mean_squared_error`, `r2_score`)
- Matplotlib & Seaborn
- Google Colab / Jupyter Notebook

## 🔍 Methodology & Analysis Performed
1. **Exploratory Data Analysis (EDA):** Inspected dataset shape, missing values, summary statistics, and plotted the `SalePrice` distribution.
2. **Feature Selection & Imputation:** Selected 13 high-impact numeric and categorical predictors. Imputed numeric nulls with the **median** and categorical nulls with the **mode**.
3. **Correlation Analysis:** Built a correlation heatmap to identify the numeric features most strongly correlated with `SalePrice`.
4. **Encoding & Splitting:** Applied One-Hot Encoding (`pd.get_dummies(..., drop_first=True)`) and performed an **80/20 train-test split** (`random_state=42`).
5. **Model Training & Comparison:** Trained and evaluated **Linear Regression**, **Ridge Regression** (`alpha=10.0`), and **Lasso Regression** (`alpha=100.0`) using **MSE**, **RMSE**, and **R² Score**.
6. **Diagnostic Plots:** Generated **Actual vs. Predicted SalePrice** and **Residual Plot** to check prediction accuracy and error distribution.
7. **Coefficient Interpretation:** Ranked and visualized the top 15 feature coefficients (by absolute magnitude) to see which factors most strongly increase or decrease predicted house prices.

## ▶️ How to Run
1. Download `House_Price_Prediction.ipynb` and `train.csv` from this folder.
2. Open the notebook in **Google Colab** or **Jupyter Notebook**.
3. Ensure `train.csv` is in the same directory (or uploaded to Colab session storage).
4. Run all cells from top to bottom.

---
**Submitted by:** Suhani Kumari  
**Internship:** Oasis Infobyte – Data Analytics (December 2026)  
**Repository:** `OIBSIP`
