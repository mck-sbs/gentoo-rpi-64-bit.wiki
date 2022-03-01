On the rpi side, type in
```
/etc/init.d/sshd start
```

If sshd should start after boot automatically:
```
rc-update add sshd default
```

On your host, type in
```
ssh mck@192.168.0.11
```

to disconnect, type
```
exit
```