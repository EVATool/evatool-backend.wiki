# Impact API Specification

## Rest API

### URI scheme
```
[HTTP Method] : [Server URL] : [Server PORT] / api / [DOMAIN] / [...]
```
---
### GET

**Read all impacts**
```  
GET:[Server URL]:[Server PORT]/api/impact/impacts
```
* Request: *empty*
* Response: *list of Impact-DTO's*


**Read impact by ID**
```  
GET:[Server URL]:[Server PORT]/api/impact/impacts/{id}
```
* Request: *String id*
* Response: *Impact-DTO*


**Read all dimensions**
```  
GET:[Server URL]:[Server PORT]/api/impact/dimensions
```
* Request: *empty*
* Response: *list of Dimension-DTO's*


**Read dimension by ID**
```  
GET:[Server URL]:[Server PORT]/api/impact/dimensions/{id}
```
* Request: *String id*
* Response: *Dimension-DTO*


**Read all stakeholders**
```  
GET:[Server URL]:[Server PORT]/api/impact/stakeholders
```
* Request: *empty*
* Response: *list of Stakeholder-DTO's*

---
### POST

**Create a new impact**
```  
POST:[Server URL]:[Server PORT]/api/impact/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*


**Create a new dimension**
```  
POST:[Server URL]:[Server PORT]/api/impact/dimensions
```
* Request: *Dimension-DTO*
* Response: *Dimension-DTO*

---
### PUT

**Update an impact** (? - create)
```  
PUT:[Server URL]:[Server PORT]/api/impact/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*


**Update a dimension**
```  
PUT:[Server URL]:[Server PORT]/api/impact/dimensions
```
* Request: *Dimension-DTO*
* Response: *Dimension-DTO*

---
### DELETE

**Delete impact by ID**
```  
DELETE:[Server URL]:[Server PORT]/api/impact/impacts/{id}
```
* Request: *String id*
* Response: *empty*


**Delete dimension by ID**
```  
DELETE:[Server URL]:[Server PORT]/api/impact/dimensions/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### Impact-DTO

Attributes:
- String id (UUID)
- StakeholderDto stakeholder // (is nested DTO in someway bad?)
- DimensionDto dimension
- double value
- String description

### Dimension-DTO

Attributes:
- String id (UUID)
- String name
- String type
- String description

### Stakeholder-DTO

Attributes:
- String id (UUID)
- String name

