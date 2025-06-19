## Install

Install, configure, and start NTPsec.

```sh
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

[source code](https://github.com/BYO-NTP/tools/blob/main/ntpsec/install.sh), and [discussion](https://github.com/orgs/BYO-NTP/discussions/5).

## Restart

FreeBSD

```sh
service ntpd restart
```

Pi OS / Debian / Linux

```sh
service ntpsec restart
```

## Observe

- Use [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq) commands
- Measure your [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Use something like [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana for statistics.

## Disable

FreeBSD

```sh
service ntpd stop
sysrc ntpd_enable=NO
```

Linux

```sh
systemctl stop ntpsec
systemctl disable ntpsec
```

## Rebuild / Update / Upgrade

Should it be necessary to build/rebuild NTPsec from sources, these instructions should help.

### FreeBSD [Ports](https://github.com/BYO-NTP/recipes/wiki/FreeBSD#PORTS)

```sh
cd /usr/ports/net/ntpsec
pkg install -y portconfig bison pkgconf
git pull
make install clean
```

### Linux build from source

Current state: FUBAR. After installing the newer NTPsec, it won't work with ntpq due to the python library version mismatches. Which is dreadfully difficult if you want to:

- build NTPsec with the gpsd JSON driver. 😮‍💨
- build NTPsec newer than 1.2.2 (2022-12-28) in 2025

```sh
git clone --depth=1 https://github.com/ntpsec/ntpsec.git
cd ntpsec
./waf configure --prefix=/usr
./waf build
./waf install

PYTHONPATH=/usr/lib/python3/dist-packages
PYTHONARCHDIR=/usr/lib/python3/dist-packages

--pythondir=/usr/lib/python3.11/dist-packages \
--pythonarchdir=/usr/lib/python3.11/dist-packages
```

## References

- [NTPsec](https://www.ntpsec.org/)
  - [Miscellaneous Commands and Options](https://docs.ntpsec.org/latest/miscopt.html)
  - [Reference Clock Support](https://docs.ntpsec.org/latest/refclock.html)
    - [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
    - [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
    - [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
    - [gpsd driver](https://docs.ntpsec.org/latest/driver_gpsd.html)
  - [PPSAPI Interface for Precision Time Signals](https://docs.ntpsec.org/latest/kernpps.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
