## INSTALL

```sh
pkg install -y ntpsec

# for a systems (like Pis) that forget when it is
sysrc ntpdate_enable=YES
sysrc ntpdate_config="/usr/local/etc/ntp.conf"
service ntpdate start

mkdir /var/log/ntp && chown ntpd:ntpd /var/log/ntp

sysrc ntpd_enable=YES
sysrc ntpd_program="/usr/local/sbin/ntpd"
sysrc ntpd_config="/usr/local/etc/ntp.conf"
sysrc ntpd_flags="-g -N"
sysrc ntpd_user="root"
sysrc ntpd_sync_on_start="YES"
```

### install from ports, if necessary

```sh
pkg install -y git-lite portconfig bison pkgconf
test -f /usr/ports/UPDATING || git clone https://github.com/freebsd/freebsd-ports.git /usr/ports
cd /usr/ports/ntp/ntpsec
git pull
make install clean
```

## CONFIGURE

```sh
cat > /usr/local/etc/ntp.conf <<EOSEC
driftfile /var/db/ntpd.drift
leapfile /etc/ntp/leap-seconds

statsdir /var/log/ntp
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable

tos maxclock 6
tos minclock 4 minsane 3

server 2.us.pool.ntp.org iburst
server 1.us.pool.ntp.org iburst
server 3.us.pool.ntp.org

# REFCLOCK line(s)

restrict default kod nomodify noquery limited
restrict 127.0.0.1
restrict ::1
EOSEC

service ntpd start
```

## References

- [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
- [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
- [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
- [PPSAPI Interface for Precision Time Signals](https://docs.ntpsec.org/latest/kernpps.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)