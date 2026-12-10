# 🚗 Car Features and MSRP - Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** on the Car Features and MSRP dataset using Python.

The main objective is to explore different car features, understand their relationships, analyze car pricing, and identify patterns in vehicle specifications and fuel efficiency.

The project includes data cleaning, missing value handling, duplicate removal, outlier analysis, statistical analysis, and data visualization.

## 🎯 Project Objectives

- Understand the structure and characteristics of the car dataset.
- Perform data cleaning and preprocessing.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Identify potential outliers using the IQR method.
- Analyze numerical and categorical features.
- Explore relationships between car features and prices.
- Visualize data patterns and trends.
- Perform correlation analysis.
- Apply One-Hot Encoding to categorical variables.

## 📂 Dataset Information

**Dataset Name:** Car Features and MSRP Dataset

**Original Dataset Size:**
- Rows: 11,914
- Columns: 16

### Dataset Features

| Column Name | Description |
|---|---|
| Make | Car manufacturer |
| Model | Car model |
| Year | Manufacturing year |
| Engine Fuel Type | Type of engine fuel |
| Engine HP | Engine horsepower |
| Engine Cylinders | Number of engine cylinders |
| Transmission Type | Type of transmission |
| Driven_Wheels | Drive wheel configuration |
| Number of Doors | Number of car doors |
| Market Category | Market category of the car |
| Vehicle Size | Size category of the vehicle |
| Vehicle Style | Body style of the vehicle |
| highway MPG | Highway fuel efficiency |
| city mpg | City fuel efficiency |
| Popularity | Popularity score |
| MSRP | Manufacturer's Suggested Retail Price |

## 🛠️ Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## ⚙️ Project Workflow

### 1. Data Loading and Understanding
- Imported required Python libraries.
- Loaded the Car Features and MSRP dataset.
- Displayed the first and last five records.
- Checked dataset shape and information.
- Generated statistical summaries.
- Identified unique values in columns.

### 2. Data Cleaning and Preprocessing
- Identified missing values.
- Checked duplicate records.
- Removed duplicate rows.
- Filled missing values using Mode and Median.
- Replaced missing Market Category values with "Unknown".
- Verified missing values after cleaning.

### 3. Outlier Analysis
- Separated numerical and categorical columns.
- Calculated Q1, Q3, and IQR.
- Calculated lower and upper bounds.
- Identified potential outliers.
- Visualized outliers using boxplots.

### 4. Data Visualization

Created different charts to understand car features and their relationships:

- Histograms for numerical columns.
- Bar charts for categorical columns.
- Boxplots for numerical features.
- Scatter plots for numerical relationships.
- Correlation Heatmap.

### 5. Feature Analysis

Analyzed relationships between:

- Engine HP and MSRP.
- Vehicle Size and City MPG.
- Vehicle Size and Highway MPG.
- Vehicle Size and MSRP.
- Luxury and Non-Luxury car prices.
- Popularity and MSRP.
- Engine HP and fuel efficiency.
- Transmission Type and MSRP.
- Vehicle Style and MSRP.
- Car Manufacturers and MSRP.

### 6. Statistical Analysis

Performed groupby operations to calculate:

- Average MSRP by Vehicle Size.
- Average City MPG and Highway MPG by Vehicle Size.
- Average MSRP by Transmission Type.
- Average MSRP by Car Manufacturer.
- Average Engine HP and MSRP by Vehicle Size.

### 7. Correlation Analysis

- Calculated correlations between numerical columns.
- Created a correlation heatmap.
- Analyzed features correlated with MSRP.
- Analyzed relationships with City MPG and Highway MPG.

### 8. Categorical Encoding

- Created an Is_Luxury feature using Market Category.
- Applied One-Hot Encoding using Pandas get_dummies().
- Converted categorical features into numerical columns.
- Checked the structure and shape of the encoded dataset.

## 📊 Data Cleaning Results

| Description | Rows | Columns |
|---|---:|---:|
| Original Dataset | 11,914 | 16 |
| After Duplicate Removal | 11,199 | 16 |
| After One-Hot Encoding | 11,199 | 1,082 |

**Duplicate Records Removed:** 715

**Missing Values:** Handled using Median, Mode, and Unknown.

**Outliers:** Identified and analyzed using the IQR method. They were not automatically removed.

## 🔍 Key Findings

- Engine HP has a positive correlation of approximately 0.66 with MSRP.
- Engine Cylinders has a positive correlation of approximately 0.54 with MSRP.
- City MPG and Highway MPG have a strong positive correlation of approximately 0.89.
- Large vehicles have a higher average MSRP than Midsize and Compact vehicles.
- Engine horsepower and car prices were explored using scatter plots.
- Luxury and Non-Luxury vehicle prices were compared.
- Different transmission types and vehicle styles were analyzed based on their prices.

## 📌 Conclusion

This project provided practical experience in Exploratory Data Analysis using Python.

Through this project, I explored the Car Features and MSRP dataset, handled missing values, removed duplicate records, identified potential outliers, performed statistical analysis, and created different visualizations.

I also analyzed relationships between car specifications, fuel efficiency, popularity, and vehicle prices.

Overall, this project helped me develop practical skills in data cleaning, data exploration, statistical analysis, and data visualization.

---

**Project Category:** Data Analytics  
**Project Type:** Exploratory Data Analysis (EDA)  
**Dataset:** Car Features and MSRP  
**Programming Language:** Python  
**Platform:** Google Colab
