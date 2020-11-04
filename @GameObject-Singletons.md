Engine objects are instances of core objects which are created, updated, and managed by the game engine.  There are a few ways to access the instances, and custom engine objects can be created during game development.

## Creating new Engine Objects
Classes annotated with `@RegisterObject` will automatically be created when the game boots.  The engine will create an instance of the following class automatically (with no additional calls in the main game class):

```java
@RegisterObject
public class MyEngineObject
{
    // Values in this class will be kept in the automatically created instance.
    
    // Since this is a singleton object, any class which accesses this engine
    // object will have access to the same instance and same values.
    public String globalValue = "All classes have access to read and write to this.";
}
```

### `Initializable`
If the registered class also implements the `Initializable` interface, the engine will automatically call `initialize()` when the game boots.

Initialization will be called after the graphical context and basic functions have been initialized (so this interface can be used to set up menus and levels):

```java
@RegisterObject
public class MyEngineObject implements Initializable
{
    @Override
    public void initialize()
    {
        // Set up things here; called only once when the game is booting
    }
}
```

### `Updatable`
Similarly, classes implementing `Updatable` will be updated each engine frame.  Updates are performed after the screen buffers are cleared, before the window buffers are swapped.  This means objects can be rendered from this method, but there is little guarantee that rendering will execute in the expected order.

```java
@RegisterObject
public class MyEngineObject implements Initializable, Updatable
{
    @Override
    public void initialize()
    {
        // Set up things here; called only once when the game is booting
    }

    @Override
    public void update()
    {
        // Update/render things here; called once every frame
    }
}
```