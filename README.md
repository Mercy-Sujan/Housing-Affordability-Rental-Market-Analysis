# Housing Affordability & Rental Market Analysis

![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy-blue) ![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow) ![Dataset](https://img.shields.io/badge/Dataset-15K%2B%20Listings-orange) ![Cities](https://img.shields.io/badge/Coverage-50%20US%20Cities-green)

## 📌 Overview
Large-scale rental market analysis across **50 U.S. cities** using 15,000+ scraped listings to identify affordability gaps, predict rental pricing trends, and surface demographic risk zones. Built interactive Power BI dashboards for urban planning decision support.

## 🎯 Business Question
*Which U.S. cities face the greatest rental affordability crisis — and what pricing, demographic, and geographic factors drive rental costs?*

## 🛠️ Tools & Technologies
| Category | Tools |
|---|---|
| Language | Python (Pandas, NumPy, Scikit-learn, BeautifulSoup) |
| Modeling | Linear Regression, Gradient Boosting |
| Visualization | Power BI (interactive dashboards) |
| Analysis | Feature Engineering, EDA, Geographic Segmentation |

## 📊 Key Results
- ✅ Scraped and processed **15,000+ rental listings** across 50 U.S. cities
- ✅ Gradient Boosting model achieved **R² ≈ 0.63, MAE ≈ $318**
- ✅ Identified high affordability risk zones by demographic and geographic segmentation
- ✅ Interactive Power BI dashboards for regional pricing pattern visualization

## 🔍 Project Workflow
1. **Data Collection** — scraped 15,000+ rental listings using Python (BeautifulSoup/Requests)
2. **Data Cleaning** — handled missing values, duplicates, outlier rents
3. **Feature Engineering** — derived rent-per-bedroom, location indicators, urban/suburban flags
4. **EDA** — price distribution analysis by city, bedroom count, and neighborhood type
5. **Modeling** — compared Linear Regression and Gradient Boosting for rental price prediction
6. **Segmentation** — demographic and geographic affordability risk zone mapping
7. **Dashboard** — Power BI visualizations for pricing patterns and regional insights

## 📁 Repository Structure
```
housing-affordability-analysis/
│
├── data/
│   └── README.md              # Data collection methodology
│
├── notebooks/
│   ├── 01_scraping.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda_analysis.ipynb
│   └── 04_modeling.ipynb
│
├── dashboards/
│   └── Housing_Affordability_Dashboard.pbix
│
├── visualizations/
│   └── (affordability maps, pricing charts)
│
└── README.md
```

## 📊 Model Performance Summary
| Model | R² Score | MAE |
|---|---|---|
| Linear Regression | ~0.51 | ~$412 |
| Gradient Boosting | ~0.63 | ~$318 |

## 💡 Key Takeaways
- Coastal cities show 2–3x higher rent-per-bedroom ratios vs. Midwest cities
- Bedroom count and city tier are the strongest individual price predictors
- Gradient Boosting significantly outperforms linear regression on non-linear rental patterns

---
*Project completed as part of MS Business Analytics — Hofstra University*
