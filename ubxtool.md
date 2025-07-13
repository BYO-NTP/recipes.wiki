# ubxtool


```sh
ubxtool -h
ubxtool -p CONFIG
ubxtool -p MON-VER
ubxtool -p MON-GNSS
ubxtool -p CFG-RATE
ubxtool -p RESET

ubxtool -e BINARY
ubxtool -d NMEA
```

Configure a u-blox 7M for ntpd NMEA compatibility:

```sh
apt install -y python3-gps gpsd
sed -i -e 's/115200/9600/' /etc/default/gpsd
service gpsd restart
cgps  # verify it's working
ubxtool -P 14.00 -s 9600 -S 115200 localhost:2947:/dev/gps0
# ubxtool -P 14.00 -e NMEA -d BINARY -s 9600 -S 115200 localhost:2947:/dev/gps0
service gpsd stop
sed -i -e 's/9600/115200/' /etc/default/gpsd
stty -F /dev/gps0 cs8 clocal -cstopb -parenb -echo raw 115200
cat /dev/gps0
```

Configure a u-blox 8:

```sh
uboxtool -P 18.00 -e NMEA -d BINARY -s 9600 -S 115200
```

```sh
ubxtool -P 22 -p TIM-SVIN
ubxtool -P 22 -p CFG-TMODE2
ubxtool -P 22 -e SURVEYIN,60,200000
ubxtool -P 22 -e SURVEYIN,500,200000
ubxtool -P 22 -p TIM-SVIN
```

```sh
ubxtool -P 27.11 -p NAV-SVIN
ubxtool -p NAV-SVIN
ubxtool -p CFG-NAV5
ubxtool -p CFG-NAV5 -h
ubxtool -p CFG-NAV5 -w 1
ubxtool -w1 -p NAV-SVIN
ubxtool -w1 -p MON-GNSS
ubxtool -w1 -p CFG-TP5
ubxtool -w1 -p CFG-TP5,,,,,,,,,0x76
ubxtool -w1 -p CFG-TP5,,,,,,,,,0x77
ubxtool -w1 -p CFG-TP5,1
ubxtool -w1 -p CFG-TP5,0,,,1000000,250000,100000,25000,,0x77
ubxtool -w1 -p CFG-TP5,0
ubxtool -w1 -p SAVE
ubxtool -p CFG-TP5
ubxtool -g CFG-TP5
```

```sh
ubxtool -P 18.00 -p MON-VER
```

```console
UBX-MON-VER:
	swVersion ROM CORE 3.01 (107888)
	hwVersion 00080000
	extension FWVER=SPG 3.01
	extension PROTVER=18.00
	extension GPS;GLO;GAL;BDS
	extension SBAS;IMES;QZSS
```

```sh
ubxtool -P 18.00 -S 115200 -s 115200
ubxtool -P 22 -p MON-VER
```

```console
UBX-MON-VER:
  swVersion EXT CORE 3.01 (111141)
  hwVersion 00080000
  extension ROM BASE 2.01 (75331)
  extension FWVER=TIM 1.10
  extension PROTVER=22.00
  extension MOD=LEA-M8T-0
  extension FIS=0xEF4015 (100111)
  extension GPS;GLO;GAL;BDS
  extension SBAS;IMES;QZSS
```

ubxtool -p CFG-GNSS -v 2
	(shows enabled GNSS)


TMODE2 (Time Mode 2)
	Time Mode 1 (survey in)
	Min: 600 s
	Accuracy: 1 m

TP5 

## References

- https://gpsd.gitlab.io/gpsd/ubxtool-examples.html
- https://github.com/tiagofreire-pt/rpi_uputronics_stratum1_chrony/blob/main/steps/advanced_ublox_m8_tuning.md
