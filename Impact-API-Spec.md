# Impact API Specification

## REST API

## GET

### Read all impacts
```  
GET:[Server URL]:[Server PORT]/impacts
```
* Request: *empty*
* Response: *list of Impact-DTO's*


### Read impact by ID
```  
GET:[Server URL]:[Server PORT]/impacts/{id}
```
* Request: *String id*
* Response: *Impact-DTO*


### Read all dimensions
```  
GET:[Server URL]:[Server PORT]/dimensions
```
* Request: *empty*
* Response: *list of Dimension-DTO's*

### Read dimensions by Type (Economic, Social) (to be implemented)
```  
GET:[Server URL]:[Server PORT]/dimensions?type=[type]
```
* Request: *String type* (String? int? enum-value?)
* Response: *list of Dimension-DTO's*


### Read dimension by ID
```  
GET:[Server URL]:[Server PORT]/dimensions/{id}
```
* Request: *String id*
* Response: *Dimension-DTO*


### Read all stakeholders (OBSOLET)
```  
GET:[Server URL]:[Server PORT]/api/impact/stakeholders
```
* Request: *empty*
* Response: *list of Stakeholder-DTO's*


## POST

### Create a new impact
```  
POST:[Server URL]:[Server PORT]/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*


### Create a new dimension
```  
POST:[Server URL]:[Server PORT]/dimensions
```
* Request: *Dimension-DTO*
* Response: *Dimension-DTO*


## PUT

### Update* an impact (? - create)
```  
PUT:[Server URL]:[Server PORT]/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*

// do we need? `/{id}`\
// do we use HATEOAS (self) somehow?

### Update a dimension
```  
PUT:[Server URL]:[Server PORT]/dimensions
```
* Request: *Dimension-DTO*
* Response: *Dimension-DTO*


## DELETE

### Delete impact by ID
```  
DELETE:[Server URL]:[Server PORT]/impacts/{id}
```
* Request: *String id*
* Response: *empty*


### Delete dimension by ID
```  
DELETE:[Server URL]:[Server PORT]/dimensions/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### Impact-DTO

- String id (UUID)
- StakeholderDto stakeholder // (is nested DTO in someway bad?)
- DimensionDto dimension
- double value
- String description

### Dimension-DTO

- String id (UUID)
- String name
- String type
- String description

### Stakeholder-DTO

- String id (UUID)
- String name

