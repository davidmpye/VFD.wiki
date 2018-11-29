Orientate the board as follows:
[[/images/board.jpg|PCB]]

**Note: All components, except the VFD tubes and the LEDs are mounted on the underside of the board, as shown in the photo above - where the silkscreen 'footprints' are drawn.**

## IC sockets

First, fit and solder the 8 x 18-pin sockets for the VFD driver ICs, as shown below.  Make sure the orientation is correct - the cutout on the socket top edge faces away from the edge of the board, matching the outline of the silkscreen.

[[/images/IC_socket_closeup.jpg|ALT TEXT]]

## Shift register ICs.

Next, insert the 74HC595 shift register ICs and solder into place, again making sure the orientation is correct.  The cutout on these ICs should face the edge of the board, as shown by the silkscreen outline.   It is worth soldering a few pins on each chip at a time to avoid overheating them, if you are not a quick solderer.  
** Note: These are the opposite way round to the driver ICs:  **

[[/images/ShiftICs_closeup.jpg|ALT TEXT]]

## Decoupling capacitors

Install the 8 ceramic 100nF capacitors (labelled 104) (C1 to C8) and solder them into place. They can be installed either way round.
[[/images/caps_closeup.jpg|ALT TEXT]]

## IN4148 Diode

Install the IN4148 Diode (labelled D9), ensuring that the diode is correctly orientated.  The black line on the diode body should line up with the white line on the PCB silkscreen.
[[/images/diode_closeup.jpg|ALT TEXT]]

## Resistors

Install the resistors as follows:

* R1-R4 are 10K ohm resistors (colour code brown black orange gold)
* R5 is a 22k ohm resistor. (colour code red red orange gold)
* R7 and R8 are 4k7 ohm resistors. (colour code yellow violet red gold)

## Push button switches

Install the four pushbutton switches (SW1, SW2, SW3, SW4) on the board and solder into place.

[[/images/switches.jpg|ALT TEXT]]

## Real-time clock module

Carefully bend the right-angled pins already soldered to the RTC board so they are straight.  Then, solder another four-pin section of pin header on the remaining holes, so the RTC board looks like this:

[[/images/rtc_pins.jpg|ALT TEXT]]

Then, insert it onto the RTC module space, with the coin cell uppermost (away from the board) and solder in to place.


## Boost converter for 25V supply for anodes

Solder four individual pins from the pin header strip into each of the holes on the boost converter board (the small blue board with the micro USB socket on. (the micro USB socket is not used in this design). 

[[/images/boost_converter_with_pins.jpg | ALT TEXT]]

Then, solder it into place on the board:

[[/images/boost_converter_in_situ.jpg | ALT TEXT]]

## Buck converter for 1.5V supply for cathode heaters

Now, repeat the process to mount the buck converter:

(Note the buck converter has two holes in each corner. Technically you can use whichever seem most convenient for mounting). The photo below shows the holes I chose to use.  Once you have soldered the pins in, mount the buck converter as shown below and solder in to place:

[[/images/buck_converter_in_situ.jpg | ALT TEXT]]

## USB socket

Insert the USB socket onto the board, and solder the two big retaining lugs, as well as the four pins, so it sits as shown in the picture above.

## WEMOS board

Inside the small bag containing the WEMOS board are a row of female pin headers. Use the pair with the short protruding pins (the long-legged ones are not required for this project). Solder these onto the PCB:

[[/images/wemos_header_socket.jpg| ALT TEXT]]

Next, push the rows of pin header strip in to the female socket strips:

[[/images/wemos_socket_with_pins.jpg| ALT TEXT]]

Now, mount the wemos board on top of the row of pins, and carefully solder the pins to the Wemos board. 

[[/images/wemos_socket_with_pins.jpg| ALT TEXT]]

This requires care as there are some small components near the pins.

[[/images/wemos_on_socket.jpg| ALT TEXT]]




## Set buck/boost voltages
## APA106 programmable RGB LEDs
## VFD tubes
## Insert the driver ICs into their sockets