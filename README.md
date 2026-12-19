# 📱 Google Play Store Data Analysis

<p align="left">
  <b>   📊 Exploratory Data Analysis | Python | Data Visualization</b>
</p>

---

## 📌 Project Overview

This project explores the Google Play Store dataset to understand application trends, ratings, installations, pricing, app sizes, content ratings and user reviews.

Using Python and data visualization libraries, the project performs data cleaning, exploratory data analysis (EDA) and sentiment analysis to discover meaningful insights from app data.

## 🎯 Project Objectives

- 📂 Analyze application distribution across categories.
- ⭐ Compare average ratings across app categories.
- 💰 Explore free and paid application distribution.
- 📈 Identify the most installed applications.
- 💎 Analyze the most expensive applications.
- 📦 Examine application sizes across categories.
- 😊 Understand user review sentiment.
- 📅 Analyze application update trends.
- 🔗 Explore correlations between numerical variables.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🐍 Python | Data analysis |
| 📓 Google Colab | Development environment |
| 🧮 Pandas | Data manipulation |
| 🔢 NumPy | Numerical operations |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical visualization |

## 🧹 Data Cleaning & Preprocessing

The datasets were cleaned and prepared before analysis.

- Removed duplicate records.
- Handled missing values.
- Converted reviews, installs and prices into numeric formats.
- Converted app sizes into MB.
- Standardized application types.
- Removed invalid rating records.
- Converted update dates into datetime format.
- Removed reviews with missing review text or sentiment.

Missing app ratings and sizes were retained rather than filled with assumed values.

## 📊 Exploratory Data Analysis

The following analyses and visualizations were performed:

1. 📂 App count by category.
2. ⭐ Average rating by category.
3. 💰 Free vs Paid app distribution.
4. 📈 Top 10 most installed apps.
5. 💎 Top 10 most expensive apps.
6. 😊 User sentiment distribution.
7. 📊 Average sentiment polarity.
8. ⭐ Average rating by app type.
9. 📥 Total installs by category.
10. 📦 Average app size by category.
11. 🔞 App distribution by content rating.
12. 📅 Application updates by year.
13. 🔗 Correlation heatmap.

## 🔍 Key Insights

- 🎮 GAME is the leading category by total installations.
- 📞 COMMUNICATION ranks second in total installations.
- 📦 GAME applications have the highest average app size among the analyzed categories, at 44.13 MB.
- 🆓 Free applications represent approximately 92.6% of the dataset.
- 😊 Positive reviews account for approximately 64% of analyzed reviews.
- 🔗 Reviews and installations have a moderate positive correlation of 0.63.
- 📅 The year 2018 has the highest number of app updates in this dataset.

---

## 🖼️ Project Screenshots

### 📂 Dataset Preview
<img width="1730" height="422" alt="Screenshot 2026-12-19 172349" src="https://github.com/user-attachments/assets/e9fd806c-291c-4b2d-ab16-dd3d1d7a7de7" />
<img width="1242" height="302" alt="Screenshot 2026-12-19 172453" src="https://github.com/user-attachments/assets/f9a22f4d-6ea3-4be5-8b10-dda0b37ad055" />

---

### 🧹 Data Cleaning
<img width="805" height="532" alt="Screenshot 2026-12-19 172719" src="https://github.com/user-attachments/assets/2cf9571e-97c6-4936-a0fc-98b51c35aa2f" />
<img width="648" height="595" alt="Screenshot 2026-12-19 172750" src="https://github.com/user-attachments/assets/02df11b3-72f2-47a1-8961-298617efe0b4" />
<img width="648" height="702" alt="Screenshot 2026-12-19 172816" src="https://github.com/user-attachments/assets/8021a377-9386-466e-bfe5-b8672a8d6374" />
<img width="487" height="280" alt="Screenshot 2026-12-19 172833" src="https://github.com/user-attachments/assets/634950bf-a7d1-4ebf-9ec6-84f6d2ae64fb" />

---

### 📊 App Category Distribution
<img width="1320" height="632" alt="Screenshot 2026-12-19 173025" src="https://github.com/user-attachments/assets/466da2ed-48bd-46f9-9dfe-4546a59c2030" />

---

### ⭐ Average Ratings
<img width="1287" height="622" alt="Screenshot 2026-12-19 173313" src="https://github.com/user-attachments/assets/036e9cad-bc46-40ae-8e9e-276fa13d0131" />

---

### 💰 Free vs Paid Applications
<img width="608" height="476" alt="Screenshot 2026-12-19 173454" src="https://github.com/user-attachments/assets/1d4ecab8-71c3-44b2-bcc1-e96d5e87c475" />

---

### 📈 Most Installed Applications
<img width="1267" height="483" alt="Screenshot 2026-12-19 173617" src="https://github.com/user-attachments/assets/b4689317-d8bf-4666-a5f3-872e3736cbcc" />

---


### 😊 Sentiment Analysis
<img width="690" height="456" alt="Screenshot 2026-12-19 173727" src="https://github.com/user-attachments/assets/8e21d9d7-3f2a-408e-9141-04534bb769dd" />

---


### 📥 Category-wise Installations
<img width="1271" height="482" alt="Screenshot 2026-12-19 173835" src="https://github.com/user-attachments/assets/2d7ffab9-1ec9-428f-b562-ba61b0e671d7" />

---


### 📅 App Update Trends
<img width="942" height="491" alt="Screenshot 2026-12-19 173952" src="https://github.com/user-attachments/assets/b1848f49-2cd2-4c47-82a9-a03e14f1b1c0" />

---


### 🔗 Correlation Analysis
<img width="956" height="490" alt="Screenshot 2026-12-19 174053" src="https://github.com/user-attachments/assets/45163c33-869c-4ce3-aeb9-d041f556106d" />

---

## 📁 Project Structure

```text
DataAnalytics-L2-GooglePlayStoreAnalysis/
│
├── OIBSIP_Task3_Google_Play_Store_Analysis.ipynb
├── Google_Play_Store_Cleaned_Apps.csv
├── Google_Play_Store_Cleaned_Reviews.csv
├── README.md
│
└── screenshots/
    ├── 01_dataset_preview.png
    ├── 02_data_cleaning.png
    ├── 03_category_distribution.png
    ├── 04_average_ratings.png
    ├── 05_free_vs_paid.png
    ├── 06_top_installed_apps.png
    ├── 07_sentiment_analysis.png
    ├── 08_category_installs.png
    ├── 09_yearly_updates.png
    └── 10_correlation_heatmap.png
```

## 📥 Dataset Source & License

Original Dataset: [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)

**License:** Creative Commons Attribution 3.0 (CC BY 3.0).

Dataset attribution and license information should be retained in accordance with the original source's requirements.

## 🚀 Project Outcomes

This project demonstrates practical skills in:

- Data cleaning and preprocessing.
- Exploratory data analysis.
- Statistical analysis.
- Sentiment analysis.
- Data visualization.
- Extracting meaningful insights from real-world datasets.

## 👨‍💻 Author

**Bala Ronanki**

🔗 GitHub: [Ronanki-bala](https://github.com/Ronanki-bala)

---

⭐ Thank you for visiting this project!
