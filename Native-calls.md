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

#### Home
```
Formide.printer(usb_port).home();
```

#### Home Axis
```
Formide.printer(usb_port).homeAxis(axis);
```

#### Jog
```
Formide.printer(usb_port).jog(axis,dist);
```

#### Set Extruder Temperature
```
Formide.printer(usb_port).setExtruderTemperature(extruder, temperature);
```

#### Set Bed Temperature
```
Formide.printer(usb_port).setBedTemperature(temperature);
```

#### Gcode
```
Formide.printer(usb_port).gcode(gcode);
```

#### Tune
```
Formide.printer(usb_port).tune(gcode);
```

#### Get queue
```
Formide.printer(usb_port).getQueue(callback);
```

#### Add custom gcode to print jobs
- gcodefileId: File Id.
- addToQueueToo: Boolean. Add to queue after adding file to print jobs.
- directPrint: Boolean. Print the file after adding it to queue.

```
Formide.printer(usb_port).addCustomGcodeToPrintJobs(gcodefileId, addToQueueToo, directPrint, callback);
```

#### Add to Queue
- printJobId: Print job Id.
- directPrint: Boolean. Print the file after adding it to queue.

```
Formide.printer(usb_port).addToQueue(printJobId, directPrint, callback);
```

#### Print file from file system
```
Formide.printer(usb_port).printFileFromFileSystem(filePath, callback);
```

#### Start (PRINT)
```
Formide.printer(usb_port).start(queueId, callback);
```

#### Pause
``` 
Formide.printer(usb_port).pause();
```

#### Resume
```
Formide.printer(usb_port).resume();
```

#### Stop
```
Formide.printer(usb_port).stop();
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

## Slicer
Implements functions to use Katana.

#### Slice
Slice an object with the integrated slicer of The Element. Select model file, slice profile, material and printer.

- modelfile: file id.
- sliceprofile: slice profile id.
- material: material id.
- printer: printer id.

```
Formide.slicer().slice(modelfile, sliceprofile, material, printer, callback);
```

## Update
Get the current version number of `formide-client`, and also the ability to check and perform software updates.

#### Check for updates
```
Formide.update().checkUpdate(callback);
```

#### Status
Check the status of the previous update attempt

```
Formide.update().status(callback);
```

#### Update
Performs Element update
```
Formide.update().updateElement(callback);
```

#### Current version
Get current formide-client version
```
Formide.update().current(callback);
```


## Wi-Fi
Control the Wi-Fi, get a list of networks, connect to any of them, and generate codes to register a device in your Formide account.


#### Get Registration Code
Get a 5 digit code to register your device in the Formide cloud
```
Formide.wifi().getRegistrationCode(callback);
```

#### Check connection
Check if the device is connected to the Internet and its IP address
```
Formide.wifi().checkConnection(callback);
```

#### Get single network
Get the SSID of the network which the device is connected to.
```
Formide.wifi().getSingleNetwork(callback);
```

#### Get Wi-Fi list
```
Formide.wifi().getList(callback);
```

#### Wi-Fi reset
```
Formide.wifi().reset(callback);
```

#### Connect to Wi-Fi
```
Formide.wifi().connect(ssid,password,callback);
```
