## 1. [Install Pi OS 12](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4)

## 2. Enable the GNSS HAT

```
cat >> /boot/firmware/config.txt <<EOWV

# Waveshare MAX-M8Q GNSS hat
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1

EOWV
```

## 3. Configure the serial port

Liberate the serial port from the console:

```sh
systemctl disable --now serial-getty@ttyAMA0.service
raspi-config
```

In the **Interfacing Options** menu, choose **Serial Port**. Answer the questions: Login Shell (no) Hardware (yes). Ok, Finish, Reboot.

Reference: adafruit [pi-setup instructions](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)

After rebooting:

- symlink /dev/ttyAMA0 to /dev/gps0
- configure the serial port for low latency

```sh
apt install -y setserial
/bin/setserial /dev/ttyAMA0 low_latency
cat > /etc/udev/rules.d/10-gps.rules <<EOL
KERNEL=="ttyAMA0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EOL

udevadm control --reload-rules
udevadm trigger
```

## 4. Verify

verify PPS is working

```sh
apt install -y pps-tools
lsmod | grep pps
```

```
pps_gpio               12288  0
```

```sh
ppstest /dev/pps0   # Control-C to cancel
```

```
trying PPS source "/dev/pps0"
found PPS source "/dev/pps0"
ok, found 1 source(s), now start fetching data...
source 0 - assert 1747026175.000003161, sequence: 4756 - clear  1747023968.100025259, sequence: 2549
source 0 - assert 1747026176.000000660, sequence: 4757 - clear  1747023968.100025259, sequence: 2549
^C
```


### chrony, [drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.057 precision .02
refclock PPS /dev/pps0 refid PPS lock NMEA poll 2 precision 3e-6 trust
EO_CHRONY
)
```

### NTPsec, drivers [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html) & [PPS](https://docs.ntpsec.org/latest/driver_pps.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.052 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2
EO_NTPSEC
)
```

or with gpsd, via the SHM driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_SHM
refclock shm unit 0 refid NMEA minpoll 3 maxpoll 4 time1 0.045
refclock shm unit 2 refid PPS  minpoll 1 maxpoll 2 prefer
EO_NTPSEC_SHM
)
```

### ntp, drivers [NMEA](https://www.ntp.org/documentation/drivers/driver20/) & [PPS](https://www.ntp.org/documentation/drivers/driver22/)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 4 maxpoll 4 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.115 minjitter 0.003

server 127.127.22.0 minpoll 4 maxpoll 4
fudge 127.127.22.0 refid PPS
EO_NTP
)
```

## 6. Install and Configure a NTP daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)       | /etc/ntp.conf |


## References

- tiagofreire - [Raspberry Pi 5B NTP Server - Stratum 1 (with Uputronics GPS HAT)](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/tree/main)
- [Austin - Pi 5 + PPS + chrony](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [Austin - Pi + USB](https://austinsnerdythings.com/2021/09/29/millisecond-accurate-chrony-ntp-with-a-usb-gps-for-12-usd/)
