# Cancel passengers

`POST /v1/orders/{{orderId}}/cancel`

Cancels only the passengers in the accepted quote.

**Related NDC message:** OrderCancel / OrderChange

## Request

```json
{
  "quoteId": "QUOTE-DEMO-1",
  "passengerIds": [
    "PAX3"
  ]
}
```

## Responses

### 200 OK: Partly cancelled

```json
{
  "orderId": "ORDER-DEMO-1",
  "airlineReference": "DEMO01",
  "status": "PARTLY_CANCELLED",
  "cancelledPassengerIds": [
    "PAX3"
  ],
  "refund": {
    "amount": 90,
    "currency": "USD"
  }
}
```

### 410 Gone: Quote expired

```json
{
  "error": {
    "code": "QUOTE_EXPIRED",
    "message": "This refund quote has expired.",
    "agentAction": "Request a new quote.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
