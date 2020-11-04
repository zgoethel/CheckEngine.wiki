Welcome to the CheckEngine wiki!

To follow the guides presented in this wiki, it is recommended to have an installation of a Gradle-capable IDE (e.g. Eclipse or Intellij).  The easiest way to develop with this engine is to download the complete source and include it as a Gradle sub-module.  The Kotlin portions of the engine will require either IntelliJ or the Eclipse Kotlin extension (the latter of which is known to be flaky).

## Starting a project
### Compatibility issues with the JRE
This engine exhibits instability under Java 11; it is recommended to compile and run it under Java 8 or OpenJDK 8.  Eclipse has configuration options to set the compiler compliance level to JavaSE-1.8.  Additionally, the Gradle configurations should set the JRE versions correctly in the IDE.

In case of stability or stuttering issues, ensure that the engine is running on Java 8.

### Main game class and booting