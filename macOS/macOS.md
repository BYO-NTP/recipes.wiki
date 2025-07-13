| date |  server  | os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :-: | ---- | :----: | -: | -- |
| 2025-07 | M3<br>MacBook Air | macOS<br>15 | NEO-7M<br>LEA-M8T | chrony<br>NTPsec | 1.5 ms<br>8.0 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/17) |

## Notes

1. macOS has no official PPS support, so 3e-3 is as good as we can get with a refclock. I tested [mac-pps](https://github.com/jclark/mac-pps) and it improves accuracy to within 3e-4.
2. there's no [udev](https://en.wikipedia.org/wiki/Udev) or [devfs](https://man.freebsd.org/cgi/man.cgi?devfs) equivalent on macOS, so ntp drivers such as [NMEA](https://www.ntp.org/documentation/drivers/driver20/) and [GPSD-NG](https://www.ntp.org/documentation/drivers/driver46/) that have hard coded paths to /dev/gps0 don't work.
3. [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) has improved that by adding a `path` option, so it has more refclock options available. I can think of no reason to prefer the legacy ntp over NTPsec.
4. Chrony accuracy is much better than ntp and NTPsec. Chrony has some great knobs to twiddle (poll, minsamples) that can smooth out the USB-induced latency.

## 1. Configure the GNSS

If it doesn't already have a USB port, wire the GNSS to a [USB](https://github.com/BYO-NTP/recipes/wiki/usb) to serial TTL adapter. Connect the assembly to a Windows computer with u-blox u-center installed. I run Windows under VMware Fusion and it works well. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 2. Install a NTP daemon

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_NMEA
refclock SHM 0 refid NMEA precision 0.02 poll 2 offset 0.06 prefer trust
EO_NTPSEC_NMEA
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sudo -E sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

NTPsec, using the [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html) driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_NMEA
refclock nmea path /dev/cu.usbmodem1101 minpoll 3 maxpoll 4 time2 0.06 mode 8 baud 115200 prefer
EO_NTPSEC_NMEA
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sudo -E sh
```

NTPsec, using [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) and the [SHM](https://docs.ntpsec.org/latest/driver_shm.html) driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_SHM
refclock shm unit 0 refid NMEA minpoll 3 maxpoll 4 time1 0.06
EO_NTPSEC_SHM
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sudo -E sh
```

NTPsec, using [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) and the [gpsd JSON](https://docs.ntpsec.org/latest/driver_gpsd.html) driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_JSON
refclock gpsd path /dev/cu.usbmodem1101 refid NMEA minpoll 3 maxpoll 4 time2 0.06 prefer
EO_NTPSEC_JSON
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sudo -E sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

ntp, using [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) via the [SHM](https://www.ntp.org/documentation/drivers/driver28/) driver.

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.28.2 minpoll 3 maxpoll 4 prefer
fudge  127.127.28.2 refid NMEA time1 0.06 minjitter 0.03
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sudo -E sh
```

## Observe

- watch the status in near real time:
  - sudo port install watch
  - printf '\e[8;9;80t'; watch -n2 chronyc sources
  - printf '\e[8;9;80t'; watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.


## References

- [mac-pps](https://github.com/jclark/mac-pps), [issue #1, results](https://github.com/jclark/mac-pps/issues/1)
- Jeff Geerling, [Using GPS...on a Mac](https://www.jeffgeerling.com/blog/2025/using-gps-most-accurate-time-possible-on-mac)

## Performance

Chrony

<a href="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-chrony.png" width="600px"></a>

NTPsec, NMEA

<a href="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-sec.png" width="600px"></a>

NTPsec, GPSD

<a href="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-sec-gpsd.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/m3-mac-7m-sec-gpsd.png" width="600px"></a>
