# DB Config for two db

We have to create 2 more application.properties.
#### 1. application-dev.properties for H2
#### 2. application-prod.properties for MySQL

### application-dev.properties
```
H2 DB:
spring.datasource.url=jdbc:h2:mem:test
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

```

### application-prod.properties
```
MySQL DB:
spring.jpa.hibernate.ddl-auto=none
spring.datasource.url=jdbc:mysql://localHost/DBName
spring.datasource.username=maxMusterMann
spring.datasource.password=exampleDB
```

### application.properties
```
For real prod db:

spring.profiles.active=prod

```
or


```
For dev db:

spring.profiles.active=dev

```