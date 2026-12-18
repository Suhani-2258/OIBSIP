# Level 1 - Task 2: Customer Segmentation Analysis
Customer segmentation using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering.
# Level 1 - Task 2: Customer Segmentation Analysis

## 📌 Project Overview
This project performs **Customer Segmentation Analysis** using **RFM (Recency, Frequency, Monetary)** metrics and **K-Means Clustering** as part of the **Oasis Infobyte Data Analytics Internship (OIBSIP)**. The goal is to group e-commerce customers based on purchasing behavior so businesses can run targeted marketing campaigns.

## 📂 Files in This Folder
- `Customer_Segmentation_RFM.ipynb` – Jupyter Notebook containing data cleaning, RFM calculation, feature scaling, Elbow Method, K-Means clustering, visualizations, and segment profiles.
- `README.md` – Project documentation, dataset source, methodology, and marketing recommendations.

## 📊 Dataset Details
- **Source:** Kaggle – **Online Retail II Dataset** (`online_retail_II.xlsx`, sheet: `Year 2009-2010`)
- **Key Columns:** `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, `Country`
- *Note: Because `online_retail_II.xlsx` exceeds GitHub's 25 MB web upload limit (45.62 MB), the raw file is not uploaded to this repository. You can download it directly from Kaggle.*

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas & NumPy
- Scikit-learn (`StandardScaler`, `KMeans`)
- Matplotlib & Seaborn
- Google Colab / Jupyter Notebook

## 🔍 Methodology & Analysis Performed
1. **Data Cleaning:** Removed records with missing `Customer ID` as well as cancelled/invalid transactions (`Quantity <= 0` or `Price <= 0`). Converted `InvoiceDate` to datetime and computed `TotalPrice = Quantity * Price`.
2. **RFM Feature Engineering:** Calculated customer-level metrics:
   - **Recency:** Days since the customer's last purchase.
   - **Frequency:** Number of unique invoices/orders.
   - **Monetary:** Total spend (Customer Lifetime Value proxy) and `AvgPurchaseValue`.
3. **Feature Scaling:** Standardized `Recency`, `Frequency`, and `Monetary` using `StandardScaler`.
4. **Optimal Cluster Selection:** Used the **Elbow Method** (`K = 1` to `10`) to plot Inertia (WCSS) and select the optimal number of clusters (`K = 4`).
5. **K-Means Clustering & Profiling:** Trained K-Means and summarized each cluster using mean RFM values and customer count.
6. **Visualizations:**
   - Elbow Curve
   - Scatter plot: **Recency vs Monetary**
   - Scatter plot: **Frequency vs Monetary**
   - Bar chart: **Number of Customers per Cluster**

## 💡 Segment-Wise Marketing Recommendations
*(Match each label to the corresponding cluster number from your `cluster_profile` table.)*
- **Champions / VIPs** (Low Recency, High Frequency, High Monetary): Offer exclusive early access, loyalty rewards, and personalized perks.
- **Loyal Customers** (Moderate–Low Recency, Good Frequency): Focus on upselling, cross-selling, and referral bonuses.
- **At-Risk Customers** (High Recency, Past Monetary Value): Run win-back email campaigns and limited-time discount offers.
- **Occasional / Low-Value Buyers** (High Recency, Low Frequency & Spend): Use low-cost automated reminders and bundled product promotions.

## ▶️ How to Run
1. Download `Customer_Segmentation_RFM.ipynb` from this folder.
2. Download `online_retail_II.xlsx` from Kaggle (**RFM Analysis Online Retail II** / **Online Retail II dataset**).
3. Open the notebook in **Google Colab** or **Jupyter Notebook** and upload `online_retail_II.xlsx` to the working directory.
4. Run all cells from top to bottom.

---
**Submitted by:** Suhani Kumari  
**Internship:** Oasis Infobyte – Data Analytics (December 2026)  
**Repository:** `OIBSIP`
```[cite: 1, 4, 19]

Commit hone ke baad batao—phir hum **Level 1 - Task 3 (Cleaning Data)** shuru karenge!
