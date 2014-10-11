### Getting mainline OpenWRT support
* I think the barrier for entry is mostly drivers  
    * Architecture / device tree (dts)
    * [LED Driver tlc59116](http://www.ti.com/product/tlc59116)
    * Wifi driver 88W8864
    * Switch driver 88E6172
    * mvneta (already implemented! In newer kernel versions...)
    * Something I missed (fan control, temp reading...)?

* Driver details: Architecture
    * Armada XP / mvebu (in newer kernel releases)
    * Many Belkin patches focused on arch fixes (superior fixes already present in newer kernels)
    * Many fixes in the kernel in the last 6 months (very active)
    * Device tree file and the device trees it includes (dtsi) give us clues about layout and devices
    ![MV78230 Block diagram](https://cloud.githubusercontent.com/assets/3363087/4601083/7f17657e-50ea-11e4-86d7-f4bb79825d5d.png)

* Driver details: LED Driver tlc59116
    * I2C device (I squared C)
    * May only control "Internet" LED (has multi-color abilities, flashing abilities)
    * Driver already exists, but it's not in the kernel
    * Seems to be well documented (we can get a datasheet)

* Driver details: 88W8864 (wifi)
    * Closely related to the 88W8764 (How do I know this?)
    * We can use mwl8k in the kernel to build a driver (Why?)
    * We're currently using a reference design driver (What's that?  What does that mean?)
    * Implementation: focus on firmware commands, firmware command packets
    * Who maintains mwl8k?
    ![88W8764 Block diagram](https://cloud.githubusercontent.com/assets/3363087/4601085/851c641a-50ea-11e4-93a0-a397fc812f86.png)

* Driver details: 88E6172 (switch)
    * Belkin patch contains reference driver ([I posted the code on github](https://github.com/mmilburn/marvell-switch))
    * OpenWRT uses swconfig (what's that?)
    * swconfig code for 88E6171 (not '72) [already exists](http://patchwork.openwrt.org/patch/5855/)!
    * Closely related (how close?)
    ![Switch specifications breif](https://cloud.githubusercontent.com/assets/3363087/4553305/da2b10e2-4e96-11e4-9b42-5a64a13c935e.png)

* Driver details: mvneta
    * Ethernet interface on the Armada XP chip (MV78230)
    * GbE on the block diagram
    * Already exists! (in newer kernels)
    * Necessary to talk to the switch (hook in point for Belkin switch patch)?
    * FIXED_PHY

* Minor sticking point
    * device specific packages (Mamba / led control)
    * OpenWRT has a protocol for device specific tweaks, we need to follow it.
    * The (potentially outdated) documentation to do that is here:  [Add new device](http://wiki.openwrt.org/doc/devel/add.new.device)

* How are we going to get there?
    * Some kernel dev (I promise it's not as bad as you think)
    * Kernel API (KPI?)
    * linux/Documentation is your best friend
    * It's the blind leading the blind, but I'll show you everything I've learned
    * What does all the kernel work buy us?
    * Backporting

### In the interim
* What userspace packages are important?
* How do we avoid dependency hell?
* Should we divide responsibility?
* We're going to be doing the wrong thing... Until we do the right thing (Don't expect to get it right the first time)

### Coordination
* We get off topic in issues (because we have no other place to talk)
* the current fix is skype
* Politics: don't be a jerk (this is a reminder for me)

### Why are you here?
* We've got mutual interest: the WRT1900AC should be OpenWRT supported hardware
* wheelhouse (what do you want to work on)

### Issues
* Current state
* Any related issues?
* Group into milestones / releases?

### Releases
* When, Why, and How?

### OpenWRT Support
* When is the right time to involve OpenWRT devs?

### How I know what I know
* [OpenWRT development wiki page](http://wiki.openwrt.org/doc/devel/start)
* And lots of reading on the OpenWRT wiki in general
* Examining Belkin patch sets 
  * [Belkin patch submissions to OpenWRT-devel](http://patchwork.openwrt.org/project/openwrt/list/?submitter=57330&state=*) 
  * [Patches in Belkin's Barrier Breaker release](https://github.com/jimmychungbelkin/Mamba/tree/master/barrier_breaker/belkin/patch_submission)
  * Should be the same
* Educated guesses (what makes sense from an engineering standpoint)
* [linux/Documentation!](https://github.com/torvalds/linux/tree/master/Documentation)
* Looking at code [mrvl_wlan_v7drv](https://github.com/TheDgtl/mrvl_wlan_v7drv)
* Looking at the GPLed Linksys firmware (useful... sometimes. Gave me switch evidence)
* [This email](https://lists.openwrt.org/pipermail/openwrt-devel/2014-April/025066.html) got me going in the right direction with the wifi driver
* Googling ad naseum