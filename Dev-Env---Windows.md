# Dev Env - Windows

These are notes from setting up a dev env for this on Windows. The basic sections are:

* Installing Dev Tools
* Downloading Libraries
* Running the Dev App

## Installing Dev Tools

Needed:

* Node.JS
* Java JDK
  * Adding `JAVA_HOME`
  * Adding Java to Path
* Android Tools Set
  * Android Tools to `%HOME%\.android\tools`
  * Adding `ANDROID_HOME`
  * Adding path items for various parts

## Downloading Libraries

```
sdkmanager "build-tools;25.0.0"
```

## Running Dev

```
cordova platform add android
cordova run android
```