## ntpq

### ntpq -p

remote - server being synced to
refid - where that server is synced to
st - stratum
when - when last polled
poll - poll frequency (log2 seconds)
reach - 8 bit register value (success/fail)

delay - ms rtt  to server
offset - ms offset to server
jitter - ms mean deviation of server


ntpq -c kerninfo
ntpq -c lopeers (gets disp..ersion?)

# ntpq -c readlist

	associd=0 status=0015 leap_none, sync_unspec, 1 event, clock_sync, leap=00, stratum=4, precision=-22, rootdelay=22.078, rootdisp=12.24, refid=10.0.1.4, reftime=ebb797c6.30fd52ad 2025-04-26T17:35:02.191Z, tc=7, peer=17768, offset=0.169353, frequency=-9.887756, sys_jitter=0.267779, clk_jitter=1.174071, clock=ebb79a0b.e6bf007b 2025-04-26T17:44:43.901Z, processor="aarch64", system="Linux/6.12.20+rpt-rpi-v8", version="ntpd ntpsec-1.2.2", clk_wander=0.095489, tai=37, leapsec="2017-01-01T00:00Z", expire="2025-12-28T00:00Z", mintc=0

# ntpq -c sysinfo
