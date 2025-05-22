| date | server | os | gnss | daemon |
| ---- | ------ | --- | --- | ----- |
| 2025-05 | Raspberry Pi 4 | Pi OS 12 | Sratux VK-162 | chrony, NTPsec, ntp |

## 1. [Install Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-4)

## 2. Plug the VK-162 into a USB port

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

## 3. save your refclock config

### chrony, [drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.051
EO_CHRONY
)
```

### NTPsec, driver [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea mode 8 time1 0.051 baud 115200
EO_NTPSEC
)
```

### ntp, driver [NMEA](https://www.ntp.org/documentation/drivers/driver20/), [PPS](https://www.ntp.org/documentation/drivers/driver22/)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.1
EO_NTP
)
```

## 4. Install and Configure a NTP daemon

Install a NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)       | /etc/ntp.conf |
