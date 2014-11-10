The Marvel driver creates sub-interfaces automatic but OpenWRT doesn't use them as they are non standard.
The easiest way to get the multi-ssid running is the follow.

Edit /etc/config/wireless file and duplicate the following lines:

```
config wifi-device 'wdev0'
        option type 'marvell'
        option wmm '1'
        option htbw '0'
        option disabled '0'
        option channel '6'
        option hwmode '11an'

config wifi-iface
        option device_name 'MAMBA'
        option manufacturer 'belkin.com'
        option device 'wdev0'
        option ifname 'wdev0ap0'
        option ampdutx '1'
        option amsdu '1'
        option mode 'ap'
        option wps_config 'label display push_button'
        option ssid 'piwifi-oman'
        option key 'mypassword'
        option doth '1'
        option compression '1'
        option bursting '1'
        option turbo '1'
        option ff '1'
        option wmm '1'
        option xr '1'
        option ar '1'
        option encryption 'psk2'
```
Then replace wdev0 with wdev3 and replace wdev0ap0 with wdev0ap1.

if you want the 5ghz interface just use wdev1ap1 

Restart the router and in LuCI there will be a new WiFi interface.

Original Author: @piwi3910