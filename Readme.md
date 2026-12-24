# Online Retail Sales Dashboard

## Project Overview
This project analyzes online retail transaction data using Power BI. The dashboard provides insights into revenue, orders, customers, average order value, monthly sales trends, and top-performing countries and products.

## Tools Used
- Power BI Desktop
- Power Query
- DAX

## Dataset
Online Retail Transaction Dataset.

The dataset contains transaction details such as Invoice Number, Stock Code, Product Description, Quantity, Unit Price, Invoice Date, Customer ID, and Country.

## Data Cleaning and Preparation
- Removed cancelled transactions identified by invoice numbers starting with "C" from the sales analysis.
- Handled blank Customer IDs.
- Removed invalid records with non-positive quantities and unit prices during data preparation.
- Created a Revenue column using Quantity × Unit Price.

## Key Performance Indicators (KPIs)
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value (AOV)

## Dashboard Visualizations
- Monthly Revenue Trend
- Top 10 Countries by Revenue
- Top 10 Products by Revenue
- Country slicer
- Year slicer

## DAX Measures

**Total Revenue (excluding cancellations):**
```dax
Revenue Without Cancellation =
CALCULATE(
    SUM('Online Retail'[Revenue]),
    FILTER(
        'Online Retail',
        LEFT('Online Retail'[InvoiceNo], 1) <> "C"
    )
)
```

**Total Orders:**
```dax
Total Orders =
CALCULATE(
    DISTINCTCOUNT('Online Retail'[InvoiceNo]),
    FILTER(
        'Online Retail',
        LEFT('Online Retail'[InvoiceNo], 1) <> "C"
    )
)
```

**Total Customers:**
```dax
Total Customers =
CALCULATE(
    DISTINCTCOUNT('Online Retail'[CustomerID]),
    NOT(ISBLANK('Online Retail'[CustomerID])),
    LEFT('Online Retail'[InvoiceNo], 1) <> "C"
)
```

**Average Order Value:**
```dax
AOV =
DIVIDE(
    [Revenue Without Cancellation],
    [Total Orders]
)
```

## Key Insights
- Analyzed monthly revenue trends.
- Identified the top 10 countries based on revenue.
- Identified the top 10 products based on revenue.
- Compared sales performance across 2010 and 2011.

## Project Files
- `Online_Retail_Sales_Dashboard.pbix` – Power BI dashboard file.
- `screenshots/` – Dashboard screenshots.

## Author
Jahnavi Mavilla

## Dashboard Preview

![Online Retail Sales Dashboard](dashboard_image.jpeg)
