# Websocket event types
List of signals that Formide emits in order to handle events.

### Slicer events
- `slicerFinished`: Triggered when a slice job is finished.
- `slicerFailed`: Triggered when a slice job is failed.

### Device events
- `printerConnected`: Triggered when a printer has been connected.
- `printerDisconnected`: Triggered when a printer has been disconnected.
- `printerOnline`: Triggered when a printer has been connected and it is ready to be used.

- `printerStatus`: When a printer is online, one of these events is received every two seconds, with lots of information about the printer, and the print in progress when printing.

### Print events
- `printerStopped`: Triggered when the print has been stopped.
- `printerPaused`: Triggered when the print has been paused.
- `printerResumed`: Triggered when the print has been resumed.
- `printerStarted`: Triggered when the print has been started.

# How to implement these events
This library already handles the Websocket connection, and will emit a signal to the rest of the UI whenever one of these events is received. An example of how to implement it can be found in the next example:

`main.qml`
```
onPrinterStarted: {
        console.log("The 3D Printer started printing!")
}
```

For more information about signals and events, consult the following Qt documentation:
http://doc.qt.io/qt-5/qtqml-syntax-signals.html