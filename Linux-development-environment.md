# Linux development environment

## QtCreator

Use default configuration with Qt5.

### Give executable network privileges without root

Add deploy step to run configuration with:
```
Command: sudo
Arguments: -A setcap cap_net_raw,cap_net_admin+eip iptvutils
```

Run this to get askpass to work correctly with sudo:
```
sudo bash -c 'echo "Path askpass /usr/bin/ssh-askpass" >> /etc/sudo.conf'
```