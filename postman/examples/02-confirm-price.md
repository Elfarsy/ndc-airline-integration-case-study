# Confirm price

`POST /v1/offers/{{offerId}}/price`

Confirms the price before booking. A changed total must be accepted by the agent.

**Related NDC message:** OfferPrice

## Request

```json
{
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
  ],
  "previousTotal": {
    "amount": 450,
    "currency": "USD"
  }
}
```

## Responses

### 200 OK: Price unchanged

```json
{
  "priceChanged": false,
  "offer": {
    "offerId": "OFFER-DEMO-1",
    "supplier": "DEMO_AIR",
    "total": {
      "amount": 450,
      "currency": "USD"
    },
    "expiresAt": "2030-01-01T10:20:00Z",
    "segments": [
      {
        "id": "SEG1",
        "marketingCarrier": "XX",
        "flightNumber": "101",
        "origin": "AAA",
        "destination": "BBB",
        "departure": "2030-03-10T09:00:00Z",
        "arrival": "2030-03-10T12:30:00Z"
      }
    ],
    "fareRules": {
      "refundable": false,
      "changeFee": {
        "amount": 40,
        "currency": "USD"
      },
      "cancelFee": {
        "amount": 60,
        "currency": "USD"
      }
    },
    "capabilities": {
      "hold": true,
      "void": true,
      "partialCancel": true
    }
  }
}
```

### 200 OK: Price changed

```json
{
  "priceChanged": true,
  "previousTotal": {
    "amount": 450,
    "currency": "USD"
  },
  "difference": {
    "amount": 35,
    "currency": "USD"
  },
  "offer": {
    "offerId": "OFFER-DEMO-1",
    "supplier": "DEMO_AIR",
    "total": {
      "amount": 485,
      "currency": "USD"
    },
    "expiresAt": "2030-01-01T10:20:00Z",
    "segments": [
      {
        "id": "SEG1",
        "marketingCarrier": "XX",
        "flightNumber": "101",
        "origin": "AAA",
        "destination": "BBB",
        "departure": "2030-03-10T09:00:00Z",
        "arrival": "2030-03-10T12:30:00Z"
      }
    ],
    "fareRules": {
      "refundable": false,
      "changeFee": {
        "amount": 40,
        "currency": "USD"
      },
      "cancelFee": {
        "amount": 60,
        "currency": "USD"
      }
    },
    "capabilities": {
      "hold": true,
      "void": true,
      "partialCancel": true
    }
  }
}
```

### 410 Gone: Offer expired

```json
{
  "error": {
    "code": "OFFER_EXPIRED",
    "message": "This offer is no longer available.",
    "agentAction": "Search again with the same details.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
