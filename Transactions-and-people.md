# Transactions and people

These resources go through the OpenBoxes generic API, so they are under `api.generic`.

## Methods

| Method                                        | Request                        | Result                             |
| --------------------------------------------- | ------------------------------ | ---------------------------------- |
| `generic.transactionTypes.list()`             | `GET /generic/TransactionType` | `{ objects: OBTransactionType[] }` |
| `generic.inventories.list()`                  | `GET /generic/inventory`       | `{ objects: OBInventory[] }`       |
| `generic.transactions.create(transaction)`    | `POST /generic/transaction`    | `{ id }`                           |
| `generic.people.search({ searchAttributes })` | `POST /generic/person/search`  | `{ objects: OBPerson[] }`          |

## Inputs

| Input            | Fields (`?` = optional)                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| transaction      | `transactionType`, `inventory` (`{ id }`), `transactionDate` (`Date`), `transactionEntries`, `transactionNumber?`, `comment?`, `confirmed?` |
| entry            | `inventoryItem`, `product` (`{ id }`), `quantity`, `binLocation?`                                                                           |
| search attribute | `property`, `operator` (`eq`, `like` or `ilike`), `value`                                                                                   |

## Example: change stock with a transaction

Use this to adjust or consume stock. `POST /stockAdjustments` does not work on OpenBoxes 0.9.7 (see [Known OpenBoxes issues](Known-OpenBoxes-issues)).

```ts
const types = (await api.generic.transactionTypes.list().getData()).objects;
const consumption = types.find((type) => type.name === "Consumption");
const inventory = (await api.generic.inventories.list().getData()).objects.find(
  (inv) => inv.warehouse?.id === depotId,
);
if (!consumption || !inventory)
  throw new Error("No Consumption type, or no inventory for the depot");

await api.generic.transactions
  .create({
    transactionType: { id: consumption.id },
    inventory: { id: inventory.id },
    transactionDate: new Date(),
    transactionEntries: [
      {
        inventoryItem: { id: itemId },
        product: { id: productId },
        quantity: 2,
      },
    ],
  })
  .getData();
```

## Notes

- The transaction type sets the direction: `CREDIT` adds stock, `DEBIT` removes it.
- Find the inventory of a location in `generic.inventories.list()`.
- `people.search`: `like` and `ilike` take `%` as the wildcard; `ilike` ignores case. An empty `property` or `value` rejects before the request, because OpenBoxes answers `500` for it.
