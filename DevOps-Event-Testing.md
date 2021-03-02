# Event Testing

![Event Publisher Listener](assets/devops-event-testing.png)

Events can be tested within the spring framework. The following shows a small example how to test events by both:
- validating that the desired events are published, and received by the corresponding listeners the correct amount of times
- validating the correct execution of code in the components (preprocessing in publisher, event - execution in listener)

There are three classes required:
- an Event that is published by the publisher
- a Publisher that publishes the event
- a Listener that receives the event that it listens for

## Testing Synchronous Events (Deprecated, see Testing Asynchronous Events below)

StakeholderInsertedEvent.java

```
public class StakeholderInsertedEvent extends ApplicationEvent {
    @Getter
    private Stakeholder stakeholder;

    public StakeholderInsertedEvent(Object source, Stakeholder stakeholder) {
        super(source);
        this.stakeholder = stakeholder;
    }
}
```

StakeholderInsertedEventListener.java

```
@Component
public class StakeholderInsertedEventListener implements ApplicationListener<StakeholderInsertedEvent> {
    @Autowired
    private StakeholderRepository stakeholderRepository;

    @Override
    public void onApplicationEvent(final StakeholderInsertedEvent event) {
        var stakeholder = event.getStakeholder();
        stakeholderRepository.save(stakeholder);
    }
}
```

StakeholderInsertedEventPublisher.java

```
@Component
public class StakeholderInsertedEventPublisher {
    @Autowired
    private ApplicationEventPublisher applicationEventPublisher;

    public void onStakeholderInserted(final Stakeholder stakeholder) {
        var stakeholderInsertEvent = new StakeholderInsertedEvent(this, stakeholder);
        applicationEventPublisher.publishEvent(stakeholderInsertEvent);
    }
}
```

StakeholderInsertedEventMockTest.java

```
@SpringBootTest
public class StakeholderInsertedEventMockTest {
    @Autowired
    private StakeholderInsertedEventPublisher publisher;

    @MockBean
    private StakeholderInsertedEventListener listener;

    @Test
    public void testOnApplicationEvent_PublishEvent_ReceivesPublishedEventOnce() {
        var stakeholder = getStakeholder();
        publisher.onStakeholderInserted(stakeholder);
        verify(listener, times(1)).onApplicationEvent(any(StakeholderInsertedEvent.class));
    }
}
```

The test above is validating that the published event is received once by the listener. The *verify* and *times* methods are
provided by the Mockito library.

StakeholderInsertedEventTest.java

```
@SpringBootTest
public class StakeholderInsertedEventTest {
    @Autowired
    private StakeholderRepository stakeholderRepository;

    @Autowired
    private StakeholderInsertedEventPublisher publisher;

    @Autowired
    private StakeholderInsertedEventListener listener;

    @Test
    public void testOnApplicationEvent_PublishEvent_StakeholderIdIsNotNull() {
        var stakeholder = TestDataGenerator.getStakeholder();
        publisher.onStakeholderInserted(stakeholder);
        assertThat(stakeholder.getId()).isNotNull();
    }
}
```

The test above tests whether the entity was actually inserted into the database by checking the id.

Mocked and Autowired instances of one class cannot exist within the same test class.

## Testing Asynchronous Events

Two things need to be changed in order to make the events asynchronous
- Add an asynchronous spring configuration
- Create a synchronous spring configuration in order to unit test the events synchronously

The asynchronous spring event configuration:

[Asynchronous Event Configuration](https://github.com/EVATool/evatool-backend/blob/main/src/main/java/com/evatool/global/config/AsyncConfiguration.java)

Adding an asynchronous configuration will make all events asynchronous. This is OK, becuase this is the desired behavior.

The synchronous spring event configuration:

[Synchronous Event Configuration](https://github.com/EVATool/evatool-backend/blob/main/src/main/java/com/evatool/global/config/NonAsyncConfiguration.java)

To test the events synchronously, just add *@ActiveProfiles(profiles = "non-async")* to the test class as shown here:

[Synchronous Event Tests](https://github.com/EVATool/evatool-backend/tree/main/src/test/java/com/evatool/impact/domain/event/ImpactStakeholderEventListenerTest.java)

## Testing Event Listener disjoint

If more than one team implemented a listener for an event, the other listener might cause problems when testing.
In order to not load the other listener and test only your own code you have to add the following two annotations
to the test class.

```
@EnableAutoConfiguration
@ComponentScan(basePackages = {"com.evatool.<YOUR_MODULE>", "com.evatool.global"})
```
