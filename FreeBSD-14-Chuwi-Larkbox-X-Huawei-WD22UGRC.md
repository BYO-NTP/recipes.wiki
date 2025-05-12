## 1. [Install FreeBSD](https://github.com/BYO-NTP/recipes/wiki/FreeBSD-14-Chuwi-Larkbox-X)

## 2. Assemble the WD22UGRC to a USB to TTL Serial adapter.

Bill of Materials:

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| USB to TTL Serial adapter | [Amzn](https://www.amazon.com/dp/B07BBPX8B8) | $12 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$61** |

The Huawei GPS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. In the PNW, I regularly get simultaneous 3D fixes from both GPS and Galileo satnav systems.

There's a flood of the USB to TTL serial adapters available for ~ $15. Most will work with FreeBSD if they have a FTDI or Silicon Labs USB chip. Sadly, none yet have a USB 3.0 chip, which would decrease the USB latency.

This photo shows the pinouts on the board. Note that you MUST cross the TxD and RxD pins. If the module isn't spewing data, check that the pins are reversed.

![Huawei-WD22UGRC-LEA-M8T](https://github.com/user-attachments/assets/9cae797f-eacc-4fa6-b9fd-3f85cd46dc16)


![Huawei-WD22UGRC-assembled](https://github.com/user-attachments/assets/4434044c-01d6-4b52-a73e-2990b4b1fba1)


## 3. 