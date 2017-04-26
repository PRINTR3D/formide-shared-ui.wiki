Control over Client information and registration(pair) with Formide account

#### Get registration token
Get registration token to pair a device with a Formide Account

```
Formide.system().getRegistrationCode(function(err,response){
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


#### Info
Get Client information

```
Formide.system().info(function(err,response){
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