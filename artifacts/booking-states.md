# Booking States and Failure Paths

A simplified, generic model.

```mermaid
stateDiagram-v2
    [*] --> Selected
    Selected --> Priced: Price confirmed
    Selected --> Expired: Offer timed out
    Priced --> Held: Hold supported
    Priced --> Pending: Booking sent
    Held --> Pending: Payment confirmed
    Held --> Expired: Hold limit passed
    Pending --> Confirmed: Airline confirms
    Pending --> Failed: Airline rejects
    Confirmed --> Voided: Within void window
    Confirmed --> PartlyCancelled: Some passengers cancelled
    Confirmed --> Cancelled: All passengers cancelled
    PartlyCancelled --> Cancelled: Remaining cancelled
```

## Failure paths

| Situation | Unsafe response | Safer response |
|---|---|---|
| Timeout on order creation | Retry immediately | Mark as pending, check status, then decide |
| Price changed | Continue with the new price | Stop and ask for approval |
| Hold expired | Show a generic error | Explain it and offer a new search |
| Void window passed | Hide the button | Explain, then offer cancellation with its penalty |
| Payment taken, order failed | Leave it to support | Open a reversal task and show its status |

## Rule of thumb

If the agent cannot tell whether the customer has a ticket, the state model is wrong.
