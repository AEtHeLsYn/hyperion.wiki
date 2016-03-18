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
Hyperion receives JSON formatted messages to control hyperion.
You can control e.g. color settings, effects, static color or retrieve information like "which effects are available".

If you want to control multiple hyperions (exactly: hyperiond binary) with one e.g. android app or hyperion-remote you can use JSON message forwarding.


### Configuration:
All incomming messages are retrieved by jsonserver:
```
"jsonServer" : { "port" : 19444	},
```

This messages will be forwarded to any host defined by "forwarder":
```
"forwarder" : {
  json : ["127.0.0.1:20444" , "192.168.178.1:19444"]
},
```
Multiple destinations are comma separated like the example above.

Please keep an eye on the ports. Avoid using same ports for different hyperiond on localhost. Also don't use ports that are used by other services like hyperion protoserver, boblight or system services.


## protobuffer forwarding

Hyperion receives (google-) ProtoBuffer  messages to show "ambi light". Proto-Messages mainly used for sending image frames (/screenshots) from a sender (a grabber like hyperion-v4l2) to hyperion daemon (hyperiond).

If you want to control multiple hyperions (exactly: hyperiond binary) with one e.g. android app or hyperion-remote you can use JSON message forwarding.


### Configuration:
All incomming messages are retrieved by jsonserver:
```
"jsonServer" : { "port" : 19444	},
```

This messages will be forwarded to any host defined by "forwarder":
```
"forwarder" : {
  json : ["127.0.0.1:20445" , "192.168.178.1:19445"]
},
```
Multiple destinations are comma separated like the example above.

Please keep an eye on the ports. Avoid using same ports for different hyperiond on localhost. Also don't use ports that are used by other services like hyperion jsonserver, boblight or system services.

