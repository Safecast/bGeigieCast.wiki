On this page the software designs for the bGeigie ESP-XBee are described. 

* [Summary](#Summary)
* [Components](#Components)
* [State machine](#State-machine)
* [Data process](#Data-process)

# Summary

The bGeigie ESP-XBee is an extension for the bGeigieNano kit. With this module the bGeigieNano can be used as a stationary (fixed) sensor, as well as the mobile sensor which we are all used to. 

The main functions of the ESP-XBee are toggling between mobile and fixed mode, sending average measurements to the API every 5 minutes and configuring the wifi. More about the functional descriptions can be found on the [software specification](https://github.com/Safecast/bGeigieNanokit-Xbee/wiki/Software-Specification) page.

# Components

The ESP-XBee is seen as a sub-component of the whole bGeigieNano system. Hardware wise, it will be plugged in the XBee socket on top of the Arduino FIO. This way it will communicate over hardware serial 2 (uart2). It also adds 3 external interfaces, the mode button (hardware), the bluetooth connection (which is the same as the BLEBee module) and a wifi access point for configurations.

![component diagram](https://github.com/Safecast/bGeigieNanokit-Xbee/blob/development/designs/diagrams/components.png)

## Components descriptions 

### Controller 

The controller is the core of the system. It will get the data from the bGeigieController and pass it on to the bluetooth and API connector.

#### Provided interfaces

| Interface | Description |
| :--       | :--         |
| espMode   | Button to toggle the mode of the ESP-XBee | 

#### Required interfaces

| Interface (Component) | Reason |
| :-- | :-- | 
| dataReports (bGeigieController) | To retrieve measurements from the bGeigieController |
| bluetoothControl (Bluetooth) | To send the readings over bluetooth |
| APIControler (APIConnector) | To send the readings to the API |
| serverControl (ConfigServer) | To setup the config server |

### ConfigServer

Component that handles the configuration access point. Can start and stop the web server, uses the esp config component to store new settings.

Configurations that can be set:
* Access point name (SSID)
* Access point password
* WiFi name (SSID)
* WiFi password
* API key
* Which API to use (development / production)

#### Provided interfaces

| Interface | Description |
| :--       | :--         |
| serverControl | Functions to start, stop and manage the web server | 
| deviceConfig  | Web interface to set new configurations | 

#### Required interfaces

| Interface (Component) | Reason |
| :-- | :-- | 
| config (EspConfig) | Set new configurations, use existing configurations for initializing and provide information on the web server |

### EspConfig

Configuration component, offers some functions to store / retrieve configurations, or reset.

#### Provided interfaces

| Interface | Description |
| :--       | :--         |
| config | Functions to initialize, retrieve, store or reset data |

#### Required interfaces

This component does not require any other components.

### Bluetooth

Component to control the bluetooth connection, send data over bluetooth. Contains all information about the bluetooth service, characteristics and descriptors.

#### Provided interfaces

| Interface | Description |
| :--       | :--         |
| liveData  | Bluetooth endpoint to connect e.g. the safecast drive app | 
| bluetoothControl | Functions to initialize and publish readings |

#### Required interfaces

This component has no required interfaces

### ApiConnector

The ApiConnector offers basic functions to manage the connection. It will keep track of readings that were not able to be send to the API (e.g. disconnected, api down). 

#### Provided interfaces

| Interface | Description |
| :--       | :--         |
| APIControl | Functions to start, stop and manage the API connector | 

#### Required interfaces

| Interface (Component) | Reason |
| :-- | :-- | 
| config (EspConfig) | Get the WiFi SSID, WiFi password, API key and server endpoint information |
| api (API) | Interface provided by the safecast API, tt.safecast.org | 

# State machine

TODO write description

![ESP-XBee state machine diagram](https://github.com/Safecast/bGeigieNanokit-Xbee/blob/development/designs/diagrams/esp-states.png)

# Data process

TODO: Write description

![Data process](https://github.com/Safecast/bGeigieNanokit-Xbee/blob/development/designs/diagrams/process-data.png)