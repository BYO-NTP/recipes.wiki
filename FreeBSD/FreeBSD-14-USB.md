| date |  server  |  os  | gnss | daemon | 🎯 | 🗣️ |
| ---- | :------: | :--: | ---- | :----: | -: | -- |
| 2025-06 | Chuwi Larkbox X<br>Raspberry Pi 4<br>Raspberry Pi 5 | FreeBSD<br>14 | u-blox NEO-6M | chrony<BR>NTPsec<BR>ntp | 4.5 µs<br>15 µs<br>25 µs | [link](https://github.com/orgs/BYO-NTP/discussions/14)

## 1. Install OS

FreeBSD install instructions for [Pi4](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4), [Pi 5](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-5), or [Larkbox](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Larkbox)

## 2. Configure the GNSS

If needed, there are [assembly instructions](https://github.com/BYO-NTP/recipes/wiki/USB-TTL) including Bills of Materials.

Connect the serial pins of the GNSS to a USB adapter (see assembly page) and connect to a Windows computer that has u-blox u-center installed. Configure your device per recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

## 3. Configure USB

Plug the USB adapter into the FreeBSD server and a few lines of text should emit to the console, dmesg, and /var/log/messages:

```sh
usbconfig | egrep -i 'uart|serial'
```

```sh-session
ugen1.2: <FT232 Serial (UART) IC Future Technology Devices International, Ltd> at usbus1, cfg=0 md=HOST spd=FULL (12Mbps) pwr=ON (90mA)
```

FreeBSD has recognized the USB device, the [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) driver has configured it, and [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) presents it as a tty.

We can find the TTY with:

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
stty -f /dev/$GPS_TTY_DEVICE.init raw cs8 clocal -cstopb -parenb 115200
cat /dev/$GPS_TTY_DEVICE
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

It works! Make the serial port change permanent:

```sh
test -d /usr/local/etc/devd || mkdir -p /usr/local/etc/devd
cat > /usr/local/etc/devd/gps_tty_init.conf <<EO_GPS_TTY
notify 0 {
        match "cdev" "cuaU[0-1]";
        action "stty -f /dev/$cdev.init raw cs8 clocal -cstopb -parenb 115200";
};
EO_GPS_TTY
service devd restart
```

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

Create `/dev/pps0` for the NTP daemons using [devfs](https://man.freebsd.org/cgi/man.cgi?devfs) links:

```sh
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
refclock SHM 0         refid NMEA precision 0.02 poll 4 offset 0.074 trust
refclock PPS /dev/pps0 refid PPS  precision 4e-7 poll 2 offset 0.1 lock NMEA
EO_CHRONY
)
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

### [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec)

NTPsec's NMEA+PPS has a pathological case when the GPS fix is lost and PPS drops. The accuracy then is worse than using only the NMEA source. Increasing the poll frequency as shown improves it but the [gpsd driver](https://docs.ntpsec.org/latest/driver_gpsd.html) handles that case much better.

NTPsec gpsd, pi5

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock gpsd unit 0   refid NMEA minpoll 3 maxpoll 4 time2 0.068
refclock gpsd unit 128 refid PPS  minpoll 1 maxpoll 2 time1 0.000004 flag1 1 prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

NTPsec gpsd, Larkbox

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock gpsd minpoll 1 maxpoll 3 time2 0.061 mode 1 prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

NTPsec nmea

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 4 maxpoll 5 time2 0.073 prefer mode 8 baud 115200
refclock pps  refid PPS  minpoll 3 maxpoll 5 time1 0.1   prefer
EO_NTPSEC
)
curl -sS https://byo-ntp.github.io/tools/ntpsec/install.sh | sh
```

### [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 4 maxpoll 5 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.073 minjitter 0.03

server 127.127.22.0 minpoll 3 maxpoll 5
fudge  127.127.22.0 refid PPS time1 0.1 minjitter 0.005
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

- [usb](https://github.com/BYO-NTP/recipes/wiki/usb)
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- Sven Reifschneider, [High Precision Time with GPS on Pi](https://reifschneider.digital/blog/high-precision-time-gps-raspberry-pi-ntp)
- [GNSS](https://github.com/BYO-NTP/recipes/wiki/gnss)
- [NTP daemons](https://github.com/BYO-NTP/recipes/wiki/ntpd)

## Performance

| gnss | chrony | NTPsec |  ntp  |
| :---:| :----: | :----: | :----: |
| M8T  | 3.3 µs<br><a href="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-chrony.png" width="250px"></a> | 88 µs<br><a href="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-sec.png" width="250px"></a> | 70 µs<br><a href="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/pi5-bsd-m8t-ntp.png" width="250px"></a> |
| M8Q  | 1.9 µs<br><a href="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-chrony.png" width="250px"></a> | 62 µs<br><a href="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-sec.png" width="250px"></a> | 61 µs<br><a href="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/larkbox-bsd-m8q-ntp.png" width="250px"></a> |
| 7M  | ? µs<br><a href="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-7M/larkbox-bsd-7m-ntp.png" width="250px"></a> |
| 6M  | 5 µs<br><a href="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-chrony.png" width="250px"></a> | 25 µs<br><a href="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-sec.png" width="250px"></a> | 22 µs<br><a href="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-ntp.png" width="250px"></a> |
