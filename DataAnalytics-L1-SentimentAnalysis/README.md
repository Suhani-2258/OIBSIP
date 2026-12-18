# Level 1 - Task 4: Sentiment Analysis
NLP sentiment classification (Positive, Negative, Neutral) using TF-IDF and machine learning classifiers.
# Level 1 - Task 4: Sentiment Analysis

## 📌 Project Overview
This project builds a machine learning pipeline to classify social media text into sentiment categories (`Positive`, `Negative`, `Neutral`, and `Irrelevant`) as part of the **Oasis Infobyte Data Analytics Internship (OIBSIP)**. The workflow includes text preprocessing, TF-IDF feature extraction, WordCloud visualization, model comparison, confusion matrices, and error analysis.

## 📂 Files in This Folder
- `Sentiment_Analysis.ipynb` – Jupyter Notebook containing preprocessing, TF-IDF vectorization, model training, evaluation, WordClouds, and error analysis.
- `README.md` – Project documentation, methodology, and results summary.

## 📊 Dataset Details
- **Source:** Kaggle – **Twitter Sentiment Analysis** (`twitter_training.csv`)
- **Columns Used:** `ID`, `Entity`, `Sentiment` (target), `Text` (tweet content)
- *Note: If `twitter_training.csv` is not included due to file size, you can download it directly from Kaggle.*

## 🛠️ Tools & Libraries Used
- Python 3
- Pandas & NumPy
- NLTK (`stopwords`, `word_tokenize`)
- WordCloud
- Scikit-learn (`TfidfVectorizer`, `MultinomialNB`, `LogisticRegression`, evaluation metrics)
- Matplotlib & Seaborn
- Google Colab / Jupyter Notebook

## 🔍 Methodology & Analysis Performed
1. **Data Loading & Inspection:** Loaded `twitter_training.csv`, dropped null entries, and plotted the sentiment class distribution.
2. **Text Preprocessing:** Lowercased text, removed URLs and non-alphabetic characters, tokenized using NLTK, and filtered out English stopwords.
3. **Exploratory Visualization:** Generated a **WordCloud** for each sentiment class to inspect dominant terms.
4. **Feature Extraction (TF-IDF):** Converted cleaned text into numerical features using `TfidfVectorizer` (`max_features=10000`, `ngram_range=(1, 2)`).
5. **Train/Test Split:** Stratified **80/20** split to preserve class distribution.
6. **Model Training & Evaluation:** Trained and compared **Multinomial Naive Bayes** and **Logistic Regression** using Accuracy, Precision, Recall, F1-Score, and Confusion Matrices.
7. **Error Analysis:** Inspected **5 misclassified examples** to understand common failure modes (such as sarcasm, short ambiguous tweets, mixed sentiment, and negation loss during stopword removal).

## 🏆 Results Summary
- **Best Performing Model:** **Logistic Regression**
- **Test Accuracy:** **74.12%** (`0.7412`)

## 💡 Real-World Applications
- Social media brand monitoring and reputation tracking
- Automated customer feedback & support ticket triage

## ▶️ How to Run
1. Download `Sentiment_Analysis.ipynb` from this folder.
2. Download `twitter_training.csv` from Kaggle (**Twitter Sentiment Analysis** dataset).
3. Open the notebook in **Google Colab** or **Jupyter Notebook** and upload `twitter_training.csv`.
4. Run all cells from top to bottom.

---
**Submitted by:** Suhani Kumari  
**Internship:** Oasis Infobyte – Data Analytics (December 2026)  
**Repository:** `OIBSIP`
```[cite: 1, 4, 5, 23, 25]

