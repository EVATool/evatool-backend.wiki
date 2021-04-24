The API-Specification for the subdomain ["Variant"](./Variants.md) and the ["Event"](./Variants-Events-Specification.md). 

This specification includes only the Entity variant. The associated http-Statuscodes for a successful and failed response are specified below.

### POST

Create a new Variant 

**Success**: 201
**Failure**: 400
``` 
POST:[Server URL]:[Server PORT]/variants 
```

### GET

Read all variants

**Success**: 200
**Failure**: 404

```  
GET:[Server URL]:[Server PORT]/variants 
```

Read all variants by Analysis Id 

**Success**: 200
**Failure**: 404

```  
GET:[Server URL]:[Server PORT]/variants?analysisId={Id}
```
Read a specific variant


**Success**: 200
**Failure**: 404

``` 
GET:[Server URL]:[Server PORT]/variants/{id} 
```



### PUT

Update a specific variant

**Success**: 200
**Failure**: 404

``` 
PUT:[Server URL]:[Server PORT]/variants
```

### DELETE

Delete a specific variant 

**Success**: 200
**Failure**: 404

``` 
DELETE:[Server URL]:[Server PORT]/variants/{id} 
```


<!---
``` 
GET:[Server URL]:[Server PORT]/variants/{id}/subvariants 

```
``` 
DELETE:[Server URL]:[Server PORT]/variants
```
--->

<!---
### Teapot

``` GET:[Server URL]:[Server PORT]/variants/teapot ```
--->




