List of functions provided by the library and how to use them.

* [Auth](https://github.com/PRINTR3D/formide-shared-ui/wiki/Auth)
* [Printer](https://github.com/PRINTR3D/formide-shared-ui/wiki/Printer)
* [Update](https://github.com/PRINTR3D/formide-shared-ui/wiki/Update)
* [Cloud](https://github.com/PRINTR3D/formide-shared-ui/wiki/Cloud)

Important: All these functions update the [shared variables](https://github.com/PRINTR3D/formide-shared-ui/wiki/Shared-variables), so there is no need to update them again when the the callback function is called.

For instance, `getPrinterList()` can be called to update the shared variables this way:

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

