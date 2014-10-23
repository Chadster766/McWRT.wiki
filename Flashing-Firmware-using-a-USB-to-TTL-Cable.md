Requirements:
-
1. A working "USB to TLL" connection to the WRT1900AC
2. A working serial interface like Putty or Tera Term
3. A TFTP Server running on a client workstation connected to the WRT1900AC LAN port
4. The TFTP Server client workstation Local Area Connection configured with IP Address 192.168.200.2
5. The firmware to load is in the TFTP Server ready for download.

[Linksys WRT1900AC Serial Port](https://github.com/Chadster766/McWRT/wiki/Linksys-WRT1900AC-Serial-Port)

[An excellent free TFTP Server](http://www.jounin.net/tftpd32_download.html)
***

Instructions:
-
**Startup:**

1. Boot WRT1900AC
2. At the 3 second interrupt boot delay press space bar or any key

**U-Boot Commands:**

1. setenv firmware_name openwrt-armadaxp--jffs2-128k.img
2. setenv ipaddr 192.168.200.1
3. setenv netmask 255.255.255.0
4. setenv serverip 192.168.200.2
5. run flash_pri_image

***

Optional:
-
If you want be 100% sure you are running a firmware image. Then you can flash the firmware to both the primary and secondary image locations by substituting "run flash_pri_image" with "run update_both_images".

