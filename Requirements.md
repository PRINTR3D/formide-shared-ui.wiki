## QT
In order to build or run Formide Touch, having Qt installed in your device is necessary.

### Raspberry Pi
There are two options, using a pre-built image or installing Qt manually.

#### Pre-built image
The easiest way to start is using one of the [images](http://www.jumpnowtek.com/downloads/rpi/morty/) built for Raspberry Pi from [this project](http://www.jumpnowtek.com/rpi/Qt5-and-QML-Development-with-the-Raspberry-Pi.html). Those images have Qt5 and graphics (eglfs) included and it works out the box.

#### Installing Qt manually
Follow [this steps](https://github.com/PRINTR3D/formide-shared-ui/wiki/build-steps) to install Qt.

### MacOS
To install QT on MacOS, you can run the installer from the QT website, or install using HomeBrew:

```
brew install qt5
```

## Formide Client
Formide Touch is designed to work with the HTTP and RTM APIs of Formide Client. To get the full stack working, install Formide Client on your system using [this guide](https://github.com/PRINTR3D/formide-client-2/wiki/Installation).