Follow this guide step by step to get a Qt project ready for development.

### 1. Start a new Qt project
It can be any kind of project. But for most 3D printer touch screens we are developing are made with Qt 5.3, and using dimensions of 480x272 pixels.


### 2. Copy the necessary files
Replace the `main.qml` in your file system, and copy `formide.js` which is an API wrapper for `formide-client`.


### 3. Now you can build your app on top
By having a main `StackView` in the `main.qml` page, and building all new pages on top, we make sure the `main.qml` stays the same for all different UIs, since it's the base for all of them.