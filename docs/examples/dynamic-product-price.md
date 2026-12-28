---
icon: material/tag
---
# Dynamic product price validation

The following example showcases a simple application that allows to purchase products, with a twist

## Challenge

The goal is an application that allows customers to purchase products, ensuring that the displayed price is taken into account – if it is valid:

- The product prices that are shown to the customer must be used for processing the order
- If a displayed product price is not/no longer valid, the order must fail
- Product prices can be changed at any time
- If a product price was changed, the previous price(s) must be valid for a configurable grace period

## Traditional approaches

There are several potential strategies to solve this without DCB:

- **Aggregate Pattern:** For the single product use case an <dfn title="Cluster of associated objects that we treat as a unit for the purpose of data changes (see related article)">Aggregates</dfn> could be used

    > :material-forward: That only works if product change and -purchase Events are stored in the same Event Stream, which is unlikely to be a good idea

- **Eventual consistency:** Use the <dfn title="Representation of data tailored for specific read operations, often denormalized for performance">Read Model</dfn> to verify the prices in the command handler

    > :material-forward: That works, but the last requirement (changing prices) forces the model to keep track of historic data even though there might be no (other) use case for it to be kept. A separate, dedicated, model could be created of course but that adds complexity

## DCB approach

With DCB the challenge can be solved with a single [Tag](../specification.md#tag) in the Query, `ProductId:<id>`:

### Feature 1: Order single product

If only a single product with a fixed price can be purchased at a time, the implementation is pretty simple:

![dynamic product price example](img/dynamic-product-price-01.png)

The `OrderProduct` command compares the displayed price with the current price of the product and only records the order if they match. As the "Consistency boundary" tab shows, the Query only covers `ProductDefined` Events tagged with the ordered product's `ProductId`:

```dcb id="dynamic_product_price_01"
model "Dynamic product price"

tag type ProductId = string
type Money = number { minimum: 0 }

event ProductDefined { tag productId: ProductId, price: Money }
event ProductOrdered { tag productId: ProductId, price: Money }

projection ProductPrice (tag productId: ProductId): Money = null {
  on ProductDefined => set event.data.price
}

command DefineProduct(productId: ProductId, price: Money) {
  require ProductPrice(productId) is empty
    else reject "Product already exists"

  emit ProductDefined { productId, price }

  scenarios {
    scenario "Define product with new id" {
      when DefineProduct { productId: "p1", price: 123 }
      then ProductDefined { productId: "p1", price: 123 }
    }

    scenario "Define product with existing id" {
      given ProductDefined { productId: "p1", price: 123 }
      when DefineProduct { productId: "p1", price: 100 }
      then rejected "Product already exists"
    }
  }
}

command OrderProduct(productId: ProductId, displayedPrice: Money) {
  require ProductPrice(productId) == displayedPrice
    else reject "Price has changed"

  emit ProductOrdered { productId, price: displayedPrice }

  scenarios {
    scenario "Order product with invalid displayed price" {
      given ProductDefined { productId: "p1", price: 123 }
      when OrderProduct { productId: "p1", displayedPrice: 100 }
      then rejected "Price has changed"
    }

    scenario "Order product with valid displayed price" {
      given ProductDefined { productId: "p1", price: 123 }
      when OrderProduct { productId: "p1", displayedPrice: 123 }
      then ProductOrdered { productId: "p1", price: 123 }
    }
  }
}
```

### Feature 2: Changing product prices

Complexity increases if the product price can be changed and previous prices shall be valid for a specified amount of time:

![dynamic product price example 2](img/dynamic-product-price-02.png)

The `ChangeProductPrice` command records the price it replaces along with the time until which that price stays valid: 10 minutes from now (`now + 10m`).

`ProductPrice` still holds the current price of a product. The new `ProductReplacedPrice` projection has two Tags, the product and the price change, so it holds one replaced price per change. `OrderProduct` accepts the current price or _any_ replaced price that is still valid. For that it reads `ProductReplacedPrice(productId, *)`, i.e. all price changes of the product, see [open reads](../notation/index.md#open-reads). The Tag of the price change only tells the replaced prices apart, the Query filters by the product alone. The Query now covers `ProductPriceChanged` Events, too – so a price change that happens in the meantime makes the order fail.

!!! note

    The notation has no clock, so [time is data](../notation/index.md#time): the commands are passed the current time (`now`), and the Event stores when a price expires instead of relying on its recording time. That keeps the decision model deterministic, and a later change of the grace period only affects new price changes.

```dcb id="dynamic_product_price_02" extends="dynamic_product_price_01"
model "Dynamic product price (grace period)"

tag type PriceChangeId = string
record ReplacedPrice { price: Money, validUntil: datetime }

event ProductPriceChanged { tag productId: ProductId, tag priceChangeId: PriceChangeId, newPrice: Money, oldPrice: Money, oldPriceValidUntil: datetime }

projection ProductPrice (tag productId: ProductId): Money = null {
  on ProductDefined => set event.data.price
  on ProductPriceChanged => set event.data.newPrice
}

projection ProductReplacedPrice (tag productId: ProductId, tag priceChangeId: PriceChangeId): ReplacedPrice = null {
  on ProductPriceChanged => set { price: event.data.oldPrice, validUntil: event.data.oldPriceValidUntil }
}

command ChangeProductPrice(productId: ProductId, priceChangeId: PriceChangeId, newPrice: Money, now: datetime) {
  require ProductPrice(productId) is not empty
    else reject "Product does not exist"

  emit ProductPriceChanged { productId, priceChangeId, newPrice, oldPrice: ProductPrice(productId), oldPriceValidUntil: now + 10m }

  scenarios {
    scenario "Change price of a product" {
      given ProductDefined { productId: "p1", price: 123 }
      when ChangeProductPrice { productId: "p1", priceChangeId: "c1", newPrice: 134, now: "2026-01-01T12:00:00Z" }
      then ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
    }

    scenario "Change price of a non-existing product" {
      when ChangeProductPrice { productId: "p0", priceChangeId: "c1", newPrice: 134 }
      then rejected "Product does not exist"
    }
  }
}

command OrderProduct(productId: ProductId, displayedPrice: Money, now: datetime) {
  require ProductPrice(productId) == displayedPrice or any(ProductReplacedPrice(productId, *) where value.price == displayedPrice and value.validUntil > now) is true
    else reject "Price is no longer valid"

  emit ProductOrdered { productId, price: displayedPrice }

  scenarios {
    scenario "Order product with invalid displayed price" {
      given ProductDefined { productId: "p1", price: 123 }
      when OrderProduct { productId: "p1", displayedPrice: 100, now: "2026-01-01T12:00:00Z" }
      then rejected "Price is no longer valid"
    }

    scenario "Order product with a price that was changed more than 10 minutes ago" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      when OrderProduct { productId: "p1", displayedPrice: 123, now: "2026-01-01T12:11:00Z" }
      then rejected "Price is no longer valid"
    }

    scenario "Order product with a price that was changed less than 10 minutes ago" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      when OrderProduct { productId: "p1", displayedPrice: 123, now: "2026-01-01T12:09:00Z" }
      then ProductOrdered { productId: "p1", price: 123 }
    }

    scenario "Order product with a price that was changed twice within 10 minutes" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c2", newPrice: 145, oldPrice: 134, oldPriceValidUntil: "2026-01-01T12:15:00Z" }
      when OrderProduct { productId: "p1", displayedPrice: 123, now: "2026-01-01T12:09:00Z" }
      then ProductOrdered { productId: "p1", price: 123 }
    }

    scenario "Order product with valid new price" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      when OrderProduct { productId: "p1", displayedPrice: 134, now: "2026-01-01T12:09:00Z" }
      then ProductOrdered { productId: "p1", price: 134 }
    }
  }
}
```

### Feature 3: Multiple products (shopping cart)

The previous stages could be implemented with a traditional Event-Sourced Aggregate in theory.
But with the requirement to be able to order *multiple products at once* with a dynamic price, the flexibility of DCB shines.

The `OrderProducts` command replaces `OrderProduct`: it checks each item of the cart in a [`for each`](../notation/index.md#loops) loop, by the same rule as before, and rejects the whole order if one of the prices is not valid. The "Consistency boundary" tab shows the result: one Query Item per ordered product, and a `ProductsOrdered` Event that is tagged with the `ProductId` of every product it contains. All products are covered by a single decision – if the price of any of them changes in the meantime, the whole order fails:

```dcb id="dynamic_product_price_03" extends="dynamic_product_price_02" removes="command OrderProduct, event ProductOrdered"
model "Dynamic product price (shopping cart)"

record Item { productId: ProductId, price: Money }

event ProductsOrdered { items: Item[] tag each productId }

command OrderProducts(items: Item[], now: datetime) {
  require items is not empty
    else reject "Cart is empty"

  for each item in items {
    if ProductPrice(item.productId) != item.price and any(ProductReplacedPrice(item.productId, *) where value.price == item.price and value.validUntil > now) is false => reject "Price is no longer valid"
  }

  emit ProductsOrdered { items }

  scenarios {
    scenario "Order an empty cart" {
      when OrderProducts { items: [] }
      then rejected "Cart is empty"
    }

    scenario "Order product with a displayed price that was never valid" {
      given ProductDefined { productId: "p1", price: 123 }
      when OrderProducts { items: [{ productId: "p1", price: 100 }], now: "2026-01-01T12:00:00Z" }
      then rejected "Price is no longer valid"
    }

    scenario "Order product with initial valid price" {
      given ProductDefined { productId: "p1", price: 123 }
      when OrderProducts { items: [{ productId: "p1", price: 123 }], now: "2026-01-01T12:00:00Z" }
      then ProductsOrdered { items: [{ productId: "p1", price: 123 }] }
    }

    scenario "Order multiple products, one of them with a price that was changed more than 10 minutes ago" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      and ProductDefined { productId: "p2", price: 321 }
      when OrderProducts { items: [{ productId: "p1", price: 123 }, { productId: "p2", price: 321 }], now: "2026-01-01T12:11:00Z" }
      then rejected "Price is no longer valid"
    }

    scenario "Order multiple products with valid prices" {
      given ProductDefined { productId: "p1", price: 123 }
      and ProductPriceChanged { productId: "p1", priceChangeId: "c1", newPrice: 134, oldPrice: 123, oldPriceValidUntil: "2026-01-01T12:10:00Z" }
      and ProductDefined { productId: "p2", price: 321 }
      when OrderProducts { items: [{ productId: "p1", price: 123 }, { productId: "p2", price: 321 }], now: "2026-01-01T12:09:00Z" }
      then ProductsOrdered { items: [{ productId: "p1", price: 123 }, { productId: "p2", price: 321 }] }
    }
  }
}
```

## Conclusion

This example demonstrates the possibility to enforce consistency for a very dynamic set of entities