This is the list of the variables that are shared for your application, and that can be accessed through the whole code.

#### General
- `sharedUiVersion`: Defines current version number of shared UI
- `printerStatus`: Information about printer status
- `flowRateValue`: Current flow rate multiplier
- `speedMultiplierValue`: current speed multiplier

#### Formide variables retrieved from database
- `printers`: Array of printers 
- `fileItems`:  Array of files
- `queueItems`: Array of queue items

#### Lock screen variables
- `isLocked`: Boolean
- `passcode`: Digits for password

#### Current print variables
- `uniquePrinter`: Printer used for slicing
- `currentQueueItemId`: Current queue item for display

#### Error Data - Error messages that will be displayed
- `usbError`
- `slicerError`
- `queueError`

#### USB Data
- `usbAvailable`: Toggle indicating if there is usb drive connected
- `driveFiles`: Array of files and dirs found
- `driveListing`: Toggle to see if content is file list or drive list
- `drivePath`: Current folder path
- `driveUnit`: Name of drive unit

#### Update Data
- `updateInformation`: Update information from callback
- `updateAvailable`: Boolean indicating if there is an update available

#### Wi-Fi Data
- `ssidToConnect`: Name of network to connect to
- `isHotspot`: Boolean indicating if hotspot mode is active
- `wifiList`: Array of SSIDs
- `isConnectedToWifi`: Boolean
- `singleNetwork`: Network currently connected to
- `registrationToken`: Cloud registration token

#### Formide-client Data
- `currentClientVersion`: Current version
- `internalIpAddress`: Current internal IP Address
- `externalIpAddress`: Current external IP Address
- `macAddress`: Unique MAC address