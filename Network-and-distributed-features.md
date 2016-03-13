Hyperion now supports a number of options to communicate with LEDs over a network as well as more complex distributed multi-instance deployments

## Control hyperion using the json interface
See hyperion-remote for more details.
You can also open your own tcp connection to drive hyperion

## UDP led device support
Hyperion supports a UDP based led device type. LED data is simply sent as udp packets to a unicast or multicast address.
Protocol 0 simply sends raw led data in RGBRGB in binary
Protocol 2 uses a basic header to specify the starting led number in case you exceed the MTU
This works great with an ESP8266 based led string receiver like this: https://github.com/penfold42/stuff/blob/master/ESP-udp-neo.ino

## UDP listener "effect"
This listens on the specified UDP port and is compatible with protocol 0 above

## json message forwarding
To be documented

## protobuffer forwarding
To be documented