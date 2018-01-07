| ITEMS | DESCRIPTION | QUANTITY |
| ------- | --------- | -------- |
| Raspberry Pi 3B | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or stop it based on logic signals | x1 (I would bulk buy some extras in case you make a mistake) |
| SonicAlert SS12V Bed Shaker (Or some other vibration capable device) | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current (12V), if you don't have a Pi 
| Prototype Solder Board | To connect (solder) the wires to the L293D | x1 |
| RPi Compatible Soundcard | Provides even better audio than USB Audio Interface used in v1 (Personally using the HiFiBerry Digi+ Pro and very satisfied with the result)  | x1 |
| 12V @3A+ DC Power Supply | Up from 12V @1A because we are using a single power source to power everything (Pi + Soundcard, Nixie Display, Bed Vibrator, Racing Switch LED | x1 |
| Arduino based Nixie Clock | You have some of freedom here, but I personally chose [GRA & AFCH NCS 314](http://www.ebay.com/itm/Nixie-Tubes-Clock-Arduino-Shield-NCS314-for-xUSSR-IN-14-Nixie-Tubes-WITH-TUBES-/162198121548?hash=item25c3c2ec4c:g:JgUAAOSwAuZX6W87) which runs on Arduino (not included) | x1 |
| 12V to 5V Step Converter | Since we want a single power supply to power everything (and Raspberry Pi will definitely burn out if you use 12V, we need to convert it to a stable 5V for the Pi + soundcard circuit)  | 1x |
| 12V Power Toggle Switch | This adds a separate mechanism to enable or disable the circuits other than just unplugging the device. I am using a three toggle racing switch (made for cars) to independently control the circuits powering the nixie clock, the Raspberry Pi, and the bed vibrator separately. Although 3 might be overkill , you will want at least 2 for reasons I will explain later. | 2x-3x |