Some configurations need to be done on the rpi side after booting.

## password and locale

trim the sd card
```
fstrim -av
```
set root password
```
passwd
```

edit /etc/locale.gen with nan and set locales
```
de_DE ISO-8859-1
de_DE@euro ISO-8859-15
de_DE.UTF-8 UTF-8
```
after that run

```
locale-gen
```
## network
```
cd /etc/init.d/
ln -sv net.lo net.eth0
```
edit /etc/conf.d/net and set a static IP address (no dhcp installed yet)
```
config_etho="192.168.0.11/24"
routes_eth0="default via 192.168.0.1"
```
restart the interface
```
ifconfig eth0 down
ifconfig eth0 up
```
start the service
```
rc-service net.eth0 start
rc-update add net.eth0 boot
```

now you shpuld able to ping
```
ping -c 3 8.8.8.8
```
set a nameserver with nano /etc/resolv.conf
```
nameserver 8.8.8.8
```
try to ping www.google.de
```
ping -c 3 www.google.de
```

## time settings
remove hw clock (rpi hasn't got a hw clock)
```
rc-update add swclock boot
rc-update del hwclock boot
```
set current date in format MMDDhhmmYYYY
```
date 022818202022
```
install ntp and let it start on boot
```
emerge --ask ntp
rc-update add ntp-client default
rc-update --update
```
## update
update your system with
```
emerge --sync
emerge -auDN @world
```
## ToDo add user
add user (here mck) and set a password
```
useradd -m -G users,wheel,video,audio,usb -s /bin/bash mck
passwd mck
```

References:
https://wiki.gentoo.org/wiki/Raspberry_Pi/Quick_Install_Guide
https://wiki.gentoo.org/wiki/Raspberry_Pi_3_64_bit_Install
https://wiki.gentoo.org/wiki/Raspberry_Pi4_64_Bit_Install
https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Finalizing