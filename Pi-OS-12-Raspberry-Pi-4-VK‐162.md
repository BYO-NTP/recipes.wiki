## 1. [Install Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4b)

## 2. Plug the VK-162 into a USB port

## 3. Configure a ntp daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| Chrony | [Chrony](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntpsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntp)       | /etc/ntp.conf |
| OpenNTPD | [OpenNTPD](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-openntpd) | /etc/openntpd/ntp.conf |

### Chrony

```
refclock SHM 0 refid NMEA offset 0.051
```

### NTPsec

```
refclock nmea mode 8 time1 0.033 baud 115200 path /dev/ttyACM0
```

### ntp

```
# TODO
```

### OpenNTPD

```
# TODO
```
