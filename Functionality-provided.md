The library provides with some functionality that your application needs.

#### Main variables
Shared variables used in the whole application.
This variables store all necessary information to run the app, such as printer status, files, current print job, etc.

A list with all shared variables can be found [here](https://github.com/PRINTR3D/formide-shared-ui/wiki/Shared-variables). 

#### Native calls to `formide-client`
Functions that implement the logic that the application uses to connect to Formide and retrieve information such as files, print jobs and queue items.

A list with these functions and how to implement them can be found [here](https://github.com/PRINTR3D/formide-shared-ui/wiki/Native-calls).


#### Timers
The timers are used to trigger actions after certain time, like retrieving the status of the Wi-Fi connection, or checking if there is a USB drive connected to the USB port. Also, native calls are triggered to collect information, such as files, print jobs, queue items and list of Wi-Fi networks.

#### Websocket
Websocket connection to receive and trigger events.
It connects to Formide Client's RT API and receives notifications for events such as printer connected/disconnected, printer status, printer started/stopped/paused/finished, etc.

A list with the events and how to implement them can be found [here](https://github.com/PRINTR3D/formide-shared-ui/wiki/Websocket-events).

