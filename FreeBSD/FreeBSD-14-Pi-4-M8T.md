| date |  server  |  os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :--: | :--: | :----: | -: | -- |
| 2025-05 | Raspberry Pi 4 | FreeBSD<br>14 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 1.4 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/10) |

## 1. Install OS

**1.1** Install [FreeBSD on Pi 4](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

**1.2** Install [a silent u-boot](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-u-boot-silent)

## 2. Configure the GNSS

**2.1** Wire the WD22UGRC to a USB to serial TTL adapter. Connect the assembly to a Windows computer with u-blox u-center installed. Configure the LEA-M8T per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

**2.2** Wire the WD22UGRC to the Pi 4 GPIO headers as shown in the assembly photos below. There's also a [Bill of Materials](#Bill-of-Materials). USB only (no serial) instructions are [here](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-USB-M8T).

## 3. Configure UART

Tell getty to ignore `ttyu0` (aka cuau0), the GPS serial port:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo 'link	cuau0	gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Configure PPS

The distributed FreeBSD image doesn't include most Pi overlays. Install the package and copy the overlays to the SD card.

```sh
pkg install -y rpi-firmware
cp -p /usr/local/share/rpi-firmware/overlays/* /boot/efi/overlays/
```

Enable the `pps-gpio` overlay by adding this block to the `[all]` section of /boot/efi/config.txt:

```sh
grep -q pps-gpio /boot/efi/config.txt || cat >> /boot/efi/config.txt <<EOF

# Huawei WD22UGRC
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1
EOF
```

Load the FreeBSD [gpsiopps](https://man.freebsd.org/cgi/man.cgi?query=gpiopps&apropos=0&sektion=0&manpath=NetBSD+10.1&arch=default&format=html) kernel module and link it to `/dev/pps0`:

```sh
kldload gpiopps
sysrc -f /boot/loader.conf gpiopps_load="YES"
```

Grant `ntpd` read access to `/dev/gpiopps0`:

```sh
grep -q gpiopps0 /etc/devfs.rules || cat >> /etc/devfs.rules <<EONTP
[devfsrules_ntp=10]
add path 'gpiopps0' mode 0660 group ntpd
EONTP
sysrc devfs_system_ruleset+="devfsrules_ntp"
```

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but the gpiopps module mounts it at `/dev/giopps0`. Alias it to `/dev/pps0`.

```sh
grep -q pps0 /etc/devfs.conf && sed -i '' -e 's/^link.*pps0$//g' /etc/devfs.conf
echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
service devfs restart
```

Power off your Pi (`poweroff`), connect the wires, and then verify that it works:

```sh
dmesg | egrep '(uart|pps)'
```

```console
gpiopps0: <GPIO PPS> on ofwbus0
gpiopps0: PPS input on gpio0 pin 18
uart0: <PrimeCell UART (PL011)> mem 0x7e201000-0x7e2011ff irq 16 on simplebus0
```

Read some data from gps0: (Control-C to disconnect):

```sh
stty -f /dev/gps0 raw 115200 cs8 clocal -cstopb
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

## 5. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.02 poll 4 offset 0.140
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.124 mode 8 baud 115200 prefer
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.0
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.124 minjitter 0.3

server 127.127.22.0 minpoll 3 maxpoll 4 prefer
fudge  127.127.22.0 refid PPS time1 0.0 minjitter 0.01
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- FreeBSD man page [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
- [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)

### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$49** |

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

### Assembly

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are crossed. If your antenna supports it (all of mine do), connect 5V to `pin 1`.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

<a href="https://byo-ntp.github.io/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg" width="400px"></a>

Click photos to embiggen.

Wired to the Pi 5 GPIO (identical wiring as Pi 4):

<a href="https://byo-ntp.github.io/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg" width="400px"></a>

## Performance

Chrony

<a href="https://byo-ntp.github.io/img/WD22UGRC/pi4-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi4-bsd-m8t-chrony.png" width="700px"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/WD22UGRC/pi4-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi4-bsd-m8t-sec.png" width="700px"></a>

ntp

<a href="https://byo-ntp.github.io/img/WD22UGRC/pi4-pios-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi4-pios-m8t-ntp.png" width="700px"></a>
