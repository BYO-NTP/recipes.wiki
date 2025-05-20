## 1. [Install Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Raspberry-Pi-4)

## 2. Plug the VK-162 into a USB port

## 3. save your refclock config

### chrony, [drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_CHRONY
refclock SHM 0 refid NMEA offset 0.051
EO_CHRONY
)
```

### NTPsec, driver [NMEA](https://docs.ntpsec.org/latest/driver_nmea.html)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTPSEC
refclock nmea mode 8 time1 0.051 baud 115200
EO_NTPSEC
)
```

### ntp, driver [NMEA](https://www.ntp.org/documentation/drivers/driver20/), [PPS](https://www.ntp.org/documentation/drivers/driver22/)

```sh
export NTP_REFCLOCKS=$(cat <<EO_NTP
server 127.127.20.0 mode 88
fudge 127.127.20.0 refid NMEA time2 0.048 minjitter 0.1
EO_NTP
)
```

## 4. Install and Configure a NTP daemon

Install a NTP daemon. Then add the refclock line(s) below to the corresponding config file.

| Daemon | install | config file |
| ------ | ------- | ----------- |
| chrony | [chrony](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-chrony) | /etc/chrony/chrony.conf |
| NTPsec | [NTPsec](https://github.com/BYO-NTP/recipes/wiki/NTPsec) | /etc/ntpsec/ntp.conf |
| ntp    | [ntp](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-ntp)       | /etc/ntp.conf |
