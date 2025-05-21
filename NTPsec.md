## INSTALL

### FreeBSD

```sh
pkg install -y ntpsec
```

### Pi OS / Debian / Linux

```sh
apt install -y ntpsec
systemctl stop ntpsec
```

## CONFIGURE

Generate a customized ntp.conf and other system configuration for NTPsec.

```sh
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

## START

### FreeBSD

```sh
service ntpd start
```

### Pi OS / Debian / Linux

```sh
service ntpsec start
```

## VERIFY

1. Use [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq) commands
2. Measure your [offset](https://github.com/BYO-NTP/recipes/wiki/offset)


## REBUILD / UPDATE / UPGRADE

Should it be necessary to build/rebuild NTPsec from sources, these should help.

### FreeBSD Ports

```sh
pkg install -y git-lite portconfig bison pkgconf
test -f /usr/ports/UPDATING || git clone https://github.com/freebsd/freebsd-ports.git /usr/ports
cd /usr/ports/net/ntpsec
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
  - [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
  - [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
  - [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
  - [PPSAPI Interface for Precision Time Signals](https://docs.ntpsec.org/latest/kernpps.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
