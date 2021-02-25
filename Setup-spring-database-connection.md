A MySQL server is required. The server can be downloaded and installed at: [https://www.mysql.com/de/](https://www.mysql.com/de/). 

To connect the application to the MySQL server the MySQL dependency is needed. These can be added in the pom.xml.
### pom.xml
```
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
</dependency>
```

Configure application.properties to connect to your database.
An example for a MySQL database:
### application.properties
```
spring.jpa.hibernate.ddl-auto=none
spring.datasource.url=jdbc:mysql://localhost:3306/database_example
spring.datasource.username=todouser
spring.datasource.password=YOUR_PASSWORD
```