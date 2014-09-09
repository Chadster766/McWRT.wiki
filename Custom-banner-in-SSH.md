**Tested with OpenWRT McWRT v1.0.4** Pre-release


```cpp

# copy the custom banner into OS
cp /mnt/sdb1/banner /tmp

# kill dropbear
killall dropbear

# remove pre-logon, add custom message, restart dropbear
dropbear -r /etc/dropbear/dropbear_rsa_host_key -d /etc/dropbear/dropbear_dss_host_key -p 4128 -s
```

***

Using username "root".
Authenticating with public key "rsa-key-20120810"

BusyBox v1.19.4 (2014-08-23 18:51:27 CDT) built-in shell (ash)
Enter 'help' for a list of built-in commands.

Attitude Adjustment 12.09.1 Security is enabled, and your IP address has been logged.

root@AC1900:~#

***
([view here](http://www.gypsy-designs.com/47.jpg))


notes:

Create a custom banner file, mine is in /mnt/sb1/

Change "-p" to your SSH port number in the code

Put the code in your startup

-gufus