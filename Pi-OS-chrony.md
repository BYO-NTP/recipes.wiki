## INSTALL

Install [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd)

Install chrony:

```sh
test -d /etc/chrony || mkdir /etc/chrony
test -d /var/log/chrony || mkdir /var/log/chrony

cat > /etc/chrony/chrony.conf <<EOCR
server 1.pool.ntp.org iburst
server 2.pool.ntp.org iburst
server 3.pool.ntp.org

# REFCLOCK(s) here

keyfile /etc/chrony/chrony.keys
driftfile /var/lib/chrony/chrony.drift
ntsdumpdir /var/lib/chrony

log tracking measurements statistics
logdir /var/log/chrony

maxupdateskew 100.0
rtcsync
makestep 1 3
leapsectz right/UTC
EOCR

apt install -y chrony
chown _chrony:_chrony /var/log/chrony
service chrony restart
```


## TEST

After adding the REFCLOCK line(s) and restarting chrony, see what chrony thinks of the new refclock:

```sh
🌀 ➜ chronyc sources
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
#- NMEA                          0   4   377    10   +219us[ +219us] +/-  224us
#* PPS                           0   4   377     9    -23ns[  -32ns] +/-  166ns
^- -----------------             1   6   377   661  +3304us[+3276us] +/-   44ms
^- ----------------------        2   7   377     9  -1115us[-1115us] +/-   67ms
^- -------------------           3   6   377    20  -1820us[-1820us] +/-   18ms
```

Not bad!

Now, let it run for a hour and see how close your build is to the referenced one:

```sh
cd
curl -O https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/ntp-offset.sh
chmod 755 ntp-offset.sh

🌀 ➜ ./ntp-offset.sh PPS
Calculating offset for PPS in /var/log/chrony/statistics.log
0.0100531 ms

🌀 ➜ ./ntp-offset.sh NMEA
Calculating offset for NMEA in /var/log/chrony/statistics.log
-1.23626 ms
```

Again, not bad!

## References

- [chrony](https://chrony-project.org)
- [chrony.conf](https://chrony-project.org/doc/4.6.1/chrony.conf.html)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
- https://austinsnerdythings.com/2025/02/14/revisiting-microsecond-accurate-ntp-for-raspberry-pi-with-gps-pps-in-2025/
