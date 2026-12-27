# Cleaning Nashville housing data in SQL

Raw housing sales data, made ready for analysis using only SQL. It covers **56,477 sales** in Nashville, from 2013 to 2019.

## What gets cleaned

| Problem in the raw data | Fix |
|:--|:--|
| Sale dates carry a time that isn't needed | Converted to plain dates |
| 29 sales have no property address | Filled in from another sale of the same parcel, with a self join |
| Address and city sit in one column | Split with `SUBSTRING` and `CHARINDEX` |
| The owner's address, city and state sit in one column | Split with `PARSENAME` |
| "Sold as vacant" mixes Y, N, Yes and No | All set to Yes or No with `CASE` (451 rows) |
| 104 repeated rows | Found with `ROW_NUMBER()` in a CTE |
| Columns no longer needed | Dropped |

## Run it

1. In SQL Server, make a database called `PortfolioProject`.
2. Import `Nashville Housing Data for Data Cleaning.xlsx` as a table called `NashvilleHousing`.
3. Open `Data Cleaning Portfolio Project Queries.sql` and run it from top to bottom, one step at a time.

The last step drops columns for good, so keep a copy of the original table.

**Used:** SQL Server, self joins, string functions, `CASE`, CTEs, window functions.

This is a guided practice project. The queries and data come from [Alex The Analyst's portfolio series](https://github.com/AlexTheAnalyst/PortfolioProjects).
