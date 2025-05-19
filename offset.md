## 



```sh
curl -O https://byo-ntp.github.io/tools/ntp-offset.sh
chmod 755 ntp-offset.sh

➜ ./ntp-offset.sh NMEA
Calculating offset for NMEA in /var/log/ntpsec/peerstats
74.5247 ms

➜ ./ntp-offset.sh PPS
No matching records
```