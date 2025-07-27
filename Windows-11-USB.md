| date | server | os | gnss | daemon | 🎯 | 🗣️ |
| ---- | ------ | --- | --- | ----- | --------- | ---------- |
| 2025-06-03 | Chuwi Larkbox X | Windows 11 | VK-162 | ntp | 13 ms | [link](https://github.com/orgs/BYO-NTP/discussions/13)


## 1. [Install NTP](https://www.meinbergglobal.com/english/sw/ntp.htm) from Meinberg

## 2. Edit ntp.conf

Open Notepad as Administrator, and then open c:\Program Files (x64)\NTP\ntp.conf

Add these lines:

```
# VK-162
#server 127.127.20.6 minpoll 3 maxpoll 4 mode 80 prefer
#fudge 127.127.20.6 refid NMEA time2 0.052 minjitter 0.1

# LEA-M8T
server 127.127.20.7 minpoll 3 maxpoll 4 mode 80 prefer
fudge 127.127.20.7 refid NMEA time2 0.08 minjitter 0.1
```

## 3. Restart ntpd

Open the Services control panel. Scroll down to `Network Time Protocol Daemon`. Right click on it and choose `Restart`.

## 4. ntpq

Open a `Command Prompt` windows and type `ntpq -p` in it. It should show the current NTP status. If the GPS was detected on the correct COM port, it should be listed as well:

```command
C:\Users\matt>ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
*GPS_NMEA(7)     .NMEA.           0 l    2   16  377    0.000   +1.618  19.169
+ntp1.home.simer 14*.5.18*.42     2 u    1   16  377    0.441  -31.402   1.503
+ntp2.home.simer 14*.5.18*.42     2 u   10   16  377    0.447  -28.867   3.357
```

## 5. Observe

## Performance

<img src="https://byo-ntp.github.io/img/ublox/U7/larkbox-win-u7.png" width="400px">
