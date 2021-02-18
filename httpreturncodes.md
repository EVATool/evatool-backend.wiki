# Conventions for REST return codes and error handling

## Used HTTP Codes


### Success
200 - this status code must be used on all get methods and when an object is updated or deleted

201 - this status code must be used when an object is created

### Client Errors
400 -  All errors caused by an incorrect request by the client, which are not included in 405 or 422 must return the status code 400.

405 - this status code must be return if the declared http method is wrong.

422 - This status code must be used if there is an error in the dto, or the information included in the dto is not complete.


### Server Errors
500 - all other errors return the status code 500.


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
