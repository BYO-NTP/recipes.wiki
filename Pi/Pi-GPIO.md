# Assembly for...

| date |  server  | gnss<br>(u-blox) | 🗣️ |
| ---- | :------: | ---- | -- |
| 2025-06 | Pi 4<br>Pi 5 | LEA-[M8T](#M8T)<br>MAX-[M8Q](#M8Q)<br>NEO-[7M](#7M)<br>NEO-[6M](#6M) | [discuss](https://github.com/orgs/BYO-NTP/discussions/?) |

Tip: click photos to enlarge.

## M8T

The Huawei GNSS module has a LEA-M8T chip which supports GPS, Galileo, Beidou, and GLONASS. It does not have a USB port, so connect it to a [USB to TTL adapter](https://github.com/BYO-NTP/recipes/wiki/usb) for programming with [u-blox u-center](https://www.u-blox.com/en/product/u-center). Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

| pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | - | - | - | - | - | - | - | - |
| desc | ANT 3V3/5V | VCC/3V3 | TXD | NC | RXD | TP1/1PPS | NC TP2 | GND |

This photo shows the pinouts on the board:

<a href="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/Huawei-WD22UGRC-LEA-M8T.jpg" width="400px"></a>

Note that the TxD and RxD pins must be crossed. If the module isn't spewing data, check that the pins are crossed. If the antenna supports it (all of mine do), connect 5V to `pin 1`.

Wired to the Pi 5 GPIO (identical wiring as Pi 4):

<a href="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8T/m8t-GPIO.jpeg" width="400px"></a>

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Huawei WD22UGRC GPS module | [eBay](https://www.ebay.com/sch/i.html?_nkw=lea-m8t+huawei) | $25 |
| SMA-F to SMB-F connector | [Amzn](https://www.amazon.com/dp/B00CVR4NN0) | $5 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 2P-F to 1P-F 2mm to 2.54mm Jumper wires | [Amzn](https://www.amazon.com/dp/B07FM72VBF) | $8 |
| **Total** |      | **$49** |

## M8Q

Configure the USB block jumpers to `A` mode and plug a USB cable into the HAT and a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Restore the jumpers to 'B' mode (shown) and connect the hat to your Pi.

<a href="https://byo-ntp.github.io/img/ublox/M8Q/m8q-GPIO-pi4.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/M8Q/m8q-GPIO-pi4.jpeg" width="400" alt="Pi 4 with Waveshare MAX-M8Q hat assembled"></a>

- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)


## 7M

Getting a GNSS on a breakout board with pins and a SMA connector make it dead simple to get connected to GPIO on a Pi, the pins on a USB to TTL adapter, or a RS-232 serial to TTL adapter.

| pi 5 front | pi 4 front | pi 4 back |
| ---------- | ---------- | --------- |
| <a href="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi5.jpeg" width="300px"></a> |  <a href="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi4" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi4" width="300px"></a> | <a href="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi4-rear.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/7M/7m-GPIO-pi4-rear.jpeg" width="300px"></a> |

## 6M

Connect the NEO-6M to a USB to Serial TTL adapter and plug the USB port into a Windows computer with u-blox u-center installed. Configure per the recommendations on the [gnss page](https://github.com/BYO-NTP/recipes/wiki/gnss).

Getting a 6M on a breakout board with pins and a SMA connector make it dead simple to get connected to the GPIO on a Pi, the pins on a USB to TTL adapter, or a RS-232 serial to TTL adapter.

| pi 5 front | pi 4 front | pi 4 back |
| ---------- | ---------- | --------- |
| <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi5.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi5.jpeg" width="300px"></a> |  <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4.jpeg" width="300px"></a> | <a href="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4-rear.jpeg" target="_blank"><img src="https://byo-ntp.github.io/img/ublox/6M/6m-GPIO-pi4-rear.jpeg" width="300px"></a> |

Bill of Materials

| Item   | Vendor(s) | Cost  |
| ------ | ------ | ------: |
| Bear GPS module 6M | [AliExpress](https://www.aliexpress.us/item/3256806531779498.html) | $6 |
| Active GPS Antenna, 30dB gain | [Amzn](https://www.amazon.com/dp/B083D59N55) | $11 |
| 5 Jumper wires |  | $3 |
| **Total** |      | **$20** |

## References

- Raspberry Pi [pinout](https://pinout.xyz/pinout/uart)
- u-blox [u-center](https://www.u-blox.com/en/product/u-center)
- Waveshare: [product page](https://www.waveshare.com/max-m8q-gnss-hat.htm), [wiki](https://www.waveshare.com/wiki/MAX-M8Q_GNSS_HAT)
- ntp, [Configuring NMEA Refclocks NEO-M8T](https://support.ntp.org/Support/ConfiguringNMEARefclocks#A_181BLOX_NEO_45M8T)
- adafruit [pi-setup instructions](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)
