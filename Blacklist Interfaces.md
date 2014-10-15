**Tested with OpenWRT McWRT v1.0.5** Pre-release

Blacklist strange interfaces spawned by the proprietary driver

Edit: /usr/lib/lua/luci/model/network.lua

Old Blacklist

``IFACE_PATTERNS_IGNORE   = { "^wmaster%d", "^wifi%d", "^hwsim%d", "^imq%d", "^ifb%d", "^mon%.wlan%d", "^sit%d", "^gre%d", "^lo$" }``

New Blacklist

``IFACE_PATTERNS_IGNORE   = { "^wdev%dap%dwds%d", "^wdev%dap[1-7]", "^wdev%dsta%d", "^wmaster%d", "^wifi%d", "^hwsim%d", "^imq%d", "^ifb%d", "^mon%.wlan%d", "^sit%d", "^gre%d", "^lo$" }``

Reboot

-gufus
