# Impact Event Specification

## Events

We publish events such as:
| Entity | Create | Update | Delete |
|:-:|:-:|:-:|:-:|
| Impact | ✅ | ✅ | ✅ |

## Events payload

### Impact (JSON)

We send this object and provide the following attributes:
- String id (UUID)
- double value
- String description
- String valueEntityId (UUID)
- String stakeholderId (UUID)
- String analysisId (UUID)
- String guiID
