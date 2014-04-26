### Board Features
Both v3 and v4 boards features:
 * Oil pressure warning light (red)
 * Neutral light (green)
 * EFI warning light (yellow)
 * ~~Low fuel light (blue)~~ **
 * Support for displaying the water temp from the the stock water temp sensor
 * Ability to decode error codes from the SV650 ECU *
 * TPS adjustment indicator *

[*] Note: Normally the 4 digit LED display shows the water temp. To show the TPS indicator or ECU error codes, you’ll need to use a “Suzuki diagnostic tool” (aka a paperclip) to short two wires per the shop manual.

[**] Note: Due to a design error, the Low Fuel Light indicator does not work!

The v3.0 and v4.0 boards have some small differences:

 1. v3 is all through hole (PTH) while v4 has some SMD parts.
 1. v4 adds circuit for detecting bike battery voltage 
 1. v4 adds a solder pad for the LM7805 to improve vibration resistance (Note: I highly recommend you glue the LM7805 to the PCB on the v3 board as vibration may cause metal fatigue and cause the part to break.)

### Ordering the PCB's

You can order the boards directly from OshPark if you don't have your own PCB fabrication house:

 * [Version 3](http://oshpark.com/shared_projects/abgRapl6)
 * [Version 4](http://oshpark.com/shared_projects/1OjesHhI)

### PCB's

#### v3 PCB Front 

![v3-front](http://synfin.net/gallery3/var/resizes/Duzucati/ECU-Decoder/v3-front-small.png?m=1385793281)

#### v3 PCB Back
![v3-back](http://synfin.net/gallery3/var/resizes/Duzucati/ECU-Decoder/v3-back-small.png?m=1385793281)

#### v4 PCB Front
![v4-front](http://synfin.net/gallery3/var/resizes/Duzucati/ECU-Decoder/v4-front-small.png?m=1385793287)

#### v4 PCB Back
![v4-back](http://synfin.net/gallery3/var/resizes/Duzucati/ECU-Decoder/v4-back-small.png?m=1385793282)