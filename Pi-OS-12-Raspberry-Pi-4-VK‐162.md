## 0.5 [Install Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4b)

## 1. Plug the VK-162 into a available USB port

## 2. 

## 3. Configure an ntp daemon

This section lists only the `refclock` declarations to be added to the NTP daemons config file.

- Chrony: /etc/chrony/chrony.conf
- NTPsec: /etc/ntpsec/ntp.conf
- ntp: 
- OpenNTPD: 

### Chrony

Chrony requires installing gpsd. Instructions are [here](https://github.com/BYO-NTP/recipes/wiki/gpsd).

```
refclock SHM 0 refid NMEA offset 0.051
```

### NTPsec

```
refclock nmea mode 8 time1 0.033 baud 115200 path /dev/ttyACM0 noselect
```

### ntp

```
# TODO
```

### OpenNTPD

```
# TODO
```
