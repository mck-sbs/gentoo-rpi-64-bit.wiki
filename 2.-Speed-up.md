
## Make jobs
Edit your /etc/portage/make.conf with nano and add 
```
MAKEOPTS="-j4"
```
to allow 4 parallel make jobs and add 
```
EMERGE_DEFAULT_OPTS="--jobs=4 --load-average=3.7"
```
for concurrent emerge operations.

## Overclocking

Add this lines to your /boot/config.txt
```
over_voltage=6
arm_freq=2147
gpu_freq=750
force_turbo=1
```

References:
https://wiki.gentoo.org/wiki//etc/portage/make.conf

https://wiki.gentoo.org/wiki/EMERGE_DEFAULT_OPTS

https://raspberryexpert.com/overclock-raspberry-pi-4/

https://www.tomshardware.com/how-to/overclock-any-raspberry-pi