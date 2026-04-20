**Title:** Retail transaction analysis and data optimization

**Dataset Overview:**
This dataset contains transactional records from a UK-based non-store online retail company between 01/12/2010 and 09/12/2011. The company sells unique, all-occasion gifts to customers and wholesalers.
Key characteristics:
**Instances**: 541,909
**Features:** 8
**Nature:** Multivariate, Sequential, Time-Series

**Overview**
This project focuses on the comprehensive cleaning and exploratory analysis of a large-scale online retail dataset. The primary goal was to transform raw, noisy transactional data into a high-quality dataset suitable for business intelligence reporting and advanced analytics.

**Dataset Description**
The original dataset consists of 541,909 entries with 8 key attributes:

**InvoiceNo:** Unique identifier for each transaction.

**StockCode:** Unique product identifier.

**Description:** Product name/details.

**Quantity:** Number of items per transaction.

**InvoiceDate:** Timestamp of the transaction.

**UnitPrice:** Product price per unit.

**CustomerID:** Unique identifier for the customer.

**Country:** Customer's country of residence.

**Key Project Stages**
**1. Data Cleaning & Preprocessing**
**A significant portion of the project involved rigorous data cleaning to ensure accuracy:**

**Handling Missing Values:** Identified 135,080 missing CustomerIDs and 1,454 missing Descriptions. Rows with missing CustomerID were removed to maintain the integrity of customer-specific analysis.

**Duplicate Removal:** Detected and removed 5,225 duplicate records to prevent data inflation.

**Filtering Transactions:**

Identified 8,872 cancelled transactions (marked with 'C' in the InvoiceNo).

Removed all cancellation records to focus exclusively on successful sales.

**2. Exploratory Data Analysis (EDA)**
After cleaning, the final dataset contained 392,732 valid transactions. Key findings from the descriptive statistics include:

**Quantity:** Ranges from 1 to 80,995 units, with an average of approximately 13 units per order.

**Pricing:** Unit prices range from 0 to 8,142.75, with a mean price of 3.13.

**Customer Base:** Covers 1,589 unique customers across 28 different countries.

Technical Stack
**Language:** Python

**Libraries:** Pandas, NumPy, Matplotlib, Seaborn, pairplot, Boxplot

**Environment:** Google Colab / Jupyter Notebook

**How to Run**
1. Upload the `Retail.ipynb` notebook to Google Colab or your local Jupyter environment.
2. Ensure the raw dataset is accessible in the specified directory.
3. Run the cells to generate the `Final_Cleaned_Dataset.xlsx` file.

**Project Impact**
The resulting Final_Cleaned_Dataset.xlsx provides a clean, validated foundation for:

Building automated sales reports.

Performing Customer Lifetime Value (CLV) analysis.

Analyzing regional sales trends across different countries.

