# Impact API Specification

### Note
* Also, available as [swagger documentation](http://79.171.179.211:443/swagger-ui.html#!)

## REST API

## GET

### Read impact by ID
```  
GET:[Server URL]:[Server PORT]/impacts/{id}
```
* Request: *String id*
* Response: *Impact-DTO*

### Read all impacts
```  
GET:[Server URL]:[Server PORT]/impacts
```
* Request: *empty*
* Response: *list of Impact-DTO's*

### Read impacts by analysis ID
```  
GET:[Server URL]:[Server PORT]/impacts?analysisId=[id]
```
* Request: *String analysisId*
* Response: *list of Impact-DTO's*

### Read dimension by ID
```  
GET:[Server URL]:[Server PORT]/dimensions/{id}
```
* Request: *String id*
* Response: *Dimension-DTO*

### Read all dimensions
```  
GET:[Server URL]:[Server PORT]/dimensions
```
* Request: *empty*
* Response: *list of Dimension-DTO's*

### Read dimensions by Type
```  
GET:[Server URL]:[Server PORT]/dimensions?type=[type]
```
* Request: *String dimensionType* (Enum with two values: "SOCIAL" and "ECONOMIC")
* Response: *list of Dimension-DTO's*

### Read all dimension types
```  
GET:[Server URL]:[Server PORT]/dimensions/types
```
* Request: *empty*
* Response: *list of Strings*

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

### Update an impact
```  
PUT:[Server URL]:[Server PORT]/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*

// do we need? `/{id}`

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

- UUID id
- AnalysisDto analysis
- StakeholderDto stakeholder (Only the ID is evaluated)
- DimensionDto dimension (Only the ID is evaluated)
- double value (Min: `-1.0`; Max: `1.0`)
- String description

### Analysis-DTO

- UUID id

### Dimension-DTO

- UUID id
- String name
- String type
- String description

### Stakeholder-DTO

- UUID id
- String name
