# Locations and categories

## Methods

| Method                                  | Request                                   | Result                                |
| --------------------------------------- | ----------------------------------------- | ------------------------------------- |
| `locations.list({ locationTypeCode? })` | `GET /locations`                          | `{ objects: OBLocation[] }`           |
| `locations.get(id)`                     | `GET /locations/{id}`                     | `OBLocation`                          |
| `locations.create(location)`            | `POST /locations`                         | `OBLocation`                          |
| `locations.update(id, fields)`          | `POST /locations/{id}`                    | `OBLocation`                          |
| `locations.delete(id)`                  | `DELETE /locations/{id}`                  | nothing (see the notes)               |
| `locations.locationTypes()`             | `GET /locations/locationTypes`            | `{ objects: OBLocationTypeDetail[] }` |
| `categories.list()`                     | `GET /categories`                         | `{ objects: OBCategory[] }`           |
| `categories.get(id)`                    | `GET /categories/{id}`                    | `OBCategory`                          |
| `categories.create(category)`           | `POST /categories`                        | `OBCategory`                          |
| `categories.update(id, fields)`         | `PUT /categories/{id}` (query parameters) | `OBCategory`                          |
| `categories.delete(id)`                 | `DELETE /categories/{id}`                 | nothing                               |

## Inputs

| Input    | Fields (`?` = optional)                                                                                                                                                    |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| location | `name`, `locationType` (`{ id }`, from `locationTypes()`), `organization?` (required for a depot), `locationNumber?`, `parentLocation?`, `active?`, `supportedActivities?` |
| category | `name`, `description?`, `parentCategory?` (`{ id }`), `sortOrder?`                                                                                                         |

## Example: create a depot

```ts
const depotType = (await api.locations.locationTypes().getData()).objects.find(
  (type) => type.locationTypeCode === "DEPOT",
);
if (!depotType) throw new Error("The server has no DEPOT location type");

const depot = await api.locations
  .create({
    name: "North depot",
    locationType: { id: depotType.id },
    organization: { id: organizationId },
  })
  .getData();
```

## Notes

- `locations.list` returns the locations that the user can see. OpenBoxes does not page it.
- `locationTypeCode` is one of `OB_LOCATION_TYPE_CODES`. OpenBoxes answers `500` for other values.
- `locations.create` needs `organization` for most location types (for example a depot), or OpenBoxes answers `400`.
- **`locations.delete` rejects on OpenBoxes 0.9.7, but the location is deleted.** OpenBoxes answers `404` after the delete. To confirm, call `locations.get(id)`: it rejects, because OpenBoxes answers `{ data: null }`. See [Known OpenBoxes issues](Known-OpenBoxes-issues).
- `categories.update` sends the fields as query parameters, because OpenBoxes ignores the JSON body. `parentCategory` is sent as `parentCategory.id`.
- The category answers have no `{ data }` envelope; ob-api reads the category itself.
- An update sends only the fields that you give.
