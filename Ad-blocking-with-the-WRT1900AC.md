**Tested with OpenWRT McWRT v1.0.4** Pre-release

This (which gives the possibility to add some custom hosts in either /etc/hosts or /mnt/sda1/hosts)

dl_hosts.sh

```cpp
#!/bin/sh

export DLHOSTS=/tmp/dlhosts_log
echo "" > $DLHOSTS
_rogue=0.0.0.0
echo -e "#!/bin/sh\nn=1\nwhile sleep 60\ndo\n\twget -q -O - http://www.mvps.org/winhelp2002/hosts.txt | grep \"^0.0.0.0\" | grep -v localhost | awk '{print \"$_rogue\\\t\"\$2}' | tr -d '\\\015' >/tmp/dlhosts\n" >/tmp/write_dlhosts
echo -e "\t[ \`grep -il doubleclick /tmp/dlhosts\` ] && break\n\t[ \$n -gt 5 ] && break\n\tlet n+=1\ndone\n[ -e /mnt/sda1/hosts ] && cat /mnt/sda1/hosts >>/tmp/dlhosts\n[ -e /etc/hosts ] && cat /etc/hosts >>/tmp/dlhosts\nkillall -HUP dnsmasq" >>/tmp/write_dlhosts
chmod +x /tmp/write_dlhosts
/tmp/write_dlhosts &
echo "Done!" >> $DLHOSTS
```

***

Sep  9 00:05:01 AC1900 cron.info crond[2594]: crond: USER root pid 12758 cmd /etc/usr/bin/dl_hosts.sh

Sep  9 00:06:04 AC1900 daemon.info dnsmasq[3545]: read /etc/hosts - 1 addresses

Sep  9 00:06:04 AC1900 daemon.info dnsmasq[3545]: read /tmp/hosts/6relayd - 2 addresses

Sep  9 00:06:04 AC1900 daemon.info dnsmasq[3545]: read /tmp/dlhosts - 13628 addresses

Sep  9 00:06:04 AC1900 daemon.info dnsmasq-dhcp[3545]: read /etc/ethers - 0 addresses

***


notes:

Put dl_hosts.sh in /tmp

From web UI add,  Network > DHCP and DNS > Resolv and Hosts file > Additional Hosts files /tmp/dlhosts

Run /tmp/dl_hosts.sh from your startup

-gufus