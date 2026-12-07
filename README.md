# Supply Chain & Inventory Analytics

## Project Overview
An Excel-based analytics project focused on analysing recorded demand, inventory levels, supplier information, and data quality to support supply chain and inventory-related decisions.

## Tools & Technologies
- Microsoft Excel
- Power Query
- Power Pivot
- PivotTables and PivotCharts
- GETPIVOTDATA
- Slicers

## Dataset Overview
The project uses six CSV datasets:

- Customers – 300 records
- Orders – 500 records
- Products – 200 records
- Order Items – 1,121 records
- Suppliers – 50 records
- Product-Supplier – 313 records

## Project Workflow
1. Imported and cleaned six CSV datasets using Power Query.
2. Transformed and consolidated supplier information using lead-time and minimum order quantity (MOQ) selection rules.
3. Built a relational data model using Power Pivot.
4. Analysed recorded demand over a 1,452-day order horizon.
5. Calculated average daily demand and developed simulated reorder point, safety stock, target stock, and MOQ-constrained replenishment logic.
6. Created an interactive Excel dashboard using PivotTables, PivotCharts, dynamic KPI cards, and slicers.
7. Prepared a Data Quality Summary to identify missing and inconsistent records.

## Dashboard Features
- Inventory and demand KPI cards
- Top 10 product categories by recorded demand
- Stock status distribution
- Monthly order amount trends
- Supplier analysis
- Interactive category and stock status slicers

## Data Quality Checks
The project examined:
- Missing stock levels
- Missing item quantities
- Negative order-item subtotals
- Duplicate product-supplier mappings

## Important Assumptions & Limitations
- Reorder point and replenishment calculations are simulated analytical scenarios, not actual purchasing recommendations.
- A 7-day safety stock buffer and 30-day replenishment cycle were assumed.
- Recorded demand is based on the available historical order-item data.
- Inventory analysis uses a current stock snapshot; historical inventory movement and actual stockouts cannot be established.
- The dataset is synthetic.

## Repository Structure
- `data/` – Source CSV datasets and Excel workbook
- `Dashboard_Screenshots/` – Dashboard and data quality screenshots

## Project Outcome
Developed an interactive Excel analytics solution combining data preparation, relational modelling, inventory calculations, supplier analysis, and dashboard reporting.



<img width="710" height="712" alt="Supply_Chain_Dashboard" src="https://github.com/user-attachments/assets/8014e7d8-862a-461f-97e7-546a5ea7fec3" />

<img width="1547" height="435" alt="Data_Quality_Summary" src="https://github.com/user-attachments/assets/878b4fd0-f4a1-4e39-9953-daacc7819632" />
