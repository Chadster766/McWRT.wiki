**Only use the safe packages listed or have a USB to TTL cable to recover from a failed package install** :wink: 

You will need to add the below line to your /etc/opkg.conf file.
```
arch mvebu 100
```
Use this command to install packages:
```
opkg install url-to-safe-package
```
Tested Packages:
```
http://downloads.openwrt.org/snapshots/trunk/mvebu/packages/libgcc_4.8-linaro-1_mvebu.ipk 
http://downloads.openwrt.org/snapshots/trunk/mvebu/packages/libc_0.9.33.2-1_mvebu.ipk 
http://downloads.openwrt.org/snapshots/trunk/mvebu/packages/ethtool_3.14-1_mvebu.ipk 
```