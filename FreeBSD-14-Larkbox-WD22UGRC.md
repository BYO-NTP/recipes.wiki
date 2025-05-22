## 0. SPECS

| item   | detail   |
| -------| ------------ |
| date  | 2025-05-12 |
| server | Chuwi Larkbox X |
| OS     | FreeBSD 14.2 |
| gnss   | Huawei WD22UGRC |
| gnss module | u-blox LEA-M8T |
| daemon(s) | chrony, NTPsec, ntp |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Chuwi-Larkbox-X)

## 2. Assemble the WD22UGRC

Since the Larkbox X has no serial ports, add one with a USB to TTL serial adapter.

#### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$61** |

The Huawei GPS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

There's a flood of the USB to TTL serial adapters available for ~ $15. Most will work with FreeBSD if they have a FTDI or Silicon Labs USB chip. Sadly, they are all USB 2.0. I've been unable to locate one with a USB 3.0 chip, which would decrease the USB latency.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

![Huawei-WD22UGRC-LEA-M8T](https://github.com/user-attachments/assets/9cae797f-eacc-4fa6-b9fd-3f85cd46dc16)

And this photo shows it all wired up:

![Huawei-WD22UGRC-assembled](https://github.com/user-attachments/assets/4434044c-01d6-4b52-a73e-2990b4b1fba1)

## 3. Program the LEA-M8T unit

Plug the USB adapter into a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 4. Configure the USB adapter

Plug the USB adapter into the FreeBSD server and a few lines of text should be emitted to the console, dmesg, and /var/log/messages:

```sh
➜ dmesg | grep -i ftdi
ugen1.7: <FTDI FT232R USB UART> at usbus1
uftdi0 on uhub2
uftdi0: <FTDI FT232R USB UART, class 0/0, rev 2.00/6.00, addr 6> on usbus1
```

This tells us that FreeBSD recognizes the USB adapter and [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) has connected the serial port to the system.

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

## 6. save your config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.140 precision 0.02
refclock PPS /dev/pps0 refid PPS lock NMEA trust poll 2
EO_CHRONY
)
```

### NTPsec, driver [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.135 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.101 prefer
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

```
server 127.127.46.0 mode 1 prefer
fudge 127.127.46.0 refid PPS time1 0.0 time2 0.120 stratum 6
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
