---
icon: material/cards-playing-club-multiple-outline
---
In distributed systems, especially in web APIs handling financial or state-changing operations, ensuring idempotency is essential. Clients may retry requests due to network issues or timeouts, and without proper safeguards, this can result in duplicate processing.

## Challenge

We want to guarantee that a particular operation (e.g., a payment request or form submission) is only processed **once**, even if the request is **repeated**. This requires that the backend detects duplicates and ignores repeated executions.

Key difficulties include:

- Generating a unique key reliably on the frontend
- Storing and enforcing uniqueness constraints server-side
- Ensuring statelessness in APIs while maintaining safety

## Traditional approaches

Traditionally, the frontend prevents accidental re-submissions, e.g. by disabling a form upon submit.
This makes a lot of sense of course. But it is not waterproof and sometimes not an option (for HTTP APIs for example).

To prevent double submissions on the server-side, several strategies can be used:

- **Client-generated identifier:** The frontend generates some UUID (or another unique key) to serve as the identifier for the entity being created. The backend then rejects the request if the corresponding Event stream already contains Events

    > :material-forward: While effective, this approach gives the client control over domain entity identifiers, which can introduce potential security risks

- **Pre-issued server token:** The server generates and stores a unique token _before_ the form is rendered. When the form is submitted, the token is verified and invalidated (e.g., deleted).
    
    > :material-forward: This method is reliable but adds infrastructure overhead and complexity, and may result in stale or unused tokens accumulating over time

## DCB approach

With DCB, a random `idempotency token` can be safely generated on the client side and included in the command. When the corresponding Event is persisted, the token is stored alongside the server-generated entity identifier.

With that, a Decision Model can be created that is responsible for validating the uniqueness of the token within the context of that operation – ensuring that the same token cannot be used more than once. This allows the server to enforce idempotency without exposing domain identifiers to the client or requiring additional infrastructure for token tracking:

```dcb id="prevent_record_duplication_01"
model "Prevent record duplication"

tag type OrderId = string
tag type IdempotencyToken = string

event OrderPlaced { tag orderId: OrderId, tag idempotencyToken: IdempotencyToken }

projection IdempotencyTokenWasUsed (tag idempotencyToken: IdempotencyToken): boolean = false {
  on OrderPlaced => set true
}

command PlaceOrder(orderId: OrderId, idempotencyToken: IdempotencyToken) {
  alias tokenUsed = IdempotencyTokenWasUsed(idempotencyToken)

  require tokenUsed is false
    else reject "Order was already placed"

  emit OrderPlaced { orderId, idempotencyToken }

  scenarios {
    scenario "Place order with previously used idempotency token" {
      given OrderPlaced { orderId: "o12345", idempotencyToken: "11111" }
      when PlaceOrder { orderId: "o54321", idempotencyToken: "11111" }
      then rejected "Order was already placed"
    }

    scenario "Place order with new idempotency token" {
      given OrderPlaced { orderId: "o12345", idempotencyToken: "11111" }
      when PlaceOrder { orderId: "o54321", idempotencyToken: "22222" }
      then OrderPlaced { orderId: "o54321", idempotencyToken: "22222" }
    }
  }
}
```

Of course, the example can be extended to also ensure uniqueness of the  `orderId` and/or to allow a token to be reused once the order was placed.

### Events caused by other Events

The token doesn't have to be random, and it doesn't have to come from a client. The same approach works for an Event handler that reacts to an Event by appending new ones: if the handler is interrupted before it stored its progress, it will process the same Event again and must not append its reaction a second time.

In this case, the token can be derived from the name of the handler and the [Sequence Position](../specification.md#sequence-position) of the Event that caused the reaction, for example `reaction:request-payment:1234`. The name of the handler is important, because otherwise multiple handlers reacting to the same Event would block each other.

If the token was used already, the reaction exists and the handler can continue with the next Event. This should be checked before any other constraint, because the reaction itself might violate one of them. If the append fails because of the [Append Condition](../specification.md#append-condition), the handler can rebuild the Decision Model to find out whether the reaction exists already or whether another constraint is affected.

The token only prevents duplicates, it doesn't tell the handler where to resume. For that, the handler has to store the position of the last Event it processed, for example in its own database. It must do so _after_ appending the reaction: if it is interrupted in between, it processes the Event again and the token prevents the duplicate. The other way around, the reaction would be lost.

!!! note

    Some Event Stores can store the position of the processed Event atomically with the new Events. If the handler resumes from that position, and the Event Store rejects positions that were stored already, the token is not needed. This feature is not part of the [specification](../specification.md).

## Conclusion

This example demonstrates, how DCB allows to enforce constraints that are not directly related to the domain.

**Note:** This example is about preventing _accidental_ re-submissions. The [Opt-In Token example](opt-in-token.md) demonstrates how to prevent _fraudulent_ manipulation.