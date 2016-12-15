Login functionality and access token.

#### Login
```
Formide.auth().login(username, password, (function(err,response){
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

#### Get access token

Returns bearer valid for HTTP requests
```
Formide.auth().getAccessToken();
```