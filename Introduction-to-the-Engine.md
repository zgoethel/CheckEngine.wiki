Welcome to the CheckEngine wiki!

To follow the guides presented in this wiki, it is recommended to have an installation of a Gradle-capable IDE (e.g. Eclipse or Intellij).  The easiest way to develop with this engine is to download the complete source and include it as a Gradle sub-module.  The Kotlin portions of the engine will require either IntelliJ or the Eclipse Kotlin extension (the latter of which is known to be flaky).

Please also install your preferred distribution of JDK/JRE 8.

## Starting a project
### Compatibility issues with the JRE
This engine exhibits instability under Java 11; it is recommended to compile and run it under Java 8 or OpenJDK 8.  Eclipse has configuration options to set the compiler compliance level to JavaSE-1.8.  Additionally, the Gradle configurations should set the JRE versions correctly in the IDE.

In case of stability or stuttering issues, ensure that the engine is running on Java 8.

### Main game class and booting
The game is booted by passing an instance to the `Check` class.  The engine will take care of creating graphical contexts and engine objects as appropriate for the game's main class.

After the game is booted, the engine must also [sit on the main thread](https://www.glfw.org/docs/3.3.2/intro_guide.html#thread_safety) until all contexts are closed.

Additionally, notice the initialization and update functions.  They are called at the start of the game and each time the game renders respectively.  The game main class must also provide basic profile information so that the engine can start correctly.  For a more detailed explanation about the `@EngineObject` annotated field, see that section of the wiki.

```java
public class GameMainClass implements CheckGame
{
    @EngineObject
    private FeatureSet featureSet;

    @Override
    public void initialize()
    {
        featureSet.enableDepthTest()
            .enable2DTextures()
            .enableTransparency();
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
                /* App Version: */ "Version",

                /* GL Version:  */ 33,

                /* GL Core:     */ false,
                /* GL Forward:  */ false
        );
    }
}
```