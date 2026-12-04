# SalesReport
## Skills demostrated
## Report Description
This Power BI project uses fictional sales and budget data. The dataset contains no real company data.
The reports analyze sales by region, time period, product, and sales representative. It also compares actual sales with budget targets by time period and sales representative.
## Data
### Business Glossary

| Revenue | Total sales revenue after discounts. |
| Cost | Total cost of the sales lines. |
| Profit | Revenue minus cost. |
| Profit% | Profit divided by revenue. |
<!--
### Data Glossary

**| Source System | Source Column | DWH Column | Column format | Coulumn format|**
-->
### Data source
Tables are are in  csv and xlsx format, and consist dummy data.


### Tables
#### SalesTable

SalesTable is the sales fact table. Each row represents a sales line and records the product sold, quantity, unit price, and discount.

| Column | Power Query data type | Description |
|---|---|---|
| SaleID | type text | Identifier for the sale. |
| Date | type date | Date of the sale. |
| CustomerID | type text | Identifier for the customer. |
| ProductID | type text | Identifier for the product. |
| Quantity | Int64.Type | Number of units sold. |
| UnitPrice | type number | Price per unit before the discount. |
| Discount | type number | Discount rate as a decimal, such as 0.10 for 10%. |
| SalesRepID | type text | Identifier for the sales representative. |
| RegionID | type text | Identifier for the sales region. |
| QuantityCategory | type text | Small Sale for fewer than 10 units, Medium Sale for 10–19, and Large Sale for 20 or more. |
| Row Revenue | — | Revenue after the discount: quantity × unit price × (1 − discount rate). |
| Row Cost | — | Total cost of the sales line: quantity × product cost per unit. |

#### BudgetTable

BudgetTable is the budget fact table. It stores monthly sales budget amounts by sales representative.

| Column | Power Query data type | Description |
|---|---|---|
| SalesRepID | type text | Identifier for the sales representative. |
| Date | type date | Date identifying the budget month. |
| Budget | type number | Sales budget amount for the representative and month. |

#### CustomerTable

CustomerTable is the customer dimension. It provides customer names, industries, and countries.

| Column | Power Query data type | Description |
|---|---|---|
| CustomerID | type text | Identifier for the customer. |
| CustomerName | type text | Customer name. |
| Industry | type text | Industry in which the customer operates. |
| Country | type text | Customer country. |

#### DateTable

DateTable is the calendar dimension. It provides calendar fields for reporting by day, month, quarter, and year.

| Column | Power Query data type | Description |
|---|---|---|
| Date | type date | Calendar date. |
| Year | Int64.Type | Calendar year. |
| Quarter | type text | Calendar quarter. |
| Month | type text | Month label. |
| Weekday | type text | Weekday label. |
| DayOfWeek | type text | Day-of-week code stored as text. |

#### ProductTable

ProductTable is the product dimension. It describes the products sold and provides their unit costs.

| Column | Power Query data type | Description |
|---|---|---|
| ProductID | type text | Identifier for the product. |
| ProductName | type text | Product name. |
| Category | type text | Product category. |
| CostPrice | type number | Cost per unit. |
| Manufacturer | type text | Product manufacturer. |

#### RegionTable

RegionTable is the sales region dimension. It identifies each sales region and its country.

| Column | Power Query data type | Description |
|---|---|---|
| RegionID | type text | Identifier for the sales region. |
| Country | type text | Country associated with the sales region. |

#### SalesRepTable

SalesRepTable is the sales representative dimension. It stores representative identifiers and names.

| Column | Power Query data type | Description |
|---|---|---|
| SalesRepID | type text | Identifier for the sales representative. |
| Name | type text | Sales representative name as stored in the source. |
| FirstName | type text | First name extracted from Name. |


#### DAX measures

| Measure | Description |
|---|---|
| Revenue | Total sales revenue after discounts. |
| Cost | Total cost of the sales lines. |
| Profit | Revenue minus cost. |
| Profit% | Profit divided by revenue. |
| Budget | Total sales budget. |
| Budget fulfillment | Revenue divided by budget. |

### Data Model
<img width="958" height="650" alt="image" src="https://github.com/user-attachments/assets/88022233-f643-4ef4-8dfb-ff3158db5abc" />

## Results
### Sample visuals
<img width="1230" height="643" alt="image" src="https://github.com/user-attachments/assets/cae05908-018f-4fcb-bef8-2326bf693873" />

<img width="1158" height="650" alt="image" src="https://github.com/user-attachments/assets/ec78087b-05c6-44de-9412-9e96161f3c04" />

#### Conclusion
<img width="682" height="480" alt="image" src="https://github.com/user-attachments/assets/5dcd1c78-2884-4394-85c1-71a539c11b89" />
