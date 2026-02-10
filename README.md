## Cognifyz Technologies Data Science Internship

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Excel](https://img.shields.io/badge/Excel-Analysis-green.svg)](https://www.microsoft.com/excel)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

---

## 📋 Project Overview

This repository contains my completed **Data Science Internship Project** for **Cognifyz Technologies**. The project involves comprehensive analysis of a restaurant dataset containing **9,551 restaurants** across **141 cities** and **15 countries**.

### 🎯 Objective
Analyze restaurant data to extract meaningful insights about ratings, cuisines, pricing, customer preferences, and build predictive models for restaurant ratings.

---

## 📊 Dataset Information

| Attribute | Value |
|-----------|-------|
| **Total Records** | 9,551 restaurants |
| **Features** | 21 columns |
| **Cities** | 141 unique cities |
| **Countries** | 15 countries |
| **Target Variable** | Aggregate Rating (0-4.9) |

### Key Features:
- Restaurant ID, Name, Location (City, Address, Coordinates)
- Cuisines offered
- Average Cost for Two
- Table Booking & Online Delivery availability
- Price Range (1-4)
- Aggregate Rating, Rating Color, Rating Text
- Customer Votes

---

## 🗂️ Project Structure

### Level 1: Exploratory Data Analysis

| Task | Description | Key Findings |
|------|-------------|--------------|
| **Task 1: Data Exploration & Preprocessing** | Dataset overview, missing values, data types, target variable distribution | 9 missing values in Cuisines; Class imbalance identified |
| **Task 2: Descriptive Analysis** | Statistical measures, categorical distributions | North Indian is top cuisine (3,960); New Delhi leads with 57.3% restaurants |
| **Task 3: Geospatial Analysis** | Location-based analysis, correlation study | Weak location-rating correlation; Philippines has highest avg rating (4.47) |

### Level 2: Advanced Analysis

| Task | Description | Key Findings |
|------|-------------|--------------|
| **Task 1: Table Booking & Online Delivery** | Service availability analysis | 12.12% offer table booking (+0.88 rating boost); 25.66% offer delivery |
| **Task 2: Price Range Analysis** | Pricing patterns and rating correlation | Budget restaurants (46.53%) most common; Luxury has highest ratings (3.82) |
| **Task 3: Feature Engineering** | Create new features from existing data | Created 6 new features: Name/Address length, Cuisine count, Binary encodings |

### Level 3: Machine Learning & Visualization

| Task | Description | Key Findings |
|------|-------------|--------------|
| **Task 1: Predictive Modeling** | Build regression models to predict ratings | Random Forest achieved best R² = 0.5602 |
| **Task 2: Customer Preference Analysis** | Cuisine-rating relationships | Steak highest rated (4.09); North Indian most popular (538K votes) |
| **Task 3: Data Visualization** | Charts and visual insights | 4 interactive charts created for insights |

---

## 📈 Key Insights

### 🔍 Data Quality
- ✅ Only 9 missing values (0.09%) in Cuisines column
- ⚠️ Significant class imbalance in target variable

### 📊 Rating Distribution
| Category | Percentage |
|----------|------------|
| Average (2.5-3.4) | 39.13% |
| Not Rated | 22.49% |
| Good (3.5-3.9) | 21.99% |
| Very Good (4.0-4.4) | 11.30% |
| Excellent (4.5-4.9) | 3.15% |
| Poor (1.0-2.4) | 1.95% |

### 🌍 Geographic Insights
- **India** dominates with **90.59%** of restaurants
- Indian cities have lower avg ratings (2.0-2.9)
- International locations have higher ratings (3.6-4.5)
- **Philippines** has the highest average rating (4.47)

### 💰 Price-Rating Correlation
| Price Range | Avg Rating |
|-------------|------------|
| Budget (1) | 2.00 |
| Moderate (2) | 2.94 |
| Premium (3) | 3.68 |
| Luxury (4) | 3.82 |

### 🍴 Top Cuisines
**By Popularity (Votes):**
1. North Indian - 538,546 votes
2. Chinese - 381,252 votes
3. Fast Food - 243,780 votes

**By Rating:**
1. Steak - 4.09
2. Sandwich - 4.05
3. Indian - 3.97

### 🤖 Model Performance
| Model | R² Score | RMSE | MAE |
|-------|----------|------|-----|
| Linear Regression | 0.3052 | 0.4641 | 0.3662 |
| Decision Tree | 0.4133 | 0.4265 | 0.3087 |
| **Random Forest** | **0.5602** | **0.3693** | **0.2744** |

---

## 📁 Files Included

### 📊 Complete Project
- `Data_Science_Internship_Project.xlsx` - All 9 tasks with Project Summary

### 📂 Level-wise Files
- `Level1_Complete.xlsx` - All Level 1 tasks
- `Level2_Complete.xlsx` - All Level 2 tasks
- `Level3_Complete.xlsx` - All Level 3 tasks

### 📄 Individual Task Files
| Level | Files |
|-------|-------|
| Level 1 | `Level1_Task1_Data_Exploration.xlsx`<br>`Level1_Task2_Descriptive_Analysis.xlsx`<br>`Level1_Task3_Geospatial_Analysis.xlsx` |
| Level 2 | `Level2_Task1_Table_Booking_Delivery.xlsx`<br>`Level2_Task2_Price_Range_Analysis.xlsx`<br>`Level2_Task3_Feature_Engineering.xlsx` |
| Level 3 | `Level3_Task1_Predictive_Modeling.xlsx`<br>`Level3_Task2_Customer_Preference.xlsx`<br>`Level3_Task3_Data_Visualization.xlsx` |

### 📋 Additional Files
- `Project_Summary.xlsx` - Executive summary
- `Dataset.csv` - Original dataset
- `Data Science.pdf` - Task requirements

---

## 🛠️ Technologies Used

- **Python** - Data analysis and machine learning
- **Pandas** - Data manipulation
- **NumPy** - Numerical computations
- **Scikit-learn** - Machine learning models
- **Microsoft Excel** - Data visualization and reporting

---

## 🚀 How to Use

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/restaurant-data-analysis.git
   ```

2. **Open Excel files** to view analysis results

3. **For Python analysis**, ensure you have required packages:
   ```bash
   pip install pandas numpy scikit-learn
   ```

---

## 📊 Visualizations

The project includes multiple visualizations:
- 📊 Rating Distribution Pie Chart
- 📈 Average Rating by Cuisine (Bar Chart)
- 📉 Price Range vs Rating (Line Chart)
- 🏙️ Average Rating by City (Bar Chart)

---

## 🏆 Conclusions

1. **Data Quality**: The dataset is well-maintained with minimal missing values
2. **Geographic Pattern**: India dominates but has lower ratings than international locations
3. **Service Impact**: Table booking and online delivery correlate with higher ratings
4. **Price-Quality**: Strong positive correlation between price range and ratings
5. **Cuisine Preferences**: North Indian most popular; Specialty cuisines rated higher
6. **Predictive Power**: Random Forest model explains ~56% of rating variance



		
