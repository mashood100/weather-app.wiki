# Welcome to the weather-app wiki!

## App architecture 
The App build by using the MVC pattern.

![](https://www.cybermedian.com/wp-content/uploads/2022/02/img_6212df40ef951.png) 



### Model
The model component stores data and its related logic. It represents data that is being transferred between controller components or any other related business logic. For example, a Controller object will retrieve the customer info from the database. It manipulates data and sends back to the database or uses it to render the same data.

### View
A View is that part of the application that represents the presentation of data.

### Controller
The Controller is the part of the application that handles the user interaction. The controller interprets the user's mouse and keyboard inputs, informing the model and the view to change as appropriate.



## Local Database Class and methods

You can find the file in 
  lib/data/local_databse.dart

Class method and use 
The variable act as a flag to check if the data is available or not in our local file storage
```dart
bool isForcasteAvailable;
bool isWeatherAvailable
```
Save data from the API in the Local Database
```dart
  saveAppData()
```

load  **forecast ** data from the local database.
```dart
getForcastFromStorage()

```

load  **Weather** data from the local database.
```dart
getWeatherDataFromStorage()

```

The Function will run a loop and save each city's data into our local database so we can use it later if the internet got disconnected 
```dart
_saveAllForcastData()
_saveAllWeatherData()
```

## Tour Class 

```dart
Tour ()
```
Tour Class contains the blueprint of our app data. The class has all the required fields for our city


# Modules
In this folder, we have all our App modules and their separate logic

## Current Weather
This module contains the logic and UI of the city's Current Weather 

### Model
 The model is an auto-generated  boilerplate code by using the plugin [Json to Dart](https://plugins.jetbrains.com/plugin/12562-jsontodart-json-to-dart-)
 
```dart
CurrentWeatherModel (){}

```

### Controller
 The controller inheritance the properties of GetxServices and contain 2 methods
 
```dart
class CurrentWeatherController extends GetxService 

```
the function checks if the internet connection is available the fetch data from the API If not then load data from the local storage

```dart
weatherData();
```

the function Fetch live data from the API and also updates the Local database
```dart
getCityDataFromAPI();
```



## SevenDay Forecast

This module contains the logic and UI of the city's Weather Forecast


### Model
 The model is an auto-generated  boilerplate code by using the plugin [Json to Dart](https://plugins.jetbrains.com/plugin/12562-jsontodart-json-to-dart-)
 
```dart
SevenDayForcastModel(){}

```

### Controller
 The controller inheritance the properties of GetxServices and contain 2 methods
 
```dart
class SevenDayForcasteService extends GetxService

```

the function checks if the internet connection is available the fetch data from the API If not then load data from the local storage

```dart
forCasteData();
```

the function Fetch live data from the API and also updates the Local database
```dart
getForcastFromAPI();
```



