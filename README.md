# Sales-Data
Sales Data cleaning and Sales analysis on a 1000 row order dataset with missing values,duplicate IDs,and formatting issues.
## Q1: Data Cleaning and Loading
#### a.Import the dataset into Power BI using Power Query Editor:-
Home,Transformdata.
#### b.Perform the necessary data cleaning steps to prepare it for analysis, including:
* Handling missing values in columns
  - Customername Column - Power Query editor,Replace value,value to find,Replace with-"Unknown".
  - Product Column- Power Query editor ,Replace value,value to find,Replace with-"Unknown".
  - Region Column- Power Query editor ,Replace value,value to find,Replace with-"Unknown".
  - Unit price Column-Power Query editor ,Replace value,value to find,Replace with-"0".
  - Sales Column- Power Query editor ,Replace value,value to find,Replace with-"0".
  - Cost Column- Power Query editor ,Replace value,value to find,Replace with-"0".
  - Profit Column- Power Query editor ,Replace value,value to find,Replace with-"0".
* Removing duplicate rows.
* Standardizing the OrderDate column to a consistent date format- Home Tab, Date
#### c.Load the cleaned dataset into the Power BI model.
Power Query Editor, Close and Apply
## Q2: Visualizations and Insights 
- Created a Pie Chart showing order distribution across different regions.
  * Legend-Region,Values-Count of orderID,Title-Orders by Region.
- Created a Column Chart to display the top 5 trending products based on the number of times each product was ordered.
  * X-axis-Product,Y-axis-Count of OrderID,Title-Top 5 Products.
- Created a Line Chart to show the profit trend over time.
  * X-axis-Oderdate,Y-axis-Sum of Profit,Title- Profit Over Time.
    ![Dashboardoverview](images/Dashboardoverview.png)
# Q3: DAX Calculations
- Created a Calculated Table named EastRegionOrders that filters and displays only the orders from the East region.
`EastRegionOrders=FILTER(SalesData_1000Rows_WithIssues_copy,SalesData_1000Rows_WithIssues_copy[Region]="East")`
- Created a Calculated Column to compute the difference between the Profit and Cost columns. Name it Profit Cost Difference.
`Profit Cost Different = SalesData_1000Rows_WithIssues_copy[Profit]-SalesData_1000Rows_WithIssues_copy[Cost]`
- Created a Calculated Measure to find the total profit earned. Name it TotalProfit.
`Total Profit = SUM(SalesData_1000Rows_WithIssues_copy[Profit])`


