Welcome to the bGeigieNanokit-Xbee wiki!

# bGeigieCast

FANCY_IMAGE_1

# General information

The bGeigieCast module was created to solve an issue with the existing bGeigieNano: 
The bGeigieNano can only be used as a mobile sensor. With the bGeigieCast module, the
bGeigieNano can configures as a fixed sensor and send measurements directly to the API,
without the need to manually upload log files.

# Hardware

The bGeigieCast is a XBee module, which should be placed on top of the FIO (it replaces
the BLEBee). The module consists of an ESP32 micro controller, a power switch, a mode 
button, and an RGB LED.

Additional hardware for a complete fixed mode sensor are:

* Wireless charging dock
* Wireless receiver, connected to the bGeigieNano
* Wireless transmitter

For more information about the wireless charging parts, check out SOME_OTHER_DOCUMENT

# Modes

The bGeigieCast module knows 3 modes, one for configuring the module and two others 
for handling the measurements in different ways.

## Configuration mode

Allows the user to connect to the module and configure different settings


## Mobile mode

The module will publish measurements over bluetooth. Apps like Safecast Drive can be 
used to connect to the bGeigieCast


## Fixed mode
The module will publish measurements every 5 minutes directly to the API. 
Configurations for this can be set while in configuration mode.


# Interacting with the module

## Pressing the mode button

TODO: When to press the button to get what you need

## Configuring

TODO: how to configure

# RGB LED meaning

| Color | Description |
| :-- | :-- |
| White (blinking) | Module is starting up, takes up to 10 seconds |
| White | Module has been initialized |
| Purple | Module is in configuration mode |
| Blue | Module is in mobile mode |
| Yellow | Module is in fixed mode, waiting for the first measurement to send. This takes about 5 minutes|
| Green | The latest measurement has been successfully uploaded to the API |
| Red | Something was wrong with the latest measurement or the WiFi connection |

# Troubleshooting

--

# More information

Links to other pages