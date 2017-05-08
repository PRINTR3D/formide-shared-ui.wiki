Follow this guide step by step to get a Qt project ready for development.

### 1. Start: install Formide Touch

The library can be installed with `npm` (latest stable release):
```
npm install formide-touch --save
```


### 2. Build formide-touch (interface) or just include the library in your own project

This project offers two possibilities:

- Formide Touch Library (`./lib`): Integrates with Formide Client, providing with all functionality necessary to control your 3D Printers (Cloud queue, monitoring, drivers host software, etc).
- Formide Touch Interface (`./src`): A working implementation of this library made for 3D Printers with single or dual extrusion.



#### Build Formide Touch Interface

To build Formide Touch Interface, you can follow [these steps](https://github.com/PRINTR3D/formide-shared-ui/wiki/Build-Formid-Touch-Interface). 


#### Include Formide Touch Library in your project

Custom UIs can be made including the functionality of Formide Touch, [guide here](https://github.com/PRINTR3D/formide-shared-ui/wiki/Include-Formide-Touch-Library).

