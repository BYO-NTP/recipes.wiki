
## INSTALL

```sh
apt install -y pps-tools ntpsec i2c-tools
mkdir /var/log/ntpsec && chown ntpsec:ntpsec /var/log/ntpsec
```

Optionally, installing the viz package enables logging and starts an Apache web server to show the graphics it generates.

```
apt install ntpsec-ntpviz
```


## CONFIGURE

nice the ntpd process to -20 (nice -n -20)

```sh
vim /usr/libexec/ntpsec/ntp-systemd-wrapper
```

```sh
sed -i -e '/^IGNORE_DHCP/ s/""/"yes"/' /etc/default/ntpsec
sed -i -e '/[0,1,3].deb/ s/^pool/#pool/' /etc/ntpsec/ntp.conf

cat > /etc/ntpsec/ntp.conf <<EO_NTPSEC
driftfile /var/lib/ntpsec/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list

statsdir /var/log/ntpsec/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type day enable
filegen peerstats file peerstats type day enable
filegen clockstats file clockstats type day enable

tos maxclock 6
tos minclock 4 minsane 3

server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst

# REFCLOCK here

restrict default kod nomodify noquery limited
restrict 127.0.0.1
restrict ::1
EO_NTPSEC

systemctl enable ntpsec
```

## References

- NTPsec
  - [Miscellaneous Commands and Options](https://docs.ntpsec.org/latest/miscopt.html)
  - [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
  - [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
  - [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)