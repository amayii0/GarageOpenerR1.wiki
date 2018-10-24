# Welcome to the GarageOpenerR1 wiki!

## Introduction
This is part of an instructable. Please see it at : https://www.instructables.com/id/Garage-Door-Opener-Using-a-Raspberry-Pi/

## Purpose
Control garage motor from a smartphone or any device able to browse a webpage (with AJAX!).
The project was started as I only had one remote for my garage. How fun was it to buy a second one? Not enough.
My target was to be able to control **and** monitor my garage door from my smartphone with a single page. I haven't put any fancy security around it as the RPi is not exposed outside of my LAN. Thereby I rely on VPN to access the web page. Using an Android smartphone it's very easy to both setup a VPN and add a webpage to my homescreen. All i needed was the software for it.

## Some background
### What I found online
As a programmer, I like to reuse tutorials or already "production level" code. In this case I wasn't happy with what I found :
* [Raspberry Pi Garage Door Opener](http://www.instructables.com/id/Raspberry-Pi-Garage-Door-Opener/?ALLSTEPS) by quartarian. Where I started, a simple button to command the relay. No open/close buttons, no feedback. It was anyway very helpful to understand the concept around dedicated RPi to control a motor from a relay. The cabling I use now is still the same for the command part.
* [Raspberry Pi Garage Door Opener with GaragePi ](https://coderwall.com/p/jsd5mw) by Chase Chou. Same kind of setup but using an extra wireless remote. I wasn't willing to kill my only remote. It proved to anyway use the same kind of electrical setup for the command part. Along the way I learnt about [WebIOPi](https://code.google.com/p/webiopi/) to check my GPIO over a webpage. That's were I also learnt about putting a shortcut to my Android homescreen. It also started to light the idea of relying on services, after all, I want it to be reliable.
* [Making Your Garage Door Email, Tweet, or SMS: Part 1](http://www.richlynch.com/2013/07/27/pi_garage_alert_1/) By Richard L. Lynch. This one added the idea to use a Magnetic Sensor to control the door state. However I haven't used much as I wasn't building an alarm system but a command/monitor system.
* [Completely Wireless Garage Door Opener / Security Cam](http://www.raspberrypi.org/forums/viewtopic.php?f=37&t=60164) by DeckerEgo. This made me better aware about webcam streaming to monitor the door. I still have to put some effort into that. Maybe I'd have to recycle a USB hub or fetch another webcam.
* [Raspberry Pi control from mobile device or desktop web browser](http://electronicsbyexamples.blogspot.be/2014/02/raspberry-pi-control-from-mobile-device.html) by Frédérick Blais. This is now my base for the software stack. It uses Flask to run a very simple web page along with AJAX. This is premium to me as it provides real-time monitoring and command options. Read below.

### About my RPi
As I'm still learning about the RPi and electronical stuff in general, I bought a number of stuff for my freshly acquired Raspberry Pi: a few cables, a T-cobbler, some leds, a one-relay module, a eight-relays module, a LCD display and so on. I'm in no way an electronician and this proved very instructive. To buy the extra hardware Amazon and Ebay are your best friends.

The current state of the project includes following hardware :
- A [Raspberry Pi model B](http://www.raspberrypi.org/) running [Raspbian Wheezy 2014-09-09](http://www.raspbian.org/) with latest updates
- An 8GB SD Card to hold the OS, files and so on
- Two zinc alloy garage reed switches to detect open/close state
- One 3v relay module to send commands to the door motor (mine has a built-in LED to monitor the relay state, very handy!)
- A breadboard and 2 momentary switches to simulate the door on my desk
- A wifi dongle to remove extra cabling when it'll be hanging from the garage ceiling

A limitation I still have is that I don't know when the door is halfway, stopped or still moving. This is also why I'd like to later add an old webcam to stream from inside the garage. Probably I'll actually add some sensor to monitor the motor itself.

## Software stack
### General stuff
The software relies on [Python](https://www.python.org/), [Flask](http://flask.pocoo.org/) and [WiringPi GPIO Python module](http://wiringpi.com/the-gpio-utility/). As explained in background, I started from the tutorial [Raspberry Pi control from mobile device or desktop web browser ](http://electronicsbyexamples.blogspot.be/2014/02/raspberry-pi-control-from-mobile-device.html) published by Frédérick Blais.
The current software is composed of :
- An HTML template file containing some [jQuery Mobile](http://jquerymobile.com/) code and controls
- A Python Pins module to access the GPIO of the Raspberry Pi
- A Python go module to run Flask and support the AJAX queries

What is present in the repository is the raw software. It's in no way fancy or overwhelm of features. It's just what I was able to achieve from what I've learned.

### Current interface
Currently the state for doors is read every 0.5s. Two switches are used for both open/close state. A relay is used to command the motor. Current code still outputs some debug. Below screen shot is from a Nexus 5.

![Version as of 2014-10-12](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/web-ui-01.png)

## Hardware - Alpha

### Test bed
My test bed is pretty simple, a RPi, a relay and two switches. To hold things tight, a few zip ties is all you need. Here is a picture of it. LAN cable is for desktop debug and WIFI dongle for garage use.
![Test bed with simulated magnetic switches](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Alpha-TestBed.jpg)

### Live system
RPi is connected to motor only for now, switches will follow. I must wait a bit to get my heat-shrinking tubing. I should also be more steady. Sorry for blur.
![RPi to motor, no magnetic switches yet](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Alpha-Live.jpg)
The blue, yellow and green cables on the left are for the magnetic switches.
* Blue is the GND
* Yellow and green are pins 18 (open state) and 27 (closed state).

## Hardware - Beta

### Test bed
This is now a direct cardboard with zip ties. The LCD and relay are also bundled.
The LCD is 20x4. First 2 lines display welcome and date/time. Last 2 lines cycle between pins states and network state (eth0/wan0 IPs). The door state line is a nice GFX to say :
* | | is open
* |-| is operating
* |.| is closed
![Network state](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-TestBed-01.jpg)
![Door state](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-TestBed-02.jpg)

### Fritzing schematics
Fritzing schematic with 20x4 I2C LCD, open/close switches and relay.
The only addition is the I2C LCD screen. I prefered that to the 18x2 I had.
![](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-Schema.png)

### Live system
The beta HW is now "production level" as it fits nicely in an old screws box. I kept one separator to host relay and misc cables while RPi stands at lower level.
You might notice the Synology on the right side, it is used to power the RPi directly.
By night with modem, switch and NAS.
![](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-Live-01.jpg)
Close view of screws box, the LCD shows door' state and Open/Close/Relay pinout.
![](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-Live-02.jpg)
By night, inner view from top.
![](https://github.com/amayii0/GarageOpenerR1/blob/master/wiki-resources/Beta-Live-03.jpg)