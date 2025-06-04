| date | server | os  | gnss | daemon |  🎯 | 🗣️ |
| ---- | ------ | --- | ---- | ------ | -------- | -- |
| 2025-05 | Chuwi Larkbox X | FreeBSD 14.2 | Stratux VK-162, u-blox 7 | chrony, NTPsec, ntp | 7 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/7) |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Plug the VK-162 into a available USB port

## 3. Set up /dev/gps0

Create devfs links for the NTP daemons and gpsd:

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. export NTP_REFCLOCKS

This is used to generate the NTP config file during the scripted install.

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.052 precision 1e-1 poll 4 trust
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.051 mode 8 baud 115200 prefer
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.052 minjitter 0.1
EO_NTP
)
```

## 5. Install a NTP daemon

[chrony](https://github.com/BYO-NTP/recipes/wiki/chrony), [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec), or [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp).

## REFERENCES

## PERFORMANCE

### NTPsec

<img src="https://byo-ntp.github.io/recipes/img/VK-162/chuwi-bsd-u7-sec.png">

### Chrony

<img src="https://byo-ntp.github.io/recipes/img/VK-162/chuwi-bsd-u7-chrony.png">
