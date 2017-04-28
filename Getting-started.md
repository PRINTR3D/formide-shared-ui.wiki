Follow this guide step by step to get a Qt project ready for development.

### 1. Start 
Start a new Qt Project. It is recommended to use Qt 5.3, since it has been intensively tested.



### 2. Install formide-shared-ui library
The library can be installed with `npm` (latest stable release):
```
npm install printr3d/formide-shared-ui --save
```

To install a specific branch, it can be done with `npm` as well:
```
npm install printr3d/formide-shared-ui#branch_name --save
```

### 3. Importing the library
To use all the functionality, the library root folder needs to be imported in Qt:
```
import "node_modules/formide-shared-ui"
```

### 4 Using functions and shared variables
To make use of all shared variables and the functions provided (for native calls), import the file `formide.js` in the desired QML file:
```
import "node_modules/formide-shared-ui/formide/formide.js" as Formide
```

### 5. Now you can build your app on top
Make sure the file `main.qml` is an instance of `FormideNativeUi`.

Here is an example of a `main.qml` file that can be used as reference:

```
import QtQuick 2.5
import QtQuick.Window 2.2

import "node_modules/formide-shared-ui"
import "node_modules/formide-shared-ui/formide/formide.js" as Formide

FormideNativeUi {
    visible: true
    title: qsTr("Name of your Formide app!")
    id:main


    Component.onCompleted: {
        console.log("Using Formide UI library "+Formide.sharedUiVersion)
    }
}

```