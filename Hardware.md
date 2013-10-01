This page describes how the leds are connected to the Raspberry Pi

<h4>Electrical connections</h4>
The leds are connected to the SPI interface of the Raspberry Pi. The diagram below (original from adafruit.com) shows how the led string connects to the GPIO header. Note that we prefer a separate power supply for the Pi and the led string in contradiction to what the [original Adafruit image](http://learn.adafruit.com/light-painting-with-raspberry-pi/hardware) shows. The reason for this is that the requested current can vary from near 0.0A (all leds off) to 2.6A (50 leds full white) in a short time. The Raspberry Pi requires a stable input voltage which means that a high quality power supply is needed, or a separate power supply for the Pi and the leds.
![Connection WS2801 to Pi](hardware_ws2801_connection.png)

<h4>Buffering the data lines?</h4>
http://www.hackerspaceshop.com/raspberrypi-ws2801.html

<h4>Physical mounting</h4>
Attaching the leds behind the TV can be done in many ways: from simple cardboard frames to solid frames from aluminum profiles. We have chosen to create our frame from tubes for electrical wiring. A photo showing the result is shown below.
![Led frame](ledframe.jpg)