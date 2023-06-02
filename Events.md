Events are meant to make communitating through classes easier.

We use the [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern) meaning you listen when an event is called.

[Learn about events here (Event Wikipedia)](https://en.wikipedia.org/wiki/Event_(computing))

# Listening to events

## Implementing Listener

To start listen to events you need to implementing the Listener interface

```java
import com.compvisia.coconut.Event.Listener;

public class Example implements Listener {

}
```

## Adding the Listener

Now add your Listener class to a new EventExecutor.

```java
import com.compvisia.coconut.Event.Listener;

public class Example implements Listener {

    public Example() {
        EventExecutor executor = new EventExecutor();

        executor.addListener(this);
    }

}
```

## Listen to an event

After this you can listen to events by calling a method starting with "on" (i.e. onError is called when an error event occures).<br>
In the parameters there should be a parameter that ends with "Event" (i.e. ErrorEvent is the class used for error events), Everything that ends in Event is an Event.

```java
public class Example implements Listener {

    public Example() {
        EventExecutor executor = new EventExecutor();

        executor.addListener(this);
    }

    // Is called when an error event occures.
    public void onError(ErrorEvent e) {
        // Do something
    }
}
```

# Calling new events

To call an event start by creating a new EventExecutor, add some listeners and create a new Event object.

```java
import com.compvisia.coconut.Event.EventExecutor;

public class Example {

    public void example() {
        EventExecutor executor = new EventExecutor();

        // Add listeners if they haven't been added

        e.callEvent(new ErrorEvent("Test Error")); // Now we are calling a new ErrorEvent with the error string "Test Error"
    }
}
```

# Custom Events

## Creating a custom listener

Create a new interface and extend Listener and create a default method with an empty body.

```java
import com.compvisia.coconut.Event.Listener;

public interface TestListener extends Listener {
    default void onTest(TestEvent e) {}
}

```

## Creating a custom event

Create a new class and extend Event. Now you will have a method called "execute".

```java
import com.compvisia.coconut.Event.Event;

public class TestEvent extends Event {

    @Override
    public void execute() throws Exception {
        
    }
}
```

Then get all the listeners by calling EventExecutor.getListeners().<br>
Now loop through every listener and cast it to your Listener.
Then call your custom method and pass through your event.

```java
import com.compvisia.coconut.Event.Event;
import com.compvisia.coconut.Event.EventExecutor;

public class TestEvent extends Event {

    @Override
    public void execute() throws Exception {
        EventExecutor.getListeners().forEach(l -> ((TestListener) l).onTest(this));
    }
}
```

## Calling custom Event

To call a custom event start by creating a new EventExecutor, add some listeners and create a new custom Event object.

```java
import com.compvisia.coconut.Event.EventExecutor;

public class Example {

    public void example() {
        EventExecutor executor = new EventExecutor();

        // Add listeners if they haven't been added

        e.callEvent(new TestEvent());
    }
}
```

# Current list of Events

## ErrorEvent
- Called when an error occures.
- Parameters: String message
- Methods:
  - `public String getMessage() { return message; }`

## ExceptionEvent
- Called when an exception occures.
- Parameters: Exception e
- Methods:
  - `public Exception getException() { return e; }`

# Default Listener

If you do not want to implement all the default events, we have a class that can handle the events. Just make a `new DefaultListener()`.<br>
You can enable and disable all or some of the events. All of them will be enabled by default.

```java
DefaultListener.isListening = false; // Disables all listeners

DefaultListener.onError = false;     // Disables all ErrorEvents
DefaultListener.onException = false; // Disables all ExceptionEvents
DefaultListener.onWarning = false;   // Disables all WarningsEvents
```