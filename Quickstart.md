> I Just Want to Get This Up and Running

If this is you, then this section will describe the minimum number of steps to get this up and running (I suggest against this since my setup is pretty specific to my needs.

### Software Stuff

Going into the command line, do the following

```
$sudo apt-get install git vlc-nox golang wget unzip
$git clone https://github.com/gilgameshskytrooper/AtomicClock.git
$wget https://github.com/gilgameshskytrooper/Prometheus/releases/download/1.0.2/Prometheus.v1.0.2.zip
$mkdir Prometheus
$unzip Prometheus.v1.0.2.zip -d Prometheus
```

### Hardware Stuff
This part is specific to the hardware you will connect, but here I will share the setup assuming you are using the same setup as me. (e.g. you already own a bed vibrator that runs 12V @ 0.5A and center pin positive, you have a separate power source that is 12V @1+A, and a sound system)

You will need the following Items

| ITEMS | DESCRIPTION | QUANTITY |
| ------- | --------- | -------- |
| Raspberry Pi | Runs all the logic and supplies 5V to the motor driver | x1 |
| L293D | Motor Driver that is will either allow the circuit to the vibrator, or disallow | x1 (I would bulk buy more) |
| Breadboard | Prototyping and connecting everything | x1 |
| Wires | Breadboard wires. Make sure they can withstand some amount of current, if you don't have a Pi breadboard ribbon, get female to male in addition to male to male| x10 |
| USB Audio Interface | Default Pi audio out is not good, so this provides a way to get clean audio | x1 |
| SonicAlert SS12V Bed Shaker | Bed shaker, runs 12V @ 0.5A (peak 12V @ 1.0A) Center Pin Positive | x1 |
| 12V @ 1+A DC Power Supply | The main point here is that it is DC, and that it can supply 12V @ 1A or greater than 1A | x1 |

Connect a circuit using the schematic I uploaded under /root/assets/AtomicClockSchematic.fzz as a model.

If you are having trouble creating the circuit, maybe the following notes I have on how the L293D is layed out can help.

The schematic for the L293D is as follows:

```
Enable 1, 2 Driver Channels      [1   u   16]  Chip Power (5V)
                  Driver Input 1 [2       15] Driver Input 4
                 Driver Output 1 [3       14] Driver Output 4
                        Ground 1 [4       13] Ground 4
                        Ground 2 [5       12] Ground 3
                 Driver Output 2 [6       11] Driver Output 3
                  Driver Input 2 [7       10] Driver Input 3
               Motor Power (12V) [8        9] Enable 3, 4 Driver Channels
```

source: [Texas Instruments](http://www.ti.com/lit/ds/symlink/l293.pdf)

Where the u at the top center represents the divet in the chip to show which side is up. We only need to use one side of the chip.
This chip was initially created to be able to run two stepper motors (stepper meaning bidirectional), one on the left and one on the right.

In this conventional set-up, (as most tutorials online and on Youtube are doing), the left motor will connect to Output 1 (3) and Output 2 (6) while the right motor will connect to Output 3 (11) and output 4 (14). Both motors are powered by the V+ going in from (8) and the chip itself is powered by 16. The next part was hard to understand for me, so bear with me, but Let's say you want to run the left motor "forward" e.g. V+ goes out from Output 1 and the ground (-) goes from the motor to Output 2, then through Ground 1/2 Then you would set 

```
Input 1 = True | Input 2 = False | then Enable 1, 2 = True
```

(Without the Enable 1, 2 = True, nothing would happen). Then the positive 12V would go from 8 to 3 to the motor, then the ground would be motor to 6, to 5 then grounded. To reverse direction of the same motor, you would send

```
Input 1 = False | Input 2 = True | then Enable 1, 2 = True.
```

However, since we are not running a stepper motor, and we only want "center pin positive" current to be flowing, we will only use the first inputs: 

```
Input 1 = True | Input 2 = False | then Enable 1, 2 = True.
```

Furthermore, after looking at many tutorials, I could not figure out why my circuit was not working, and I realized that I had to ground 12 and 13  as well as 4 and 5 since the Chip's 5V also needed to ground somewhere.

Since I had alot of trouble hooking this up for the first time, here are some pictures to easily wire up a breadboard to the correct settings.

![pic1](https://68.media.tumblr.com/c1b56697c359d7ca5a5fcad3bc0e85ff/tumblr_orqz44TWmx1s5a4bko4_1280.jpg)
![pic2](https://68.media.tumblr.com/5755aeb7cfb839b3008467150f8414db/tumblr_orqz44TWmx1s5a4bko3_1280.jpg)
![pic3](https://68.media.tumblr.com/bf926ab0901552461b2412e3273590d3/tumblr_orqz44TWmx1s5a4bko2_1280.jpg)
![pic4](https://68.media.tumblr.com/58fdaee5b14adbc83b27b876048b3deb/tumblr_orqz44TWmx1s5a4bko1_1280.jpg)
![pic5](https://68.media.tumblr.com/30f8421ad64e03ab974ffe6b1a399ed8/tumblr_orqz44TWmx1s5a4bko5_1280.jpg)

### Sound
To get a decent sound interface, you will need to output the sound through the USB sound interface.

I don't remember the specific steps to get Pi to output sound through the USB, but I believe you just need to create a via

```
$nano ~/.asoundrc

pcm.!default {
    type hw
    card 1
}

ctl.!default {
    type hw
    card 1
}
```

[CTRL-O, RETURN, CTRL-X to Save and exit]

### Run The Alarm Clock

All you need to do is to specify the email address you want to receive email notifications for changes in IP addresses if you have a dynamic IP address. This file is stored at `Prometheus/public/json/email`

```
$sudo chmod 777 main
./main
```
To access the web site to control the alarm configurations, grab the IP address (It should have been sent to the email address you specified above), and add a :3000 port. (i.e. 111.111.111:3000).

Prometheus is now up and running.