# Sales Analysis Dashboard | Power BI

## Project Overview
The **Sales Analysis Dashboard** is an interactive business intelligence report built using **Microsoft Power BI**. It helps explore sales performance, quantity sold, profitability, product performance, and the distribution of sales across sales channels and payment methods.

The report includes summary KPI cards, charts, and slicers so users can filter the analysis and view the results from different perspectives.

## Dashboard Highlights

- **KPI cards:** Total Sales, Quantity, Profit, and Profit %.
- **Monthly performance:** Compares monthly sales value and profit.
- **Daily sales analysis:** Displays sales value by day.
- **Product performance:** Compares sales value across products.
- **Category contribution:** Uses a treemap to show sales value by product category.
- **Sales channel analysis:** Shows sales value by sale type.
- **Payment analysis:** Shows sales value by payment mode.
- **Interactive filters:** Year, Month Name, Sale Type, and Payment Mode.

## Dataset

The project uses the Excel workbook `Sales-Dashboard- Data.xlsx`, which contains two worksheets:

### 1. Input Data
Transaction-level sales records with the following fields:

- `DATE` — transaction date
- `PRODUCT ID` — identifier for the product
- `QUANTITY` — quantity sold
- `SALE TYPE` — sales channel/type
- `PAYMENT MODE` — payment method
- `DISCOUNT %` — discount applied

### 2. Master Data
Product reference information with the following fields:

- `PRODUCT ID` — product identifier used to connect product details with transactions
- `PRODUCT` — product name
- `CATEGORY` — product category
- `UOM` — unit of measurement
- `BUYING PRIZE` — buying price field as named in the source workbook
- `SELLING PRICE` — selling price

**Dataset snapshot:** 527 transaction rows and 45 product records. The transaction dates range from **2024-01-01** to **2025-12-31**. The master data contains **45** distinct products and the categories: Beverages, Furnishing, Grocery, Household, PersonalCare.

## Tools and Technologies

- **Microsoft Power BI Desktop** — dashboard development and visualization
- **Microsoft Excel** — source data
- **Power Query** — data preparation, if used in the report workflow
- **DAX** — measures and calculated values used in the report

## How to Use

1. Download or clone this project repository.
2. Keep the Excel source workbook available at the location expected by the Power BI file.
3. Open `Sales DashBoard.pbix` in Microsoft Power BI Desktop.
4. If Power BI asks for the source location, update the Excel file path in **Transform data → Data source settings**.
5. Refresh the report to load the latest source data.
6. Use the Year, Month Name, Sale Type, and Payment Mode slicers to filter the dashboard.
7. Select chart elements to cross-filter other visuals where interactions are enabled.

## Project Structure

```text
Sales-Analysis-Dashboard/
├── Sales DashBoard.pbix
├── Sales-Dashboard- Data.xlsx
└── README.md
```

## Notes

- The dashboard is based on the data available in the supplied Excel workbook.
- The README describes the visuals and fields identified in the supplied Power BI report and workbook.
- KPI values and chart results change according to the selected slicers and the underlying dataset.
- The Excel workbook uses the source column name `BUYING PRIZE`; it is retained here as provided.

## Author

**Your Name**

*Power BI | Data Analysis | Data Visualization*
