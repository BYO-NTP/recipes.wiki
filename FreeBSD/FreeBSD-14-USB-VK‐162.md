| date |  server  |  os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :--: | :--: | :----: | -- | -- |
| 2025-05 | Raspberry Pi 4<br>Raspberry Pi 5<br>Chuwi Larkbox X | FreeBSD<br>14 | Stratux VK-162<br>u-blox 7 | chrony<br>NTPsec<br>ntp | 3 ms<br>3 ms<br>7 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/9)<br>[discuss](https://github.com/orgs/BYO-NTP/discussions/9)<br>[discuss](https://github.com/orgs/BYO-NTP/discussions/7) |

## 1. Install OS

Install instructions for [Pi 4](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4), [Pi 5](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-5), [Chuwi Larkbox](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Program the VK-162

Connect the USB plug to a Windows computer that has u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure USB

When a USB device is plugged in, FreeBSD emits a couple lines of text to the console and dmesg:

```sh
dmesg | grep -i gps
```

```console
ugen1.6: <u-blox AG - www.u-blox.com u-blox 7 - GPS/GNSS Receiver> at usbus1
umodem0: <u-blox AG - www.u-blox.com u-blox 7 - GPS/GNSS Receiver, class 2/0, rev 1.10/1.00, addr 5> on usbus1
```

That output tells us the device was attached with the `umodem` driver so we can read the docs for [umodem](https://man.freebsd.org/cgi/man.cgi?query=umodem&apropos=0&sektion=4&manpath=FreeBSD+14.2-RELEASE&arch=default&format=html) and determine that the USB device was attached at `/dev/cuaU*`.

```sh
ls /dev/cuaU*
```

And there we find `cuaU0`!

```console
/dev/cuaU0      /dev/cuaU0.init /dev/cuaU0.lock
```

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.054 precision 0.04 poll 4 trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

Note: on the pi4, I needed `offset -0.009`

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

When used with USB connected GNSS, the [gpsd](https://docs.ntpsec.org/latest/driver_gpsd.html) driver typically increases precision by a decimal place, so it's the default here:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock gpsd minpoll 1 maxpoll 3 time2 0.05 mode 2 prefer
#refclock nmea minpoll 3 maxpoll 4 time2 0.05 baud 115200 mode 8 prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_NMEA
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.05
EO_NTP_NMEA
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

Alternatively, using ntp's [GPSD-NG driver](https://www.ntp.org/documentation/drivers/driver46/) with gpsd:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_GPSD
server 127.127.46.0 minpoll 3 maxpoll 4 mode 0 prefer
fudge 127.127.46.0 refid NMEA time2 0.05 minjitter 0.05
EO_NTP_GPSD
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
gpsd_devices="/dev/cuaU0"
service gpsd restart
service ntpd restart
```

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- FreeBSD [umodem](https://man.freebsd.org/cgi/man.cgi?query=umodem&apropos=0&sektion=4&manpath=FreeBSD+14.2-RELEASE)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)

## Performance

chrony

<a href="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-chrony.png" width="500px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-sec.png" width="500px"></a>

ntp

<a href="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi5-bsd-u7-ntp.png" width="500px"></a>
