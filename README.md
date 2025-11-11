# NYC Taxi Fare Analysis with Databricks Spark

## Overview

This project involves processing and analyzing the New York City Taxi and Limousine Commission (TLC) dataset (2014–2024) using **Databricks Spark** and **Python (scikit-learn)**. The goal is to clean and transform a large dataset, answer business questions, and train machine learning models to predict taxi fares.

The workflow is divided into three parts:

1. **Data Ingestion and Preparation**
2. **Business Questions Analysis**
3. **Machine Learning Models**

---

## Dataset

The dataset includes:

- Yellow and Green taxi trip records (2014–2024)
- Trip details: pickup/dropoff datetime, locations, trip distance, fares, payment types, passenger counts
- Location reference table mapping taxi zones to boroughs and neighborhoods

**Size:** ~991 million total rows (~908M yellow, ~83M green)

> ⚠️ Note: Due to dataset size, only a **sample of the dataset** is included in this repository for demonstration.

---

## Repository Structure

```
├── nyc-taxi-fare-analysis-spark/
├── data/ # Sample CSV files and location reference tables
├── notebooks/
│ ├── part_1.ipynb # Data Ingestion and Preparation
│ ├── part_2.ipynb # Business Questions (SQL queries + screenshots)
│ └── part_3.ipynb # Machine Learning Models (scikit-learn)
├── README.md # Project overview
└── requirements.txt # Python dependencies

```

---

## Project Parts

### **Part 1: Data Ingestion and Preparation**

- Load yellow and green taxi datasets in Databricks Spark
- Clean and preprocess data:
  - Remove invalid trips, outliers, duplicates
  - Handle missing values
  - Combine datasets and join with location reference table
- Save the cleaned dataset for analysis and modeling

**Notebook:** `part_1.ipynb`

---

### **Part 2: Business Questions**

- Analyze the cleaned dataset using SQL in Databricks
- Answer key business questions about trip patterns, revenue, fares, and passenger trends
- Include screenshots of results in the report

**Notebook:** `part_2.ipynb`

---

### **Part 3: Machine Learning**

- Predict taxi fares using **scikit-learn** (not Spark ML)
- Feature engineering:
  - Numeric, ordinal, and categorical variables
  - Time-based features (hour, day of week, month)
- Models implemented:
  - Linear Regression (SGDRegressor, incremental training)
  - HistGradientBoostingRegressor
- Evaluate models using RMSE and compare with baseline
- Identify the most efficient model for fare prediction

**Notebook:** `part_3.ipynb`

---

## Key Insights

- Linear Regression (SGD) achieves **average RMSE = 7.24** (Oct–Dec 2024), outperforming the baseline (RMSE = 27.998)
- Manhattan-to-Manhattan trips generate the highest revenue
- Short trips (<5 minutes) maximize driver income per hour
- Cleaned dataset contains ~909 million valid trips

---

## Dependencies

- Python 3.x
- PySpark
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Databricks Free Edition recommended

Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Clone the repository:

```
git clone git@github.com:ParisaKalaki/nyc-taxi-fare-analysis-spark.git

```

2. Upload datasets to data/ (or use provided sample)

3. Open notebooks in Databricks or Jupyter

4. Follow notebooks in order: Part 1 → Part 2 → Part 3

## Detailed Project Report

For a more in-depth look at the analysis, including screenshots, charts, and detailed explanations of each part (Data Ingestion, Business Questions, and Machine Learning), please see [DETAILED_README.md](DETAILED_README.md).
