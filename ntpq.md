## ntpq

### ntpq -p output

- remote - server being synced to
- refid - what that server is synced to
- st - stratum
- t - type, local or 
- when - when last polled
- poll - poll frequency (log2 seconds)
- reach - 8 bit register value (success/fail)
- delay - ms rtt  to server
- offset - ms offset to server
- jitter - ms mean deviation of server


### Debugging PPS

After starting ntpd, it can take 15 minutes to "settle in." That can be reduced to nearer 30 seconds when at least 2 good NTP servers have iburst enabled. After ntpd has selected a ticker, it will start listening to the GPS unit and attempt to sync the PPS signal with the NMEA stream. If it succeeds, the refclock gets the `o` prefix in the `ntpq -p` output.

```sh
😈 ➜ ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
oGPS_NMEA(0)     .NMEA.           0 l    -   64  377    0.000  +100.00   0.196
+ntp1.****.***** ------------     2 u   26   64  377    0.167  +100.68   0.207
+ntp2.****.***** ------------     2 u   31   64  377    0.154  +100.19   0.228
```

Additional PPS data can be found in other ntpq sections:

```sh
😈 ➜ ntpq -c kerninfo | grep pps
kernel status:         pll ppsfreq ppstime ppssignal nano
pps frequency:         37.9837
pps stability:         0.217575
pps jitter:            0.013

😈 ➜ ntpq -c cv
associd=0 status=0010 1 event, clk_unspec,
device="NMEA GPS Clock", timecode="$GNZDA,035606.00,14,05,2025,00,00*7B",
poll=42, noreply=1, badformat=0, baddata=0, fudgetime1=100.000,
stratum=0, refid=NMEA, flags=5
```

If your clock is seen but ntpd is not discliplining your machines clock, check the associations:

```sh
😈 ➜ ntpq -c as
ind assid status  conf reach auth condition  last_event cnt
===========================================================
  1 15312  971b   yes   yes  none  pps.peer clock_alarm  1
  2 15313  941a   yes   yes  none candidate    sys_peer  1
  3 15314  9414   yes   yes  none candidate   reachable  1
```

Ahah, a clock_alarm. I don't know what that means but restarting ntpd resolved it.

```sh
😈 ➜ ntpq -c as
ind assid status  conf reach auth condition  last_event cnt
===========================================================
  1 44806  971a   yes   yes  none  pps.peer    sys_peer  1
  2 44807  9414   yes   yes  none candidate   reachable  1
  3 44808  9614   yes   yes  none  sys.peer   reachable  1
```



ntpq -c lopeers (gets disp..ersion?)

## ntpq -c readlist

	associd=0 status=0015 leap_none, sync_unspec, 1 event, clock_sync, leap=00, stratum=4, precision=-22, rootdelay=22.078, rootdisp=12.24, refid=10.0.1.4, reftime=ebb797c6.30fd52ad 2025-04-26T17:35:02.191Z, tc=7, peer=17768, offset=0.169353, frequency=-9.887756, sys_jitter=0.267779, clk_jitter=1.174071, clock=ebb79a0b.e6bf007b 2025-04-26T17:44:43.901Z, processor="aarch64", system="Linux/6.12.20+rpt-rpi-v8", version="ntpd ntpsec-1.2.2", clk_wander=0.095489, tai=37, leapsec="2017-01-01T00:00Z", expire="2025-12-28T00:00Z", mintc=0

## ntpq -c sysinfo

## References

- [Debugging Reference Clock Drivers](https://www.ntp.org/documentation/4.2.8-series/rdebug/)
- 