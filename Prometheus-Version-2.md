---
![version2](https://78.media.tumblr.com/4c89a9ebb14b5a4729767dd59eb63ec9/tumblr_p27fg0mor71s5a4bko1_1280.jpg)
---

# Components
| ITEMS | DESCRIPTION | QUANTITY |
| ------- | --------- | -------- |
| Raspberry Pi 3B | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or stop it based on logic signals | x1 (I would bulk buy some extras in case you make a mistake) |
| SonicAlert SS12V Bed Shaker (Or some other vibration capable device) | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current (12V), if you don't have a Pi 
| Prototype Solder Board | To connect (solder) the wires to the L293D | x1 |
| RPi Compatible Soundcard | Provides even better audio than USB Audio Interface used in v1 (Personally using the HiFiBerry Digi+ Pro and very satisfied with the result)  | x1 |
| 12V @3A+ DC Power Supply | Up from 12V @1A because we are using a single power source to power everything (Pi + Soundcard, Nixie Display, Bed Vibrator, Racing Switch LED | x1 |
| Wall-Mount Barrel Plugs (5.5x2.1mm) | Since we want to mount the plugs into the clock's enclosure, you will need 2 wall-mounted ones (rather than breadboard ones) One for the 12V power in, and one to power the SSV12 Bed Vibrator | x2 |
| Arduino based Nixie Clock | You have some freedom here, but I personally chose [GRA & AFCH NCS 314](http://www.ebay.com/itm/Nixie-Tubes-Clock-Arduino-Shield-NCS314-for-xUSSR-IN-14-Nixie-Tubes-WITH-TUBES-/162198121548?hash=item25c3c2ec4c:g:JgUAAOSwAuZX6W87) which runs on Arduino (not included). *An important note: The Pi is NOT directly controlling the cold cathode displays. The logic to run the clock is running on the Arduino itself. Instead of a master -> slave architecture, Prometheus is only sending the time + LED information via serial USB, and the Arduino logic board is controlling the analog switching required to run the nixie clock as well as self-adjusting its own internal clock based on that information* | x1 |
| 12V to 5V Step Converter | Since we want a single power supply to power everything (and Raspberry Pi will definitely burn out if you use 12V, we need to convert it to a stable 5V for the Pi + soundcard circuit)  | 1x |
| 12V Power Toggle Switch | This adds a separate mechanism to enable or disable the circuits other than just unplugging the device. I am using a three toggle racing switch (made for cars) to independently control the circuits powering the nixie clock, the Raspberry Pi, and the bed vibrator separately. Although 3 might be overkill , you will want at least 2 for reasons I will explain later. | 2x-3x |

# Wiring
Unlike v1, Prometheus v2 uses a single 12V power supply to power all components. Although the end result is a cleaner, more convenient build, the schematic is a bit more complex because of this.