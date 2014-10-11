# Welcome to the GarageOpenerR1 wiki!

## Purpose
Control garage motor from a smartphone or any device able to browse a webpage (with AJAX!).
The project was started as I only had one remote for my garage. How fun was it to buy a second one? Not enogh.
My target was to be able to control and monitor my garage door from my smartphone. I haven't put any fancy security around it as the RPi is not exposed outside of my LAN. Thereby I rely on VPN to access the web page. Using an Android smartphone it's very easy to both setup a VPN and add a webpage to my homescreen.

## Background
Along the way I bought a number of stuff for my freshly acquired Raspberry Pi: a few cables, a T-cobbler, some leds, a one-relay module, a eight-relays module and so on. I'm in no way an electronician and this proved very instructive. To buy the extra hardware Amazon and Ebay are your best friends.

The current state of the project includes following hardware :
- A [Raspberry Pi model B](http://www.raspberrypi.org/) running [Raspbian Wheezy 2014-09-09](http://www.raspbian.org/) with latest updates
- An 8GB SD Card to hold the OS, files and so on
- Two zinc alloy garage reed switches to detect open/close state
- One 3v relay module to send commands to the door motor (mine has a built-in LED to monitor the relay state, very handy!)
- A breadboard and 2 momentary switches to simulate the door on my desk
- A wifi dongle to remove extra cabling when it'll be hanging from the garage ceiling

A limitation I still have is that I don't know when the door is halfway, stopped or still moving. This is also why I'd like to later add an old webcam to stream from inside the garage.

## Software stack
The software relies on [Python](https://www.python.org/), [Flask](http://flask.pocoo.org/) and [WiringPi GPIO module](http://wiringpi.com/the-gpio-utility/).
Since I'm still learning about all that stuff, I started from the tutorial [Raspberry Pi control from mobile device or desktop web browser ](http://electronicsbyexamples.blogspot.be/2014/02/raspberry-pi-control-from-mobile-device.html) published by Frédérick Blais.
The current software is composed of :
- An HTML template file containing some [jQuery Mobile](http://jquerymobile.com/) code and controls
- A Python Pins module to access the GPIO of the Raspberry Pi
- A Python go module to run Flask and support the AJAX queries

## Test bed
My test bed is pretty simple, a RPi, a relay and two switches. To hold things tight, a few ties is all you need. Here is a picture of it.
![Test bed](http://i61.tinypic.com/noxzl1.jpg)