## INSTALL

```sh
curl -O https://byo-ntp.github.io/tools/ntp-offset.sh
chmod 755 ntp-offset.sh
```

## USAGE

### #tooSoon

```sh
➜ ./ntp-offset.sh NMEA
Calculating offset for NMEA in /var/log/ntpsec/peerstats
74.5247 ms

➜ ./ntp-offset.sh PPS
No matching records
```

### After at least an hour

```sh
cd
🌀 ➜ ./ntp-offset.sh PPS
Calculating offset for PPS in /var/log/chrony/statistics.log
0.0100531 ms

🌀 ➜ ./ntp-offset.sh NMEA
Calculating offset for NMEA in /var/log/chrony/statistics.log
-1.23626 ms
```
