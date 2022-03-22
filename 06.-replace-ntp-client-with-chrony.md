With wifi, you don't have internet connection at boot time, so ntp-client wouldn't work. Let's install chrony instead.

```
emerge --ask net-misc/chrony
```

stop ntp-client
```
rc-service ntp-client stop
rc-update del ntp-client default
```

let chrony startafter boot automatically
```
rc-service chronyd start
rc-update add chronyd default
```

create the /etc/dhcpcd.exit-hook nano
```
if $if_up; then
	chronyc online
elif $if_down; then
	chronyc offline
fi
```

deinstall nt-client
```
emerge --ask --deselect ntp
emerge --depclean
```

try a reboot and type in
```
date
```

refernces:
https://wiki.gentoo.org/wiki/Chrony

https://wiki.archlinux.org/title/Chrony