## INSTALL

### 1. Install gpsd

```sh
curl -sS https://byo-ntp.github.io/tools/gpsd/install.sh | sh
```

[manual instructions](https://github.com/BYO-NTP/recipes/wiki/gpsd), [source code](https://github.com/BYO-NTP/tools/blob/main/gpsd/install.sh), and [discussion](https://github.com/orgs/BYO-NTP/discussions/2).

### 2. Install chrony

```sh
curl -sS https://byo-ntp.github.io/tools/chrony/install.sh | sh
```

[source code](https://github.com/BYO-NTP/tools/blob/main/chrony/install.sh), [discussion](https://github.com/orgs/BYO-NTP/discussions/3)

## RESTART

For reference, use when needed.

```sh
service chronyd start  # FreeBSD

service chrony restart # Linux
```

## VERIFY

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

```
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
#- NMEA                          0   4   377    10   +219us[ +219us] +/-  224us
#* PPS                           0   4   377     9    -23ns[  -32ns] +/-  166ns
^- -----------------             1   6   377   661  +3304us[+3276us] +/-   44ms
^- ----------------------        2   7   377     9  -1115us[-1115us] +/-   67ms
^- -------------------           3   6   377    20  -1820us[-1820us] +/-   18ms
```

PPS is locked on and NMEA offset is under a µs, this is quite good!

## MONITOR

Let chrony run for a hour and see how close your build is to the reference:

1. Measure your [offset](https://github.com/BYO-NTP/recipes/wiki/offset)
2. Use something like [telegraf](https://github.com/BYO-NTP/recipes/wiki/telegraf) + influxdb + grafana for statistics.

## References

- [chrony](https://chrony-project.org)
- [chrony.conf](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [GNSS drivers](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
- Austin's Nerdy Things, [Revisiting Microsecond Accurate NTP in 2025](https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/)
- [Chronos Redux: On FreeBSD](https://srfilipek.medium.com/chronos-redux-on-freebsd-df79bc109c3f)
