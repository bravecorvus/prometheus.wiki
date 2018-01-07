## Introduction
The hardware set-up underwent a 2 stages of iteration. Although I finished a fully-working initial prototype design by the fall of 2016 (and even used this project to get into the semi-finals of a [Inventor Cup hosted by my college](https://www.stolaf.edu/multimedia/play/?e=1899)[1 hour 56 minutes into the video]), the design was clunky which made the clock very difficult to move around. In addition, it still had some design flaws like the fact that it required both a 12V @1A DC power supply to power the nixie displays and the bed vibrator in addition to a 5V @1.5A DC power supply to power the Raspberry Pi (no single component should have 2 separate power supply). In addition, I was getting mixed results from the cheap USB audio interface (both for the Prometheus alarm sound and using the Pi as a AirPlay media server). Hence, I used the wiring schematic, adding new features, and updating the design in order to be a single-component device that hid the internal components, soldered sensitive connections between components, had only one power input, and was aesthetically pleasing to look at.

For the purpose of this guide, I will refer to the prototype as Prometheus v1 and finished one (I am currently using) as Prometheus v2.

---
### [Prometheus v1](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-1)
[![version1](https://78.media.tumblr.com/76f6b703325b9a30ae582988a6c8926c/tumblr_p27f80aH6b1s5a4bko1_1280.jpg)](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-1)

---
### [Prometheus v2](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-2)
[![version2](https://78.media.tumblr.com/4c89a9ebb14b5a4729767dd59eb63ec9/tumblr_p27fg0mor71s5a4bko1_1280.jpg)](https://github.com/gilgameshskytrooper/prometheus/wiki/Prometheus-Version-2)