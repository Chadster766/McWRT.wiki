**Tested with OpenWRT McWRT v1.0.4** Pre-release


```cpp

# copy the custom banner into OS
cp /mnt/sdb1/banner /tmp
cp /mnt/sdb1/banner /etc

# kill dropbear
killall dropbear

# remove pre-logon, add custom message, restart dropbear
dropbear -r /etc/dropbear/dropbear_rsa_host_key -d /etc/dropbear/dropbear_dss_host_key -p 4128 -s
```

([view here](http://www.gypsy-designs.com/47.jpg))


notes:

Create a custom banner file, mine is in /mnt/sb1/

Change "-p" to your SSH port number in the code

Put the code in your startup

-gufus