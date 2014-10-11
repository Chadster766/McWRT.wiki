### Getting mainline OpenWRT support
* I think the barrier for entry is mostly drivers  
    * [LED Driver tlc59116](http://www.ti.com/product/tlc59116)
    * Wifi driver 88W8864
    * Switch driver 88E6172
    * device tree (dts)
    * Something I missed?
* Minor sticking point
    * device specific packages (Mamba / led control)
    * OpenWRT has a protocol for device specific tweaks, we need to follow it.
    * The (potentially outdated) documentation to do that is here:  [Add new device](http://wiki.openwrt.org/doc/devel/add.new.device)
* How are we going to get there?
  * Some kernel dev (I promise it's not as bad as you think)
  * linux/Documentation is your best friend
  * It's the blind leading the blind, but I'll show you everything I've learned

### In the interim
* What userspace packages are important?
* How do we avoid dependency hell?
* Should we divide responsibility?

###Coordination
* We get off topic in issues (because we have no other place to talk)
* the current fix is skype

###Why are you here?
* We've got mutual interest: the WRT1900AC should be OpenWRT supported hardware
* Personal goals
* wheelhouse (what do you want to work on)