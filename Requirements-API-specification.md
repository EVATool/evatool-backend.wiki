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

    {
        "impactTitles": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": "Impact titel"
        },
        "rootEntityId": "2a1cb8ae-75d7-4441-aad2-080970122ef4",
        "projectID": "308a1ee6-b63f-438a-8e69-6a35a20e1b18",
        "requirementTitle": "Documentation",
        "requirementDescription": "Documentation for the Software",
        "dimensions": [
            "Privat"
        ],
        "requirementImpactPoints": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": 1
        },
        "variantsTitle": {
            "4998a813-a447-4a9f-9f08-a538e14e1eea": "Home-Office",
            "501388a3-8a4b-414c-bf5b-6bd4a29c9d0a": "Office"
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/2a1cb8ae-75d7-4441-aad2-080970122ef4"
            },
            {
                "rel": "delete",
                "href": "http://localhost:8080/requirements/2a1cb8ae-75d7-4441-aad2-080970122ef4"
            },
            {
                "rel": "update",
                "href": "http://localhost:8080/requirements"
            }
        ]
    }
```
You can filter requirements by analysisId by following URL.
GET:[Server URL]:[Server PORT]/requirements?analysisId=[value]

    [
    {
        "impactTitles": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": "Impact titel"
        },
        "rootEntityId": "2a1cb8ae-75d7-4441-aad2-080970122ef4",
        "projectID": "308a1ee6-b63f-438a-8e69-6a35a20e1b18",
        "requirementTitle": "Documentation",
        "requirementDescription": "Documentation for the Software",
        "dimensions": [
            "Privat"
        ],
        "requirementImpactPoints": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": 1
        },
        "variantsTitle": {
            "4998a813-a447-4a9f-9f08-a538e14e1eea": "Home-Office",
            "501388a3-8a4b-414c-bf5b-6bd4a29c9d0a": "Office"
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/2a1cb8ae-75d7-4441-aad2-080970122ef4"
            },
            {
                "rel": "delete",
                "href": "http://localhost:8080/requirements/2a1cb8ae-75d7-4441-aad2-080970122ef4"
            },
            {
                "rel": "update",
                "href": "http://localhost:8080/requirements"
            }
        ]
    },
    {
        "impactTitles": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": "Impact titel"
        },
        "rootEntityId": "ebcb52a0-cbb0-4853-b062-f82188d14bac",
        "projectID": "308a1ee6-b63f-438a-8e69-6a35a20e1b18",
        "requirementTitle": "Data encoding",
        "requirementDescription": "Privacy data show encoding (not visible at home)",
        "dimensions": [
            "Privat"
        ],
        "requirementImpactPoints": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": 1
        },
        "variantsTitle": {
            "4998a813-a447-4a9f-9f08-a538e14e1eea": "Home-Office",
            "501388a3-8a4b-414c-bf5b-6bd4a29c9d0a": "Office"
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/ebcb52a0-cbb0-4853-b062-f82188d14bac"
            },
            {
                "rel": "delete",
                "href": "http://localhost:8080/requirements/ebcb52a0-cbb0-4853-b062-f82188d14bac"
            },
            {
                "rel": "update",
                "href": "http://localhost:8080/requirements"
            }
        ]
    },
    {
        "impactTitles": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": "Impact titel"
        },
        "rootEntityId": "13bb391b-1c87-49da-9c13-45ab6b1ccdcc",
        "projectID": "308a1ee6-b63f-438a-8e69-6a35a20e1b18",
        "requirementTitle": "RE01",
        "requirementDescription": "Privacy data show encoding (not visible at home)",
        "dimensions": [
            "Privat"
        ],
        "requirementImpactPoints": {
            "c55d9db0-edf6-4984-b215-6d0e8ee15dbb": 1
        },
        "variantsTitle": {},
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/13bb391b-1c87-49da-9c13-45ab6b1ccdcc"
            },
            {
                "rel": "delete",
                "href": "http://localhost:8080/requirements/13bb391b-1c87-49da-9c13-45ab6b1ccdcc"
            },
            {
                "rel": "update",
                "href": "http://localhost:8080/requirements"
            }
        ]
    }
    ]
```

# PUT
Adjust a requiment.
```
PUT:[Server URL]:[Server PORT]/requirements
You must give the full object. If you only want to update one entry in the Point-Map, you must update the value and send the hole object.
If one entry is missing, the backend will think that you delete the entry.
```

# DELETE
Delete a requiment.
```
DELETE:[Server URL]:[Server PORT]/requirements/{id}
```




