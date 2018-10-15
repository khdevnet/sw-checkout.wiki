## HTTP Rest API Specification
<table>
<tr>
  <td>Document status</td><td>DRAFT</td>
</tr>
<tr>
  <td>Document owner</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
<tr>
  <td>Designer</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
</table>

## Checkout Database
* Type: MS SQL Server Database
* Collation: SQL_Latin1_General_CP1_CI_AS

![Scheme](https://github.com/khdevnet/sw-checkout/blob/master/docs/images/DatabaseScheme.png)

## Tables
Table: Orders

| Field name          | Type             | Description  |
| ------------------- |:---------------- |:-----|
| Id                  | uniqueidentifier | Order id |
| Status              | nvarchar(max)    | Order Status |
| customerId          | int              | Customer identifier |

Table: OrderLines

| Field name          | Type             | Description  |
| ------------------- |:---------------- |:-----|
| Id                  | int              | Order line id |
| OrderId             | uniqueidentifier | Order id |
| LineStatus          | int              | Order line status |
| WarehouseId         | int              | Warehouse identifier |
| ProductId           | int              | Product identifier |
| Quantity            | int              | Product quantity |

TODO:
* Warehouse
* WarehouseItems
* Customers
* Products (will be removed)
