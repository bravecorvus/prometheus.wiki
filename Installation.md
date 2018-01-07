*Note, Prometheus has been thoroughly tested on Raspberry Pi 3B. Although there is no reason why it shouldn't work on other devices as well, I cannot guarantee it will work on your device if it is not Raspberry Pi 3B.*

# 1. Install Dependencies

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
*Prometheus comes with an example sound file which it can play using VLC. You can change this from the front-end UI.*

# 2. Install Prometheus

## Easy Way
The easiest way to install Prometheus is by downloading the prebuilt executables provided here under Releases, unzipping them, and then putting them in `rc.local`

```
wget https://github.com/gilgameshskytrooper/prometheus/releases/download/v2.2.3/prometheus.v2.2.3.zip
unzip prometheus.v2.2.3.zip
rm prometheus.v2.2.3.zip
```
> In `/etc/rc.local`, add the following line at the end:
```
/[path_to_prometheus]/prometheus &
```
When you restart the Pi, prometheus will automatically run. *The `&` at the end is to ensure that bash runs prometheus, then sends it to a background in order to finish other boot processes.*

---
## Install From Source
Installing from source requires a few more dependencies.

### Golang and golang packages
```
sudo apt install golang
```
Then you need to add a GOPATH in `~/.profile` (or `~/.bashrc` if you prefer)
> Add the following lines to `~/.profile`
```
export GOPATH=/home/pi/go
export PATH=$PATH:$(go env GOPATH)/bin
```
Then, you need to add those environments to bash. *You only have to do this once. `~/.profile` is sourced every time you start a new instance of the bash shell.
```
source ~/.profile
```
Now that you have a Golang environment set up, get the packages Prometheus depends on.
```
go get github.com/robfig/cron
go get github.com/stianeikeland/go-rpio
go get github.com/jacobsa/go-serial/serial
```
> [`robfig/cron`](https://github.com/robfig/cron) is a library that provides an easy to use cron task interface (which Prometheus uses to run the alarm logic exactly once a minute (as well as the 1 second interval to send the time signal via serial USB to the Nixie Clock Arduino board).<br><br>
> [`stianeikeland/go-rpio`](https://github.com/stianeikeland/go-rpio) is a library that lets you work with the GPIO pins using golang. The code that directly uses `go-rpio` is located in [gpio/gpio.go](https://godoc.org/github.com/gilgameshskytrooper/prometheus/gpio).<br><br>
> [`jacobsa/go-serial/serial`](https://github.com/jacobsa/go-serial/tree/master/serial) is a library used send the time + LED color strings to the Arduino display logic board.

### Pull and Build Prometheus

```
git clone https://github.com/gilgameshskytrooper/prometheus.git
cd prometheus/
go build
```

### Automatically Run in Background
To run prometheus automatically in the background for every reboot, you will want to add it to `rc.local`.

> In `/etc/rc.local`, add the following line at the end:
```
/[path_to_prometheus]/prometheus &
```
When you restart the Pi, prometheus will automatically run. *The `&` at the end is to ensure that bash runs prometheus, then sends it to a background in order to finish other boot processes.*

---
With either method, Prometheus will run automatically when your Pi starts up.
Bon voyage