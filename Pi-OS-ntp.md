
## INSTALL

On Debian, installing `ntp` from packages will get you ntpsec. To run the canonical ntpd, you have to build it 

```sh
apt install -y libssl-dev
cd ~
curl -O https://downloads.nwtime.org/ntp/4.2.8/ntp-4.2.8p18.tar.gz
tar -xzf ntp-4.2.8p18.tar.gz
cd ntp-4.2.8p18
./configure
make
```

Then create the user and directories:

```sh
groupadd -g 123 ntpd
useradd -u 123 -g 123 ntpd
usermod -aG dialout ntpd
mkdir /var/log/ntp /var/lib/ntp
chown ntpd:ntpd /var/log/ntp /var/lib/ntp

# symlink /dev/ttyAMA0 to /dev/gps0
cat > /etc/udev/rules.d/99-gps.rules <<EOL            
KERNEL=="ttyAMA0", SYMLINK+="gps0", GROUP="dialout", MODE="0660"
EOL

udevadm control --reload-rules
udevadm trigger
```

And a systemd service file:

```sh
cat > /etc/systemd/system/ntpd.service <<EOSYS
[Unit]
Description=Network Time Protocol daemon
After=network.target
Documentation=man:ntpd(8)
After=dev-gps0.device
Requires=dev-gps0.device

[Service]
ExecStart=/usr/local/sbin/ntpd -c /etc/ntp.conf -g -N -n
Restart=on-failure
PrivateTmp=true
ProtectHome=true
ProtectSystem=full
CapabilityBoundingSet=CAP_SYS_TIME CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_SYS_TIME CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
EOSYS

```


## CONFIGURE

Make the config better suited to a NTP reference server.

```sh

cat > /etc/ntp.conf <<EO_NTP
driftfile /var/lib/ntp/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list

statsdir /var/log/ntp/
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
EO_NTP

```

## TUNE & TEST

```sh
systemctl daemon-reexec; systemctl daemon-reload; systemctl enable ntpd
systemctl start ntpd

# verify it's working
🌀 ➜ ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
*GPS_NMEA(0)     .NMEA.           0 l   41   64  377    0.000   +2.426   2.670
oPPS(0)          .PPS.            0 l   33   64  377    0.000   +0.742   0.318
<snip>

# after an hour...
curl -O https://raw.githubusercontent.com/BYO-NTP/recipes/refs/heads/master/tools/ntp-offset.sh
chmod 755 ntp-offset.sh
./ntp-offset.sh ...
```

## References

- ntp
  - [gpsd-ng driver](https://www.ntp.org/documentation/drivers/driver46/)
  - [nmea driver](https://www.ntp.org/documentation/drivers/driver20/)
- [NTP Pool Project](https://www.ntppool.org/en/use.html)