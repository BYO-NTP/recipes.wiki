## INSTALL

Liberate the serial port from the console

```sh
systemctl disable --now serial-getty@ttyAMA0.service
raspi-config
```

In the **Interfacing Options** menu, choose serial. Set the options: Login Shell (no) Hardware (yes)

```sh
apt install -y pps-tools setserial
reboot
```

Add to /boot/firmware/config.txt

```
# For Waveshare MAX-M8Q GNSS hat
dtoverlay=miniuart-bt
dtoverlay=pps-gpio,gpiopin=18,capture_clear
enable_uart=1
init_uart_baud=115200
```



## CONFIGURE

Decrease the serial latency:

```sh
cat >> /etc/udev/rules.d/gps.rules <<EOR
KERNEL=="ttyAMA0", RUN+="/bin/setserial /dev/ttyAMA0 low_latency"
EOR
```

### Chrony

```
refclock SHM         0 refid NMEA offset 0.057
refclock PPS /dev/pps0 refid PPS  lock SHM
```

### NTPsec

```
```

### ntp

```

```

### openntpd

```sh
sensor gps0 correction 1000 refid NMEA
```