# SDK

The SDK runs OpenBoxes protocols that need more than 1 request. Use it when a task is a known sequence of calls. The other pages show the low-level methods: 1 method sends 1 request.

```ts
import { OBApi, OBSdk } from "@eyeseetea/ob-api";

const api = new OBApi({ baseUrl, auth });
const sdk = new OBSdk({ api }); // the SDK uses the session of `api`
```

## Methods

| Method                                     | Requests                                                                       | Result                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------ | --------------------------------------- |
| `stockMovements.listWithDocuments(params)` | `stockMovements.list(params)`, then `stockMovements.get(id)` for each movement | `{ objects: OBStockMovement[], total }` |
| `shipments.receive(input)`                 | `chooseLocation`, `partialReceipts.get`, `savePending`, `complete`             | nothing                                 |
| `serverVersion({ locationId? })`           | `appContext.get()` once (and `chooseLocation` first, with a `locationId`)      | `{ appVersion, major, minor, patch }`   |
| `capabilities({ locationId? })`            | the same as `serverVersion`                                                    | `{}` (no capability yet)                |

## Inputs

| Input                       | Fields                                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `new OBSdk(options)`        | `api`; optional: `version` (for example `"0.9.7"`: no request for the version), `retry` (`attempts`, `delayMs`), `concurrency` (default 4) |
| `listWithDocuments(params)` | The same `params` as `stockMovements.list`                                                                                                 |
| `receive(input)`            | `shipmentId`, `locationId` (the destination), `dateDelivered` (`Date`), `items`                                                            |
| `receive` item              | `shipmentItemId`, `quantityReceiving`; optional: `cancelRemaining` (default `false`), `binLocation`, `recipient`, `comment`                |

## Example: receive a shipment

```ts
await sdk.shipments
  .receive({
    shipmentId,
    locationId, // the destination of the shipment
    dateDelivered: new Date(),
    items: [{ shipmentItemId, quantityReceiving: 5 }],
  })
  .getData();
```

## Example: movements with their documents

```ts
const { objects: movements } = await sdk.stockMovements
  .listWithDocuments({ direction: "INBOUND", destination: locationId, max: 20 })
  .getData();

const documents = movements.flatMap(
  (movement) => movement.associations.documents,
);
```

## Notes

- **Cost.** `listWithDocuments` sends 1 + page size requests, at most 4 at the same time. If 1 read fails, the call fails.
- **Lot and expiry.** `receive` copies them from the receipt, so the stock keeps its lot.
- **Items.** `receive` sends only the items that you give, each `shipmentItemId` once. You decide which items, how many, and if the shipment is already received.
- **Failed completion.** The receipt stays `PENDING`. Call `receive` again with the same items to continue it. A `PENDING` receipt accepts only its saved items.
- **Session location.** A workflow with a `locationId` calls `chooseLocation` first, and the session stays there. These workflows run one at a time for each `OBSdk`. If you also call `api.chooseLocation` or `api.login`, give the SDK its own `OBApi`.
- **Retries.** A failed `GET` is sent again after a network error or status `429`, `502`, `503` or `504`: 3 attempts, after 500 ms, then 1000 ms. A write is never sent again. `retry: { attempts: 1 }` turns retries off. Invalid options throw a `RangeError`.
- **Cancel.** `cancel()` stops the request in progress and sends no later request.
- **Server version.** `getAppContext` answers `500` without a session location: give a `locationId` or the `version` option. The SDK reads the version once.
- **1 interface for every version.** Inputs and results have the OpenBoxes 0.9.7 shapes (`OB_REFERENCE_VERSION`). A version mapper in the SDK will handle other versions. No mapper exists yet.
