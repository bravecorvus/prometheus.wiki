> *Note, Prometheus has been thoroughly tested on Raspberry Pi 3B. Although there is no reason why it shouldn't work on other devices as well, I cannot guarantee it will work on your device if it is not Raspberry Pi 3B.*

# Install Prometheus Dependencies on the Raspberry Pi

First, you need VLC which prometheus uses to play sound files.

```
sudo apt install vlc-nox
```

However, since you are using the command `cvlc` from `rc.local`, you will also need to enable root to be able to execute it (since by default, VLC does not allow the root use to start the app)
```
sudo apt install bless
sudo bless $(which cvlc)
sed -i 's/geteuid/getppid/' $(which cvlc)
```
*Prometheus comes with an example sound file which it can play using VLC. You can change the sound by uploading a new sound file from the front-end UI.*

# NCS314 Nixie Clock

You first need to download [Arduino IDE](https://www.arduino.cc/en/Main/Software). Next, download and open the modified NCS314 Sketch located [here](https://raw.githubusercontent.com/gilgameshskytrooper/prometheus/master/NCS314/NixieClockShieldNCS314HW1.1.ino).
> *Note, my particular clock was hardware version 1.1. If you have a different model, or different make entirely, you will need to modify the source code to read in the time (and LED if you want). If you need pointers on what I modified, the original NCS314 sketch for hardware version 1.1 is located [here](https://raw.githubusercontent.com/afch/NixeTubesShieldNCS314/master/Frimwares/Source%20code/Hardware%20Version%201.1%20(HW1.1)/NixieClockShieldNCS314HW1.1.ino).