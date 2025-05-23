| date | server | os  | gnss | daemon | accuracy | 🗣️ |
| ---- | ------ | --- | ---- | ------ | -------- | -- |
| 2025-05 | Chuwi Larkbox X | FreeBSD 14.2 | Stratux VK-162<br>u-blox 7 | chrony, NTPsec, ntp | 15 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/7) |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Plug the VK-162 into a available USB port

## 3. Set up /dev/gps0

Create devfs links for our NTP daemons and gpsd:

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. export NTP_REFCLOCKS

This will get used to generate your config file during the installation.

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.054 precision 1e-1 poll 4 trust
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA mode 8 minpoll 3 maxpoll 4 time2 0.051 baud 115200 prefer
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
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp) | /etc/ntp.conf |


## REFERENCES

<img src="https://byo-ntp.github.io/recipes/img/VK-162/chuwi-bsd-u7-sec.png">