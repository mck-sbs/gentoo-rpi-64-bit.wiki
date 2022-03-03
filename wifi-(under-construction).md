## Install drivers
Add the following line to your /etc/portage/make.conf
```
ACCEPT_LICENSE="*" 
```

after that, do a
```
dispatch-conf
```
install the firmware package
```
emerge --ask sys-kernel/linux-firmware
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
Getting wifi working is al little bit tricky. So let's disable eth0 first.


```
rc-update del ntp-client
rc-update del net.eth0 boot
```

in /etc/conf.d/net, comment out all eth0 lines and add these lines
```
modules_wlan0="wpa_supplicant"
config_wlan0="192.168.0.111/24"
routes_wlan0="default via 192.168.0.1"
wpa_supplicant_wlan0="-Dnl80211 -d -f /var/log/wpa_supplicant.log"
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
wpa_supplicant_args="-Dnl80211 -iwlan0 -B -c/etc/wpa_supplicant/wpa_supplicant.conf"
```



type in your wifi information in the terminal
```
wpa_passphrase '<ssid>' '[passphrase]' >> /etc/wpa_supplicant/wpa_supplicant.conf
```
create net.wlan0
```
cd /etc/init.d/
ln -sv net.lo net.eth0
rc-service net.eth0 start
rc-update add net.eth0 default
```


finally, do a
```
reboot
```


References:
https://wiki.gentoo.org/wiki/Network_management_using_DHCPCD

https://wiki.gentoo.org/wiki/Wpa_supplicant
