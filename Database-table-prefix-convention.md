To better assign database tables to modules, prefixes are set in front of the tables. Tables get the name of the dev team as Prefix:

### Analysis
```ANA_[TableName]```

### Requirements
```REQ_[TableName]```

### Variants
```VAR_[TableName]```

### Impact
```IMP_[TableName]```,


## Connect class (Entity) and database

To connect the class (Entity) and the database table, the annotation ```@Table(name = "REQ_[TableName]")``` must be added above the class. 

Example: 

```
@Entity
@Table(name = "REGISTRATION_USERS")
public class User {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	private String username;
	private String first_name;
	private String last_name;
	private String email;

	public User(String username, String first_name, String email) {
		this.username = username;
		this.first_name = first_name;
		this.email = email;
	}
}
```
