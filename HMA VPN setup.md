## Login to OpenWRT McWRT using your browser and follow the below instructions

1. Network => Interfaces => Add new interface
2. Name of the new interface: tun0
3. Protocol of the new interface: Unmanaged
4. Create a bridge over multiple interfaces: unchecked
5. Cover the following interface: Custom Interface: tun0
6. Submit
7. Network => Interfaces => TUN0 => Firewall Settings
8. Create / Assign firewall-zone: wan
9. Save & Apply

## Download the HMA Config files
https://www.hidemyass.com/vpn-config

vpn-config.zip

Use WinSCP to transfer the unmodified "*.ovpn" config file you want to use to the "/root" directory on the router which should be the default when WinSCP logs into the router as root. I recommend using a UPD HMA config file for performance and reliability.

## Use Putty to SSH into the router and follow the below instructions

### Create a new OpenVPN authentication file using vim

1. vim pass
2. type i
3. Type in your HMA username and press enter
4. Type in your HMA password and press enter
5. Press "Esc" to exit insert mode
6. type :wq

The above commands uses the linux vim editor to create and save a new text file. When you press "i" this allows you to insert text. When you press escape this exits insert mode to the command mode. When you type ":wq" the mean "write\save file" and "quit". You can move the cursor with the arrow keys.

## Use vim to edit two lines in the "*.ovpn" file

1. vim hma-config-file-name-you-want-to-use.ovpn
2. i
3. Change "auth-user-pass" to "auth-user-pass /root/pass"
4. change "dev tun" to "dev tun0"
5. Esc
6. :wq

## Enable OpenVPN startup at boot login to McWRT using your browser and follow the below instructions

System => Startup => Local Startup

### Change to match below
```
# Put your custom commands here that should be executed once
# the system init finished. By default this file does nothing.
openvpn --config /root/hma-config-file-name-you-want-to-use.ovpn

exit 0
```

Now all you have to do is press Submit and Reboot the router.

You can confirm the OpenVPN tunnel is created by looking in Status => System Log
