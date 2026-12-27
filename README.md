# Demand & Availability Analysis

## Project Overview
This project analyses product demand and availability to identify supply shortages and their potential financial impact. The Power BI report presents operational KPIs for demand, availability, shortage, loss and profit.

## Tools
- Microsoft SQL Server (T-SQL script supplied)
- Power BI Desktop
- Power Query and DAX

> **SQL dialect note:** The uploaded SQL script uses SQL Server syntax such as `CREATE DATABASE`, `USE`, `dbo`, `SELECT INTO` and bracketed identifiers. It is therefore saved as a SQL Server/T-SQL script, not labelled as MySQL.

## Data Model
The fields visible in the Power BI report include:
- Order_Date_DD_MM_YYYY
- Product_ID
- Product_Name
- Availability
- Demand
- Unit_Price
- Loss/Profit

## Power BI Report KPIs
### Page 1
- Average Demand per Day
- Average Availability per Day
- Total Supply Shortage

### Page 2
- Total Profit
- Total Loss
- Average Daily Loss

The screenshots folder contains the supplied Page 1 screenshot. Add the Page 2 screenshot when available.

## SQL Work Covered
The supplied SQL script includes:
- Inspecting source tables
- Checking distinct values
- Joining inventory/demand data with product details using `LEFT JOIN`
- Creating a combined table using `SELECT INTO`
- Checking date values for NULL or blank entries
- Reviewing Product IDs and correcting the identified IDs (21 to 7 and 22 to 11) in the production dataset

## Repository Structure
```text
Demand-Availability-Analysis/
├── SQL/
│   └── Demand_Availability_Analysis.sql
├── PowerBI/
│   └── Add the .pbix report here
├── Screenshots/
│   ├── Dashboard_Page1.webp
│   └── Add Dashboard_Page2 screenshot here
└── README.md
```

## How to View
1. Open the `.pbix` file in Power BI Desktop (once added to this repository).
2. Review the screenshots for a quick preview.
3. Open the SQL script to review the data preparation and table-creation queries.

## Notes
- The `.pbix` report has not been included in this starter package; add your saved Power BI file to the `PowerBI` folder.
- Add the second dashboard screenshot to the `Screenshots` folder.
- Before publishing, confirm that the SQL script, PBIX file and screenshots do not expose passwords, credentials, private server names or data you are not permitted to share.
