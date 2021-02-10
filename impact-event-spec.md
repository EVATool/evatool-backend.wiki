# Impact Event Specification



| Entity | Sovereignty | Create | Update | Delete |
|:-:|:-:|:-:|:-:|:-:|
| Impact | Impact Team | Publish | Publish | Publish |
| Dimension | Impact Team | Publish | Publish | Publish |

## Impact Json

We send this object and provide the following attributes:
- String id (UUID)
- String stakeholderId (UUID)
- String dimensionId (UUID)
- double value
- String description

## Dimension Json

We send this object and provide the following attributes:
- String id (UUID)
- String name
- String type
- String description
