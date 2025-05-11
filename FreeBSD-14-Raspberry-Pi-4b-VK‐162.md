## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Raspberry-Pi-4)

## 2. Plug the VK-162 into a available USB port

## 3. Set up /dev/gps0

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Configure a ntp daemon

This section lists only the `refclock` declarations to be added to the NTP daemons config file.

- Chrony: /usr/local/etc/chrony.conf
- NTPsec: /usr/local/etc/ntp.conf
- ntp: /etc/ntp.conf
- OpenNTPD: 

### Chrony

Chrony requires installing gpsd. Instructions are [here](https://github.com/BYO-NTP/recipes/wiki/gpsd).

```
refclock SHM 0 refid NMEA offset 0.130
```

### NTPsec

#### [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)

```
refclock nmea mode 8 stratum 10 baud 115200 time2 0.054 noselect
```

#### [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html) (with gpsd)

```
refclock shm unit 0 stratum 10 refid NMEA time1 0.050 noselect
```

### ntp

```
# TODO
```

### OpenNTPD

```
# TODO
```
