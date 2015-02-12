The power board will be responsible for the power in the hull and that is it.  We are not going to do power for the whole robot.  Instead, each external enclosure will be responsible for its own voltage regulation.  That being said it is very easy to export these same designs to other boards.  

#To do

## Thermal Testing
Test the thermal loading on the board and see if more heat sinking is required.  Should buy a thermocouple or borrow one.  Need to come up with a good artificial load on the 5V line.  20 amps at 5V is 100W so we could use 400 normal through hole resistors or maybe borrow a heating element or nichrome wire. Something with around .25 ohms of resistance.  Most things that run off of wall voltage have too much resistance.  Digikey has a variable power resistor that could work for 40 bucks but 12 meters of 18 gauge wire would work and that's 10 or possibly free.  Its very hard to tell where the sarcasm stops, but if we decide to go with this... um... I don't even know what to call it... let's not do it inside RRB.  That being said step up loads and see what the response is and only go up to that amperage if it is necessary or worthwhile. 

## MBED
The Mbed has a Vin of 5V but the ADC ranges from 0 - 3.3 V.  It only has 6 analog inputs though so that means the battery 1 voltage, battery 2 voltage, wall current, battery 1 current, battery 2 current, 5 volt current, 5 Volt voltage, 12 volt voltage, so on .  This means that the mbed will not work for the final product so we should start working on something else.  

## Interface MCU
This micro controller is for interfacing with the computer and other digital devices.  It is mainly so that there is an easy way to program another MCU on the fly.  

## Battery Monitoring
Getting some current shunt resistors and getting them hooked up to an adc. 

## Future Considerations
Solder in the oven (need solder paste and stencil.  Change the size of the capacitors on the bypass.  Avoid having the 1210 capacitors that are squares.  They are really hard to solder and as the solder sticks to the side and not the pad.  Also the SMD can caps are not that great in general to solder should get some solder paste and some solder wick.  ESD protection.  



#Complete
##Battery Balancer
We are using the LTC4412 to switch between the batteries and the wall adapter.  The wall adapter is given priority when it is connected and when it is not, the battery with the higher voltage is chosen.  A single battery is capable of handling our power needs and so we do not need to draw current from them simultaneously.  The schottky diode is for reverse voltage protection on the wall adapter as it is at a lower voltage on the batteries.  The two MOSFETs should be configured so they switch off when the wall adapter plugs in.  These two signals are sufficient because if they are not in use it is obviously being powered by the wall adapter.  A voltage divider with a zener diode clamp can also be used.  


##5 Volt Power Supply
###Overview
The 5V power supply consists of two daisy chained LMZ23610s which take battery or wall adapter tether voltage and turns it into 5V. Each IC can supply 10A and are synchronized with PWM signals, 90 degrees out of phase, to avoid beat frequencies between them.  The expected efficiency based off the datasheet is 80% and so heat is a concern, but testing will give more precise values.  The bulk of the amperage is for the computer which we are expecting to draw 20A at start up but peak current draw after will be about 13.4A at 5V (67W) of that so this can be used for other things as well.  The actually current draw from the people at ADL was 3x peak power draw which is 40.2A at 5V.  It should not be a problem.  *cough*

We are also going to be monitoring the output of these switchers by measuring the output voltage and the voltage drop across a resistor.  

A kill switch will also be added to this circuit in case the computer starts to overheat.  The signal will come from the computer and it will kill the whole robot.  When building a death machine, it is generally considered a good idea to have a conveniently hard wired switch. 

###The Specifics
There are 3 bulk input capacitors of 10 uF each and each LMZ23610 has an individual 33 uF capacitor that is as close to it as possible.  Each IC has a PWM signal with a 1.5k pull down resistor. Apply a CMOS logic level square wave whose frequency is between 350 kHz and 600 kHz to synchronize the PWM operating frequency to an external frequency source.  The master IC has a .47 uF capacitor connected to the slow start pin and the feedback pin is connected to the middle of a voltage divider where the top is 5.62k and the bottom is 1.07k.  The slow start and feedback pins of the slave IC are left floating.  The share pins of the two ICs are connected and the voltage output pins have their own set of bypass capacitors.  One .047 uF and 22 uF for each and the bulk of the output capacitance is in two 470 uF capacitors. 

##12 Volt Power Supply
###Overview
This is the responsibility of the LMZ23610's less awesome cousin, the LMZ14203 who can only supply 3A.  Its okay though because here at USCAUV we don't judge and we certainly don't use that much 12V power.  It will be used for the pump, ethernet switch, and other things.  
###Specifics
A single 10 uF battery input bypass capacitor with a 249k resistor.  A voltage divider is connected to the enable pin in order to disable the regulator until the 5V supply is nominal.  There is a slow start capacitor as well and the feedback voltage divider has a .022 uf capacitor and 34k resistor on top with a 2.43k resistor on the bottom.  the output bypass capacitor has a value of 47 uF.  

##3.3 V Power Supply 
###Overview
This is for the mbed or ARM microcontroller I end up selecting.  Another LMZ23610, definitely do not need the power, but it lowers the number of unique ICs needed.  
###Specifics
This is largely the same as the 5V supply but the sync pin is not in use and tied to ground. There is only one IC and there is not as much bypass capacitance.  
Power Board

|Designator |Component | Notes | Digikey|
|-----------|----------|----------------|----------|
|MCU1 | [LPC11U34FBD48/311]{http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=166342327&uq=635592148945956986&CSRT=8962813545509523597}| Interface MCU|
|U1 | [LMZ23610](http://www.ti.com/lit/ds/symlink/lmz23610.pdf)|5 volt regulator (master)|
|U2 | [LMZ23610](http://www.ti.com/lit/ds/symlink/lmz23610.pdf)|5 volt regulator (slave)|
|U3 | [LMZ14203H](http://www.ti.com/lit/ds/symlink/lmz14203h.pdf)| 12 volt regulator|
|U4 | [LMZ23610](http://www.ti.com/lit/ds/symlink/lmz23610.pdf) | 3.3 volt regulator |
|U5 | [LTC4412](http://cds.linear.com/docs/en/datasheet/4412fa.pdf)  | Power Path Controller |
|U6 | [LTC4412](http://cds.linear.com/docs/en/datasheet/4412fa.pdf)  | Power Path Controller |
|D1 |  Sckotty Diode [VBT4045BP](http://www.vishay.com/docs/89442/vbt4045bp.pdf)| Wall Adapter Reverse Voltage Protection|
|Q1 | P Channel MOSFET [sud50p06](http://www.vishay.com/docs/68940/sud50p06.pdf)| Battery 1 Switcher|
|Q1 | P Channel MOSFET [sud50p06](http://www.vishay.com/docs/68940/sud50p06.pdf)| Battery 2 Switcher| 
|C1 | .47 uF 1210 Chip Capacitor (CL32B474KBFNNNE) | Slow Start Capacitor |
|C2 | .047 uF 1210 Chip Capacitor (C3225NP01H473J200AA)| 5V_out Bypass Capacitor|
|C3 | 22 uF 1210 Chip Capacitor (TMK325B7226MM) | 5V_out Bypass Capacitor|
|C4 |470 uF Radial Through hole (6SEPC470M+TS)| 5V_out Bypass Capacitor|
|C5 |470 uF Radial Through hole (6SEPC470M+TS)| 5V_out Bypass Capacitor|
|C6 | .047 uF 1210 Chip Capacitor (C3225NP01H473J200AA)| 5V_out Bypass Capacitor (slave)|
|C7 | 22 uF 1210 Chip Capacitor (TMK325B7226MM) | 5V_out Bypass Capacitor (slave)|
|C8 | 33 uF 10mm SM Can Capacitor [RPS1H330MCN1GS](http://www.nichicon-us.com/english/products/pdf/2013fpcap_catalog_pspa.pdf)|5V in Bypass Capacitor (Master) 
|C9 | 33 uF 10mm SM Can Capacitor [RPS1H330MCN1GS](http://www.nichicon-us.com/english/products/pdf/2013fpcap_catalog_pspa.pdf)| 5V in Bypass Capacitor (Slave)|
|C10|10 uF 1210 Capacitor |5V in Bypass Capacitor Bulk| [CL32B106KBJNNWE](http://www.digikey.com/product-detail/en/CL32B106KBJNNWE/1276-3388-2-ND/3889046)|
|C11| 10 uF 1210 Capacitor|5V in Bypass Capacitor  Bulk|
|C12| 10 uF 6.3mm Radial SMD Capacitor |5V in Bypass Capacitor Bulk|[PCX1V100MCL1GS](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=165685553&uq=635583523170616393&CSRT=2637205770251964635) |
|C13| 4700 pF 1210 Capacitor | 12V slow start Capacitor |[12105A472JAT2A](http://www.digikey.com/product-detail/en/12105A472JAT2A/478-1599-1-ND/564631)|
|C14| .022 uF 1210 Capacitor | 12V feedback capacitor (Cff)) |
|C15 | 47 uF 1210  Capacitor |12V out Bypass Capacitor |
|C16 | 10uF 1210 Capacitor | 12V in Bypass Capacitor|
|C17 | 10uF 1210 Capacitor | 3.3V in Bypass Capacitor |
|C18 | 10uF 1210 Capacitor | 3.3V in Bypass Capacitor |
|C19 | 10uF 1210 Capacitor | 3.3V in Bypass Capacitor |
|C20 | 33uF Radial 10mm SMD Capacitor | 3.3V in Bypass Capacitor |
|C21 | 470 uF 8mm Through hole | 3.3V out Bypass Capacitor |
|C22 | 22uF 1210 Capacitor | 3.3V out Bypass Capacitor |
|C23 | .047 uF 1210 Capacitor | 3.3V out Bypass Capacitor |
|C24 | .47 uF 1210 Capacitor | 3.3V Slow Start Capacitor | 
|R1 | 1.07k 1% 1210 Resistor [ERJ-P14F1071U](http://industrial.panasonic.com/www-cgi/jvcr13pz.cgi?E+PZ+4+AOA0004+ERJP14F1071U+8+WW) | Resistor Feedback Bottom (Rfbb)  |
|R2 | 5.62k 1% 1210 Resistor [ERJ-P14F5621U](http://industrial.panasonic.com/www-cgi/jvcr13pz.cgi?E+PZ+4+AOA0004+ERJP14F5621U+8+WW)| Resistor Feedback Top (Rfbt)|[R2](http://www.digikey.com/product-detail/en/ERJ-P14F1071U/P16085CT-ND/3982433) |
|R3 | 1.5k 5% 1210 Resistor [ERJ-14YJ152U](http://industrial.panasonic.com/www-cgi/jvcr13pz.cgi?E+PZ+3+AOA0001+ERJ14YJ152U+7+WW)|Sync Pull down Resistor (Master)|
|R4 |1.5k 5% 1210 Resistor [ERJ-14YJ152U](http://industrial.panasonic.com/www-cgi/jvcr13pz.cgi?E+PZ+3+AOA0001+ERJ14YJ152U+7+WW)|Sync Pull down Resistor (slave)|
|R5| 2.43k 1210 Resistor | 12V Feedback Bottom (Rfbb)|
|R6| 34k 1210 Resistor | 12V Feedback Top (Rfbt) |
|R7| 249k 1210 Resistor| 12V Ron |
|R8| 3.5k 1210 Resistor| 12V Enable top (Rent)|
|R9| 1.07k 1210 Resitor| 12V Enable bottom (Renb)|
|R10| 5.62k 1210 Resistor | 3.3V Feedback Bottom (Rfbb)|
|R11| 1.07k 1210 Resistor | 3.3V Feedback Top (Rfbt) |
|R12| 470k 0603 Resistor  | Pull Down resistor for Battery1InUse |
|R13| 470k 0603 Resistor  | Pull Down resistor for Battery2InUse |
|R14| 3.5k 0603 Resistor | USB ISP Selector Bit Voltage divider top|
|R15| 5.3k 0603 Resistor | USB ISP Selector Bit Voltage divider bottom| 
|P1 |100 Pos Male Card Edge connector| Need to check the spacing of the female connector  |

Need to order 2/11/2015
R12
R13
R14
R15
MCU1
 
