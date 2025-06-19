| date |  server  |  os  | gnss | daemon |  🎯 | 🗣️ |
| ---- | :------: | :--: | :--: | :----: | --- | -- |
| 2025-05 | Chuwi Larkbox X | FreeBSD<br>14 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 12µs | [link](https://github.com/orgs/BYO-NTP/discussions/8)
| 2025-06 | Raspberry Pi 5 | FreeBSD<br>14 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 12µs | [link](https://github.com/orgs/BYO-NTP/discussions/8)

## 1. Install OS

Install [FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Configure the GNSS

There's a [Bill of Materials](#Bill-of-Materials) and [assembly](#assembly) instructions below.

Once assembled, plug the USB adapter into a Windows computer with u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure USB

Plug the USB adapter into the FreeBSD server and a few lines of text should be emitted to the console, dmesg, and /var/log/messages:

```sh
dmesg | grep -i ftdi
```

```console
ugen1.7: <FTDI FT232R USB UART> at usbus1
uftdi0 on uhub2
uftdi0: <FTDI FT232R USB UART, class 0/0, rev 2.00/6.00, addr 6> on usbus1
```

This tells us that FreeBSD recognized the USB adapter and [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) has connected the serial port to the system.

Get some data from it (Control-C to disconnect):

```sh
stty -f /dev/cuaU0 raw 115200 cs8 clocal -cstopb
cat /dev/cuaU0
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

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo 'link	cuaU0	gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Configure PPS

Enable PPS on the UART CTS pin (to match the wiring, see [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) for details):

```sh
sysctl hw.usb.ucom.pps_mode=1
grep -q pps_mode /boot/loader.conf || echo 'hw.usb.ucom.pps_mode="1"' >> /boot/loader.conf
```

Create PPS devfs links for the NTP daemons:

```sh
grep -q pps0 /etc/devfs.conf && rm /dev/pps0 && \
    sed -i '' -e 's/^link.*pps0$//g' /etc/devfs.conf
cat >> /etc/devfs.conf <<EOL
link	cuaU0	pps0
link	cuaU0	gpspps0
EOL

service devfs restart
```

## 5. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.140 precision 0.02
refclock PPS /dev/pps0 refid PPS lock NMEA trust poll 2
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.135 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.101 prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.134 minjitter 0.3

server 127.127.22.0 minpoll 3 maxpoll 4
fudge  127.127.22.0 refid PPS time1 0.1 minjitter 0.005
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

Alternatively, using ntp's [GPSD-NG driver](https://www.ntp.org/documentation/drivers/driver46/) with gpsd:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_NG
server 127.127.46.0 minpoll 3 maxpoll 4 mode 0 prefer
fudge 127.127.46.0 refid NMEA time2 0.15 

server 127.127.46.128 minpoll 3 maxpoll 4 prefer
fudge 127.127.46.128 refid PPS flag1 1 time1 0.0
EO_NTP_NG
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

If you get errors in /var/log/messages like this:

```console
 gpsd[88151]: gpsd:ERROR: response: {"class":"ERROR","message":"No such device as /dev/cuaU0"}
 ```

Then the solution is to change the device name that gpsd is configured to listen on:

 ```diff
 - gpsd_devices="/dev/gps0 /dev/pps0"
 + gpsd_devices="/dev/cuaU0 /dev/pps0"
```

That can be done with these commands:

```sh
sysrc gpsd_devices="/dev/cuaU0 /dev/pps0"
service gpsd restart
service ntpd restart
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
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)

### Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$61** |


### Assembly

Since the Larkbox X has no serial ports, add one with a USB to TTL serial adapter.

The Huawei GPS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

There's a flood of the USB to TTL serial adapters available for ~ $15. Most will work with FreeBSD if they have a FTDI or Silicon Labs USB chip. Sadly, they are all USB 2.0. I've been unable to locate one with a USB 3.0 chip, which would decrease the USB latency.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

![Huawei-WD22UGRC-LEA-M8T](https://github.com/user-attachments/assets/9cae797f-eacc-4fa6-b9fd-3f85cd46dc16)

And this photo shows it all wired up:

![Huawei-WD22UGRC-assembled](https://github.com/user-attachments/assets/4434044c-01d6-4b52-a73e-2990b4b1fba1)

## Performance

chrony

<a href="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-chrony.png"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-sec.png"></a>

ntp

<a href="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-ntp.png"></a>
