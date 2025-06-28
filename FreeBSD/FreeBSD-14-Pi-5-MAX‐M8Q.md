| date | server |  os | gnss | daemon | 🎯 | 🗣️ |
| ---- | :----: | :-: | :--: | :----: | -- | -- |
| 2025-06 | Pi 5 | FreeBSD<br>14 | Waveshare MAX-M8Q | chrony<br>NTPsec<br>ntp | 2 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/1) |

## 0. Notes

Although the Waveshare HAT works fine on the Pi 5 with Pi OS, my attempts to get serial communication with the GPIO serial ports have failed. I suspect that the one PL011 that shows up is the console/debug port. That leaves connecting via USB, with a major loss of precision. 🤷🏼‍ A better choice for a Pi 5 is running [Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-M8Q).

## 1. Install OS

Install [FreeBSD for Pi 5](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-5)

## 2. Configure the GNSS

Configure the jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

See the [Assembly](#Assembly) photo if needed.

## 3. Configure USB

Avoid interference from the USB mouse:

```sh
sysrc devmatch_blocklist+="ums"
```

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

Verify the USB serial adapter

```sh
dmesg | egrep '(uart|pps|CP2102)'
```

```sh-session
uart0: <PrimeCell UART (PL011)> iomem 0x107d001000-0x107d0011ff irq 0 on acpi0
ugen0.2: <Silicon Labs CP2102 USB to UART Bridge Controller> at usbus0
uslcom0: <Silicon Labs CP2102 USB to UART Bridge Controller, class 0/0, rev 1.10/1.00, addr 1> on usbus0
```

## 4. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA precision 0.02 offset 0.052 poll 4 trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
#refclock nmea refid NMEA minpoll 2 maxpoll 4 time2 0.060 baud 115200 mode 8 prefer

# gpsd via SHM
#refclock shm unit 0 refid NMEA minpoll 2 maxpoll 4 time1 0.055 prefer

# gpsd via JSON driver
refclock gpsd mode 2 refid NMEA minpoll 2 maxpoll 4 time2 0.055 prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

Over 12-hour collection intervals, changing only the driver from direct NMEA (0.0134) to `shm` or `gpsd` (0.00288) made a notable improvement in the accuracy.

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.050
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)

### Assembly

Regrettably not pictured, the USB cable running from the GNSS HAT to the Pi.

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi5-ws-m8q-assembly.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi5-ws-m8q-assembly.jpeg" width="600px" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

## Performance

NTPsec

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-sec-gpsd.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-sec-gpsd.png" width="600px"></a>

Note that the NTPsec performance would be just as bad as the ntp results below were it not for switching to the `gpsd` driver.

ntp

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi5-bsd-m8q-ntp.png" width="600px"></a>
