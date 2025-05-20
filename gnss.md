## GNSS

### GNSS Device Settings

- configure your GNSS receiver to speak at 115200 baud.
  - unless using an ancient server, ignore the ntp overflow warnings
  - to prevent [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) from slowing it to 9600 baud, be sure to use `--passive`
- if you can, configure it to only send necessary messages:
  - with chrony + gpsd, at least RMC & ZDA messages
  - for ntp or NTPsec, just ZDA
  - the rest are fun and interesting, but don't improve timekeeping
- it it's a u-blox that ends with T (🎉), perform a Time Survey In.
- enable the constellations optimal for your part of the world.
  - I've enabled GPS and Galileo as they work well for me in the PNW.
- UTC is nearly always the correct answer.
  - particularly: timepulse alignment
- Check the antenna cable delays. My $12 [Bingfu antenna](https://www.amazon.com/dp/B083D59N55)'s uses RG178 cable which is ~5 ns/m. The default antenna delay in my u-blox GNSS was 50ns, too high for my 3 meter cables.
- save your settings to the device!
  - if your device won't save your settings, look at [gpsctl](https://github.com/BYO-NTP/recipes/wiki/gpsctl)

#### u-blox

- GNSS
  - GPS, BeiDou, Galileo
- Messages (only)
  - RMC
  - ZDA
- NAV5
  - Dynamic Model: 2 - Stationary
- TMODE2
  - Time Mode: 2 - Fixed Mode
- TP5
  - Antenna Delay: do the $math
  - TimePulse Alignment: UTC

### ntp.org recommendation(s)

- Emit only GN___ (combined NMEA) sentences (vs GP___) (https://www.ntp.org/documentation/drivers/driver20/)

## Accuracy

This site defines accuracy as the most inaccurate reading measured during a 12 hour period. In the following graph, the most innacruate reading was 402 ns, so the accuracy I've assigned to the following build is .000000402.

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi5-pios-m8t-chrony.png">

## Optimizing

- Conor Robinson, [Raspberry Pi NTP server](https://conorrobinson.ie/raspberry-pi-ntp-server-part-6/)
- Pi 5 CPU GOVERNOR="performance". Other than boosting my CPU temperature from 42ºC to 52ºC, this did not reduce the PPS oscillations I see hovering around +/-5 µs. For reference, my homelab is in a sub-soil basement with very stable ambient temperatures.
- nohz=off made no difference at all.

## HOWTO

### Measure offset values for your GNSS

1. Enable statistics logging
2. Get your ntp daemon synced to 3 peers.
  a. start up ntp
  b. wait 11+ minutes (w/iburst) or several hours (w/o iburst)
  c. check with `ntpq -c pe`. Assure ntpd has locked onto a `*remote` and the offset is in the single digits.
3. Assure your GPS has a fix
4. add the refclocks with "stratum 16", so the ntpd ignores them
  a. for chrony, use 'noselect'
  b. time1 = time2 = 0.0
  c. collect data for 1+ hours
4. run [ntp-offset.sh](https://github.com/BYO-NTP/recipes/wiki/offset) to calculate the correct values.


```sh
➜ ./ntp-offset.sh PPS
Calculating offset for PPS in /var/log/ntp/peerstats
-101.659 ms

➜ ./ntp-offset.sh NMEA
Calculating offset for NMEA in /var/log/ntp/peerstats
-135.343 ms
```

What's this you say? 101 ms offset for a PPS signal?  Yep, this is a LEA-M8T attached via a FTDI USB (2.0) serial adapter. Serial ports are much less common in 2025.

5. Edit ntp.conf:
  a. set NMEA time2 0.135
  b. set PPS time1 0.101
  c. remove 'stratum 16' from both lines
  d. add 'prefer' to the NMEA line
  e. restart ntpd
6. wait some minutes...
  a. gaze at the beauty:

```sh
➜ ntpq -c pe
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
+ ************** *************    3 u    7   32  177    2.821   +0.460   0.730
+ ************** *************    2 u    5   32  177   64.117   -0.495   0.922
+ ************** *************    2 u   18   32  177   56.308   +2.900   3.770
*NMEA(0)         .NMEA.           0 l   18   64   17    0.000  -42.674  33.344
oPPS(0)          .PPS.            0 l    1   16  377    0.000   +0.375   0.151
```

7. Disable statistics logging
  a. especially if you're running off a SD card.


## REFERENCES

- Phil Randal, [A Raspberry Pi Stratum 1 NTP Server](https://www.philrandal.co.uk/blog/archives/2019/04/entry_213.html)
- [Advanced Ublox M8 tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
- pinout.xyz, [GPS boards](https://pinout.xyz/boards/#type=GPS)