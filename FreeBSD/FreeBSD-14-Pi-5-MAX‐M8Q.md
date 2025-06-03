| date | server | os | gnss | daemon | 🎯 | 🗣️ |
| ---- | ------ | --- | --- | ----- | --------- | --- |
| 2025-06 | Pi 5 | FreeBSD 14.2 | Waveshare MAX-M8Q | chrony<br>NTPsec<br>ntp | 0.01 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/1) | 

<a href="https://byo-ntp.github.io/recipes/img/MAX-M8Q/pi5-ws-m8q-assembly.jpeg"><img src="https://byo-ntp.github.io/recipes/img/MAX-M8Q/pi5-ws-m8q-assembly.jpeg" width="500" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-5)

## 2. Pi support for NMEA & PPS

Add to /boot/efi/config.txt in the `[all]` section:

```
dtparam=audio=off
dtoverlay=disable-bt
dtoverlay=disable-wifi

# Waveshare MAX-M8Q GNSS hat
dtoverlay=pps-gpio,gpiopin=18
enable_uart=1
```

## 3. Reboot and verify

Power off your Pi (`poweroff`) and wire up the GNSS. Power it on and verify that it's working:

#### USB serial adapter

Enable PPS on the UART CTS pin (to match our wiring):

```sh
sysctl hw.usb.ucom.pps_mode=1
grep -q pps_mode /boot/loader.conf || echo 'hw.usb.ucom.pps_mode="1"' >> /boot/loader.conf
```

```sh
dmesg | egrep '(uart|pps)'
```

```sh-session
uart0: <PrimeCell UART (PL011)> iomem 0x107d001000-0x107d0011ff irq 0 on acpi0
```

## 4. save a refclock config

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
refclock nmea refid NMEA minpoll 4 maxpoll 4 time2 0.108 baud 115200 mode 8 prefer
refclock pps  refid PPS  minpoll 1 maxpoll 2 time1 0.0
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 minpoll 4 maxpoll 4 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.115

server 127.127.22.0 minpoll 4 maxpoll 4
fudge 127.127.22.0 refid PPS time1 0.0
EO_NTP
)
```

## 8. Install a NTP daemon

[chrony](https://github.com/BYO-NTP/recipes/wiki/chrony), [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec), or [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp).

## REFERENCES

- [Discussion about this build](https://github.com/BYO-NTP/recipes/discussions/1)
