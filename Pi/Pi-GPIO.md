| date |  server  | gnss | 🗣️ |
| ---- | :------: | ---- | -- |
| 2025-06 | Pi 4<br>Pi 5 | u-blox NEO-6M<br>u-blox NEO-7M<br>u-blox MAX-M8Q<br>u-blox LEA-M8T | [discuss](https://github.com/orgs/BYO-NTP/discussions/?) |

## Assembly

Tip: click photos to embiggen.

### M8T

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. It does not have a USB port, so connect it to a USB to TTL adapter for programming with [u-blox u-center](https://www.u-blox.com/en/product/u-center).

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

This photo shows the pinouts on the board:

<a href="https://byo-ntp.github.io/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/Huawei-WD22UGRC-LEA-M8T.jpg" width="400px"></a>

Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are crossed. If your antenna supports it (all of mine do), connect 5V to `pin 1`.

Wired to the Pi 5 GPIO (identical wiring as Pi 4):

<a href="https://byo-ntp.github.io/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/WD22UGRC/H-WD22UGRC-Pi5.jpeg" width="400px"></a>

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$49** |

### M8Q

Configure the jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Restore the jumpers to 'B' mode (shown) and connect the hat to your Pi.

<a href="https://byo-ntp.github.io/img/MAX-M8Q/waveshare-max-m8q-land.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/waveshare-max-m8q-land.jpeg" width="400" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

### 6M

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" width="500px"></a>

## References

- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- u-blox [u-center](https://www.u-blox.com/en/product/u-center)
- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
