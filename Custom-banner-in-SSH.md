**Tested with OpenWRT McWRT v1.0.1**
`# copy the custom banner into OS
cp /mnt/sdb1/banner /tmp

# kill dropbear
killall dropbear

# remove pre-logon, add custom message, restart dropbear
dropbear -r /etc/dropbear/dropbear_rsa_host_key -d /etc/dropbear/dropbear_dss_host_key -p 4128 -s
