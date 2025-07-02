| date |  server  |  os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :--: | :--: | :----: | -: | -- |
| 2025-05 | Chuwi Larkbox X<br>Raspberry Pi 5 | FreeBSD<br>14 | Huawei WD22UGRC<br>u-blox LEA-M8T | chrony<br>NTPsec<br>ntp | 13 µs<br>42 µs<br>23 µs | [link](https://github.com/orgs/BYO-NTP/discussions/8)

## 1. Install OS

Install [FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Configure the GNSS

There are [assembly instructions](https://github.com/BYO-NTP/recipes/wiki/USB-TTL#M8T) including a Bill of Materials.

Once assembled, plug the USB adapter into a Windows computer with u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure USB

Plug the USB adapter into the FreeBSD server and a few lines of text should be emitted to the console, dmesg, and /var/log/messages:

```sh
usbconfig | egrep -i 'uart|serial|blox'
```

```console
ugen1.2: <FT232 Serial (UART) IC Future Technology Devices International, Ltd> at usbus1, cfg=0 md=HOST spd=FULL (12Mbps) pwr=ON (90mA)
```

This tells us that FreeBSD recognized the USB adapter, the [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) driver has configured it, and [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) will have presented it as a tty. We can find the TTY with:

```sh
ls /dev/cuaU?
```

```console
/dev/cuaU0
```

There it is at `cuaU0`. Export it so all the subsequent commands can find it:

```sh
export GPS_TTY_DEVICE=cuaU0
```

Get some data from it (Control-C to disconnect):

```sh
stty -f /dev/$GPS_TTY_DEVICE.init raw 115200 cs8 clocal -cstopb -parenb
cat /dev/$GPS_TTY_DEVICE
```

```console
$GPRMC,195620.00,A,4746.15594,N,12219.56078,W,0.124,,010725,,,A*65
$GPZDA,195620.00,01,07,2025,00,00*6C
$GPRMC,195621.00,A,4746.15601,N,12219.56099,W,0.125,,010725,,,A*65
$GPZDA,195621.00,01,07,2025,00,00*6D
^C
```

It works!

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e 's/^link.*gps0$//g' /etc/devfs.conf
echo "link	$GPS_TTY_DEVICE	gps0" >> /etc/devfs.conf
service devfs restart
```

## 4. Configure PPS

Enable PPS on the UART CTS pin (to match the wiring, see [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) for details):

```sh
sysctl hw.usb.ucom.pps_mode=1
grep -q pps_mode /boot/loader.conf || echo 'hw.usb.ucom.pps_mode=1' >> /boot/loader.conf
```

Create PPS devfs links for the NTP daemons:

```sh
test -L /dev/pps0 && rm /dev/pps0
grep -q pps0 /etc/devfs.conf && sed -i '' -e 's/^link.*pps0$//g' /etc/devfs.conf
cat >> /etc/devfs.conf <<EOL
link	$GPS_TTY_DEVICE	pps0
link	$GPS_TTY_DEVICE	gpspps0
EOL

service devfs restart
```

## 5. Install a NTP daemon

Each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA poll 2 offset 0.14 precision 4e-2 prefer
refclock PPS /dev/pps0 refid PPS  poll 1 offset 0.1  precision 5e-6 minsamples 32 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.135 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.12
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

Alternatively, using the [GPSD JSON driver](https://docs.ntpsec.org/latest/driver_gpsd.html):

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC_GPSD
refclock gpsd unit 0   refid NMEA minpoll 3 maxpoll 4 time2 0.1 prefer
refclock gpsd unit 128 refid PPS  minpoll 1 maxpoll 2 time1 0.0 flag1 1
EO_NTPSEC_GPSD
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.134 minjitter 0.3 mindist 0.1

server 127.127.22.0 minpoll 3 maxpoll 4
fudge  127.127.22.0 refid PPS time1 0.1 minjitter 0.02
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

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- [usb](https://github.com/BYO-NTP/recipes/wiki/usb)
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

Since the Larkbox X has no serial ports, add one with a USB to TTL serial adapter. See the [USB](https://github.com/BYO-NTP/recipes/wiki/usb) page for tips and more info.

The Huawei GPS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

![Huawei-WD22UGRC-LEA-M8T](https://github.com/user-attachments/assets/9cae797f-eacc-4fa6-b9fd-3f85cd46dc16)

And this photo shows it all wired up:

![Huawei-WD22UGRC-assembled](https://github.com/user-attachments/assets/4434044c-01d6-4b52-a73e-2990b4b1fba1)

## Performance

chrony

<a href="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-chrony.png"></a>

NTPsec

<a href="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-sec.png"></a>

ntp

<a href="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/larkbox-bsd-m8t-ntp.png"></a>
