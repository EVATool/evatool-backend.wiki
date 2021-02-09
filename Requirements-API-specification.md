Requirements API specification

The Domain requirements offer several API specification.

# POST
Create a requiment.
```
POST:[Server URL]:[Server PORT]/requirements
```

# GET
Get all requirements.
```
GET:[Server URL]:[Server PORT]/requirements
```

Get a requirement by ID.
```
GET:[Server URL]:[Server PORT]/requirements/{id}
```
Get all requirements from Analysis. This Subdomain(requirements) is not the owner of this URL.
```
GET:[Server URL]:[Server PORT]/analysis/{id}/requirements
```

But you can filter requirements by analysisId by following URL.
```
GET:[Server URL]:[Server PORT]/requirements?analysisId=[value]
```

You can filter the requirments by variant,dimension or requirementtext.
```
GET:[Server URL]:[Server PORT]/requirements?variant=[value]&dimension=[value]&requirementtext=[value]
```
# PUT
Adjust a requiment.
```
PUT:[Server URL]:[Server PORT]/requirements/{id}
```

# DELETE
Delete a requiment.
```
DELETE:[Server URL]:[Server PORT]/requirements/{id}
```




