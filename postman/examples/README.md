# Requests and responses

Every value is invented. The same examples are saved inside the Postman collection.

- [Search flights](01-search-flights.md): `POST /v1/shopping/search`
- [Confirm price](02-confirm-price.md): `POST /v1/offers/{{offerId}}/price`
- [Create order](03-create-order.md): `POST /v1/orders`
- [Retrieve order](04-retrieve-order.md): `GET /v1/orders/{{orderId}}`
- [Get cancellation quote](05-get-cancellation-quote.md): `POST /v1/orders/{{orderId}}/cancellation-quote`
- [Cancel passengers](06-cancel-passengers.md): `POST /v1/orders/{{orderId}}/cancel`
- [Void order](07-void-order.md): `POST /v1/orders/{{orderId}}/void`
