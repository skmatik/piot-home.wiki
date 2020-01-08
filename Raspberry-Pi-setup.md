# Raspberry Pi setup
## Raspbian headless installation
* download Raspbian lite
* download Balena Etcher portable
* upload Raspbian using Balena Etcher to SD card
* re-plug SD card, create empty file 'ssh' on FAT partition of SD card
* plug SD card into Raspberry PI, connect the ethernet cable and USB power
* use putty to connect to raspberrypi.local with login: pi/raspberry

## Expand filesystem 

* to ensure all SD card is used
* type: `sudo raspi-config`
* select Advanced Options -> Expand filesystem

## Additional software installation

* vim: `sudo apt-get install vim`
* wiringpi: `sudo apt-get install wiringpi`
* cmake: `sudo apt-get install cmake`
* i2ctools: `sudo apt-get install i2c-tools` 

## Enabling I2C bus

* type: `sudo raspi-config`
* select Interfacing options -> I2C
* confirm
* to test, type: `gpio i2cd`

## Enabling 1-wire buss

* type: `sudo raspi-config`
* select Interfacing options ->1-Wire
* confirm
* to test, type: `ls /sys/bus/w1/devices/`

## Enable serial port

* type: `sudo raspi-config`
* select Interfacing options -> Serial 
* Login shell accessible over serial -> No
* Serial port hardware enabled -> Yes

## Install git

* `sudo apt-get install git`

## Install Paho MQTT Client

* `sudo apt-get install libssl-dev`
* `git clone https://github.com/eclipse/paho.mqtt.c.git`
* `cd paho.mqtt.c`
* `make`
* `sudo make install prefix=/usr`

## Disable HDMI

* `sudo vi /etc/rc.local`
* add `/usr/bin/tvservice -o` above line `exit 0`

