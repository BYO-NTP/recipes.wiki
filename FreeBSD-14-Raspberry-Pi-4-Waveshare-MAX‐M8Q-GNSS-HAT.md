## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Raspberry-Pi-4)

WARN: The FreeBSD PI image reasonably defaults to booting on the console, which is useful without a KVM. If the shiny new MAX-M8Q GNSS hat is installed before preparing FreeBSD to ignore console input, then the hat will be spewing data on the console. That will first interrupt u-boot and prevent booting. Once u-boot is patched, the hat will interrupt the [FreeBSD boot loader](https://man.freebsd.org/cgi/man.cgi?query=loader.conf).

## 2. [Install a silent u-boot](https://github.com/msimerson/BYO-NTP/wiki/FreeBSD-u-boot-silent)

## 3. Reserve the UART for GNSS

Tell the boot loader to ignore console input:

```sh
echo 'autoboot_delay=-1' >> /boot/loader.conf

sed -i '' \
	-e '/^boot_multicons/ s/YES/NO/' \
	-e '/^boot_serial/ s/YES/NO/' \
	/boot/loader.conf

grep -q ^console /boot/loader.conf || echo 'console="vidconsole"' >> /boot/loader.conf
```

ttyu0 is our GPS hat, tell getty to ignore it:

```sh
sed -i '' -e '/^ttyu0/ s/onifconsole/off/' /etc/ttys
kill -HUP 1
```

Add the `ntpd` user to the `dialer` group, so it has permission to access the serial device:

```sh
pw groupmod dialer -m ntpd
```

## 4. Enable GNSS hat and PPS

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

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but the gpiopps module mounts it at `/dev/giopps0`. Add a devfs entry to alias it to `/dev/pps0`, and also for `/dev/gps0`.

```sh
grep pps0 /etc/devfs.conf || echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
grep gps0 /etc/devfs.conf || echo 'link    cuau0 gps0' >> /dev/devfs.conf
service devfs restart
```

## 5. Pi support for NMEA & PPS

Add to /boot/efi/config.txt

```
[all]
dtparam=audio=off
dtoverlay=disable-bt
dtoverlay=disable-wifi

dtoverlay=pps-gpio,gpiopin=18,capture_clear
init_uart_baud=115200
```

## 6. Reboot and verify

Power off your Pi (`poweroff`) and install the GPS hat. Power it on and verify that it's working:

```sh
➜ dmesg | egrep '(uart|pps)'
gpiopps0: <GPIO PPS> on ofwbus0
gpiopps0: PPS input on gpio0 pin 18
uart0: <PrimeCell UART (PL011)> mem 0x7e201000-0x7e2011ff irq 16 on simplebus0
```

## 7. Install and Configure a ntp daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| Chrony | [Chrony](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-ntpsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-ntp) | /etc/ntp.conf |
| OpenNTPD | [OpenNTPD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-openntpd) | /usr/local/etc/ntp.conf |

### Chrony, [SHM](https://chrony-project.org/doc/4.6.1/chrony.conf.html) (gpsd) driver

```
refclock SHM 0 refid NMEA offset 0.0
refclock SHM 1 refid PPS  lock NMEA
```

### NTPsec, [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html) driver

```
refclock nmea prefer mode 8 flag1 1 time2 0.108 baud 115200 path /dev/cuau0 ppspath /dev/pps0
```

### ntp, [NMEA](https://www.ntp.org/documentation/drivers/driver20/) & [PPS](https://www.ntp.org/documentation/drivers/driver22/) drivers

```
server 127.127.20.0 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.115

server 127.127.22.0
fudge 127.127.22.0 refid PPS time1 0.0
```

### ~~OpenNTPD~~

```
OpenNTPD only supports sensors, which seem to only work on OpenBSD.
```

## References

- [Discussion about this build](https://github.com/BYO-NTP/recipes/discussions/1)
