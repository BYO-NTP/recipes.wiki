## INSTALL

FreeBSD has included the reference ntp daemon and PPS kernel support since the FreeBSD 3 release in 1998.

## UPGRADE

A newer version of ntp may be available in the ports tree. To check:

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

In the unlikely event you need to build ntp from ports, this will speed you onwards:

```sh
pkg install -y autoconf automake libtool libevent
cd /usr/ports/net/ntp
git pull
make install clean
```

## CONFIGURE

```sh
sysrc ntpd_enable=YES
sysrc ntpd_config="/etc/ntp.conf"
sysrc ntpd_flags="-g -N"
sysrc ntpd_user="root"
mkdir /var/log/ntp; chown ntpd:ntpd /var/log/ntp
ntpdate 2.pool.ntp.org
service ntpd restart
```

Do we really want to run ntpd as root? It depends.

- Is serving NTP the main priority of this host?
- Is this machine accessible to the public internet?
- Do we want ntpd to run with higher priority than other processes?
- Do we want ntpd able to lock memory?
- Do we want ntpd able to access shared memory (with gpsd)?


## DEBUG

- [ntpq](https://github.com/BYO-NTP/recipes/wiki/ntpq)
- [telegraf](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-telegraf)

# after an hour...
```sh
fetch https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/ntp-offset.sh
chmod 755 ntp-offset.sh
./ntp-offset.sh ...
```

## OPTIMIZE

Bump ntpd to the front of the scheduler queue.

```sh
rtprio 1 -$(pgrep ntpd)
renice -19 $(pgrep ntpd)
```

Wait a few minutes and run `ntpq -p` to see the NTP peers that the system has selected.

```sh
😈 root@pi4:~ ➜ ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
 0.freebsd.pool. .POOL.          16 p    -   64    0    0.000   +0.000   0.000
 2.freebsd.pool. .POOL.          16 p    -   64    0    0.000   +0.000   0.000
+ns1.smatwebdesi ************     3 u   44   64  377   42.225   -0.337   1.411
+lax2.us.ntp.li  *************    2 u   44   64  377   27.594   +0.195   1.717
-triton.ellipse. **************   2 u   37   64  377   45.654   +2.673   1.624
*lax1.us.ntp.li  *************    2 u   28   64  377   27.568   -0.167   1.611
-syn-070-116-101 .PPS0.           1 u  100  128  377   58.599   +3.418   2.326
#clock.xmission. ************     2 u   33   64  377   33.921   +2.115   1.497
+farmhand.gac.ed *************    2 u   26   64  377   42.457   +0.424   1.521
```

The results were based on the hosts that resolved from the DNS queries for 0 and 2.freebsd.pool.ntp.org, which we can see in the default ntp.conf:

```sh
😈 root@pi4:~ ➜ grep -v '^#' /etc/ntp.conf
tos minclock 3 maxclock 6

pool 0.freebsd.pool.ntp.org iburst
pool 1.freebsd.pool.ntp.org
pool 2.freebsd.pool.ntp.org iburst


# REFCLOCK(s) here


statsdir /var/log/ntp/
statistics loopstats peerstats clockstats
filegen loopstats file loopstats type pid enable
filegen peerstats file peerstats type pid enable
filegen clockstats file clockstats type pid enable

restrict default limited kod nomodify notrap noquery nopeer
restrict source  limited kod nomodify notrap noquery

restrict 127.0.0.1
restrict ::1

leapfile "/var/db/ntpd.leap-seconds.list"
```

### Use canonical NTP servers

Another option is using only nearby high quality atomic clocks. Looking at the `delay` column will provide information on the proximity of the servers. Smaller delays are better.

The grandaddy and canonical reference would be [time.nist.gov](https://nist.time.gov). Other good options are:

```sh
😈 root@pi4:~ ➜ grep -v '^#' /etc/ntp.conf
tos minclock 3 maxclock 6

server time.nist.gov
server time.apple.com
server time.cloudflare.com iburst

restrict default limited kod nomodify notrap noquery nopeer
restrict source  limited kod nomodify notrap noquery

restrict 127.0.0.1
restrict ::1

leapfile "/var/db/ntpd.leap-seconds.list"
```

## References

- ntp
  - [gpsd-ng driver](https://www.ntp.org/documentation/drivers/driver46/)
  - [nmea driver](https://www.ntp.org/documentation/drivers/driver20/)
- [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- [Debugging Reference Clock Drivers](https://www.ntp.org/documentation/4.2.8-series/rdebug/)
- [Clock Discipline Operations](https://www.ntp.org/documentation/4.2.8-series/discipline/)
- [PPS Clock Discipline](https://www.ntp.org/documentation/drivers/driver22/)
  - [Pulse-Per-Second (PPS) Signal Interfacing](https://www.ntp.org/documentation/4.2.8-series/pps/)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)
