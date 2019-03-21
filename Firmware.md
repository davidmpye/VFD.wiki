The firmware for this project is maintained using [Platform.io](https://platformio.org/) and uses the Arduino library framework.

The firmware for the project is available under GPL v3 (or later) [here](https://github.com/davidmpye/VFD/tree/master/firmware)

You need to use the 'latest' version of the Arduino core for ESP8266 from Github - if you use the 'stable' version, you will run into problems with the bottom-lit LEDs flickering randomly.

**Do not try to program the Wemos D1 Pro Mini while it is connected to the clock master PCB.**
   
**Power off the clock, remove the D1 Pro Mini, upload the new firmware, and put it back into place.**

A precompiled binary of the firmware is available here (for the 8 tube version of the clock):

https://github.com/davidmpye/VFD/blob/master/firmware/precompiled/firmware.bin

You can upload this using:

> esptool.py write_flash -fs 1MB -fm dout 0x0 firmware.bin

