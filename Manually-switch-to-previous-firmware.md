Author: Forum User edgeman

I've found a way to manually switch the wrt1900ac from a trashed flash, to the secondary flash... It's done as follows:

1. Reset the router by holding the reset button in until the PWR light starts to flash {mine takes about 15 sec's}
2. Once the power light stops flashing, you can power off the router with the power switch.

3. Turn the power back on and the PWR light will light. As soon as any other light turns on, power off the router with the power switch.
4. Turn the power back on and the PWR light will light. As soon as any other light turns on, power off the router with the power switch.
5. Turn the power back on and the PWR light will light. As soon as any other light turns on, power off the router with the power switch.

6. Turn the power back on and the PWR light will light. This time just let the router power all the way up. It should now be on the alternate firmware.

Yes, you will power off three times.
Hope this works for you-all...

~Tim~

Chadster Note:
-
Keep in mind that if the previous firmware was OpenWRT it will load that version of OpenWRT and the last settings used in OpenWRT.

Also it worked for me to repeatedly turn the router on and off 3 or 4 times quickly caused it to revert to the previous firmware.