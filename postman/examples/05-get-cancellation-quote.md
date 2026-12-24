# Get cancellation quote

`POST /v1/orders/{{orderId}}/cancellation-quote`

Shows penalty and refund before anything is cancelled.

**Related NDC message:** OrderReshop

## Request

```json
{
  "passengerIds": [
    "PAX3"
  ]
}
```

## Responses

### 200 OK: Quote

```json
{
  "quoteId": "QUOTE-DEMO-1",
  "passengerIds": [
    "PAX3"
  ],
  "paid": {
    "amount": 150,
    "currency": "USD"
  },
  "penalty": {
    "amount": 60,
    "currency": "USD"
  },
  "refund": {
    "amount": 90,
    "currency": "USD"
  },
  "expiresAt": "2030-01-01T11:00:00Z"
}
```

### 422 Unprocessable Entity: Partial cancellation not supported

```json
{
  "error": {
    "code": "PARTIAL_CANCEL_NOT_SUPPORTED",
    "message": "This airline only cancels the full order.",
    "agentAction": "Cancel all passengers, or contact the airline.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
