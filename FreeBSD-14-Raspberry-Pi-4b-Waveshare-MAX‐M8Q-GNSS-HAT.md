WARN: The FreeBSD PI image reasonably defaults to booting on the console, which is useful without a KVM. If the shiny new MAX-M8Q GNSS hat is installed before preparing FreeBSD to ignore console input, then the hat will be spewing data on the console. That will first interrupt u-boot and prevent booting. Once u-boot is patched, the hat will interrupt the [FreeBSD boot loader](https://man.freebsd.org/cgi/man.cgi?query=loader.conf).

## 1. [Install a silent u-boot](https://github.com/msimerson/BYO-NTP/wiki/u-boot-silent)

## 2. Reserve the UART for GNSS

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

## 3. Enable GNSS hat and PPS

The distributed FreeBSD image doesn't include all the Pi overlays. Install them and copy to the SD card.

```sh
pkg install -y rpi-firmware
cp -p /usr/local/share/rpi-firmware/overlays/* /boot/efi/overlays/
```

Load the [gpsiopps](https://man.freebsd.org/cgi/man.cgi?query=gpiopps&apropos=0&sektion=0&manpath=NetBSD+10.1&arch=default&format=html) kernel module:

```sh
kldload gpiopps
echo 'gpiopps_load="YES"' >> /boot/loader.conf
```

NTP daemons (and gpsd) expect to find PPS output at `/dev/pps0` but the gpiopps module mounts it at `/dev/giopps0`. A devfs entry aliases it to `/dev/pps0`.

```sh
echo 'link    gpiopps0 pps0' >> /etc/devfs.conf
service devfs restart
```

## 4. PI support for NMEA & PPS

Add to /boot/efi/config.txt

```
[all]
dtparam=audio=off
dtoverlay=disable-bt
dtoverlay=disable-wifi

dtoverlay=pps-gpio,gpiopin=18,capture_clear
init_uart_baud=115200
```

## 5. Reboot and verify

Power off your Pi (`poweroff`) and install the GPS hat. Power it on and verify that it's working:

```sh
😈 root@pi4:~ ➜ dmesg | egrep '(uart|pps)'
gpiopps0: <GPIO PPS> on ofwbus0
gpiopps0: PPS input on gpio0 pin 18
uart0: <PrimeCell UART (PL011)> mem 0x7e201000-0x7e2011ff irq 16 on simplebus0
uart0: console (115200,n,8,1)
```

## 6. Configure an ntp daemon

This section lists the refclock declarations to be added to the NTP daemons config file.

### Chrony

`/usr/local/etc/chrony.conf`

```
# gpsd listening only to the serial NMEA
# refclock SHM         0 refid NMEA offset 0.00 noselect
# refclock PPS /dev/pps0 refid PPS  lock SHM

# gpsd listening to serial NMEA & PPS
refclock SHM         0 refid NMEA offset 0.00 noselect
refclock SHM         1 refid PPS  lock NMEA
```

### NTPsec

`/usr/local/etc/ntp.conf`

```
refclock nmea prefer mode 8 flag1 1 time2 0.108 baud 115200 path /dev/cuau0 ppspath /dev/pps0
```

### ntp

`/etc/ntp.conf`

```
server 127.127.20.0 mode 88 prefer
fudge 127.127.20.0 refid NMEA stratum 8 flag1 1 flag2 0 flag3 1 time1 0.0 time2 0.0
```

### OpenNTPD

```
# TODO
```

## References

- [Discussion about this build](https://github.com/BYO-NTP/recipes/discussions/1)