Requirements API specification

The Domain requirements offer several API specification.


# POST
Create a requirement.
JSON-Body to creat a requirement

    {
        "projectID": "78cdc623-13ef-4a10-bbc1-42f1836c2980", //ID from analysis
        "requirementTitle": "RE01", //GUI ID which will show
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
        "rootEntityId": "ac4b56cd-a1ee-414e-a706-851d3833a94e",
        "projectID": "0c1311ac-c476-42c8-8a15-3d6d45c01255",
        "requirementTitle": "RE01",
        "requirementDescription": "Documentation for the Software",
        "values": [
            {
                "entityId": "1644890f-21c1-41b0-895d-de5cc44bfb55",
                "valueTitle": "Privat",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/values/1644890f-21c1-41b0-895d-de5cc44bfb55"
                    }
                ]
            }
        ],
        "variantsTitle": {
            "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5": {
                "entityId": "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5",
                "variantsTitle": "Office",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/variants/e259c865-ecc8-4dc8-8e0b-8b52a598d2f5"
                    }
                ]
            },
            "7123ec15-d911-4277-9cd0-016162e6ab29": {
                "entityId": "7123ec15-d911-4277-9cd0-016162e6ab29",
                "variantsTitle": "Home-Office",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/variants/7123ec15-d911-4277-9cd0-016162e6ab29"
                    }
                ]
            }
        },
        "requirementImpactPoints": {
            "e43eeda7-de05-40e0-ada1-367591b615fb": {
                "entityId": "e43eeda7-de05-40e0-ada1-367591b615fb",
                "impactDescription": "IM01",
                "points": 1.0,
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/impact/e43eeda7-de05-40e0-ada1-367591b615fb"
                    }
                ]
            }
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/ac4b56cd-a1ee-414e-a706-851d3833a94e"
            }
        ]
    }
```
You can filter requirements by analysisId by following URL.
GET:[Server URL]:[Server PORT]/requirements?analysisId=[value]

    [
    {
        "rootEntityId": "ac4b56cd-a1ee-414e-a706-851d3833a94e",
        "projectID": "0c1311ac-c476-42c8-8a15-3d6d45c01255",
        "requirementTitle": "RE01",
        "requirementDescription": "Documentation for the Software",
        "values": [
            {
                "entityId": "1644890f-21c1-41b0-895d-de5cc44bfb55",
                "valueTitle": "Privat",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/values/1644890f-21c1-41b0-895d-de5cc44bfb55"
                    }
                ]
            }
        ],
        "variantsTitle": {
            "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5": {
                "entityId": "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5",
                "variantsTitle": "Office",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/variants/e259c865-ecc8-4dc8-8e0b-8b52a598d2f5"
                    }
                ]
            },
            "7123ec15-d911-4277-9cd0-016162e6ab29": {
                "entityId": "7123ec15-d911-4277-9cd0-016162e6ab29",
                "variantsTitle": "Home-Office",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/variants/7123ec15-d911-4277-9cd0-016162e6ab29"
                    }
                ]
            }
        },
        "requirementImpactPoints": {
            "e43eeda7-de05-40e0-ada1-367591b615fb": {
                "entityId": "e43eeda7-de05-40e0-ada1-367591b615fb",
                "impactDescription": "IM01",
                "points": 1.0,
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/impact/e43eeda7-de05-40e0-ada1-367591b615fb"
                    }
                ]
            }
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/ac4b56cd-a1ee-414e-a706-851d3833a94e"
            }
        ]
    },
    {
        "rootEntityId": "74c8e55e-d713-4def-9412-56dc6592d3c4",
        "projectID": "0c1311ac-c476-42c8-8a15-3d6d45c01255",
        "requirementTitle": "RE02",
        "requirementDescription": "Privacy data show encoding (not visible at home)",
        "values": [
            {
                "entityId": "1644890f-21c1-41b0-895d-de5cc44bfb55",
                "valueTitle": "Privat",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/values/1644890f-21c1-41b0-895d-de5cc44bfb55"
                    }
                ]
            }
        ],
        "variantsTitle": {
            "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5": {
                "entityId": "e259c865-ecc8-4dc8-8e0b-8b52a598d2f5",
                "variantsTitle": "Office",
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/variants/e259c865-ecc8-4dc8-8e0b-8b52a598d2f5"
                    }
                ]
            }
        },
        "requirementImpactPoints": {
            "e43eeda7-de05-40e0-ada1-367591b615fb": {
                "entityId": "e43eeda7-de05-40e0-ada1-367591b615fb",
                "impactDescription": "IM01",
                "points": 1.0,
                "links": [
                    {
                        "rel": "self",
                        "href": "http://localhost:8080/impact/e43eeda7-de05-40e0-ada1-367591b615fb"
                    }
                ]
            }
        },
        "links": [
            {
                "rel": "self",
                "href": "http://localhost:8080/requirements/74c8e55e-d713-4def-9412-56dc6592d3c4"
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




