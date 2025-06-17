## GNSS

### GNSS Device Settings

- configure your GNSS receiver to speak at 115200 baud.
  - unless using an ancient server, ignore the warnings about ntp overflow
  - use `gpsd --passive` to prevent [gpsd](https://github.com/BYO-NTP/recipes/wiki/gpsd) from changing your settings, including a reset to 9600 baud
- if you can, configure the GNSS to only send necessary messages:
  - with chrony + gpsd, at least RMC & ZDA messages
  - for ntp or NTPsec, just ZDA
  - the rest are fun and interesting, but don't improve timekeeping
- if it's a u-blox that ends with T (🎉), perform a Time Survey In.
- enable the constellations optimal for your part of the world.
  - I've enabled GPS and Galileo as they work well for me in the PNW.
- UTC is nearly always the correct answer.
  - particularly: timepulse alignment
- Check the antenna cable delays. My $12 [Bingfu antenna](https://www.amazon.com/dp/B083D59N55)'s uses RG178 cable which is ~5 ns/m. The default antenna delay in my gen 6, 7, and 8 u-blox modules was 50ns, much too high for ~3 meter cables.
- save your settings to the device!
  - if your device won't save your settings, look at [gpsctl](https://github.com/BYO-NTP/recipes/wiki/gpsctl)
- u-blox 6th gen struggles to maintain a fix
  - In my basement lab, where the 7th and 8th gen modules never lose their fix with a cheap 30 dB antenna
  - the 6M struggles with a 28, 30, 38, and 40dB antenna. (see [PPS loss](#PPS-loss)) below.
  - sees many fewer GPS satellites

#### u-blox settings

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

This site defines accuracy as the most inaccurate reading measured during a 12 hour period. In the following graph, the most innacruate reading was 402 ns, so the accuracy I've assigned to the that build is .000000402.

<img src="https://byo-ntp.github.io/img/WD22UGRC/pi5-pios-m8t-chrony.png">

## References

- Measure the [offset](https://github.com/BYO-NTP/recipes/wiki/offset) for your GNSS
- Phil Randal, [A Raspberry Pi Stratum 1 NTP Server](https://www.philrandal.co.uk/blog/archives/2019/04/entry_213.html)
- [Advanced Ublox M8 tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
- pinout.xyz, [GPS boards](https://pinout.xyz/boards/#type=GPS)
- [U-BLOX GNSS Modules, Features, Options, Frequencies](https://gnss.store/blog/post/gnss-modules-features-and-options.html)
- [So Different Timing](https://gnss.store/blog/post/so-different-timing.html)

### PPS loss

This is how NTPsec handles the loss of PPS sync (GPS fix) from a u-blox 6M.

<img src="https://byo-ntp.github.io/img/NEO-6M/larkbox-bsd-6m-sec-pps.png">

Not good! When faced with a weak module or weak radio signals, I've had better luck switching to NTPsec's `gpsd` driver.

## u-blox GNSS receivers

- The best for timing: ZED-F9T, F10T, LEA-M8F
- 6, 7, 8: GPS only
- M8: GPS, GLONASS, Beidou B1I, 72 channels, 2-3 simultaneous
- M9: GPS, GLONASS, Galileo, Beidou, 96 channels, 4 simultaneous
- M10: low-power M9
- F9, F10: dual frequency, 184 channels, active antenna only
