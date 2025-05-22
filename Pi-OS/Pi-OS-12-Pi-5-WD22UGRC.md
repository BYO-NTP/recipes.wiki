| date | server | os | gnss | daemon |
| ---- | ------ | --- | --- | ----- |
| 2025-05 | Raspberry Pi 5 | Pi OS 12 | Huawei WD22UGRC | chrony, NTPsec, ntp |

<a href="https://byo-ntp.github.io/recipes/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg"><img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg" width="300" alt="Pi 5 with Huawei WD22UGRC attached"></a>

## 1. [Install Pi OS 12](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5)

There's a [Bill of Materials](#Bill-of-Materials) and [assembly](#assembly) instructions below.

## 2. Configure the LEA-M8T

- Use [gpsctl](https://github.com/BYO-NTP/recipes/wiki/gpsctl)
- Connect to a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure the Serial port

Liberate the serial port from the console, create a symlink to `/dev/gps0`, and enable `low_latency` on the serial port:

```sh
apt install -y setserial
raspi-config nonint do_serial_cons 0
raspi-config nonint do_serial_hw 1
systemctl disable --now serial-getty@ttyAMA0.service
systemctl mask serial-getty@ttyAMA0.service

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

# Huawei WD22UGRC board w/LEA-M8T
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1

EOWD
reboot
```

## 5. Verify PPS is working

Check that the PPS module loaded:

```sh
lsmod | grep pps
```

Success:

```
pps_gpio               12288  0
```

Test that PPS pulses are present (Control-C to cancel):

```sh
ppstest /dev/pps0
```

```
trying PPS source "/dev/pps0"
found PPS source "/dev/pps0"
ok, found 1 source(s), now start fetching data...
source 0 - assert 1747026175.000003161, sequence: 4756 - clear  1747023968.100025259, sequence: 2549
source 0 - assert 1747026176.000000660, sequence: 4757 - clear  1747023968.100025259, sequence: 2549
^C
```

Note that if your GPS hasn't got a fix yet, you may need to wait up to 20 minutes before you get PPS output.

## 6. save your refclock config

### chrony, [drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.03 poll 2 offset 0.120
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 lock NMEA trust
EO_CHRONY
)
```

### NTPsec, driver [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html), [PPS](https://docs.ntpsec.org/latest/driver_pps.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.125 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2
EO_NTPSEC
)
```

### ntp, driver [NMEA](https://www.ntp.org/documentation/drivers/driver20/), [PPS](https://www.ntp.org/documentation/drivers/driver22/)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88 minpoll 3 maxpoll 4 prefer
fudge  127.127.20.0 refid NMEA time2 0.115 minjitter 0.003

server 127.127.22.0 minpoll 1 maxpoll 2
fudge  127.127.22.0 refid PPS
EO_NTP
)
```

## 7. Install and Configure a NTP daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)       | /etc/ntp.conf |

## Performance

### Chrony

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi5-pios-m8t-chrony.png">

### NTPsec

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi5-pios-m8t-sec.png">

### ntp

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi5-pios-m8t-ntp.png">

## References

- [raspi-config CLI](https://www.raspberrypi.com/documentation/computers/configuration.html#raspi-config-cli)
- https://pinout.xyz/pinout/uart
- adafruit [pi-setup instructions](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)

### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$49** |

### ASSEMBLY

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are crossed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

For science, and because my antenna said 3-5v, I also tested connecting 5V to the antenna pin and it works great!

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg">

Fully assembled:

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg">
