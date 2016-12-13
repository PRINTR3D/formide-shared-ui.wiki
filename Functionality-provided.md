## Formide Native UI

The library provides with some functionality that your application needs.

#### Main variables
Shared variables used in the whole application.
This variables are the ones that store all necessary information to run the app, such as printer status, files, current print job, etc.

A list with all shared variables can be found here. <-- TODO: Add link

#### Native calls to `formide-client`
Functions that implement most of the logic that the app uses to connect to Formide and getting all the information such as file, print job and queue information.

A list with these functions and how to implement them can be found here. <-- TODO: Add link


#### Timers
The timers are used to trigger actions after certain time, like checking the status of the Wi-Fi connection, or checking if there is a USB drive connected to the USB port. Also, native calls are triggered to collect information, such as files, print jobs, queue items and list of Wi-Fi networks.

#### Websocket
Websocket connection to receive and trigger events.
It connects to Formide and receives notifications for events such as printer connected/disconnected, printer status, printer started/stopped/paused, etc.

A list with the events and how to implement them can be found here. <-- TODO: Add link











### OLD. TODO: REMOVE

The `formide.js` library is an API wrapper that implements all calls that can be made to `formide-client`, and provides easy implementation for your Qt app.

### Structure
There are different services that can be accessed with this library.

#### Auth
Login functionality and access token.

#### Printer
Control a 3D printer and access its queue.

#### DB
Access files, print jobs, images, materials, slice profiles and printers.

#### Slicer
Implements functions to use Katana.

#### Update
Get the current version number of `formide-client`, and also the ability to check and perform software updates.

#### Cloud
Control the Wi-Fi, get a list of networks, connect to any of them, and generate codes to register a device in your Formide account.