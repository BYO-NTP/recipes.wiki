| date |  server  | os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | --- | ---- | :----: | -: | -- |
| 2025-05 | Raspberry Pi 4<br>Raspberry Pi 5 | Pi OS<br>12 | Waveshare MAX-M8Q<br>GNSS HAT | chrony<br>NTPsec<br>ntp | 0.7 µs<br>2.0 µs<br>2.0 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/11) |

## 1. Install OS

Instructions to install Pi OS 12 on [Pi 4](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4) or [Pi 5](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5)

## 2. Configure the GNSS

Configure the jumpers on the HAT to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure the UART

Liberate the serial port from the console:

```sh
raspi-config nonint do_serial_hw 0
raspi-config nonint do_serial_cons 1
systemctl disable --now serial-getty@ttyAMA0.service
systemctl mask serial-getty@ttyAMA0.service
```

Create a symlink to `/dev/gps0` and enable `low_latency` on the serial port:

```sh
apt install -y setserial
cat > /etc/udev/rules.d/10-gps.rules <<EOL
# symlink /dev/ttyAMA0 to /dev/gps0
KERNEL=="ttyAMA0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"

# configure the serial port for low latency.
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EOL
```

## 4. Configure PPS

```sh
apt install -y pps-tools
grep -q pps-gpio /boot/firmware/config.txt || cat >> /boot/firmware/config.txt <<EOWV

# Waveshare MAX-M8Q GNSS hat
dtoverlay=pps-gpio,gpiopin=18

EOWV
reboot
```

Verify that the PPS module loaded:

```sh
lsmod | grep pps
```

```console
pps_gpio               12288  0
```

Verify PPS is working (Control-C to cancel)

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

Hooray!

If the GNSS hasn't got a fix yet, you may need to wait up to 20 minutes before you get PPS output.

## 5. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA poll 2 offset 0.057 precision 2e-2
refclock PPS /dev/pps0 refid PPS  poll 2 lock NMEA trust precision 3e-6
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.052 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

or with gpsd, via the SHM driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_SHM
refclock shm unit 0 refid NMEA minpoll 3 maxpoll 4 time1 0.053
refclock shm unit 2 refid PPS  minpoll 1 maxpoll 2 prefer
EO_NTPSEC_SHM
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.052 minjitter 0.03

server 127.127.22.0 minpoll 3 maxpoll 4
fudge  127.127.22.0 refid PPS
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

## References

- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- tiagofreire - [Raspberry Pi 5B NTP Server - Stratum 1 (with Uputronics GPS HAT)](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/tree/main)
- [Austin - Pi 5 + PPS + chrony](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [Austin - Pi + USB](https://austinsnerdythings.com/2021/09/29/millisecond-accurate-chrony-ntp-with-a-usb-gps-for-12-usd/)
- [raspi-config CLI](https://www.raspberrypi.com/documentation/computers/configuration.html#raspi-config-cli)
  - [do_serial_hw](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-nonint)
  - [do_serial_console](https://www.raspberrypi.com/documentation/computers/configuration.html#serial-console-nonint)

## Performance

Chrony

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-chrony.png" width="700px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntp.png" width="700px"></a>

ntp

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-sec.png" width="700px"></a>
