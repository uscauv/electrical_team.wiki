This is the wiki for the GPIO (General-Purpose Input/Output) Board project under USC AUV's Electrical Team.

# Overview

This PCB will interface with different sensors and instruments located throughout the sub and send that information to the computer.

# Specifics

Included below are additional details about the project, such as requirements and reference links.

## Requirements

1. The board will fit inside the hull (5" x 6" board size max)
2. Interfaces with the computer and is also powered through the computer. The board will be connected to the computer serially (USB).
3. The board will run on an Arduino board with ATmega microcontroller.
4. The board will support up to three temperature sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub.
5. The board will support up to four pressure sensors (but only one, maybe two necessary). At least one sensor must be placed around the exterior of the sub. The sensor(s) must also withstand 2x pressure at a depth of 40 feet, and raw data from the sensor should be converted to yield an estimation of sub depth.
6. The board will have a good number of extra analog and digital pins that are also easy to access for connection to additional instruments should the need arise.

## Reference Links

[Arduino Homepage](http://www.arduino.cc/)

[Serial Communication Protocol](https://learn.sparkfun.com/tutorials/serial-communication)

[Example Project Using a Basic Pressure Sensor](http://playground.arduino.cc/Main/SPX3058D#spx3058d)

[Example Project Using a Basic Temperature Sensor](https://learn.adafruit.com/tmp36-temperature-sensor/using-a-temp-sensor)