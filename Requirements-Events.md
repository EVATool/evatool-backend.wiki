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
    * Punkte für jedes Impact (Map<UUID, Integer>; UUID von Impact, Integer = Punkte für das Impact)

The Eventnames are:
* requirements/created - for a new requirements
* requirements/updated - for an updated requirement 
* requirements/deleted - for a deleted requirement




