| date |  server  | GNSS<br>(u-blox) | 🗣️ |
| ---- | :------: | ---- | -- |
| 2025-06 | Pi 4<br>Pi 5 | LEA-[M8T](#M8T)<br>MAX-[M8Q](#M8Q)<br>NEO-[7M](#7M)<br>NEO-[6M](#6M) | [discuss](https://github.com/orgs/BYO-NTP/discussions/15) |

## M8T

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. Due to having a Survey-In mode, this unit can attain a time fix with a single satellite. In practice, it means this GNSS module works great indoors and *never* loses its fix. It is highly recommended.

This module has no USB port, so connect it to a [USB to TTL adapter](https://github.com/BYO-NTP/recipes/wiki/usb) for programming with [u-blox u-center](https://www.u-blox.com/en/product/u-center). Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

### Huawei WD22UGRC pinout

| pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | - | - | - | - | - | - | - | - |
| desc | ANT 3V3/5V | VCC/3V3 | TXD | NC | RXD | TP1/1PPS | NC TP2 | GND |

This photo shows the pinouts on the board (click to enlarge):

<a href="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" width="400px"></a>

Note that the TxD and RxD pins must be crossed. If the module isn't spewing data, verify that the pins are crossed. If the antenna supports it (all of mine do), connect 5V to `pin 1`.

|   pi 4     |   pi 5   |
| :--------: | :-------: |
| <a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO.jpeg" width="350px"></a> | <a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO-pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO-pi5.jpeg" width="350px"></a> |

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0), [AE](https://www.aliexpress.us/item/3256807631845914.html) | $2 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$46** |

## M8Q

Product: [Waveshare MAX-M8Q GNSS hat](https://www.waveshare.com/max-m8q-gnss-hat.htm)

Configure the USB block jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with [u-blox u-center](https://www.u-blox.com/en/product/u-center) installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Restore the jumpers to `B` mode (shown) and connect the hat to your Pi.

<a href="https://byo-ntp.github.io/img/ublox/M8Q/m8q-GPIO-pi4.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/m8q-GPIO-pi4.jpeg" width="400" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

More docs are on the Waveshare [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT) page.

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Waveshare MAX-M8Q GNSS hat | [AliExpress](https://www.aliexpress.us/item/3256807319702589.html) | $30 |
| **Total** |      | **$30** |

The link is for a kit which includes an antenna and the IPEX to SMA pigtail.

## 7M

As shown, getting the GNSS chip on a breakout board with a SMA connector makes it very easy to connect with an antenna. The breakout boards with pins connect easily to the GPIO on a Pi, the pins on a [USB to TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-USB-TTL) adapter, or a [RS-232 serial to TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-UART-TTL) adapter.

| pi 4 front | pi 4 back |
| ---------- | --------- |
| <a href="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO.jpeg" width="300px"></a> | <a href="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-rear.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-rear.jpeg" width="300px"></a> |

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Bear GPS module 7M | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $7 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 5 Jumper wires | [AliExpress](https://www.aliexpress.us/item/3256806939512527.html) | $2 |
| **Total** |      | **$20** |

## 6M

**1**: Connect the NEO-6M to a USB to Serial TTL adapter and plug the USB port into a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

As shown, getting the GNSS chip on a breakout board with a SMA connector makes it very easy to connect with an antenna. The breakout boards with pins connect easily to the GPIO on a Pi, the pins on a [USB to TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-USB-TTL) adapter, or a [RS-232 serial to TTL](https://github.com/BYO-NTP/recipes/wiki/Assemble-UART-TTL) adapter.

**2**: Connect the wires as shown.

| pi 5 front | pi 4 front | pi 4 back |
| ---------- | ---------- | --------- |
| <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi5.jpeg" width="300px"></a> |  <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4.jpeg" width="300px"></a> | <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4-rear.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4-rear.jpeg" width="300px"></a> |

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Bear GPS module 6M | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 5 Jumper wires | [AliExpress](https://www.aliexpress.us/item/3256806939512527.html) | $2 |
| **Total** |      | **$19** |

## References

- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- u-blox [u-center](https://www.u-blox.com/en/product/u-center)
- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- adafruit [pi-setup instructions](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)
