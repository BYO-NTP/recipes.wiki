
## INSTALL

```sh
apt install -y ntpsec
mkdir /var/log/ntpsec
chown ntpsec:ntpsec /var/log/ntpsec
```

## CONFIGURE

Make the config better suited to a NTP reference server.

```sh
sed -i -e '/^IGNORE_DHCP/ s/""/"yes"/' \
       /etc/default/ntpsec
       # -e '/^NTPD_OPTS/ s/=.*/="-g -N"/' \

cat > /etc/ntpsec/ntp.conf <<EO_NTPSEC
driftfile /var/lib/ntpsec/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list

statsdir /var/log/ntpsec/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type pid enable
filegen peerstats file peerstats type pid enable
filegen clockstats file clockstats type pid enable

tos maxclock 6
tos minclock 4 minsane 3

server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst
server 3.pool.ntp.org

# REFCLOCK here

restrict default kod nomodify noquery limited
restrict 127.0.0.1
restrict ::1
EO_NTPSEC

systemctl enable ntpsec
systemctl restart ntpsec
```

## TUNE & TEST

```sh
curl -O https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/ntp-offset.sh
chmod 755 ntp-offset.sh
➜ ./ntp-offset.sh NMEA                                                                                                                  
Calculating offset for NMEA in /var/log/ntpsec/peerstats
74.5247 ms
./ntp-offset.sh PPS
No matching records
```

### build from source

```sh
# WIP
git clone 
PYTHONPATH=/usr/lib/python3/dist-packages
PYTHONARCHDIR=/usr/lib/python3/dist-packages

--pythondir=/usr/lib/python3.11/dist-packages \
--pythonarchdir=/usr/lib/python3.11/dist-packages
```

## References

- NTPsec
  - [Miscellaneous Commands and Options](https://docs.ntpsec.org/latest/miscopt.html)
  - [NMEA driver](https://docs.ntpsec.org/latest/driver_nmea.html)
  - [PPS driver](https://docs.ntpsec.org/latest/driver_pps.html)
  - [SHM driver](https://docs.ntpsec.org/latest/driver_shm.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)