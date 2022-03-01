## Install drivers
Add the following line to your /etc/portage/make.conf
```
ACCEPT_LICENSE="*" 
```

after that, do a
```
dispatch-conf
```
install the wifi package
```
emerge --ask sys-firmware/raspberrypi-wifi-ucode
```
after a 
```
reboot 
```
and
```
ifconfig -a
```
you should see the interface wlan0


## configure wlan0
Install dhcp

```
emerge --ask net-misc/dhcpcd
rc-update add dhcpcd default
rc-service dhcpcd start
```

add these lines to /etc/conf.d/net
```
modules_wlan0="wpa_supplicant"
config_wlan0="dhcp"
```

install wpa_supplicant
```
emerge --ask net-wireless/wpa_supplicant
```

create the file /etc/wpa_supplicant/wpa_supplicant.conf with nano
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=wheel
update_config=1
```
create the file /etc/conf.d/wpa_supplicant with nano
```
wpa_supplicant_args="-B -M -c/etc/wpa_supplicant/wpa_supplicant.conf"
```



type in your wifi information in the terminal
```
wpa_passphrase '<ssid>' '[passphrase]' >> /etc/wpa_supplicant/wpa_supplicant.conf
```

start wpa_suplicant and restart dhcpcd
```
rc-update add wpa_supplicant default
rc-service wpa_supplicant start
```


References:
https://wiki.gentoo.org/wiki/Network_management_using_DHCPCD

https://wiki.gentoo.org/wiki/Wpa_supplicant
