
# Simple Sales Dashboard (Task 8)

This repository contains a sample dataset, suggested visuals, and ready-made insights to complete the **Simple Sales Dashboard** task.

## Files
- `Superstore_Sales.csv` — synthetic dataset with columns: Order Date, Region, Category, Sales, Profit.
- `line_sales_over_months.png` — example line chart (Sales over Months).
- `bar_sales_by_region.png` — example bar chart (Sales by Region).
- `donut_sales_by_category.png` — example donut chart (Sales by Category).
- `Insights.txt` — four ready-to-use insights derived from the dataset.

## Power BI Steps
1. Open Power BI Desktop → **Get Data** → **Text/CSV** → choose `Superstore_Sales.csv` → **Load**.
2. In **Data** view, select **Order Date** → create a new column `Month-Year` with:
   ```DAX
   Month-Year = FORMAT('Table'[Order Date],"MMM yyyy")
   ```
3. Create visuals:
   - **Line chart**: Axis = `Month-Year`, Values = `Sales` (sum). Turn on **X-axis type = Categorical** to avoid gaps.
   - **Bar chart**: Axis = `Region`, Values = `Sales` (sum). Sort descending by Sales.
   - **Donut chart**: Legend = `Category`, Values = `Sales` (sum).
4. Add a **Slicer** for `Region` (or `Category`).
5. Add Data labels where helpful, and use conditional formatting to highlight the top region/category.
6. **File → Export → PDF** (or take a screenshot of the Report page).

## Tableau Steps
1. Open Tableau → **Connect → To a File → Text file** → select `Superstore_Sales.csv`.
2. Create a calculated field `Month-Year`:
   ```
   DATENAME('month',[Order Date]) + " " + STR(YEAR([Order Date]))
   ```
3. Build the views:
   - **Line**: Columns = `Month-Year`, Rows = `SUM(Sales)`, change `Month-Year` to **Discrete**; sort by month number if needed.
   - **Bar**: Columns = `Region`, Rows = `SUM(Sales)`, sort descending.
   - **Donut**: Make a pie with `Category` on **Color**, `SUM(Sales)` on **Angle**; create donut by using a **dual axis** with a white circle.
4. Add a **Filter** for `Region` (or `Category`) and show the filter control.
5. **File → Export as PDF** (or use **Worksheet → Export → Image**).

## Insights (from this dataset)
- West region led total sales at ₹850,510, outpacing other regions.
- Technology contributed the highest category share at 43.7% of total sales.
- Peak monthly sales occurred in Mar 2025.
- Overall profit margin was 18.6%, with Technology generally yielding higher margins than Furniture.

---
**Tip:** Keep the layout clean: a title, 3 visuals, and the slicer on the left. Avoid clutter and stick to 2–3 colors.
