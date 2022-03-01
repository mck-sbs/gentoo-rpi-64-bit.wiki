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
