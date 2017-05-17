### Building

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
./formide-touch -platform EGLFS
```


### Qt Creator

Qt Creator also offers a very easy way to build/run your application for testing. Hit `CTLR + R` or `CMD + R` to build and run.
