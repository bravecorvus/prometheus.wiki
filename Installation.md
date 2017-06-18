To Install from source, run the following commands:

```
$ sudo apt-get install git vlc-nox golang wget unzip
$ git clone https://github.com/gilgameshskytrooper/Prometheus.git
$ cd Prometheus/source/golang
$ go get github.com/robfig/cron
$ go get github.com/stianeikeland/go-rpio
```
Next, replace the email in [email](source/golang/public/json/email) to be the email you want to receive notifications if the IP changes. Then replace the lines 158-159 of main.go with a gmail address that Prometheus can use to send the notifications from. (If you use the [prebuilt binary](https://github.com/gilgameshskytrooper/Prometheus/releases), an email is already provided).

```
$ go build main.go
```

Now, Prometheus is ready to go. By default, I am using a Creative Commons Audio File, so replace with the one of your choice using the [web interface](https://github.com/gilgameshskytrooper/Prometheus/wiki/User-Interface-Tutorial)

Just execute the executable
```
./main
```

Bon voyage