Chrony depends on gpsd to get time data from the GNSS receiver.

## 1. [Install gpsd](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-gpsd)

## 2. Install Chrony

```sh
pkg install -y chrony

sysrc chronyd_flags="-m -P 50"
sysrc chronyd_enable=YES
service chronyd start
```

## 3. Verify

```sh
chronyc tracking
chronyc sources
chronyc sourcestats
```

## References

- [Chronos Redux: On FreeBSD](https://srfilipek.medium.com/chronos-redux-on-freebsd-df79bc109c3f)
