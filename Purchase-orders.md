# Purchase orders

## Methods

| Method                                   | Request                              | Result                                         |
| ---------------------------------------- | ------------------------------------ | ---------------------------------------------- |
| `purchaseOrders.list({ max?, offset? })` | `GET /purchaseOrders`                | `{ objects: OBPurchaseOrderSummary[], total }` |
| `purchaseOrders.get(id)`                 | `GET /purchaseOrders/{id}`           | `OBPurchaseOrder`                              |
| `purchaseOrders.delete(id)`              | `DELETE /purchaseOrders/{id}`        | nothing                                        |
| `purchaseOrders.rollback(id)`            | `POST /purchaseOrders/{id}/rollback` | nothing                                        |
| `generic.orders.create(order)`           | `POST /generic/order`                | `OBPurchaseOrder`                              |

## Inputs

| Input | Fields (`?` = optional)                                                                                                                                            |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| order | `name`, `orderType` (`{ id: "PURCHASE_ORDER" }`), `origin` (a supplier), `destination`, `orderedBy` (`{ id }`), `orderNumber?`, `dateOrdered?` (`Date`), `status?` |

## Example

```ts
const order = await api.generic.orders
  .create({
    name: "Gloves Q1",
    orderType: { id: "PURCHASE_ORDER" },
    origin: { id: supplierId },
    destination: { id: depotId },
    orderedBy: { id: userId },
    dateOrdered: new Date(),
  })
  .getData();

const saved = await api.purchaseOrders.get(order.id).getData(); // has the orderNumber
```

## Notes

- `/purchaseOrders` has no create, so the create goes through the generic API.
- `origin` and `destination` must have an organization.
- The create answer has no `orderNumber`: OpenBoxes gives it later. Read it with `get`.
- `get` and `generic.orders.create` give `status` as `{ name }`. The list gives `status` as a string.
- The list gives `origin` and `destination` as location names.
- `delete` works only for a `PENDING` order; OpenBoxes answers `400` for other orders.
- Not in ob-api yet: order update and order items.
