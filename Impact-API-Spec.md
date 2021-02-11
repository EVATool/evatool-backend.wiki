# Impact API Specification

## Entities

Three entities:
- Impact
- Dimension
- Stakeholder (owned by other Team)

## Rest API

| Entity | Get | Get All | Create | Update | Delete |
|:-:|:-:|:-:|:-:|:-:|:-:|
| *Impact* | /api/impact/impact/{id} | /api/impact/impacts | /api/impact/impact | /api/impact/impact/{id} | /api/impact/impact/{id} |
| *Dimension* | /api/impact/dimension/{id} | /api/impact/dimensions | /api/impact/dimension | /api/impact/dimension/{id} | /api/impact/dimension/{id} |
| *Stakeholder* | - | /api/impact/stakeholders | - | - | - |

## DTO

### Impact DTO

Attributes:
- String id (UUID)
- StakeholderDto stakeholder // (is nested DTO in someway bad?)
- DimensionDto dimension
- double value
- String description

### Dimension DTO

Attributes:
- String id (UUID)
- String name
- String type
- String description

### Stakeholder DTO

Attributes:
- String id (UUID)
- String name
