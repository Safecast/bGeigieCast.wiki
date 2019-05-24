# Why wireless charging

To run the bGeigieNano as a fixed sensor for a longer period of time, it is required to keep the 
bGeigieNano charging at all times. Without charging the device the owner would have to remove the 
device as a fixed sensor and charge it manually. One way to charge the device, is to lead a cable 
to it. This will work if the device is in a safe location (inside for example), but won't work if 
the device is outside, in various unpredictable weather.  

The Pelican case of the bGeigieNano is waterproof to keep the device safe. By wirelessly charging 
the device through the Pelican case, the owner of the device can not only keep their bGeigie safe 
but also easily take the device for a drive.

So the question is, in what way can the bGeigieNano be charged wirelessly?

## 

* What hardware is available?
* Does the wireless charging affect the sensor?

# Wireless charging hardware

## The dock



## Wireless charging sets



### Criteria 

* `Price` - Price of the transmitter as of May 2019
* `Wattage` - Transmitter Wattage
* `Wattage` - Transmitter Voltage 
* `Waterproof` - Is waterproof (according to the retailer)
* `Uses dock` - Uses the safecast 3D printed dock
* `Universial QI` - Supports the universal QI standard
* `Compatible` - Charges bGeigie enough to run fixed mode indefinitely
* `Notable +` - Upsides for using this transmitter
* `Notable -` - Downsides for using this transmitter

### Options

For this experiment, the following wireless chargers were bought to try out

1. Anker ([Amazon](https://www.amazon.co.jp/dp/B07DJC28GS/))
    * A standing charger, created for phones. 
1. EnergyPad ([Amazon](https://www.amazon.co.jp/dp/B077PVTSMV/))
    * A small and slim wireless charger, waterproof
1. PowerPort Qi ([Amazon](https://www.amazon.co.jp/dp/B07FPCKNLD/))
    * Another wireless charger, waterproof
1. Inductive charging set ([Adafruit](https://www.adafruit.com/product/1407))
    * Charging set used in first prototype by Pieter.
1. Universal QI ([Adafruit](https://www.adafruit.com/product/2162))
    * Wireless transmitter breakout board, used in earlier prototype of the dock

For the receiver, we used the Universal QIreceiver module from [Adafruit](https://www.adafruit.com/product/1901). This 
One works with all QI qualified transmitters. The _(4.) Inductive charging set_  has its own receiver
as part of the set, and is not QI compatible.

### Data

| **Transmitter**   | **Anker** | **EnergyPad** | **PowerPort Qi** | **Inductive charging set** | **Universal QI** |
| :--           | :--       | :--       | :--       | :--       | :--       |
| Price*        | ￥2999     | ￥1600    | ￥1577    | $9.95     | $26.95    |
| Wattage       | 10W       | 10W       | 7.5W/10W  | 10W       | 5W        |
| Voltage       | 5V        | 5V        | 5V        | 5V        | 5V        |
| Waterproof    | No        | Yes       | Yes       | No        | No        |
| Uses dock     | No        | Yes       | Yes       | Yes       | Yes       |
| Universial QI | Yes       | Yes       | Yes       | No        | Yes       |
| Compatible    | Yes       | Yes       | Yes       | Yes       | Yes       |

## Receivers

Placement of the receiver, precision

# Effect on the Geiger-Müller sensor

## Does the transmitter hardware affect the sensor?

## Does the charging (field) affect the sensor?

