# Events for the Domain Requirements

The Domain Requirements offer several Events.
In specific these events correspond more or less the CRUD operations. In three cases an event is fired.
The payload corresponds the DTO which shows all necessary informations.

The DTO includes the following informations:

* Requirement-GUI-ID (String)
* Requirement-Description (String)
* Variante
    * UUID
    * Text
* Impacts(Map<UUID,String>; String= Impacttitel, UUID= UUID von Impact)
    * Points for Impact (Map<UUID, Integer>; UUID of Impact, Integer = Point for Impact)

The Eventnames are:
* RequirementCreatedEvent - for a new requirements
* RequirementUpdatedEvent - for an updated requirement 
* RequirementDeletedEvent - for a deleted requirement




