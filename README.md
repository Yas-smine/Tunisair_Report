## ✈️ Tunisair Flight Delay Analysis: Data Exploration

### 📌 Project Objective
This project conducts a comprehensive exploratory data analysis (EDA) on historical flight data from Tunisair. The goal is to uncover patterns, correlations, and anomalies that contribute to flight delays.

### 📊 Dataset Description
The dataset includes 107,833 flight records from 2016–2018, with details such as flight dates, routes, scheduled and actual times, aircraft codes, flight status, and arrival delay times.

### 🛠️ Methodology

**Part 1: Pandas Exploration**
- Loaded data into a Pandas DataFrame and inspected structure with `.head()` and `.info()`
- Verified data completeness using `.isnull().sum()` — no missing values
- Generated summary statistics with `.describe()`, focusing on `Arrival_delay`

**Part 2: ydata-profiling Report**
- Automated HTML report confirmed 0% missing cells and 0% duplicate rows
- Correlation matrix analyzed for relationships with `Arrival_delay`
- Distribution plots revealed skewness and outliers in delay times

### 💡 Key Findings

**Data Quality**
- Clean dataset with no missing or duplicate entries
- Covers flights from 2016 to 2018

**Delay Patterns**
- Mean arrival delay: ~48.73 minutes
- Skewed distribution: 35.4% of flights had zero delay; max delay reached 3451 minutes (57+ hours)

**Status Imbalance**
- `STATUS` column is highly imbalanced:
  - ATA (Actual Time of Arrival): ~87%
  - SCH (Scheduled): ~12%
  - DEL, DEP, RTR: extremely rare

**Feature Relationships**
- No strong linear correlation between temporal features and delay
- Suggests delay prediction will require non-linear models and external factors

### 🚀 Conclusion
The EDA confirms the dataset’s high quality and highlights key challenges such as skewed delay distribution and status imbalance. Future steps will focus on feature engineering and applying tree-based machine learning models to capture complex relationships driving flight delays.
