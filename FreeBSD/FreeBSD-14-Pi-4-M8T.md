| date | server | os | gnss | daemon | 🎯 | 🗣️ |
| ---- | ------ | --- | --- | ----- | -------- | -- |
| 2025-05 | Raspberry Pi 4 | FreeBSD 14.2 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 1.41 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/10) |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

## 2. Assemble the WD22UGRC

There's a [Bill of Materials](#Bill-of-Materials) and assembly photos below. The WD22UGRC can be connected to the Pi 4 via wires to the GPIO header or via a USB serial TTL adapter.

## 3. Program the LEA-M8T unit

Plug a USB to serial adapter into a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 4. Enable PPS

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

## 5. Set up /dev/gps0

Choose From GPIO or USB, depending on how the WD22UGRC is connecting to the Pi.

### GPIO pins

#### 5.1 Install a [silent u-boot](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-u-boot-silent)

#### 5.2 Load pps-gpio

Add this to the `[all]` section of /boot/efi/config.txt

```sh
grep -q pps-gpio /boot/efi/config.txt || cat >> /boot/efi/config.txt <<EOF

# Huawei WD22UGRC
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1
EOF
```

#### 5.3 Create devfs links

For the NTP daemon(s):

```sh
grep pps0 /etc/devfs.conf || echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
grep -q gps0 /etc/devfs.conf || echo 'link	cuau0	gps0' >> /etc/devfs.conf
service devfs restart
```

#### 5.4 disconnect getty

tell getty to ignore ttyu0 (aka cuau0), the GPS serial port

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

#### 5.5 grant ntpd access to /dev/cuau0

Add the `ntpd` user to the `dialer` group:

```sh
pw groupmod dialer -m ntpd
```

Power off your Pi (`poweroff`) and connect the wires.

#### USB serial adapter

Enable PPS on the UART CTS pin (to match our wiring):

```sh
sysctl hw.usb.ucom.pps_mode=1
grep -q pps_mode /boot/loader.conf || echo 'hw.usb.ucom.pps_mode="1"' >> /boot/loader.conf
```

Create devfs links for the NTP daemon:

```sh
grep -q gps0 /etc/devfs.conf || cat >> /etc/devfs.conf <<EOL
link	cuaU0	gps0
link	cuaU0	gpspps0
link	cuaU0	pps0
EOL

service devfs restart
```

## 6. VERIFY

Verify that it's working:

```sh
dmesg | egrep '(uart|pps)'
```

```console
gpiopps0: <GPIO PPS> on ofwbus0
gpiopps0: PPS input on gpio0 pin 18
uart0: <PrimeCell UART (PL011)> mem 0x7e201000-0x7e2011ff irq 16 on simplebus0
```

Get some data from the new com port: (Control-C to disconnect):

```sh
cat /dev/gps0
```

```console
$GNRMC,203047.00,A,4746.15203,N,12219.54384,W,0.000,,120525,,,A,V*06

$GNZDA,203047.00,12,05,2025,00,00*79

$GNRMC,203048.00,A,4746.15203,N,12219.54384,W,0.000,,120525,,,A,V*09

$GNZDA,203048.00,12,05,2025,00,00*76

$GNRMC,203049.00,A,4746.15203,N,12219.54
^C
```

It works!

## 7. save your refclock config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.02 poll 4 offset 0.140
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 lock NMEA trust
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.124 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.0
EO_NTPSEC
)
```

Note: when connecting via USB, I've found `time1 0.1` is nearly perfect.

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.124 minjitter 0.3

server 127.127.22.0 minpoll 1 maxpoll 2 prefer
fudge  127.127.22.0 refid PPS time1 0.0 minjitter 0.01
EO_NTP
)
```

Note: when connecting via USB, I've found `time1 0.1` is nearly perfect.

Alternatively, using ntp's GPSD-NG driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPNG
server 127.127.46.0 mode 1 prefer
fudge 127.127.46.0 refid PPS time1 0.0 time2 0.120 stratum 6
EO_NTPNG
)
```

## 7. Install a NTP daemon

[chrony](https://github.com/BYO-NTP/recipes/wiki/chrony), [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec), or [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp).

## References

- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- FreeBSD man page [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
- [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- https://pinout.xyz/pinout/uart

### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$49** |

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are crossed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg">

Here it's wired to a USB adapter:

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/Huawei-WD22UGRC-assembled.jpeg">

Here it's wired to the Pi GPIO:

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg">


## PERFORMANCE

### Chrony

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi4-bsd-m8t-chrony.png" width="700px">

### NTPsec

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi4-bsd-m8t-sec.png" width="700px">

### ntp

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi4-pios-m8t-ntp.png" width="700px">

