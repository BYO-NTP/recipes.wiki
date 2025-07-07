| date |  server  | os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :-: | ---- | :----: | -: | -- |
| 2025-06 | Raspberry Pi 4<br>Raspberry Pi 5 | Pi OS<br>12 | u-blox NEO-6M | chrony<br>NTPsec<br>ntp | ?<br>4 µs<br>31 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/17) |

## 1. Install OS

Instructions for [Pi 4](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4) or [Pi 5](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5)

## 2. Configure the GNSS

Connect the NEO-6M to a USB to Serial TTL adapter and plug the USB port into a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

After the GNSS is configured, wire it to the Pi as shown on the [Pi GPIO assembly page](https://github.com/BYO-NTP/recipes/wiki/Pi-GPIO#6M).

## 3. Configure the UART

Liberate the serial port from the console:

```sh
raspi-config nonint do_serial_hw 0
raspi-config nonint do_serial_cons 1
systemctl disable --now serial-getty@ttyAMA0.service
systemctl mask serial-getty@ttyAMA0.service
```

Create a symlink to `/dev/gps0`, and enable `low_latency` on the serial port:

```sh
apt install -y setserial
cat > /etc/udev/rules.d/10-gps.rules <<EOL
# symlink /dev/ttyAMA0 to /dev/gps0
KERNEL=="ttyAMA0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"

# configure the serial port for low latency.
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EOL
udevadm control --reload-rules
```

## 4. Enable PPS

```sh
apt install -y pps-tools
grep -q pps-gpio /boot/firmware/config.txt || cat >> /boot/firmware/config.txt <<EOWD

# u-Blox NEO-6M
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1

EOWD
reboot
```

Verify that the PPS module loaded:

```sh
lsmod | grep pps
```

```console
pps_gpio               12288  0
```

Test that PPS pulses are present (Control-C to cancel):

```sh
ppstest /dev/pps0
```

```console
trying PPS source "/dev/pps0"
found PPS source "/dev/pps0"
ok, found 1 source(s), now start fetching data...
source 0 - assert 1747026175.000003161, sequence: 4756 - clear  1747023968.100025259, sequence: 2549
source 0 - assert 1747026176.000000660, sequence: 4757 - clear  1747023968.100025259, sequence: 2549
^C
```

Note that if your GPS hasn't got a fix yet, you may need to wait up to 20 minutes before you get PPS output. Also, check the board and see that the PPS LED is blinking. If not, wait until it is. If necessary, move it outdoors where it has a clear view of the entire sky.

## 5. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.03 poll 2 offset 0.120
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 5 time2 0.07 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 3 maxpoll 4
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

or with gpsd:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_GPSD
refclock shm unit 0 refid NMEA minpoll 3 maxpoll 4 time1 0.065
refclock shm unit 2 refid PPS  minpoll 1 maxpoll 2 time1 0.0 prefer

#refclock gpsd unit 0   refid NMEA minpoll 3 maxpoll 4 time2 0.068 prefer
#refclock gpsd unit 128 refid PPS  minpoll 1 maxpoll 2 time1 0.0 flag1 1
# gpsd unit 128 works on FreeBSD (1.2.3) but not Debian 12 (1.2.4)
EO_NTPSEC_GPSD
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 6 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.07 minjitter 0.02

server 127.127.22.0 minpoll 3 maxpoll 4 prefer
fudge  127.127.22.0 refid PPS minjitter 0.005
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

## Observe

- watch the status in near real time:
  - printf '\e[8;9;80t'; ssh -t pi5 watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## Reference

- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- [Linux PPS](http://linuxpps.org/doku.php)
- [PPS - Pulse Per Second](https://www.kernel.org/doc/html/latest/driver-api/pps.html)
- [raspi-config CLI](https://www.raspberrypi.com/documentation/computers/configuration.html#raspi-config-cli)
  - [do_serial_hw](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-nonint)
  - [do_serial_console](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-console-nonint)
- https://pinout.xyz/pinout/uart

## Assembly

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" width="500px"></a>

## Performance

Chrony

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-bsd-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-bsd-6m-chrony.png" width="600px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-bsd-6m-sec-gpsd.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-bsd-6m-sec-gpsd.png" width="600px"></a>

ntp

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-pios-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-pios-6m-ntp.png" width="600px"></a>
