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

- **Cost.** `listWithDocuments` sends 1 + page size requests, at most 4 reads at the same time. When 1 read fails, the call fails.
- **Lot and expiry.** `receive` copies the product, the lot and the expiry from the receipt. OpenBoxes receives the stock into the lot of the save body, so a body without them loses the lot.
- **Only the given items.** `receive` sends only the items that you give. Give each `shipmentItemId` once: a repeated one rejects the call before any request. You decide which items, how many, and whether the shipment is already received.
- **Failed completion.** The receipt stays `PENDING`. A second `receive` with the same items continues it: the SDK sends the ids of the `PENDING` receipt. While the receipt is `PENDING`, it has only its saved items, so `receive` rejects other items as unknown.
- **Session location.** A workflow with a `locationId` calls `chooseLocation` first. The workflows of 1 `OBSdk` that take a `locationId` run one at a time. The session stays at that location after the workflow. Your own `api.chooseLocation` or `api.login` calls are not in this lock: if you also change the location directly, give the SDK its own `OBApi`.
- **Retries.** A failed `GET` is sent again after a network error or status `429`, `502`, `503` or `504`: 3 attempts, with a wait of 500 ms, then 1000 ms. A write is never sent again. `retry: { attempts: 1 }` turns the retries off. `new OBSdk` throws a `RangeError` when `retry.attempts` or `concurrency` is not an integer of 1 or more, or when `delayMs` is less than 0.
- **Cancel.** `cancel()` stops the request in progress and sends no later request.
- **Server version.** `getAppContext` answers `500` without a session location: give a `locationId`, or the `version` option. The SDK reads the version once and keeps it. `serverVersion` and `capabilities` return a `CancelableResponse`, as the workflows do: call `.getData()`. A cancel stops only the wait of its caller, and the read continues for the other callers.
- **1 interface for every version.** The inputs and results have the shapes of OpenBoxes 0.9.7 (`OB_REFERENCE_VERSION`). When a server version needs other shapes, a version mapper inside the SDK changes them. No mapper exists yet.
