# Impact Event Specification

## Events

We publish events such as:
| Entity | Create | Update | Delete |
|:-:|:-:|:-:|:-:|
| Impact | ✅ | ✅ | ✅ |
| Dimension | ✅ | ✅ | ✅ |

## Events payload

### Impact (JSON)

We send this object and provide the following attributes:
- String id (UUID)
- String stakeholderId (UUID)
- String dimensionId (UUID)
- String analysisId (UUID)
- double value
- String description

### Dimension (JSON)

We send this object and provide the following attributes:
- String id (UUID)
- String name
- String type
- String description
