## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Raspberry-Pi-4)

## 2. Plug the VK-162 into a available USB port

## 3. Set up /dev/gps0

Create devfs links so that our NTP daemons and gpsd do not need any special configuration:

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. save your refclock config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.054 precision 1e-1 poll 4 trust
EO_CHRONY
)
```

### NTPsec, [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea mode 8 stratum 10 baud 115200 time2 0.054
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.1
EO_NTP
)
```

## 5. Install and Configure a ntp daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-ntp) | /etc/ntp.conf |

## 6. Compare

These are typical results over a 12-hour period. 

<img src="https://byo-ntp.github.io/recipes/img/VK-162/chuwi-bsd-u7-sec.png">