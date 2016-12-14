List of functions provided by the library and how to use them.

## Auth
Login functionality and access token.

#### Login
```
Formide.auth().login(username, password, callback);
```

#### Get access token
```
Formide.auth().getAccessToken();
```

## Printer
Control a 3D printer and access its queue.

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

####
```
Formide.printer(usb_port).
```

## Database
Access files, print jobs, images, materials, slice profiles and printers and more.

#### Files
```
Formide.database().getFiles(callback);
```

#### Images
```
Formide.database().images();
```

#### Print Jobs
```
Formide.database().getPrintJobs();
```

#### Remove files
```
Formide.database().removeFile();
```

#### Remove print jobs
```
Formide.database().removePrintJob();
```

#### Remove queue items
```
Formide.database().removeQueueItem();
```

#### Get materials
```
Formide.database().materials();
```

#### Get slice profiles
```
Formide.database().sliceprofiles();
```

#### Get printers
```
Formide.database().getPrinters();
```

#### Slicer
Implements functions to use Katana.

#### Update
Get the current version number of `formide-client`, and also the ability to check and perform software updates.

#### Cloud
Control the Wi-Fi, get a list of networks, connect to any of them, and generate codes to register a device in your Formide account.