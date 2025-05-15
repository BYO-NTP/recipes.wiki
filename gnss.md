## GNSS

- configure your GNSS receiver to speak at 115200 baud.
  - unless using an ancient server, ignore the ntp overflow warnings
- if it's a u-blox, configure it to only send ZDA messages (and maybe RMC or GGA).
- it it's a u-blox that ends with T (🎉), perform a Time Survey In.
- enable the constellations optimal for your part of the world.
  - I've enabled GPS, Galileo, and BeiDou. The first two work well for me.
- save your settings to the device!

### ntp.org recommendation(s)

- Emit only GN___ (combined NMEA) sentences (vs GP___) (https://www.ntp.org/documentation/drivers/driver20/)


## REFERENCES

- [Advanced Ublox M8 tuning](https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md)
- 