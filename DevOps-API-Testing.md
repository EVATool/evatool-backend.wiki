# API Testing

![Rest API Design](assets/devops-api-testing.png)

Testing a Rest API is done in three steps:
- Test the Rest Controller: Mock the service.
- Test the Service implementation: Validate correct data and exception handling.
- Test the Rest Controller: Test the service and rest controller in conjunction with real uri calls.

## Testing the Rest Controller by Mocking the Service

The DimensionService is an interface defining all operations. An implementation is not requried for the mock tests of the rest controller,
because the service is mocked.

[DimensionService](https://github.com/EVATool/evatool-backend/blob/main/impact/src/main/java/com/evatool/impact/application/service/DimensionService.java)

The code of the rest controller is being executed by the tests.

[DimensionRestController](https://github.com/EVATool/evatool-backend/blob/main/impact/src/main/java/com/evatool/impact/application/controller/DimensionRestController.java)

The tests:

[DimensionRestControllerMockServiceTest](https://github.com/EVATool/evatool-backend/blob/main/impact/src/test/java/com/evatool/impact/application/controller/DimensionRestControllerMockServiceTest.java)

## Testing the Service Implementation

An implementation of the interface *DimensionService* is required.

[DimensionServiceImpl](https://github.com/EVATool/evatool-backend/blob/main/impact/src/main/java/com/evatool/impact/application/service/DimensionServiceImpl.java)

The tests for it:

[DimensionServiceImplTest](https://github.com/EVATool/evatool-backend/blob/main/impact/src/test/java/com/evatool/impact/application/service/DimensionServiceImplTest.java)

## Testing the Rest Controller and the Service

The tests for the rest controller are using the DimensionServiceImpl. The tests are real rest calls to a defined port in the local machine.

[DimensionRestControllerTest](https://github.com/EVATool/evatool-backend/blob/main/impact/src/test/java/com/evatool/impact/application/controller/DimensionRestControllerTest.java)
