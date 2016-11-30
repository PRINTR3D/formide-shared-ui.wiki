Follow this guide step by step to get a Qt project ready for development.

## Start a new Qt project
It can be any kind of project. But for most 3D printer touch screens we are developing are made with Qt 5.3, and using dimensions of 480x272 pixels.

### 1. The `main.qml` file
The `main.qml` file is the core of your Qt app. It defines all variables necessary for running the app, such as files, printJobs, list of networks, etc.

And it implements the necessary functions for the main logic, and the calls to Formide. 

#### Structure
The main file contains main variables, functions, timers and everything you need to start building your app on top of it.

##### Main variables
This variables are the ones that store all necessary information to run the app, such as printer status, files, current print job, etc.

##### Timers
The timers are used to trigger actions after certain time, like checking the status of the Wi-Fi connection, or checking if there is a USB drive connected to the USB port.

##### Functions
The functions at the main file implement most of the logic that the app uses to connect to Formide and getting all the information such as file, print job and queue information.


##### Websocket
There is a Websocket implemented in the main that connects to Formide and receives notifications for events such as printer connected/disconnected, printer status, printer started/stopped/paused, etc.


### 2. The `formide.js` library
The `formide.js` library is an API wrapper that implements all calls that can be made to `formide-client`, and provides easy implementation, so your app can use functions after importing this library. 

#### Structure
There are different services that can be accessed with this library.

##### Auth
Implements login functionality and saves access token for all requests.

##### Printer
Implements functions to control a 3D printer and access its queue.

##### DB
Implements functions to access files, print jobs, images, materials, slice profiles and printers.

##### Slicer
Implements functions to use Katana.

##### Update
Implements functions to get the current version number of `formide-client`, and also the ability to check and perform software updates.

##### Cloud
Implement functions to control the Wi-Fi, get a list of networks, connect to any of them, and generate codes to register a device in your Formide account.



CONTINUE HERE...
## Running the API
To start the API after you've done all the installation of dependencies and preparation, just run the following command.

```
sails lift
```