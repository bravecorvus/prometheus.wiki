## Introduction
The hardware set-up underwent a 2 stages of iteration. Although I finished a fully-working initial prototype design by the fall of 2016 (and even used this project to get into the semi-finals of a [Inventor Cup hosted by my college](https://www.stolaf.edu/multimedia/play/?e=1899)[1 hour 56 minutes into the video]), the design was clunky which made the clock very difficult to move around. In addition, it still had some design flaws like the fact that it required both a 12V @1A DC power supply to power the nixie displays and the bed vibrator in addition to a 5V @1.5A DC power supply to power the Raspberry Pi (no single component should have 2 separate power supply). In addition, I was getting mixed results from the cheap USB audio interface (both for the Prometheus alarm sound and using the Pi as a AirPlay media server). Hence, I used the wiring schematic, adding new features, and updating the design in order to be a single-component device that hid the internal components, soldered sensitive connections between components, had only one power input, and was aesthetically pleasing to look at.

For the purpose of this guide, I will refer to the prototype as Prometheus v1 and finished one (I am currently using) as Prometheus v2.

## Prometheus v1


You will need the following components:

| ITEMS | DESCRIPTION | QUANTITY |
| ------- | --------- | -------- |
| Raspberry Pi 3B | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or disallow | x1 (I would bulk buy more) |
| Breadboard | Prototyping and connecting everything | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current (12V), if you don't have a Pi breadboard ribbon, get female to male in addition to male to male| x10 |
| USB Audio Interface (Optional) | Default Pi TRS output quality is terrible, so this provides a way to get okay audio | x1 |
| SonicAlert SS12V Bed Shaker (Or some other vibration capable device) | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| 12V @ 1A DC Power Supply | The main point here is that it is DC, and that it can supply 12V @ 1A or greater than 1A | x1 |
| Arduino based Nixie Clock | You have some of freedom here, but I personally chose [GRA & AFCH NCS 314](http://www.ebay.com/itm/Nixie-Tubes-Clock-Arduino-Shield-NCS314-for-xUSSR-IN-14-Nixie-Tubes-WITH-TUBES-/162198121548?hash=item25c3c2ec4c:g:JgUAAOSwAuZX6W87) which runs on Arduino (not included) | x1 |

To set up the Bed vibrator on the breadboard, I used the following hardware configuration. The Pi itself is powered by a separate 5V power supply. Then the rest of the circuit is using a 12V power supply. Now, the key part is how the Pi communicates with the bed vibrator. In order to be able be able to turn on, and turn off the bed vibrator via True/False signals, I used a L293D motor driver chip. This chip allows the current to flow, or stops that current depending on the boolean values sent to various IO pins. Of course, this chip has the capacity to control 2 motors, with both forward/backward motion, so it was definitely overkill for this application, but it has served well for me. But please note that because it has the capacity to send a reverse current, please be extra careful not to fry any components during set up.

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


## Pics of my Personal Set Up
![pic1](https://68.media.tumblr.com/c1b56697c359d7ca5a5fcad3bc0e85ff/tumblr_orqz44TWmx1s5a4bko4_1280.jpg)
![pic2](https://68.media.tumblr.com/5755aeb7cfb839b3008467150f8414db/tumblr_orqz44TWmx1s5a4bko3_1280.jpg)
![pic3](https://68.media.tumblr.com/bf926ab0901552461b2412e3273590d3/tumblr_orqz44TWmx1s5a4bko2_1280.jpg)
![pic4](https://68.media.tumblr.com/58fdaee5b14adbc83b27b876048b3deb/tumblr_orqz44TWmx1s5a4bko1_1280.jpg)
![pic5](https://68.media.tumblr.com/30f8421ad64e03ab974ffe6b1a399ed8/tumblr_orqz44TWmx1s5a4bko5_1280.jpg)


## Prometheus v2

| Raspberry Pi 3B | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or disallow | x1 (I would bulk buy more) |
| SonicAlert SS12V Bed Shaker (Or some other vibration capable device) | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current (12V), if you don't have a Pi 
| Prototype Solder Board (Optional) | To build single component system based on the prototype | x1 |
| Actual Soundcard (Optional) | Provides even better audio than USB Audio Interface | x1 |
| 12V @ 1A DC Power Supply | The main point here is that it is DC, and that it can supply 12V @ 1A or greater than 1A | x1 |
| Arduino based Nixie Clock | You have some of freedom here, but I personally chose [GRA & AFCH NCS 314](http://www.ebay.com/itm/Nixie-Tubes-Clock-Arduino-Shield-NCS314-for-xUSSR-IN-14-Nixie-Tubes-WITH-TUBES-/162198121548?hash=item25c3c2ec4c:g:JgUAAOSwAuZX6W87) which runs on Arduino (not included) | x1 |


## Sound
If you get a USB interface, you should be able to plug it into the Pi's USB interface. Go to [Quickstart](https://github.com/gilgameshskytrooper/Prometheus/wiki/Quickstart) for more information about seting this up.