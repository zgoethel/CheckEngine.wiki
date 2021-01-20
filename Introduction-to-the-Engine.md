Welcome to the CheckEngine wiki!

To follow the guides presented in this wiki, it is recommended to have an installation of a Gradle-capable IDE (e.g. Eclipse or IntelliJ).  The easiest way to develop with this engine is to download the complete source and include it as a Gradle sub-module.  The Kotlin portions of the engine will require either IntelliJ or the Eclipse Kotlin extension (the former is more reliable).

Please also install your preferred distribution of JDK/JRE 8 or above.

## Starting a project

### Main game class and booting
The game is booted by passing an instance to the `Check` class.  The engine will take care of creating graphical contexts and engine objects as appropriate for the game's main class.

After the game is booted, the engine must also [sit on the main thread](https://www.glfw.org/docs/3.3.2/intro_guide.html#thread_safety) until all contexts are closed.

Additionally, notice the initialization and update functions.  They are called at the start of the game and each time the game renders respectively.  The game main class must also provide basic profile information so that the engine can start correctly.  For a more detailed explanation about the `@EngineObject` annotated field, see that section of the wiki.

```java
public class GameMainClass implements CheckGame
{
    @Override
    public void initialize()
    {
        // Set up graphical objects
    }

    @Override
    public void update()
    {
        // Render and updates; called each frame
    }

    public static void main(String[] args)
    {
        Check.boot(new GameMainClass());

        // Required due to GLFW thread-safety limitations
        Check.infinitelyPoll();
    }

    // Required to provide basic information to start the game
    @Override
    public Profile getProfile()
    {
        return new CheckGame.Profile(
                /* App Name:    */ "Example Game",
                /* App Version: */ "Version"
        );
    }
}
```