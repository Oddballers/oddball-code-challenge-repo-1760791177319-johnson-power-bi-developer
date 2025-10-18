# oddball-code-challenge-repo-1760791177319-johnson-power-bi-developer

# Coding Challenge

## Problem Description
Mike, as part of your application for the Power BI Developer position, you are tasked with creating interactive dashboards that effectively visualize sales data. This challenge is designed to test your skills related to DAX, data modeling, and report optimization at an **intermediate level**.

## Requirements
- Create an interactive dashboard in Power BI that visualizes sales data.
- Develop a data model that connects various sales-related tables.
- Write complex DAX formulas to calculate total sales, average sales per product, and sales growth percentage.
- Optimize the performance of the report by ensuring that it loads and refreshes efficiently.

## Technical Specifications  
- You should use Power BI Desktop for this challenge.
- Implement data modeling best practices to create relationships between tables.
- Ensure that the DAX formulas are efficient and easy to understand.
- The final report should be visually appealing and easy to navigate.

## Starter Files

### File 1: SalesData.csv
```csv
OrderID,ProductID,Quantity,SalesAmount,OrderDate
1,101,2,200,2023-01-15
2,102,1,150,2023-01-16
3,101,3,300,2023-01-17
4,103,5,500,2023-01-18
5,104,4,400,2023-01-19
6,102,2,300,2023-01-20
7,105,1,150,2023-01-21
8,101,4,400,2023-01-22
```

### File 2: Products.csv  
```csv
ProductID,ProductName,Category,Price
101,Widget A,Widgets,100
102,Widget B,Widgets,150
103,Gadget A,Gadgets,100
104,Gadget B,Gadgets,100
105,Thingamajig,Things,150
```

### File 3: Orders.csv  
```csv
OrderID,CustomerID,OrderDate
1,1001,2023-01-15
2,1002,2023-01-16
3,1001,2023-01-17
4,1003,2023-01-18
5,1004,2023-01-19
6,1002,2023-01-20
7,1005,2023-01-21
8,1001,2023-01-22
```

## Sample Data (if applicable)
The sample data has been provided in the starter files above.

## Evaluation Criteria
- Correctness of DAX formulas and data model relationships.
- Performance optimization of the Power BI report.
- Visual appeal and usability of the dashboard.
- Clarity and efficiency of the code written.

## Submission Instructions
- Submit your Power BI (.pbix) file with the completed dashboard.
- Include any additional documentation or comments that explain your approach and decisions.
- Ensure that the report is fully functional and can be opened without errors.