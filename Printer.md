Control a 3D printer and access its queue.

#### List
```
Formide.printer(usb_port).list(function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```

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
Formide.printer(usb_port).gcode(gcode,function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```

#### Tune
```
Formide.printer(usb_port).tune(gcode,function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```

#### Get queue
```
Formide.printer(usb_port).getQueue((function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```

#### Print file from file system
```
Formide.printer(usb_port).printFileFromFileSystem(filePath, (function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```

#### Start (PRINT)
```
Formide.printer(usb_port).start(queueId, gcode, (function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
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