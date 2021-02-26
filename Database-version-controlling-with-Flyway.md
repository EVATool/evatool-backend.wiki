# Database version controlling with Flyway

This page explains how to set up and run a database migration using Flyway.


## pom.xml
In the root Pom.xml (evatool-backend/pom.xml) the dependencies should be added.
```
    ...
        <dependency>
	    <groupId>org.springframework.boot</groupId>
	        <artifactId>spring-boot-starter-data-jpa</artifactId>
	    </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>
    ...
```


# Connect the application with Database and Flyway.
In order for the application to know to which database server connection must be made, properties must be defined in the application.properties. There are two ways to set these properties.

- The first option is that the properties are defined in the application.properties of the root module (evatoolapp/src/main/resources/application.properties). 
- The second possibility is to read the properties programmatically from an authorized file. You can read more about this option [here](https://github.com/EVATool/evatool-backend/wiki/Keycloak-Identity-and-Access-Management#secure-keycloak-properties).

### application.properties 

```
## Spring DATASOURCE (DataSourceAutoConfiguration & DataSourceProperties)
spring.datasource.url = jdbc:mysql://localhost:3306/[DATABASENAME]?useSSL=false&serverTimezone=UTC
spring.datasource.username = [USERNAME]
spring.datasource.password = [PASSWORD]

## Hibernate Properties
# The SQL dialect makes Hibernate generate better SQL for the chosen database
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5InnoDBDialect

## This is important
# Hibernate ddl auto (create, create-drop, validate, update)
#spring.jpa.hibernate.ddl-auto = validate
spring.flyway.baseline-on-migrate=true
spring.flyway.out-of-order=true
```

# Setup Entity

With the help of annotation it is possible to map entity to a database table.
We use the table annotation for this purpose. In our example, the table name is named. 

Annotation: ``` @Table(name ='USERS') ```
```
@Entity
@Table(name = "USERS")
public class User {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	private String username;
	private String first_name;
	private String last_name;
	private String email;
	private String mobile;
	private String tele;

	public User(String username, String first_name, String email) {
		this.username = username;
		this.first_name = first_name;
		this.email = email;
	}

	public User() {

	}
}
```
After the properties are set and the classes are created, database migrations must be created.

The migrations must be created under ``` .\src\main\resources\db\migration ``` by default.

The file names of SQL scripts must contain a specific notation.
You can read here the meaning of the [version naming](https://flywaydb.org/documentation/concepts/migrations.html#naming). 


In our example the filename contains the first version number **1** and a describe **createTable**.
Now we can create the user table in the file using a create statement.
### V1__createTable.sql
```
CREATE TABLE USERS (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  username varchar(100) NOT NULL,
  first_name varchar(50) NOT NULL,
  last_name varchar(50) DEFAULT NULL,
  email varchar(50) NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY UK_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```


During the next migration the version number will be incremented. In the following example, another column is added:
### V2__updateTable.sql
```
ALTER TABLE REGISTRATION_USERS
ADD COLUMN mobile VARCHAR(15) AFTER last_name;
```

It is also possible to insert datas

### V3__insertData.sql
```
INSERT INTO REGISTRATION_USERS(username, first_name, last_name,email,mobile) VALUES('user1', 'user2', 'resu2','user1@gmail.com','9910121313');
INSERT INTO REGISTRATION_USERS(username, first_name, last_name,email,mobile) VALUES('user2', 'user2', 'resu2','user2@gmail.com','9910121313');
```

# Developing with feature branches
To avoid problems with a database versioning with multiple branches, there are two possibilities.

## Possibility 1: Add a timestamp to the versioning number.

Example for our project:
V<span style="color:#ffb42b">3</span>.<span style="color:#2b76ff">13</span>.<span style="color:#6cbd1f">145</span> .<span style="color:#b42bff">2020.07.08.11.10</span> __<span style="color:#2bffcf">fix_column_lengths</span>.sql

- <span style="color:#ffb42b">The first digits (3) means the major release.</span> 
- <span style="color:#2b76ff">The second digits (13) means minor changes.</span> 
- <span style="color:#6cbd1f">The third digits (145) means the patches or mere bug fixes.</span> 
- <span style="color:#b42bff">The further digits are part of the timestamp. Format: Year.Month.Day.Hour.Minute.</span> 
- <span style="color:#2bffcf">At the end of the description a comment of the version is needed.</span>

You can read here the meaning of the [version naming](https://flywaydb.org/documentation/concepts/migrations.html#naming). 
Only numeric characters are allowed: Only 0..9 and . are allowed.


"This will prevent version number conflicts from happening (I’m assuming including hours and minutes suffices for this) but creates another problem: versions will not be guaranteed to be merged back to master in order.

That means that Flyway could run against a database to apply a migration like above, but then in a later release finds that there’s now a new migration 2017.7.6.12.12 that hasn’t been applied yet but has a version that’s lower than the latest migration that has been applied already.

By default Flyway will consider this an error and your migration will fail. However, you can simply tell Flyway that this is all expected and that it should simply execute all migrations that haven’t been applied yet by setting its **outOfOrder** property to true."

Source: [Come Fly With Me: Flyway usage patterns part I](https://blog.trifork.com/2018/08/17/come-fly-with-me-flyway-usage-patterns-part-i/)

## Possibility 2: Add a team number to the versioning number.
Each team has a fixed version number.

```
Impact: 1
Analysis: 2
Requirements: 3
Variants: 4
```

Example for our project:
V<span style="color:#ffb42b">3</span>.<span style="color:#2b76ff">13</span>.<span style="color:#6cbd1f">145</span> .<span style="color:#b42bff">[Team number]</span> __<span style="color:#2bffcf">fix_column_lengths</span>.sql

- <span style="color:#ffb42b">The first digits (3) means the major release.</span> 
- <span style="color:#2b76ff">The second digits (13) means minor changes.</span> 
- <span style="color:#6cbd1f">The third digits (145) means the patches or mere bug fixes.</span> 
- <span style="color:#b42bff">The other digits are part of the team number.</span> 
- <span style="color:#2bffcf">At the end of the description a comment of the version is needed.</span>
