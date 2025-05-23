| date | server | os | gnss | daemon | accuracy | 🗣️ |
| ---- | ------ | --- | --- | ----- | -------- | --- |
| 2025-05 | Raspberry Pi 4 | FreeBSD 14.2 | Stratux VK-162<br>u-blox 7 | chrony, NTPsec, ntp | 1 ms | [discuss](https://github.com/orgs/BYO-NTP/discussions/9)  |

## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4)

## 2. Plug the VK-162 into a available USB port

When you plug in a USB device, FreeBSD emits a couple lines of text to the console and dmesg:

```sh
😈 ~ ❯ dmesg | grep -i gps
ugen1.6: <u-blox AG - www.u-blox.com u-blox 7 - GPS/GNSS Receiver> at usbus1
umodem0: <u-blox AG - www.u-blox.com u-blox 7 - GPS/GNSS Receiver, class 2/0, rev 1.10/1.00, addr 5> on usbus1
```

The device was attached with the `umodem` driver so we can read the docs for [umodem](https://man.freebsd.org/cgi/man.cgi?query=umodem&apropos=0&sektion=4&manpath=FreeBSD+14.2-RELEASE&arch=default&format=html) and determine that the USB device was attached at `/dev/cuaU*`.

```sh
😈 ➜ ls /dev/cuaU* 
/dev/cuaU0      /dev/cuaU0.init /dev/cuaU0.lock
```

And there it is!

## 3. Set up /dev/gps0

Create devfs links so that our NTP daemons and maybe gpsd can find the GPS without any special configuration:

```sh
grep -q gps0 /etc/devfs.conf || echo 'link    cuaU0 gps0' >> /etc/devfs.conf
service devfs restart
```

## 4. save your refclock config

### chrony

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.054 precision 1e-1 poll 4 trust
EO_CHRONY
)
```

### NTPsec

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea mode 8 baud 115200 time2 0.054 prefer
EO_NTPSEC
)
```

### ntp

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88 prefer
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.1
EO_NTP
)
```

## 5. Install and Configure a ntp daemon

Install your preferred NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/chrony) | /usr/local/etc/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /usr/local/etc/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/ntp) | /etc/ntp.conf |


## REFERENCES

- FreeBSD [umodem](https://man.freebsd.org/cgi/man.cgi?query=umodem&apropos=0&sektion=4&manpath=FreeBSD+14.2-RELEASE)

These are typical results over a 12-hour period. 

<img src="https://byo-ntp.github.io/recipes/img/VK-162/chuwi-bsd-u7-sec.png">

