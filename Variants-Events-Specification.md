The event specification for the subdomain ["Variant"](./Variants.md) and the ["API-Specification"](./Variant-API-Specification.md)

### **Events**

The events correspond the C(R)UD operations.  

* variant/created - A new Variant was created
* variant/updated - An exsisting Variant was updated
* variant/deleted - An exsisting Variant was deleted

Each of the Event has its own Event and EventPublisher Class. The Publisher class communicates with the Listener, where the entities should also be parsed into JSON objects.

### **JSON Object**

The entity Variant consists of two components the UUID, which is a unique identifier and the payload, which contains the actual information. The JSON body was created using the domain model.

**Variant**
```json
[
    {
        "variantId" : "UUID",
        "payload" : {
            "title" : "",
            "criterion" : "",
            "subVariant" : {
                "subvariant" : "UUID",
                "title" : "",
                "criterion" : "",
                "description" : "",
                "flagPotential" : true,
                "flagReality" : true,
                "stakeholder" : {
                "stakeholderId" : "UUID"
                },
                "analysis" : {"analysisId" : "UUID"
                },
                "requierment" : {
                    "requirementId" : "UUID",
                }
            },
            "description" : "",
            "flagPotential" : true,
            "flagReality" : true,
            "stakeholder" : {
                "stakeholderId" : "UUID"
            },
            "analysis" : [
                {"analysisId" : "UUID"},
                {"analysisId" : "UUID"}
            ],
            "requierment" : {
                "requirementId" : "UUID"
            }
        }
    }
]

```

<!---
### Variant DTO

* Variant-ID            (UUID/String) 
* Variant-Title         (String)
* Variant-Criterion     (String)
        * Variant-Subvariant    (Subvariant-List)
            * Subvariant-ID     
            * 
* Variant-Description   (String)
* Variant-Potential     (Boolean)
* Variant-Reality       (Boolean)
* Variant-Stakeholder   (Stakeholder)
    * Stakeholder-ID    (UUID/String)
--->









