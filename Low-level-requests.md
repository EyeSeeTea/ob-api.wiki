# Low-level requests

Use these when no resource method fits.

| Method                                                   | Use it for                                                                                  | Checks                                                                |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `request({ method, path, pathParams?, params?, data? })` | An endpoint of the endpoint map (`src/api/endpoints.ts`): every endpoint on the other pages | Compile time: method, path, parameters and body. Run time: the answer |
| `requestUntyped({ method, url, params?, data? })`        | Any other endpoint                                                                          | None                                                                  |
| `login(locationId?)`                                     | A new login, optionally at a location                                                       | —                                                                     |
| `chooseLocation(locationId)`                             | Change the session location (`GET /chooseLocation/{id}`)                                    | —                                                                     |
| `appContext.get()`                                       | The OpenBoxes version: `{ appVersion, buildNumber, buildDate }` (`GET /getAppContext`)      | Run time: the answer. `500` without a session location                |

## `request`: the typed endpoint map

```ts
const body = await api
  .request({
    method: "get",
    path: "/stockMovements/{id}",
    pathParams: { id: movementId },
  })
  .getData();
// body.data is the movement exactly as OpenBoxes sends it (dotted keys, null values).

api.request({ method: "get", path: "/stockMovments" }); // TypeScript error: no such endpoint
```

- The key of each endpoint is `"<method> <path>"`, for example `"put /generic/product/{id}"`.
- `request` returns the body **as OpenBoxes sends it**, without the mechanical changes of the resource methods. Use the resource methods when you can.
- A missing or empty path parameter (`""`) rejects before the request.
- Path parameters are encoded (`/` and spaces are safe).

## `requestUntyped`: any endpoint

```ts
const suppliers = await api
  .requestUntyped({
    method: "get",
    url: "/generic/productSupplier",
    params: { max: 50 },
  })
  .getData();
```

The answer is not checked. Check the fields that you read.

## The generic API (`api.generic`)

OpenBoxes has a generic API for its domain classes: `/generic/{resource}` (list, create) and `/generic/{resource}/{id}` (get, update, delete). The body binds directly onto the domain object.

- The resources that ob-api types are under `api.generic` (`products`, `productPackages`, `orders`, `transactionTypes`, `inventories`, `transactions`, `people`).
- Each one has its own path, so `request` checks its body and answer. There is no typed `"/generic/{resource}"` with a free name.
- The path uses the Grails class name with a lowercase first letter: `/generic/product`, `/generic/productSupplier`.
- For an untyped resource, use `requestUntyped` (example above).
- A resource with a dedicated API stays at the top level: `api.products.create` uses `/products`.

## Session location

- `locationId` in the options sets the session location at login.
- `chooseLocation` changes it. Later automatic logins keep it.
- A user with a role only at a location must have the session at that location to write there; otherwise OpenBoxes answers `403`.
- Some reads also need it: `GET /getAppContext` answers `500` without a session location.
