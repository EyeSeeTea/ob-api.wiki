# ob-api endpoints

`@eyeseetea/ob-api` is the TypeScript client for the OpenBoxes REST API. This wiki tells you which method to use for each task, what it sends to OpenBoxes, and what it returns.

> **Source of truth:** the code (`src/api/`) and the specs (`openspec/specs/`). This wiki follows them. When they differ, the code is correct; report the difference.
> Checked against OpenBoxes **0.9.7**. Last update: 2026-11-19 (`feature/typed-endpoints`, PR #2).

## 1. Set up the client

```ts
import { OBApi } from "@eyeseetea/ob-api";

const api = new OBApi({
  baseUrl: "https://ob.example.org",
  auth: {
    username: process.env.OB_USERNAME ?? "",
    password: process.env.OB_PASSWORD ?? "",
  },
  locationId: "8a8a9e96…", // the session location; most writes need it
});

const { objects, total } = await api.products.list({ max: 50 }).getData();
```

- Each method returns a `CancelableResponse`. Call `getData()` for the result, or `cancel()` to stop the request.
- The client logs in on the first request, and logs in again after a `401`.
- **Set `locationId`.** OpenBoxes gives permissions per location. Without a session location, most writes answer `403` or `400`.

## 2. Find the method for your task

| I want to…                              | Use                                                 | Page                                                         |
| --------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| List or search products                 | `products.list({ q })`                              | [Products and packages](Products-and-packages)               |
| See the stock of products at a location | `products.availableItems(…)`                        | [Products and packages](Products-and-packages)               |
| Create, edit or delete a product        | `products.create`, `generic.products.update/delete` | [Products and packages](Products-and-packages)               |
| Add a package (box of 10) to a product  | `generic.productPackages.create`                    | [Products and packages](Products-and-packages)               |
| List, create or edit locations          | `locations.*`                                       | [Locations and categories](Locations-and-categories)         |
| Manage product categories               | `categories.*`                                      | [Locations and categories](Locations-and-categories)         |
| Find inbound or outbound shipments      | `stockMovements.list(…)`                            | [Stock movements and receipts](Stock-movements-and-receipts) |
| Create a stock request or a shipment    | `stockMovements.create` → `updateItems` → …         | [Stock movements and receipts](Stock-movements-and-receipts) |
| Receive a shipment                      | `partialReceipts.get` → `savePending` → `complete`  | [Stock movements and receipts](Stock-movements-and-receipts) |
| Move stock between bins at one location | `stockTransfers.*`                                  | [Stock transfers](Stock-transfers)                           |
| Change stock (adjust, consume)          | `generic.transactions.create`                       | [Transactions and people](Transactions-and-people)           |
| Find a person by email                  | `generic.people.search`                             | [Transactions and people](Transactions-and-people)           |
| Create or read purchase orders          | `generic.orders.create`, `purchaseOrders.*`         | [Purchase orders](Purchase-orders)                           |
| Call an endpoint that has no method     | `request` or `requestUntyped`                       | [Low-level requests](Low-level-requests)                     |
| Change the session location             | `chooseLocation(locationId)`                        | [Low-level requests](Low-level-requests)                     |

## 3. Rules that apply to every method

1. **1 method = 1 request.** A workflow (create, add items, dispatch) is a sequence of calls that you write.
2. **OpenBoxes names and structure.** Inputs and results use the OpenBoxes field names. References are `{ id }` objects: `product: { id: "p1" }`.
3. **Only mechanical changes** to what OpenBoxes sends:
   - A dotted key becomes a nested object: `"product.id"` → `product: { id }`.
   - `null` and `""` become `undefined`.
   - A list becomes `{ objects }`, or `{ objects, total }` when OpenBoxes sends a total. `total` counts all matches; `objects` is 1 page.
4. **Dates.** A `Date` input is sent in the format that the endpoint needs (`MM/dd/yyyy` or `MM/dd/yyyy HH:mm Z`, in UTC). Dates in results are the strings that OpenBoxes sends, without conversion.
5. **Checked results.** When OpenBoxes sends a wrong or missing field, the request rejects with an `HttpError` that names the endpoint and the field. Extra fields are ignored.
6. **Errors.** An error status rejects with an `HttpError`. `error.response.status` and `error.response.data` have the OpenBoxes answer.
7. **"nothing"** in the tables means that the method resolves with `undefined`.
8. **`api.generic`** holds the resources that go through the OpenBoxes generic API (`/generic/{resource}`). See [Low-level requests](Low-level-requests).

## 4. Pages

- [Stock movements and receipts](Stock-movements-and-receipts)
- [Stock transfers](Stock-transfers)
- [Products and packages](Products-and-packages)
- [Locations and categories](Locations-and-categories)
- [Purchase orders](Purchase-orders)
- [Transactions and people](Transactions-and-people)
- [Low-level requests](Low-level-requests)
- [Known OpenBoxes issues](Known-OpenBoxes-issues)
- [Update this wiki](Update-this-wiki)
