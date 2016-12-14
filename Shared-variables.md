This is the list of the variables that are shared for your application, and that can be accessed through the whole code.

#### General
- `sharedUiVersion`: Defines current version number of shared UI

- `printerStatus`: Information about printer status
- `flowRateValue`: Current flow rate multiplier
- `speedMultiplierValue`: current speed multiplier

#### Formide variables retrieved from database
- `materials`: Array of materials
- `printers`: Array of printers 
- `sliceProfiles`: Array of slice profiles
- `fileItems`:  Array of files
- `queueItems`: Array of queue items
- `printJobs`: Array of print jobs

#### Lock screen variables
- `isLocked`: Boolean
- `passcode`: Digits for password

#### Current print variables
- `uniquePrinter`: Printer used for slicing
- `currentPrintJobId`: Current print job for display
- `currentPrintJob`: Current print job for display
- `currentQueueItemId`: Current queue item for display

#### Slice data - used to slice
- `fileNameSelected`
- `modelFileSelected`
- `materialSelected`
- `qualitySelected`
- `printerSelected`

#### Error Data - Error messages that will be displayed
- `usbError`
- `slicerError`
- `queueError`

#### USB Data
- `driveFiles`: Array of files and dirs found
- `driveListing`: Toggle to see if content is file list or drive list
- `drivePath`: Current folder path
- `driveUnit`: Name of drive unit

#### Update Data
- `updateInformation`: Update information from callback
- `updateAvailable=false`: Boolean

#### Wi-Fi Data
- `ssidToConnect`: Name of network to connect to
- `wifiList=[]`: Array of SSIDs
- `isConnectedToWifi`: Boolean
- `singleNetwork`: Network currently connected to
- `registrationToken`: Cloud registration token

#### Formide-client Data
- `currentClientVersion`: Current version
- `ipAddress`: Current IP Address
- `macAddress`: Unique MAC address