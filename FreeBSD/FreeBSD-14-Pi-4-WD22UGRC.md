| date | server | os | gnss | daemon | accuracy | 🗣️ |
| ---- | ------ | --- | --- | ----- | -------- | -- |
| 2025-05 | Raspberry Pi 4 | FreeBSD 14.2 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 4.6 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/10) |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

## 2. Assemble the WD22UGRC

#### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$NN** |

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are crossed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg">

And this photo shows it all wired up:

- https://pinout.xyz/pinout/uart


## 3. Program the LEA-M8T unit

Plug the USB adapter into a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).


## 4. Enable GNSS hat and PPS

The distributed FreeBSD image doesn't include all the Pi overlays. Install them and copy to the SD card.

```sh
pkg install -y rpi-firmware
cp -p /usr/local/share/rpi-firmware/overlays/* /boot/efi/overlays/
```

Load the [gpsiopps](https://man.freebsd.org/cgi/man.cgi?query=gpiopps&apropos=0&sektion=0&manpath=NetBSD+10.1&arch=default&format=html) kernel module and allow the `ntpd` user read access:

```sh
kldload gpiopps
echo 'gpiopps_load="YES"' >> /boot/loader.conf
cat >> /etc/devfs.rules <<EONTP
[devfsrules_ntp=10]
add path 'gpiopps0' mode 0660 group ntpd
EONTP
sysrc devfs_system_ruleset+="devfsrules_ntp"
service devfs restart
```

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but the gpiopps module mounts it at `/dev/giopps0`. Add a devfs entry to alias it to `/dev/pps0`, and also for `/dev/gps0`.

```sh
grep pps0 /etc/devfs.conf || echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
grep gps0 /etc/devfs.conf || echo 'link    cuau0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 5. Pi support for UART (serial) NMEA & PPS

Add to /boot/efi/config.txt

```
[all]
dtparam=audio=off
dtoverlay=disable-bt
dtoverlay=disable-wifi

# Huawei WD22UGRC
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1
```

ttyu0 (aka cuau0) is our GPS, tell getty to ignore it:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

## 6. Reboot and verify

Power off your Pi (`poweroff`) and install the GPS hat. Power it on and verify that it's working:

```sh
➜ dmesg | egrep '(uart|pps)'
.....???

```

Configure the options on the newly attached serial device and get some data from it (Control-C to disconnect):

```sh
# stty -f /dev/cuaU0 raw 115200 cs8 clocal -cstopb
➜ cat /dev/cuaU0
$GNRMC,203047.00,A,4746.15203,N,12219.54384,W,0.000,,120525,,,A,V*06

$GNZDA,203047.00,12,05,2025,00,00*79

$GNRMC,203048.00,A,4746.15203,N,12219.54384,W,0.000,,120525,,,A,V*09

$GNZDA,203048.00,12,05,2025,00,00*76

$GNRMC,203049.00,A,4746.15203,N,12219.54
^C
```

It works!

Enable PPS on the UART CTS pin (to match our wiring):

```sh
sysctl hw.usb.ucom.pps_mode=1
grep -q pps_mode /boot/loader.conf || echo 'hw.usb.ucom.pps_mode="1"' >> /boot/loader.conf
```

## 5. Set up /dev/gps0 and /dev/pps0

Create devfs links so that our NTP daemons and gpsd do not need any special configuration:

```sh
grep -q gps0 /etc/devfs.conf || cat >> /etc/devfs.conf <<EOL
link	cuaU0	gps0
link	cuaU0	pps0
link	cuaU0	gpspps0
EOL

service devfs restart
```

Add the `ntpd` user to the `dialer` group, to grant permission to access the serial device:

```sh
pw groupmod dialer -m ntpd
```

## 6. save your refclock config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.140 precision 0.02
refclock PPS /dev/pps0 refid PPS lock NMEA trust poll 2 precision 4e-7
EO_CHRONY
)
```

### NTPsec, [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 4 maxpoll 4 time2 0.135 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 4 maxpoll 4 time1 0.101
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 4 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.134 minjitter 0.3

server 127.127.22.0 minpoll 4 maxpoll 4
fudge  127.127.22.0 refid PPS time1 0.098 minjitter 0.01
EO_NTP
)
```

Alternatively, using the GPSD-NG driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPNG
server 127.127.46.0 mode 1 prefer
fudge 127.127.46.0 refid PPS time1 0.0 time2 0.120 stratum 6
EO_NTPNG
)
```

## 7. Install and Configure a ntp daemon

Install your preferred [NTP daemon](https://github.com/BYO-NTP/recipes/wiki/ntpd). Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp) | /etc/ntp.conf |


## 8. Monitor it

I use [telegraf](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-telegraf) + influxdb + grafana.


## References

- FreeBSD man page [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
