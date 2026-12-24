# NDC Airline Integration: A Product Case Study

**How do you make many airlines, each with its own API behavior, feel like one product to a travel agent?**

> **About this repo.** I work as a Product Owner on an NDC integration platform. The context and the 516-item backlog are real. The stories, flows, fields and sample backlog are rewritten, generic examples. Nothing here is a company document, credential, screenshot or supplier specification.

## At a glance

| | |
|---|---|
| **Domain** | Airline distribution, IATA New Distribution Capability (NDC) |
| **My role** | Product Owner, middleware |
| **Users** | Travel agents, back-office teams, supplier managers |
| **Scale** | 516 backlog items across multiple airline suppliers |
| **Core problem** | Every supplier supports the same journey differently |

## 1. The problem

NDC gives airlines a common standard for selling fares and extras directly. A shared standard does not mean identical behavior. Suppliers can differ in:

- which operations they support (hold, void, partial cancellation)
- when an offer expires and whether its price must be confirmed again
- how they describe fare rules and ancillaries
- how they report errors

An agent should not need to know any of this. They have a customer in front of them and need a price they can trust.

## 2. Users and their jobs

| User | Job to be done | What hurts |
|---|---|---|
| Travel agent | Sell the right fare quickly | Price changes at the last step |
| Back-office user | Reconcile, void and refund | Unclear booking state after a failure |
| Supplier manager | Bring an airline live | No shared definition of "ready" |

## 3. Restructuring a 516-item backlog

A flat list of 516 items cannot answer "what is left before this airline can go live?" I organized it into four levels. This is a generic illustration of the idea:

```mermaid
flowchart TD
    A[Level 1: Domain - Booking] --> B[Level 2: Epic - Order management]
    B --> C[Level 3: Feature - Cancel an order]
    C --> D[Level 4: Story - Cancel one passenger]
    C --> E[Level 4: Story - Cancel the full order]
```

Principles behind the structure:

- **Organize by capability, then tag by supplier.** Common behavior is written once.
- **Every story has one parent.** Shared work is linked, not copied.
- **Merge duplicates.** Near-identical supplier credential stories become one story with supplier-specific rules.

See the format in [`artifacts/backlog-sample.csv`](artifacts/backlog-sample.csv).

## 4. The journey

```mermaid
sequenceDiagram
    actor Agent
    participant Portal
    participant Middleware
    participant Airline
    Agent->>Portal: Search
    Portal->>Middleware: Normalized request
    Middleware->>Airline: Supplier request
    Airline-->>Middleware: Offers
    Middleware-->>Portal: Normalized offers
    Agent->>Portal: Select offer
    Middleware->>Airline: Confirm price
    alt Price unchanged
        Agent->>Portal: Confirm booking
        Middleware->>Airline: Create order
        Airline-->>Portal: Order reference
    else Price changed or offer expired
        Portal-->>Agent: Show the difference and ask again
    end
```

The state model and failure paths are in [`artifacts/booking-states.md`](artifacts/booking-states.md).

### The API contract

The [Postman collection](postman/README.md) covers this journey with 7 requests and 18 saved responses, including the ones that go wrong. Start with [Create order](postman/examples/03-create-order.md) to see how a timeout is handled.

## 5. Decisions and trade-offs

These are the product choices any platform of this kind has to make, with the option I argue for.

| Question | Option I favor | Why | What it costs |
|---|---|---|---|
| Hide supplier differences or show them? | One flow, with unsupported actions disabled and explained | Agents learn one product | A capability matrix must be kept current |
| Reprice silently or interrupt? | Interrupt whenever the total changes | Trust is worth more than one fewer click | A slower flow in some bookings |
| Retry a timed-out order automatically? | No. Check the order status first | A blind retry can create a duplicate booking | The agent may wait in a pending state |
| Launch every feature per airline? | Launch a defined minimum, then add extras | Agents get value sooner | Suppliers are uneven for a while |

## 6. What "ready to go live" means

- [ ] Search, price, book and retrieve pass end to end
- [ ] Hold, void and cancel are supported, or visibly disabled
- [ ] Price change and offer expiry are tested
- [ ] A timeout during order creation never creates a duplicate
- [ ] Airline errors map to messages an agent can act on
- [ ] Back office can see and reconcile the order
- [ ] Credentials are stored securely, with a named owner

## 7. What I would measure

| Metric | Question it answers |
|---|---|
| Search-to-book rate by supplier | Is this airline's content sellable? |
| Price-change rate at confirmation | Can agents trust what they see? |
| Orders stuck in pending | Are we failing safely? |
| Manual interventions per 100 orders | How much work moved to the back office? |

No results are shown, because internal performance figures are not mine to publish.

## 8. What I would do differently

Define the supplier capability matrix **before** writing supplier stories. It exposes the gaps early, and stops the backlog from filling up with copies of the same story.

## Artifacts

- [Postman collection, with requests and responses](postman/README.md)
- [User stories with acceptance criteria](artifacts/user-stories.md)
- [Booking states and failure paths](artifacts/booking-states.md)
- [Sample backlog](artifacts/backlog-sample.csv)

---

<div dir="rtl">

**الملخص:** كل شركة طيران بتنفذ نفس الرحلة بطريقة مختلفة. الشغل هنا عن إزاي نخلي الـ agent يشوف منتج واحد، وإزاي backlog من 516 item يتحول لهيكل من 4 مستويات يجاوب على سؤال "فاضل إيه عشان نطلع live؟".

</div>

**Abdelrahman Elfarsy** · [GitHub](https://github.com/Elfarsy) · [LinkedIn](https://www.linkedin.com/in/elfarsyy/)
