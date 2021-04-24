Analyse API specification

The domain Analyse offer several API specification.

# POST
Create a Analyse.
```
POST:[Server URL]:[Server PORT]/analysis/{analysisDTO}

{
  "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "analysisName": "TestAnalysis",
  "image": "https://img.teamfoto_d-.jpg",
  "isTemplate": true,
  "lastUpdate": "31.12.9999",
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "uniqueString": "ANA01"
}

```
Create a Stakeholder.
```
POST:[Server URL]:[Server PORT]/stakeholders/{stakeholderDTO}

{
  "analysisId": "f33c6e3a6-7894-11ea-8d71-362478955667",
  "guiId": "ST1",
  "impactList": [
    {
      "id": "string",
      "impactValue": 0
    }
  ],
  "priority": 2,
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "stakeholderLevel": "Orga",
  "stakeholderName": "Marvin"
}

```
Create a Value.
```
POST:[Server URL]:[Server PORT]//values/{valueDto}

{
  "analysis": {
    "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "analysisName": "TestAnalysis",
    "image": "https://img.teamfoto_d-.jpg",
    "isTemplate": true,
    "lastUpdate": "31.12.9999",
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "uniqueString": "ANA01"
  },
  "archived": false,
  "description": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "id": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "name": "Care",
  "type": "Social"
}

```

# GET
Get all Analysis.
```
GET:[Server URL]:[Server PORT]/analysis

{
    "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "analysisName": "TestAnalysis",
    "image": "https://img.teamfoto_d-.jpg",
    "isTemplate": true,
    "lastUpdate": "31.12.9999",
    "links": {
      "empty": true
    },
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "uniqueString": "ANA01"
  }

```
Get Analysis by id.
```
GET:[Server URL]:[Server PORT]/analysis/{id}

{
  "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "analysisName": "TestAnalysis",
  "image": "https://img.teamfoto_d-.jpg",
  "isTemplate": true,
  "lastUpdate": "31.12.9999",
  "links": {
    "empty": true
  },
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "uniqueString": "ANA01"
}

```

Get all Stakeholder.
```
GET:[Server URL]:[Server PORT]/stakeholders

{
    "analysisId": "f33c6e3a6-7894-11ea-8d71-362478955667",
    "guiId": "ST1",
    "impactList": [
      {
        "id": "string",
        "impactValue": 0
      }
    ],
    "links": {
      "empty": true
    },
    "priority": 2,
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "stakeholderLevel": "Orga",
    "stakeholderName": "Marvin"
  }

```

Get Stakeholder by id.
```
GET:[Server URL]:[Server PORT]/stakeholders/{id}

{
  "analysisId": "f33c6e3a6-7894-11ea-8d71-362478955667",
  "guiId": "ST1",
  "impactList": [
    {
      "id": "string",
      "impactValue": 0
    }
  ],
  "links": {
    "empty": true
  },
  "priority": 2,
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "stakeholderLevel": "Orga",
  "stakeholderName": "Marvin"
}

```

Get Stakeholder by Level.
```
GET:[Server URL]:[Server PORT]/stakeholders/levels
{
  "NATURAL_PERSON"
}

```

Get Stakeholder by Analysis.
```
GET:[Server URL]:[Server PORT]/stakeholders/{analysisId}

 {
    "analysisId": "f33c6e3a6-7894-11ea-8d71-362478955667",
    "guiId": "ST1",
    "impactList": [
      {
        "id": "string",
        "impactValue": 0
      }
    ],
    "links": {
      "empty": true
    },
    "priority": 2,
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "stakeholderLevel": "Orga",
    "stakeholderName": "Marvin"
  }

```

Get Values by id.
```
GET:[Server URL]:[Server PORT]/values/{id}

{
  "analysis": {
    "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "analysisName": "TestAnalysis",
    "image": "https://img.teamfoto_d-.jpg",
    "isTemplate": true,
    "lastUpdate": "31.12.9999",
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "uniqueString": "ANA01"
  },
  "archived": false,
  "description": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "id": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "links": {
    "empty": true
  },
  "name": "Care",
  "type": "Social"
}

```

Get all Values as List.
```
GET:[Server URL]:[Server PORT]/values

{
    "analysis": {
      "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
      "analysisName": "TestAnalysis",
      "image": "https://img.teamfoto_d-.jpg",
      "isTemplate": true,
      "lastUpdate": "31.12.9999",
      "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
      "uniqueString": "ANA01"
    },
    "archived": false,
    "description": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "id": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "links": {
      "empty": true
    },
    "name": "Care",
    "type": "Social"
  }

```

Get Values by type.
```
GET:[Server URL]:[Server PORT]/values/types

{
  "SOCIAL"
}

```

Get Values by Analysis.
```
GET:[Server URL]:[Server PORT]/values/{analysisId}

{
    "analysis": {
      "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
      "analysisName": "TestAnalysis",
      "image": "https://img.teamfoto_d-.jpg",
      "isTemplate": true,
      "lastUpdate": "31.12.9999",
      "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
      "uniqueString": "ANA01"
    },
    "archived": false,
    "description": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "id": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "links": {
      "empty": true
    },
    "name": "Care",
    "type": "Social"
  }


```

# PUT

Update Stakeholder by id.
```
PUT:[Server URL]:[Server PORT]/stakeholders/{id}

{
  "analysisId": "f33c6e3a6-7894-11ea-8d71-362478955667",
  "guiId": "ST1",
  "impactList": [
    {
      "id": "string",
      "impactValue": 0
    }
  ],
  "priority": 2,
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "stakeholderLevel": "Orga",
  "stakeholderName": "Marvin"
}

```

Update Analysis by id.
```
PUT:[Server URL]:[Server PORT]/analysis/{id}

{
  "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "analysisName": "TestAnalysis",
  "image": "https://img.teamfoto_d-.jpg",
  "isTemplate": true,
  "lastUpdate": "31.12.9999",
  "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "uniqueString": "ANA01"
}

```

Update Valueby with valueDto.
```
PUT:[Server URL]:[Server PORT]//values/{valueDto}

{
  "analysis": {
    "analysisDescription": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
    "analysisName": "TestAnalysis",
    "image": "https://img.teamfoto_d-.jpg",
    "isTemplate": true,
    "lastUpdate": "31.12.9999",
    "rootEntityID": "f33c6fa8-1697-11ea-8d71-362b9e155667",
    "uniqueString": "ANA01"
  },
  "archived": false,
  "description": "Lorem ipsum dolor sit amet, consectetur adipisici elit",
  "id": "f33c6fa8-1697-11ea-8d71-362b9e155667",
  "name": "Care",
  "type": "Social"
}

```

# DELETE
Delete Analysis by id.
```
DELETE:[Server URL]:[Server PORT]/analysis/{id}
```

Delete Stakeholder by id.
```
DELETE:[Server URL]:[Server PORT]/stakeholders/{id}
```

Delete Value by id.
```
DELETE:[Server URL]:[Server PORT]/values/{id}
```