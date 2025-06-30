| date | server |  os | gnss | daemon | 🎯 | 🗣️ |
| ---- | :----: | :-: | :--: | :----: | -: | -- |
| 2025-06 | Pi 5<br>Larkbox X | FreeBSD<br>14 | Waveshare MAX-M8Q | chrony<br>NTPsec<br>ntp | 2 µs<br>64 µs<br> 61 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/1) |

## Notes

The Waveshare HAT works best on the [Pi 4/5 with Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-M8Q) and the [Pi 4 with FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4-MAX%E2%80%90M8Q). Here it connects via USB, which works everywhere else.

## 1. Install OS

Install FreeBSD for [Pi 5](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-5) or [Larkbox X](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Configure the GNSS

Configure the jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Wire up the HAT to a FTDI-chip based [usb](https://github.com/BYO-NTP/recipes/wiki/usb) adapter and plug that into to your NTP server. See the [Assembly](#Assembly) photo below if needed.

## 3. Configure USB

Avoid interference from the USB mouse:

```sh
sysrc devmatch_blocklist+="ums"
```

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the USB serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs). Update `cuaU0` if necessary.

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

Verify the USB serial adapter:

```sh
usbconfig | grep -i uart
```

```sh-session
ugen1.7: <FT232 Serial (UART) IC Future Technology Devices International, Ltd> at usbus1, cfg=0 md=HOST spd=FULL (12Mbps) pwr=ON (90mA)
```

## 4. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA poll 4 offset 0.055 precision 2e-2 prefer
refclock PPS /dev/pps0 refid PPS  poll 2 offset 0.101 precision 4e-5 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 2 maxpoll 4 time2 0.09 baud 115200 mode 8 prefer
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.1
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

Or via the gpsd JSON driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_GPSD
refclock gpsd unit 0   refid NMEA minpoll 3 maxpoll 4 time2 0.09 prefer
refclock gpsd unit 128 refid PPS  minpoll 1 maxpoll 2 time1 0.0 flag1 1
EO_NTPSEC_GPSD
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.09

server 127.127.22.0 minpoll 3 maxpoll 4
fudge 127.127.22.0 refid PPS time1 0.1
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

Or via [gpsd] with the JSON driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_JSON
server 127.127.46.0 minpoll 3 maxpoll 4 mode 0 prefer
fudge 127.127.46.0 refid NMEA time2 0.15

server 127.127.46.128 minpoll 3 maxpoll 4 prefer
fudge 127.127.46.128 refid PPS flag1 1 time1 0.0
EO_NTP_JSON
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

Or via [gpsd] with the SHM driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_SHM
server 127.127.28.0 minpoll 3 maxpoll 4 prefer
fudge  127.127.28.0 refid NMEA time1 0.06 minjitter 0.03

server 127.127.28.2 minpoll 3 maxpoll 4 prefer
fudge  127.127.28.2 refid PPS time1 0.06 minjitter 0.03
EO_NTP_SHM
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- [USB](https://github.com/BYO-NTP/recipes/wiki/usb)

### Assembly

The built-in Silicon Labs USB adapter registers and enables NMEA communication but it does not expose PPS. Reading through the [M8Q schematic](https://files.waveshare.com/upload/e/e0/MAX-M8Q_GNSS_HAT_Sch.pdf) makes me believe that the PPS signal isn't wired to the USB adapter at all. Here I've wired the HAT to a $2 [FTDI USB to serial TTL adapter](https://www.aliexpress.us/item/3256805963737109.html). Note: the HAT doesn't power up without the 5V connected.

<a href="https://byo-ntp.github.io/img/MAX-M8Q/usb-m8q-assembly.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/usb-m8q-assembly.jpeg" width="500px" alt="USB adapter with Waveshare MAX-M8Q hat assembled"></a>

## Performance

Chrony

<a href="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-chrony.png" width="600px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-sec-gpsd.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-sec-gpsd.png" width="600px"></a>

ntp

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-ntp.png" width="600px"></a>
