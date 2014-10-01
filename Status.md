# Draft
There has recently been a good deal of activity around McWrt. This page is intended to be central reference about the status of various aspects of the projects

## OpenWrt Base

McWrt is currently working on **Attitude Adjustment**. Several people have been using McWRT as their everyday routers for several weeks. Work has stopped on **barrier breaker** due to lack of stability when McWrt started.

## Drivers

The current sticking point with regards to including WRT1900AC support in OpenWRT is the availability and quality of the necessary open source drivers.

### Wifi
[[Marvell 88W8864|Marvell-88W8864]]

mmilburn: I was initially pretty concerned about the wlan driver.  But after some more looking around, I'm more confident that we can achieve a working OpenWRT compatible driver.  Read this: https://lists.openwrt.org/pipermail/openwrt-devel/2014-April/025066.html

It looks like we need to make tweaks the mwl8k driver to get support.  Of course doing this is non-trivial, but things look WAY better than my initial impression.

### Switch
Marvell 88E6172

[implementation ticket](//github.com/Chadster766/McWRT/issues/20)

### Led Driver
Texas Instruments TLC59116

### NAND
NAND support depends on patching the kernelhttps://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/mtd/pxa3xx-nand.txt

Ideally these drivers will be correct and compliant with current linux kernel standards to be accepted upstream in the kernel.

## OpenWRT Building and configuring.
The Wrt1900AC code must build and configure according to current OpenWRT standards. This appears to mostly be done. Minor tweaks required to meet standards.

.....