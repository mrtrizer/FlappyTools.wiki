To configure steps of project building for different platform, you can change a configuration file ```flappy.json``` at the root of flappy project directory. There are global and platform- specific settings. Global settings affects to common settings, such as project name, engine path, source path etc. Platform specific settings help to configure building on different targets, iOS or Android for example. 
Global settings are placed at the root of the json tree, and specific settings are allocated to json objects with predefined names. Platform settings are also predefined and used in project generation. 
Thus, next platforms are specified:
- qt - Project for Qt5.5
- cmake - Project for CMake2.8
- android - Gradle project for Android Studio
- ios - XCode 7 project for iOS 7 and higher

