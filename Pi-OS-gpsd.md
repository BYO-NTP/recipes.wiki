## INSTALL

```sh
apt install -y gpsd
sed -i \
	-e '/^DEVICES/ s|""|"/dev/ttyAMA0 /dev/pps0"|' \
	-e '/^USBAUTO/ s/true/false/' \
	-e '/^GPSD_OPTIONS/ s/=""/="--passive --badtime --nowait --speed 115200"/' \
	/etc/default/gpsd
systemctl enable gpsd
service gpsd start
```

## TEST

test that GPS is working with:

```sh
cgps   # q to quit
```

## References

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service HowTo](https://gpsd.io/gpsd-time-service-howto.html)
- [GPS hardware](https://gpsd.gitlab.io/gpsd/hardware.html)
- [ublox m8 chip tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
