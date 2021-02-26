Requirements API specification

The Domain requirements offer several API specification.


# POST
Create a requirement.
JSON-Body to creat a requirement

    {
        "projectID": "78cdc623-13ef-4a10-bbc1-42f1836c2980", //ID from analysis
        "requirementTitle": "RE01", //GUI ID which will show
        "requirementDescription": "Description for RE01", //GUI description
        "requirementImpactPoints": { //MAP<UUID,INTEGER>
            "33c36745-cc65-4bde-a21f-952355f83de7": 1 // ID from the IMPACT and the point value
        },
        "variantsTitle": {//MAP<UUID,STRING>
            "4be715ea-459a-4a8a-9229-605b52463f3e": null, // ID from the VARIANT. The value can be null.
            "688de84d-6965-4813-9ffa-56547f7d5579": null
        }
    }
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




