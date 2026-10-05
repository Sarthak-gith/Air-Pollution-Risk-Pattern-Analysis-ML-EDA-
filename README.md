# 🌫️ Air Pollution Risk & Pattern Analysis in Indian Cities (2022–2025)

## 📌 Overview
This project performs a comprehensive analysis of air pollution data across major Indian cities, focusing on PM2.5 concentration patterns, pollution drivers, and risk assessment.

The objective is not just prediction, but to understand when, where, and why air pollution becomes severe, and to support data-driven decision-making.

---

## 🎯 Objectives
- Analyze distribution and trends of PM2.5 levels  
- Identify high-risk cities and time periods  
- Study seasonal and monthly pollution patterns  
- Examine relationships between PM2.5 and other pollutants  
- Identify key pollution drivers using machine learning  

---

## 📂 Dataset
- Source: Kaggle – Air Quality Dataset (Indian Cities, 2022–2025)  
- Contains:
  - Multiple cities across India  
  - Pollutants: PM2.5, PM10, NO₂, SO₂, CO, O₃  
  - Weather data: Temperature, Humidity, Wind Speed  
  - Time features: Month, Hour, Season  

The dataset used in this project is the India Air Quality Dataset. Due to its size, it is not included in this repository.
Download Link: https://www.kaggle.com/datasets/bhautikvekariya21/air-quality-dataset-indian-cities-2022-2025
Instructions: Download the CSV and place it in the /data folder before running the notebooks.
---

## 🧹 Data Cleaning & Preprocessing
- Selected relevant features for analysis  
- Handled missing values using median imputation  
- Removed invalid values (e.g., negative PM2.5)  
- Eliminated extreme outliers to ensure realistic analysis  
- Prepared structured dataset for EDA and modeling  

---

## 📊 Exploratory Data Analysis (EDA)

### Key Insights:
- PM2.5 distribution is right-skewed → few extreme pollution days  
- Northern cities (e.g., Delhi, Gurugram) show highest pollution levels  
- Pollution peaks during winter months and is lowest during monsoon  
- Strong correlation between PM2.5 and PM10, CO, NO₂, SO₂  

---

## 🤖 Machine Learning Model

### Model Used:
Random Forest Regressor

### Why Random Forest?
- Handles non-linear relationships  
- Robust to noisy environmental data  
- Provides feature importance (interpretability)  

---

## 📈 Model Performance
- R² Score: 0.96  
- MSE: 34.84  

This indicates strong predictive performance and meaningful pattern learning.

---

## 🔍 Feature Importance (Key Result)

| Feature | Importance |
|--------|-----------|
| PM10   | 0.83 |
| CO     | 0.08 |
| Others | < 0.02 |

### Key Insight:
- PM10 is the dominant factor influencing PM2.5  
- CO indicates strong vehicular/combustion contribution  

---

## 💡 Key Findings
- Air pollution is highly seasonal, peaking in winter  
- Certain cities consistently experience higher pollution levels  
- PM2.5 is strongly driven by particulate matter and combustion sources  
- Weather conditions play a secondary but important role  

---

## 🚨 Practical Impact
- Helps identify high-risk pollution periods and regions  
- Supports policy-making and pollution control strategies  
- Enables data-driven environmental analysis  
- Provides interpretability beyond simple prediction  

---

## 🛠️ Tech Stack
- Languages: Python  
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, scikit-learn  
- Tools: Jupyter Notebook  

## 🚀 Future Scope
- Add real-time air quality prediction system  
- Build interactive dashboard (Streamlit / Power BI)  
- Integrate geospatial visualization  
- Extend to classification (pollution severity levels)  

---

## 👨‍💻 Author
Sarthak Singh  
Email: sarthaksinghkv@gmail.com 
Kananpreet Singh Mahendra
Email: kananpreetmahendra@gmail.com

