# Events for the Domain Requirements

The Domain Requirements offer several Events.
In specific these events correspond more or less the CRUD operations. In three cases an event is fired.
The payload corresponds the Requirement Entity which includes all necessary informations.

The Entityincludes the following informations:

* id: UUID 
* titel: String
* Description: String
* Variante: ArrayList
    * id: UUID
    * titel: String
    * description: String
* Analyse: ArrayList
   * id: UUId


The Eventnames are:
* RequirementCreatedEvent - for a new requirements
* RequirementUpdatedEvent - for an updated requirement 
* RequirementDeletedEvent - for a deleted requirement




