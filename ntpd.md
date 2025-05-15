## NTP daemons

To serve Stratum 1 level time data via NTP, there are 4 software packages available:

- [chrony](https://chrony-project.org/)
- [NTPsec](https://www.ntpsec.org)
- [ntp](https://www.ntp.org/documentation/)
- [OpenNTPD](https://www.openntpd.org)

Various projects such as ntpd-rs and Ntimed are excluded due to lacking Reference Clock (gnss) support.

## CHOOSING

Choosing a ntpd can be as simple as:

1. Are you using Windows? If yes, use ntpd.
2. Are you using OpenBSD? If yes, use OpenNTPD.
3. Does chrony support your OS (Unix-like)? If yes, probably use chrony.
4. Does chrony's dependency on gpsd trouble you? If yes, use NTPsec.
5. Does NTPsec support your OS and your GNSS? If yes, use NTPsec.
6. Use ntpd

## CONFIG

- The suggested NTP configurations attempt to have consistently reported refid's. Often this means configuring PPS separately from NMEA, when they could be collapsed. Splitting them has the handy benefit of being able to see how each is performing.


## References

- wikipedia: [ntpd](https://en.wikipedia.org/wiki/Ntpd), [Ntpd Implementations](https://en.wikipedia.org/wiki/Ntpd#Implementations), [chrony](https://en.wikipedia.org/wiki/Chrony), [OpenNTPD](https://en.wikipedia.org/wiki/OpenNTPD)
- chrony-project.org: A very technical [Comparison of NTP implementations](https://chrony-project.org/comparison.html) of the 4 is available on the chrony web site.
