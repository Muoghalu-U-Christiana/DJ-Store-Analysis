# DJ-Store-Sales-Analysis  (Jan to Nov 2026)

**TECH4Youth Data Analysis Cohort 1 | Group Capstone Project (Group 1)**

A data analysis project for **Double J Stores**, a small retail business. We cleaned the shop's sales records in Excel and built a two-page Power BI dashboard that answers the owner's key questions about sales, products and payments.

---

## Business Questions

The owner of Double J Stores wanted to know:

1. What is the overall sales performance over the reporting period?
2. How do sales vary across months, and are there noticeable trends or fluctuations?
3. Which products and product categories generate the highest and lowest revenue?
4. How are sales split between cash and POS, and what does this say about customers' payment preferences?

## Dataset

| Item | Detail |
|---|---|
| Source | Sales records provided by Double J Stores |
| Period | 10 January 2026 to 26 November 2026 |
| Size | 443 sales lines, 349 unique transactions, 11 columns |
| Products | 30 products in 5 categories |

**Columns:** Transaction_ID, Line_No, Date, Product_Name, Category, Quantity, Unit_Price_NGN, Total_Amount_NGN, Payment_Method, Cash_Amount_NGN, POS_Amount_NGN

> **Data privacy:** The data belongs to the business and was shared for this project only. No customer names or personal details are included. Do not upload the raw dataset to a public repository unless the business owner has given permission.

## Tools Used

- **Microsoft Excel**: data cleaning and validation
- **Power BI**: data modelling, DAX measures and dashboards
- **Claude (AI assistant)**: support with formulas, DAX and presentation drafting

## Data Cleaning Summary

| Issue | Action |
|---|---|
| Repeated Transaction_IDs | Kept, because one transaction can have several product lines |
| Extra spaces in product names | Removed with `TRIM` and `CLEAN` |
| Inconsistent payment labels (`cash`, `pos`) | Standardised to Cash, POS and Cash + POS |
| 5 missing categories | Filled using each product's category from other rows |
| Dates stored as text (day-first) | Converted to real dates, formatted dd/mm/yyyy |
| Calculation checks | Quantity × Unit Price = Total, and Cash + POS = Total, on all rows |

Full details are in the [Data Cleaning Log](docs/DOUBLE_J_STORES_Cleaning_LOG.docx).

## Data Model and DAX Measures

A calendar table (`DateTable`) is linked to the `Sales` table on `Date`.

Key measures:

```
Total Revenue = SUM(Sales[Total_Amount_NGN])
Transactions = DISTINCTCOUNT(Sales[Transaction_ID])
Units Sold = SUM(Sales[Quantity])
Avg Transaction Value = DIVIDE([Total Revenue], [Transactions])
Cash Revenue = SUM(Sales[Cash_Amount_NGN])
POS Revenue = SUM(Sales[POS_Amount_NGN])

Top Product =
CONCATENATEX(
    TOPN(1, ALLSELECTED(Sales[Product_Name]), [Total Revenue], DESC),
    Sales[Product_Name], ", "
)
```

The full list of measures is in the cleaning log document.

## Dashboard

**Page 1: Sales Performance & Payments**
KPI cards, monthly revenue trend, revenue by day of week, and cash vs POS split.

**Page 2: Products & Categories**
Top product and category cards, revenue and units by product, and revenue, units and transactions by category.

Slicers for Month, Category and Payment Method are available on both pages.

## Key Findings

- **Total sales:** ₦2,911,800 across 349 transactions and 557 items sold. The average transaction is about ₦8,343.
- **Months:** March was the strongest (₦496,500) and April the weakest (₦129,200). Items sold stayed steady at about 37 to 62 a month, so the swings come from *which* items were sold, not how many.
- **Products:** Cooking Appliances & Utensils bring in about 59% of revenue. Gas Cooker alone is about 31%, and the top 5 products make up about 60%.
- **Low earners:** Provisions & Beverages sell often but contribute only about 4% of revenue.
- **Payments:** About 61% of money was paid in cash and 39% by POS.

## Recommendations

1. Keep the top earners (Gas Cooker, Kettle, Blender) always in stock.
2. Plan stock and offers ahead of slow months such as April and August.
3. Sell small, low-value items together with bigger items.
4. Keep both cash and POS payment options reliable.

**Impact measures:** monthly sales, how steady they are, the share of the top 5 products, and the average transaction value.

## Limitations

- The data covers sales only. There are no cost or profit figures, so we cannot say which products are most profitable.
- January and November are partial months (10 Jan start, 26 Nov end).
- The date inside `Transaction_ID` does not always match the `Date` column. We used the `Date` column and have raised this with the business.

## Repository Structure

```
├── README.md
├── data/
│   └── Double_J_Stores_Sales_Clean.xlsx   (only if the business agrees)
├── dashboard/
│   └── Group_1.pbix
├── docs/
│   ├── DOUBLE_J_STORES_Cleaning_LOG.docx
│   └── Double_J_Stores_Presentation.pdf
└── images/
    ├── dashboard_page1.png
    └── dashboard_page2.png
```

## How to Use

1. Download `Group_1.pbix` and open it in Power BI Desktop.
2. If asked, point the `Sales` query to the cleaned Excel file (`Clean_Data` sheet).
3. Use the slicers to explore sales by month, category and payment method.

## Team

**Group 1, TECH4Youth Data Analysis Cohort 1**
