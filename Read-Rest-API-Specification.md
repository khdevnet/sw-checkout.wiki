## Read HTTP Rest API Specification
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