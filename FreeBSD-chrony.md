Chrony depends on gpsd to get time data from the GNSS receiver.

## 1. Install gpsd

```sh
pkg install -y gpsd-nox11
sysrc gpsd_enable=YES
sysrc gpsd_devices="/dev/gps0 /dev/pps0"
sysrc gpsd_flags="--passive --speed 115200 --badtime --nowait"
service gpsd start

cgps # watch it work, q to quit
ipcs -m # show the shared memory segments
```

## 2. Install Chrony

```sh
pkg install -y chrony

sysrc chronyd_flags="-m -p 50"
sysrc chronyd_enable=YES
service chronyd start
```

## 3. Verify

```sh
chronyc tracking
chronyc sources
chronyc sourcestats
```