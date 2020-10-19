# Kiindulás
Adott egy shell script, ami pl a CAN felkonfigurálását végzi. A cél, hogy ezt automatikusan, rendszerinduláskor végre legyen hajtva.

A script pl neve pl `/home/nvidia/utils/nissan_can_setup.sh` tartalma pedig:
``` c
#!/bin/bash
modprobe can
modprobe can-raw
modprobe can-dev
modprobe mttcan
ifconfig can1 down
ip link set can1 up type can bitrate 500000
ifconfig can0 down
ip link set can0 up type can bitrate 500000
```
# Lehetséges megoldás `systemd`-vel

Készítsünk egy `nissan_can_boot.service` fájlt a `/etc/systemd/system`-ben. Ennek tartalma legyen:

``` c
[Unit]
After=network.target

[Service]
ExecStart=/home/nvidia/utils/nissan_can_setup.sh
User=root

[Install]
WantedBy=multi-user.target
```

Konfiguráljuk és telepítsük:
``` c
sudo chmod 664 /etc/systemd/system/nissan_can_boot.service
systemctl daemon-reload
systemctl enable nissan_can_boot.service
```

Teszteljük ezzel a paranccsal:
```
systemctl start nissan_can_boot.service
```
Következő bootnál már indulnia kell a scriptnek.
