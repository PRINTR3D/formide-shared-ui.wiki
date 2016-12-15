List of functions provided by the library and how to use them.

* [Auth](https://github.com/PRINTR3D/formide-shared-ui/wiki/Auth)
* [Printer](https://github.com/PRINTR3D/formide-shared-ui/wiki/Printer)
* [Database](https://github.com/PRINTR3D/formide-shared-ui/wiki/Database)
* [Slicer](https://github.com/PRINTR3D/formide-shared-ui/wiki/Slicer)
* [Update](https://github.com/PRINTR3D/formide-shared-ui/wiki/Update)
* [Cloud](https://github.com/PRINTR3D/formide-shared-ui/wiki/Cloud)

Important: All these functions update the [shared variables](https://github.com/PRINTR3D/formide-shared-ui/wiki/Shared-variables), so there is no need to update them again when the the callback function is called.

For instance, `getFiles()` can be called to update the shared variables, example:

```
Formide.database().getFiles(function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            // The function takes care of updating the shared variable Formide.fileItems
            // So we do not need to update it here:
            // fileItems=response;
            console.log("Response",JSON.stringify(response))
        }
    });
```


