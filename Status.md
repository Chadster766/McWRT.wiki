# Draft
There has recently been a good deal of activity around McWrt. This page is intended to be central reference about the status of various aspects of the projects.


# Current, as of Oct 12 2014:

**McWRT v1.0.5** is being completed and up loaded to GITHUB.  This will be the newest version of McWRT along with access to packages compiled for WRT1900ac.

**McWRT v1.0.6** is being started with the below planned improvements:

1. Fixed eSata light.  Actually, improve over all indicator lights on the front panel.  Getting eSata light fixed is main reason of doing this work.

2. IPv6 enhancements.

***

Goal:
-
The goal is to work on upgrading drivers to work with **Chaos Calmer**, OpenWRT's current release of main line code.  This will bring use closer to the goal of merging McWRT back into OpenWRT.  

***

# Background to current status  

## OpenWrt Base

McWrt is currently working on **Attitude Adjustment**. Several people have been using McWRT as their everyday routers for several weeks. Work has stopped on **Barrier Breaker** due to lack of stability when McWRT started.

## Drivers

The current sticking point with regards to including WRT1900ac support in OpenWRT is the availability and quality of the necessary open source drivers.

### Wifi

McWRT currently uses a GPLed Marvell driver for wifi support [mrvl_wlan_v7drv](https://github.com/TheDgtl/mrvl_wlan_v7drv).  For a number of reasons, this driver cannot be made part of mainline OpenWRT.  Some information about the effort to develop a driver that can be made part of mainline OpenWRT  follows:

[[Marvell 88W8864|Marvell-88W8864]]

mmilburn: As of 2014/12/19 I have good news and bad news.  I had some communication with Marvell developers, and they confirmed that 88W8864 support will be coming to a driver that is currently used by OpenWRT, the mwl8k driver.  They were not able to specify a release date.  The bad news is that our attempt to add support for the 88W8864 is not going swimmingly.  The current firmwares we have implement APIs that are very different from the API used in mwl8k.  This means that any open driver using our current firmwares will be significantly different from mwl8k.  That would hurt our chances to push this new driver upstream to either OpenWRT or the kernel.
We WILL get an open driver that can be used by OpenWRT, we're just kinda hamstrung at the moment.

### Switch
Marvell 88E6172.  Almost identical to the 88E6171.  Claudio Leite wrote a driver that works with the 88E6171.  As of 2014/12/19 we've got this driver working with our switch.  We're doing some more testing, and are aiming to push our changes into mainline OpenWRT before the Chaos Calmer release.

[implementation ticket](//github.com/Chadster766/McWRT/issues/20)

### LED Driver
Kaloz made the necessary changes to OpenWRT trunk to support this around June of 2014.  If the mvebu platform is not pulled from the Chaos Calmer (CC) release, this will be supported in CC.

### NAND
NAND support depends on patching the kernelhttps://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/mtd/pxa3xx-nand.txt

Ideally these drivers will be correct and compliant with current Linux kernel standards to be accepted upstream in the kernel.

## OpenWRT Building and configuring.
The WRT1900ac code must build and configure according to current OpenWRT standards. This appears to mostly be done. Minor tweaks required to meet standards.

.....