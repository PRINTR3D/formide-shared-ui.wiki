### Building

For building, the following dependences need to be installed:

```
apt-get update && apt-get install -y --no-install-recommends build-essential ca-certificates curl g++ gcc git libqt5qml5 libqt5quick5 libqt5sql5 qml-module-qt-websockets qml-module-qtquick-controls qml-module-qtquick-dialogs qml-module-qtquick-layouts qml-module-qtquick-particles2 qt5-default qtdeclarative5-dev python sqlite kinit input-calibrator xorg
```

To automate the generation of Makefiles so that only a few lines of information are needed to create each Makefile, `qmake` can be used. In the project folder, run:

```
qmake
```

After, the application can be built with:
```
make clean
make
```


### Running

After building the application, a binary is created and it can be executed selecting the correct platform.
It is recommended to use `EGLFS` to use hardware acceleration:

```
./formide-native-ui -platform EGLFS
```


### Qt Creator

Qt Creator also offers a very easy way to build/run your application for testing. Hit `CTLR + R` or `CMD + R` to build and run.
