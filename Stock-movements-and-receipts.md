# Stock movements and receipts

A **stock movement** moves stock from an origin to a destination. A **stock request** is a stock movement with a requisition: OpenBoxes has no separate stock request API. A **partial receipt** receives the items of a shipped movement.

## Methods

| Method                                                                                | Request                                                         | Result                                         |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------- |
| `stockMovements.list(params)`                                                         | `GET /stockMovements`                                           | `{ objects: OBStockMovementSummary[], total }` |
| `stockMovements.get(id)`                                                              | `GET /stockMovements/{id}`                                      | `OBStockMovement`                              |
| `stockMovements.create(movement)`                                                     | `POST /stockMovements`                                          | `OBStockMovement`                              |
| `stockMovements.updateItems(id, { lineItems, removeEmptyItems? })`                    | `POST /stockMovements/{id}/updateItems`                         | `OBStockMovement`                              |
| `stockMovements.updateRequisition(id, fields)`                                        | `POST /stockMovements/{id}/updateRequisition`                   | `OBStockMovement`                              |
| `stockMovements.updateStatus(id, { status, rollback?, statusOnly?, clearPicklist? })` | `POST /stockMovements/{id}/status`                              | nothing                                        |
| `stockMovements.createPicklist(id)`                                                   | `GET /stockMovements/createPickList/{id}`                       | nothing                                        |
| `stockMovements.validatePicklist(id)`                                                 | `GET /stockMovements/{id}/validatePicklist`                     | nothing                                        |
| `stockMovements.updateShipment(id, fields)`                                           | `POST /stockMovements/{id}/updateShipment`                      | nothing                                        |
| `stockMovements.delete(id)`                                                           | `DELETE /stockMovements/{id}`                                   | nothing                                        |
| `stockMovements.uploadDocument(id, file, fileName)`                                   | `POST /openboxes/stockMovement/uploadDocument/{id}` (form data) | nothing                                        |
| `stockMovements.downloadDocument(uri)`                                                | `GET <uri>`                                                     | `Blob`                                         |
| `partialReceipts.get(shipmentId)`                                                     | `GET /partialReceiving/{shipmentId}`                            | `OBPartialReceipt`                             |
| `partialReceipts.savePending(shipmentId, receipt)`                                    | `POST /partialReceiving/{shipmentId}` (`PENDING`)               | `OBPartialReceipt`                             |
| `partialReceipts.complete(shipmentId, receipt)`                                       | `POST /partialReceiving/{shipmentId}` (`COMPLETED`)             | nothing                                        |

## Inputs

| Input                   | Fields (`?` = optional)                                                                                                                                           |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list` params           | `direction` (`INBOUND` or `OUTBOUND`), `origin` and/or `destination` (location ids, at least 1), `receiptStatusCode?` (`OB_SHIPMENT_STATUSES`), `max?`, `offset?` |
| `create` movement       | `origin`, `destination`, `requestedBy` (`{ id }`), `dateRequested` (`Date`), `description?`, `stocklist?`                                                         |
| line item               | `product`, `quantityRequested`, `id?` (to edit a line), `lotNumber?`, `expirationDate?` (`MM/dd/yyyy`), `recipient?`, `sortOrder?`                                |
| `updateShipment` fields | `destination?`, `shipmentType?` (`{ id }`), `dateShipped?`, `expectedDeliveryDate?` (`Date`), `trackingNumber?`, `driverName?`, `comments?`                       |
| `updateStatus` body     | `status` (one of `OB_REQUISITION_STATUSES`), `rollback?`, `statusOnly?`, `clearPicklist?`                                                                         |
| receipt                 | `dateDelivered` (`Date`), `containers: [{ shipmentItems: [...] }]`, `receiptId?`                                                                                  |
| receipt item            | `shipmentItemId`, `quantityReceiving`, `cancelRemaining`, `lotNumber`, `expirationDate` (both required keys), `receiptItemId?`, `product?`, `binLocation?`        |

## Workflow: create and ship an inbound movement

This is the sequence of the OpenBoxes UI. Each step is 1 call.

```ts
const movement = await api.stockMovements
  .create({
    origin: { id: supplierId },
    destination: { id: depotId },
    requestedBy: { id: userId },
    dateRequested: new Date(),
  })
  .getData();

await api.stockMovements
  .updateItems(movement.id, {
    lineItems: [
      {
        product: { id: productId },
        quantityRequested: 10,
        lotNumber: "LOT-1",
        expirationDate: "12/31/2027",
      },
    ],
  })
  .getData();

await api.stockMovements
  .updateStatus(movement.id, { status: "CHECKING" })
  .getData();
await api.stockMovements
  .updateShipment(movement.id, {
    shipmentType: { id: "3" },
    dateShipped: new Date(),
  })
  .getData();
await api.stockMovements
  .updateStatus(movement.id, { status: "DISPATCHED" })
  .getData();
```

Do not skip `CHECKING`: a movement dispatched without it has an empty shipment.

For an **outbound** movement, call `createPicklist(id)` and `validatePicklist(id)` after `updateItems`.

## Workflow: receive a shipment

`sdk.shipments.receive` runs these steps for you, and copies the lot and expiry from the receipt: see [SDK](SDK). The steps with the low-level methods:

```ts
const receipt = await api.partialReceipts.get(shipmentId).getData();

const pending = await api.partialReceipts
  .savePending(shipmentId, {
    dateDelivered: new Date(),
    containers: receipt.containers.map(({ shipmentItems }) => ({
      shipmentItems: shipmentItems.map((item) => ({
        shipmentItemId: item.shipmentItemId,
        lotNumber: item.lotNumber,
        expirationDate: item.expirationDate,
        quantityReceiving: item.quantityRemaining,
        cancelRemaining: false,
      })),
    })),
  })
  .getData();

// Then call complete(shipmentId, …) with receiptId: pending.receiptId and the receiptItemId of each item.
```

## Notes

- `list` needs `direction` and at least `origin` or `destination`; otherwise OpenBoxes answers `400`. `origin` and `destination` must be different.
- `list` gives `associations` without `documents`. Use `get(id)` for the documents.
- `statusCode` is a string, because OpenBoxes also sends values outside its list (for example `ISSUED`).
- A new movement has no shipment yet: `associations.shipment` is `undefined` after `create`.
- `createPicklist` and `validatePicklist` change data, but OpenBoxes maps them to `GET`.
- Copy `lotNumber` and `expirationDate` from `get()` into each receipt item. OpenBoxes receives the stock into the lot of the body. `undefined` receives it without a lot.
- After `complete`, `partialReceipts.get` shows `PENDING` again (an empty receipt for the next one). To check that a shipment is received, read `shipmentStatus` (`RECEIVED`) of the movement.
- `downloadDocument` accepts only a URI on the OpenBoxes server, so the session cookie goes nowhere else.
