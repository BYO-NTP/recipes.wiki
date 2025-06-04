| date | server | os | gnss | daemon | 🎯 | 🗣️ |
| ---- | ------ | --- | --- | ----- | --------- | ---------- |
| 2025-06-04 | Chuwi Larkbox X | FreeBSD 14.2 | u-blox NEO-6M | chrony<BR>NTPsec<BR>ntp | 12 µs | [link](https://github.com/orgs/BYO-NTP/discussions/17)

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

There's a [Bill of Materials](#Bill-of-Materials) and [assembly](#assembly) instructions below.

## 2. Program the NEO-6M

Connect the serial pins to the USB adapter and connect to a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure the USB adapter

Plug the USB adapter into the FreeBSD server and a few lines of text should be emitted to the console, dmesg, and /var/log/messages:

```sh
dmesg | grep -i ftdi
```

```sh-session
ugen1.7: <FTDI FT232R USB UART> at usbus1
uftdi0 on uhub2
uftdi0: <FTDI FT232R USB UART, class 0/0, rev 2.00/6.00, addr 6> on usbus1
```

FreeBSD has recognized the USB adapter and [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) has connected the serial port to the system.

Get some data from it (Control-C to disconnect):

```sh
stty -f /dev/cuaU0 raw 115200 cs8 clocal -cstopb
cat /dev/cuaU0
```

```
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

## 5. Add Links to /dev/gps0 and /dev/pps0

Create devfs links for the NTP daemons and gpsd:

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

## 6. CHOOSE

Export REFCLOCK definitions for your ntp daemon:

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.02 poll 4 offset 0.074 trust
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 offset 0.101 lock NMEA
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
#refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.135 prefer mode 8 baud 115200
#refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.101 prefer
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
#server 127.127.20.0 minpoll 4 maxpoll 4 mode 88 prefer
#fudge  127.127.20.0 refid NMEA time2 0.134 minjitter 0.3

#server 127.127.22.0 minpoll 4 maxpoll 4
#fudge  127.127.22.0 refid PPS time1 0.098 minjitter 0.01
EO_NTP
)
```

Alternatively, using ntp's GPSD-NG driver:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_NG
server 127.127.46.0 mode 1 prefer
fudge 127.127.46.0 refid PPS time1 0.0 time2 0.120 stratum 6
EO_NTP_NG
)
```

## 7. Install a NTP daemon

[chrony](https://github.com/BYO-NTP/recipes/wiki/chrony), [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec), or [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp).

## REFERENCES

- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- FreeBSD man page [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi)
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- Sven Reifschneider, [High Precision Time with GPS on Pi](https://reifschneider.digital/blog/high-precision-time-gps-raspberry-pi-ntp)

### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| USB NEO 6M module | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| F-F Breadboard Jumper wires | [Amzn](https://www.amazon.com/EDGELEC-Breadboard-1pin-1pin-Connector-Multicolored/dp/B07GD312VG) | $7 |
| **Total** |      | **$36** |


### Assembly

Since modern mini PCs have no serial ports, add one with a USB to TTL serial adapter.

There's a flood of the USB to TTL serial adapters available for ~ $15. Most will work with FreeBSD if they have a FTDI or Silicon Labs USB chip. See the wiki page in the [references](#REFERENCES) section above for more. Sadly, they are all USB 2.0. A USB 3.0 chip could decrease the USB latency.

![NEO-6M-assembly](https://byo-ntp.github.io/recipes/img/NEO-6M/neo-6m-assembly.jpeg)

## PERFORMANCE

### Chrony

<img src="https://byo-ntp.github.io/recipes/img/NEO-6M/">

### NTPsec

### ntp