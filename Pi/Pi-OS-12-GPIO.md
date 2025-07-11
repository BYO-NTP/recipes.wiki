| date |  server  | os  | gnss | daemon | 🗣️ |
| ---- | :------: | :-: | ---- | :----: | -- |
| 2025-06 | Raspberry Pi 4<br>Raspberry Pi 5 | Pi OS<br>12 | 6M<br>U7<br>M8Q<br>M8T | chrony<br>NTPsec<br>ntp | [discuss](https://github.com/orgs/BYO-NTP/discussions/12) |

## 1. Install OS

Install Pi OS 12 (Bookworm) per the instructions for [Pi 4](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4) or [Pi 5](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5).

## 2. Configure the GNSS

Follow the instructions for your GNSS on the [Assemble Pi GPIO](https://github.com/BYO-NTP/recipes/wiki/Assemble-Pi-GPIO) page.

## 3. Configure the UART

Liberate the serial port from the console:

```sh
raspi-config nonint do_serial_hw 0
raspi-config nonint do_serial_cons 1
systemctl disable --now serial-getty@ttyAMA0.service
systemctl mask serial-getty@ttyAMA0.service
```

Symlink the TTY at `/dev/ttyAMA0` to `/dev/gps0` where the NTP daemons expect it. Enable `low_latency` on the serial port:

```sh
apt install -y setserial
cat > /etc/udev/rules.d/10-gps.rules <<EO_UDEV
# symlink /dev/ttyAMA0 to /dev/gps0
KERNEL=="ttyAMA0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"

# configure the serial port for low latency.
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EO_UDEV
udevadm control --reload-rules
udevadm trigger
```

## 4. Configure PPS

```sh
apt install -y pps-tools
grep -q pps-gpio /boot/firmware/config.txt || cat >> /boot/firmware/config.txt <<EOWD

# PPS from GPIO connected GNSS
dtoverlay=pps-gpio,gpiopin=18

EOWD
```

Reboot the Pi:

```sh
reboot
```

## 5. Verify UART & PPS

Verify that the serial port is found by the OS:

```sh
dmesg | grep -i uart
```

```console
[    0.048259] Serial: AMBA PL011 UART driver
[    0.049274] 107d001000.serial: ttyAMA10 at MMIO 0x107d001000 (irq = 16, base_baud = 0) is a PL011 rev3
[    3.155154] pl011-axi 1f00030000.serial: cts_event_workaround enabled
[    3.165578] 1f00030000.serial: ttyAMA0 at MMIO 0x1f00030000 (irq = 126, base_baud = 0) is a PL011 AXI
```

In the output we see two serial ports. This is a Pi 5 so `ttyAMA10` is the dedicated console port and `ttyAMA0` is the GPIO serial port 0 that the GNSS is wired to.

Configure the serial port and read some data from `/dev/gps0`: (Control-C to disconnect):

```sh
stty -F /dev/gps0 cs8 clocal -cstopb -parenb -echo raw 115200
cat /dev/gps0
```

```console
$GNGGA,225430.00,4746.15203,N,12219.54384,W,1,12,99.99,128.2,M,-18.6,M,,*49
$GNZDA,225430.00,09,07,2025,00,00*71
$GNGGA,225431.00,4746.15203,N,12219.54384,W,1,12,99.99,128.2,M,-18.6,M,,*48
$GNZDA,225431.00,09,07,2025,00,00*70
$GNGGA,225432.00,4746.15203,N,12219.54384,W,1,12,99.99,128.2,M,-18.6,M,,*4B
$GNZDA,225432.00,09,07,2025,00,00*73
^C
```

It works!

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
source 0 - assert 1752101802.415352718, sequence: 224 - clear  0.000000000, sequence: 0
source 0 - assert 1752101803.415361180, sequence: 225 - clear  0.000000000, sequence: 0
source 0 - assert 1752101804.415369716, sequence: 226 - clear  0.000000000, sequence: 0
^C
```

Yay, that works too.

Note: it can take up to 20 minutes for the GNSS to get a fix and start outputting PPS signals. If the board has a PPS LED, it will blink every second when it has a fix. If necessary, move the GPS unit to where it has a clear view of the entire sky.

## 6. Install a NTP daemon

### Offsets

The latency of each GNSS requires a custom offset (in milliseconds). Export the GNSS specific offset from the table that matches your GNSS:

| gnss| NMEA  | gpsd  |
| ---:| :---- | :---- |
| M8T | 0.1   | 0.12  |
| M8Q | 0.1   | 0.06  |
|  7M | 0.11  |       |
|  6M | 0.07  |  .12  |

```sh
export GNSS_OFFSET_NMEA=""
```

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 4e-2 poll 2 offset $GNSS_OFFSET_NMEA
refclock PPS /dev/pps0 refid PPS  precision 4e-6 poll 2 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 $GNSS_OFFSET_NMEA prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

or with gpsd:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_GPSD
refclock shm unit 0 refid NMEA minpoll 3 maxpoll 4 time1 $GNSS_OFFSET_NMEA
refclock shm unit 2 refid PPS  minpoll 1 maxpoll 2 prefer

#refclock gpsd unit 0   refid NMEA minpoll 3 maxpoll 4 time2 0.068 prefer
#refclock gpsd unit 128 refid PPS  minpoll 1 maxpoll 2 flag1 1
# gpsd unit 128 works on FreeBSD (1.2.3) but not Debian 12 (1.2.4)
EO_NTPSEC_GPSD
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

Note, if the GNSS doesn't maintain a solid 3D fix, setting `minpoll 4 maxpoll 6` can greatly reduce the inaccuracies when the fix is lost.

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 6 mode 80 prefer
fudge  127.127.20.0 refid NMEA time2 $GNSS_OFFSET_NMEA minjitter 0.02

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

- BYO-NTP: [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss), [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- Linux: [PPS](http://linuxpps.org/doku.php), [PPS - Pulse Per Second](https://www.kernel.org/doc/html/latest/driver-api/pps.html)
- raspi-config: [CLI](https://www.raspberrypi.com/documentation/computers/configuration.html#raspi-config-cli)
  - [do_serial_hw](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-nonint), [do_serial_console](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-console-nonint)
- https://pinout.xyz/pinout/uart
- tiagofreire - [Raspberry Pi 5B NTP Server - Stratum 1 (with Uputronics GPS HAT)](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/tree/main)
- [Austin - Pi 5 + PPS + chrony](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [Austin - Pi + USB](https://austinsnerdythings.com/2021/09/29/millisecond-accurate-chrony-ntp-with-a-usb-gps-for-12-usd/)

## Performance

| gnss | chrony | NTPsec |  ntp  |
| :---:| :----: | :----: | :----: |
| M8T  | 0.174 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-chrony.png" width="250px"></a> | 3 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-sec.png" width="250px"></a> | 5 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi5-pios-m8t-ntp.png" width="250px"></a> |
| M8Q  | 0.170 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-chrony.png" width="250px"></a> | 2 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-sec.png" width="250px"></a> | 3 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi5-pios-m8q-ntp.png" width="250px"></a> |
| 7M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-pios-7m-ntp.png" width="250px"></a> |
| 6M  | 0.2 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi4-pios-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi4-pios-6m-chrony.png" width="250px"></a> | 6 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi4-pios-6m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi4-pios-6m-sec.png" width="250px"></a> | 5 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi5-pios-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi5-pios-6m-ntp.png" width="250px"></a> |
