| date |  server  | os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | --- | ---- | :----: | -- | -- |
| 2025-05 | Raspberry Pi 4<br>Raspberry Pi 5 | Pi OS<br>12 | Stratux VK-162 | chrony<br>NTPsec<br>ntp | 6 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/16) |

## 1. Install OS

Instructions for [Pi 4](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4) or [Pi 5](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5)

## 2. Configure the GNSS

Connect the VK-162 to a USB port of a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure USB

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

Exports a refclock config and then installs (if needed) and configures the NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.05
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/gpsd/install.sh | sh
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea mode 8 time1 0.05 baud 115200
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88
fudge 127.127.20.0 refid NMEA time2 0.05 minjitter 0.1
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

## MONITOR

- printf '\e[8;9;80t'; ssh -t $NTP_HOST watch -n2 ntpq -c peer

## Performance

<img src="https://byo-ntp.github.io/img/VK-162/chuwi-bsd-u7-sec.png">
