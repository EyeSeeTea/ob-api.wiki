# Products and packages

## Methods

| Method                                                                  | Request                               | Result                                           |
| ----------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------ |
| `products.list({ max?, offset?, q? })`                                  | `GET /products`                       | `{ objects: OBProduct[], total }`                |
| `products.availableItems({ location: { id }, product: { id: [...] } })` | `GET /products/availableItems`        | `{ objects: OBAvailableItem[] }`                 |
| `products.create(product)`                                              | `POST /products`                      | `OBCreatedProduct` (`id`, `productCode`, `name`) |
| `generic.products.get(id)`                                              | `GET /generic/product/{id}`           | `OBGenericProduct`                               |
| `generic.products.update(id, fields)`                                   | `PUT /generic/product/{id}`           | `OBGenericProduct`                               |
| `generic.products.delete(id)`                                           | `DELETE /generic/product/{id}`        | nothing                                          |
| `productPackages.create(command)`                                       | `POST /productPackages`               | `{ id }` of the **product supplier**             |
| `generic.productPackages.get(id)`                                       | `GET /generic/productPackage/{id}`    | `OBProductPackage`                               |
| `generic.productPackages.create(productPackage)`                        | `POST /generic/productPackage`        | `OBProductPackage`                               |
| `generic.productPackages.update(id, fields)`                            | `PUT /generic/productPackage/{id}`    | `OBProductPackage`                               |
| `generic.productPackages.delete(id)`                                    | `DELETE /generic/productPackage/{id}` | nothing                                          |

## Inputs

| Input                                       | Fields (`?` = optional)                                                                                                                                                                  |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| product                                     | `name`, `category` (`{ id }`), `productType` (`{ id }`, required), `productCode?` (generated when absent), `description?`, `unitOfMeasure?`, `lotAndExpiryControl?`, `active?`           |
| package (generic)                           | `product`, `uom` (`{ id }`), `quantity`, `name?`, `description?`, `gtin?`                                                                                                                |
| supplier package (`productPackages.create`) | `productSupplier`, `uom` (`{ id }`), `productPackageQuantity`, `minOrderQuantity?`, `productPackagePrice?`, `contractPricePrice?`, `contractPriceValidUntil?` (`Date`), `tieredPricing?` |

## Which one do I use?

- **Create a product:** `products.create`. **Edit or delete it:** `generic.products.update` / `delete`, because `/products` has no update or delete.
- **Add a package to a product** (for example a box of 10): `generic.productPackages.create`.
- **Add a package to a product supplier** (with a price): `productPackages.create`.

## Example

```ts
const product = await api.products
  .create({
    name: "Gloves",
    category: { id: categoryId },
    productType: { id: "DEFAULT" },
  })
  .getData();

await api.generic.products
  .update(product.id, { description: "Nitrile, size M" })
  .getData();
await api.generic.productPackages
  .create({ product: { id: product.id }, uom: { id: "BX" }, quantity: 10 })
  .getData();
```

## Notes

- `q` is a search on the name, the code and other fields. To find an exact code, filter the result.
- `availableItems` sends all product ids in 1 request. Keep the list short (for example 50 ids), so the URL stays under the server limit. Call it once for each group. An empty list sends no request and gives no items.
- `products.create` needs `productType`. A new server has `{ id: "DEFAULT" }`.
- `generic.products.get` gives `category` as a **name**, as the generic API sends it.
- An update sends only the fields that you give.
- A delete answers `500` ("existing association") while other records point to the record (a product supplier, a package). Delete those first, or unset the link (for example `defaultProductPackage` of the supplier).
- A package without a price has `productPrice: undefined`.
