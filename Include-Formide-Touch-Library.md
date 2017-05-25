

### 1 Start

Start a new Qt Project. It is recommended to use Qt 5.3, since it has been intensively tested.

### 2. Importing the library
To use all the functionality, the library folder needs to be imported in your Qt project (main file):
```
import "node_modules/formide-touch/lib"
```

### 3 Include library to use functions and shared variables
To make use of all shared variables and the functions provided (for native calls), import the file `formide.js` in the desired QML file:
```
import "node_modules/formide-touch/lib/formide/formide.js" as Formide
```

### 4. Now you can build your app on top
Make sure the file `main.qml` is an instance of `FormideTouchUI`.

Here is an example of a `main.qml` file that can be used as reference:

```
import QtQuick 2.5
import QtQuick.Window 2.2

import "node_modules/formide-touch/lib"
import "node_modules/formide-touch/lib/formide/formide.js" as Formide

FormideTouchUI {
    visible: true
    title: qsTr("Name of your Formide app!")
    id:main


    Component.onCompleted: {
        console.log("Using Formide Touch lib: "+Formide.sharedUiVersion)
    }
}

```