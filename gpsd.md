## Install

### FreeBSD

```sh
pkg install -y gpsd-nox11
sysrc gpsd_enable=YES
sysrc gpsd_devices="/dev/gps0"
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
systemctl stop gpsd.socket
systemctl disable gpsd.socket
```


## References

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service Howto](https://gpsd.io/gpsd-time-service-howto.html)