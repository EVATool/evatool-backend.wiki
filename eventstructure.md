# Use Events

In order to achieve that all modules cann access the events it is necessary to store them in an extra module. The Module
is called global. Within this module there is a package event which should be the place to store all events from all
domains.

Each domain must have a package within the event package.

## using the Events in the different domain modules

To access the defined events a dependency need to be added to the pom file:

````
<dependency>
    <groupId>com.evatool</groupId>
    <artifactId>global</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <scope>compile</scope>
</dependency>

````
After the dependency has been added the module can use the defined events. 
