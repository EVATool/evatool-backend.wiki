# Architecture Style

The architecture style is a *Modulith* based on a Domain-Driven Design approach, as described by Dowalil (2019). 
It has four sub-domains: 
* [Analysis](./Analysis)
* [Variant](./Variants)
* [Impact](./Impact)
* [Requirement](./Requirement)

This architectural pattern means that each sub-domain ...
* maintains its own (sub-)domain model
* is responsible for a part of the API
* provides events
* maintains redundant data in case entities from other sub-domains are needed.

Nonetheless, the whole application is one big Spring application, and is deployed together. It therefore  
basically follows the *Microservices* paradigm, without the additional feature of separate deployment of the 
sub-domains (services).

## Sources

* Dowalil, H. (2019). Modulith First! Der angemessene Weg zu Microservices. Informatik Aktuell. https://www.informatik
-aktuell.de/entwicklung/methoden/modulith-first-der-angemessene-weg-zu-microservices.html
