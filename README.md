# Interactive Excel Sales Dashboard
<img width="100" height="100" alt="CITYPNG COM HD Microsoft Excel Logo Transparent PNG - 2000x2000" src="https://github.com/user-attachments/assets/e0300cc7-b961-4c27-9156-aad568b0fcf3" />

An interactive Excel sales reporting and analytics workbook built around a structured sales dataset, supporting PivotTables, timeline/categorical slicers, KPI summary cards, and dynamic PivotCharts across `Dashboard_Plan`, `Sales_Data`, `Supporting_Pivots`, and `Sales_Dashboard`.

## Project Objective

The objective of this project is to transform raw transactional sales data into a clean, reliable, and interactive Excel dashboard that answers core business questions around revenue performance, order volume, unit sales, product mix, regional trends, and sales channels. Rather than relying on hardcoded formulas or static charts, the workbook connects dynamic slicers and timelines to underlying PivotTables so stakeholders can slice performance across multiple dimensions on demand.

## Dataset Used

The workbook uses a structured sales table (`Sales_Data`) containing the following columns:

* **Order ID:** Unique order reference
* **Date:** Order date
* **Region:** Sales region (e.g., Central, East, North, South, West)
* **Sales Channel:** Channel of sale (e.g., Online, Retail Store, Corporate Sales, Marketplace)
* **Customer Type:** Customer classification (e.g., New, Returning)
* **Product Category:** High-level product grouping (e.g., Computers, Accessories, Monitors, Networking, Office Supplies, Storage)
* **Product:** Specific product name
* **Quantity:** Number of units sold
* **Unit Price:** Price per unit
* **Discount:** Discount applied
* **Revenue:** Final sales amount

## KPIs

The dashboard highlights four primary KPI cards alongside supporting PivotTable and PivotChart breakdowns:

* **Total Revenue:** Sum of `Revenue` across the selected filter context
* **Total Orders:** Count of `Order ID` across the selected filter context
* **Quantity Sold:** Sum of `Quantity` across the selected filter context
* **Average Order Value (AOV):** Average order revenue derived from `Revenue` and `Order ID`
* **Visual & Dimensional Breakdowns:**
  * Revenue by Month (`Date` and `Revenue`)
  * Revenue by Region (`Region` and `Revenue`)
  * Revenue by Category (`Product Category` and `Revenue`)
  * Revenue by Sales Channel (`Sales Channel` and `Revenue`)
  * Top 5 Products by Revenue (`Product` and `Revenue`)

## Process

1. **Column & Requirement Mapping (`Dashboard_Plan`):** Reviewed all source columns, defined business questions, and mapped each dashboard requirement to its corresponding visual and source field.
2. **Data Quality & Hygiene Checks:** Verified there were no blank column headers or empty rows inside the data range, confirmed `Date` values were recognized as true dates, ensured `Revenue` and `Quantity` were numeric, checked category/region spelling consistency, and confirmed `Order ID` availability for order counts.
3. **Pivot Modeling (`Supporting_Pivots`):** Built underlying PivotTables to aggregate KPIs, monthly trends, regional totals, category/channel splits, and top products cleanly.
4. **Dashboard & Slicer Assembly (`Sales_Dashboard`):** Designed KPI cards, timeline slicers (`Years`, `Quarters`, `Months`, `Days`), categorical slicers (`Region`, `Product Category`, `Sales Channel`, `Customer Type`), and aligned charts driven by the PivotTables.

## Assets

Visual previews stored in the `assets/` directory demonstrate both the baseline view and filtered states:

* `assets/dashboard-unfiltered` — Full baseline dashboard view with slicers and timelines cleared
<img width="1692" height="922" alt="dashboard-unfiltered" src="https://github.com/user-attachments/assets/a6b91011-a2d6-40bc-a943-06b3e69ae538" />

* `assets/dashboard-filtered-north-computers` — Filtered view narrowing selections to `Online` orders in region `North` and category `Computer`
<img width="1692" height="922" alt="dashboard-filtered-north-computers" src="https://github.com/user-attachments/assets/aa9ad311-4919-4e76-b069-826fc02fe610" />

* `assets/dashboard-filtered-online` — Filtered view for online
<img width="1692" height="922" alt="dashboard-filtered-online" src="https://github.com/user-attachments/assets/9fe04779-7068-4e06-8583-173d9aa26691" />

## Project Insight

* **Dynamic slice behavior:** Filtering by `Product Category` (`Computers`), `Sales Channel` (`Online`), and `Customer Type` (`New`) while leaving `Region` unfiltered isolates **$103.78 K** across **26** orders (**34** units, **$3.99 K** average order value), showing how individual segments behave relative to overall regional distribution (`Central` at `25K`, `East` at `22K`, `North` at `15K`, `South` at `17K`, and `West` at `25K`).
* **Month-over-month seasonality in the filtered slice:** Within that filtered view, monthly revenue rises through the summer to a peak in **September** (`25K`), drops sharply in **October** (`2K`), and rebounds into **December** (`16K`).
* **Product concentration within the slice:** Top-performing items under that selection—such as **Gaming Laptop** (`51K`), **All-in-One PC** (`23K`), **Laptop Pro 14** (`16K`), **Laptop Air 13** (`12K`), and **Desktop Mini** (`3K`)—demonstrate how a small set of products drives most of the segment's revenue.


## Final Conclusion

This project demonstrates how a structured Excel workbook—backed by deliberate data quality checks, organized pivot sheets, and interactive slicers—can turn raw sales rows into an intuitive exploratory tool. It establishes a clear foundation in data validation, KPI design, and business reporting that pairs directly with more automated Python data engineering workflows.
