📊 Sales Performance Dashboard – Power BI

A fully interactive Sales Analytics Dashboard built in Power BI, designed to help businesses monitor performance, analyze trends, and make data-driven decisions.
This dashboard provides a clear, structured view of key sales metrics with drill-downs, slicers, and visual storytelling.

<img width="1268" height="678" alt="image" src="https://github.com/user-attachments/assets/b1c02d8c-6c6f-4a5d-985a-f4c0948267b3" />

📑 DAX Measures Used
Total Sales = SUM('Sales'[Sales])

Total Orders = DISTINCTCOUNT('Sales'[Order ID])

Total Customers = DISTINCTCOUNT('Sales'[Customer ID])

Average Sales = DIVIDE([Total Sales], [Total Orders])

YoY Sales Growth % = 
VAR CurrentYear = CALCULATE([Total Sales], YEAR('Sales'[Order Date]))
VAR LastYear = CALCULATE([Total Sales], YEAR('Sales'[Order Date]) - 1)
RETURN DIVIDE(CurrentYear - LastYear, LastYear)

📂 Dataset

The project uses a Sales dataset containing:

Order details

Customer information

Product category hierarchy

Sales amounts

Geography (Region, State, City)

Note:
For this assignment, only the provided CSV file was used.
No additional external datasets were added.

✔ Dashboards & Visuals Included

Sales Trend Over Time (Line Chart)

Sales by Region (Horizontal Bar Chart)

Sales by Category (Bar Chart)

Detailed Customer-wise Sales Table

Consistent theme + responsive layout

All visuals update dynamically based on slicer selections.

📌 How to Use

Download the .pbix file

Open in Power BI Desktop

Refresh data if needed

Interact using slicers and visuals
