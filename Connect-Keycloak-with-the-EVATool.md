To better understand how to set up Keycloak, an example of an abstract project is described on the [Keycloak Identity and Access Management](https://github.com/EVATool/evatool-backend/wiki/Keycloak-Identity-and-Access-Management) wiki page. 

To make Keycloak accessible system-wide (in multiple modules), classes and properties are created and configured in the root module (**evatoolapp**).

# pom.xml
In the root Pom.xml (evatool-backend/pom.xml) the dependencies should be added.
```
...
    <dependencies>
        ...
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-security</artifactId>
                </dependency>
                <dependency>
                <groupId>org.keycloak</groupId>
                <artifactId>keycloak-spring-boot-starter</artifactId>
                <version>12.0.2</version>
            </dependency>
        ...
    </dependencies>
...
```


# KeycloakSecurityConfig.java
Create the KeycloakSecurityConfig class under "src/main/java/com/evatool/KeycloakSecurityConfig.java".
```
@Configuration
@EnableWebSecurity
@EnableGlobalMethodSecurity(jsr250Enabled = true)
public class KeycloakSecurityConfig extends KeycloakWebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        super.configure(http);
        http.authorizeRequests().anyRequest().permitAll();
        http.csrf().disable();
    }

    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
        KeycloakAuthenticationProvider keycloakAuthenticationProvider = keycloakAuthenticationProvider();
        keycloakAuthenticationProvider.setGrantedAuthoritiesMapper(new SimpleAuthorityMapper());
        auth.authenticationProvider(keycloakAuthenticationProvider);
    }

    @Bean
    @Override
    protected SessionAuthenticationStrategy sessionAuthenticationStrategy() {
        return new RegisterSessionAuthenticationStrategy(new SessionRegistryImpl());
    }

    @Bean
    public KeycloakConfigResolver KeycloakConfigResolver() {
        return new KeycloakSpringBootConfigResolver();
    }
}
```


# Connect the application with Keycloak.
In order for the application to know to which keycloak service a connection must be made, properties must be defined in the application.properties. 
There are two ways to set these properties.


- The first option is that the properties are defined in the application.properties of the root module (evatoolapp/src/main/resources/application.properties). 
- The second possibility is to read the properties programmatically from an authorized file. You can read more about this option [here](https://github.com/EVATool/evatool-backend/wiki/Keycloak-Identity-and-Access-Management#secure-keycloak-properties).

## Add RolesAllowed annotation.
In order to assign access to authorized roles, annotations are written over the controller methods. 
In this example, the methods of the RequirementsController are only authorized for users with the User role.
```
@RestController
public class RequirementsController {

	Logger logger = LoggerFactory.getLogger(RequirementsController.class);

	@Autowired
	private RequirementRepository requirementRepository;

	@Autowired
	private RequirementGRController requirement_grController;

	@Autowired
	private RequirementDTOService dtoService;

	@Autowired
	private RequirementEventPublisher eventPublisher;

	@RolesAllowed("user")
	@GetMapping("/requirements")
	public List<RequirementDTO> getRequirementList() {
		logger.info("/requirements");
		List<Requirement> resultList = requirementRepository.findAll();
		if(resultList.size()==0){return Arrays.asList();}
		return dtoService.findAll(resultList);
	}

	@RolesAllowed("user")
	@GetMapping("/requirements/{id}")
	public Optional<Requirement> getRequirementById(@PathVariable UUID id) {
		logger.info("/requirements/[{}]",id);
		return requirementRepository.findById(id);
	}

	@RolesAllowed("user")
	@PostMapping("/requirements")
	public Requirement newRequirement(@RequestBody Requirement requirement) {
		logger.info("/requirements");
		return requirementRepository.save(requirement);
	}

	@RolesAllowed("user")
	@PutMapping("/requirements/{id}")
	public Requirement updateRequirement(@RequestBody Requirement requirement) {
		logger.info("/requirements");
		return requirementRepository.save(requirement);
	}

	@RolesAllowed("user")
	@DeleteMapping("/requirements/{id}")
	public void deleteRequirement(@PathVariable UUID id) {
		logger.info("/requirements");
		requirementRepository.deleteById(id);
	}
}
```
