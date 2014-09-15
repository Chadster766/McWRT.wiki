Welcome to the McWRT Repository Wiki! McWrt is a temporary (hopefully) branch of OpenWRT which focuses on issues related to the linksys WRT1900AC.

# History
There are a number of issues related to the WRT1900AC which prevent inclusion in OpenWRT. Vendors are reluctant or unable to release open source drivers or complete specifications for their latest radios. McWrt provides a place for understanding and resolving the issues which prevent support for WRT1900AC by OpenWRT. For a complete history of OpenWrt on WRT1900AC, please refer to the forums at [linksys](http://community.linksys.com/t5/Wireless-Routers/WRT1900AC-and-OpenWrt/td-p/810750) and [OpenWRT] (https://forum.openwrt.org/viewtopic.php?id=50173).

# Installing McWrt from Linksys UI

1. Download a current release of openwrt-armadaxp--jffs2-128k.img from the  from the [release page] (https://github.com/Chadster766/McWRT/releases) Current release is [1.0.1] (https://github.com/Chadster766/McWRT/releases/download/v1.0.4/openwrt-armadaxp--jffs2-128k.img).
1. Login to WRT1900AC local UI
1. Navigate to the Connectivity tab
1. Select Manual firmware update
1. Select image to load (e.g., openwrt-armadaxp--jffs2-128k.img)
1. Select Update firmware

After the firmware is updated, the unit will reboot, and the default ip address will be 192.168.200.1. The default SSID's will be MAMBA_2G4, and MAMBA_5G2. The default username for OpwnWrt is 'root', and there is no default password set. The unit will ask you to set a default password after you login to the UI.