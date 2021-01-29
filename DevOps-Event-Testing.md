# Event Testing

![Event Publisher Listener](assets/devops-event-testing.png)

Events can be tested within the spring framework. The following shows a small example how to test events by both:
- validating that the desired events are published, and received by the desired listeners the correct amount of times
- validating the correct execution of code in the components (preprocessing in publisher, event - execution in listener)

There are three classes required:
- an Event that is published by the publisher
- a Publisher that publishes the event
- a Listener that receives the event that it listens for

## Testing Synchronous Events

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
- call *Thread.sleep* in the tests of the Event

The asynchronous spring configuration:

```
@Configuration
public class AsynchronousSpringEventsConfig {
    @Bean(name = "applicationEventMulticaster")
    public ApplicationEventMulticaster simpleApplicationEventMulticaster() {
        var eventMulticaster = new SimpleApplicationEventMulticaster();
        eventMulticaster.setTaskExecutor(new SimpleAsyncTaskExecutor());
        return eventMulticaster;
    }
}
```

This turns all communication to asynchronous. This is acceptable because all events will be asynchronous. If you want to temporarily
disable asynchronous events and switch back to synchronous events, just comment the *@Configuration* annotation.

A test that works for asynchronous events also works for synchronous events. This is not true vice versa. An asynchronous event test
looks like this.

```
@Test
public void testOnApplicationEvent_PublishEvent_ReceivesPublishedEventOnce() throws InterruptedException {
    var stakeholder = getStakeholder();
    publisher.onStakeholderInserted(stakeholder);
    Thread.sleep(100);
    verify(listener, times(1)).onApplicationEvent(any(StakeholderInsertedEvent.class));
}
```

The additions are the *throws InterruptedException* method signature and the call of *Thread.sleep(100);*. The time the thread 
has to sleep for the test to pass might depend on the workload of the listener.
