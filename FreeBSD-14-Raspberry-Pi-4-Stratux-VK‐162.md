## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Raspberry-Pi-4)

## 2. Plug the VK-162 into a available USB port

## 3. Set up /dev/gps0

Create devfs links so that our NTP daemons and gpsd do not need any special configuration:

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Install and Configure a ntp daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-ntpsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-ntp) | /etc/ntp.conf |
| OpenNTPD | [OpenNTPD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-openntpd) | /usr/local/etc/ntp.conf |


### chrony

```
refclock SHM 0 refid NMEA offset 0.130
```

### NTPsec, [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)

```
refclock nmea mode 8 stratum 10 baud 115200 time2 0.054 path /dev/cuaU0 noselect
```

### ntp

```
# TODO
```

### ~~OpenNTPD~~

```
OpenNTPD only supports sensors, which seem to only work on OpenBSD.
```
