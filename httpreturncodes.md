# Conventions for REST return codes and error handling

## Used HTTP Codes

### Success
#### 200 - OK
this status code must be used on all get methods and when an object is updated or deleted

#### 201 - Created

this status code must be used when an object is created.


#### 204 - No Content
To avoid misunderstandings and wrong use of status codes don't use this status code.
Please use the Code 200 or 201.



### Client Errors
#### 400 - Bad Request
All errors which are not included in 403, 404, 405, 409 or 422 and are a clientside issue should return the
status code 400.

#### 403 - Forbidden
This error code is handled and thrown by Keycloak. Therefore, an implementation is not necessary.

#### 404 - Not Found
Typically, this error is thrown if a link is nor correct.
In the case the id is wrong and it doesn't exist an entity for the given id provided by
the request this error is also supposed to be thrown:

Scenario: there is only one entity with the id = 1 stored in the database and the client calls:
````
GET: /requirements/{id}

GET: /requirements/2
````

because there is no entity with the id = 2, the Server should return the code 404  not found. 


#### 405 - Method not allowed
this status code must be return if the declared http method on that URI is not allowed. For example, it should not
be allowed to delete all requirements. The following request should return the status code 405:
````
DELETE: /requirements
````
This response code does not need to be implemented, because the method delete is not defined for the endpoint
````
/requirements
````
That is why the code 405 is returned automatically.

#### 409 - Conflict

This status code  doesn't need to be considered at the moment. It might be relevant in a future version. 

#### 422 - Unprocessable Entity
This status code must be used if there is a semantic error in the input Object. This is the case if the request body contains
a syntactically correct input but the semantic is not correct. In this context the semantic is the value of the input
object.

e.g.:

expecting:
````
{
    points: double // -2 < points < 2
}

````
getting:
````
{
    points = 3.5;
}
````





## Error Handling

It is necessary to have a complete error handling. 
Based on the decision of authentication, error handling regarding authentication is managed by keycloak.
All other possible exceptions must be handled.
For doing so please use  an Exception handler class:


```
@ControllerAdvice
public class RequirementsExceptionHandler {

    ...

}

```

Within these class all exceptions can be managed:

```
 @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ErrorMessage> handleEntityNotFoundException(EntityNotFoundException exception, WebRequest webRequest) {
        var errorMessage = new ErrorMessage(exception.getMessage(), getUri(webRequest));
        return new ResponseEntity<>(errorMessage, HttpStatus.NOT_FOUND);
    }

```
