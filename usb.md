
There's a flood of the USB to TTL serial adapters available for < $15. In my experience, the modules with FTDI `FT232R` chips work well everywhere, just make sure they expose the CTS or DCD pins. Tested and recommended products are:

- [DSD Tech SH-U09C](https://www.amazon.com/dp/B07BBPX8B8) for $12
- [FT232RL] in red for $2
- [Waveshare USB-to-TTL](https://www.waveshare.com/usb-to-ttl.htm) for $8

Sadly, all the USB to TTL adapters currently available are USB 2.0. A USB 3.0 chip could decrease the USB latency.

The Silicon Labs CP2102/CP2104 are fine for NMEA but is not well suited to PPS. When using PPS via a CP2102, the latency is 3x higher than with the FTDI adapters and the jitter is tens of milliseconds higher. I suspect this is due to differences in FreeBSD's uslcom driver. The [Linux CP 210x driver](https://github.com/torvalds/linux/blob/master/drivers/usb/serial/cp210x.c) is known to be dysfunctional for PPS as well.

## References

- USB 2 latency: 1ms Frames, ~125 µs (0.000125 s), USB 3 ~ 30 µs (0.000030 s)
  - [SE EE](https://electronics.stackexchange.com/questions/192920/usb-device-latency), [FTDI](https://ftdichip.com/Support/Documents/AppNotes/AN232B-04_DataLatencyFlow.pdf)
- [GPS PPS over USB](https://kloppenborg.net/blog/gps-pps-over-usb/)
- FreeBSD wiki [USB/Peripheral/Serial](https://wiki.freebsd.org/USB/Peripherals/Serial)
- FreeBSD man pages: [uftdi](https://man.freebsd.org/cgi/man.cgi?query=uftdi), [ucom](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html), [uslcom](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&apropos=0&manpath=FreeBSD+14.3-RELEASE+and+Ports), [stty](https://man.freebsd.org/cgi/man.cgi?query=stty&sektion=1&format=html)
- FreeBSD uslcom issues:
  - [USB: uslcom/CP2102 UART and serial communications problem](https://forums.freebsd.org/threads/usb-uslcom-cp2102-uart-and-serial-communications-problem.91128/#post-630325)
  - [Quest for GPS](https://forums.freebsd.org/threads/quest-for-gps.80971/)
  - [Bug 255143: uslcom: Garbled output](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=255143)
  - [Bug 278716 - uslcom(4) serial driver w/FreeBSD > 13.2](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=278716)
- [Linux CP210x driver](https://github.com/torvalds/linux/blob/master/drivers/usb/serial/cp210x.c)
  - CP2104, [Ultimate USB GPS PPS driver](https://forums.adafruit.com/viewtopic.php?t=159502)