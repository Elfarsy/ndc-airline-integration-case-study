# Postman Collection

A dummy API that shows how I would specify NDC middleware: one normalized contract, whatever the airline behind it does.

> Everything here is invented: endpoints, airline codes, prices and passengers. It is not a real supplier or employer API, and no credentials are included.

## Files

| File | What it is |
|---|---|
| [`ndc-middleware.postman_collection.json`](ndc-middleware.postman_collection.json) | 7 requests with 18 saved responses and tests |
| [`ndc-dummy.postman_environment.json`](ndc-dummy.postman_environment.json) | Placeholder base URL and an empty token |
| [`examples/`](examples/README.md) | The same requests and responses, readable on GitHub |

## Try it

1. In Postman, choose **Import** and select both JSON files.
2. Open any request and look at its saved examples.
3. To get live responses, create a mock server from the collection and put its address in `baseUrl`.

## The journey

| Step | Request | Related NDC message |
|---|---|---|
| Shop | `POST /v1/shopping/search` | AirShopping |
| Price | `POST /v1/offers/{offerId}/price` | OfferPrice |
| Book | `POST /v1/orders` | OrderCreate |
| Check | `GET /v1/orders/{orderId}` | OrderRetrieve |
| Quote a cancellation | `POST /v1/orders/{orderId}/cancellation-quote` | OrderReshop |
| Cancel | `POST /v1/orders/{orderId}/cancel` | OrderCancel or OrderChange, depending on the version |
| Void | `POST /v1/orders/{orderId}/void` | Supplier-specific |

The NDC names are a guide to the matching step. These JSON bodies are simplified and do not follow the IATA schema.

## Product decisions inside the contract

- **`agentAction` in every error.** An error should say what to do next, not only what failed.
- **`202 PENDING` when the airline does not respond.** The contract refuses to guess.
- **`Idempotency-Key` on booking.** Sending twice never means booking twice.
- **`capabilities` on every offer.** The screen knows what to disable before the agent clicks.
- **A quote before a cancellation.** The penalty is never a surprise.
