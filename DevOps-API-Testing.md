# API Testing

![Rest API Design](assets/devops-api-testing.png)

Testing a Rest API is done in three steps:
- Test the (StakeholderRestControllerMockServiceTest) Rest Controller: Mock the service.
- Test the (StakeholderServiceImpl) Service implementation: Validate correct data and exception handling.
- Test the (StakeholderRestController) Rest Controller: Test the service and rest controller in conjunction with real uri calls.

## Testing the Rest Controller by Mocking the Service

StakeholderService.java

```
public interface StakeholderService {
    public Stakeholder getStakeholderById(String id);
    public Stakeholder insertStakeholder(Stakeholder stakeholderDto);
}
```

StakeholderRestControllerMockServiceTest.java

```
@WebMvcTest(StakeholderRestController.class)
public class StakeholderRestControllerMockServiceTest {
    @Autowired
    private MockMvc mvc;

    @MockBean
    private StakeholderRestService stakeholderRestService;

    @Test
    public void testGetStakeholderById_ExistingStakeholder_ReturnStakeholder() throws Exception {
        // given
        var stakeholder = getStakeholder();

        // when
        when(stakeholderRestService.getStakeholderById(anyString())).thenReturn(stakeholder);

        // then
        mvc.perform(get("/api/stakeholder/dummy_id")
                .contentType(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value(stakeholder.getName()));
    }

    @Test
    public void testInsertStakeholder_InsertedStakeholder_ReturnInsertedStakeholder() throws Exception {
        // given
        var stakeholder = getStakeholder();
        stakeholder.setId(UUID.randomUUID().toString());

        // when
        when(stakeholderRestService.insertStakeholder(any(Stakeholder.class))).thenReturn(stakeholder);

        // then
        mvc.perform(post("/api/stakeholder").content(new ObjectMapper().writeValueAsString(stakeholder))
                .contentType(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").exists())
                .andExpect(jsonPath("$.id").value(stakeholder.getId()))
                .andExpect(jsonPath("$.name").value(stakeholder.getName()));
    }
}
```

## Testing the Service Implementation

StakeholderServiceImpl.java

```
@Service
public class StakeholderServiceImpl implements StakeholderRestService {
    @Autowired
    private StakeholderRepository stakeholderRepository;

    @Override
    public Stakeholder getStakeholderById(String id) throws EntityNotFoundException, IdNullException {
        return stakeholderRepository.findById(id).orElse(null);
    }

    @Override
    public Stakeholder insertStakeholder(Stakeholder stakeholder) {
        return stakeholderRepository.save(stakeholder);
    }
}
```

StakeholderServiceImplTest.java

```
@SpringBootTest
public class StakeholderServiceImplTest {
    @TestConfiguration
    private static class StakeholderRestServiceImplTestContextConfiguration {
        @Bean
        public StakeholderRestService stakeholderRestService() {
            return new StakeholderRestServiceImpl();
        }
    }

    @Autowired
    private StakeholderRestService stakeholderRestService;

    @Test
    public void testGetStakeholderById_NonExistingId_ThrowEntityNotFoundException() {
        // given
        var stakeholder = getStakeholder();
        stakeholder.setId(UUID.randomUUID().toString());

        // when

        // then
        assertThatExceptionOfType(EntityNotFoundException.class).isThrownBy(() -> stakeholderRestService.getStakeholderById(stakeholder.getId()));
    }    
    
    @Test
    public void testInsertStakeholder_InsertedStakeholder_ReturnInsertedStakeholder() {
        // given
        var stakeholder = getStakeholder();

        // when
        var insertedStakeholder = stakeholderRestService.insertStakeholder(stakeholder);
        var retrievedStakeholder = stakeholderRestService.getStakeholderById(insertedStakeholder.getId());

        // then
        assertThat(retrievedStakeholder).isNotNull();
        assertThat(insertedStakeholder.getId()).isEqualTo(retrievedStakeholder.getId());
        assertThat(insertedStakeholder.getName()).isEqualTo(retrievedStakeholder.getName());
    }
}
```

## Testing the Rest Controller and the Service

StakeholderRestController.java

```
@RestController
@RequestMapping("/api")
public class StakeholderRestController {
    @Autowired
    private StakeholderRestService stakeholderRestService;

    private StakeholderMapper stakeholderMapper = new StakeholderMapper();

    @GetMapping("/stakeholder/{id}")
    public ResponseEntity<StakeholderDto> getStakeholder(@PathVariable String id) throws EntityNotFoundException, IdNullException {
        var stakeholder = stakeholderRestService.getStakeholderById(id);
        var stakeholderDto = stakeholderMapper.toDto(stakeholder);
        var responseEntity = new ResponseEntity<>(stakeholderDto, HttpStatus.OK);
        return responseEntity;
    }

    @PostMapping("/stakeholder")
    public ResponseEntity<StakeholderDto> insertStakeholder(@RequestBody StakeholderDto stakeholderDto) {
        var stakeholder = stakeholderMapper.fromDto(stakeholderDto);
        var insertedStakeholder = stakeholderRestService.insertStakeholder(stakeholder);
        var insertedStakeholderDto = stakeholderMapper.toDto(insertedStakeholder);
        var responseEntity = new ResponseEntity<>(insertedStakeholderDto, HttpStatus.CREATED);
        return responseEntity;
    }
}
```

StakeholderRestControllerTest.java

```
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.DEFINED_PORT)
public class StakeholderRestControllerTest {
    @Autowired
    private TestRestTemplate testRestTemplate;

    private StakeholderMapper stakeholderMapper = new StakeholderMapper();

    @Test
    public void testGetStakeholderById_InsertedStakeholder_ReturnStakeholder() {
        // given
        var stakeholder = getStakeholder();
        var stakeholderDto = stakeholderMapper.toDto(stakeholder);
        var httpEntity = new HttpEntity<>(stakeholderDto);
        var postResponse = testRestTemplate.postForEntity("/api/stakeholder", httpEntity, StakeholderDto.class);

        // when
        var getResponse = testRestTemplate.getForEntity(
                "/api/stakeholder/" + postResponse.getBody().getId(), StakeholderDto.class);

        // then
        assertThat(getResponse.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(getResponse.getBody().getId()).isNotNull();
        assertThat(getResponse.getBody().getId()).isEqualTo(postResponse.getBody().getId());
        assertThat(getResponse.getBody().getName()).isEqualTo(postResponse.getBody().getName());
    }
        
    @Test
    public void testInsertStakeholder_InsertStakeholder_ReturnInsertedStakeholder() {
        // given
        var stakeholder = getStakeholder();
        var stakeholderDto = stakeholderMapper.toDto(stakeholder);

        // when
        var httpEntity = new HttpEntity<>(stakeholderDto);
        var responseEntity = testRestTemplate.postForEntity("/api/stakeholder", httpEntity, StakeholderDto.class);

        // then
        assertThat(responseEntity.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(responseEntity.getBody().getId()).isNotNull();
        assertThat(responseEntity.getBody().getName()).isEqualTo(stakeholder.getName());
    }
}
```

## Other classes

Stakeholder.java

```
@Entity(name = "STAKEHOLDER")
@Table(name = "STAKEHOLDER")
public class Stakeholder {
    @Getter
    @Setter
    @Id
    private String id;

    @Getter
    @Setter
    @Column(name = "NAME")
    private String name;

    public Stakeholder() {

    }
}
```

StakeholderRepository.java

```
@Repository
public interface StakeholderRepository extends CrudRepository<Stakeholder, String> {

    public Optional<Stakeholder> findByName(String name);

}
```

StakeholderDto.java

```
public class StakeholderDto {
    @Getter
    @Setter
    private String id;

    @Getter
    @Setter
    private String name;
}
```

StakeholderMapper.java

```
public class StakeholderMapper {
    private ModelMapper modelMapper = new ModelMapper();

    public Stakeholder fromDto(StakeholderDto stakeholderDto) {
        return modelMapper.map(stakeholderDto, Stakeholder.class);
    }

    public StakeholderDto toDto(Stakeholder stakeholder) {
        return modelMapper.map(stakeholder, StakeholderDto.class);
    }
}
```









