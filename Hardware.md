There are numerous possibilities for connecting a string of LEDs to the Raspberry Pi. What the best connection is depends on type of hardware. 
Hyperion supports the following connections:

- SPI: Used to directly connect Lightberry, LPD6803, LPD8806, APA102, and WS2801 strips.
- USB: Used for AdaLight, Lightpack, Paintpack, and SEDU  
- GPIO: Used to connect with Pi-Blaster 
- [UART: Used to directly connect WS2812b (The setup turned out to be unstable)]
- WS2812b: Used to directly connect WS2812b and compatible led devices

<h4>Serial Peripheral Interface (SPI)</h4>
If you have a Lightberry this should be easy. The led string comes with everything required to confortably connect your leds to your RPi (see [LightBerry](http://lightberry.eu)).  
If you only have a string of LPD6803, LPD8806, APA102 or WS2801 leds the easiest way to connect and control them is via the SPI device. The diagram below  shows how the led string connects to the GPIO header. 
![Connection WS2801 to Pi](hardware_ws2801_connection.png)
*original from [adafruit.com](http://learn.adafruit.com/light-painting-with-raspberry-pi/hardware)*

Note that we prefer a separate power supply for the Pi and the led string in contradiction to what the original Adafruit image shows. The reason for this is that the requested current can vary from near 0.0A (all leds off) to 2.6A (50 leds full white) in a short time. The Raspberry Pi requires a stable input voltage which means that a high quality power supply is needed, or a separate power supply for the Pi and the leds.

<h5>Buffering the data lines?</h5>
Most people connect their led string directly to the GPIO of the Raspberry Pi. This appears to be working for (almost?) all people. According to the [datasheet of the WS2801](http://www.adafruit.com/datasheets/WS2801.pdf) the data lines require 0.8*Vdd (= 4V for 5V led strings) for an input voltage to be considered as a high bit. This means that the 3.3V output of the GPIO is below the specs. Therefore, we decided to insert a line buffer between the GPIO and the led string based on a simple 74HCT series IC (using cascaded NAND (74HCT00), OR (74HCT32), or AND (74HCT08) ports). Note that it is important to use a chip from the HCT version as these are compatible with the 3.3V outputs of the Pi. A similar solution providing the same kind of buffering can be obtained from [HackerspaceShop.com](http://www.hackerspaceshop.com/raspberrypi-ws2801.html) and probably also from other shops. Below is a picture of the schematic and pcb layout we created and some photos of the result (click [here](Eagle_SpiBuffer.zip) to find the Eagle files). We added the option to power the pi using the power supply of the leds by placing an additional fuse, but due to a very bad Chinese power supply we decided to power the Pi and the leds separately and omit the fuse.

![GPIO adapter schematic](adapter-schematic.png)
![GPIO adapter PCB](adapter-pcb.png)
![GPIO adapter](gpio-adapter-1.jpg)
![GPIO adapter](gpio-adapter-2.jpg)
![GPIO adapter](gpio-adapter-3.jpg)

<h4>Universal Serial Bus</h4>
AdaLight, Lightpack, Paintpack, and SEDU connect through the USB. There are differences in the actual communication protocol. For all connection is straight forward; plug in and "Go Go Go".

<h4>UART</h4>
**DISCLAIMER: THE CURRENT SOLUTION IS NOT YET STABLE AND CONTAINS NOTICABLE GLITCHES**

The solution was found unstable and is therefor discussed on another page (see [Ws2812b](Ws2812b)).

<h4>UART Ws2812b</h4>
In the newer versions you can use the special driver for Ws2812b to run compatible leds.
The device-config should look like that:

    "device" :
	{
		"name"       : "MyPi",
		"type"       : "ws2812b",
		"colorOrder" : "rgb"
	},

Connect the data line of the leds to the pin 12 (GPIO 18) of your raspberry pi, most people put a resistor (100-300 Ohm) between the leds and the pi for less ringing.
[More info](https://github.com/tvdzwan/hyperion/issues/6)

<h4>General Purpose IO</h4>
The Raspberry Pi is equipped with several pins that serve as General Purpose IO. By switching them on and off very quickly a PWM (Pulse Width Modulation) can be created. By varying the ratio between the on and off time (aka Duty Cycle) the brightness of connected leds can be controlled. This does not however allow control of the color of the attached leds. To perform the PWM on the RPi Hyperion relies on Pi-Blaster (see [Pi-Blaster](http://marks-space.com/2013/09/23/software-pwm-on-a-raspberry-pi/)).

<h4>Physical mounting</h4>
<h5>Strips</h5>
The easiest 'mounting' is when you bought a flat led strip. These can simply be pasted to your TV with some double sided tape. Some of these strips even come with tape for this purpose. The difficulty with these strips is connecting the corners. This requires some extra soldering. 

There are actual corner connectors (or connection cables) available but I have no experience in their use and do not know how well they work. These have the potential to make your live really easy.
<h5>Frame</h5>
Attaching the leds behind the TV can be done in many ways: from simple cardboard frames to solid frames from aluminum profiles. We have chosen to create our frame from tubes for electrical wiring. An advantage of this method is that the leds (not the ones in the corner) can be turned a little to adjust the angle in which they are mounted. A photo showing the result is shown below.
![Led frame](ledframe.jpg)
