# Welcome to the weather-app wiki!

## App architecture 
The App build by using the MVC pattern.

![](https://www.cybermedian.com/wp-content/uploads/2022/02/img_6212df40ef951.png) 


### Controller
The Controller is the part of the application that handles the user interaction. The controller interprets the user's mouse and keyboard inputs, informing the model and the view to change as appropriate.

### Model
The model component stores data and its related logic. It represents data that is being transferred between controller components or any other related business logic. For example, a Controller object will retrieve the customer info from the database. It manipulates data and sends back to the database or uses it to render the same data.

### View
A View is that part of the application that represents the presentation of data.

### Controller
The Controller is the part of the application that handles the user interaction. The controller interprets the user's mouse and keyboard inputs, informing the model and the view to change as appropriate.



## main.dart File 

`
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await dotenv.load(fileName: "assets/config/.env");
  sharedPreferences = await SharedPreferences.getInstance();
  await initServices();
  await LocalStorage().saveAppData();
  runApp(const MyApp());
}


`






