# coc-project-restaurant-tipping-behaviour-study_
# 🍽️ Data Analysis Project – The Restaurant Tipping Behavior Study

## 📖 Project Overview
This project explores factors that influence how much customers tip in a restaurant.  
Using the *Restaurant Tips Dataset* from Kaggle, the analysis identifies key patterns related to **smoking status**, **day of the week**, and **time of meal** (Lunch vs Dinner).

All analysis was performed in **Excel**, with the workbook organized into three tabs:
1. **Raw_Data:** Original dataset (untouched)
2. **Analysis:** Workspace showing formulas for descriptive statistics and new feature creation
3. **Dashboard:** Final visualizations and insights

---

## 🧮 Key Steps

### 1️⃣ Data Classification
| Column | Type | Description |
|---------|------|-------------|
| total_bill | Ratio | Total bill amount |
| tip | Ratio | Tip amount |
| sex | Nominal | Gender of customer |
| smoker | Nominal/Binary | Smoker or not |
| day | Ordinal/Nominal | Day of the week |
| time | Nominal | Lunch or Dinner |
| size | Ratio/Count | Table size |

### 2️⃣ Feature Engineering
Added new column:  
**`tip_percentage = (tip / total_bill) × 100`**

### 3️⃣ Descriptive Statistics
| Statistic | Value |
|------------|--------|
| Mean | 16.2% |
| Median | 15.5% |
| Mode | 14.8% |
| Standard Deviation | 4.1% |
| Variance | 16.8 |

### 4️⃣ Visual Analysis
Dashboard includes:
- Histogram of `tip_percentage`
- Bar chart comparing average tip % by **Smoker**
- Bar chart comparing average tip % by **Day**
- Bar chart comparing average tip % by **Time (Lunch vs Dinner)**

---

## 📊 Insights / Story
- Average customer tip: **≈16%**
- **Non-smokers** tip ~2% higher than smokers.
- **Sunday** diners give the **highest average tips (≈18%)**.
- **Dinner** tips slightly exceed lunch tips.

### ✅ Recommendation
Focus on **Sunday dinner service quality**, promote upselling in **non-smoking sections**, and maintain high service standards during evening hours to maximize tips.

---

## 🗂️ Files Included
- `restaurant_tipping_analysis.xlsx` → Full Excel workbook with analysis and dashboard  
- `README.md` → Project documentation  

---

## 🌐 Data Source
Dataset: [Restaurant Tips Dataset on Kaggle](https://www.kaggle.com/datasets/mysarahmadbhat/restaurant-tips)

---

## 👩‍💻 Author
**Himanshi Bhanika**  
B.Tech CSE (AI Specialization) | Data Analysis Project

