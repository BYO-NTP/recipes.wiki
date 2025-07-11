## M8T

Assembly

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. It does not have a USB port, so connect it to a [USB to TTL adapter](https://github.com/BYO-NTP/recipes/wiki/usb) for programming with [u-blox u-center](https://www.u-blox.com/en/product/u-center).

Pinout:

| pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | - | - | - | - | - | - | - | - |
| desc | ANT 3V3/5V | VCC/3V3 | TXD | NC | RXD | TP1/1PPS | NC TP2 | GND |

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed. If the antenna supports it (all of mine do), connect 5V to `pin 1`.

<a href="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" width="400px"></a>

These photos show it wired up:

<a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-UART.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-UART.jpeg" width="300px"></a>


Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| RS232 to TTL Serial adapter |  |  |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$??** |

- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)

## M8Q

The Waveshare HAT works best on the [Pi 4/5 with Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-M8Q) and the [Pi 4 with FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4-GPIO). Here it connects via a UART (RS232 serial), which works on legacy PCs and servers.

**1.** Configure the jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

**2** Configure the jumpers back to `B` mode and wire up the HAT to the RS232 to TTL adapter and plug that into to your NTP server.

<a href="https://byo-ntp.github.io/img/ublox/M8Q/m8q-UART.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/m8q-UART.jpeg" width="300px" alt="RS232 to TTL adapter with Waveshare MAX-M8Q hat assembled"></a>

- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)

## 7M

<a href="https://byo-ntp.github.io/img/ublox/7M/7m-UART.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-UART.jpeg" width="600px"></a>

## 6M

Assembly

![6M USB Assembly](https://byo-ntp.github.io/img/ublox/6M/6m-UART.jpeg)

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| NEO 6M module | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| RS232 to TTL adapter |  | $? |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| Jumper wires |  | $? |
| **Total** |      | **$??** |

## References

- FreeBSD forums, [Understand RS232 port configuration](https://forums.freebsd.org/threads/understand-rs232-port-configuration.77740/)
