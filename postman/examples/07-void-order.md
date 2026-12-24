# Void order

`POST /v1/orders/{{orderId}}/void`

Full reversal inside the airline's allowed window.

**Related NDC message:** Supplier-specific

## Request

```json
{
  "reason": "CUSTOMER_REQUEST"
}
```

## Responses

### 200 OK: Voided

```json
{
  "orderId": "ORDER-DEMO-1",
  "airlineReference": "DEMO01",
  "status": "VOIDED",
  "refund": {
    "amount": 450,
    "currency": "USD"
  }
}
```

### 422 Unprocessable Entity: Void window passed

```json
{
  "error": {
    "code": "VOID_WINDOW_CLOSED",
    "message": "The void window has passed.",
    "agentAction": "Request a cancellation quote instead.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
