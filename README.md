# Superstore Sales Performance Dashboard (Excel)

An interactive Excel dashboard analysing Superstore sales from 2015 to 2018.

## Dataset
Kaggle Superstore Sales dataset (9,801 orders).

## Data Cleaning
- Removed 1 duplicate row (checked without Row ID, which is unique)
- Deleted an empty extra column
- Fixed mixed Order Date and Ship Date formats and validated Ship Date is 0-7 days after Order Date
- Kept the original data in a Raw Data sheet

## Tools
Excel: pivot tables, PivotCharts, slicers, formulas

## Key Insights
- Total sales: 2,261,255
- Top category: Technology (827,456)
- Top sub-categories: Phones, Chairs, Storage
- Top region: West (710,220); lowest: South (389,151)
- Sales grew 30.6% in 2017 and 20.3% in 2018
- Peak month: November 2018 (117,938)

## Recommendations
- Focus stock and marketing on Technology, especially Phones
- Investigate why South is weakest
- Prepare inventory early for September to December

## Dashboard
![Dashboard](dashboard.png)

Note: slicers and PivotCharts work in Microsoft Excel and may not display in Google Sheets.

## Author
M Shariq, aspiring Data Analyst, Karachi
