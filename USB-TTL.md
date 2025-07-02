
Since modern mini PCs have no serial ports, add one with a USB to TTL serial adapter. See the [USB](https://github.com/BYO-NTP/recipes/wiki/usb) page for recommendations, tips, and more info.

## M8T

Assembly

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed.

Pins: 1 ANT 3V3, 2 3V3/VCC, 3 TXD, 4 NC, 5 RXD, 6 TP1/1PPS, 7 NC TP2, 8 GND

![Huawei-WD22UGRC-LEA-M8T](https://github.com/user-attachments/assets/9cae797f-eacc-4fa6-b9fd-3f85cd46dc16)

And this photo shows it all wired up:

![Huawei-WD22UGRC-assembled](https://github.com/user-attachments/assets/4434044c-01d6-4b52-a73e-2990b4b1fba1)

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$61** |

## M8Q

The built-in Silicon Labs USB adapter registers and enables NMEA communication but it does not expose PPS. Reading through the [M8Q schematic](https://files.waveshare.com/upload/e/e0/MAX-M8Q_GNSS_HAT_Sch.pdf) makes me believe that the PPS signal isn't wired to the USB adapter at all. Here I've wired the HAT to a $2 [FTDI USB to serial TTL adapter](https://www.aliexpress.us/item/3256805963737109.html). Note: the HAT needs 5V connected.

<a href="https://byo-ntp.github.io/img/MAX-M8Q/usb-m8q-assembly.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/MAX-M8Q/usb-m8q-assembly.jpeg" width="500px" alt="USB adapter with Waveshare MAX-M8Q hat assembled"></a>

## 7M

<a href="https://byo-ntp.github.io/img/NEO-7M/uart-7m-assemble.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-7M/uart-7m-assemble.jpeg" width="600px"></a>

## 6M

Assembly

![USB-6M-assembly](https://byo-ntp.github.io/img/NEO-6M/usb-6m-assembly.jpeg)

<a href="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/NEO-6M/pi5-6m-assemble.jpeg" width="600px"></a>

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| USB NEO 6M module | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| F-F Breadboard Jumper wires | [Amzn](https://www.amazon.com/EDGELEC-Breadboard-1pin-1pin-Connector-Multicolored/dp/B07GD312VG) | $7 |
| **Total** |      | **$36** |

## References

- FreeBSD forums, [Understand RS232 port configuration](https://forums.freebsd.org/threads/understand-rs232-port-configuration.77740/)
