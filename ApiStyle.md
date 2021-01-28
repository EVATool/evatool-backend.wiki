# Api Style

The Decision is that Rest must be used as api style. In the following you can find a small comparison between Rest and GraphQl.


## How to get all Requirements from the Server

### With Rest:
```
@RestController
 public class RequirementsController {
       @Autowired
            private RequirementRepository requirementRepository; 
            
            @GetMapping("/requirement")
            public List<Requirement> getRequirementList() {
               return requirementRepository.findAll();     
            }
            
            @GetMapping("/requirement/{id}")
            public Optional<Requirement> getRequirementById(@PathVariable UUID id) {
               return requirementRepository.findById(id);     
            }

       }
```

### With GraphQL:
```
@Component
@RequiredArgsConstructor
public class RequirementResolver implements GraphQLQueryResolver {
    private final RequirementRepository requirementRepository;

    public Iterable<Requirement> requirements(){
        return requirementRepository.findAll();
    }
    public Optional<Requirement> requirementsByID(String id){
        return requirementRepository.findById(id);
    }


}

```
Instant of having annotations in GraphQL the Mapping is handled by a Schema file:

```

schema {
    query: Query
    mutation: Mutation
}

type Impact{
    id: ID!
    titel:String
    value:Int
}

type Variants{
    id: ID!
    titel: String
}

type Requirement{
    id: ID!
    titel: String
    variants: [Variants]
}
type Requirement_Impact {
    id: ID!
    points:Int
    requirement: Requirement
    impact: Impact
}

type Query {
    getAll: [Requirement_Impact]
    getById(id:ID): Requirement_Impact


```

## How to access on specific requirement the Api from a client:

### Rest:
```
http://localhost:8080/requirement/{id}
```

### GraphQl:
````
http://localhost:8080/graphql
````
in order to get the requirement a post request has to be made. The post body would look like:
````
{
   getAll{
    id
    points
    requirement {
      id
    }
    impact {
      id
    }
  }
}

````





Main advantage of GraphQl:

with a GraphQl query the client can request exactly that he needs.
request example 1:

````
{
   getAll{
    id
    requirement {
      id
    }
    impact {
      id
    }
  }
}

````
the answer looks like:
````
{
  "data": {
    "getAll": [
      {
        "id": "c1e07fc5-874d-4374-99b9-cd7a24c1abf5",
        "requirement": {
          "id": "4b82c8d0-81e0-4158-9614-0eaa79ebbd24"
        },
        "impact": {
          "id": "b538364f-c232-4cb1-8e16-ef36c5a2f700"
        }
      }
    ]
  }
}
````

request example 2:
````
{
   getAll{
    id
    points
    requirement {
      id
    }
    impact {
      id
      titel
    }
  }
}
````
the answer looks like:
````
{
  "data": {
    "getAll": [
      {
        "id": "c1e07fc5-874d-4374-99b9-cd7a24c1abf5",
        "points": 0,
        "requirement": {
          "id": "4b82c8d0-81e0-4158-9614-0eaa79ebbd24"
        },
        "impact": {
          "id": "b538364f-c232-4cb1-8e16-ef36c5a2f700",
          "titel": "Safty"
        }
      }
    ]
  }
}
````


### Main disadvantage of GraphQl:

The goal of the project is to have a modulith. However the main goal of GraphQl is to provide a schema over the entire Application. Therefore the use of an third party framework
would be necessary or the use of an API Gateway would be required. 
![GraphQl](assets/graphql.png)



# Decision

|                               | **Rest** | GraphQl |
|-------------------------------|------|---------|
| Usability                     |  x   |         |
| existing Documentation        |  x   |    x    |
| Standards                     |      |    x    |
| fullfill all relevant aspects |  x   |    x    |
| safty                         |  x    |    x     |
|||
|Resolution|4|4

Both api styles could be used in this case. 
Due to Experiences with Rest the decision is that **Rest** must be used. The Decision is based on the priorities of the aspects.
Usability is much more relevant for us than the standards. The example implementation of GraphQl can be found in the proof of Concept.

