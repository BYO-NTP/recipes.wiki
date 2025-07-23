## Install chrony

Install, configure, and start chrony:

```sh
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

[source code](https://github.com/BYO-NTP/tools/blob/main/chrony/install.sh), [discussion](https://github.com/orgs/BYO-NTP/discussions/3)

The chrony install script does the following:

- verifies the OS is supported
- if NTPsec is running, stop it
- if NTPsec is installed, disable it
- if ntp is running, stop it
- if ntp is installed, disable it
- gpsd: install, configure, and start
- install chrony
- generate a localized chrony.conf file
- start chrony
- if telegraf is installed
  - enable chrony monitoring
  - restart telegraf

## Restart

For reference, use when needed.

```sh
service chronyd start  # FreeBSD

service chrony restart # Linux
```

## Observe

```sh
chronyc tracking
chronyc sources
chronyc sourcestats
```

Tip: add `-v` to show a legend

After adding the REFCLOCK line(s) and restarting chrony, see what chrony thinks of the new refclock:

```sh
chronyc sources
```

```console
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
#? NMEA                          0   4   377    10   +219us[ +219us] +/-  224us
#* PPS                           0   4   377     9    -23ns[  -32ns] +/-  166ns
^? -----------------             1   6   377   661  +3304us[+3276us] +/-   44ms
^? ----------------------        2   7   377     9  -1115us[-1115us] +/-   67ms
^? -------------------           3   6   377    20  -1820us[-1820us] +/-   18ms
```

PPS is locked on and NMEA offset is under a µs, this is quite good!

## Monitor

Let chrony run for a hour and see how close your build is to the reference:

1. Measure your [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
2. Use something like [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana for statistics.

## References

- [chrony](https://chrony-project.org)
  - [chrony.conf](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
  - [GNSS drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
- build recipes
  - 2025, Austin's Nerdy Things, [Revisiting Microsecond Accurate NTP](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
  - 2021, [Chronos Redux: On FreeBSD](https://srfilipek.medium.com/chronos-redux-on-freebsd-df79bc109c3f)
