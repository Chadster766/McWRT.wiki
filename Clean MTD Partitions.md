Run these commands at the U-Boot command prompt:

```
nand erase.part ubifs
nand erase.part syscfg
run update_both_images
boot
```

This fixes the below failure:

```
Shutting Down Marvell Ethernet Driver
System halted
```