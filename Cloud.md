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
