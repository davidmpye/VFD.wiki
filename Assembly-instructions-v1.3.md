# Check you have the correct board - these instructions are for v1.3 PCBs.

Orientate the board as follows:
[[/images/board_v1.3.jpg|PCB]]

**Note: Most components, except the VFD tubes, 6 resistors, and the LEDs are mounted on the underside of the board, as shown in the photo above - where the silkscreen 'footprints' are drawn.**

## IC sockets

First, fit and solder the 8 x 18-pin sockets for the VFD driver ICs, as shown below.  Make sure the orientation is correct - the cutout on the socket top edge faces away from the edge of the board, matching the outline of the silkscreen.  These need to be installed in the footprints labelled:  U4, U5, U6, U10, U11, U12, U16, U17

[[/images/IC_socket_closeup.jpg|ALT TEXT]]

## Shift register ICs.

Next, insert the 74HC595 shift register ICs and solder into place, again making sure the orientation is correct.  These need to be installed in the footprints labelled U1, U2, U3, U7, U8, U9, U14, U15.

  The cutout on these ICs should face the edge of the board, as shown by the silkscreen outline.   It is worth soldering a few pins on each chip at a time to avoid overheating them, if you are not a quick solderer.  
** Note: These are the opposite way round to the driver ICs:  **

[[/images/ShiftICs_closeup.jpg|ALT TEXT]]

## Decoupling capacitors

Install the 8 ceramic 100nF capacitors (labelled 104) (C1 to C8) and solder them into place. They can be installed either way round.  Once soldered in to place, trim off the excess wire legs.
[[/images/caps_closeup.jpg|ALT TEXT]]

## IN4148 Diode

Install the IN4148 Diode (labelled D9), ensuring that the diode is correctly orientated.  The black line on the diode body should line up with the white line on the PCB silkscreen.
[[/images/diode_v1.3.jpg|ALT TEXT]]

## Resistors

Install the following resistors *on the top side of the board* as follows:

* R1-R4 are 10K ohm resistors (colour code brown black orange gold)
* R7 and R8 are 4k7 ohm resistors. (colour code yellow violet red gold)

Now, turn the board over, and install R5 on the underside.

* R5 is a 22k ohm resistor. (colour code red red orange gold)

They can be installed either way round.

[[/images/resistors_v1.3.jpg]]

## Push button switches

Install the four pushbutton switches (SW1, SW2, SW3, SW4) on the board and solder into place.

[[/images/switches_v1.3.jpg|ALT TEXT]]

## Real-time clock module

The RTC board (as supplied) is shown below:

[[/images/rtc_original.jpg|ALT TEXT]]

Carefully bend the right-angled pins already soldered to the RTC board so they stick up vertically from the board.  

Then, solder another four-pin section of pin header on the remaining holes, so the RTC board looks like this:

[[/images/rtc_pins.jpg|ALT TEXT]]

## Optional step:

If you are using a transparent case for your clock, you may wish to remove the small surface mount red LED from the RTC board to avoid the light pollution effect.  If so, this is circled in red above, and can be removed by heating each end carefully with a soldering iron and sliding it off its' pads.

Then, insert it onto the RTC module space, with the coin cell uppermost (away from the board) and solder in to place:

[[/images/rtc_v1.3.jpg|ALT TEXT]]


## Boost converter for 25V supply for anodes

Solder four individual pins from the pin header strip into each of the holes on the boost converter board (the small blue board with a pin-hole in each corner and a micro USB socket. (the micro USB socket is not used in this design). 

[[/images/boost_converter_with_pins.jpg | ALT TEXT]]

Then, solder it into place on the board:

[[/images/boost_v1.3.jpg | ALT TEXT]]

## Buck converter for 1.5V supply for cathode heaters

Now, repeat the process to mount the buck converter.  Note the positioning and orientation. (OUT+ pin goes to Vout, and IN+ goes to the hole labelled Vin).  It is mounted over where the resistors are soldered through the board, so make sure their legs are cut short so they do not touch the bottom of the buck converter board when it is installed.

Once you have soldered the pins in, mount the buck converter as shown below and solder in to place:

[[/images/buck_v1.3.jpg | ALT TEXT]]

## USB socket and polyfuse

Insert the USB socket onto the board, and solder the two big retaining lugs, as well as the four pins, so it sits as shown in the picture below.

Insert the yellow polyfuse in the place labelled F1.  It can go either way round.

[[/images/usb_and_polyfuse_v1.3.jpg | ALT TEXT]]

## WEMOS board

Inside the small bag containing the WEMOS board are a row of female pin headers. Use the pair with the short protruding pins (the long-legged ones are not required for this project). Solder these onto the PCB:

[[/images/wemos_header_socket_v1.3.jpg| ALT TEXT]]

Next, push the rows of pin header strip in to the female socket strips:

[[/images/wemos_pins_v1.3.jpg| ALT TEXT]]

Now, mount the wemos board on top of the row of pins, and carefully solder the pins to the Wemos board. 

[[/images/wemos_in_situ_v1.3.jpg| ALT TEXT]]

This requires some care as there are some small components near the pins.

## Set buck/boost voltages

Plug in a suitable USB A->B cable, and a USB power source capable of delivering 2Amps.  You might notice a small high pitched whine from the boost converter - this is not unusual.

Adjust both converters as follows:

Measure the voltage between the two points circled in RED on each board. (You can use the body of the USB socket or another convenient point to measure as GROUND if easier).  

For the boost converter (the board with the potentiometer circled in green on the photo) turn the pot to adjust the measured voltage to 25v (note that clockwise turns increase voltage, anticlockwise decreases it).

For the buck converter (the converter by the switches, with its' potentiometer circled in purple), carefully adjust the potentiometer to set the voltage to 1.5V (+/- 0.1V).  (note that clockwise turns increase voltage, anticlockwise decreases it).
 
Once these are set, it is worth putting a small dot of nail varnish on each of the potentiometers to fix them, and reduce the chance of them moving.
[[/images/vadj_points_v1.3.jpg| ALT TEXT]]

## APA106 programmable RGB LEDs

Now, mount the 8 programmable LEDs. These go on the other side of the board from all the components so far. ** It is very important to install them the correct way round. **   Look at the silkscreen on the board, as shown here:
[[/images/led_markings.jpg| ALT TEXT]]

The LED body has a straight edge on, and the LED should be installed so the straight edge is next to the letter E.   

Also, the LED legs are different lengths.  The outer of the two longer legs should go into the the *SQUARE* pad on the PCB.

**NOTE THAT EACH LED IS THE OPPOSITE WAY ROUND FROM THE ONE BEFORE**  

Do not mount the LEDs flat to the circuit board, they should stick up by ~3mm, as shown in this picture:

[[/images/led_spacing.jpg| ALT TEXT]]

You can power the board before soldering the LEDS to make sure they are the right way round - they should light up BLUE.

Once you are happy they are correctly spaced, and as vertical as possible, carefully solder them into place, then clip the legs neatly.  The pins are fairly close together, so inspect carefully to make sure there are no accidental solder bridges between them.

**NB: On V1.1 boards, there is no E marking, so it is necessary to go by the square pad as described above**

## Install the LDR (light dependent resistor)

On the upper side of the board, towards the back side, is a space for a light-dependent resistor: R6.   This will be mounted on two short trailing wires, as supplied in the kit, so it can sit out of the front of the clock case, looking into the room, to sense the ambient light level.

Cut the LDR 'legs' to around 1cm in length, and solder one of the black wires to each leg.  Then, slide on the supplied heatshrink pieces so they cover the exposed leg and solder joints, and use a lighter or similar to shrink them down to size, ensuring no bare metal is exposed.   The LDR will be mounted on the front centre of the case, with the wires running through the middle pair of tubes.  Adjust the length of the wires to enable it to sit in this position (be a little generous) and cut them to length, strip the ends, and solder into the two LDR R6 holes on the top side of the main PCB.   It can be installed either way round - polarity is not important.

This photo shows the trailing wires and the intended location of the LDR in the completed case:

[[/images/case_and_front.jpg | ALT TEXT]]
## Pre-tube installation test

Now is a good time to check that the WeMOS and supporting circuitry are all working properly.
Power up the board using a USB B cable and a PSU capable of 2A at 5V. After a few seconds (up to 10secs the first time) you should see the LEDs come on in a rainbow effect.  If so, you're all good to proceed to installing the tubes.

## VFD tubes

Before installing the tubes, it is worth double checking the buck and boost voltages are still set accurately, as the tubes will be damaged if the voltages are too high.

Look at the base of one of the tubes - you will see a gap where a wire is not installed.  This will help you orientate the tube correctly, as there is also a missing pad on the top side of the board where the tube will be installed.   The tube should be installed so it is facing forwards - ie the number points towards where the word 'FRONT' is printed on the board.  It is often easier to insert the leads either side of the 'gap' first with the tube horizontal:

[[/images/vfd_first_legs.jpg| ALT TEXT]]

Then, work around the tube, installing the rest of the legs carefully:

[[/images/vfd_more_pins.jpg| ALT TEXT]]

Once all the pins are in place, gently bend the tube upright, and guide it down so it sits resting on the LED:

[[/images/vfd_all_pins_in.jpg | ALT TEXT]]

Straighten the legs as much as possible, and make sure they are not touching.

Now, carefully clip the two halves of one of the bases together around the tube - you can move the tube up to make this easier.  It is easiest so the two joins of the base are either side of the tube rather than back to front. Then lower the tube into place so it sits on the base.  Splay the VFD legs under the circuit board to hold the tube in place.  The tube should look like this:

[[/images/vfd_on_base.jpg | ALT TEXT]]

Once you are satisfied that it is firmly held against the base, and it is vertical, solder the wire legs on the underside of the board to hold it in place. 

Now, unclip the 3d printed tube base, check none of the VFD wire legs are touching or too close to each other. Now replace the VFD base.  You can secure it with a tiny dot of superglue or similar to join the two halves together, or wrap it with a trimmed strip of black insulation tape to stop the two halves from separating.  Finally, using a sharp pair of side cutters, cut off the excess wire legs on the underside of the board.

Repeat the above process to mount all eight VFD tubes.

## Insert the driver ICs into their sockets
The supplied drivers may be either UDN2981 or TD62783 - these are fully interchangeable.  
Insert each of the VFD driver ICs into the sockets on the board and push firmly into place. Make sure they are inserted the right way round.  The notch on the chip housing should point AWAY from the edge of the board.

## Pre-power on test

Check over the board before powering it on, looking for accidental solder bridges or shorts.  These are most common on the LED mounting points as these are quite close together.

## Test

Supply 5V to the USB B socket from a wall-charger or USB powerpack (make sure it is 2A capable), and you should see the clock power up, and start displaying 12 00 00.

[[/images/completed_board.jpg | ALT TEXT]]

## The case

Identify the pieces of the case:

* Bottom: The large rectangular piece without any tube-holes cut out
* Top: The large rectangular piece without any tube-holes cut out
* Back: Long thin piece, with square cutout for the USB hole, and four labelled holes for the pushbuttons to protrude from.
* Front:  Long thin piece, with small semi-circular cutout for the light dependent resistor to sit in.  Cutout goes at the TOP.
* Sides: Smaller pieces, both identical.

### Note, the images of this case show a 6-tube clock rather than the 8-tube model, but the assembly process is identical.

1. Take the base section of the case (the largest piece, without the holes cut out for the tubes).  Insert the 6xM4 bolts through the holes, and rest it on the work surface with the bolts sticking up.  Then, place one of the wooden spacers over each of the bolts:

[[/images/case_bottom_with_spacers.jpg | ALT TEXT]]

2. Place the clock PCB on top of the bolts and spacers.

[[/images/case_main_pcb_on_spacers.jpg | ALT TEXT]]

3. Position the sides and engage them gently into the slots in the base, and with each other at the corners.  You may have to lift the prevous piece up slightly to get the corner notches to engage.  Note: The back piece should have the letters A B C D facing rearwards (so they will be visible when the clock is assembled, and the front piece should have the semi-circular cutout at the TOP.  Ensure that the four buttons on the PCB stick out through the holes on the rear panel cutout.

4. Next, position the light dependent resistor into the semicircular notch on the front piece:

[[/images/case_and_front.jpg | ALT TEXT]]

5. Place one of the individual spacer rings on top of each bolt:

[[/images/case_with_spacer_ring.jpg | ALT TEXT]]

6. Gently lower the top part of the case into place, and ensure that it engages with the notches on all four sides.  Adjust the position of the light dependent resistor so it is sandwiched in the semicircular cutout as shown below:

[[/images/case_ldr_in_final_pos.jpg | ALT TEXT]]

7. Insert a domed nut on to each bolt and gently tighten, ensuring all the slots of the case pieces remain engaged, and the LDR remains in the correct location.

Finished!

You can then set the date and time as discussed in the User manual section.  Enjoy!