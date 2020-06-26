# Overview

Note: as of June/2020 the flutter gradle build tools still require Java 8 and will NOT work with Java 11.

Sounds contains plugins for both iOS and Android in order to implement a core features.

As such you need access to both an iOS and an Android build environment.

# Visual Code
When I'm working purely on the Dart code in Sounds I prefer to use Visual Code.

You will need to install the dart-code extension and the Flutter extension.

# Android Studio

If you need to edit debug the Java Code then Android Studio is required (Visual Code's Java dev cycle is still crap at this point).

## Install the Flutter Plugin
Open 'File | Settings'
Find the Plugins entry and the select Flutter from the Marketplace and install it.

## Import Sounds
Import `Sounds` into Android Studio using these [instructions](https://medium.com/codespace69/how-to-import-existing-flutter-project-in-android-studio-aa9d9e5c77b)

## local.properties
Check the `local.properties` file under the `sounds/android` directory.
Ensure that it has the following entries (with the paths altered according to your system).

```
flutter.buildMode=debug
flutter.versionName=1.0.0
# change this path
flutter.sdk=/home/bsutton/apps/flutter

# change this path
sdk.dir=/home/bsutton/Android/Sdk
flutter.versionCode=1
```


## Building with Android Studio
After importing `Sounds` into Android Studio you need to ensure the 'top' level 'sounds' directory is selected
in your Project view.

To build the `Sounds` Java Code:

Find the `android` directory in the `Sounds` project tree in the IDE.

Right click the `android` directory and select

`Flutter | Open Android Module in Android Studio'

Wait for Android Studio to sync the Gradle settings. This can take a while.

Once complete select

Build | Make Project

If the `Make Project` setting is still disabled then the gradle sync probably hasn't finished.






