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
  - chrony: RMC & ZDA
  - ntp/NTPsec: ZDA
- NAV5
  - Dynamic Model: 2 - Stationary
- TMODE2
  - Time Mode: 2 - Fixed Mode
- TP5
  - Antenna Delay: do the math (eg: ~5 ns/meter)
  - TimePulse Alignment: UTC

### ntp.org recommendation(s)

- Emit only GN___ (combined NMEA) sentences (vs GP___) [NMEA](https://www.ntp.org/documentation/drivers/driver20/)

## Accuracy

This site defines accuracy as the most inaccurate reading measured during a 12 hour period. In the following graph, the most innacruate reading was 402 ns, so the accuracy I've assigned to the following build is .000000402.

<img src="https://byo-ntp.github.io/recipes/img/WD22UGRC/pi5-pios-m8t-chrony.png">

## Optimizing

- Conor Robinson, [Raspberry Pi NTP server](https://conorrobinson.ie/raspberry-pi-ntp-server-part-6/)
- [Pi 5 optimizations](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-Pi-5#optimization)

- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset) of your GNSS

## REFERENCES

- Phil Randal, [A Raspberry Pi Stratum 1 NTP Server](https://www.philrandal.co.uk/blog/archives/2019/04/entry_213.html)
- [Advanced Ublox M8 tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
- pinout.xyz, [GPS boards](https://pinout.xyz/boards/#type=GPS)