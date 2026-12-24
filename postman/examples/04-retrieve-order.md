# Retrieve order

`GET /v1/orders/{{orderId}}`

The source of truth after a timeout.

**Related NDC message:** OrderRetrieve

## Request

No request body.

## Responses

### 200 OK: Confirmed

```json
{
  "orderId": "ORDER-DEMO-1",
  "airlineReference": "DEMO01",
  "status": "CONFIRMED",
  "total": {
    "amount": 450,
    "currency": "USD"
  },
  "passengers": [
    {
      "id": "PAX1",
      "type": "ADT"
    },
    {
      "id": "PAX2",
      "type": "ADT"
    },
    {
      "id": "PAX3",
      "type": "CHD"
    }
  ]
}
```

### 200 OK: Still pending

```json
{
  "orderId": "ORDER-DEMO-1",
  "airlineReference": null,
  "status": "PENDING",
  "nextAction": "Check again later."
}
```

### 404 Not Found: Not found

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "No order has this ID.",
    "agentAction": "Check the ID.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
