# Keycloak Configuration

You can find [here](https://medium.com/devops-dudes/securing-spring-boot-rest-apis-with-keycloak-1d760b2004e) a step by step guide to configure Keycloak.

For simplification, you can use the [import file](assets/realm-export-evatool.json) to import the most important roles and clients into the Keycloak server.
The import file contains the user and admin roles.


# Steps to bind Keycloak to the Spring application.

### In the first step we add the keycloak dependency to pom.xml.

#### pom.xml
```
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
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.keycloak.bom</groupId>
            <artifactId>keycloak-adapter-bom</artifactId>
            <version>12.0.2</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
---
### In the "application.properties" properties can be set to connect the application with Keycloak.

#### application.properties

```
server.port                         = 8000

keycloak.realm                      = <REALM_NAME>
keycloak.auth-server-url            = <KEYCLOAK_SERVER_URL>/auth
keycloak.ssl-required               = external
keycloak.resource                   = <CLIENT_ID>
keycloak.credentials.secret         = <CLIENT_SECRET>
keycloak.use-resource-role-mappings = true
keycloak.bearer-only                = true
```

Required values:
- **keycloak.realm**: This tells the application which realm to use. 
- **keycloak.resource**: The ClientID is set here. 
- **keycloak.credentials.secret**: 
- **keycloak.auth-server-url**: This property allows the application to know where the authentication server is located.

## Secure Keycloak properties
To protect the keycloak.credentials.secret from public access it should be stored externally in a file. 
Using operating system permissions, it is possible to grant read access only to the specific application. This means that the client_secret can only be read by the application with a permission. 
An example is shown in the code below. This reads the text file located in the ./private/ folder and adds it to SpringApplication as DefaultProperties. The text file contains the above properties.
```
@SpringBootApplication
public class ToolApp {

    public static void main(String[] args) {

        SpringApplication springApplication = new SpringApplication(EvaToolApp.class);

        Properties properties = new Properties();
        putKeyCloakProperties(properties);
        springApplication.setDefaultProperties(properties);
        springApplication.run(args);
    }

    private static void putKeyCloakProperties(Properties properties) {

        String fileName = "./private/keycloaksecret.txt";
        StringBuilder resultStringBuilder = new StringBuilder();
        try (BufferedReader br = new BufferedReader(new FileReader(fileName, StandardCharsets.UTF_8))) {
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line.split("=")[0].trim()+""+line.split("=")[1].trim());
                properties.put(line.split("=")[0].trim(),line.split("=")[1].trim()); ;
            }
        }
        catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---
### KeycloakSecurityConfig.java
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
- configureGlobal: Registers the KeycloakAuthenticationProvider with the authentication manager.
- sessionAuthenticationStrategy: Defines the session authentication strategy.
- KeycloakConfigResolver : By Default, the Spring Security Adapter looks for a keycloak.json configuration file. You can make sure it looks at the configuration provided by the Spring Boot Adapter by adding this bean
- EnableGlobalMethodSecurity: The jsr250Enabled property allows us to use the @RoleAllowed annotation. We’ll explore more about this annotation in the next section.

Soruce: [Securing Spring Boot REST APIs with Keycloak](https://medium.com/devops-dudes/securing-spring-boot-rest-apis-with-keycloak-1d760b2004e)

### How to handle Keycloak in development mode
The easy way is to comment out the annotation **@EnableGlobalMethodSecurity(jsr250Enabled = true)** it is located in the class KeycloakSecurityConfig.java.

---
### ExampleController.java

A specific annotation must be added to the controller methods. This allows you to define which roles have access to the methods of the API.
```
@RolesAllowed("<ROLENAME1>,<ROLENAME2>")
```
Specifies the list of roles permitted to access method(s) in an application. The value of the RolesAllowed annotation is a list of security role names. This annotation can be specified on a class or on method(s).

Soruce: [Annotation Type RolesAllowed](https://docs.oracle.com/javaee/6/api/javax/annotation/security/RolesAllowed.html)

```
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;

import javax.annotation.security.RolesAllowed;

@RestController
@RequestMapping("/")
public class ExampleController {

    @RequestMapping(value = "/guest", method = RequestMethod.GET)
    public ResponseEntity<String> getAnonymous() {
        return ResponseEntity.ok("Hello Guest");
    }

    @RolesAllowed("user")
    @RequestMapping(value = "/user", method = RequestMethod.GET)
    public ResponseEntity<String> getUser(@RequestHeader String Authorization) {
        return ResponseEntity.ok("Hello User");
    }

    @RolesAllowed("admin")
    @RequestMapping(value = "/admin", method = RequestMethod.GET)
    public ResponseEntity<String> getAdmin(@RequestHeader String Authorization) {
        return ResponseEntity.ok("Hello Admin");
    }

    @RolesAllowed({ "admin", "user" })
    @RequestMapping(value = "/all-user", method = RequestMethod.GET)
    public ResponseEntity<String> getAllUser(@RequestHeader String Authorization) {
        return ResponseEntity.ok("Hello All User");
    }

}
```
You can find the source code in the [evatool-poc repository](https://github.com/EVATool/evatool-poc/tree/main/keycloakspring).


# Access API
To access specific methods of the API, the user must first request an access token. For this, the user needs the username and the personal password.

The post (request) must look like this:
### Request access_token
```
curl --location --request POST 'http://localhost:8080/auth/realms/{realmName}/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Cookie: JSESSIONID=19FAEB2E6429D573693F28E3CCC76F78.desktop-krgfq7k; JSESSIONID=AA04CBA1EC227B087D49F86FE214E15A' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'client_id=<client_id>' \
--data-urlencode 'client_secret=<client_secret>' \
--data-urlencode 'username=<USERNAME>' \
--data-urlencode 'password=<PASSWORD>'
```


The response from Keycloak comes back as a Json. The Json contains access and meta information. 
### Response access_token
```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICI5anlrWDU1NWs3ZmlsbnRUOFc3QktmMUdoTHhROUZXcTZtM2FIRTBIWkxrIn0.eyJleHAiOjE2MTI0NjU0NDEsImlhdCI6MTYxMjQ2NTE0MSwianRpIjoiOWVjZDc1ZmUtZThiMy00YTg4LThkZjktNjVhN2ZmNWNjOGM4IiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJhY2NvdW50Iiwic3ViIjoiN2IwMGUxYzctYjFlYi00ZmUwLTg2N2EtNjAwY2YwOWZmMzBjIiwidHlwIjoiQmVhcmVyIiwiYXpwIjoic3ByaW5nYm9vdC1taWNyb3NlcnZpY2UiLCJzZXNzaW9uX3N0YXRlIjoiM2EyNzlhNGEtMzk1Yi00N2ZlLTk2MGYtZDhmYjFhNmYzMWQwIiwiYWNyIjoiMSIsInJlYWxtX2FjY2VzcyI6eyJyb2xlcyI6WyJvZmZsaW5lX2FjY2VzcyIsInVtYV9hdXRob3JpemF0aW9uIiwiYXBwLXVzZXIiXX0sInJlc291cmNlX2FjY2VzcyI6eyJzcHJpbmdib290LW1pY3Jvc2VydmljZSI6eyJyb2xlcyI6WyJ1c2VyIl19LCJhY2NvdW50Ijp7InJvbGVzIjpbIm1hbmFnZS1hY2NvdW50IiwibWFuYWdlLWFjY291bnQtbGlua3MiLCJ2aWV3LXByb2ZpbGUiXX19LCJzY29wZSI6InByb2ZpbGUgZW1haWwiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwicHJlZmVycmVkX3VzZXJuYW1lIjoiZW1wbG95ZWUxIn0.Wdbtn5iWfUipPFOYMrXO_EUWZV-1bP8lFYMo9jtpBUmnbQ9gqpu9WYelsGuxhdFVunsXocZVMl-IDMbc3Vwv7kw2rz84vHnvxJCKPLsRr-ChWvZYzO7kJpRcchPqNhz5PpGnU9baViMu5DFuYMIhRT8M8gDTSwPGOcCx4XJ8kbitlGX1axtxHk4nu0ANPhz3mYlJ1RzE_2Uxm3-yLNCjvL4txtQbq7S2u6kNQ5moJsgoCWHWw9QFR26_GLBlX2K-XCXBUNza2-d5l63KNaAEyfhFY--pfCrWeDuRCKT_z43r1BYsaS36m5Hel8qJY9FrwQKd7Xu8DTUiV7H7U0lr2g",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJjNWI1YmE4ZS0yMjg1LTQwYTAtYjY3Yy1hNzEzMjhlNTMzYjQifQ.eyJleHAiOjE2MTI0NjY5NDEsImlhdCI6MTYxMjQ2NTE0MSwianRpIjoiZmQxNWY5M2EtYjk2ZC00YWUzLWFlNmEtYTcwZGRkNWVkMjdmIiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjgwODAvYXV0aC9yZWFsbXMvRGVtby1SZWFsbSIsInN1YiI6IjdiMDBlMWM3LWIxZWItNGZlMC04NjdhLTYwMGNmMDlmZjMwYyIsInR5cCI6IlJlZnJlc2giLCJhenAiOiJzcHJpbmdib290LW1pY3Jvc2VydmljZSIsInNlc3Npb25fc3RhdGUiOiIzYTI3OWE0YS0zOTViLTQ3ZmUtOTYwZi1kOGZiMWE2ZjMxZDAiLCJzY29wZSI6InByb2ZpbGUgZW1haWwifQ.jP2GXGJikJhL-SMqQ7vbtb1mpSvBDkAqqh0EG-0NH9E",
    "token_type": "Bearer",
    "not-before-policy": 0,
    "session_state": "3a279a4a-395b-47fe-960f-d8fb1a6f31d0",
    "scope": "profile email"
}
```

- access_token: The access_token can be used to call access-protected methods of the API.
- expires_in: Shows how long the access_token is valid. In minutes.
- refresh_token: The refresh_token can be used to request a new access_token. 
- refresh_expires_in: Shows how long the refresh_expires_in is valid. In minutes.

The access_token can now be used for authorization. The access_token must be put into the header: 'Authorization: Bearer <access_token>

#### Example API Call
```
curl --location --request GET 'http://localhost:8000/user' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICI5anlrWDU1NWs3ZmlsbnRUOFc3QktmMUdoTHhROUZXcTZtM2FIRTBIWkxrIn0.eyJleHAiOjE2MTI0NjQ0NTAsImlhdCI6MTYxMjQ2NDE1MCwianRpIjoiNjFhNTc3NjItMWM3Zi00N2YzLWFhNjMtZjdmYjNiYzdkNWVlIiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJhY2NvdW50Iiwic3ViIjoiN2IwMGUxYzctYjFlYi00ZmUwLTg2N2EtNjAwY2YwOWZmMzBjIiwidHlwIjoiQmVhcmVyIiwiYXpwIjoic3ByaW5nYm9vdC1taWNyb3NlcnZpY2UiLCJzZXNzaW9uX3N0YXRlIjoiZmZiYzdlZGEtZmQ4Zi00YzZlLTk3MGUtYzgzMDZlZGRjMzhhIiwiYWNyIjoiMSIsInJlYWxtX2FjY2VzcyI6eyJyb2xlcyI6WyJvZmZsaW5lX2FjY2VzcyIsInVtYV9hdXRob3JpemF0aW9uIiwiYXBwLXVzZXIiXX0sInJlc291cmNlX2FjY2VzcyI6eyJzcHJpbmdib290LW1pY3Jvc2VydmljZSI6eyJyb2xlcyI6WyJ1c2VyIl19LCJhY2NvdW50Ijp7InJvbGVzIjpbIm1hbmFnZS1hY2NvdW50IiwibWFuYWdlLWFjY291bnQtbGlua3MiLCJ2aWV3LXByb2ZpbGUiXX19LCJzY29wZSI6InByb2ZpbGUgZW1haWwiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwicHJlZmVycmVkX3VzZXJuYW1lIjoiZW1wbG95ZWUxIn0.eoT8MRdWvkjtR7dIy7L4QIsdxjGIjoPfX7HXu6OTi00LveafW4gj-9NfOFsQRetto2pJdxVt2biiZ5OLQsCvSHHILayTZN2iW5hl2T_xktfWC_O_k23085QL7Z_2dYamBss3GKi_ChR6AHXVzrKBEnyf1esgbkAKz5uamQFnHK4VX1TN4fLTOSlWBqx1n62d8UvLLiQM2Z9YdfZ5-4wNOYlxOFlWow1gSvsN8F6w5SvrcZ0FQ8LWFwUAEtFh4AGIDHuxMMc4KJdeWusgkyYDfoYztTOtsN13tCqUGQEHJJD3WdhR07rYCSzgOxHmIrYhX2-WWF3V4qczLpD6vwUdYw' \
--header 'Cookie: JSESSIONID=AA04CBA1EC227B087D49F86FE214E15A'
```



### Request refresh_token

Why we have need refresh_token: It is essentially a security measure. If your app is compromised, the attacker will only have access to the short-lived access token and no way to generate a new one. Refresh tokens also expire but they are supposed to live much longer than the access token. 

Soruce: [Why do access tokens expire?](https://stackoverflow.com/questions/7030694/why-do-access-tokens-expire#:~:text=It%20is%20essentially%20a%20security,longer%20than%20the%20access%20token.)
```
curl --location --request POST 'http://localhost:8080/auth/realms/Demo-Realm/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--header 'Cookie: JSESSIONID=19FAEB2E6429D573693F28E3CCC76F78.desktop-krgfq7k; JSESSIONID=AA04CBA1EC227B087D49F86FE214E15A' \
--data-urlencode 'grant_type=refresh_token' \
--data-urlencode 'client_id=<client_id>' \
--data-urlencode 'client_secret=<client_secret>' \
--data-urlencode 'refresh_token=eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJjNWI1YmE4ZS0yMjg1LTQwYTAtYjY3Yy1hNzEzMjhlNTMzYjQifQ.eyJleHAiOjE2MTI0NjU0NDksImlhdCI6MTYxMjQ2MzY0OSwianRpIjoiYzQ4ZDg4NjItOTlhMS00N2Q3LWI4NjMtYTZjYTg2ZTk5ODZkIiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjgwODAvYXV0aC9yZWFsbXMvRGVtby1SZWFsbSIsInN1YiI6IjdiMDBlMWM3LWIxZWItNGZlMC04NjdhLTYwMGNmMDlmZjMwYyIsInR5cCI6IlJlZnJlc2giLCJhenAiOiJzcHJpbmdib290LW1pY3Jvc2VydmljZSIsInNlc3Npb25fc3RhdGUiOiJmZmJjN2VkYS1mZDhmLTRjNmUtOTcwZS1jODMwNmVkZGMzOGEiLCJzY29wZSI6InByb2ZpbGUgZW1haWwifQ.vnIL3WVvjdphS1pI_o8xdNbmQVRZ_o-YI1AghVdX8VE'
```
### Response refresh_token
We get the same response as for access_token. In the response we get new valid tokens.
```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICI5anlrWDU1NWs3ZmlsbnRUOFc3QktmMUdoTHhROUZXcTZtM2FIRTBIWkxrIn0.eyJleHAiOjE2MTI0NjcwMjAsImlhdCI6MTYxMjQ2NjcyMCwianRpIjoiYzFhZTllYTUtNGM0OS00NDYyLWJlYTQtNzc5ZDEzNjNmZDNlIiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJhY2NvdW50Iiwic3ViIjoiN2IwMGUxYzctYjFlYi00ZmUwLTg2N2EtNjAwY2YwOWZmMzBjIiwidHlwIjoiQmVhcmVyIiwiYXpwIjoic3ByaW5nYm9vdC1taWNyb3NlcnZpY2UiLCJzZXNzaW9uX3N0YXRlIjoiMWNmOTllMDItZTY2OC00ZDQzLTllYTktZWI1YjEwN2E3M2UzIiwiYWNyIjoiMSIsInJlYWxtX2FjY2VzcyI6eyJyb2xlcyI6WyJvZmZsaW5lX2FjY2VzcyIsInVtYV9hdXRob3JpemF0aW9uIiwiYXBwLXVzZXIiXX0sInJlc291cmNlX2FjY2VzcyI6eyJzcHJpbmdib290LW1pY3Jvc2VydmljZSI6eyJyb2xlcyI6WyJ1c2VyIl19LCJhY2NvdW50Ijp7InJvbGVzIjpbIm1hbmFnZS1hY2NvdW50IiwibWFuYWdlLWFjY291bnQtbGlua3MiLCJ2aWV3LXByb2ZpbGUiXX19LCJzY29wZSI6InByb2ZpbGUgZW1haWwiLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwicHJlZmVycmVkX3VzZXJuYW1lIjoiZW1wbG95ZWUxIn0.IVo7CnjJL-FfNLzJ_tAqCXT6sRoQ4jV4Vpdl7JqFtwta7azTlxeIwnU78OnTiJWKLAbZk_nu0ybX_gYKI0iGZno8dRmYka7lGgft2PzOb86BCCelMfuu7HynAakNXwVr2uCdPY7OPnVlZpe8WGvAVfVb8dZNz2GD8qFFoa16o1dy7eAKSAY5mIbiRECwb1NsxqRNaa14i7Td4_QLAvEiXriRgHy9rV8ocSdGN4Jy-N4bIfgjE690jpqvXJlkJPNPUUb3NZx3zPLcptT5qzyiVc3rk95eEvzLF1BJPcn0x26Vm-5AZfuZiyai--7oqKvL8-0DrYKs9-SHGgfDNS3z-w",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJjNWI1YmE4ZS0yMjg1LTQwYTAtYjY3Yy1hNzEzMjhlNTMzYjQifQ.eyJleHAiOjE2MTI0Njg1MjAsImlhdCI6MTYxMjQ2NjcyMCwianRpIjoiNjI5NjVlZjctMTQ2OS00MDU5LThmMmMtMGE1MTYxNTY1ZWM5IiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL2F1dGgvcmVhbG1zL0RlbW8tUmVhbG0iLCJhdWQiOiJodHRwOi8vbG9jYWxob3N0OjgwODAvYXV0aC9yZWFsbXMvRGVtby1SZWFsbSIsInN1YiI6IjdiMDBlMWM3LWIxZWItNGZlMC04NjdhLTYwMGNmMDlmZjMwYyIsInR5cCI6IlJlZnJlc2giLCJhenAiOiJzcHJpbmdib290LW1pY3Jvc2VydmljZSIsInNlc3Npb25fc3RhdGUiOiIxY2Y5OWUwMi1lNjY4LTRkNDMtOWVhOS1lYjViMTA3YTczZTMiLCJzY29wZSI6InByb2ZpbGUgZW1haWwifQ.tXFVekX46GoaTsPtrgH4EwNP6ev0H1pS-OtV8hTZbog",
    "token_type": "Bearer",
    "not-before-policy": 0,
    "session_state": "1cf99e02-e668-4d43-9ea9-eb5b107a73e3",
    "scope": "profile email"
}
```
To test this process, a Postman collection is offered [here](assets/evatool-Keycloak.postman_collection.json).