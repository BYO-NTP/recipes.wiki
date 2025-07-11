This page is a build recipe for a Stratum 1 NTP server on a server with serial (UART) ports, Debian 12, one of the 4 GNSS listed in the table, and any of the NTP daemons listed. For the best precision, this recipe connects the GNSS to the server via a RS232 Serial to TTL adapter. This build is comparable to the Pi-only [GPIO build](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-GPIO) and superior to the [USB build](https://github.com/BYO-NTP/recipes/wiki/Debian-12-USB) for servers without either.

| date  |  server  |  os  | gnss | daemon | 🗣️ |
| ----- | :------: | :--: | :--: | :----: | -- |
| 2025-07 | Generic | Debian<br>12 | LEA-M8T<br>MAX-M8Q<br>7M<br>6M | chrony<br>NTPsec<br>ntp | [discuss](https://github.com/orgs/BYO-NTP/discussions/9) |

## 1. Install OS

Install Debian per the [Debian install guide](https://www.debian.org/releases/stable/installmanual).

Note: a visit to the computers BIOS may be required to enable the UART / serial port.

### remote login

```sh
ssh xeonE5
su -
cat $HOME/.ssh/authorized_keys > ~root/.ssh/authorized_keys
echo 'SSHD_OPTS=-o PermitRootLogin=without-password' > /etc/default/ssh
service sshd restart
exit; exit  # disconnect
ssh root@xeonE5
```

```sh
apt install -y sudo curl gpg
apt update && apt -y upgrade
apt autoremove -y

systemctl disable systemd-timesyncd.service
curl -sS https://byo-ntp.github.io/tools/zsh/install.sh | sh

systemctl stop brltty; systemctl disable brltty
```


## 2. Configure GNSS

Follow the assembly instructions for your GNSS on the [Assemble UART TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-UART-TTL) page.

Connect the RS-232 adapter to the computer and plug in the USB to TTL adapter to power it.

## 3. Configure UART

Create a symlink to `/dev/gps0`, and enable `low_latency` on the serial port:

```sh
systemctl disable --now serial-getty@ttyS0.service
systemctl mask serial-getty@ttyS0.service

/bin/stty -F /dev/ttyS0 cs8 clocal -cstopb -parenb -echo raw 115200
cat /dev/ttyS0


apt install -y setserial
cat > /etc/udev/rules.d/10-gps.rules <<EOL
# symlink /dev/ttyS0 to /dev/gps0
KERNEL=="ttyS0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"

# configure the serial port for low latency.
KERNEL=="ttyS0", RUN+="/bin/setserial /dev/ttyS0 low_latency"
EOL

udevadm control --reload-rules
udevadm trigger
```

## 4. Configure PPS

```sh
apt install -y pps-tools

modprobe pps_ldisc
ldattach PPS /dev/ttyS0
```

## 5. Install a NTP daemon

| gnss| NMEA offset |
| ---:| :----- |
| M8T |     |
| M8Q |  0.5 |
|  7M |     |
|  6M |     |

The latency of each GNSS requires a custom offset (in milliseconds), so export the GNSS specific value from the table above:

```sh
export GNSS_OFFSET_NMEA="0.5"
```

If needed, each section heading is a link with many more details about installing, configuring, and verifying that particular NTP daemon. Otherwise, choose the commands for the NTP daemon you want and the installer will do the rest.

### [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA poll 2 precision 2e-2 offset $GNSS_OFFSET_NMEA
refclock SHM 1 refid PPS  poll 2 precision 3e-6 lock NMEA trust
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
- ntpq, [ntp](https://www.ntp.org/documentation/4.2.8-series/ntpq/), [ntpsec](https://docs.ntpsec.org/latest/ntpq.html)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- Austins Nerdy Things - [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)

## Performance

| gnss | chrony | NTPsec |  ntp  |
| :---:| :----: | :----: | :----: |
| M8T  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/xeonE5-debian-m8t-ntp.png" width="250px"></a> |
| M8Q  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-chrony.png" width="250px"></a> | 2 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-sec.png" width="250px"></a> | 5 µs<br><a href="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/xeonE5-debian-m8q-ntp.png" width="250px"></a> |
| 7M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/xeonE5-debian-7m-ntp.png" width="250px"></a> |
| 6M  | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-chrony.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-chrony.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-sec.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-sec.png" width="250px"></a> | ? µs<br><a href="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-ntp.png" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/xeonE5-debian-6m-ntp.png" width="250px"></a> |
