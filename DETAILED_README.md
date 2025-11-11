# NYC Taxi Fare Analysis – Detailed Report

## Overview

This project analyzes the New York City Taxi and Limousine Commission (TLC) dataset (2014–2024) using **Databricks Spark** and **Python (scikit-learn)**. The goal is to clean, transform, and analyze the dataset, answer business questions, and predict taxi fares using machine learning models.

---

## Dataset

- Yellow and Green taxi trip records (2014–2024)
- Trip details: pickup/dropoff datetime, locations, distance, fares, payment types, passenger counts
- Location reference table mapping taxi zones to boroughs and neighborhoods

> ⚠️ Only a **sample dataset** is included for demonstration.

---

## Part 2 – Business Questions Analysis

### Business Question 1 – Monthly Trip Volume & Fare Trends

**Results:**

- Monthly taxi trips were analyzed from 2014–2024 using the cleaned dataset.
- Average passengers per trip: mostly 1–2 (solo rides).
- Average fare per trip and per passenger increased steadily over the years.
- Sharp drop in trips observed in 2020 due to COVID-19 lockdowns.  
   ![BQ1 Monthly Trips](images
  /bq1_monthly_trips.png)
  **Key Insights:**
- **Trip Volume Patterns:** Highest volumes on Fridays, Saturdays, and evenings; low volumes during COVID-19 and off-peak periods.
- **Passenger & Fare Trends:** Most trips are solo rides (avg ~1.3–1.7 passengers). Average fares nearly doubled from 2014–2024.
- **Operational Implications:** Peak hours/days suggest opportunities for strategic staffing and dynamic pricing.
- Revenue growth indicates increasing financial potential and market demand.

![BQ1 Monthly Trips](images/bq1_total_trips.png)
![BQ1 Busiest Hours](images/bq1_busiest_hours.png)

---

### Business Question 2 – Trip Duration, Distance & Speed Comparison

**Results:**

- Compared trip characteristics for green vs yellow taxis.

![BQ2 Trip Characteristics](images/bq2_trip_characteristics.png)
**Key Insights:**

- **Trip Duration:** Yellow taxis slightly longer (14.45 min) vs green (13.54 min).
- **Trip Distance:** Yellow taxis slightly longer trips (4.90 km vs 4.77 km), but green taxis have higher median distances (3.09 km vs 2.74 km).
- **Speed:** Average speeds comparable (~20.45 km/h green vs ~18.81 km/h yellow); extreme values indicate data outliers.
- **Passenger Experience:** Green taxis generally provide shorter, faster trips; yellow taxis serve more long-distance rides.
  ![BQ2 Trip Characteristics bar](images
  /bq2_trip_characteristics_bar.png)

---

### Business Question 3 – Trip Patterns by Day & Hour

**Results:**

- Analyzed demand, distances, and fares by day of week and hour.
  ![BQ3 Trip Patterns](images
  /bq3_trip_patterns.png)
  **Key Insights:**

- **Rush Hour Peaks:** Trips spike during 7–9 AM and 4–7 PM.
- **Weekday vs Weekend:** Fridays, Saturdays, and Sundays have the highest trip counts.
- **Revenue Concentration:** A significant share of revenue occurs during peak commuter hours.

![BQ3 Total Trips by hours](images/bq3_total_trips_by_hours.png)
![BQ3 Total Trips by Weekday](images/bq3_trips_by_weekday.png)

---

### Business Question 4 – Top Pickup→Dropoff Borough Pairs

**Results:**

- Analyzed the top 10 borough-to-borough pairs in 2024 by total revenue.
  ![BQ4 Top 10](images/bq4_top10.png)

**Key Insights:**

- Manhattan-to-Manhattan trips dominate revenue (~61%).
- Queens→Manhattan contributes 16.44% of revenue.
- Cross-borough trips (Manhattan↔Queens, Queens↔Brooklyn) generate 4–6% each.
- Top 10 pairs account for >97% of total revenue, showing strong concentration.
  ![BQ5 Revenue Share.png](images/bq5_revenue_share.png)

---

### Business Question 5 – Trip Duration & Tipping Behavior

**Results:**

- Summarized trips based on duration and tipping behavior.
- ~64% of trips include tips; <1% have tips ≥$15.
  ![BQ5 Summarized Trips.png](images/bq5_summarized_trips.png)

**Key Insights:**

- **Trip Efficiency:** Longer trips tend to have higher speed and better distance per dollar; short trips slower but allow more frequent rides.
- **Tipping Behavior:** Large tips are rare; most trips receive small tips.
- **Business Implication:** Slightly longer trips can increase passenger satisfaction and driver efficiency. Strategies to encourage tips on short trips could improve driver revenue.

---

## Part 3 – Machine Learning Models

- Predict taxi fares using **scikit-learn** (not Spark ML)
- Feature engineering:
  - Numeric, ordinal, and categorical variables
  - Time-based features: hour, day of week, month
- Models:
  - **Linear Regression (SGDRegressor)** – incremental batch training
  - **HistGradientBoostingRegressor** – batch training
- Evaluation:
  - Linear Regression RMSE: **7.24** (Oct–Dec 2024)
  - Gradient Boosting RMSE: 24.99
  - Baseline RMSE: 27.998

**Predicted vs Actual Fares:**  
![Predicted vs Actual](images/predicted_vs_actual.png)

---

## Key Takeaways

- Linear Regression outperforms baseline and gradient boosting for fare prediction
- Short trips (<5 min) are the most profitable for taxi drivers
- Cleaned dataset contains ~909 million valid trips, enabling scalable analysis
- Visualizations highlight trends in trip volume, fares, and passenger behavior

---

## Future Improvements

- Incorporate traffic or weather data for more accurate predictions
- Deploy the model for real-time fare prediction
- Explore other ML models for higher accuracy

---
