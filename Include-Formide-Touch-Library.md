### 1. Start a new project
Start a new QT Project. It is recommended to use QT 5, since it has been intensively tested.

### 2. Initialise NPM and install the library
For this step you'll need to have NPM (Node Package Manager) installed on your system. It comes out of the box with a fresh [Node.js](https://nodejs.org) install.

```
npm init
npm install --save printr3d/formide-shared-ui#development
```

### 3. Importing the components in QT
To use all the functionality, the library folder needs to be imported in your QT project:

```
import "node_modules/formide-touch/lib"
```

### 4. Include the QML functions in QT
To make use of all shared variables and the functions provided, import the file `formide.js` in the desired QML file:

```
import "node_modules/formide-touch/lib/formide/formide.js" as Formide
```

### 5. Build your app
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