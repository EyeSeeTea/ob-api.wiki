# Stock transfers

A stock transfer moves stock between bin locations at 1 location, or returns stock.

## Methods

| Method                                             | Request                                  | Result                                         |
| -------------------------------------------------- | ---------------------------------------- | ---------------------------------------------- |
| `stockTransfers.list({ location, max?, offset? })` | `GET /stockTransfers`                    | `{ objects: OBStockTransferSummary[], total }` |
| `stockTransfers.get(id)`                           | `GET /stockTransfers/{id}`               | `OBStockTransfer`                              |
| `stockTransfers.create(transfer)`                  | `POST /stockTransfers`                   | `OBStockTransfer`                              |
| `stockTransfers.update(id, transfer)`              | `PUT /stockTransfers/{id}`               | `OBStockTransfer`                              |
| `stockTransfers.delete(id)`                        | `DELETE /stockTransfers/{id}`            | nothing                                        |
| `stockTransfers.sendShipment(id)`                  | `POST /stockTransfers/{id}/sendShipment` | nothing                                        |
| `stockTransfers.rollback(id)`                      | `POST /stockTransfers/{id}/rollback`     | nothing                                        |

## Inputs

| Input    | Fields (`?` = optional)                                                                                                                        |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| transfer | `description?`, `status?`, `origin?`, `destination?` (`{ id }`; default: the session location), `dateShipped?` (`Date`), `stockTransferItems?` |
| item     | `product`, `inventoryItem`, `originBinLocation`, `destinationBinLocation` (`{ id }`), `quantity`, `id?`                                        |

## Example: move stock to another bin

```ts
const transfer = await api.stockTransfers
  .create({
    stockTransferItems: [
      {
        product: { id: productId },
        inventoryItem: { id: itemId },
        originBinLocation: { id: binA },
        destinationBinLocation: { id: binB },
        quantity: 4,
      },
    ],
  })
  .getData();

await api.stockTransfers.update(transfer.id, { status: "COMPLETED" }).getData();
```

## Notes

- `list` needs `location` (a location id), or OpenBoxes answers `400`.
- `list` returns **summaries**: `id`, `orderNumber`, `name`, `status`, `origin` and `destination` as location **names**, `createdBy`, `dateCreated`, `orderItemsCount`. Call `get(id)` for the items.
- `create` and `update` need a session location.
- `update` also sends the `id` in the body. OpenBoxes reads the id from the body; without it, OpenBoxes creates a new transfer.
- `status: "COMPLETED"` in `update` completes the transfer.
- OpenBoxes sends `""` for absent strings (for example `dateShipped`). The result has `undefined`.
- `dateShipped` is sent as `MM/dd/yyyy`.
