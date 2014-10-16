**Tested with OpenWRT McWRT v1.0.5** 

***

Create a Hurricane Electric Tunnelbroker account.

[HE Tunnelbroker Website](https://www.tunnelbroker.net)


Then create a Regular Tunnel with both Routed/64 and Routed/48 IPv6 Prefixes.

[HE Tunnelbroker FAQ](https://ipv6.he.net/certification/faq.php)

***

Find the information needed to setup your IPv6 tunnel. In the pictures below they are the areas blocked out in dark blue.

![Get User ID](http://www.protechs-online.com/downloads/McWRT/Images/HETunInfo1.png)

![Get IP Prefixes](http://www.protechs-online.com/downloads/McWRT/Images/HETunInfo2.png)

***

Setup your 6in4 Tunnel in OpenWRT
-
The below instructions will need to be done at the command line.

```
uci set network.henet=interface
uci set network.henet.proto=6in4
uci set network.henet.peeraddr=Server-IPv4-Address
uci set network.henet.ip6addr='Client-IPv6-Address'
uci set network.henet.ip6prefix='Routed-/48'
uci set network.henet.tunnelid=Tunnel-ID
uci set network.henet.username=User-ID
uci set network.henet.password='Your-HE-Website-Password'
uci commit network

uci set firewall.@zone[1].network='wan henet'
uci commit firewall

ifup henet
/etc/init.d/firewall restart
```
All that's left to do is reboot your router.

***

Some pictures of what LuCI should display:
-
![LuCI Interfaces](http://www.protechs-online.com/downloads/McWRT/Images/HETunInfo3.png)

![LuCI HE 6in4 Interface](http://www.protechs-online.com/downloads/McWRT/Images/HETunInfo4.png)

***

Below is an example of what you should see in the clients "ipconfig":
```
Ethernet adapter Local Area Connection:

   Connection-specific DNS Suffix  . : lan
   IPv6 Address. . . . . . . . . . . : 2001:470:b388::f98
   IPv6 Address. . . . . . . . . . . : 2001:470:b388:0:c896:74d7:bb45:d3f9
   Temporary IPv6 Address. . . . . . : 2001:470:b388:0:253d:5dec:6b5f:1190
   IPv6 Address. . . . . . . . . . . : fd43:9358:f852:0:c896:74d7:bb45:d3f9
   Link-local IPv6 Address . . . . . : fe80::c896:74d7:bb45:d3f9%16
   IPv4 Address. . . . . . . . . . . : 192.168.200.2
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : fe80::b675:eff:fe5a:765e%16
                                       192.168.200.1
```
**IPv6 ping testing has to happen at a client computer.**