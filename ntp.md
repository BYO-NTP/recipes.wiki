## Install

FreeBSD has included the reference ntp daemon and PPS kernel support since the FreeBSD 3 release in 1998. The installer merely configures it for you.

On Pi OS / Debian, installing `ntp` from packages will get you ntpsec. To run the canonical ntpd, it must be built from source. The `install.sh` script does this for you.

```sh
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

[source code](https://github.com/BYO-NTP/tools/blob/main/ntp/install.sh), and [discussion](https://github.com/orgs/BYO-NTP/discussions/4).

## Verify

- Use [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq) commands
  - printf '\e[8;9;80t'; ssh -t $NTP_HOST gnu-watch -n2 ntpq -c peer
- After an hour or three, measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset). Update the time2 offset.
- Use something like [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana for statistics.

## Disable

Programatically:

```sh
curl -sS https://byo-ntp.github.io/tools/ntp/disable.sh | sh
```

Manually on FreeBSD:

```sh
service ntpd stop
sysrc ntpd_enable=NO
```

Manually on Linux:

```sh
systemctl stop ntpd
systemctl disable ntpd
```

## References

- [ntp](https://www.ntp.org/documentation/)
  - drivers
    - [nmea](https://www.ntp.org/documentation/drivers/driver20/)
    - [PPS](https://www.ntp.org/documentation/drivers/driver22/)
    - [gpsd-ng](https://www.ntp.org/documentation/drivers/driver46/)
    - [SHM](https://www.ntp.org/documentation/drivers/driver28/)
  - [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
  - [Debugging Reference Clock Drivers](https://www.ntp.org/documentation/4.2.8-series/rdebug/)
  - [Clock Discipline Operations](https://www.ntp.org/documentation/4.2.8-series/discipline/)
  - [PPS Clock Discipline](https://www.ntp.org/documentation/drivers/driver22/)
  - [Pulse-Per-Second (PPS) Signal Interfacing](https://www.ntp.org/documentation/4.2.8-series/pps/)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
- Meinberg [Windows port](https://www.meinbergglobal.com/english/sw/ntp.htm)

## Upgrade

### FreeBSD pkg upgrade

A newer version of ntp may be available as a package. To check:

```console
➜ ntpd --version
ntpd 4.2.8p18-a (1)
➜ pkg search ^ntp-
ntp-4.2.8p18_4                 The Network Time Protocol Distribution
```

To update/upgrade:

```sh
pkg install -y ntp
sysrc ntpd_program=/usr/local/sbin/ntpd
sysrc ntpdate_program=/usr/local/sbin/ntpdate
```

### FreeBSD Ports

Perhaps you need to compile ntpd for a special driver:

```sh
cd /usr/ports/net/ntp
make install clean
```

If the ports tree is empty, install instructions are [here](https://github.com/BYO-NTP/recipes/wiki/FreeBSD#ports)