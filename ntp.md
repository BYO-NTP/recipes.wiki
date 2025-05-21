## INSTALL

### FreeBSD

FreeBSD has included the reference ntp daemon and PPS kernel support since the FreeBSD 3 release in 1998.

### Linux

On Debian, installing `ntp` from packages will get you ntpsec. To run the canonical ntpd, you have to build it. The install.sh script in the next step does it for you.

## INSTALL & CONFIGURE

- On Linux, installs ntp
- generates a customized ntp.conf
- system configuration as needed

```sh
curl -sS https://byo-ntp.github.io/tools/ntp/install.sh | sh
```

## START, TUNE & TEST

```sh
service ntpd start

ntpq -c peers
```

## VERIFY

- Use [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq) commands
- [telegraf](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-telegraf)

After an hour or six, measure your [offset](https://github.com/BYO-NTP/recipes/wiki/offset) and update your config.


## References

- [ntp](https://www.ntp.org/documentation/)
  - [gpsd-ng driver](https://www.ntp.org/documentation/drivers/driver46/)
  - [nmea driver](https://www.ntp.org/documentation/drivers/driver20/)
  - [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
  - [Debugging Reference Clock Drivers](https://www.ntp.org/documentation/4.2.8-series/rdebug/)
  - [Clock Discipline Operations](https://www.ntp.org/documentation/4.2.8-series/discipline/)
  - [PPS Clock Discipline](https://www.ntp.org/documentation/drivers/driver22/)
  - [Pulse-Per-Second (PPS) Signal Interfacing](https://www.ntp.org/documentation/4.2.8-series/pps/)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)

## UPGRADE

### FreeBSD ports uprade

A newer version of ntp may be available as a package. To check:

```sh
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

