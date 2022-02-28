Some configurations need to be done on the rpi side after booting.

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
de_de.UTF-8 UTF-8
```
after that run

```
locale-gen
```

remove hw clock (rpi hasn't got a hw clock)

```
rc-update del hwclock boot
```
## ToDo network
## ToDo swclock
## ToDo update
## ToDo add user

References:
https://wiki.gentoo.org/wiki/Raspberry_Pi/Quick_Install_Guide
https://wiki.gentoo.org/wiki/Raspberry_Pi_3_64_bit_Install#.2Fboot.2Fcmdline.txt
https://wiki.gentoo.org/wiki/Raspberry_Pi4_64_Bit_Install