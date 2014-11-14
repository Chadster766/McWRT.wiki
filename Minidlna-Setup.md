**Tested with OpenWRT McWRT v1.0.5** 

***

Don’t have the hard drive plugged in for initial setup. The reason I recommend this is you might have a large amount of media on the hard drive that will be index into a database on the router by default which could use up much of the routers storage space. Instead let’s put the Minidlna database on the hard drive first.

Install and Setup instructions:
-

**1. Install luci-app-minidlna**

![Install luci-app-minidlna picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna1.PNG)

**2. Reboot**

**3. Login on the router via SSH or Putty and run the below command to fix the Minidlna service init script**
```
sed -i 's/service_start \/usr\/bin\/minidlna -f \"$MINIDLNA_CONFIG_FILE\"/service_start \/usr\/bin\/minidlna -d -f \"$MINIDLNA_CONFIG_FILE\" \&/g' /etc/init.d/minidlna
```

**4. Close out of SSH or Putty**

**5. Plug the hard drive into the router**

**6. Find out where your USB hard drive got mounted**

![USB Got Mounted to picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna3.PNG)

**7. Set the Minidlna database to be stored on the hard drive**

![Minidlna database storage location picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna4.PNG)

**8. Enable Minidlna and set the media directory**

![Minidlna media enable picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna5.PNG)

![Minidlna media directory picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna6.PNG)

**9. Save and Apply**

**10. Reboot**

**11. Double check that the Minidlna service is enabled for startup. If not enable it and click Submit.**

![Minidlna enabled for startup picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna2.PNG)

***

**Unfortunately on the Attitude Adjustment version of OpenWRT you will have to Restart the minidlna init script to update you media index upon router reboot and possibly after adding new media content.**

![Restart the minidlna init script picture](http://www.protechs-online.com/downloads/McWRT/Images/minidlna7.PNG)