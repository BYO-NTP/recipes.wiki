## Notes

1. macOS has no PPS support, so +/- a few ms is as good as you can get with a refclock.
2. there's no [udev](https://en.wikipedia.org/wiki/Udev) or [devfs](https://man.freebsd.org/cgi/man.cgi?devfs) equivalent on macOS, so ntp drivers such as [NMEA](https://www.ntp.org/documentation/drivers/driver20/) and [GPSD-NG](https://www.ntp.org/documentation/drivers/driver46/) that have hard coded paths to /dev/gps0 won't work.
3. 


## NTPsec

# NMEA driver
refclock nmea minpoll 3 maxpoll 4 time2 0.06 mode 8 baud 115200 prefer path /dev/cu.usbserial-0202UUOD


This example uses [gpsd] via the [JSON](https://www.ntp.org/documentation/drivers/driver46/) driver.

```console
server 127.127.46.0 minpoll 3 maxpoll 4 mode 0 prefer
fudge 127.127.46.0 refid NMEA time2 0.06 minjitter 0.03
```


## ntp

This example uses [gpsd]() via the [SHM](https://www.ntp.org/documentation/drivers/driver28/) driver.

```console
server 127.127.28.2 minpoll 3 maxpoll 4 prefer
fudge  127.127.28.2 refid NMEA time1 0.06 minjitter 0.03
```
