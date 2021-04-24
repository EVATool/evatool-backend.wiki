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


## POST

### Create a new impact
```  
POST:[Server URL]:[Server PORT]/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*

## PUT

### Update an impact
```  
PUT:[Server URL]:[Server PORT]/impacts
```
* Request: *Impact-DTO*
* Response: *Impact-DTO*

// do we need? `/{id}`


## DELETE

### Delete impact by ID
```  
DELETE:[Server URL]:[Server PORT]/impacts/{id}
```
* Request: *String id*
* Response: *empty*

---

## DTO

### Impact-DTO

- UUID id
- String uniqueString
- AnalysisDto analysis
- StakeholderDto stakeholder (Only the ID is evaluated)
- ValueDto valueEntity (Only the ID is evaluated)
- double value (Min: `-1.0`; Max: `1.0`)
- String description

### Analysis-DTO

- UUID id
- String description

### Value-DTO

- UUID id
- String name
- String type
- String description

### Stakeholder-DTO

- UUID id
- String name
- String level
