Please clone this repository and navigate to the root of the project before following the next steps.

## Building
Building the example interface is a 2 step process. First we'll have to generate a Makefile using `qtmake`. To do that, run the following command in the root folder of the repository:

```
qmake
```

You'll need to have qt installed on your machine. See [here]() how to do that.

The next step is running `make` to build the application. You'll also need to clean before that:

```
make clean && make
```

## Running

### Linux (Raspberry Pi)
After building the application, a binary is created and it can be executed selecting the correct platform.
It is recommended to use `EGLFS` to use hardware acceleration:

```
./formide-shared-ui -platform EGLFS
```

### MacOS
When running `make` on MacOS, the result is a .app file that can be executed by double clicking it from your file system.
