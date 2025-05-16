## 1. Install gpsd

```sh
sysrc gpsd_enable=YES
sysrc gpsd_devices="/dev/gps0 /dev/pps0"
sysrc gpsd_flags="--passive --speed 115200 --badtime --nowait"
pkg install -y gpsd-nox11
service gpsd start

cgps # watch it work, q to quit
ipcs -m # show the shared memory segments
```

## Reference

- [gpsd home](https://gpsd.io)
- [gpsd install](https://gpsd.io/installation.html)
- [gpsd Time Service HowTo](https://gpsd.io/gpsd-time-service-howto.html)
- [GPS hardware](https://gpsd.gitlab.io/gpsd/hardware.html)
