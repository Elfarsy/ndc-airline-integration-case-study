# Search flights

`POST /v1/shopping/search`

Returns normalized offers from every connected supplier. One failing supplier never fails the whole search.

**Related NDC message:** AirShopping

## Request

```json
{
  "tripType": "ONE_WAY",
  "origin": "AAA",
  "destination": "BBB",
  "departureDate": "2030-03-10",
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
  "currency": "USD"
}
```

## Responses

### 200 OK: Offers found

```json
{
  "searchId": "SEARCH-DEMO-1",
  "offers": [
    {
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
  ],
  "supplierWarnings": []
}
```

### 200 OK: One supplier failed

```json
{
  "searchId": "SEARCH-DEMO-2",
  "offers": [
    {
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
  ],
  "supplierWarnings": [
    {
      "supplier": "DEMO_AIR_2",
      "code": "SUPPLIER_TIMEOUT",
      "message": "Results from one airline are missing."
    }
  ]
}
```

### 400 Bad Request: Invalid date

```json
{
  "error": {
    "code": "INVALID_DATE",
    "message": "The departure date is in the past.",
    "agentAction": "Choose a future date.",
    "retryable": false,
    "correlationId": "demo-corr-001"
  }
}
```
