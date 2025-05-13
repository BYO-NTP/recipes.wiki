## 1. [Install Pi OS 12](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4)

## 2. Enable the GNSS HAT

```
cat >> /boot/firmware/config.txt <<EOWV
# For Waveshare MAX-M8Q GNSS hat
dtoverlay=miniuart-bt
dtoverlay=pps-gpio,gpiopin=18,capture_clear
enable_uart=1
init_uart_baud=115200

EOWV
```

Liberate the serial port from the console

```sh
raspi-config
```

In the **Interfacing Options** menu, choose serial. Set the options: Login Shell (no) Hardware (yes)

```sh
systemctl disable --now serial-getty@ttyAMA0.service
apt install -y pps-tools
reboot
```

References:

- adafruit [pi-setup instructions](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)


After rebooting, verify PPS is working:

```sh
# lsmod | grep pps
pps_gpio               12288  0

# ppstest /dev/pps0   # Control-C to cancel
trying PPS source "/dev/pps0"
found PPS source "/dev/pps0"
ok, found 1 source(s), now start fetching data...
source 0 - assert 1747026175.000003161, sequence: 4756 - clear  1747023968.100025259, sequence: 2549
source 0 - assert 1747026176.000000660, sequence: 4757 - clear  1747023968.100025259, sequence: 2549
^C
```

## 3. Optimize

Decrease the serial latency:

```sh
apt install -y setserial
cat >> /etc/udev/rules.d/gps.rules <<EOR
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EOR
```

## 4. Install and Configure a NTP daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| Chrony | [Chrony](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntpsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntp)       | /etc/ntp.conf |
| OpenNTPD | [OpenNTPD](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-openntpd) | /etc/openntpd/ntp.conf |


### Chrony

```
refclock SHM 0 refid NMEA offset 0.057
refclock SHM 1 refid PPS  lock SHM
```

### NTPsec, [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html) driver

```
refclock nmea prefer mode 8 flag1 1 time2 0.125 baud 115200 path /dev/ttyAMA0 ppspath /dev/pps0
```

### ntp

```

```

### openntpd

```sh
sensor nmea0 correction 1000 refid NMEA
```

## References

- tiagofreire - [Raspberry Pi 5B NTP Server - Stratum 1 (with Uputronics GPS HAT)](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/tree/main)
- [Austin - Pi 5 + PPS + Chrony](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [Austin - Pi + USB](https://austinsnerdythings.com/2021/09/29/millisecond-accurate-chrony-ntp-with-a-usb-gps-for-12-usd/)
