# ob-api endpoints

Use this wiki to find the ob-api method for a task. Each page lists the methods, what they need, what they return, an example and the known problems.

To install and set up the client, see the [README](https://github.com/EyeSeeTea/ob-api#readme).

## Find the method for your task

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
| Receive a shipment                      | `sdk.shipments.receive(…)`                          | [SDK](SDK)                                                   |
| Receive a shipment, step by step        | `partialReceipts.get` → `savePending` → `complete`  | [Stock movements and receipts](Stock-movements-and-receipts) |
| List movements with their documents     | `sdk.stockMovements.listWithDocuments(…)`           | [SDK](SDK)                                                   |
| Move stock between bins at one location | `stockTransfers.*`                                  | [Stock transfers](Stock-transfers)                           |
| Change stock (adjust, consume)          | `generic.transactions.create`                       | [Transactions and people](Transactions-and-people)           |
| Find a person by email                  | `generic.people.search`                             | [Transactions and people](Transactions-and-people)           |
| Create or read purchase orders          | `generic.orders.create`, `purchaseOrders.*`         | [Purchase orders](Purchase-orders)                           |
| Call an endpoint that has no method     | `request` or `requestUntyped`                       | [Low-level requests](Low-level-requests)                     |
| Change the session location             | `chooseLocation(locationId)`                        | [Low-level requests](Low-level-requests)                     |
| Read the OpenBoxes version              | `sdk.serverVersion({ locationId })`                 | [SDK](SDK)                                                   |

## How to read the pages

- **1 method sends 1 request.** A task with more steps (create, add items, dispatch) is a list of calls. The pages show the order. The [SDK](SDK) runs some of these lists for you.
- **Names are the OpenBoxes names.** A link to another record is `{ id }`, for example `product: { id: "p1" }`.
- **"nothing"** means that the method gives no result, only success or an error.
- **A list** gives `{ objects }`, or `{ objects, total }` when OpenBoxes counts all matches.
- **Set the session location** (`locationId`). Without it, most changes fail with `403` or `400`.

If something fails, check [Known OpenBoxes issues](Known-OpenBoxes-issues).
