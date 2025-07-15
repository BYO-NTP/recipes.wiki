## INSTALL

### AUTO

```sh
curl -sS https://byo-ntp.github.io/tools/gpsd/install.sh | sh
```

[source code](https://github.com/BYO-NTP/tools/blob/main/gpsd/install.sh), and [discussion](https://github.com/orgs/BYO-NTP/discussions/2).

### MANUAL

#### FreeBSD

```sh
sysrc gpsd_enable=YES
sysrc gpsd_devices="/dev/gps0 /dev/pps0"
sysrc gpsd_flags="--passive --speed 115200 --badtime --nowait"
pkg install -y gpsd-nox11
pw groupmod dialer -m nobody
service gpsd start

ipcs -m # shows the shared memory segments
```

Build from source:

```sh
cd /usr/ports/astro/gpsd
pkg install -y pkgconf portconfig scons-py311
make install clean
```

#### Pi OS

```sh
apt install -y gpsd
sed -i \
	-e '/^DEVICES/ s|""|"/dev/gps0 /dev/pps0"|' \
	-e '/^USBAUTO/ s/true/false/' \
	-e '/^GPSD_OPTIONS/ s/=""/="--passive --badtime --nowait --speed 115200"/' \
	/etc/default/gpsd
systemctl enable gpsd
service gpsd start
```

## test that GPS is working

```sh
cgps    # q to quit
```

## References

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service HowTo](https://gpsd.io/gpsd-time-service-howto.html)
- [GPS hardware](https://gpsd.gitlab.io/gpsd/hardware.html)
- [ublox m8 chip tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
- script: [GPS debug info](https://gpsd.io/gpsdebuginfo)