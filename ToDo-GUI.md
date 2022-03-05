## set new profile
```
eselect profile list 
```
set the desktop profile, for example
```
select profile set 37
```
## install x
```
emerge --ask x11-base/xorg-server
env-update
source /etc/profile
```

#install lxde 
```
emerge --ask lxde-base/lxde-meta
echo "exec startlxde" >> ~/.xinitrc
```

references:
https://wiki.gentoo.org/wiki/Xorg/Guide

https://wiki.gentoo.org/wiki/Xorg

https://wiki.gentoo.org/wiki/X_server

https://wiki.gentoo.org/wiki/LXDE