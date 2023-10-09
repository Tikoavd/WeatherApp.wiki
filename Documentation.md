# Welcome to the WeatherApp documentation!

## Architecture
![CleanArchitectureLayers](https://github.com/Tikoavd/WeatherApp/assets/114668015/73950c9e-3eec-48f4-a7f5-089fa032c89c)
Following best practices for android app architecture, in WeatherApp I thought the best solution was to use the Clean Architecture.
In app was not used multi module architecture, because the app is simple, and multi module architecture would make no sense.

As shown in above image, app architecture contains 3 main layers: Data, Domain, Presentation.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/6b267d9f-b5c7-4dba-aa54-b1ea9901624a)

### Domain Layer
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/e920b17f-a1b6-4eb2-96ff-3c153f51031a)

Domain Layer is responsible for app business logic that sits between the presentation and data layers. It contains business models, repository and usecases(optional). Repository is just interface, which contains functions that needed for fetching data. Repository implementation located in Data layer and injected via DI mechanism to usecases or directly to presentation viewmodel.

Repository classes are responsible for the following tasks:

* Exposing data to the rest of the app.
* Centralizing changes to the data.
* Resolving conflicts between multiple data sources.
* Abstracting sources of data from the rest of the app.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/e0e4a321-79b7-426b-896b-d58928c0c441)

### Data Layer
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/429f8397-d5f7-4f21-8e40-1a78791befb7)

Data layer is responsible for network calls and interaction between app and DB, network or file system. In this layer we have local and/or remote data sources, which will simply fetch data from network/DB/file system and map it to domain models. Also in data layer we must have Repository implementation, that must take data sources and combine their calls.
Each data source class should have the responsibility of working with only one source of data, which can be a file, a network source, or a local database. Data source classes are the bridge between the application and the system for data operations.
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/0ae02a6f-4622-47bc-906e-eebadd1ada7b)
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/7e6141db-4e71-4615-a4b3-c192b6a6e6bb)

### Presentation Layer
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/4a701c84-dc7f-4176-abb6-42808ae5297e)

The role of the presentation layer is to display the application data on the screen. Whenever the data changes, either due to user interaction (such as pressing a button) or external input (such as a network response), the UI should update to reflect the changes.

The UI layer is made up of two things:

* UI elements that render the data on the screen.
* State holders (such as ViewModel classes) that hold data, expose it to the UI, and handle logic.

In WeatherApp for state holding used ViewModel class from android library, because presentation layer in app based on MVVM(Model-View-ViewModel), and for presenting UI used Jetpack Compose library.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/326141e6-63ee-47f7-9fef-2b4bc53a3f25)

## Libraries used
### Room
The Room persistence library provides an abstraction layer over SQLite to allow fluent database access while harnessing the full power of SQLite. In particular, Room provides the following benefits:
* Compile-time verification of SQL queries.
* Convenience annotations that minimize repetitive and error-prone boilerplate code.
* Streamlined database migration paths.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/80305484-b4de-4160-8bee-b3adbefc6e99)

### Coroutines
On Android, coroutines help to manage long-running tasks that might otherwise block the main thread and cause your app to become unresponsive. Over 50% of professional developers who use coroutines have reported seeing increased productivity.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/2d7af4e1-c4ce-497c-bee6-577a335843ba)

### Hilt
Hilt is a dependency injection library for Android that reduces the boilerplate of doing manual dependency injection in your project. Doing manual dependency injection requires you to construct every class and its dependencies by hand, and to use containers to reuse and manage dependencies.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/58575e63-71e4-4263-89e1-7b81a2b85029)

### Compose
Jetpack Compose is Android’s recommended modern toolkit for building native UI. It simplifies and accelerates UI development on Android. 

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/fb159c60-ec29-42a3-8ac4-7d1b90f53818)

### Coil
An image loading library for Android backed by Kotlin Coroutines.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/fe1aa1b6-80ef-4876-9742-f6e068abd211)

### JUnit
JUnit is library designed for testing Java based applications.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/e33a73bd-1bec-4a7a-a2c2-5181b34a0dbb)

## How to use
### Run
To launch application on your android device, please follow instruction in [Readme](https://github.com/Tikoavd/WeatherApp#readme).

### Test
To test application You must follow instruction 1-5 in [Readme](https://github.com/Tikoavd/WeatherApp#readme). After it You must find 2 directories named test and androidTest. 

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/baff6201-535e-4c5b-977e-b400a1a60763)
![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/7b631572-64d5-41f9-a5be-ea901e7f1e2f)

Test directory contains unit tests, which must run on local JVM of your PC. AndroidTest directory contains integration tests, which must run on android emulator or connected physical device. To run test just click on the green triangle on the left of class declaration.

![image](https://github.com/Tikoavd/WeatherApp/assets/114668015/6562ed74-c9a1-4584-9e24-f116f61a040d)

