Get the current version number of `formide-client`, and also the ability to check and perform software updates.

#### Check for updates
```
Formide.update().checkUpdate((function(err,response){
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

#### Status
Check the status of the previous update attempt

```
Formide.update().status((function(err,response){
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

#### Update
Performs Element update
```
Formide.update().updateElement((function(err,response){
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

#### Current version
Get current formide-client version
```
Formide.update().current((function(err,response){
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