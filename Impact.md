## Wireframe

![Wireframe](assets/impact_wireframe.png)

## Domain model

### Conceptual data model

First, with the help of the existing
[wireframes](https://lsw4em.axshare.com/#id=wvfe6y&p=website) and the
[Excel file](https://github.com/Archi-Lab/elsi-by-design-excel/),
the initial main objects of the domain and their relationships were identified.
These were the basics for creating a
[conceptual data model](https://en.wikipedia.org/wiki/Conceptual_schema).

![Conceptual data model](assets/impact_business_data_model.png)

### Logical data model

Then more details like attributes and association directions were added.
In addition, it was determined which objects represent an entity.
These were the basics for creating a
[logical data model](https://en.wikipedia.org/wiki/Logical_schema).

As development progressed, the domain was re-tailored and the following domain boundaries and team associations emerged.
The attributes and associations shown are limited to those that are also stored in the Impact module. 
The graphic shows a deviation from the initial model above, as in the course of development the dimension was renamed Value and ownership was moved from the Impact module to the Analysis module.

![Logical data model](assets/impact_logical_data_model_v5.png)

The complete context map can be found [here](./Subdomains).

**Note:**
The relationships between Analysis / Requirement and Impact have been identified,
but these are managed in other domain modules
(see [Analysis](./Analysis) and [Requirement](./DomainModelRequirements)
and [old diagram](assets/impact_logical_data_model_v2.png)).
