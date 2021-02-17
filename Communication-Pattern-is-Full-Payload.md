## General Information
In eventing there are usually three ways to send the payload.

* “**Full-Payload**” - Event Carried State Transfer <br>
The whole payload of the entity is sent along, which is especially useful if the expected data throughput isn't that large.
* “**ID-Only**” - Event Notification <br>
Only an identifying feature is sent. This is well suited for systems with many events.
* “**Delta-Only**” - Event Sourcing <br>
Only the new part of the entity that is different from the current state will be sent along.

For the Project “**Full-Payload**” was chosen. The main reason behind the decision was that the current solution “[**Spring Eventing**](https://github.com/EVATool/evatool-backend/wiki/Spring-Eventing)” can’t provide the other two communication-pattern. In addition, the expected data throughput of this project isn’t extensive enough that the “Delta-Only” (Event Sourcing) pattern is needed.

## Example

This is an example JSON for the variant subdomain. It shows that the actual  information is transmitted in the payload. For the objects Stakeholder, Requierement, Analysis and Subvariant only the identifier (UUID) should be referenced in the payload.  

```json
[
    {
        "variantId" : "UUID",
        "payload" : {
            "title" : "",
            "criterion" : "",
            "subvariant" : {
                "subvariant" : "UUID"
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
