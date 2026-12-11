# Sales Performance Analysis

> A Power BI demo project analysing sales, profitability and budget performance across the Baltic markets.
> All data in this repository is **artificial** and created for portfolio purposes. The source data is CSV and Excel files.

<table>
  <tr>
    <td align="center" width="100">
      <img src="https://raw.githubusercontent.com/KirsikaRandjoe/KirsikaRandjoe/main/icons/power-bi.svg" width="40" height="40" alt="Power BI"><br>
      <sub><b>Power BI</b></sub>
    </td>
    <td align="center" width="100">
      <img src="https://raw.githubusercontent.com/KirsikaRandjoe/KirsikaRandjoe/main/icons/power-query.svg" width="40" height="40" alt="Power Query"><br>
      <sub><b>Power Query</b></sub>
    </td>
    <td align="center" width="100">
      <img src="https://raw.githubusercontent.com/KirsikaRandjoe/KirsikaRandjoe/main/icons/dax.svg" width="40" height="40" alt="DAX"><br>
      <sub><b>DAX</b></sub>
    </td>
    <td align="center" width="100">
      <img src="https://raw.githubusercontent.com/KirsikaRandjoe/KirsikaRandjoe/main/icons/sql-server.svg" width="40" height="40" alt="SQL"><br>
      <sub><b>SQL</b></sub>
    </td>
    <td align="center" width="100">
      <img src="https://raw.githubusercontent.com/KirsikaRandjoe/KirsikaRandjoe/main/icons/excel.svg" width="40" height="40" alt="Excel"><br>
      <sub><b>Excel</b></sub>
    </td>
  </tr>
</table>

## Business Questions

- How are sales developing over time, by month, quarter and year?
- Which products, customers and regions drive revenue and margin?
- How does each sales representative perform against the monthly budget?
- Where do discounts reduce profitability the most?

## Dataset

| | |
|---|---|
| **Period** | Sales transactions January 2024 – November 2026, budget 2020 – 2026 |
| **Volume** | ~25,000 sales transactions |
| **Markets** | Estonia, Latvia, Lithuania |
| **Model** | Star schema: 1 fact table, 5 dimension tables, 1 budget table |

| File | Type | Description |
|---|---|---|
| `20261124_SalesTable.csv` | Fact | Sales transactions: date, customer, product, quantity, unit price, discount, sales rep, region |
| `BudgetTable.xlsx` | Budget | Monthly sales budget per sales representative (wide format, one column per month) |
| `CustomerTable.csv` | Dimension | Customer name, industry and country |
| `ProductTable.csv` | Dimension | Product name, category, cost price and manufacturer |
| `RegionTable.csv` | Dimension | Sales region (country) |
| `SalesRepTable.csv` | Dimension | Sales representative |
| `DateTable.csv` | Dimension | Calendar: year, quarter, month, weekday |

## Data Model

```mermaid
erDiagram
    SalesTable }o--|| DateTable : Date
    SalesTable }o--|| CustomerTable : CustomerID
    SalesTable }o--|| ProductTable : ProductID
    SalesTable }o--|| RegionTable : RegionID
    SalesTable }o--|| SalesRepTable : SalesRepID
    BudgetTable }o--|| SalesRepTable : SalesRepID
    BudgetTable }o--|| DateTable : Month
```

## Data Preparation (Power Query)

- Removed empty rows from the sales table
- Standardised inconsistent ID casing (e.g. `p001` → `P001`) so all products match the dimension table
- Unpivoted the budget table from one column per month into `SalesRepID | Month | Budget`
- Set data types and checked keys between fact and dimension tables
- Filtered the calendar table to the reporting period

## Key Measures (DAX)

| Measure | Logic |
|---|---|
| Gross Sales | Quantity × Unit Price |
| Net Sales | Quantity × Unit Price × (1 − Discount) |
| Discount Amount | Gross Sales − Net Sales |
| Cost of Goods Sold | Quantity × Cost Price |
| Gross Margin | Net Sales − Cost of Goods Sold |
| Gross Margin % | Gross Margin ÷ Net Sales |
| Budget | Sum of monthly budget |
| Budget Variance | Net Sales − Budget |
| Budget Achievement % | Net Sales ÷ Budget |

## Analytical Focus

- Sales performance analysis
- Budget vs. actual comparison
- Profitability analysis
- Regional and product performance
- Data modelling and transformation
- Business performance indicators

## Report Preview

<!-- Add screenshots of the Power BI report to an /images folder and uncomment: -->
<!-- ![Overview](images/overview.png) -->

## How to Use

1. Download or clone the repository.
2. Open Power BI Desktop and load the files from the `DataSource` folder.
3. Apply the Power Query steps above and create the relationships shown in the data model.

## Author

**Kirsika Randjõe** · Finance | Data Analytics | Business Intelligence | Automation  
[GitHub profile](https://github.com/KirsikaRandjoe)
