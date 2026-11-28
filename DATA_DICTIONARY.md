# Data Dictionary

Column definitions for the tables in the Power Pivot data model (after Power Query cleaning).

## Customers (dimension)

| Column | Type | Description |
|---|---|---|
| CustomerID | Integer | Unique customer key |
| First Name | Text | Customer first name (split from the original `CustomerName`) |
| Second Name | Text | Customer second name (split from the original `CustomerName`) |
| Region | Text | Customer region: Alexandria, Aswan, Cairo, Giza or Mansoura |

## Products (dimension)

| Column | Type | Description |
|---|---|---|
| ProductID | Integer | Unique product key |
| ProductName | Text | Product name, proper-cased |
| Category | Text | Books, Clothing, Electronics, Furniture or Toys |
| Price | Currency | Unit price |

## Orders (fact)

| Column | Type | Description |
|---|---|---|
| Source.Name | Text | Name of the monthly source file (used to extract the month) |
| OrderID | Integer | Unique key regenerated across all monthly files |
| CustomerID | Integer | Foreign key to Customers |
| ProductID | Integer | Foreign key to Products |
| OrderDate | Date | Order date rebuilt from the file month, parsed day and year 2024 |
| Quantity | Integer | Units sold on the order line |

## Date (dimension)

| Column | Type | Description |
|---|---|---|
| OrderDate | Date | Unique date (key) |
| Day | Integer | Day of month |
| Month | Integer | Month number (1 = January ... 12 = December) |
| Year | Integer | Year |
| Quarter | Text | Qtr1 to Qtr4 |

## Relationships

| Dimension (one) | Fact (many) | Key |
|---|---|---|
| Date | Orders | OrderDate |
| Products | Orders | ProductID |
| Customers | Orders | CustomerID |
