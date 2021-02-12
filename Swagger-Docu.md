# API documentation

Our team is using the tool Swagger. Swagger offers an library for our Spring-Boot Application. The tool automatically documentates API-endpoints. Therefore the documentation maintenance is heavly reduced. No further knowledge is needed, since the handling of tool is basic and easy.

An example of how to implement can be found in our project analysis

## First we need a configuration class

### Config-class:
```
//Enable Swagger 
@EnableSwagger2
@Configuration
public class SwaggerConfig {

    @Bean
    public Docket productApi() {
// class root
        return new Docket(DocumentationType.SWAGGER_2)
                .select().apis(RequestHandlerSelectors
                        .basePackage("com.evatool.analysis"))
                .build().apiInfo(getAPIMetaData());
    }
// API meta-data informations
    private ApiInfo getAPIMetaData() {
        ApiInfo apiMetadataInfo = new ApiInfo("EVA-tool", "The backend of the Eva-tool","1.0",
                "",
                new Contact("Stefan bente", "https://archi-lab.io/","stefan.bente@th-koeln.de"),
                "https://archi-lab.io/", "https://archi-lab.io/");
        return apiMetadataInfo;
    }

}
```
## Rest controller docu
### @API:
```
@Api(description = "API-endpoint ExampleRestController!")
public interface ExampleRestController{

// code...
   
}
oder

@Api(description = "API-endpoint ExampleRestController!")
public class ExampleRestController{

// code...
   
}

```
### @ApiOperation
```
@GetMapping("/Exaple")
@ApiOperation(value = "This method returns a list of all Example")
public List<Example> getExampleList();

```

### @ApiResponses
```
@ApiResponses(value = {@ApiResponse(code = 100, message = "100 is the MSG"),
            @ApiResponse(code = 123, message = "123 is the MSG"),
            @ApiResponse(code = 300, message = "300 is the MSG")})
    @GetMapping
    public String getExample(){
        return null;
    }

```

### @ApiModelProperty and @ApiModel
```

@ApiModel (
    value       = "Example class",
    description = "This is a sample entity from the Api package."
)
@Entity(name = "Example Table")
publi class Example {
@ApiModelProperty(
  value = "An Example",
  name = "exampleObj",
  dataType = "String",
  example = "Gustav Grün")
String exampleObj;

}
```

### @ApiParam
```
@PostRequest("/xyz")
public Example createExample(
  @ApiParam(
    name =  "example",
    type = "String",
    value = "create an example",
    example = "Gustav Grün",
    required = true)
  @RequestParam String example) {
 
    Example example = new Example(example);
    return example;
}

```