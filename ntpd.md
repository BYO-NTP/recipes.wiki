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

- specific names are better, bonus points for consistentcy
  - better names: NMEA, PPS, GPSD_JSON
  - ambigious names:
    - GPS: was it GPS, Beidou, or Galileo? Was it NMEA or PPS?



### [ntp clock commands & options](https://www.ntp.org/documentation/4.2.8-series/clockopt/)

minjitter is the minimum allowed jitter (in seconds) for a reference clock.
If a time source reports jitter lower than this, NTP will treat it as if it were equal to minjitter.

| Use Case        | minjitter  |
| ------------    | ---------- |
| GNSS + PPS      | 0.0005 to 0.001 sec |
| GNSS            |  0.001 to 0.01 sec |
| USB GNSS        |   0.01 to 0.05 sec |
| USB GNSS dongle |   0.05 to 0.1 sec  |
| Testing         |           0.1+ sec |

- tune based on empirical measurements, use [loop.awk](https://raw.githubusercontent.com/ntp-project/ntp/refs/heads/stable/scripts/stats/loop.awk) to calculate from loopstats log file.


### minpoll & maxpoll

For locally connected reference clocks (GNSS), especially units with PPS, set the minpoll and maxpoll down to 4 (16 seconds) to improve the accuracy. Following is an example of the difference:

<img src="https://byo-ntp.github.io/recipes/img/LEA-M8T/ntp-minpoll-maxpoll.png" width="600px">

Similarly for the poll setting on Chrony:

<img src="https://byo-ntp.github.io/recipes/img/MAX-M8Q/chrony-poll.jpg" width="600px">


## References

- wikipedia: [ntpd](https://en.wikipedia.org/wiki/Ntpd), [Ntpd Implementations](https://en.wikipedia.org/wiki/Ntpd#Implementations), [chrony](https://en.wikipedia.org/wiki/Chrony), [OpenNTPD](https://en.wikipedia.org/wiki/OpenNTPD)
- ntp, [stats](https://github.com/ntp-project/ntp/tree/stable/scripts/stats), [Troubleshooting](https://www.ntp.org/ntpfaq/ntp-s-trouble/)
- chrony-project.org: A very technical [Comparison of NTP implementations](https://chrony-project.org/comparison.html) of the 4 is available on the chrony web site.
