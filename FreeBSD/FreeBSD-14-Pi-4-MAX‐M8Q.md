| date | server | os | gnss | daemon | 🎯 | 🗣️ |
| ---- | ------ | --- | --- | ----- | --------- | --- |
| 2025-05 | Pi 4 | FreeBSD 14.2 | Waveshare MAX-M8Q | chrony<br>NTPsec<br>ntp | 2 µs | [discuss](https://github.com/orgs/BYO-NTP/discussions/1) |

<a href="https://byo-ntp.github.io/img/MAX-M8Q/waveshare-max-m8q-land.jpeg"><img src="https://byo-ntp.github.io/img/MAX-M8Q/waveshare-max-m8q-land.jpeg" width="500" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

## 2. [Install a silent u-boot](https://github.com/msimerson/BYO-NTP/wiki/FreeBSD-u-boot-silent)

## 3. Reserve the UART for GNSS

Tell the boot loader to ignore console input. If this isn't done before attaching the hat, the SD will not be bootable. When doing build testing, I perform this step by attaching the SD card to a VM running FreeBSD.

```sh
sysrc -f /boot/loader.conf autoboot_delay=-1
sysrc -f /boot/loader.conf boot_multicons=NO
sysrc -f /boot/loader.conf boot_serial=NO
sysrc -f /boot/loader.conf console=vidconsole
```

ttyu0 (aka cuau0) is our GPS hat, tell getty to ignore it:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

Alias the serial port to /dev/gps0:

```sh
grep gps0 /etc/devfs.conf || echo 'link    cuau0 gps0' >> /etc/devfs.conf
service devfs restart
```

Add the `ntpd` user to the `dialer` group, so it has permission to access the serial device:

```sh
pw groupmod dialer -m ntpd
```

## 4. Enable PPS

The distributed FreeBSD image doesn't include the overlay we need. Install the package and copy the overlays to the SD card.

```sh
pkg install -y rpi-firmware
cp -p /usr/local/share/rpi-firmware/overlays/* /boot/efi/overlays/
```

Load the [gpsiopps](https://man.freebsd.org/cgi/man.cgi?query=gpiopps&apropos=0&sektion=0&manpath=NetBSD+10.1&arch=default&format=html) kernel module.

```sh
kldload gpiopps
echo 'gpiopps_load="YES"' >> /boot/loader.conf
```

Allow the `ntpd` user read access:

```sh
cat >> /etc/devfs.rules <<EONTP
[devfsrules_ntp=10]
add path 'gpiopps0' mode 0660 group ntpd
EONTP
sysrc devfs_system_ruleset+="devfsrules_ntp"
service devfs restart
```

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but the gpiopps module mounts it at `/dev/giopps0`. Alias it to `/dev/pps0`.

```sh
grep pps0 /etc/devfs.conf || echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
service devfs restart
```

## 5. Pi support for NMEA & PPS

Add to /boot/efi/config.txt in the `[all]` section:

```
dtparam=audio=off
dtoverlay=disable-bt
dtoverlay=disable-wifi

# Waveshare MAX-M8Q GNSS hat
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1
```

## 6. Reboot and verify

Power off your Pi (`poweroff`) and install the GPS hat. Power it on and verify that it's working:

```sh
dmesg | egrep '(uart|pps)'
```

```
gpiopps0: <GPIO PPS> on ofwbus0
gpiopps0: PPS input on gpio0 pin 18
uart0: <PrimeCell UART (PL011)> mem 0x7e201000-0x7e2011ff irq 16 on simplebus0
```

## 7. save a refclock config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0         refid NMEA precision 0.02 offset 0.052 noselect
refclock PPS /dev/pps0 refid PPS  precision 4e-6 lock NMEA poll 2 trust
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea refid NMEA minpoll 3 maxpoll 4 time2 0.048 baud 115200 mode 8 prefer
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.0
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 3 maxpoll 4 mode 88 prefer
fudge  127.127.20.0 refid NMEA time2 0.047 minjitter 0.3

server 127.127.22.0 minpoll 1 maxpoll 2
fudge 127.127.22.0 refid PPS time1 0.0
EO_NTP
)
```

## 8. Install a NTP daemon

[chrony](https://github.com/BYO-NTP/recipes/wiki/chrony), [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec), or [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp).

## REFERENCES

- [Discussion about this build](https://github.com/orgs/BYO-NTP/discussions/1)

## PERFORMANCE

### Chrony

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-chrony.png"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-chrony.png" width="700px"></a>

### NTPsec

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntpsec.png"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntpsec.png" width="700px"></a>

### ntp

<a href="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntp.png"><img src="https://byo-ntp.github.io/img/MAX-M8Q/pi4-pios-m8q-ntp.png" width="700px"></a>
