## Install

### FreeBSD

```sh
pkg install -y gpsd-nox11
sysrc gpsd_enable=YES
sysrc gpsd_devices="/dev/gps0 /dev/pps0"
sysrc gpsd_flags="--passive --speed 115200 --badtime --nowait"
service gpsd start

cgps # watch it work, q to quit
ipcs -m # shows the shared memory segments
```

### Pi OS

```sh
apt install gpsd
sed -i \
	-e '/^DEVICES/ s|""|"/dev/ttyACM0"|' \
	-e '/^USBAUTO/ s/true/false/' \
	-e '/^GPSD_OPTIONS/ s/=""/="--passive --badtime --nowait --speed 115200"/' \
	/etc/default/gpsd
service gpsd start

# test that GPS is working with:
cgps
```

### Ubuntu

```sh
apt install -y pps-tools gpsd gpsd-clients i2c-tools
sed -i \
	-e '/^DEVICES/ s|""|"/dev/ttyACM0"|' \
	-e '/^USBAUTO/ s/true/false/' \
	-e '/^GPSD_OPTIONS/ s/=""/="--passive --badtime --nowait --speed 115200"/' \
	/etc/default/gpsd
systemctl stop gpsd.socket
systemctl disable gpsd.socket
service gpsd start
```


## References

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service HowTo](https://gpsd.io/gpsd-time-service-howto.html)
- [GPS hardware](https://gpsd.gitlab.io/gpsd/hardware.html)
- [ntp gpsd-ng driver](https://www.ntp.org/documentation/drivers/driver46/)
