This page is a build recipe for a Stratum 1 NTP server on a Raspberry Pi 4 with FreeBSD 14, using one of the 4 GNSS listed in the table and any of the NTP daemons listed. For the best precision, this recipe connects the GNSS to the Pi via jumpers to the Pi GPIO header. This build is comparable to the [UART](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-UART) build (for PCs with serial ports) and superior to the [USB build](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-USB) for servers with neither.

Pi 5 Note: FreeBSD doesn't support the Pi 5 yet. A workaround uses the [FreeBSD 14 USB](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-USB) recipe.

| date  |  server  |  os  | gnss | daemon | 🗣️ |
| ----- | :------: | :--: | :--: | :----: | -- |
| 2025-07 |  Pi 4  | FreeBSD<br>14 | M8T<br>M8Q<br>7M<br>6M | chrony<br>NTPsec<br>ntp | [discuss](https://github.com/orgs/BYO-NTP/discussions/?) |

## 1. Install OS

**1.1** Install [FreeBSD on Pi 4](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

**1.2** Install [a silent u-boot](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-u-boot-silent)

## 2. Configure GNSS

Follow the instructions for your GNSS on the [Assemble Pi GPIO](https://github.com/BYO-NTP/recipes/wiki/Assemble-Pi-GPIO) page.

## 3. Configure UART

Tell getty to ignore `ttyu0` (aka cuau0), the GPS serial port:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

Configure the serial port permanently:

<small>NTP will configure the serial interface when it opens it. This is so that `cat /dev/gps0` works from the command line.</small>

```sh
test -d /usr/local/etc/devd || mkdir -p /usr/local/etc/devd
cat > /usr/local/etc/devd/gps_tty_init.conf <<EO_GPS_TTY
notify 0 {
  action "stty -f /dev/cuau0.init cs8 clocal -cstopb -parenb -echo raw 115200";
};
EO_GPS_TTY
service devd restart
```

The NTP daemons look to `/dev/gps0` by default, so link `gps0` to the serial port using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs):

```sh
test -L /dev/gps0 && rm /dev/gps0
grep -q gps0 /etc/devfs.conf && sed -i '' -e '/^link.*gps0$/d' /etc/devfs.conf
echo 'link	cuau0	gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. Configure PPS

Enable the `pps-gpio` overlay by adding this block to the `[all]` section of /boot/efi/config.txt:

```sh
grep -q pps-gpio /boot/efi/config.txt || cat >> /boot/efi/config.txt <<EOF

# PPS from GPIO connected GNSS
dtoverlay=pps-gpio,gpiopin=18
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
grep -q pps0 /etc/devfs.conf && sed -i '' -e '/^link.*pps0$/d' /etc/devfs.conf
echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
service devfs restart
```

Power off your Pi:

```sh
poweroff
```

Disconnect the power, connect the jumper wires or install the hat, and plug the Pi power back in.

## 5. Verify

Verify that serial and PPS are found by the OS:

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

## 6. Install a NTP daemon

| gnss| NMEA offset |
| ---:| :----- |
| M8T | 0.135  |
| M8Q | 0.05   |
|  7M | 0.1    |
|  6M | 0.07   |

The latency of each GNSS requires a custom offset (in milliseconds). Export the GNSS specific offset from the table above that matches your GNSS:

```sh
export GNSS_OFFSET_NMEA="0.1"
```

Each following section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 3e-2 poll 4 offset $GNSS_OFFSET_NMEA
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 lock NMEA trust
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 $GNSS_OFFSET_NMEA mode 8 baud 115200 prefer
refclock pps  refid PPS  minpoll 1 maxpoll 2
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 $GNSS_OFFSET_NMEA minjitter 0.3

server 127.127.22.0 minpoll 3 maxpoll 4 prefer
fudge  127.127.22.0 refid PPS minjitter 0.01
EO_NTP
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

Alternatively, using [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) via the [SHM](https://www.ntp.org/documentation/drivers/driver28/) driver. Note that the SHM driver doesn't support PPS per-se, but configured this way, ntpd will lock onto the PPS refclock. The other way to get PPS is to use the PPS driver (# 22), but then what's the point of using `gpsd`?

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_SHM
server 127.127.28.0 minpoll 3 maxpoll 4
fudge  127.127.28.0 refid NMEA time1 0.067 minjitter 0.03

server 127.127.28.2 minpoll 3 maxpoll 4 prefer
fudge  127.127.28.2 refid PPS
EO_NTP_SHM
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

On FreeBSD, even after installing gpsd with PPS support, PPS doesn't work (it does on Linux) using ntp's [GPSD-NG driver](https://www.ntp.org/documentation/drivers/driver46/) with gpsd. Here's the config that should work:

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP_NG
server 127.127.46.0 minpoll 3 maxpoll 4 mode 0 prefer
fudge 127.127.46.0 refid NMEA time2 $GNSS_OFFSET_NMEA

server 127.127.46.128 minpoll 3 maxpoll 4 prefer
fudge 127.127.46.128 refid PPS flag1 1 time1 0.0
EO_NTP_NG
)
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

The FreeBSD port of `gpsd-nox11` has the PPS option disabled. Therefore, gpsd can't be used for PPS without a. compiling from ports, which I think is a poor requirement on a Pi, or b. installing gpsd with x11 support, which brings in 400MB of bloat. Ick. I've submitted a [patch](https://github.com/freebsd/freebsd-ports/pull/422).

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)
- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)
- [usb](https://github.com/BYO-NTP/recipes/wiki/usb)

## Performance

| gnss | chrony | NTPsec |  ntp  |
| :---:| :----: | :----: | :----: |
| M8T  | 1.4 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi4-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi4-bsd-m8t-chrony.png" width="250px"></a> | 7.0 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi4-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi4-bsd-m8t-sec.png" width="250px"></a> | 4.0 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/pi4-pios-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/pi4-pios-m8t-ntp.png" width="250px"></a> |
| M8Q  | 1.9 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-chrony.png" width="250px"></a> | 11 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-sec.png" width="250px"></a> | 11 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/pi4-pios-m8q-ntp.png" width="250px"></a> |
| 7M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/pi4-bsd-7m-ntp.png" width="250px"></a> |
| 6M  | 0.5 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-chrony.png" width="250px"></a> | 11 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-sec.png" width="250px"></a> | 12 µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/pi4-bsd-6m-ntp.png" width="250px"></a> |
