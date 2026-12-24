# Create order

`POST /v1/orders`

Needs an Idempotency-Key header. Repeating the call with the same key returns the same order instead of creating a second one.

**Related NDC message:** OrderCreate

## Request

```json
{
  "offerId": "OFFER-DEMO-1",
  "acceptedTotal": {
    "amount": 450,
    "currency": "USD"
  },
  "passengers": [
    {
      "id": "PAX1",
      "type": "ADT",
      "givenName": "TEST",
      "surname": "PASSENGERONE"
    },
    {
      "id": "PAX2",
      "type": "ADT",
      "givenName": "TEST",
      "surname": "PASSENGERTWO"
    },
    {
      "id": "PAX3",
      "type": "CHD",
      "givenName": "TEST",
      "surname": "PASSENGERTHREE"
    }
  ],
  "contact": {
    "email": "agent@example.com"
  }
}
```

## Responses

### 201 Created: Confirmed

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

### 202 Accepted: Pending: airline did not respond

```json
{
  "orderId": "ORDER-DEMO-1",
  "airlineReference": null,
  "status": "PENDING",
  "nextAction": "Check the order status. Do not book again."
}
```

### 409 Conflict: Price changed

```json
{
  "error": {
    "code": "PRICE_CHANGED",
    "message": "The total is different from the one accepted.",
    "agentAction": "Confirm the price again.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
