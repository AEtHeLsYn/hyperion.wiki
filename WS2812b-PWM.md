In the newer versions you can use the special driver for Ws2812b to run compatible leds.
See
The device-config should look like that:

    "device" :
	{
		"name"       : "MyPi",
		"type"       : "ws2812b",
		"colorOrder" : "rgb"
	},

Connect the data line of the leds to the pin 12 (GPIO 18) of your raspberry pi, most people put a resistor (100-300 Ohm) between the leds and the pi for less ringing.
[More info](https://github.com/tvdzwan/hyperion/issues/6)