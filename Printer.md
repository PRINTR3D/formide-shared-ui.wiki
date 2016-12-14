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
