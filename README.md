# Oasis Infobyte – Data Analytics Internship (OIBSIP)

## Internship Details

- **Organization:** Oasis Infobyte
- **Program:** AICTE Internship Program
- **Domain:** Data Analytics
- **Intern:** Nandhitha P
- **Start Date:** 5 December 2026
- **Final Deadline:** 15 January 2027
- **GitHub Repository:** OIBSIP

## About the Internship

This repository contains the projects and tasks completed as part of the Oasis Infobyte Data Analytics Internship Program. The internship focuses on developing practical data analytics skills through data exploration, analysis, visualization, customer segmentation, data cleaning, and extracting meaningful insights from datasets.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- Excel

---

# Projects

## Task 1: Exploratory Data Analysis (EDA) on Retail Sales Data

### Objective

Analyze retail sales data to understand sales trends, customer demographics, product category performance, and transaction patterns.

### Dataset

- **Source:** Kaggle – Retail Sales Dataset
- **Records:** 1,000
- **Columns:** 9

### Work Performed

- Data loading and inspection
- Missing value and duplicate checks
- Descriptive statistical analysis
- Monthly and quarterly sales analysis
- Customer demographic analysis
- Product category revenue analysis
- Correlation heatmap
- Transaction amount distribution

### Key Findings

- **Total Revenue:** ₹4,56,000
- **Total Transactions:** 1,000
- **Unique Customers:** 1,000
- **Highest Revenue Category:** Electronics
- **Highest Monthly Sales:** May 2023
- **Highest Quarterly Sales:** Q4 2023
- **Highest Quantity Sold:** Clothing

### Business Recommendations

- Focus on the Electronics category to support revenue growth.
- Test promotional offers and bundles to improve Beauty category sales.
- Use cross-selling and product bundles to increase Clothing category revenue.

### Dataset Limitations

- Individual product names or IDs are unavailable, so individual product rankings could not be calculated.
- Each customer appears only once, limiting repeat-purchase analysis.
- The dataset contains 1,000 records.

**Notebook:** `OIBSIP_Task1_EDA_Retail_Sales.ipynb`

---

## Task 2: Customer Segmentation Analysis

### Objective

Segment e-commerce customers based on their purchasing behaviour using RFM analysis and K-Means clustering to support targeted marketing strategies.

### Dataset

- **Source:** UCI – Online Retail Dataset
- **Original Records:** 541,909
- **Cleaned Records:** 392,692
- **Unique Customers:** 4,338

### Work Performed

- Data loading and inspection
- Removed duplicate records and missing Customer IDs
- Removed cancelled transactions and invalid quantity or price values
- Calculated Recency, Frequency and Monetary (RFM) metrics
- Applied log transformation to reduce skewness
- Standardised features using StandardScaler
- Used the Elbow Method to select the number of clusters
- Applied K-Means clustering with 3 clusters
- Created customer segmentation scatter plots
- Visualised customer distribution using a bar chart
- Analysed customer groups and developed marketing recommendations

### Key Findings

- **Total Customers Segmented:** 4,338
- **Cluster 0 – High-Value Loyal Customers:** 769
- **Cluster 1 – At-Risk / Inactive Customers:** 1,872
- **Cluster 2 – Regular Customers:** 1,697

### Customer Segment Analysis

**High-Value Loyal Customers:** Recent purchases, high purchase frequency, and the highest spending. These customers can be targeted with loyalty rewards and VIP benefits.

**At-Risk / Inactive Customers:** Longer time since the last purchase, low purchase frequency, and lower spending. Re-engagement emails and comeback discounts can help encourage repeat purchases.

**Regular Customers:** Moderate purchase frequency and spending. Promotional offers, product bundles, and repeat-purchase rewards can help increase customer engagement.

### Business Recommendations

- Provide loyalty rewards and exclusive offers to high-value customers.
- Use targeted re-engagement campaigns to encourage inactive customers to return.
- Offer product bundles and promotions to increase repeat purchases among regular customers.

**Note:** Monetary value represents historical customer spending and is used as a proxy for customer value, not as a prediction of future Customer Lifetime Value (CLV).

**Notebook:** `OIBSIP_Task2_Customer_Segmentation.ipynb`

---

## Task 3: Data Cleaning – Titanic Dataset

### Objective

Clean and prepare the Titanic dataset using Python and Pandas to make it suitable for further analysis.

### Dataset

- **Source:** Kaggle – Titanic Dataset
- **Original Records:** 891
- **Columns:** 12

### Work Performed

- Loaded and inspected the dataset.
- Generated a data quality report.
- Identified and handled missing values.
- Checked for duplicate records.
- Standardised categorical values.
- Detected potential outliers using the IQR method.
- Reviewed and corrected data types.
- Compared data quality before and after cleaning.
- Exported the final cleaned dataset to CSV.

### Missing Value Handling

- **Age:** Filled missing values using the median.
- **Cabin:** Filled missing values with "Unknown".
- **Embarked:** Filled missing values using the mode.

### Outlier Analysis

Identified potential outliers in Age and Fare using the IQR method. Retained these values because they could represent genuine passenger ages and ticket prices.

### Data Standardisation

- Standardised Sex values to "Male" and "Female".
- Converted PassengerId to string.
- No date column was available for date format standardisation.

### Data Quality Summary

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 891 | 891 |
| Missing Values | 866 | 0 |
| Duplicate Rows | 0 | 0 |
| Data Type Issues | 1 | 0 |

### Key Results

- Original Records: 891
- Final Cleaned Records: 891
- Missing Values After Cleaning: 0
- Duplicate Rows: 0

### Files

- `Task3_Data_Cleaning.ipynb` – Complete data cleaning process, code, explanations, and results.
- `titanic_cleaned.csv` – Final cleaned Titanic dataset generated after data cleaning.

### Tools Used

Python, Pandas, NumPy, Jupyter Notebook.

---

## Project Status

| Task | Project | Status |
|---|---|---|
| Task 1 | EDA on Retail Sales Data | Completed |
| Task 2 | Customer Segmentation Analysis | Completed |
| Task 3 | Data Cleaning – Titanic Dataset | Completed |

---

This repository is maintained as a record of my learning and practical work during the Oasis Infobyte Data Analytics Internship. Each project demonstrates the application of data analytics techniques to real-world datasets and business problems.
