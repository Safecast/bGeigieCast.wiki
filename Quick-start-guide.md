# Quick start guide

* [Plug in the module](#plug-in-the-module)
* [Configure the module](#configure-the-module)
* [Testing the module](#testing-the-module)

# Pre-requires

The following things are needed to setup your bGeigieCast for first time use

* Fully working bGeigieNano kit
* bGeigieCast module
* A mobile phone or laptop that can connect to a WiFi access point
* A Safecast API Key
    * Get your API key from [api.safecast.org](https://api.safecast.org/en-US/dashboard)
    * (_Login_ -> _Dashboard_ -> _Retrieve your API key_)

**Important note**: During the guide you might have to restart your device some times. To do this, 
you can simply turn off and on the bGeigieCast with the switch, there is no need to turn off the whole
bGeigieNano itself.

# Plug in the module

The module is designed to be plug and play, so simply plug on the module on the XBee 
socket on the bGeigieNano. If you use a BLEBee bluetooth module, the bGeigieCast module 
will replace this.

![Image: Available WiFi networks](https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/quick_start_guide/bgeigienano_with_bgeigiecast.png)

_(Image: bGeigieCast plugged on the bGeigieNano)_

# Configure the module

The following steps will guide you through the configuration process

---

**Step 1 of 4: Turn on the bGeigieNano and enter configuration mode**

Now with the module on the bGeigieNano, switch on the bGeigieNano. This will also start up the 
bGeigieCast (if not, use the switch to turn it on!). The LED will blink as red-blue-green multi-color 
to show the module is initializing. 

While the LED is blinking, press the button to enter configuration mode. This might take a few seconds if
the bGeigieCast is still initializing (can take up to 10 seconds if the bGeigieNano itself was just turned
on. Once initialized, the LED should change to a solid purple (red-blue) color.


![Image: Config mode LED](https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/quick_start_guide/module_config_mode_led.png)

_(Image: bGeigieCast purple LED, now in configuration mode)_

---

**Step 2 of 4: Connect to the module**

When the bGeigieCast is in configuration mode, you can connect to it over wifi and change configurations.

Open your mobile phone or laptop and go to the list of available WiFi networks. In here, a new 
network will show up with the name `bgeigie1234` (where `1234` is your unique bGeigie ID).
Connect to this network, the default password is `safecast`.

_Note: by connecting to the  bGeigieCast WiFi access point, internet connection will no longer be available on your 
phone / laptop while connected to the bGeigieCast._


![Image: Available WiFi networks](https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/quick_start_guide/available_wifi_networks.png)

_(Image: List of available WiFi networks, the bGeigieCast network marked with red)_

---

**Step 3 of 4: Configure the module for fixed mode**

Open your browser and connect directly to [192\.168\.5\.1](http://192.168.5.1). This page will 
show a landing page. From here, go to _Configure_ -> _Connection settings_.  Then fill in the 
following settings required for fixed mode:

* WiFi network name
    * Your home WiFi network
* WiFi password
    * Your home WiFi network password
* API Key
    * API key for the Safecast API 
* Safecast server
    * Select Production (Use development if you want to test the connection first, or if you're in an area which generates
    unreliable measurements)
* 

**_(optional)_**
For more information about the settings and their description, see the 
[[User manual - available settings|User-manual#available-settings]].

Go to step 4

![Image: Connection settings](https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/quick_start_guide/connection_settings.png)

_(Image: The connection settings page)_

---

**Step 4: Exit configuration mode and use the module**

To exit the configuration mode (when the LED color is red-blue / purple-ish), simply press the button
once. The bGeigieCast will now enter its "active" mode, displaying either a blinking blue LED (in mobile 
mode) or a blinking green LED (fixed mode). For more details on the different
modes, check out the [[User manual - using the module|User-manual#using-the-module]] 

Switching between fixed and mobile mode can be done by pressing the button once. Here is a quick overview 
of the LED meaning

* Mobile mode allows you to connect with the Safecast drive app
    * Blinking blue LED: No bluetooth clients connected 
    * Blue LED: one or more bluetooth clients connected 
* Fixed mode allows you to keep the bGeigieNano connected to the api, uploading measurements every 5 minutes
    * Green blinking LED:  connecting to wifi
    * Green LED: connected and uploading data every 5 minutes (or 30 seconds in Developers mode)
    * Red blinking LED: invalid measurements, check if GPS signal and sensor readings are correct
    * Yellow LED: Safecast API (endpoint) cannot be reached (No internet connection / API down)

# Testing the module

This step is _optional_, but recommended for first time users.

## Set up the device for testing fixed mode

To test the WiFi connection, the API key and publishing the measurements to the API, follow 
these steps:

1. Start the bGeigieCast, wait till it's initialized and enter fixed mode. 
1. The LED 
1. Connect to your bGeigieCast and go to the connection settings page
    1. Set Safecast server to _Development_
1. Enter fixed mode
    1. Press the button to leave configuration mode, this will bring you to your last used 
    mode (default mobile mode, blue LED)
    1. If in mobile mode, press the button to go to fixed mode (Yellow-ish LED)
1. The LED should turn green after 5 minutes (or 30 seconds if you changed the frequency)


Please check the following:

* bGeigieCast LED is Green:
    * All good! You can now checkout Grafana for your measurements! (see below)
* bGeigieCast LED is blinking Green:
    * Make sure you have configured your WiFi credentials correctly
* bGeigieCast LED is Red:
    * Make sure the device has a GPS lock
    * Make sure the sensor data looks valid (on the bGeigieNano display)
* bGeigieCast LED is Yellow (red/green):
    * Make sure you have configured a valid API key
    * Make sure your WiFi has connection to the internet
    * The Safecast server might be down... 
* bGeigieCast LED is (blinking) Blue:
    * Currently in mobile mode, press the mode button to switch to fixed mode

## Grafana graphs

1. Go to [Safecast Grafana](http://grafana.safecast.cc/d/xDN0RWlmz/radiation-use-to-be-dre?orgId=1&from=now-30m&to=now&var-device=61234)
1. On the top left it should say "Radiation" (used to be DRE). If not, open the dashboard menu and select _General_ -> _Radiation_ (used to be DRE).
1. Enter your device ID in the `device` input field. 
    1. Your bGeigieCast ID is 6 + your bGeigieNano ID, So bGeigie id `1234` would be `61234` as a fixed sensor!
1. On the top-right, select "last 30 minutes". You should see your measurements in a graph now!
1. Everything is working! You can change the configuration back to _Production_

![Image: Grafana](https://raw.githubusercontent.com/Safecast/bGeigieCast/development/images/quick_start_guide/grafana_results.png)

_(Image: Grafana)_


# Prepare for long time fixed sensor

This section will be updated in the future, when there is a full manual on how to connect wireless
charging to your device. Basically: You need a wireless charging dock, a wireless charging receiver
attached to your device and configure the settings for fixed mode production environment.

