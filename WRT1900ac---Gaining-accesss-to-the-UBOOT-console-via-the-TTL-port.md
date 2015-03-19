# ***THIS PAGE IS A WORK-IN-PROCESS***

Since you landed here, you are trying to access the internal TTL port on your WRT1900ac.  This port with a correct adapter (USB-to-TTL) and a program like minicom, you will be able to gain access to router's boot console and then load and/or recover from a firmware issue.

This documentation is written AS IS (any spelling errors included ;-).  If you open your WRT1900ac,  you have voided any warranty there may have been.  If you break it, it is your fault, buy yourself another.  Using this information is for reference only.  It written conversationally to what I found in trying to gain access to TTL port and UBOOT console.  Again, this is for reference only and no warranty is implied.

### To gain access to TTL port

1. Remove the antennas.

2. Remove the feet.  Each foot has single screw holding it on and locking the case together.  Remove these screws and foot with them.  Be careful to keep track of the screws!  Though they look basically the same, the screws that go in to the blue legs are machine screws.  The one in the black legs are plastic (wood) screws.

3. Pull off the blue face.  This is little tricky because the blue section connects with the black section with plastic “clips” inside at the middle of the top and bottom.  You maybe able to squeeze it the blue section a little to help remove it.  I found pulling the two halves a part by force, using a blue leg and a black leg for leverage.  It is hard and when it releases it is quick and sudden.

4. Remove the top black section.  The top and bottom sections are again connected by plastic clips and they are TOUGH.  Best to start on sides where the sections meet.  The top section clips in to the bottom section.  By pushing the top in on the side and pull out the bottom you will be able to start separating the parts.

5. Get a knife or plastic wedge and start to pry the two sections a part with twisting action.  Once the side start to separate, insert the knife just behind the black leg and twist.  You should hear a POP.  You should then see the back separate at the top.  Slide the knife in there and twist again, another POP.  Now work across the back four more POP should be heard.  At this point the top and bottom should be separated.  Watch out for the black legs.  Notice that top is the outside of the leg and bottom as inside.  Also there is track for top to fit into the bottom.  This again is import when reassembling.

6. Remove the top completely.  In doing so you will have to unplug the two antenna leads.  There are small clip join the motherboard and they come right off.

7. At this point, removing the light guides from front is handy.  This way you will not have them in the way as you reassemble later connecting the antenna leads.  There are two black plastic clips on the bottom board on each end of the assembly.  Push them a little with your finger sideways and the should just pop down a little.  Once the clips have pop down a little, you will have space to slide the knife under one end a lift it up and the the other.  BE CAREFUL the actual LEDs are surfaces mounted to board.  You do not want to break them off!
  
### Creating a cable to connect to the TTL port

The TTL port is the white housing on the right hand side of board looking from the front (LED section).  The pins we care about from front to back is 1-Ground, 2-Rx and 4-Tx.

These pins are on a standard of 2mm pitch.  Most computer boards and hence connection jumpers use an older standard of 0.1in (2.54mm) pitch.  So finding a connector can be a little tough.  I found a few choices:
USB header converter: 2mm to 2.54mm used for newer micro ITX boards.  http://www.e-itx.com/acc-usb-254-adap.html Also found 2.54mm jumpers that can slide on the pins.  http://www.pololu.com/category/66/female-female-premium-jumper-wires

In the end though I used simple old phone wire, single copper core and a pin for sewing to make a connector/jumper/spring.  Strip about 4 inches of wire and wrap it tightly to the pointed end of the pin (3-4 wraps.  Cut off the excess.  I found the longer wire gave me the levage I needed to wrap it tightly. 

I only created two of these wires, for Tx and Rx.  I skipped 1-Ground and just use a near-by screw holding down the motherboard for ground.

When you slide them on the actual pins, they may feel loose.  You can tighten them with a pair of needle nose pilers to get a good conneciton.  

I wrapped my wires around the white housing and and down to the front barrel nut of the leg, for holding it tight and giving some strain relief. I then passed out of one of the vent holes on top, so I could reassemable the WRT1900ac and protect it.

WARNING: These wires are a little antenna themselves!  If you do not have them gounded with pull-down resister or in use, by being connected a power on USB-to-TTL adapter, strange things can happen.  An example, my router would not boot, because it was pressing "return" itself, so it was hang waiting on a UBOOT prompt. 

### Using USB-to-TTL adapter

This interface is a serial interface, but at TTL levels and NOT async cables of old.  You cannot use the serial port (RS232) on the back of computer (if you even have one!) because the voltages there a -12V to +12V, with -12V being a 1 and +12V being a 0.  The voltages here are 0V and 3.3V, with 0V being a 0 and 3.3V being a 1.

You can an adapter from most any on-line site.  I got mine from Amazon (wife has prime account). Here is link to one I am using http://www.amazon.com/Generic-CP2102-Module-Serial-Converter/dp/B00EQ1ZDY2

### Using this connection via minicom
