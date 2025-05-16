## 1. [Install gpsd](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-gpsd)

chrony depends on gpsd to get time data from the GNSS receiver.

## 2. INSTALL chrony

```sh
pkg install -y chrony
pw groupmod dialer -m chronyd

sysrc chronyd_flags="-m -P 50"
sysrc chronyd_enable=YES

cat > /usr/local/etc/chrony.conf <<EOCR
server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst
server 3.pool.ntp.org

# REFCLOCK(s) here

driftfile /var/db/chrony/drift
ntsdumpdir /var/db/chrony
dumpdir /var/db/chrony

logdir /var/log/chrony
log measurements statistics tracking

allow all
EOCR

service chronyd start
```

## 3. Verify

```sh
chronyc tracking
chronyc sources
chronyc sourcestats
```

# after an while

```sh
fetch https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/ntp-offset.sh
chmod 755 ntp-offset.sh
./ntp-offset.sh NMEA
```


Tip: add `-v` to show a legend

## References

- [chrony](https://chrony-project.org)
- [chrony.conf](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [Chronos Redux: On FreeBSD](https://srfilipek.medium.com/chronos-redux-on-freebsd-df79bc109c3f)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)