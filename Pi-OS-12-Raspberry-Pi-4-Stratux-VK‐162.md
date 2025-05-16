## 1. [Install Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4)

## 2. Plug the VK-162 into a USB port

## 3. Install and Configure a NTP daemon

Install a NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntpsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntp)       | /etc/ntp.conf |

### chrony

```
refclock SHM 0 refid NMEA offset 0.051
```

### NTPsec

```
refclock nmea mode 8 time1 0.033 baud 115200 path /dev/ttyACM0
```

### ntp

```
server 127.127.20.0 mode 88
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.1
```
