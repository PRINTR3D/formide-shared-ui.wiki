Follow this guide step by step to get a Qt project ready for development.

### 1. Start a new Qt project
It can be any kind of project. But for most 3D printer touch screens we are developing are made with Qt 5.3, and using dimensions of 480x272 pixels.


### 2. Install formide-shared-ui library
You can easily install the production version of the library with `npm`:
```
npm install printr3d/formide-shared-ui
```

But if you want to use a specific branch, you can do it with:
```
npm install printr3d/formide-shared-ui#branch_name
```

### 3. Importing the library
To use all the functionality, the library root folder needs to be imported in Qt:
```
import "node_modules/formide-shared-ui"
```

### 4 Using functions and shared variables
To make use of all shared variables and the functions provided (for native calls), you will need to import `formide.js` in your QML file:
```
import "node_modules/formide-shared-ui/formide/formide.js" as Formide
```

### 5. Now you can build your app on top
Make sure your `main.qml` file is an instance of `FormideNativeUi`.

To start, you can create your main file as simple as the following example:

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