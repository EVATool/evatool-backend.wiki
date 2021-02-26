# Location to Store Events

As in the picture below is shown, there is a package called global. Within this package a package called 'event' has been created, which contains all necessary Events.
This design structure has been chosen, due to the architecture style 'modulith'.

![Event location](assets/eventlocation.png) 

Each domain  must provide at least one package containing events. There should be a package for each  entity, which is original located in the domain. 
For example the domain Requirements provides the package 'requirements', which contains all events related to the entity requirements.

![Events of the Domain Requirements](assets/requirementsEvents.png)

In this Case an Event for Creat, Delete and Update is provided.
