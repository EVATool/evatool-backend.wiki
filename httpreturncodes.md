# Conventions for REST return codes and error handling

## Used HTTP Codes




200
201


400 422

500


## Error Handling

It is necessary to have a complete error handling. 
Based on the decision of authentication, error handling regarding authentication is managed by keycloak.
All other possible exceptions need to be catched, and a corresponding http error code needs to be send to the client. 

