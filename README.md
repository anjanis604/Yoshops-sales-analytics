# 🛒 Yoshops Sales Analytics  

## 📌 Repository Overview  
A **Power BI project** analyzing Yoshops e-commerce sales data.  
This repository includes **data collection, cleaning, preprocessing (ETL using Power Query)**, and preparation for interactive dashboards.  
It demonstrates an end-to-end data analytics workflow: from raw CSV to **business-ready insights**.  

## ⚙️ Data Collection  
- Aggregated **Sales & Orders data** from Yoshops.  
- Integrated multiple sources into a single dataset for consistency.  
- Ensured schema alignment across time periods and categories.  

## 🧹 Data Cleaning & Preprocessing  
Performed a structured **ETL pipeline** using **Power Query in Power BI**:  
- ✅ Removed **duplicates** and irrelevant rows.  
- ✅ Handled **missing values** with imputation techniques.  
- ✅ Standardized **date/time formats** for accurate trend analysis.  
- ✅ Trimmed and formatted **text fields** for consistency.  
- ✅ Structured **categorical data** (Product Category, Payment Method, Region, etc.).  

## 🧾 Power Query Example (ETL Script)
```m
let
    Source = Csv.Document(File.Contents("Data/Yoshops_Sales.csv"), [Delimiter=",", Columns=6, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromoteHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    RemoveDuplicates = Table.Distinct(PromoteHeaders),
    FillDown = Table.FillDown(RemoveDuplicates, {"CustomerID", "ProductName"}),
    TrimText = Table.TransformColumns(FillDown, {{"ProductName", Text.Trim, type text}, {"Category", Text.Proper, type text}}),
    ChangeDateType = Table.TransformColumnTypes(TrimText, {{"OrderDate", type date}}),
    ChangeTypes = Table.TransformColumnTypes(ChangeDateType, {
        {"OrderID", Int64.Type},
        {"Quantity", Int64.Type},
        {"UnitPrice", type number},
        {"TotalAmount", type number}
    })
in
    ChangeTypes
```

## 📈 Next Steps  
- Build **interactive dashboards** in Power BI to analyze:  
  - Sales Trends 📊  
  - Order Fulfillment 📦  
  - Top Products & Categories 🏆  
  - Customer Segmentation 👥  

## 📂 Repository Structure  
```
Yoshops-Sales-Analytics/
│── Data/                # Raw & cleaned datasets  
│── PowerBI/             # PBIX files & Power Query scripts  
│── Docs/                # Documentation & screenshots  
│── README.md            # Project overview (this file)  
```

---

### 🔑 GitHub Topics (Tags)
```
powerbi
data-cleaning
data-analysis
etl
business-intelligence
ecommerce
sales-analytics
yoshops
dashboard
```

---
👨‍💻 Developed for **learning, analytics, and visualization**.  
