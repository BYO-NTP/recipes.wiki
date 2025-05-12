## Install Chrony on Pi OS

### Install gpsd

```sh
apt install -y gpsd
sed -i \
	-e '/^DEVICES/ s|""|"/dev/ttyAMA0"|' \
	-e '/^USBAUTO/ s/true/false/' \
	-e '/^GPSD_OPTIONS/ s/=""/="--passive --badtime --nowait --speed 115200"/' \
	/etc/default/gpsd
service gpsd start

# test that GPS is working with:
cgps
```


```sh
apt install -y chrony
```

## References

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service HowTo](https://gpsd.io/gpsd-time-service-howto.html)
- [GPS hardware](https://gpsd.gitlab.io/gpsd/hardware.html)
