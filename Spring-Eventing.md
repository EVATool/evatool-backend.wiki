# Custom Spring Event
```
public class CustomSpringEvent extends ApplicationEvent {
    private String message;

    public CustomSpringEvent(Object source, String message) {
        super(source);
        this.message = message;
    }
    public String getMessage() {
        return message;
    }
}
```


***

# Custom Event Publisher
```
@Component
public class CustomSpringEventPublisher {
    @Autowired
    private ApplicationEventPublisher applicationEventPublisher;

    public void publishCustomEvent(final String message) {
        System.out.println("Publishing custom event: " + message);
        CustomSpringEvent customSpringEvent = new CustomSpringEvent(this, message);
        applicationEventPublisher.publishEvent(customSpringEvent);
    }
}
```
***

# Custom Event Listener
```
@Component
public class CustomSpringEventListener implements ApplicationListener<CustomSpringEvent> {
    @Override
    public void onApplicationEvent(CustomSpringEvent event) {
        System.out.println("Received event: " + event.getMessage() + "\n");

        // Deserializing Message JSON
        Gson gson = new Gson();
        DemoJSON2 receivedJSON = gson.fromJson(event.getMessage(), DemoJSON2.class);

        // Print formatted JSON
        System.out.println("Beautifying JSON...");
        System.out.println(receivedJSON.toString());
        System.out.println();
    }
}
```