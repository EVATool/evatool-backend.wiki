Analyse API specification

The domain Analyse offer several API specification.

# POST
Create a Analyse.
```
POST:[Server URL]:[Server PORT]/addAnalyse/{analysisDTO}
```
Create a Stakeholder.
```
POST:[Server URL]:[Server PORT]/addStakeholder/{stakeholderDTO}
```
Create a Value.
```
POST:[Server URL]:[Server PORT]//values/{valueDto}
```

# GET
Get all Analysis.
```
GET:[Server URL]:[Server PORT]/analysis
```
Get Analysis by id.
```
GET:[Server URL]:[Server PORT]/analysis/{id}
```

Get all Stakeholder.
```
GET:[Server URL]:[Server PORT]/stakeholder
```

Get Stakeholder by id.
```
GET:[Server URL]:[Server PORT]/stakeholder/{id}
```

Get Stakeholder by Level.
```
GET:[Server URL]:[Server PORT]/stakeholder/levels
```

Get Stakeholder by Analysis.
```
GET:[Server URL]:[Server PORT]/stakeholders/{analysisId}
```

Get Values by id.
```
GET:[Server URL]:[Server PORT]/values/{id}
```

Get all Values as List.
```
GET:[Server URL]:[Server PORT]/values
```

Get Values by type.
```
GET:[Server URL]:[Server PORT]/values/types
```

Get Values by Analysis.
```
GET:[Server URL]:[Server PORT]/values/{analysisId}
```

# PUT

Update User by id.
```
PUT:[Server URL]:[Server PORT]/user/{id}
```

Update Stakeholder by id.
```
PUT:[Server URL]:[Server PORT]/stakeholder/{id}
```

Update Analysis by id.
```
PUT:[Server URL]:[Server PORT]/analysis/{id}
```

Update Valueby with valueDto.
```
PUT:[Server URL]:[Server PORT]//values/{valueDto}
```

# DELETE
Delete Analysis by id.
```
DELETE:[Server URL]:[Server PORT]/analysis/{id}
```

Delete Stakeholder by id.
```
DELETE:[Server URL]:[Server PORT]/stakeholder/{id}
```

Delete Value by id.
```
DELETE:[Server URL]:[Server PORT]/values/{id}
```