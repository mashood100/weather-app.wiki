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


