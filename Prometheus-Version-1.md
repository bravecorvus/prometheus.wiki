> *Note, this version is the prototype hardware set-up which was superseded by [Prometheus version 2](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-2). Although useful for rapid prototyping purposes, I would personally recommend you try to build based on [version 2](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-2) as it has numerous improvements such as structural strength, single power source, better sound quality, and better aesthetics.*
---
![version1](https://78.media.tumblr.com/76f6b703325b9a30ae582988a6c8926c/tumblr_p27f80aH6b1s5a4bko1_1280.jpg)
---

# Components
| ITEMS | DESCRIPTION | QUANTITY |
| ------- | --------- | -------- |
| Raspberry Pi 3B | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or disallow | x1 (I would bulk buy more) |
| Breadboard | Prototyping and connecting everything | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current (12V), if you don't have a Pi breadboard ribbon, get female to male in addition to male to male| x10-x20 |
| Breadboard Barrel Plugs (5.5x2.1mm) | You will need 2 breadboard pluggable barrel plugs: one for the 12V power in, and one to power the SSV12 Bed Vibrator | x2 |
| USB Audio Interface (Optional) | Default Pi TRS output quality is terrible, so this provides a way to get okay audio | x1 |
| SonicAlert SS12V Bed Shaker (Or some other vibration capable device) | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| 12V @ 1A DC Power Supply | The main point here is that it is DC, and that it can supply 12V @ 1A or greater than 1A | x1 |
| Arduino based Nixie Clock | You have some of freedom here, but I personally chose [GRA & AFCH NCS 314](http://www.ebay.com/itm/Nixie-Tubes-Clock-Arduino-Shield-NCS314-for-xUSSR-IN-14-Nixie-Tubes-WITH-TUBES-/162198121548?hash=item25c3c2ec4c:g:JgUAAOSwAuZX6W87) which runs on Arduino (not included) | x1 |


Looking at the following diagram of the L293D schematic 
![L293D](http://www.robotplatform.com/howto/L293/img_l/L293D_Skeleton.jpg)

Connects the following way using the BCM layout for Pi 3 (https://i.stack.imgur.com/yWGmW.png)
1. Connects to the Pi GPIO Pin 17
2. Connects to the Pi GPIO Pin 22
3. Connects to the + Signal for the Bed Vibrator
4. Connects to the 5V GND
5. Connects to the 5V GND
6. Connects to the ground of the Bed Vibrator
7. Connects to Pi GPIO Pin 23
8. Connects with the 12V+ power.
9. Connects to Pi 2 5V+
12. 12V Ground
13. 12V Ground
