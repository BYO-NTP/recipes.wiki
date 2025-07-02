| date |  server  |  os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :--: | ---- | :----: | -: | -- |
| 2025-05 | Raspberry Pi 4<br>Raspberry Pi 5 | Pi OS<br>12 | Stratux VK-162 | chrony<br>NTPsec<br>ntp | 1 ms<br>6 ms<br>6 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/16) |

## 1. Install OS

Instructions for [Pi 4](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4) or [Pi 5](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5)

## 2. Configure the GNSS

Connect the VK-162 to a USB port of a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Then plug the USB plug into your NTP server.

## 3. Configure USB

The VK-162 presents itself to the system via the [cdc_acm](https://docs.kernel.org/usb/acm.html) driver, so look for that:

```sh
dmesg | grep cdc_acm | grep tty
```

```console
[    4.708559] cdc_acm 1-1.1:1.0: ttyACM0: USB ACM device
```

And there is the GPS unit, at `ttyACM0`. If it presents at another location, like `ttyACM1`, adjust the following commands accordingly.

- symlink /dev/ttyACM0 to /dev/gps0
- configure the USB serial port for low latency

```sh
apt install -y setserial
/bin/setserial /dev/ttyACM0 low_latency
cat > /etc/udev/rules.d/10-gps.rules <<EOL
KERNEL=="ttyACM0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"
KERNEL=="ttyACM0", RUN+="/bin/setserial /dev/ttyACM0 low_latency"
EOL

udevadm control --reload-rules
udevadm trigger
```

## 4. Install a NTP daemon

| host | offset |
| ---- | ------ |
| pi5  | 0.7 |
| pi4  |   |

Exports a refclock config and then installs (if needed) and configures the NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA poll 3 offset 0.06 precision 0.03 prefer
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea minpoll 3 maxpoll 4 time2 0.052 mode 8 baud 115200
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

The [gpsd driver](https://docs.ntpsec.org/latest/driver_gpsd.html) would improve accuracy here, but it's not built into the apt package.

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88
fudge 127.127.20.0 refid NMEA time2 0.052 minjitter 0.1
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

- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- Linux [CDC ACM](https://docs.kernel.org/usb/acm.html)

## Performance

chrony

<a href="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-chrony.png" width="600px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-sec.png" width="600px"></a>

ntp

<a href="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/VK-162/pi4-pios-u7-ntp.png" width="600px"></a>
