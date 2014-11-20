Welcome to the McWRT Repository Wiki! McWrt is a temporary (hopefully) branch of OpenWRT which focuses on issues related to the linksys WRT1900AC.

# Purpose
There are a number of issues related to the WRT1900AC which prevent inclusion in OpenWRT. Vendors are reluctant or unable to release open source drivers or complete specifications for their latest radios. McWrt provides a place for understanding and resolving the issues which prevent support for WRT1900AC by OpenWRT. For a complete history of OpenWrt on WRT1900AC, please refer to the forums at [linksys](http://community.linksys.com/t5/Wireless-Routers/WRT1900AC-and-OpenWrt/td-p/810750) and [OpenWRT] (https://forum.openwrt.org/viewtopic.php?id=50173).

# Status
See: [[Status Page|Status]]

# Quick Install
1. Download the current release image of [McWRT v1.0.5] (https://github.com/Chadster766/McWRT/releases/tag/v1.0.5). The image is called "openwrt-armadaxp--jffs2-128k.img".  Older and pre-releases are also availalbe on the general [release page] (https://github.com/Chadster766/McWRT/releases). 
1. Login to WRT1900AC local UI
1. Navigate to the Connectivity tab
1. Select Manual firmware update
1. Select image to load (e.g., openwrt-armadaxp--jffs2-128k.img)
1. Select Update firmware

After the firmware is updated the unit will reboot.  
* Default IP: 192.168.200.1 
* Default SSIDs: MAMBA_2G4 and MAMBA_5G2 
* Default wireless security: WPA2-PSK
* Default wireless password: belkin123
* Default username: root  
* Default router password: no password\blank

Default password is not set. The unit will ask you to set a default password after you login to the UI.

#Returning to stock firmware

1.  Download stock firmware from http://support.linksys.com/en-us/support/routers/WRT1900AC . Current release [ 1.1.8.161917] (http://downloads.linksys.com/downloads/firmware/1224701051259/FW_WRT1900AC_1.1.8.161917_prod.img)
1. Login to the WRT1900AC web UI
1. Select the 'System' Tab, and then 'Backup / Flash Firmware' tab
1. In the 'Flash new firmware image' section click the 'choose file' button and select your firmware
1.Click 'flash image'

***
### If you don't have the USB to TTL cable for firmware recovery you should always flash OpenWRT from the Linksys firmware. This will place the Linksys firmware in the alternate image for manual recovery as shown in this Wiki page [Manually switch to previous firmware](https://github.com/Chadster766/McWRT/wiki/Manually-switch-to-previous-firmware). In this case it's best to switch back and forth for OpenWRT firmware flashing.