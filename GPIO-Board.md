GPIO (General-Purpose Input/Output)

# Overview

This PCB will interface with different sensors and instruments located throughout the sub and send that information to the computer.

## Specifics

Included below are additional details about the project.

### Requirements

+ The board will fit inside the hull (5" x 6" board size max)
+ Interfaces with the computer and is also powered through the computer. The board will be connected to the computer serially (USB).
+ The board will run on an Arduino board with ATmega microcontroller.
+ The board will support up to three temperature sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub.
+ The board will support up to four pressure sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub. The sensor(s) must also withstand 2x pressure at a depth of 40 feet, and raw data from the sensor should be converted to yield an estimation of sub depth.
+ The board will have a good number of extra analog and digital pins that are also easy to access for connection to additional instruments should the need arise.

As mentioned above, the pressure sensors should be able to withstand twice the pressure at a depth of 40 feet. That would be:

|  *@ 40 ft down*   | 1x Pressure | 2x Pressure |
| :---------------: | :---------: | :---------: |
|  **kilopascals**  | 223.877 kPa | 447.754 kPa |
|  **atmospheres**  | 2.20949 atm | 4.41898 atm |
| **lbs / sq inch** | 32.4706 psi | 64.9412 psi |
|     **bars**      |2238.77 mbar |4477.54 mbar |

### Progress

I'm using a standard Arduino board design as my backbone and working on implementing the temperature and pressure sensing functions from there. I downloaded the board reference schematic file from the Arduino site, which was an EAGLE file, and imported it to Altium. Because I don't have my own personal Arduino, I can't physically test the design so I'll have to use the internet to really make sure that the design works (at least until I can get my hands on one).

I'm working off of the [Arduino Uno](https://www.arduino.cc/en/Main/ArduinoBoardUno) design to simplify things for the moment, but because the focus is on GPIO, I'll probably work off of something with a lot more GPIO pins in the near future, like a [Mega 2560](https://www.arduino.cc/en/Main/ArduinoBoardMega2560).

### Parts

I ran into some trouble with the last sensors I picked out from DigiKey because it turned out they could only be ordered in bulk (also too expensive). These are the new sensors that I picked out:

_Temperature sensor (TO-92 package):_

| [Maxim Integrated DS18B20+T&R](http://www.digikey.com/product-detail/en/DS18B20%2BT%26R/DS18B20%2BT%26RCT-ND/3478852) |
| :-----: |
| **Voltage Supply:** 3 V ~ 5.5 V |    
| **Operating Temperature:** -67 F ~ 257 F |

_Pressure Sensor:_

| idk yet the ones i looked at so far are too expensive |
| :-----: |
| **Voltage Supply:** ? |    
| **Operating Pressure:** ? |

## Reference Links

[Arduino Homepage](http://www.arduino.cc/)

[Serial Communication Protocol](https://learn.sparkfun.com/tutorials/serial-communication)

[Example Project Using a Basic Pressure Sensor](http://playground.arduino.cc/Main/SPX3058D#spx3058d)

[Example Project Using a Basic Temperature Sensor](https://learn.adafruit.com/tmp36-temperature-sensor/using-a-temp-sensor)