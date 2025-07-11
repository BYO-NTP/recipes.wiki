This page is a build recipe for a Stratum 1 NTP server on a server with serial (UART) ports, with FreeBSD 14, one of the 4 GNSS listed in the table, and any of the NTP daemons listed. For the best precision, this recipe connects the GNSS to the server via a RS232 Serial to TTL adapter. This build is comparable to the Pi-only [GPIO build](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4-GPIO) and superior to the [USB build](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-USB) for servers without either.

| date  |  server  |  os  | gnss | daemon | 🗣️ |
| ----- | :------: | :--: | :--: | :----: | -- |
| 2025-07 | Generic | FreeBSD<br>14 | LEA-M8T<br>MAX-M8Q<br>7M<br>6M | chrony<br>NTPsec<br>ntp | [discuss](https://github.com/orgs/BYO-NTP/discussions/10) |

## 1. Install OS

Install FreeBSD per the [FreeBSD handbook](https://docs.freebsd.org/en/books/handbook/bsdinstall/).

Note: a visit to the computers BIOS may be required to enable the UART / serial port.

## 2. Configure GNSS

Follow the assembly instructions for your GNSS on the [Assemble UART TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-UART-TTL) page.

Connect the RS-232 adapter to the computer and plug in the USB to TTL adapter to power it.

## 3. Configure UART

Tell getty to ignore `ttyu0` (aka cuau0), the GNSS serial port:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

Verify the serial port is found by the OS:

```sh
dmesg | grep uart
```

```console
uart0: <16550 or compatible> port 0x3f8-0x3ff irq 4 flags 0x10 on acpi0
uart0: console (115200,n,8,1)
```

Configure the TTY and read some data from it (Control-C to disconnect):

```sh
stty -f /dev/cuau0.init cs8 clocal -cstopb -parenb -echo raw 115200
cat /dev/cuau0
```

```console
$GPRMC,145934.00,A,4746.15234,N,12219.54351,W,0.056,,050625,,*09
$GPZDA,145934.00,05,06,2025,00,00*6E
$GPRMC,145935.00,A,4746.15237,N,12219.54346,W,0.056,,050625,,*0D
$GPZDA,145935.00,05,06,2025,00,00*6F
$GPRMC,145936.00,A,4746.15241,N,12219.54341,W,0.058,,050625,,*06
$GPZDA,145936.00,05,06,2025,00,00*6C
^C
```

It works! Configure the serial port settings to persist across reboots:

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

Details for these steps is documented in the [uart man page](https://man.freebsd.org/cgi/man.cgi?query=uart).

```sh
sysctl dev.uart.0.pps_mode=17
grep -q pps_mode /boot/loader.conf || echo 'hw.uart.pps_mode=17' >> /boot/loader.conf
grep -q pps_mode /etc/sysctl.conf || echo 'dev.uart.0.pps_mode=17' >> /etc/sysctl.conf
```

Grant `ntpd` read access to `/dev/cuau0`:

```sh
grep -q cuau0 /etc/devfs.rules || cat >> /etc/devfs.rules <<EONTP
[devfsrules_ntp=10]
add path 'cuau0' mode 0660 group ntpd
EONTP
sysrc devfs_system_ruleset+="devfsrules_ntp"
```

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but it is coming off a pin on /dev/cuau0. Alias `/dev/cuau0` to `/dev/pps0`:

```sh
grep -q pps0 /etc/devfs.conf && sed -i '' -e '/^link.*pps0$/d' /etc/devfs.conf
echo 'link    cuau0 pps0' >> /etc/devfs.conf
service devfs restart
```

## 5. Install a NTP daemon

| gnss| NMEA offset |
| ---:| :----- |
| M8T |     |
| M8Q |  0.1 |
|  7M |     |
|  6M |     |

The latency of each GNSS requires a custom offset (in milliseconds), so export the GNSS specific value from the table above:

```sh
export GNSS_OFFSET_NMEA="0.1"
```

If needed, each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon. Otherwise, choose the commands for the NTP daemon you want and the installer will do the rest.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.02 poll 4 offset $GNSS_OFFSET_NMEA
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

## Observe

- watch the status in near real time (requires installing gnu-watch):
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 chronyc sources
  - printf '\e[8;9;80t'; ssh -t pi5 gnu-watch -n2 ntpq -c peer
- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
- Gather statistics with [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana or similar.

## References

- BYO-NTP: [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss), [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd), [usb](https://github.com/BYO-NTP/recipes/wiki/usb)
- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)

## Performance

| gnss | chrony | NTPsec |  ntp  |
| :---:| :----: | :----: | :----: |
| M8T  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-bsd-m8t-ntp.png" width="250px"></a> |
| M8Q  | 0.426 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-chrony.png" width="250px"></a> | 2 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-sec.png" width="250px"></a> | 5 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-bsd-m8q-ntp.png" width="250px"></a> |
| 7M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-bsd-7m-ntp.png" width="250px"></a> |
| 6M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-bsd-6m-ntp.png" width="250px"></a> |
