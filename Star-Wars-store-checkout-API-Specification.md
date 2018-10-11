## Star Wars store checkout API Specification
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

## Create Order
### Request

Type: POST

URL: http://[domain]/api/orders

Body:

| Property name       | Type           | Description  |
| ------------------- |:-------------- |:-----|
| orderId             | string         | Order id |
| customerName        | string         | Customer name |
| customerAddress     | string         | Customer address |
| Lines               | array          | Order items list |
| Lines.ProductNumber | number         | Product identificator |
| Lines.Quantity      | number         | Product Quantity |

Body Sample:
```
{
  "OrderId": "1333fe66-1ec8-4938-a1a2-24d9710b9109",
  "CustomerName": "Han Solo",
  "CustomerAddress": "Stars",
  "Lines": [
    {
      "ProductNumber": 1,
      "Quantity": 1
    },
    {
      "ProductNumber": 2,
      "Quantity": 1
    },
    {
      "ProductNumber": 3,
      "Quantity": 1
    }
  ]
}
```
### Response

| Status Code | Description  |
| -------------|:-----|
| 200     | Success. Order Creation process started |
| 400     | Bad Request. Body not valid. |

## Get Order Status
### Request

Type: GET

URL: http://[domain]/api/orders/status/{id}

Url Parameters:

| Property name       | Type           | Description  |
| ------------------- |:-------------- |:-----|
| id                  | string              | Order id |

### Response
| Status Code | Description  |
| -------------|:-----|
| 200     | Success. Order Created |
| 404     | Not Found. Order Not exist. |

Body Sample:
```
{
  "CustomerName": null,
  "CustomerAddress": null,
  "OrderId": "298358e2-fb4a-4d32-a835-2671d68a6549",
  "Status": "Created",
  "Lines": [
    {
      "ProductNumber": 1,
      "ProductName": "R2-D2",
      "Status": "InStock",
      "Quantity": 1
    },
    {
      "ProductNumber": 2,
      "ProductName": "Speeder",
      "Status": "InStock",
      "Quantity": 1
    },
    {
      "ProductNumber": 3,
      "ProductName": "BB-8",
      "Status": "InStock",
      "Quantity": 1
    }
  ]
}
```