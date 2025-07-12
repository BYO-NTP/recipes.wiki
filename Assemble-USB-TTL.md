
Since modern mini PCs have no serial ports, add one with a USB to TTL serial adapter. See the [USB](https://github.com/BYO-NTP/recipes/wiki/usb) page for recommendations, tips, and more info.

On this page are assembly instructions for the LEA-[M8T](#M8T), MAX-[M8Q](#M8Q), NEO-[7M](#7M), NEO-[6M](#6M), and [VK-162/U7](#U7).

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

<a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-USB.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-USB.jpeg" width="300px"></a> <a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-pi5-USB.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-pi5-USB.jpeg" width="300px"></a>

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$61** |

- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)

## M8Q

The Waveshare MAX-M8Q HAT works best on the [Pi 4/5 with Pi OS](https://github.com/BYO-NTP/recipes/wiki/Pi-OS-12-M8Q) and the [Pi 4 with FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Pi-4-GPIO). Here it connects via USB, which works everywhere else.

**1.** Configure the jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure the GNSS per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

**2** Configure the jumpers back to `B` mode and wire up the HAT to a FTDI-chip based [usb](https://github.com/BYO-NTP/recipes/wiki/usb) adapter and plug that into to your NTP server. Here I've wired the HAT to a $2 [FTDI USB to serial TTL adapter](https://www.aliexpress.us/item/3256805963737109.html). Note: the HAT needs 5V connected.

<a href="https://byo-ntp.github.io/img/ublox/M8Q/m8q-USB.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/m8q-USB.jpeg" width="300px" alt="USB adapter with Waveshare MAX-M8Q hat assembled"></a>

Note: The built-in Silicon Labs CP2102 USB adapter registers and enables NMEA communication but it does not expose PPS. The Silicon Labs drivers on Linux and FreeBSD don't have specific PPS support (bad omen) and reading through the [M8Q schematic](https://files.waveshare.com/upload/e/e0/MAX-M8Q_GNSS_HAT_Sch.pdf) makes me believe that the PPS signal on this hat isn't wired to the USB adapter at all.

- Waveshare: [MAX-M8Q product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [MAX-M8Q wiki page](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Waveshare MAX-M8Q GNSS hat | [AliExpress](https://www.aliexpress.us/item/3256807319702589.html) | $30 |
| USB to TTL adapter | [AliExpress](https://www.aliexpress.com/item/3256805963737109.html) | $2 |
| 6 Jumper wires | [AliExpress](https://www.aliexpress.us/item/3256806939512527.html) | $2 |
| **Total** |      | **$34** |

The hat is a kit that includes an antenna and the IPEX to SMA pigtail.

## 7M

<a href="https://byo-ntp.github.io/img/ublox/7M/7m-USB.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-USB.jpeg" width="300px"></a>

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Bear GPS module 7M | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $7 |
| USB to TTL adapter | [AliExpress](https://www.aliexpress.com/item/3256805963737109.html) | $2 |
| 6 Jumper wires | [AliExpress](https://www.aliexpress.us/item/3256806939512527.html) | $2 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| **Total** |      | **$22** |

## U7

The ublox U7 / VK-162 is an all-in-one including the antenna & USB port, so no assembly is required. The major downside is that it doesn't export PPS. This limits accuracy to the milliseconds range.

## 6M

Assembly

<a href="https://byo-ntp.github.io/img/ublox/6M/6m-USB.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-USB.jpeg" width="300px">

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| USB NEO 6M module | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| USB to TTL adapter | [AliExpress](https://www.aliexpress.com/item/3256805963737109.html) | $2 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 6 Jumper wires | [AliExpress](https://www.aliexpress.us/item/3256806939512527.html) | $2 |
| **Total** |      | **$21** |

## References

- FreeBSD forums, [Understand RS232 port configuration](https://forums.freebsd.org/threads/understand-rs232-port-configuration.77740/)
