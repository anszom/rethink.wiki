This page describes the format of the data exchanged over the UART interface between the ["modem"](LCW-007) and the appliance.

Various debug messages suggest that the packet should contain some kind of [TLV](https://en.wikipedia.org/wiki/Type%E2%80%93length%E2%80%93value) structure

# Packet format

An example packet looks like this:
```
byte-index: 00 01 02 03 04 05 06 07 08 .....
            04 00 00 00 65 01 01 01 02 AA 43 E6 CD
```

- byte0..byte3 - unknown, always 04000000
- byte4: `65` on modem->appliance messages, `87` on appliance->modem messages
- byte5 - unknown
- byte6 - unknown
- byte7 - likely a sequence number, increasing between requests, echoed on responses
- byte8 - length of payload
- byte9+ - payload
- last two bytes - crc16 (xmodem variant) checksum of all preceding bytes

#